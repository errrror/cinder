---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [cinder/api/v3/volumes.py, cinder/volume/api.py, cinder/volume/flows/api/create_volume.py, cinder/scheduler/manager.py, cinder/scheduler/filter_scheduler.py, cinder/volume/manager.py, cinder/volume/flows/manager/create_volume.py, cinder/quota.py, cinder/quota_utils.py, cinder/exception.py, cinder/common/config.py, cinder/scheduler/driver.py]
symbols: [VolumeController.create, API.create, ExtractVolumeRequestTask.execute, _extract_size, _get_image_metadata, _extract_availability_zone, QuotaReserveTask.execute, EntryCreateTask.execute, QuotaCommitTask.execute, VolumeCastTask._cast_create_volume, SchedulerManager.create_volume, FilterScheduler.schedule_create_volume, FilterScheduler._populate_retry, VolumeManager.create_volume, OnFailureRescheduleTask.revert, QuotaEngine.limit_check, QuotaEngine.reserve]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [architecture/volume-service.md, integrations/downstream/glance.md, business/domain-models/index.md]
---

# `WF-01 · 创建云硬盘（Volume Create）`

该工作流由 REST `POST /v3/volumes` 触发，经 API 层校验后进入两段 taskflow：API 段完成准入、配额预留、落库、配额提交并广播到 scheduler 或 volume host，manager 段在本地驱动创建卷并以 `available` 落盘。入口同步返回 `creating` 态卷对象，实际创建与重调度异步完成，最终产物是数据库卷记录、`quota` 占用与存储后端上的真实卷。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: POST /v3/volumes -> cinder/api/v3/volumes.py:197 VolumeController.create(req, body)
  ├─ [guard: body 合法性] assert_valid_body / validate_name_and_description；版本 <=3.12 时 pop group_id
  ├─ [guard: 源互斥] source_replica 非空 -> raise InvalidInput；snapshot_id/source_volid/consistencygroup_id 非 UUID -> HTTPBadRequest
  ├─ [guard: size 缺省推导] size 为空且 snapshot -> snapshot['volume_size']；source_volume -> source_volume['size']
  └─ [call] cinder/volume/api.py:218 API.create(context, size, name, description, **kwargs)
       ├─ [guard: 策略] check_policy(context, 'create_from_image' if image_id else 'create')
       ├─ [guard: size] size and (not is_int_like(size) or int(size) <= 0) -> InvalidInput
       ├─ [guard: 组/类型] consistencygroup/group 缺少 volume_type -> InvalidInput；类型不在组内 -> InvalidInput
       ├─ [guard: 源类型] source_volume/snapshot 类型不符且 _retype_is_possible 为假 -> InvalidInput
       ├─ [assemble] availability_zones = list_availability_zones + CONF.storage_availability_zone；metadata 校验
       └─ [flow] cinder/volume/flows/api/create_volume.py:818 get_flow(...).run()
            ├─ ExtractVolumeRequestTask.execute(:416) -> check_exclusive_options / _extract_size / _get_image_metadata / _extract_availability_zone
            ├─ QuotaReserveTask.execute(:619) -> QUOTAS.limit_check(per_volume_gigabytes) + QUOTAS.reserve(volumes=1, gigabytes=size)
            ├─ EntryCreateTask.execute(:516) -> objects.Volume.create() status=creating
            ├─ QuotaCommitTask.execute(:680) -> QUOTAS.commit + is_quota_committed=True
            └─ VolumeCastTask.execute(:790) -> _cast_create_volume(:730)
                 ├─ [if cgroup_id / group_id] request_spec['CG_backend'/'group_backend'] = extract_host(host)
                 ├─ [elif snapshot_id and CONF.snapshot_same_host] source_volume_ref = snapshot.volume
                 ├─ [elif source_volid] source_volume_ref = Volume.get_by_id
                 ├─ [if no source_volume_ref] scheduler_rpcapi.create_volume -> cinder/scheduler/manager.py:175 SchedulerManager.create_volume
                 │    └─ cinder/scheduler/filter_scheduler.py:89 schedule_create_volume
                 │         ├─ [guard] not backend -> NoValidBackend
                 │         ├─ driver.volume_update_db(volume_id, backend.host, backend.cluster_name)
                 │         └─ volume_rpcapi.create_volume(..., allow_reschedule=True)
                 └─ [else 同源直连] volume.host = source_volume_ref.host；volume_rpcapi.create_volume(..., allow_reschedule=False)
                      ↓
RPC -> cinder/volume/manager.py:583 VolumeManager.create_volume
  ├─ [lock] locked_action = "%s-%s" % (snapshot_id/source_volid, delete_snapshot/delete_volume)；COORDINATOR.get_lock
  └─ [flow] cinder/volume/flows/manager/create_volume.py:982 get_flow(...).run()
       ├─ ExtractVolumeRefTask(:208) -> 校验 host
       ├─ OnFailureRescheduleTask(:57) 仅 revert 期生效
       ├─ ExtractVolumeSpecTask(:237) + NotifyVolumeActionTask(create.start)
       ├─ CreateVolumeFromSpecTask(:354) -> driver.create_volume / 镜像下载 status=downloading
       └─ CreateVolumeOnFinishTask(:937) -> status=available, launched_at, 通知 create.end
```

异常短路：`InvalidInput`、`InvalidAvailabilityZone`、`OverQuota`、`NoValidBackend` 分别在准入、AZ 校验、配额与调度阶段终止；taskflow 任一任务抛错触发逆序 `revert`；API 段 `get_flow` 构建失败统一包装为 `CinderException`（`cinder/volume/api.py:342`），manager 段构建失败包装为 `CinderException`（`cinder/volume/manager.py:616`）。

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> **Agent 必读精度**：下表字段、阈值与分支均取自源码真实 `if/else` 与配置项默认值。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| REST 准入 | `VolumeController.create` (`cinder/api/v3/volumes.py:197`) | `req_version.matches(None, "3.12")` 时 `pop('group_id')`；`not uuidutils.is_uuid_like(snapshot_id/source_volid/consistencygroup_id)` | 拒绝流抛 `exc.HTTPBadRequest`；`source_replica` 非空抛 `InvalidInput` (`cinder/api/v3/volumes.py:232`) | 无写入 |
| size 推导 | `VolumeController.create` (`cinder/api/v3/volumes.py:300`) | `size is None and snapshot` -> `snapshot['volume_size']`；`size is None and source_volume` -> `source_volume['size']` | 补 size 后进入业务层；两者皆空则保持 `None` | 无写入 |
| 策略校验 | `API.create` (`cinder/volume/api.py:226`) | `check_policy(context, 'create_from_image' if image_id else 'create')`；flow 内再 `policy.enforce_action(context, ACTION)` (`cinder/volume/flows/api/create_volume.py:423`) | 未授权抛 `PolicyNotAuthorized` | 无写入 |
| size 合法性 | `API.create` (`cinder/volume/api.py:244`) / `_extract_size` (`cinder/volume/flows/api/create_volume.py:140`) | `size and (not strutils.is_int_like(size) or int(size) <= 0)`；`not isinstance(size, six.integer_types) or size <= 0` | 任意命中抛 `InvalidInput` | 无写入 |
| 源尺寸下限 | `_extract_size` (`cinder/volume/flows/api/create_volume.py:148-164`) | `snapshot and size < snapshot.volume_size`；`source_volume and size < source_volume['size']` | 小于源尺寸抛 `InvalidInput`；`not size` 时用源尺寸回填后 `utils.as_int(size)` | 无写入 |
| 源互斥 | `check_exclusive_options` (`cinder/utils.py:88`) | `len([v for k,v in kwargs.items() if v is not None]) > 1`，入参为 `snapshot/imageRef/source_volume` | 多个源同时指定抛 `InvalidInput("May specify only one of ...")` | 无写入 |
| 镜像校验 | `_get_image_metadata` (`cinder/volume/flows/api/create_volume.py:195`) | `image_meta['status'] != 'active'`；`image_size_in_gb = (image_size + GB - 1) // GB > size`；`size < image_meta.get('min_disk', 0)` | 任一命中抛 `InvalidInput`；`image_id is None` 直接返回 `None` | 无写入（调用 glance `show`） |
| 镜像卷类型 | `_get_image_volume_type` (`cinder/volume/flows/api/create_volume.py:234`) | `properties.get('cinder_img_volume_type') is None` -> `None`；否则 `get_volume_type_by_name` | 无该属性时回退 `get_default_volume_type()` (`cinder/volume/flows/api/create_volume.py:446`) | 决定 `volume_type_id` |
| AZ 推导 | `_extract_availability_zone` (`cinder/volume/flows/api/create_volume.py:277`) | 顺序：`group['availability_zone']` -> `snapshot['volume']['availability_zone']` -> `source_volume['availability_zone']` -> `CONF.default_availability_zone` -> `CONF.storage_availability_zone` | 逐层取首个非空值 | 决定请求 AZ |
| AZ 合法性 / fallback | `_extract_availability_zone` (`cinder/volume/flows/api/create_volume.py:318-331`) | `availability_zone not in self.availability_zones` -> `refresh_az = True`；`CONF.allow_availability_zone_fallback`（默认 `False`，`cinder/common/config.py:131`）为真则回退 `default_availability_zone or storage_availability_zone`，否则抛 `InvalidAvailabilityZone` | 回退写 WARNING；否则 API 段 `save_and_reraise_exception` 并强制刷新 AZ 缓存 (`cinder/volume/api.py:362`) | 触发 `list_availability_zones(refresh_cache=True)` |
| 同 AZ 克隆约束 | `_extract_availability_zone` (`cinder/volume/flows/api/create_volume.py:335`) | `CONF.cloned_volume_same_az`（默认 `True`，`cinder/volume/api.py:69`）且 `snap_az and snap_az != availability_zone`；或 `source_vol_az and source_vol_az != availability_zone` | 命中抛 `InvalidInput` | 无写入 |
| 一致性组 / 组类型 | `API.create` (`cinder/volume/api.py:251-273`) | `consistencygroup and not cgsnapshot and not source_cg` 时：`not volume_type` 或 `volume_type.id not in consistencygroup.volume_type_id` -> `InvalidInput`；`group` 同理校验 `group.volume_types` | 拒绝非组内类型 | 无写入 |
| 源卷类型兼容 | `API.create` (`cinder/volume/api.py:275-294`) | `source_volume and volume_type and volume_type.id != source_volume.volume_type_id and not _retype_is_possible(...)`；snapshot 分支同理 | 抛 `InvalidInput` | 无写入 |
| 单卷上限配额 | `QuotaReserveTask.execute` (`cinder/volume/flows/api/create_volume.py:619`) | `QUOTAS.limit_check(project_id, per_volume_gigabytes=size)`；driver 判定 `quotas[key] >= 0 and quotas[key] < val` (`cinder/quota.py:325`) | 抛 `OverQuota` 后转换为 `VolumeSizeExceedsLimit` (`cinder/exception.py:632`) | 无写入 |
| 计数配额预留 | `QuotaReserveTask.execute` (`cinder/volume/flows/api/create_volume.py:629`) | `reserve_opts = {'volumes': 1, 'gigabytes': size}` + `QUOTAS.reserve` (`cinder/quota.py:990`)；超限 `OverQuota` 交 `process_reserve_over_quota` (`cinder/quota_utils.py:250`) | 映射为 `VolumeSizeExceedsAvailableQuota`、`VolumeLimitExceeded` 或 `UnexpectedOverQuota` | 生成 reservation UUID |
| 落地与提交 | `EntryCreateTask` (`cinder/volume/flows/api/create_volume.py:516`) / `QuotaCommitTask` (`cinder/volume/flows/api/create_volume.py:680`) | `status='creating'`、`attach_status=DETACHED`；`QUOTAS.commit` 后置 `optional_args['is_quota_committed']=True` | 失败进入 revert 链 | 卷记录 + 配额占用 |
| Cast 路由 | `VolumeCastTask._cast_create_volume` (`cinder/volume/flows/api/create_volume.py:730`) | `cgroup_id` -> 注入 `CG_backend`；`group_id` -> `group_backend`；`elif snapshot_id and CONF.snapshot_same_host`（默认 `True`，`cinder/volume/api.py:65`）-> `source_volume_ref = snapshot.volume`；`elif source_volid` -> 取源卷 | 有 `source_volume_ref` 则绕过 scheduler，`allow_reschedule=False`；否则 `scheduler_rpcapi.create_volume` | 写 `volume.host`、`cluster_name`、`scheduled_at` |
| 调度选后端 | `FilterScheduler.schedule_create_volume` (`cinder/scheduler/filter_scheduler.py:89`) | `not backend` -> `NoValidBackend`；成功则 `driver.volume_update_db` + `filter_properties.pop('context')` + `volume_rpcapi.create_volume(allow_reschedule=True)` | 无 weigh 后端即拒绝 | 更新 `host`/`cluster_name` |
| 重试次数门禁 | `FilterScheduler._max_attempts/_populate_retry` (`cinder/scheduler/filter_scheduler.py:210-267`) | `CONF.scheduler_max_attempts` 默认 `3` (`cinder/scheduler/driver.py:35`)；`< 1` -> `InvalidParameterValue`；`== 1` 禁用重试；`retry['num_attempts'] += 1`；`num_attempts > max_attempts` -> `NoValidBackend` | 超限终止重调度 | 写 `filter_properties['retry']` |
| 重调度开关 | `get_flow` (`cinder/volume/flows/manager/create_volume.py:1021`) | `do_reschedule = allow_reschedule and request_spec and retry` | 为假时 `OnFailureRescheduleTask.revert` 仅 `error_out` | 决定失败后是否重试 |
| 不可重调度异常 | `OnFailureRescheduleTask.__init__` (`cinder/volume/flows/manager/create_volume.py:80`) | `failure.check(*no_reschedule_types)`，含 `ImageCopyFailure`、`MetadataCopyFailure/CreateFailure/UpdateFailure`、`VolumeNotFound`、`SnapshotNotFound`、`VolumeTypeNotFound`、`ImageUnacceptable`、`ImageTooBig` | 命中即 `error_out` 并返回 `False` | 卷置 `error` |
| 并发锁 | `VolumeManager.create_volume` (`cinder/volume/manager.py:624-650`) | `snapshot_id` -> `locked_action="%s-delete_snapshot"`；`source_volid` -> `"%s-delete_volume"`；`COORDINATOR.get_lock(locked_action)` | 无锁直接 `_run_flow()` | 阻止源被并发删除 |
| 容量记账 | `VolumeManager.create_volume` (`cinder/volume/manager.py:651-667`) | `flow_engine.storage.fetch('refreshed')` 抛 `tfe.NotFound` 时读 `get_revert_result(...OnFailureRescheduleTask...)`；`not rescheduled` -> `_update_allocated_capacity(volume)` | 已重调度则跳过记账，避免重复累加 | 更新后端 allocated_capacity |
| 收尾状态 | `CreateVolumeOnFinishTask.execute` (`cinder/volume/flows/manager/create_volume.py:955-960`) | `status_translation.get(volume_spec['status'], 'available')`，`migration_target_creating` -> `migration_target` | `status=available`、`launched_at=utcnow()`；`CinderException` 仅记日志 | 写库 + `create.end` 通知 |

## 3. 实体状态机（Entity State Machine）

```mermaid
stateDiagram-v2
    [*] --> creating: EntryCreateTask 落库
    creating --> downloading: 镜像源下载
    creating --> available: 普通源直接创建
    downloading --> available: CreateVolumeOnFinishTask
    creating --> rescheduling: 可重调度异常且未超限
    rescheduling --> creating: scheduler 重新选中后端
    rescheduling --> error: 超过最大尝试次数
    creating --> error: 不可重调度异常或流回滚
    available --> [*]
    error --> [*]
```

- **不可违反的业务不变量**：卷数据库记录只能由 `EntryCreateTask.execute` (`cinder/volume/flows/api/create_volume.py:516`) 以 `status=creating` 创建；任何失败路径必须经 taskflow `revert` 链把卷置于 `error`（`common.error_out`，`cinder/volume/flows/manager/create_volume.py:181`）或彻底销毁，禁止遗留 `creating` 悬态；只有 `CreateVolumeOnFinishTask.execute` (`cinder/volume/flows/manager/create_volume.py:955`) 能把状态推进到 `available`。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 配额超限导致无谓落库 | `QUOTAS.limit_check` / `reserve` 抛 `OverQuota` (`cinder/volume/flows/api/create_volume.py:619-639`) | `QuotaReserveTask` 排在 `EntryCreateTask` 之前，失败即短路，不产生卷记录 |
| 落库后任意后续任务失败 | `EntryCreateTask.revert` 判 `isinstance(result, ft.Failure)` (`cinder/volume/flows/api/create_volume.py:578`) | `result` 为 `Failure` 时不销毁；`is_quota_committed=True` 时跳过；否则 `volume.destroy()`，`CinderException` 仅记日志 |
| 配额预留后回滚 | `QuotaReserveTask.revert` (`cinder/volume/flows/api/create_volume.py:641-659`) | `is_quota_committed` 为假时 `QUOTAS.rollback(context, reservations)`，已提交则不可回滚 |
| 配额提交后失败补偿 | `QuotaCommitTask.revert` (`cinder/volume/flows/api/create_volume.py:687-706`) | 以 `volumes=-1, gigabytes=-volume['size']` 反向 `reserve` 并 `commit`，吸收已占用额度 |
| 进程被杀导致配额悬挂 | `QuotaReserveTask` 类注释 (`cinder/volume/flows/api/create_volume.py:605-611`) | 源码明示 reserve/commit 间崩溃将遗留配额，需升级前排空在途请求，无自动补偿 |
| 广播阶段失败 | `VolumeCastTask.revert` (`cinder/volume/flows/api/create_volume.py:804-815`) | `common.restore_source_status` 恢复源卷状态 + `common.error_out(volume)` 置新卷为 `error` |
| 快照/源卷并发删除 | `COORDINATOR.get_lock(locked_action)` (`cinder/volume/manager.py:649`) | 以 `<id>-delete_snapshot` / `<id>-delete_volume` 为锁键串行化创建与删除 |
| 请求 AZ 未命中缓存 | `InvalidAvailabilityZone` (`cinder/volume/api.py:362-365`) 或 `refresh_az=True` (`cinder/volume/api.py:356`) | `excutils.save_and_reraise_exception` 原样抛出并 `refresh_cache=True` 重建 AZ 缓存 |
| 后端创建失败需换后端 | `OnFailureRescheduleTask.revert` (`cinder/volume/flows/manager/create_volume.py:172-205`) | `_pre_reschedule` 清空 `host` 并刷新 `scheduled_at`；`_reschedule` 透传 `filter_properties['retry']`；`_post_reschedule` 尽力 `driver.delete_volume` 清理本地残留 |
| 重调度次数耗尽 | `retry['num_attempts'] > max_attempts` (`cinder/scheduler/filter_scheduler.py:262`) | 抛 `NoValidBackend`，manager 侧因不可再调度走 `error_out` |
| 无源直连创建关闭重试 | `allow_reschedule=False` (`cinder/volume/flows/api/create_volume.py:788`) | `do_reschedule` 为假，失败直接 `error_out` 而非重调度 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数与权限入口：`cinder/api/v3/volumes.py:197`、`cinder/volume/api.py:226`；REST 契约见 [`contracts/api-reference.md`](../contracts/api-reference.md) 与 [`business/index.md`](index.md)。
  2. 校验与字典拼装：`cinder/volume/flows/api/create_volume.py:140`（size）、`:195`（image）、`:277`（AZ）、`:730`（cast 路由）；镜像契约见 [`integrations/downstream/glance.md`](../integrations/downstream/glance.md)。
  3. 配额阈值与异常映射：`cinder/quota.py:962`、`cinder/quota_utils.py:250`、`cinder/exception.py:632`；错误字典须同步更新。
  4. 状态机与实体字段：`cinder/volume/flows/manager/create_volume.py:955`、`cinder/volume/manager.py:583`；实体模型见 [`business/domain-models/index.md`](domain-models/index.md) 与 [`architecture/volume-service.md`](../architecture/volume-service.md)。
  5. 重调度与并发：`cinder/scheduler/filter_scheduler.py:210`、`cinder/scheduler/manager.py:175`、`cinder/volume/flows/manager/create_volume.py:57`；改动 `retry` 结构须同步 manager 与 scheduler 两侧。
  6. 必跑流程闭环回归单测：`python -m cinder.tests.unit.test_volume`、`python -m cinder.tests.unit.scheduler.test_filter_scheduler`、`python -m cinder.tests.unit.volume.test_volume`。

- **隐式陷阱**：`QuotaReserveTask` 构建时的 `raw_size` 与 `size` 经 `rebind` 改名 (`cinder/volume/flows/api/create_volume.py:838`)，新增入参必须同时更新 `requires` 集合；`CONF.allow_availability_zone_fallback` 默认 `False`，回退分支仅在显式开启时触发；`snapshot_same_host`、`cloned_volume_same_az` 默认均为 `True`，关闭会改变调度路径与卷落点；`per_volume_gigabytes` 为 `-1` 表示无上限，配额 driver 只在 `quotas[key] >= 0` 时判定超限。
