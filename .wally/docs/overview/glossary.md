---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths:
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/scheduler/host_manager.py
  - cinder/common/config.py
  - cinder/common/constants.py
  - cinder/quota.py
  - cinder/policy.py
  - cinder/rpc.py
  - cinder/coordination.py
  - cinder/compute/nova.py
  - cinder/keymgr/conf_key_mgr.py
  - cinder/group/api.py
  - cinder/service.py
symbols:
  - API.create
  - API.migrate_volume
  - VolumeManager.create_volume
  - FilterScheduler.schedule_create_volume
  - HostManager
  - QUOTAS
  - COORDINATOR
upstream: [INDEX.md]
downstream: [business/domain-models/index.md]
---

# 领域术语与代码符号精确映射表

本表消除「卷/后端/池/挂载」等需求话术与 Cinder 内部类名、字段名、枚举字面量之间的命名鸿沟，供 Agent 把自然语言需求精准翻译为源码符号；所有映射均以仓库根全路径加行号锚定。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 业务叫法（别名/缩写） | 精确技术与业务定义 | 源码对应类 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| 卷 / 云硬盘 / volume | 块设备存储实例，是 Cinder 的核心资源实体；API 层类 `API`，领域对象 `objects.Volume`，DB 表 `volumes` | `API` (`cinder/volume/api.py:122`)、`VolumeManager` (`cinder/volume/manager.py:184`) | `cinder/volume/api.py:122-135` (`__init__`) |
| 快照 / snapshot | 某时刻卷的只读时间点副本，可回滚或作为新卷源 | `API._create_snapshot` (`cinder/volume/api.py:809`)、`VolumeManager.create_snapshot` (`cinder/volume/manager.py:1001`) | `cinder/volume/api.py:809-1063` |
| 备份 / backup | 将卷数据导出到外部备份存储的独立资源，与快照语义不同 | `BackupManager.create_backup` (`cinder/backup/manager.py:279`) | `cinder/backup/manager.py:279-425` |
| 卷类型 / volume type | 带 `extra_specs` 的策略模板，决定后端筛选、QoS 与加密 | `get_volume_type_extra_specs` (`cinder/volume/volume_types.py:168`)、`volume_types_encryption_changed` (`cinder/volume/volume_types.py:364`) | `cinder/volume/api.py:177-205` (`_retype_is_possible`) |
| 后端 / backend | 一个 `cinder-volume` 进程内的存储后端实例，配置组名经 `enabled_backends` 枚举 | `CONF.enabled_backends` (`cinder/common/config.py:170`)、`host = "%s@%s" % (backend_host, backend)` (`cinder/cmd/volume.py:88`) | `cinder/cmd/volume.py:84-108` |
| 池 / pool | 后端内部再切分的资源池，由 `PoolState` 建模，调度时可细化到 `host@backend#pool` | `PoolState` (`cinder/scheduler/host_manager.py:316`)、`BackendState` (`cinder/scheduler/host_manager.py:92`) | `cinder/scheduler/host_manager.py:316-360` |
| 可用区 / AZ | 节点归属的逻辑故障域，默认 `nova`，可按后端覆写 | `storage_availability_zone` (`cinder/common/config.py:122`)、`allow_availability_zone_fallback` (`cinder/common/config.py:131`) | `cinder/volume/api.py:137-175` (`list_availability_zones`) |
| 调度器 / scheduler | 依据过滤与权重选择后端的独立服务，入口 `FilterScheduler` | `FilterScheduler` (`cinder/scheduler/filter_scheduler.py:37`)、`SchedulerManager.create_volume` (`cinder/scheduler/manager.py:175`) | `cinder/scheduler/filter_scheduler.py:89-110` |
| 请求规格 / request spec | 跨 API→Scheduler→Manager 传递的规范化需求描述，含 `volume_properties` 与 `request_spec` | `RequestSpec` (`cinder/objects/request_spec.py`)、`populate_filter_properties` (`cinder/scheduler/filter_scheduler.py:53`) | `cinder/scheduler/filter_scheduler.py:53-64` |
| 挂载点 / attachment | 卷与实例的关联记录，取代早期隐式 `instance_uuid` 字段；`multiattach` 可多关联 | `API.attachment_create` (`cinder/volume/api.py:1989`)、`API.attach` (`cinder/volume/api.py:728`) | `cinder/volume/api.py:1946-2054` |
| 连接信息 / connector | 计算节点提供的 initiator 信息字典（`ip`、`initiator`、`host` 等），用于建立 iSCSI/FC 会话 | `API.initialize_connection` (`cinder/volume/api.py:769`)、`VolumeManager.initialize_connection` (`cinder/volume/manager.py:1592`) | `cinder/volume/api.py:769-795` |
| 重调度 / reschedule | 调度或创建失败后按 `retry` 字典重新投回调度器的补偿机制 | `FilterScheduler._populate_retry` (`cinder/scheduler/filter_scheduler.py:236`)、`OnFailureRescheduleTask` (`cinder/volume/flows/manager/create_volume.py`) | `cinder/scheduler/filter_scheduler.py:236-268` |
| 配额 / quota | 按项目/卷类型限制卷数量与容量，两阶段 reserve/commit | `QUOTAS = VolumeTypeQuotaEngine()` (`cinder/quota.py:1234`)、`QuotaEngine` (`cinder/quota.py:822`) | `cinder/quota.py:822-1234` |
| 策略 / policy | 基于 `policy.json` 的细粒度 RBAC，管理员判定由 `check_is_admin` 完成 | `enforce` (`cinder/policy.py:48`)、`check_is_admin` (`cinder/policy.py:75`) | `cinder/policy.py:31-90` |
| 消息总线 / RPC | 服务间通过 oslo.messaging 的 topic 通信；topic 常量以二进制名为基础 | `rpc.init` (`cinder/rpc.py:55`)、`get_server` (`cinder/rpc.py:150`)、`VOLUME_TOPIC` (`cinder/common/constants.py:26`) | `cinder/rpc.py:55-170` |
| 分布式锁 / coordination | 跨进程互斥（如删除中的快照/卷不能被并发消费） | `COORDINATOR` (`cinder/coordination.py:116`)、`synchronized` (`cinder/coordination.py:119`) | `cinder/coordination.py:67-119` |
| 密钥管理器 / key manager | 卷加密密钥抽象，默认配置为固定密钥；Barbican 经 castellan 对接 | `ConfKeyManager` (`cinder/keymgr/conf_key_mgr.py:57`)、`_get_key` (`cinder/keymgr/conf_key_mgr.py:80`) | `cinder/keymgr/conf_key_mgr.py:45-88` |
| 一致性组 / group | 需要统一快照/复制的一组卷；旧称 consistency group（CG） | `group.api.API.create` (`cinder/group/api.py:131`)、`API.create_group` (`cinder/volume/api.py`) | `cinder/group/api.py:91-131` |

## 2. 易混概念严格辨析

| 概念 A | 概念 B | 关键差异（粒度 / 时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| snapshot（`cinder/volume/api.py:809`） | backup（`cinder/backup/manager.py:279`） | 快照依赖源卷与后端能力，通常同后端、可 revert；备份经独立 BackupManager 导出到 Swift/Ceph/NFS 等外部存储，与原卷解耦。把快照当备份会导致数据仍在原后端、无法异地恢复 | `cinder/volume/api.py:809-1063` vs `cinder/backup/manager.py:279-425` |
| backend（`cinder/cmd/volume.py:88`） | pool（`cinder/scheduler/host_manager.py:316`） | 后端是进程/配置组粒度（`host@backend`），池是后端内部的逻辑分区（`host@backend#pool`）。调度到错粒度会让容量过滤失效 | `cinder/cmd/volume.py:84-108` vs `cinder/scheduler/host_manager.py:316-360` |
| migrate_volume（`cinder/volume/api.py:1412`） | retype（`cinder/volume/api.py:1551`） | 迁移改变卷所在主机/后端，retype 改变卷类型（extra_specs/加密），retype 可能隐式触发迁移。混用会丢失卷类型配额与 QoS 语义 | `cinder/volume/api.py:1412-1536` vs `cinder/volume/api.py:1551-1635` |
| attachment（`cinder/volume/api.py:1989`） | initialize_connection（`cinder/volume/api.py:769`） | attachment 是 DB 中的关联记录，initialize_connection 是驱动层产出连接协议字典（`driver_volume_type`/`data`）的动作；前者是状态，后者是握手过程 | `cinder/volume/api.py:1946-2054` vs `cinder/volume/api.py:769-795` |
| `migration_status` 取值集合（`cinder/volume/api.py:125`） | `status` 通用状态 | `migration_status` 仅描述迁移生命周期，`None/deleting/error/success` 表示「不在迁移中」；`status` 是卷主状态。误判会让 `_is_volume_migrating` 把正常卷当作迁移中拒绝操作 | `cinder/volume/api.py:125`、`:207-216` |
| group（`cinder/group/api.py:131`） | consistencygroup（旧兼容，`cinder/api/contrib/consistencygroups.py`） | group 是新一代通用卷组，CG 是历史兼容接口；两者 DB 字段互相转换（`_convert_group_to_cg`）。改错接口会造成旧客户端不可用 | `cinder/group/api.py:91-131` vs `cinder/volume/manager.py:3385-3427` |

## 3. 代码命名与枚举字面量惯例

- **服务二进制名即 topic 常量**：`SCHEDULER_TOPIC`、`VOLUME_TOPIC`、`BACKUP_TOPIC` 分别以 `cinder-scheduler`/`cinder-volume`/`cinder-backup` 为值，定义于 `cinder/common/constants.py:25-27`；卷服务还额外监听 `cinder-volume.<host>` 与集群 topic（`cinder/service.py:262-283`）。
- **卷迁移状态字面量**：`AVAILABLE_MIGRATION_STATUS = (None, 'deleting', 'error', 'success')`（`cinder/volume/api.py:125`），其余值均被视为迁移进行中。
- **retype 策略字面量**：`migration_policy` 取 `'never'` / `'on-demand'`，缺省 `'never'`（`cinder/volume/api.py:1551`）。
- **调度重试字典键**：`retry` 由 `FilterScheduler._populate_retry` 写入 `filter_properties`（`cinder/scheduler/filter_scheduler.py:236-268`），含 `attempts`、`backends`、`num_attempts`。
- **AZ 回退开关**：`allow_availability_zone_fallback` 默认 `False`（`cinder/common/config.py:131`），开启后按 `default_availability_zone` → `storage_availability_zone` 顺序回退。
- **通知事件名**：扩容完成向 Nova 发送 `'volume-extended'` 事件，字典键为 `name`/`server_uuid`/`tag`（`cinder/compute/nova.py:173-176`）。
- **对象版本与 RPC 版本**：服务注册同时写入 `rpc_current_version` 与 `object_current_version`（`cinder/service.py:162-165`），升级期锁定 `1.3`（`cinder/service.py:222-230`）。

## 4. 共变耦合与修改清单（Glossary Maintenance Playbook）

1. 新增业务术语时，先在本表登记「叫法 ↔ 符号 ↔ 权威锚点」，再到 [领域数据模型](../business/domain-models/index.md) 核对实体字段是否同名不同义。
2. 修改状态枚举（如 `AVAILABLE_MIGRATION_STATUS`、`migration_policy`）必须同步更新 [迁移与 retype 流程](../business/migrate-retype.md) 的规则表与 [错误码字典](../contracts/error-codes.md) 中的降级原因。
3. 新增/修改 topic 常量要回查 [主干调用链全景](callchain-panorama.md) 的 RPC 桥接表与 [部署与运行时](../operations/deployment-and-runtime.md) 的进程拓扑。
4. 命名有歧义的符号（如 `API` 同时存在于 `cinder/volume/api.py:122` 与 `cinder/backup/api.py`）在正文引用时必须带完整路径与行号，禁止裸写类名。
