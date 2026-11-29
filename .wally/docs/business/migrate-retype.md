---
kind: workflow
scope: WF-05
status: draft
origin: generated
source_paths: [cinder/volume/api.py, cinder/volume/manager.py, cinder/scheduler/manager.py, cinder/scheduler/filter_scheduler.py, cinder/volume/rpcapi.py, cinder/scheduler/rpcapi.py, cinder/exception.py]
symbols: [API.migrate_volume, API.migrate_volume_completion, API.retype, API._extend, API.extend_attached_volume, API._retype_is_possible, VolumeManager.migrate_volume, VolumeManager._migrate_volume_generic, VolumeManager._clean_temporary_volume, VolumeManager.migrate_volume_completion, VolumeManager.extend_volume, VolumeManager.retype, SchedulerManager.migrate_volume, SchedulerManager.retype, SchedulerManager.extend_volume, FilterScheduler.find_retype_backend, FilterScheduler._max_attempts, FilterScheduler._populate_retry]
upstream: [business/index.md]
downstream: [architecture/scheduler.md, business/domain-models/index.md]
---

# `WF-05 · 卷迁移、改型与扩容工作流`

本工作流覆盖三类对既有卷的在线变更：迁移（`migrate_volume`，换 host/cluster）、改型（`retype`，换 volume type）与扩容（`extend` / `extend_attached_volume`，增大 size）。三者均由 `cinder/volume/api.py` 的 API 层发起，经 scheduler RPC 选后端，再由 `cinder/volume/manager.py` 在卷宿主上执行；迁移与需迁移的改型通过临时卷拷贝 + completion 交换记录完成，落盘产物是 `migration_status` / `status` / `previous_status` / `size` / `volume_type_id` 的原子更新，以及 Nova 侧附加卷的 detach/attach 或 extend 调用。整体为异步形态，API 只做准入与条件更新，真正动作在 RPC 目标端完成。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
[链 A] migrate_volume —— 迁移
  API.migrate_volume (cinder/volume/api.py:1412-1536)
    ├─ [准入] Service.get_by_id(is_up=True, disabled=False, backend_match_level='pool') -> fail: InvalidHost (cinder/volume/api.py:1427-1435)
    ├─ [条件更新] volume.conditional_update(expected=AVAILABLE_MIGRATION_STATUS + 无快照/无复制/无组 + 目标不同) -> fail: InvalidVolume (cinder/volume/api.py:1440-1478)
    ├─ [RPC 扇出 1] scheduler_rpcapi.migrate_volume(..., force_copy, request_spec) (cinder/volume/api.py:1489-1493)
    │    └─ SchedulerManager.migrate_volume -> driver.backend_passes_filters -> fail: NoValidBackend (cinder/scheduler/manager.py:207-236)
    │         └─ [RPC 扇出 2] volume_rpcapi.migrate_volume(context, volume, tgt_backend, force_copy) (cinder/scheduler/manager.py:234-236)
    │              └─ VolumeManager.migrate_volume (cinder/volume/manager.py:2283-2342)
    │                   ├─ [快路径] not force_host_copy and new_type_id is None -> driver.migrate_volume；moved=True -> 'success' (cinder/volume/manager.py:2305-2321)
    │                   └─ [generic] VolumeManager._migrate_volume_generic (cinder/volume/manager.py:2005-2097)
    │                        ├─ 建临时卷 Volume(status='creating', migration_status='target:' % volume.id) -> rpcapi.create_volume(allow_reschedule=False) (cinder/volume/manager.py:2021-2032)
    │                        ├─ 等待 available，超时 migration_create_volume_timeout_secs -> _clean_temporary_volume(clean_db_only=True) -> VolumeMigrationFailed (cinder/volume/manager.py:2034-2054)
    │                        ├─ [无附加] before_volume_copy -> _copy_volume_data -> after_volume_copy -> migrate_volume_completion(error=False) (cinder/volume/manager.py:2070-2081)
    │                        └─ [in-use] nova_api.update_server_volume -> Nova 回调 completion (cinder/volume/manager.py:2082-2090)
    │                             └─ VolumeManager.migrate_volume_completion (cinder/volume/manager.py:2138-2281)
    │                                  ├─ error=True -> delete_volume(new_volume) + migration_status='error' + status=orig (cinder/volume/manager.py:2162-2171)
    │                                  └─ ok -> 'completing' -> update_migrated_volume -> finish_volume_migration -> 'success' (cinder/volume/manager.py:2173-2221)
    └─ API.migrate_volume_completion 校验 migration_status == 'target:%s' % volume.id -> volume_rpcapi.migrate_volume_completion (cinder/volume/api.py:1498-1534)

[链 B] retype —— 改型
  API.retype (cinder/volume/api.py:1551-1634)
    ├─ [准入] migration_policy ∈ ('on-demand','never')，否则 InvalidInput；get_by_name_or_id 取 vol_type (cinder/volume/api.py:1553-1568)
    ├─ [判定] API._retype_is_possible -> 加密变更 / backend 名匹配判定 (cinder/volume/api.py:177-205)
    ├─ [配额与条件更新] get_volume_type_reservation + conditional_update -> fail: InvalidVolume (cinder/volume/api.py:1573-1621)
    └─ [RPC] scheduler_rpcapi.retype(..., request_spec) (cinder/volume/api.py:1630-1632)
         └─ SchedulerManager.retype (cinder/scheduler/manager.py:244-296)
              ├─ [默认] migration_policy 为空 -> 'never' (cinder/scheduler/manager.py:274-277)
              └─ driver.find_retype_backend = FilterScheduler.find_retype_backend (cinder/scheduler/filter_scheduler.py:132-180)
                   ├─ backend_id 精确命中 -> 返回当前后端（原地改型）
                   ├─ 无 pool 的 legacy 同 host 不同 pool -> 放行（即使 'never'）
                   ├─ 'never' 且未命中 -> NoValidBackend
                   └─ 'on-demand' -> _choose_top_backend（可跨 host）
              └─ [RPC] volume_rpcapi.retype(..., new_type_id, tgt_backend, migration_policy, reservations, old_reservations) (cinder/scheduler/manager.py:292-296)
                   └─ VolumeManager.retype (cinder/volume/manager.py:2590-2756)
                        ├─ volume_types_diff 全等 -> retyped=True 原地提交 (cinder/volume/manager.py:2652-2658)
                        ├─ 同后端且无 encryption diff -> driver.retype (cinder/volume/manager.py:2672-2697)
                        └─ 不可原地 -> 'never': VolumeMigrationFailed；否则 migration_status='starting' -> self.migrate_volume (cinder/volume/manager.py:2701-2735)

[链 C] extend —— 扩容
  API.extend / API.extend_attached_volume (cinder/volume/api.py:1400-1409)
    └─ API._extend (cinder/volume/api.py:1303-1398)
         ├─ [准入] size_increase>0，否则 InvalidInput；conditional_update expected 'available'/'in-use' -> fail: InvalidVolume (cinder/volume/api.py:1320-1335)
         ├─ [配额] QUOTAS.limit_check + QUOTAS.reserve -> fail: VolumeSizeExceedsLimit / VolumeSizeExceedsAvailableQuota + _roll_back_status (cinder/volume/api.py:1337-1381)
         └─ [RPC] scheduler_rpcapi.extend_volume(context, volume, new_size, reservations, request_spec) (cinder/volume/api.py:1394-1395)
              └─ SchedulerManager.extend_volume (cinder/scheduler/manager.py:338-362)
                   ├─ backend_passes_filters + backend_state.consume_from_volume -> fail: NoValidBackend + QUOTAS.rollback (cinder/scheduler/manager.py:350-362)
                   └─ [RPC] volume_rpcapi.extend_volume(context, volume, new_size, reservations) (cinder/scheduler/manager.py:357-358)
                        └─ VolumeManager.extend_volume (cinder/volume/manager.py:2518-2581)
                             ├─ driver.extend_volume 失败 -> status='error_extending' + QUOTAS.rollback (cinder/volume/manager.py:2532-2546)
                             ├─ 成功 -> size/status 落库 + QUOTAS.commit (cinder/volume/manager.py:2547-2556)
                             └─ in-use -> nova_api.extend_volume（API 版本 2.51）(cinder/volume/manager.py:2558-2562)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> **Agent 必读精度**：下表条件、枚举与阈值均直接取自源码 `if/else`、常量与校验函数。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 迁移状态枚举 | `API.migrate_volume` (`cinder/volume/api.py:125`, `cinder/volume/api.py:1442`) | `AVAILABLE_MIGRATION_STATUS = (None, 'deleting', 'error', 'success')`；`_is_volume_migrating` 判定 `migration_status not in AVAILABLE_MIGRATION_STATUS` (`cinder/volume/api.py:207-216`) | 在枚举内视为空闲、可发起；`starting`/`migrating`/`completing`/`target:%s` 视为在途 → 拒绝 | 无写入 |
| 迁移目标准入 | `API.migrate_volume` (`cinder/volume/api.py:1440-1454`) | `status ∈ ('available','in-use')`；`migration_status ∈ AVAILABLE_MIGRATION_STATUS`；`replication_status ∈ (None,'disabled')`；`consistencygroup_id/group_id ∈ (None,'')`；`filters=[~volume_has_snapshots_filter()]`；`cluster_name` 或 `host` 用 `db.Not(...)` 要求不同 | 任一不满足 → `InvalidVolume` (`cinder/volume/api.py:1472-1478`) | 成功则 `migration_status='starting'`, `previous_status=volume.status` |
| 迁移加锁 | `API.migrate_volume` (`cinder/volume/api.py:1465-1468`) | `lock_volume == True` 且 `volume.status == 'available'` → `db.Case(..., else_=原 status)` 置 `'maintenance'` | `in-use` 卷不加锁；加锁后禁止 attach/detach/retype/migrate | `status='maintenance'` |
| force_copy 路由 | `VolumeManager.migrate_volume` (`cinder/volume/manager.py:2305-2321`) | `not force_host_copy and new_type_id is None` → 先尝试 `driver.migrate_volume`；`moved==True` 直接置 `'success'`；否则 generic | `force_host_copy=True` 或改型带 `new_type_id` 必走 `_migrate_volume_generic` | `migration_status: 'migrating' → 'success' / 'error'` |
| 临时卷超时 | `_migrate_volume_generic` (`cinder/volume/manager.py:2035-2054`) | `deadline = time.time() + CONF.migration_create_volume_timeout_secs`，默认 `300` (`cinder/volume/manager.py:115-118`)；`new_volume.status == 'error'` 或 `now > deadline` | 超时/失败 → `_clean_temporary_volume(clean_db_only=True)` → `VolumeMigrationFailed` (`cinder/exception.py:801`) | 销毁临时卷 DB 记录 |
| completion 校验 | `API.migrate_volume_completion` (`cinder/volume/api.py:1498-1529`) | 两端须有 `migration_status`；`new_volume.migration_status == 'target:%s' % volume.id`；两端皆空且无 `error` 时按 attachment 逐条 detach/attach 后直接返回 | 不匹配 → `InvalidVolume`；否则 `volume_rpcapi.migrate_volume_completion` 转发 | 无写入 / RPC 转发 |
| retype 策略校验 | `API.retype` (`cinder/volume/api.py:1553-1557`) | `migration_policy` 为真值且 `not in ('on-demand','never')` → `InvalidInput` | 拒绝非法策略 | 无写入 |
| retype 默认策略 | `SchedulerManager.retype` (`cinder/scheduler/manager.py:274-277`) | `request_spec.get('migration_policy')` 为空 → `'never'` | 默认禁止为改型而迁移 | `migration_policy='never'` 传入 find_retype_backend |
| retype 后端选择 | `FilterScheduler.find_retype_backend` (`cinder/scheduler/filter_scheduler.py:132-180`) | `backend_state.backend_id == backend` 精确命中→原地；`extract_host(backend,'pool') is None` 且同 backend→legacy 放行；`migration_policy=='never'` 未命中→`NoValidBackend`；否则 `_choose_top_backend` | 决定原地改型 vs 跨 host 迁移 | 返回 `backend_state` |
| `_retype_is_possible` 加密判定 | `API._retype_is_possible` (`cinder/volume/api.py:182-186`) | `volume_types_encryption_changed(elevated, source_type.id, target_type.id)` → `False` | 加密属性变化禁止从源卷/快照建卷 | 无写入 |
| `_retype_is_possible` backend 判定 | `API._retype_is_possible` (`cinder/volume/api.py:187-205`) | `len(services.objects) == 1` → `True`（`ServiceList.get_all_by_topic(..., disabled=True)`）；否则 `matching_backend_name(source_extra_specs, target_extra_specs)` → `True`，其余 `False` | 多服务且 extra_specs 后端名不匹配 → 判定不可行 | 无写入 |
| attached 卷扩容准入 | `API._extend` (`cinder/volume/api.py:1305-1308`) | `attached=True` → `expected={'status':'in-use'}`；`attached=False` → `expected={'status':'available'}`；`extend_attached_volume` 受 `@wrap_check_policy` 管控 (`cinder/volume/api.py:1407-1409`) | 状态不符 → `InvalidVolume`；`extend` 仅允许 available | 成功置 `status='extending'` |
| 扩容阈值 | `API._extend` (`cinder/volume/api.py:1320-1326`) | `size_increase = int(new_size) - volume.size`；`size_increase <= 0` → `InvalidInput` | 非增大拒绝 | 无写入 |
| max_attempts 校验 | `FilterScheduler._max_attempts` (`cinder/scheduler/filter_scheduler.py:210-216`) | `CONF.scheduler_max_attempts < 1` → `InvalidParameterValue` | 配置非法拒绝启动 | 无写入 |
| reschedule 上限 | `FilterScheduler._populate_retry` (`cinder/scheduler/filter_scheduler.py:241-267`) | `max_attempts == 1` 禁用 reschedule；`retry['num_attempts'] > max_attempts` → `NoValidBackend` | 超限拒绝并写 `filter_properties['retry']` | 更新 retry 历史 |

## 3. 实体状态机与合法迁移约束

`migration_status` 是迁移/改型的核心状态字段，取值受 `AVAILABLE_MIGRATION_STATUS` 与 completion 校验共同约束；`status` 则在 `available/in-use/maintenance/extending/retyping` 间随 `previous_status` 往返。

```mermaid
stateDiagram-v2
    [*] --> starting: API 条件更新成功
    starting --> migrating: manager.migrate_volume 开始
    migrating --> success: driver.migrate_volume 返回 moved True
    migrating --> completing: 临时卷拷贝完成或 Nova 回调
    completing --> success: finish_volume_migration 交换记录
    migrating --> error: 建卷超时或拷贝异常
    completing --> error: completion error True 或驱动未初始化
    success --> [*]: 重新进入 AVAILABLE_MIGRATION_STATUS
    error --> [*]: 恢复 previous_status
```

- **不可违反的业务不变量**：只有 `AVAILABLE_MIGRATION_STATUS = (None, 'deleting', 'error', 'success')` 中的值才允许发起新迁移/改型，守卫在 `cinder/volume/api.py:125` 与 `cinder/volume/api.py:1442`、`:1599`；`target:%s` 是目的临时卷专属标记，由 `cinder/volume/manager.py:2027` 写入并在 `cinder/volume/api.py:1524-1529` 校验。
- **completion 顺序铁律**：`migration_status='completing'` 必须先于 `finish_volume_migration` 落库 (`cinder/volume/manager.py:2173-2174`)，以保证 `_clean_temporary_volume` 走「只清标记、不删目的卷」分支 (`cinder/volume/manager.py:2118-2125`)。
- **失败可见性**：`error` 态仅表示上一次迁移失败，仍属空闲集合，可直接重试 (`cinder/volume/api.py:207-216`)。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 同卷并发触发两次迁移或改型 | `cinder/volume/api.py:1470-1478`、`cinder/volume/api.py:1612-1621` | `conditional_update` 原子比较并交换：第二个请求的 `migration_status` 已不在 `AVAILABLE_MIGRATION_STATUS`，直接 `InvalidVolume`，避免双迁移 |
| 临时卷创建失败或超时 | `cinder/volume/manager.py:2043-2054` | `_clean_temporary_volume(clean_db_only=True)` 调 `new_volume.destroy()`，再抛 `VolumeMigrationFailed` |
| 数据拷贝异常 | `cinder/volume/manager.py:2091-2097` | `excutils.save_and_reraise_exception()` 记录日志并 `_clean_temporary_volume` 删除目的卷 |
| `_clean_temporary_volume` 双阶段补偿 | `cinder/volume/manager.py:2099-2131` | `migrating` 阶段：`clean_db_only` 决定 `destroy()` 还是 `rpcapi.delete_volume()`；`completing` 阶段：仅置 `new_volume.migration_status=None` 不删除（源卷可能已被删） |
| completion 错误分支 | `cinder/volume/manager.py:2162-2171` | `rpcapi.delete_volume(new_volume)` + `migration_status='error'` + `status=orig_volume_status` |
| 驱动未初始化 | `cinder/volume/manager.py:2286-2294`、`cinder/volume/manager.py:2139-2147` | 落库 `migration_status='error'` 并重抛 `DriverNotInitialized` (`cinder/exception.py:183`) |
| 调度器无可用后端 / 配额失败 | `cinder/scheduler/manager.py:212-232`、`:255-263`、`:341-362` | `_set_volume_state_and_notify` 写 `migration_status='error'` 或 `status='available'`，并 `QUOTAS.rollback` |
| reschedule 与临时卷禁重排 | `cinder/scheduler/filter_scheduler.py:236-267`、`cinder/volume/manager.py:2031-2032` | 普通调度重试受 `max_attempts` 约束；generic 临时卷 `create_volume(..., allow_reschedule=False)` 不在新后端重排 |
| 改型失败回滚 | `cinder/volume/manager.py:2594-2601`、`:2701-2735` | `_retype_error` 恢复 `status=previous_status` 并回滚 `old_reservations + new_reservations` |
| 扩容配额失败回滚 | `cinder/volume/api.py:1311-1318`、`:1347-1381` | `rollback` 标志或 `reservations is None` 触发 `_roll_back_status()`；超配额抛 `VolumeSizeExceedsAvailableQuota` (`cinder/exception.py:621`) |
| 驱动扩容失败 | `cinder/volume/manager.py:2534-2546` | 置 `status='error_extending'` + `QUOTAS.rollback` + 提前 `return` |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. API 入口与策略：`cinder/volume/api.py:1412`（migrate）、`:1551`（retype）、`:1408`（extend_attached_volume）；调整准入条件须同步 `@wrap_check_policy` 授权。
  2. 迁移状态枚举与判定：`cinder/volume/api.py:125` 的 `AVAILABLE_MIGRATION_STATUS` 与 `cinder/volume/api.py:207` 的 `_is_volume_migrating`；新增任何在途状态（如 `target:%s`）必须同步进 completion 校验 (`cinder/volume/api.py:1524`)。
  3. 调度器选后端：`cinder/scheduler/manager.py:207`、`:244`、`:338` 与 `cinder/scheduler/filter_scheduler.py:132` 的 `find_retype_backend`、`:210` 的 `_max_attempts`；架构背景见 [调度器架构](../architecture/scheduler.md)。
  4. RPC 扇出契约：`cinder/volume/rpcapi.py:246`、`:251`、`:265`、`:270`、`:291` 与 `cinder/scheduler/rpcapi.py:103`、`:122`、`:140`；新增参数需保持 RPC 版本向下兼容。
  5. 领域模型状态字段：`migration_status` / `previous_status` / `status` / `volume_type_id` 的枚举与展示同步，见 [领域模型](domain-models/index.md)；业务入口总览见 [业务总览](index.md)。
  6. 异常映射：`cinder/exception.py:801` `VolumeMigrationFailed`、`:225` `InvalidVolume`、`:605` `NoValidBackend`；对外 HTTP 状态码由 fault 中间件映射。
  7. 必跑流程闭环回归单测：`python -m unittest cinder.tests.unit.volume.test_volume_migration cinder.tests.unit.volume.test_volume cinder.tests.unit.scheduler.test_filter_scheduler`（该文件分别为 `cinder/tests/unit/volume/test_volume_migration.py`、`cinder/tests/unit/volume/test_volume.py`、`cinder/tests/unit/scheduler/test_filter_scheduler.py`）。

- **隐式陷阱**：`migrate_volume_completion` 同时服务于「驱动直迁」与「generic 临时卷」两条路径，`status`/`previous_status` 存在 old/new attachment flow 双语义 (`cinder/volume/manager.py:2149-2157`)；retype 的 `migration_policy='never'` 对 legacy 同 host 跨 pool 放行 (`cinder/scheduler/filter_scheduler.py:156-170`)，不要误判为拒绝；扩容时 `attached=True` 必须走 `extend_attached_volume` 入口以匹配 `in-use` 预期状态 (`cinder/volume/api.py:1305-1308`)。
