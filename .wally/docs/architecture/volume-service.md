---
kind: component
scope: volume-service
status: draft
origin: generated
source_paths: [cinder/volume/api.py, cinder/volume/manager.py, cinder/volume/rpcapi.py, cinder/volume/flows/api/create_volume.py, cinder/volume/flows/manager/create_volume.py, cinder/volume/configuration.py]
symbols: [API, VolumeAPI, VolumeManager, Configuration, ExtractVolumeRequestTask, QuotaReserveTask, VolumeCastTask, OnFailureRescheduleTask, CreateVolumeFromSpecTask]
upstream: [architecture/api-service.md]
downstream: [architecture/data-and-adapter.md, integrations/index.md]
---

# 卷服务引擎（cinder-volume 核心领域引擎）

本引擎把 REST 层传入的卷操作请求收敛为「策略门禁 → 条件状态提交 → 配额两阶段预留 → taskflow 编排 → RPC 扇出到调度器或指定后端 → 驱动执行」的固定管线；输入是 `RequestContext`、卷/快照对象与 `create_what` / `request_spec` 字典，输出是对象状态迁移与 `connection_info` 等驱动模型更新。它必须死守的不变量是：任何状态写只允许以 CAS 条件更新形式落地，任何后端动作只能由持有该 host topic 的 `cinder-volume` 进程执行，任何失败必须要么完整回滚配额与状态，要么显式标记 reschedule 后再重投。上游编排见 [api-service.md](api-service.md)，下游持久化与适配边界见 [data-and-adapter.md](data-and-adapter.md) 与 [integrations/index.md](../integrations/index.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **状态机 CAS 不变量**：所有写操作先构造 `expected` 条件集合，再用 `volume.conditional_update()` / `snapshot.conditional_update()` 原子落地；失败即抛 `InvalidVolume` / `InvalidSnapshot`，绝不无条件 `save()`。删除见 `cinder/volume/api.py:433-465` (`API.delete`)，扩容见 `cinder/volume/api.py:1328-1335` (`API._extend`)，迁移见 `cinder/volume/api.py:1440-1478` (`API.migrate_volume`)，改型见 `cinder/volume/api.py:1597-1621` (`API.retype`)。
2. **策略前置不变量**：`@wrap_check_policy` 在业务执行前调用 `check_policy`，后者把 `CinderObject` 转成 `versioned_object.data` 合并进 target，再交 `cinder.policy.enforce` 校验 `volume:<action>`（`cinder/volume/api.py:92-102` (`wrap_check_policy`)、`cinder/volume/api.py:105-119` (`check_policy`)）；`create` 无装饰器，故在 `cinder/volume/api.py:226` 显式调用。
3. **配额闭合不变量**：`QuotaReserveTask.execute` 先做 `per_volume_gigabytes` 上限校验再 `QUOTAS.reserve`（`cinder/volume/flows/api/create_volume.py:619-635` (`QuotaReserveTask.execute`)），`QuotaCommitTask.execute` 提交并翻 `is_quota_committed` 标记（`cinder/volume/flows/api/create_volume.py:680-685` (`QuotaCommitTask.execute`)），失败由 revert 回滚或反向预留（`cinder/volume/flows/api/create_volume.py:641-659` (`QuotaReserveTask.revert`)、`cinder/volume/flows/api/create_volume.py:687-706` (`QuotaCommitTask.revert`)）。
4. **失败语义二分不变量**：taskflow 回滚只有两种结局——`common.error_out(volume)` 或重新投给调度器；`OnFailureRescheduleTask` 用 `no_reschedule_types` 白名单否决重投，并以布尔返回值告知调用方（`cinder/volume/flows/manager/create_volume.py:80-98` (`OnFailureRescheduleTask.no_reschedule_types`)、`cinder/volume/flows/manager/create_volume.py:172-205` (`OnFailureRescheduleTask.revert`)）。
5. **后端归属不变量**：RPC 目标由 `volume.service_topic_queue` 决定，3.6+ 使用 topic `cinder-volume.<host>`（`cinder/volume/rpcapi.py:143-158` (`VolumeAPI._get_cctxt`)）；manager 侧用 `_check_is_our_resource` 拒绝跨后端对象（`cinder/volume/manager.py:672-681` (`VolumeManager._check_is_our_resource`)）。
6. **互斥锁不变量**：删除以 `@coordination.synchronized('{volume.id}-{f_name}')` 串行化（`cinder/volume/manager.py:683-685` (`VolumeManager.delete_volume`)），快照删除同理（`cinder/volume/manager.py:1057` (`VolumeManager.delete_snapshot`)），创建克隆/快照卷时按 `locked_action` 对源对象加分布式锁（`cinder/volume/manager.py:624-650` (`VolumeManager.create_volume`)）。
7. **不可逆密钥不变量**：加密卷删除时调用 `key_manager.delete`，失败仅告警不阻断删除（`cinder/volume/api.py:500-512` (`API.delete`)），即密钥一旦销毁卷不可恢复。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class API {
        +create()
        +delete()
        +retype()
    }
    class ApiFlow {
        +get_flow()
    }
    class VolumeAPI {
        +create_volume()
        +migrate_volume()
    }
    class VolumeManager {
        +create_volume()
        +migrate_volume()
    }
    class ManagerFlow {
        +get_flow()
    }
    class Driver {
        +create_volume()
        +retype()
    }
    class Configuration {
        +safe_get()
    }
    API --> ApiFlow
    ApiFlow --> VolumeAPI
    VolumeAPI --> VolumeManager
    VolumeManager --> ManagerFlow
    ManagerFlow --> Driver
    VolumeManager --> Configuration
```

| 核心符号（类 / 结构体 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `API` | `cinder/volume/api.py:122-135` | `image_service`、`scheduler_rpcapi`、`volume_rpcapi`、`key_manager`、AZ 缓存 | 卷业务门面；所有主干入口在此完成策略与 CAS。 |
| `wrap_check_policy` / `check_policy` | `cinder/volume/api.py:92-119` | `target` 字典（project_id/user_id + 对象字段） | 方法级策略守卫，异常由 fault 中间件映射。 |
| `API.create` | `cinder/volume/api.py:218-366` | `create_what`、`availability_zones` | 校验 size/CG/group/source 类型，构造 api flow 并运行。 |
| `API.delete` | `cinder/volume/api.py:388-519` | `expected`/`filters`/`reservations` | 区分未调度、普通、级联、force 四条删除路径。 |
| `API._create_snapshot` / `create_snapshot_in_db` | `cinder/volume/api.py:809-908` | `objects.Snapshot`、`QUOTAS` 预留 | 先建 `creating`/`0%` 记录再 RPC，异常销毁并回滚。 |
| `API.migrate_volume` | `cinder/volume/api.py:1412-1495` | `migration_status`、`previous_status` | 选存活服务、CAS 锁定、交调度器选后端。 |
| `API.retype` | `cinder/volume/api.py:1551-1632` | 新旧 `reservations`、`request_spec` | 解析类型、预留差额、CAS 后交调度器。 |
| `VolumeAPI` | `cinder/volume/rpcapi.py:26-140` | `RPC_API_VERSION='3.15'`、`TOPIC` | RPC 客户端；`cast` 用于长任务，`call` 用于需返回值的 attach/connection/completion。 |
| `VolumeManager` | `cinder/volume/manager.py:184-303` | `configuration`、`driver`、`stats`、`key_manager` | 按 backend 实例化的服务端执行器，持有 `target` 版本。 |
| `VolumeManager.init_host` | `cinder/volume/manager.py:405-493` | `self.stats['pools']`、`allocated_capacity_gb` | 驱动 `do_setup`、`ensure_export` 重导、能力发布。 |
| `VolumeManager.create_volume` | `cinder/volume/manager.py:583-670` | `flow_engine`、`rescheduled` | 加源对象锁、跑 manager flow、按 reschedule 结果决定是否计数。 |
| `VolumeManager.migrate_volume` | `cinder/volume/manager.py:2283-2340` | `model_update`、`moved` | 优先驱动快迁移，失败回退泛型迁移。 |
| `VolumeManager.retype` | `cinder/volume/manager.py:2590-2709` | `diff`、`retyped`、配额预留 | 同后端走驱动 `retype`，否则委托迁移。 |
| `Configuration` | `cinder/volume/configuration.py:138-163` | `DefaultGroupConfiguration` / `BackendGroupConfiguration` | 按 backend 组取值，缺省回落到 `backend_defaults` 共享组。 |
| `ExtractVolumeRequestTask` | `cinder/volume/flows/api/create_volume.py:55-73` | `image_service`、`availability_zones` | 输入归一与状态白名单校验，产出 `size`、`volume_type_id` 等。 |
| `OnFailureRescheduleTask` | `cinder/volume/flows/manager/create_volume.py:57-205` | `do_reschedule`、`retry` | 失败回滚时重投调度器，返回是否重投的布尔标志。 |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

创建主干是一条跨进程的双段 flow：api 段建 DB 记录与配额，manager 段调用驱动并落终态；两段之间由 RPC 路由衔接。

```mermaid
graph LR
    A["API.create"] --> B["Api flow: reserve-commit-cast"]
    B --> C{"源卷或快照同后端"}
    C -->|否| D["scheduler_rpcapi.create_volume"]
    C -->|是| E["volume_rpcapi.create_volume 直投"]
    D --> F["VolumeManager.create_volume"]
    E --> F
    F --> G["Manager flow: spec-create-finish"]
    G --> H{"失败且允许重投"}
    H -->|是| D
    H -->|否| I["error_out 并回滚配额"]
```

```text
API.create (cinder/volume/api.py:218)
  ├─ [Stage 1 准入] cinder/volume/api.py:226 check_policy；:244-249 正整数 size；:251-294 CG/group/snapshot 类型兼容
  ├─ [Stage 2 组流] cinder/volume/flows/api/create_volume.py:818 get_flow() -> linear_flow
  │    ├─ :416 ExtractVolumeRequestTask.execute() 归一 size/az/type
  │    ├─ :619 QuotaReserveTask.execute() -> QUOTAS.reserve
  │    ├─ :516 EntryCreateTask.execute() -> objects.Volume.create
  │    ├─ :680 QuotaCommitTask.execute() -> QUOTAS.commit
  │    └─ :790 VolumeCastTask.execute() -> :730 _cast_create_volume()
  ├─ [Stage 3 扇出] cinder/volume/flows/api/create_volume.py:768-774 调度器；:753-788 同 host 直投（allow_reschedule=False）
  └─ [Stage 4 落盘] cinder/volume/manager.py:583 create_volume()
       ├─ :602-615 manager get_flow；:649 coordination 锁源对象
       └─ cinder/volume/flows/manager/create_volume.py:982 get_flow()
            ├─ :1021 do_reschedule = allow_reschedule and request_spec and retry
            ├─ :868-908 CreateVolumeFromSpecTask.execute() 分派 raw/snap/source_vol/image
            └─ :955 CreateVolumeOnFinishTask.execute() -> status=available
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `RPC_API_VERSION` / `RPC_DEFAULT_VERSION` | `'3.15'` / `'3.0'` | `cinder/volume/rpcapi.py:138-139` | 版本兼容基线；上调需同步 manager 的 `RPC_API_VERSION`。 |
| `TOPIC` | `constants.VOLUME_TOPIC` | `cinder/volume/rpcapi.py:140` | 3.6+ 追加 `.host@backend` 后缀形成 per-backend topic。 |
| `AVAILABLE_MIGRATION_STATUS` | `(None, 'deleting', 'error', 'success')` | `cinder/volume/api.py:125` | 删除/迁移/改型的 CAS 允许迁移态集合。 |
| `volume_driver` 缺省值 | `cinder.volume.drivers.lvm.LVMVolumeDriver` | `cinder/volume/manager.py:125-128` | 未配置 backend 时的默认驱动。 |
| `SHARED_CONF_GROUP` | `'backend_defaults'` | `cinder/volume/configuration.py:45-46` | backend 组缺省回落组；改名影响全部驱动配置读取。 |
| `GB` | `units.Gi`（1073741824） | `cinder/volume/flows/api/create_volume.py:41` | 镜像最小规格换算基准。 |
| `_VOLUME_CLONE_SKIP_PROPERTIES` | `id/name/status/attach_status/...` 8 项 | `cinder/volume/manager.py:198-201` | 克隆与泛型迁移时剔除由 DB 重新生成的字段。 |
| 源状态白名单 | 6 组（snapshot/source/replica/cg/cgsnapshot/group） | `cinder/volume/flows/api/create_volume.py:47-52` | 决定哪些源对象可用于创建，收紧会拒绝更多克隆请求。 |
| `no_reschedule_types` | 9 类异常（ImageCopyFailure 等） | `cinder/volume/flows/manager/create_volume.py:80-98` | 命中即 `error_out`，避免重复创建已落地卷。 |
| `migration_policy` 取值域 | `('on-demand', 'never')` | `cinder/volume/api.py:1553-1557` | `'never'` 时禁止 retype 退化为迁移。 |
| `CONF.migration_create_volume_timeout_secs` | 由配置注入 | `cinder/volume/manager.py:2036` | 泛型迁移等待目标卷 `available` 的截止时间戳。 |
| 退避节奏 | `time.sleep(tries ** 2)` | `cinder/volume/manager.py:2056` | 目标卷轮询二次退避，改小会放大 DB 查询压力。 |
| `FAILBACK_SENTINEL` | `'default'` | `cinder/volume/manager.py:190` | failover 判定 failback 的哨兵值。 |

容错与容量账本另有两处硬约束：`init_host` 仅对 `in-use`/`available` 卷累计已分配容量并对 `in-use` 执行 `ensure_export`（`cinder/volume/manager.py:450-470` (`VolumeManager.init_host`)）；创建完成时只有未发生 reschedule 才 `_update_allocated_capacity`，避免重复计数（`cinder/volume/manager.py:651-667` (`VolumeManager.create_volume`)）。

## 4. 符号级条件调用树（主干）

```text
[create] cinder/volume/api.py:218 API.create
  ├─ [guard] :226 check_policy；:229-233 source_replica 拒绝（replication v1 已下线）
  ├─ [guard] :251-294 CG/group/source/snapshot 的 volume_type 兼容或 _retype_is_possible
  ├─ [flow] cinder/volume/flows/api/create_volume.py:835-848 add(Extract/QuotaReserve/EntryCreate/QuotaCommit/VolumeCastTask)
  ├─ [RPC 扇出 A] cinder/volume/flows/api/create_volume.py:768-774 scheduler_rpcapi.create_volume
  │    └─ [RPC 扇出 A2] 调度器回投本服务 -> cinder/volume/rpcapi.py:160-167 cast('create_volume', allow_reschedule=True)
  ├─ [RPC 扇出 B] :753-788 snapshot_same_host 或 source_vol -> volume_rpcapi.create_volume(allow_reschedule=False)
  └─ [manager] cinder/volume/manager.py:583 create_volume
       ├─ [lock] :624-650 COORDINATOR.get_lock("<snapshot_id|source_volid>-delete_*") 仅克隆/快照卷
       ├─ [flow] cinder/volume/flows/manager/create_volume.py:1014-1034 ExtractVolumeRef -> OnFailureReschedule -> Spec -> Create -> Finish
       ├─ [reschedule] :172-205 revert(): error_out 或 _pre/_reschedule/_post_reschedule
       └─ [计费] cinder/volume/manager.py:653-667 get_revert_result(OnFailureRescheduleTask) -> 未重投才 _update_allocated_capacity

[delete] cinder/volume/api.py:388 API.delete
  ├─ [短路] :397-427 无 host（调度失败）-> QUOTAS.reserve(负值) -> volume.destroy() -> 无 RPC
  ├─ [guard] :430 assert_not_frozen；:433-465 CAS status=deleting（force 跳过 status 条件）
  ├─ [cascade] :476-493 逐快照 conditional_update，失败置 volume 为 error_deleting
  ├─ [不可逆] :503-512 key_manager.delete(encryption_key_id)
  └─ [RPC cast] :514-517 -> cinder/volume/rpcapi.py:176-184 volume.create_worker() + cast('delete_volume')
       └─ cinder/volume/manager.py:683 delete_volume
            ├─ [lock] @coordination.synchronized('{volume.id}-{f_name}')
            ├─ [guard] :712-715 ATTACHED -> VolumeAttached；_check_is_our_resource
            └─ :717+ elevated 上下文执行清理与配额回收

[snapshot] cinder/volume/api.py:1013 create_snapshot -> :809 _create_snapshot
  ├─ [guard] :814 assert_not_frozen
  ├─ [DB] :823-908 create_snapshot_in_db：:829 check_policy；:831-857 host/maintenance/migrating/replica/status 校验
  │    └─ :859-908 QUOTAS.reserve(no_snapshot_gb_quota ? snapshots : snapshots+gigabytes) -> Snapshot(creating,0%).create()
  ├─ [RPC cast] :819 -> cinder/volume/rpcapi.py:186-189 create_worker() + cast('create_snapshot')
  └─ [manager] cinder/volume/manager.py:1001 create_snapshot
       ├─ :1012 require_driver_initialized；:1018 driver.create_snapshot() -> model_update
       ├─ :1028-1046 bootable 卷拷贝 glance metadata，失败置 ERROR 并抛 MetadataCopyFailure
       └─ :1048-1050 status=AVAILABLE，progress='100%'
  [delete 分支] cinder/volume/api.py:1033-1059 CAS(DELETING/UNMANAGING) -> cinder/volume/rpcapi.py:191-194 cast
       └─ cinder/volume/manager.py:1057 @coordination.synchronized('{snapshot.id}-{f_name}') delete_snapshot

[migrate] cinder/volume/api.py:1412 migrate_volume
  ├─ [discovery] :1426-1438 Service.get_by_id(is_up=True, topic=VOLUME_TOPIC, backend_match_level='pool')
  ├─ [CAS] :1441-1478 状态/非迁移/非复制/非组/目标不同/无快照；lock_volume 置 maintenance
  ├─ [scheduler] :1489-1493 scheduler_rpcapi.migrate_volume(force_copy, request_spec)
  └─ [RPC cast] cinder/volume/rpcapi.py:251-263 组 backend_p（host/cluster_name/capabilities），3.5/3.0 降级去 cluster_name
       └─ cinder/volume/manager.py:2283 migrate_volume
            ├─ :2290 require_driver_initialized；:2303 migration_status='migrating'
            ├─ [driver 快路径] :2305-2328 !force_host_copy && new_type_id is None -> driver.migrate_volume -> success 或 error
            └─ [generic] :2329-2338 -> :2005 _migrate_volume_generic
                 ├─ :2009-2030 跳过克隆属性 -> 目标 Volume(status=creating, migration_status='target:<src>')
                 ├─ :2031 volume_rpcapi.create_volume(allow_reschedule=False)
                 └─ :2036-2056 deadline=now+CONF.migration_create_volume_timeout_secs，轮询 time.sleep(tries**2)
  [completion] cinder/volume/api.py:1498-1534 -> cinder/volume/rpcapi.py:265-268 call('migrate_volume_completion')

[retype] cinder/volume/api.py:1551 retype
  ├─ [guard] :1553-1566 migration_policy 枚举与 get_by_name_or_id
  ├─ [quota] :1573-1589 新类型预留 + 旧类型释放；:1590-1595 失败回退 previous_status
  ├─ [CAS] :1597-1621 filters=volume_qos_allows_retype；status=retyping + previous_status
  └─ [scheduler] :1630-1632 scheduler_rpcapi.retype -> cinder/volume/rpcapi.py:270-285 cast（携带新旧配额）
       └─ cinder/volume/manager.py:2590 retype
            ├─ :2613 require_driver_initialized；:2655-2658 volume_types_diff().all_equal -> 直接成功
            ├─ [driver 快路径] :2672-2697 同后端且无 encryption diff -> driver.retype()，异常则回退泛型
            └─ [迁移兜底] :2701-2706 migration_policy='never' -> 回滚并抛 VolumeMigrationFailed；否则 _migrate_volume_generic(new_type_id)

[attachment / connection / failover] cinder/volume/api.py:1989-2054 attachment_create/update/delete
  ├─ :2001 / :2023 volume_rpcapi.attachment_update -> 写 connection_info
  ├─ :2034-2044 reserved 状态仅改 DB，否则 volume_rpcapi.attachment_delete
  ├─ cinder/volume/api.py:728-750 attach -> cinder/volume/rpcapi.py:196-207 call；需返回值
  ├─ cinder/volume/api.py:769-782 initialize_connection -> cinder/volume/rpcapi.py:223-226 call
  │    └─ cinder/volume/manager.py:1592 initialize_connection -> :1640 validate_connector -> :1650 create_export
  └─ cinder/volume/rpcapi.py:309-323 failover cast + failover_completed fanout cast
       └─ cinder/volume/manager.py:3932 failover：:3963-3975 非复制卷置 error；:3983-4000 driver.failover/failover_host
```

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增或修改 RPC 方法**：先改 `cinder/volume/rpcapi.py:138-140` 版本常量与 `cinder/volume/manager.py:188` 的 `RPC_API_VERSION`，再同步 `cinder/volume/rpcapi.py:152-156` topic 分支及 `:256-259`、`:276-279` 的 `can_send_version` 降级分支；兼容旧客户端时保留兼容方法名（如 `failover_host`，见 `cinder/volume/rpcapi.py:311-317`）；验证 `python -m unittest cinder.tests.unit.volume.test_rpcapi`。
- **调整创建准入规则**：修改 `cinder/volume/api.py:244-294` 的 size 与类型兼容校验 → 同步 `cinder/volume/flows/api/create_volume.py:47-52` 源状态白名单及 `:140-193` `_extract_size` → 同步 `cinder/volume/flows/manager/create_volume.py:895-908` 的 `create_type` 分派 → 验证 `python -m unittest cinder.tests.unit.volume.flows.test_create_volume_flow`。
- **调整配额语义**：`cinder/volume/flows/api/create_volume.py:619-685` 的 reserve/commit/revert 三处必须成对修改，`optional_args.is_quota_committed` 由 `cinder/volume/api.py:319` 初始化；快照侧对应 `cinder/volume/api.py:859-908` 与 `:965-993`；扩容侧对应 `cinder/volume/api.py:1354-1381`；任一处漏改会导致配额泄漏或重复扣减。
- **调整重投策略**：`cinder/volume/flows/manager/create_volume.py:80-98` 异常白名单、`:129-155` retry 字典、`:172-205` revert 返回值，与 `cinder/volume/manager.py:643-667` 的 `get_revert_result` 判定是一组；新增不可重投异常时必须同时加入白名单，否则会在远端重复创建卷。
- **调整迁移/改型回退**：`cinder/volume/manager.py:198-201` 跳过字段集、`:2005-2030` 目标卷构造、`:2036` 超时配置键，与 `cinder/volume/manager.py:2672-2706` 的驱动快路径条件联动；改 `migration_policy` 取值需同步 `cinder/volume/api.py:1553-1557` 校验与 `request_spec` 传递（`:1623-1628`）；验证 `python -m unittest cinder.tests.unit.volume.test_volume_migration`。
- **新增 backend 配置项**：在 `cinder/volume/manager.py:125-148` 的 `volume_backend_opts` 注册，由 `cinder/volume/configuration.py:97-111`  grafting 到 `backend_defaults` 与具体组；读取一律经 `Configuration.safe_get`（`cinder/volume/configuration.py:157-158`），禁止在驱动中直接读 `CONF`，否则多 backend 配置串味。
- **调整删除/密钥语义**：`cinder/volume/api.py:433-519` 的 CAS 条件、级联快照与 `key_manager.delete` 必须与 `cinder/volume/manager.py:683-717` 的 TTL 锁键和归属校验同步；快照删除还需同步 `cinder/volume/manager.py:1057` 的锁键与 `cinder/volume/rpcapi.py:176-194` 的 `create_worker` 调用。
- **全局陷阱**：`cinder/volume/api.py:130-131` 注入的两个 RPC 门面在 CG/group 场景会被置 `None`（`:328-335`），任何新增调用点必须先判空；后台执行一律用 `context.elevated()`（`cinder/volume/manager.py:592`、`:697`、`:1003`），禁止把用户 token 透传给驱动；架构总览与部署约束另见 [system-architecture.md](../overview/system-architecture.md)。
