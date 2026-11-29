---
kind: workflow
scope: WF-03
status: draft
origin: generated
source_paths: [cinder/api/v3/snapshots.py, cinder/api/v2/snapshots.py, cinder/api/v3/volumes.py, cinder/volume/api.py, cinder/volume/manager.py, cinder/volume/driver.py, cinder/objects/snapshot.py, cinder/objects/fields.py, cinder/quota.py, cinder/common/config.py, cinder/exception.py]
symbols: [SnapshotsController.create, SnapshotsController.delete, VolumesController.revert, API.create_snapshot, API._create_snapshot, API.create_snapshot_in_db, API.create_snapshot_force, API.delete_snapshot, API.revert_to_snapshot, VolumeManager.create_snapshot, VolumeManager.delete_snapshot, VolumeManager.revert_to_snapshot, VolumeManager._revert_to_snapshot_generic, VolumeDriver.create_snapshot, VolumeDriver.delete_snapshot, VolumeDriver.revert_to_snapshot, Snapshot.conditional_update]
upstream: [business/index.md]
downstream: [architecture/volume-service.md, business/domain-models/index.md]
---

# `WF-03 · 卷快照生命周期（创建 / 删除 / 回滚）`

REST 请求经 v2/v3 controller 进入 `cinder/volume/api.py` (`API`) 做准入、配额与状态守卫，再经 `volume_rpcapi` 异步落到 `cinder/volume/manager.py` (`VolumeManager`) 调用后端驱动；三条链路最终分别把 `Snapshot` 对象推进到 `available`、`deleted` 或回到 `available`，并同步配额与 workers 表。v3 入口 `cinder/api/v3/snapshots.py:31` (`SnapshotsController`) 继承 v2 controller，仅覆写过滤选项（`cinder/api/v3/snapshots.py:36-39` (`_get_snapshot_filter_options`)）与列表视图（`cinder/api/v3/snapshots.py:70` (`_items`)），create/delete 动作直接复用 v2 实现；服务装配见 [`../architecture/volume-service.md`](../architecture/volume-service.md)，对象模型见 [`../architecture/data-and-adapter.md`](../architecture/data-and-adapter.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
创建链：
POST /v3/snapshots -> `cinder/api/v2/snapshots.py:113` (`SnapshotsController.create`)
  ├─ [准入] :124-127 缺 volume_id -> HTTPBadRequest(400)
  ├─ [准入] :129 `cinder/volume/api.py:636` (`API.get_volume`) -> get_by_id
  ├─ [force 解析] :130 force=snapshot.get('force',False); :139 bool_from_string(strict=True) -> ValueError -> InvalidParameterValue
  ├─ [分流] :145-158 force=True -> `cinder/volume/api.py:1024` (`API.create_snapshot_force`) ; else -> `cinder/volume/api.py:1013` (`API.create_snapshot`)
  ├─ [编排] `cinder/volume/api.py:809` (`API._create_snapshot`)
  │    ├─ :814 volume.assert_not_frozen()
  │    ├─ :815-818 `cinder/volume/api.py:823` (`API.create_snapshot_in_db`)
  │    │    ├─ :829 check_policy(context,'create_snapshot',volume)
  │    │    ├─ :831-850 守卫 无 host / maintenance / _is_volume_migrating / status 以 replica_ 开头 -> InvalidVolume
  │    │    ├─ :852 (not force) and status != 'available' -> InvalidVolume（in-use 卷需 force）
  │    │    ├─ :859-874 配额按 no_snapshot_gb_quota 选 reserve_opts；OverQuota -> process_reserve_over_quota
  │    │    └─ :885-895 objects.Snapshot(status=creating,progress='0%').create()
  │    └─ :819 volume_rpcapi.create_snapshot -> `cinder/volume/manager.py:1001` (`VolumeManager.create_snapshot`)
  │         ├─ :1000 @objects.Snapshot.set_workers ; :1012 utils.require_driver_initialized
  │         ├─ :1018 `cinder/volume/driver.py:2136` (`VolumeDriver.create_snapshot`) -> model_update 可选
  │         ├─ :1029-1046 bootable -> db.volume_glance_metadata_copy_to_snapshot
  │         └─ :1048-1050 status=available, progress='100%'
  └─ [返回] :161 ViewBuilder.detail，HTTP 202

删除链：
DELETE /v3/snapshots/{id} -> `cinder/api/v2/snapshots.py:58` (`SnapshotsController.delete`)
  ├─ :65 `cinder/volume/api.py:625` (`API.get_snapshot`) -> objects.Snapshot.get_by_id -> SnapshotNotFound
  ├─ :66 `cinder/volume/api.py:1034` (`API.delete_snapshot`)
  │    ├─ :1033 wrap_check_policy -> check_policy('delete_snapshot')
  │    ├─ :1036-1037 not unmanage_only -> snapshot.assert_not_frozen()
  │    ├─ :1040-1045 expected={cgsnapshot_id:None, group_snapshot_id:None}；not force 追加 status∈(available,error)
  │    ├─ :1047-1049 values.status=deleting；unmanage_only=True -> unmanaging
  │    ├─ :1050 `cinder/objects/snapshot.py:32` (`Snapshot.conditional_update`) CAS 更新；失败 -> InvalidSnapshot
  │    └─ :1059 volume_rpcapi.delete_snapshot -> `cinder/volume/manager.py:1058` (`VolumeManager.delete_snapshot`)
  │         ├─ :1057 @coordination.synchronized('{snapshot.id}-{f_name}') 分布式互斥
  │         ├─ :1079-1082 unmanage -> `cinder/volume/driver.py:2099` (`ManageableSnapshotsVD.unmanage_snapshot`)；否则 `cinder/volume/driver.py:2140` (`VolumeDriver.delete_snapshot`)
  │         ├─ :1083-1088 SnapshotIsBusy -> status=available 后 return（可重试）
  │         ├─ :1089-1092 其他异常 -> status=error_deleting
  │         ├─ :1097-1111 配额回收 snapshots:-1 与 gigabytes:-volume_size
  │         └─ :1116-1117 glance 元数据删除 + snapshot.destroy()
  └─ [返回] :68 webob.Response(202)

回滚链：
POST /v3/volumes/{id}/action body={"revert":{"snapshot_id":...}} -> `cinder/api/v3/volumes.py:166-168` (`VolumesController.revert`，api_version 3.40 / @wsgi.action('revert'))
  ├─ :172-179 assert_valid_body + get_latest_snapshot；VolumeSnapshotNotFound -> HTTPBadRequest
  ├─ :181-185 snapshot_id 为空或 != latest.id -> HTTPBadRequest
  ├─ :190 `cinder/volume/api.py:368` (`API.revert_to_snapshot`)
  │    ├─ :371-376 volume.update_single_status_where('reverting','available') 失败 -> InvalidVolume
  │    ├─ :377-383 snapshot.update_single_status_where(restoring,available) 失败 -> InvalidSnapshot
  │    └─ :385 volume_rpcapi.revert_to_snapshot -> `cinder/volume/manager.py:924` (`VolumeManager.revert_to_snapshot`)
  │         ├─ :938 `_create_backup_snapshot` (:902) -> 再次走 `cinder/volume/manager.py:1001` (`create_snapshot`)
  │         ├─ :939 `cinder/volume/manager.py:888` (`_revert_to_snapshot`)
  │         │    ├─ :894 `cinder/volume/driver.py:2158` (`VolumeDriver.revert_to_snapshot`)
  │         │    └─ :895-898 捕获 NotImplementedError / AttributeError -> `cinder/volume/manager.py:855` (`_revert_to_snapshot_generic`)
  │         │         ├─ :871 `cinder/volume/driver.py:1276` (`_create_temp_volume_from_snapshot`)
  │         │         ├─ :873 _copy_volume_data 临时卷 -> 原卷
  │         │         └─ :874-875 driver.delete_volume(temp_vol) + temp_vol.destroy()
  │         ├─ :940-969 异常 -> volume:reverting→error，snapshot:restoring→available，保留 backup 快照
  │         └─ :971-994 volume:reverting→available，snapshot:restoring→available，delete_snapshot(backup,handle_quota=False)
  └─ :191-194 InvalidVolume/InvalidSnapshot -> HTTPConflict(409)；VolumeSizeExceedsAvailableQuota -> HTTPForbidden(403)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> 下表取自源码真实 `if/else`、枚举与配置默认值，禁止以概括代替精确条件。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| v3 入口差异 | `SnapshotsController._get_snapshot_filter_options` (`cinder/api/v3/snapshots.py:36-39`) | 允许过滤键集合 `('status','volume_id','name','metadata')`；`req_version.matches(None,"3.21")` 时 `filters.pop('metadata')`（`cinder/api/v3/snapshots.py:61-62`） | v3.21 及以下不再按 metadata 过滤，调用 `utils.remove_invalid_filter_options` 剔除非法键 | 无写入；`req.cache_db_snapshots` 仅缓存 |
| force 解析 | `SnapshotsController.create` (`cinder/api/v2/snapshots.py:130-143`) | `force = snapshot.get('force', False)`；`strutils.bool_from_string(force, strict=True)` 抛 `ValueError` | 非法布尔值 -> `InvalidParameterValue`；`force=True` 走 `create_snapshot_force`，否则 `create_snapshot` | 尚未写库 |
| in-use 卷需 force | `API.create_snapshot_in_db` (`cinder/volume/api.py:852-857`) | `(not force) and volume['status'] != "available"` | 拒绝并抛 `InvalidVolume`；`force=True` 时跳过该守卫，允许 in-use 卷创建 | 无写入 |
| 创建前置守卫 | `API.create_snapshot_in_db` (`cinder/volume/api.py:831-850`) | `not volume.host` / `volume['status']=='maintenance'` / `self._is_volume_migrating(volume)` / `volume['status'].startswith('replica_')` | 任一命中 -> `InvalidVolume`；禁止为从副本或未调度卷打快照 | 无写入 |
| 快照数量配额 | `API.create_snapshot_in_db` (`cinder/volume/api.py:859-874`)；`QUOTAS` (`cinder/quota.py:42-44`, `cinder/quota.py:1138`) | `quota_snapshots` 默认 `10`，`quota_gigabytes` 默认 `1000`；`reserve_opts={'snapshots':1}` 或追加 `'gigabytes':volume['size']`；`OverQuota` -> `process_reserve_over_quota(resource='snapshots')` | 超额拒绝创建；预留成功进入 DB 写库 | QUOTAS.reserve 记录预留，写库后 commit |
| 快照 GB 配额开关 | `no_snapshot_gb_quota` (`cinder/common/config.py:174-176`) | `BoolOpt` 默认 `False`；`True` 时创建仅占 `snapshots`，删除仅回收 `snapshots:-1`（`cinder/volume/api.py:861-865`, `cinder/volume/manager.py:1098-1104`） | 默认快照同时计入 `snapshots` 与 `gigabytes` | 决定 reserve_opts 字典 Key |
| 删除 status 守卫 | `API.delete_snapshot` (`cinder/volume/api.py:1040-1050`) | `expected={'cgsnapshot_id':None,'group_snapshot_id':None}`；`not force` 时追加 `status∈(available,error)`；`conditional_update` 返回 False -> `InvalidSnapshot`（`cinder/exception.py:192`） | 属于组快照或状态不符时拒绝；`force=True` 跳过 status 条件但 `cgsnapshot_id/group_snapshot_id` 条件始终生效 | 命中后 status 置 `deleting`（或 `unmanaging`） |
| force 删除语义 | `API.delete_snapshot` (`cinder/volume/api.py:1033-1037`) | `wrap_check_policy` 先校验 `volume:delete_snapshot`；`not unmanage_only` 时仍执行 `assert_not_frozen()`；force 只绕过 status 条件 | force 不绕过 policy、不绕过 frozen、不绕过组归属校验 | 条件更新成功后才下发 RPC |
| 删除驱动忙 | `VolumeManager.delete_snapshot` (`cinder/volume/manager.py:1083-1088`) | 捕获 `exception.SnapshotIsBusy`（`cinder/exception.py:432-434`，存在依赖卷） | 不抛异常，status 重置 `available` 并 return，可由上层重试 | 配额与 DB 行保留 |
| 回滚前后置守卫 | `API.revert_to_snapshot` (`cinder/volume/api.py:371-383`) | `volume.update_single_status_where('reverting','available')` 与 `snapshot.update_single_status_where(restoring,available)` 必须同时成功 | 卷非 available -> `InvalidVolume`；快照非 available -> `InvalidSnapshot` | 两个对象先各自 CAS 占用中间态 |
| 回滚 backend 支持判定 | `_revert_to_snapshot` (`cinder/volume/manager.py:893-898`)；`VolumeDriver.revert_to_snapshot` (`cinder/volume/driver.py:2158-2167`) | 驱动基类默认 `raise NotImplementedError`；仅捕获 `(NotImplementedError, AttributeError)` 才降级 `_revert_to_snapshot_generic`；其他后端异常不降级 | 支持则该驱动内部完成回滚；缺失方法则走临时卷拷贝；后端抛其他异常进入最外层补偿 | 降级路径额外创建并删除临时卷 |
| 回滚最新快照校验 | `VolumesController.revert` (`cinder/api/v3/volumes.py:172-185`) | `snapshot_id is None or snapshot_id != l_snap.id` -> `HTTPBadRequest`；无快照 -> `VolumeSnapshotNotFound` -> `HTTPBadRequest` | 只允许回滚到卷的最新快照 | 尚未写库 |

## 3. 实体状态机与合法迁移约束（如涉及有状态实体）

`SnapshotStatus` 枚举与 `SnapshotStatusField` 定义于 `cinder/objects/fields.py:119-136`，快照对象字段 `status` 绑定该字段（`cinder/objects/snapshot.py:56`）；对象版本兼容在 `cinder/objects/snapshot.py:123-135` 将 1.3/1.4/1.5 新增状态回退为旧值。

```mermaid
stateDiagram-v2
    [*] --> creating: "写库 status=creating cinder/volume/api.py:885"
    creating --> available: "驱动创建成功 cinder/volume/manager.py:1048"
    creating --> error: "驱动异常 cinder/volume/manager.py:1025"
    creating --> error: "bootable 元数据复制失败 cinder/volume/manager.py:1044"
    available --> deleting: "conditional_update cinder/volume/api.py:1047"
    error --> deleting: "force 跳过 status 条件 cinder/volume/api.py:1043"
    available --> unmanaging: "unmanage_only cinder/volume/api.py:1049"
    deleting --> deleted: "destroy 落库 cinder/volume/manager.py:1117"
    deleting --> error_deleting: "驱动删除异常 cinder/volume/manager.py:1091"
    deleting --> available: "SnapshotIsBusy cinder/volume/manager.py:1086"
    available --> restoring: "回滚守卫 cinder/volume/api.py:377"
    restoring --> available: "回滚成功或失败回退 cinder/volume/manager.py:981"
    restoring --> error: "失败回退未命中 cinder/volume/manager.py:960"
```

- **不可违反的业务不变量**：删除只允许从 `available`/`error` 发起且必须排除组快照，由 `cinder/volume/api.py:1040-1050` (`conditional_update`) 的 CAS 条件保证；回滚只允许卷 `available`、快照 `available`，由 `cinder/volume/api.py:371-383` 的 `update_single_status_where` 保证；状态取值只能落在 `cinder/objects/fields.py:131-132` 的 `SnapshotStatus.ALL` 元组内。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 同一快照并发删除 | `@coordination.synchronized('{snapshot.id}-{f_name}')` (`cinder/volume/manager.py:1057`) | 以快照 ID 加函数名做分布式互斥，重复请求串行化 |
| 删除重复提交 / 状态漂移 | `snapshot.conditional_update(values, expected)` 返回 False (`cinder/volume/api.py:1050-1057`) | 抛 `InvalidSnapshot`，不重复下发 RPC，避免双删 |
| 创建写库或配额提交失败 | `except Exception` + `excutils.save_and_reraise_exception` (`cinder/volume/api.py:899-906`) | 已建对象 `snapshot.destroy()`，随后 `QUOTAS.rollback(context, reservations)` |
| 批量快照部分失败 | `except Exception` (`cinder/volume/api.py:929-943`) | 遍历 `snapshot_list` 逐个 `destroy()` 并统一回滚预留 |
| 驱动未初始化 | `utils.require_driver_initialized(self.driver)` (`cinder/volume/manager.py:1012`, `cinder/volume/manager.py:1072`) | 异常被捕获后创建置 `error`、删除置 `error_deleting`，不残留半完成对象 |
| bootable 卷元数据复制失败 | `GlanceMetadataNotFound` 忽略；其他 `CinderException` (`cinder/volume/manager.py:1033-1046`) | 前者视为非镜像来源正常跳过；后者置 `error` 并抛 `MetadataCopyFailure` |
| 删除受阻于依赖卷 | `except exception.SnapshotIsBusy` (`cinder/volume/manager.py:1083-1088`) | status 回 `available`，配额与 DB 行均保留，等待依赖解除后重试 |
| 删除配额回收异常 | `except Exception` (`cinder/volume/manager.py:1112-1115`) | `reservations=None` 仅记日志，不阻断元数据删除与 `snapshot.destroy()` |
| 回滚中途失败 | `except Exception` (`cinder/volume/manager.py:940-969`) | `reverting→error`、`restoring→available`，保留 `backup_snapshot` 供人工恢复 |
| 临时卷拷贝失败 | `except Exception` (`cinder/volume/manager.py:876-886`) | 仅当 `temp_vol.status=='available'` 时 `driver.delete_volume` + `destroy()` |
| 回滚结束状态回写失败 | `update_single_status_where` 返回 False (`cinder/volume/manager.py:971-991`) | 抛 `BadResetResourceStatus` 要求人工重置，不静默成功 |
| 清理 worker 行 | `@objects.Snapshot.set_workers` (`cinder/objects/cleanable.py:183-209`) | 函数进入前 `set_worker()` 写 workers 表，`finally` 无条件清除，异常路径同样清理 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改 force 守卫与 policy 时必查联动点**：
  1. 入向参数：`cinder/api/v2/snapshots.py:130-158` 的 force 解析与 `create_snapshot_force` 分流；force 删除入口 `cinder/api/contrib/admin_actions.py:294` 不变。
  2. 业务守卫：`cinder/volume/api.py:852-857`（创建 in-use）与 `cinder/volume/api.py:1040-1050`（删除 status/CAS）；策略动作名由 `cinder/volume/api.py:105-119` (`check_policy`) 统一为 `volume:<action>`，需同步 `etc/cinder/policy.json`。
  3. 状态枚举：`cinder/objects/fields.py:119-136` 与 `cinder/objects/snapshot.py:123-135` 的 `obj_make_compatible` 回退映射必须成对修改，视图层 `cinder/api/v3/views/snapshots.py` 同步展示。

- **修改快照配额时必查联动点**：
  1. 配置源 `cinder/common/config.py:174-176` (`no_snapshot_gb_quota`) 与 `cinder/quota.py:42-54` 默认值、`cinder/quota.py:1138` 资源注册。
  2. 预留与回收四处对称：`cinder/volume/api.py:861-865`、`cinder/volume/api.py:970-974`、`cinder/volume/manager.py:1098-1104`、`cinder/db/sqlalchemy/api.py:348`。
  3. 回滚链 `cinder/volume/manager.py:992-994` 传 `handle_quota=False`，恢复快照不重复占额，勿改为默认。

- **修改回滚能力时必查联动点**：
  1. 驱动抽象 `cinder/volume/driver.py:2158-2167` 的默认 `NotImplementedError` 是降级判定的前提；后端实现签名需保持一致。
  2. 临时卷路径 `cinder/volume/driver.py:1276-1291` 与 `cinder/volume/manager.py:855-886` 的清理条件强耦合。
  3. API 版本门禁 `cinder/api/v3/volumes.py:166-167`（3.40 / `@wsgi.action('revert')`）与错误映射 `cinder/api/v3/volumes.py:191-194` 需同步。
  4. `snapshot_same_host` / `cloned_volume_same_az` 定义在 `cinder/volume/api.py:65-72`，消费方在 `cinder/volume/flows/api/create_volume.py:335` 与 `cinder/volume/flows/api/create_volume.py:753-756`，变更调度约束时须一并核对。

- **必跑回归单测**：`python -m unittest cinder.tests.unit.api.v3.test_snapshots cinder.tests.unit.api.v3.test_volumes cinder.tests.unit.volume.test_snapshot cinder.tests.unit.objects.test_snapshot`。下游系统契约见 [`../integrations/downstream/nova.md`](../integrations/downstream/nova.md) 与 [`../integrations/downstream/glance.md`](../integrations/downstream/glance.md)。
