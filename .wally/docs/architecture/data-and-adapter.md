---
kind: component
scope: data-and-adapter
status: draft
origin: generated
source_paths: [cinder/db/api.py, cinder/db/sqlalchemy/api.py, cinder/db/sqlalchemy/models.py, cinder/objects/base.py, cinder/objects/volume.py, cinder/objects/snapshot.py, cinder/objects/service.py, cinder/objects/request_spec.py, cinder/coordination.py, cinder/rpc.py]
symbols: [IMPL, dispose_engine, model_query, get_session, volume_create, volume_get, volume_update, snapshot_create, conditional_update, register_all, OBJ_VERSIONS, CinderObjectSerializer, Coordinator.get_lock, synchronized, rpc.init, RequestContextSerializer, RPCAPI]
upstream: [architecture/volume-service.md, architecture/scheduler.md]
downstream: [business/domain-models/index.md, integrations/index.md]
---

# 数据持久化、版本化对象与传输底座（data-and-adapter）

> **边界切分铁律**：本页只覆盖本地 SQL 持久化契约、对象版本（OVO）与镜像卷缓存机制、通用进程间传输底座（oslo.messaging RPC + tooz 分布式锁）。Glance、Nova、KeyManager、FC 分区、存储后端、备份存储等具体外部下游的**请求字典拼装与返回字段解包**一律在 [集成与下游拓扑](../integrations/index.md) 下的 `integrations/downstream/` 独立页展开，本页不列举其业务字典 Key。

`cinder/db/api.py:66-71` (`_BACKEND_MAPPING`, `IMPL`) 通过 oslo.db `DBAPI.from_config` 把 `cinder.db` 命名空间延迟绑定到 `cinder.db.sqlalchemy.api`；`cinder/db/sqlalchemy/api.py:69-72` (`options.set_defaults`, `_LOCK`) 将默认连接固定为 `sqlite:///$state_path/cinder.sqlite`，EngineFacade 由线程锁保护的懒加载单例构造（`cinder/db/sqlalchemy/api.py:75-96` (`_create_facade_lazily`)）。写路径统一走 `session.begin()` 上下文，过滤统一走 ORM 表达式与 `bindparam`，无字符串拼接 SQL；上层业务语义见 [卷服务架构](volume-service.md) 与 [调度器架构](scheduler.md)。

## 1. 本地持久化契约（SQL 表 / 事务 / 锁）

| 真实表名 / 约束 | 主键与关键列 | 权威读写函数（源码锚点） | 事务、锁与安全约束 |
|---|---|---|---|
| `volumes` / 软删除列 `deleted`、`deleted_at` | `id` 为 `String(36)` 主键；`status`、`previous_status`、`cluster_name`、外键语义列（`cinder/db/sqlalchemy/models.py:240-311` (`Volume`)） | `volume_create` (`cinder/db/api.py:232`) → `volume_create` (`cinder/db/sqlalchemy/api.py:1522`)；`volume_get` (`cinder/db/api.py:259`) → `_volume_get` (`cinder/db/sqlalchemy/api.py:1852`)；`volume_update` (`cinder/db/api.py:304`) → `volume_update` (`cinder/db/sqlalchemy/api.py:2501`) | 创建/更新均在 `with session.begin()` 内；ORM `filter_by(id=...)` 参数绑定；`joinedload` 预取 metadata/type/attachment/group（`cinder/db/sqlalchemy/api.py:1814-1848` (`_volume_get_query`)） |
| `snapshots`、`snapshot_metadata` | `snapshots.id` 为 `String(36)` 主键，`volume_id`、`cgsnapshot_id`、`group_snapshot_id` 为关联列（`cinder/db/sqlalchemy/models.py:656-719` (`Snapshot`, `SnapshotMetadata`)） | `snapshot_create` (`cinder/db/api.py:419`) → `snapshot_create` (`cinder/db/sqlalchemy/api.py:2908`)；`snapshot_update` (`cinder/db/api.py:479`)；`snapshot_destroy` (`cinder/db/sqlalchemy/api.py:2925`) | 删除为软删除（`deleted=True`、`deleted_at`、`literal_column('updated_at')`），带 `@_retry_on_deadlock` 死锁重试 |
| `services`、`clusters` | `services.id` 自增主键，`rpc_current_version`/`object_current_version` 上报版本；`clusters` 唯一约束 `(name, binary, race_preventer)`（`cinder/db/sqlalchemy/models.py:63-140` (`Service`, `Cluster`)） | `service_*` (`cinder/db/api.py:96-148`) → `service_create` (`cinder/db/sqlalchemy/api.py:559`)、`service_update` (`cinder/db/sqlalchemy/api.py:573`)；`cluster_*` (`cinder/db/api.py:156-214`) → `cluster_create` (`cinder/db/sqlalchemy/api.py:693`) | 心跳用 `updated_at`；`cluster_create` 捕获 `DBDuplicateEntry` 转 `ClusterExists`，`race_preventer` 防并发重名；`is_backend_frozen` 用 `sql.exists()` 判定冻结 |
| `volume_attachment`、`attachment_specs` | `volume_attachment.id` 为 `String(36)` 主键，`volume_id` 外键 `volumes.id`（`cinder/db/sqlalchemy/models.py:341-359` (`VolumeAttachment`)） | `volume_attach` (`cinder/db/api.py:220`)、`attachment_destroy` (`cinder/db/api.py:382`)、`attachment_specs_update_or_create` (`cinder/db/api.py:1785`)；SQLA 侧 `volume_attachment_update` (`cinder/db/sqlalchemy/api.py:2559`) | `project_only` 查询经 `Volume.project_id` 连接而非直连附件表（`cinder/db/sqlalchemy/api.py:301-308` (`model_query`)）；`updated_at` 保留原值避免心跳被覆盖 |
| `quotas`、`quota_classes`、`quota_usages`、`reservations` | `quotas` 以 `(project_id, resource)` 语义定位，`hard_limit`、`allocated`；`quota_usages` 带 `(project_id, resource)` 索引（`cinder/db/sqlalchemy/models.py:571-620` (`Quota`, `QuotaClass`, `QuotaUsage`)） | `quota_*` (`cinder/db/api.py:1019-1157`)，其中 `quota_reserve` (`cinder/db/api.py:1124`) → `quota_reserve` (`cinder/db/sqlalchemy/api.py:1146`)；提交/回滚 `reservation_commit` (`cinder/db/api.py:1133`)、`reservation_rollback` (`cinder/db/api.py:1139`) | 预留全过程在单个 `session.begin()` 内；`QUOTA_SYNC_FUNCTIONS` 按资源重算用量；`until_refresh`/`max_age` 控制刷新窗口 |
| `workers` | `(resource_type, resource_id)` 联合唯一，`race_preventer` 防抢占竞争（`cinder/db/sqlalchemy/models.py:861-898` (`Worker`)） | `worker_create`/`worker_claim_for_cleanup` (`cinder/db/api.py:1707-1731`) | 与 OVO cleanable 语义绑定：状态跃迁到 `downloading` 时写 worker 行（`cinder/objects/volume.py:384-385` (`Volume.save`)） |

通用约束由装饰器与查询构造器集中实现：`require_context` 与 `require_admin_context` (`cinder/db/sqlalchemy/api.py:167-196`) 拒绝空上下文与越权调用；`model_query` (`cinder/db/sqlalchemy/api.py:274-310`) 按 `read_deleted` 的 `no`/`yes`/`only`/`int_no` 四态生成过滤，并对普通用户附加 `project_id` 限定；`handle_db_data_error` (`cinder/db/sqlalchemy/api.py:262-271`) 将 `DBDataError` 归一为 `Invalid`。原生 insert-from-select 场景使用 `bindparam(k, v)` 绑定值（`cinder/db/sqlalchemy/api.py:5528-5532`）。跨进程一致性写入口是比较交换（CAS）：`conditional_update` (`cinder/db/api.py:1836`) → `conditional_update` (`cinder/db/sqlalchemy/api.py:6919`)，由 `Condition`/`Not`/`Case` (`cinder/db/api.py:1754-1830`) 构造 `WHERE` 谓词，`@_retry_on_deadlock` (`cinder/db/sqlalchemy/api.py:244`) 重试死锁，并以 `synchronize_session=False` 与 `preserve_parameter_order` 处理 MariaDB/SQLite 更新顺序差异。`dispose_engine` (`cinder/db/api.py:79`) 对 sqlite 主动跳过 dispose 以保留库连接。

符号级写入调用树：

```text
volume-service / scheduler (RPC) -> objects.Volume.create (cinder/objects/volume.py:320)
  ├─ [变更抽取] cinder_obj_get_changes (cinder/objects/base.py:163)
  ├─ [落库] db.volume_create (cinder/db/api.py:232) -> IMPL.volume_create (cinder/db/sqlalchemy/api.py:1522)
  │    └─ [事务] get_session().begin() -> models.Volume -> _volume_get (cinder/db/sqlalchemy/api.py:1852)
  ├─ [状态跃迁] conditional_update (cinder/db/api.py:1836) -> SQLA conditional_update (cinder/db/sqlalchemy/api.py:6919) [CAS + 死锁重试]
  └─ [跨节点互斥] synchronized (cinder/coordination.py:119) -> Coordinator.get_lock (cinder/coordination.py:102)
```

## 2. 缓存指纹与失效机制（对象版本 / 镜像卷缓存）

本仓没有基于文件 `(mtime_ns, size)` 的进程内指纹缓存；一致性由数据库行状态、OVO 版本清单与懒惰加载共同承担。领域对象字段定义与版本演进属于业务契约，见 [业务领域模型](../business/domain-models/index.md)。

| 缓存 / 版本维度 | 实现细节与常量 | 源码锚点（`路径:行号`） |
|---|---|---|
| 镜像卷缓存表 | 真实表 `image_volume_cache_entries`，按 `image_id`、`host`、`cluster_name` 过滤，`last_used` 倒序取最久未用条目并回写时间戳 | `image_volume_cache_create` (`cinder/db/api.py:1610`)、`image_volume_cache_get_and_update_last_used` (`cinder/db/sqlalchemy/api.py:6581`)、`ImageVolumeCacheEntry` (`cinder/db/sqlalchemy/models.py:848-858`) |
| 写后失效入口 | 删除按 `volume_id` 精确淘汰缓存行；`image_volume_cache_delete` (`cinder/db/api.py:1622`) 与 SQLA 同名实现在事务内 `delete()` | `image_volume_cache_delete` (`cinder/db/sqlalchemy/api.py:6572`) |
| OVO 版本指纹 | `CinderObjectVersionsHistory` 以单一字符串代表一组对象版本，从 `liberty` 起累计到 `1.27`；`get_current()` 返回最新条目，`add()` 只记录增量 | `OBJ_VERSIONS` (`cinder/objects/base.py:35-137`) |
| 各对象当前版本 | `Service.VERSION='1.4'`、`Volume.VERSION='1.6'`、`Snapshot.VERSION='1.5'`、`RequestSpec.VERSION='1.1'`；`RequestSpec` 还用 `obj_extra_fields` 暴露兼容属性 | `Service` (`cinder/objects/service.py:27-36`)、`Volume` (`cinder/objects/volume.py:51-63`)、`Snapshot` (`cinder/objects/snapshot.py:31-41`)、`RequestSpec` (`cinder/objects/request_spec.py:21-45`) |
| 版本帽与回端口径 | `CinderObjectSerializer` 依据 `version_cap` 选取 `OBJ_VERSIONS` manifest，经 `obj_to_primitive` 回 port；禁止 forwardport（帽版本高于对象版本时置空） | `CinderObjectSerializer` (`cinder/objects/base.py:492-536`) |
| 冷启动注册 vs 懒加载 | `register_all()` 在进程启动时导入全部 OVO 以完成注册表装配；字段级懒加载由 `OPTIONAL_FIELDS` + `obj_load_attr` 完成，SQL 侧由 `joinedload` 预取 | `register_all` (`cinder/objects/__init__.py:23-44`)、`CinderObjectRegistry.registration_hook` (`cinder/objects/base.py:140-154`)、`obj_load_attr` (`cinder/objects/volume.py:398`) |
| DB ↔ OVO 映射 | `_from_db_object` 按 `fields` 拷贝标量列，按 `expected_attrs` 展开 metadata/attachment/group；`save()` 先剔除只读关系再调 `db.volume_update` 并 `obj_reset_changes()` | `_from_db_object` (`cinder/objects/volume.py:248-318`)、`save` (`cinder/objects/volume.py:342-390`) |

## 3. 通用外部传输底座（oslo.messaging RPC + 分布式锁）

底座只解决**进程间消息序列化、版本协商与互斥**，不承载具体下游业务字典。`cinder/rpc.py:55-72` (`init`) 建立 `TRANSPORT`、`NOTIFICATION_TRANSPORT` 与 `NOTIFIER`，`allowed_remote_exmods` 仅放行 `cinder.exception` 及其扩展（`cinder/rpc.py:49-52` (`ALLOWED_EXMODS`)）；未启用通知时 `NOTIFIER` 退化为 `utils.DO_NOTHING`。主题常量与具体端点实现由 [卷服务架构](volume-service.md) 展开，本页不展开服务间业务 RPC 方法字典。

| 底座类 / 函数 | 统一上下文与鉴权注入 | 版本帽 / 超时重试策略 | 无外部环境时的行为 | 源码锚点 |
|---|---|---|---|---|
| `init` / `cleanup` | `allowed_remote_exmods` 白名单控制远端异常反序列化 | 通知开关由 `utils.notifications_enabled()` 决定 | 通知关闭时使用空实现，不需要 broker | `cinder/rpc.py:55-85` (`init`, `cleanup`) |
| `RequestContextSerializer` | `serialize_context` 注入 `context.to_dict()` 与 osprofiler `trace_info`；`deserialize_context` 还原 `RequestContext.from_dict` | 依底层 `JsonPayloadSerializer` | 无 profiler 时不注入追踪字段 | `cinder/rpc.py:104-138` |
| `get_client` / `get_server` | 统一包裹 `RequestContextSerializer` | `get_server` 固定 `executor='eventlet'` 与 `DefaultRPCAccessPolicy`；客户端带 `version_cap` | 未 `init` 时 `assert TRANSPORT is not None` 直接失败 | `cinder/rpc.py:141-159` |
| `RPCAPI` | `determine_obj_version_cap` 读取 `Service.get_minimum_obj_version`，`determine_rpc_version_cap` 读取 `Service.get_minimum_rpc_version` | `_compat_ver` 逐档探测 `can_send_version`；`assert_min_rpc_version` 阻止低版本调用；结果缓存在 `LAST_RPC_VERSIONS`/`LAST_OBJ_VERSIONS` | 无服务上报时回退到本进程 `RPC_API_VERSION` / `OBJ_VERSIONS.get_current()` | `cinder/rpc.py:170-269` (`RPCAPI`, `assert_min_rpc_version`)、`Service.get_minimum_rpc_version` (`cinder/objects/service.py:186-192`) |
| `Coordinator` / `get_lock` | member id = `prefix + agent_id`，前缀固定 `cinder-`，锁名同样加前缀 | `backend_url` 默认 `file://$state_path`；未启动时 `get_lock` 抛 `LockCreationFailed` | 默认文件后端即可提供本机互斥，无需外部协调服务 | `cinder/coordination.py:32-64`、`Coordinator` (`cinder/coordination.py:67-116`) |
| `synchronized` | 以被装饰函数名与参数格式化锁名（如 `{f_name}-{vol.id}`） | `blocking=True` 阻塞等待，`False` 或非布尔值作为超时；底层 `tooz` 维护心跳 | 装饰器在 `with lock(...)` 内执行函数，记录等待/持锁时长 | `synchronized` (`cinder/coordination.py:119-189`) |

- **继承 / 调用本底座的模块清单**：卷与集群服务的 `Service.start` 及 manager 层消费 `COORDINATOR.get_lock`，各 `rpcapi` 模块消费 `RPCAPI`；具体下游业务封装与字段字典统一见 [集成与下游拓扑](../integrations/index.md) 与 [架构总览](../overview/system-architecture.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改 `volumes` 表列**：同步 `Volume` 的 `fields` 与 `VERSION`（`cinder/objects/volume.py:51-84`）、在 `OBJ_VERSIONS` 追加版本条目（`cinder/objects/base.py:81-88`、`cinder/objects/base.py:137`）、更新 `_from_db_object`/`create`/`save`（`cinder/objects/volume.py:248-390`）以及 `_volume_get_query` 的 `joinedload` 列表（`cinder/db/sqlalchemy/api.py:1814-1848`）。遗漏任一环会导致 RPC 对端收到未知字段或字段被静默丢弃。
- **调整服务版本上报**：`Service.VERSION` (`cinder/objects/service.py:36`) 与 `models.Service.rpc_current_version`/`object_current_version` (`cinder/db/sqlalchemy/models.py:88-89`) 必须同时演进，并复核 `get_minimum_rpc_version`/`get_minimum_obj_version` (`cinder/objects/service.py:186-192`) 与 `LAST_RPC_VERSIONS`/`LAST_OBJ_VERSIONS` (`cinder/rpc.py:192-193`) 的进程内缓存；缓存键为 binary，滚动升级期间不会自动失效。
- **变更 CAS 谓词或更新顺序**：同时修改 `Condition`/`Not`/`Case` (`cinder/db/api.py:1754-1830`)、SQLA 实现中的 `order` 与 `preserve_parameter_order` (`cinder/db/sqlalchemy/api.py:6937-6988`) 以及 `_retry_on_deadlock` (`cinder/db/sqlalchemy/api.py:244`)；MariaDB 与 SQLite 对同表多列更新顺序行为不同，需双后端验证。
- **调整协调后端或锁名格式**：`coordination.backend_url` (`cinder/coordination.py:32-35`) 与 `COORDINATOR` 前缀 (`cinder/coordination.py:116`) 改变后，所有 `@synchronized` 的锁名 (`cinder/coordination.py:119-165`) 随之改变，跨节点互斥域也会变化；命名冲突会导致原本互斥的两个操作并行。
- **变更镜像卷缓存结构**：`ImageVolumeCacheEntry` 列 (`cinder/db/sqlalchemy/models.py:848-858`) 与 `image_volume_cache_*` 四个函数（`cinder/db/api.py:1610-1641`、`cinder/db/sqlalchemy/api.py:6556-6614`）需联动，尤其 `last_used` 排序与按 `volume_id` 删除的失效路径。
- **隐式陷阱**：`read_deleted='int_no'` 与 `'no'` 分别匹配整型与布尔 deleted 列（`cinder/db/sqlalchemy/api.py:289-299`）；sqlite 下 `dispose_engine` 被刻意跳过（`cinder/db/api.py:87-90`）；`CinderObjectSerializer` 拒绝 forwardport（`cinder/objects/base.py:518-523`）；`VolumeAttachment` 的 `project_only` 需经 `Volume.project_id` 连接（`cinder/db/sqlalchemy/api.py:301-306`）。本页不承载任何具体外部下游请求字典与字段解包，相关变更应在 `integrations/downstream/` 对应页逐项核对。
