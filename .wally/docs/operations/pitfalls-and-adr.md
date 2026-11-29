---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths:
  - cinder/service.py
  - cinder/volume/manager.py
  - cinder/volume/api.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/common/config.py
  - cinder/keymgr/conf_key_mgr.py
  - cinder/context.py
  - cinder/volume/drivers/lvm.py
  - cinder/brick/local_dev/lvm.py
  - cinder/coordination.py
  - cinder/api/common.py
  - cinder/api/contrib/types_extra_specs.py
  - cinder/api/contrib/cgsnapshots.py
  - cinder/api/contrib/consistencygroups.py
symbols:
  - Service.__init__
  - Service.basic_config_check
  - Service.is_svc_upgrading_to_n
  - VolumeManager.create_volume
  - API._retype_is_possible
  - FilterScheduler._populate_retry
  - ConfKeyManager.__init__
  - RequestContext.elevated
  - LVM.__init__
  - Cgsnapshots
  - Consistencygroups
upstream: [INDEX.md, overview/system-architecture.md]
downstream: []
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

本页汇总决定本仓代码形态的硬性工程权衡，并给出 Agent 改动时极易误踩的隐式耦合与搜到却不应改的历史兼容路径。阅读前先建立全局装配认知，参见 [系统架构总览](../overview/system-architecture.md)；配置项口径以 [配置契约](../contracts/configuration.md) 为准。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | taskflow 写时补偿与容量回填 | `cinder/volume/manager.py:583-670` (`VolumeManager.create_volume`)：`create_volume.get_flow` 构造引擎（`:602-615`），`finally` 段用 `flow_engine.storage.fetch('refreshed')` 判定是否 revert，再用 `get_revert_result(OnFailureRescheduleTask.make_name([ACTION]))` 判定是否重调度（`:653-662`），仅未重调度才 `_update_allocated_capacity(volume)`（`:664-667`） | 新增 task 必须可逆；容量回填只能落在 `not rescheduled` 分支，revert 路径不得重复增减容量；不得改动 `make_name([ACTION])` 命名契约，否则重调度判定失效 |
| `ADR-02` | RPC 版本与对象版本双层兼容门禁 | `cinder/service.py:154-207` (`Service.__init__`)：先建 Service DB 行再建 manager，写入 `rpc_current_version` 与 `object_current_version`（`:163-165`），避免 capped 版本取到 `None` 或旧版本；升级态由 `cinder/service.py:223-230` (`Service.is_svc_upgrading_to_n`) 以 `determine_obj_version_cap() == '1.3'` 判定 | 调整 `RPC_API_VERSION` 或 `OBJ_VERSIONS` 必须同步版本门禁与滚动升级序列；不得把 DB 行创建挪到 manager 初始化之后 |
| `ADR-03` | cluster 滚动升级门禁 | `cinder/service.py:180-207`：`added_to_cluster = (not service_ref.cluster_name and cluster and not self.is_upgrading_to_n)`；cluster RPC 注册同样受门禁约束（`:271-272`） | M→N 滚动升级期间禁止自动写 `cluster_name`；cluster 变更不得走自动合并，必须经 `cinder manage` 人工处理；删除门禁前须确认全量服务已具备新 Volume ORM 模型 |
| `ADR-04` | 固定密钥全卷共享风险 | `cinder/keymgr/conf_key_mgr.py:68-78` (`ConfKeyManager.__init__`)：构造即记录 insecure 告警（`:69-72`），注册 `key_manager` 组选项（`:77`），`key_id` 写死为全零 UUID（`:78`）——全部加密卷共用的单一静态密钥 | 生产部署不得启用 ConfKeyManager；改动加密路径须保留 castellan 抽象以便对接外部密钥服务，详见 [密钥管理器下游契约](../integrations/downstream/key-manager.md)；不得在日志回显密钥或 `key_id` 派生值 |
| `ADR-05` | rootwrap 特权命令隔离 | `cinder/brick/local_dev/lvm.py:37-94` (`LVM.__init__`)：继承 `executor.Executor`，`_root_helper` 与 `run_as_root=True` 绑定每条命令（`:139-152`）；`cinder/volume/drivers/lvm.py:285-308` (`LVMVolumeDriver.check_for_setup_error`) 通过 `utils.get_root_helper()` 注入同一 executor（`:288,305`） | 所有 LVM 命令必须经 `_execute(..., root_helper=self._root_helper, run_as_root=True)` 与 cinder-rootwrap 白名单；禁止拼接裸 shell 提权或绕过 root_helper；新增命令须同步 rootwrap filter，参见 [部署环境](../devops/env.md) |

---

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

> **Agent 动手改代码前必检**：以下位置存在非直觉副作用（运行期配置改写、revert 后容量补偿、重试字典原地重建、权限上下文放大、类级全局前缀累积）：

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制（为什么直接改会出 Bug） | 安全修改标准动作 |
|---|---|---|---|
| `cinder/service.py:306-321` | `Service.basic_config_check` | **运行期静默改写全局配置**：当 `service_down_time <= report_interval`，直接 `CONF.set_override('service_down_time', int(report_interval * 2.5))`（`:310-321`），配置文件里的原值被覆盖且仅记 warning | 调整心跳周期时同步上调 `service_down_time`；断言实际生效值而非配置文件值 |
| `cinder/volume/manager.py:641-667` | `VolumeManager.create_volume` / `OnFailureRescheduleTask` | **revert 后容量补偿**：`rescheduled` 取自 revert 结果，决定 `_update_allocated_capacity` 是否执行；flow 一旦 revert，`'refreshed'` 不存在（`:653-662`），误改标记会造成容量统计少加或重复加 | 保留 `get_revert_result` 与 `make_name([ACTION])` 原语义；任何新 revert task 需回归容量统计与重调度场景用例（见 [单元测试](../unittest/unittest.md)） |
| `cinder/scheduler/filter_scheduler.py:236-267` | `FilterScheduler._populate_retry` | **原地 pop 后重建重试字典**：`filter_properties.pop('retry', {})`（`:242`）移除旧键，`num_attempts` 自增（`:249-256`），超限抛 `NoValidBackend`；字典内 `backends` 与 `hosts` 两键被旧 filter 同时依赖 | 改重试逻辑必须同时保留 `backends`/`hosts` 两键；调 `max_attempts` 会改变重调度次数并连带影响容量分布 |
| `cinder/common/config.py:121-136` | `storage_availability_zone` / `allow_availability_zone_fallback` | **AZ 静默降级**：`storage_availability_zone` 默认 `nova` 仅为兼容（`:121-123`）；`allow_availability_zone_fallback` 默认 `False`（`:131-136`），一旦开启，不存在的 AZ 被回退到 `default_availability_zone` 再落到 `storage_availability_zone`，错误被掩盖 | 不要默认开启 fallback；改默认 AZ 需同时核对 `default_availability_zone` 与后端级 `backend_availability_zone` |
| `cinder/volume/api.py:177-205` | `API._retype_is_possible` | **单服务态短路放行**：先经 `volume_types_encryption_changed` 拒绝加密变更（`:182-186`），再以 `len(services.objects) == 1` 直接返回 `True`（`:187-192`），跳过 backend 名匹配；多服务下才比对 `matching_backend_name`（`:202-204`） | 不得删除加密变更检查；单服务放行条件与 `extra_specs` admin 视图（`obj_as_admin`）需一并保留 |
| `cinder/context.py:155-166` 与 `cinder/volume/manager.py:592` | `RequestContext.elevated` | **权限放大隐式传递**：`deepcopy()` 后强制 `is_admin=True` 并追加 `admin` 角色（`:157-161`），`read_deleted` 可被覆盖（`:163-164`）；manager 与 api 多处据此绕过用户策略 | 禁止把 elevated 上下文透传进用户响应或日志；新增 DB 访问前明确是否需要 elevated，避免用错 `read_deleted` |
| `cinder/brick/local_dev/lvm.py:83-94` | `LVM.LVM_CMD_PREFIX` | **类级全局列表累积**：`LVM_CMD_PREFIX` 是类全局，源码注释明确不可对其 `append`，否则每实例化一次就永久累积一段前缀；实现改用局部 `_lvm_cmd_prefix` 重建后整体赋值（`:86-94`） | 新增环境变量前缀只能在局部变量上构造再整体赋值；不得原地修改 `LVM.LVM_CMD_PREFIX` |

---

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

> **极其重要**：下表是 `Grep` 能搜到、但当前主链路已废弃或仅作兼容回退的选项与接口。搜到同名符号后先对照「当前真正生效的主入口」，否则改动在运行态完全不生效。

| 存量代码位置（`路径:行号`） | 符号 / 页签 / 配置名 | 当前真实状态（未挂载 / 仅旧版回退 / 别名重定向） | 当前真正生效的主入口位置 |
|---|---|---|---|
| `cinder/common/config.py:56-61` | `glance_api_version` | `deprecated_for_removal=True`，自 11.0.0 弃用，v1 支持按说明将在 Queens 移除；改它不改变现行客户端行为 | `cinder/image/glance.py:220` (`GlanceImageService`) 经 v2 客户端包装器发起调用 |
| `cinder/common/config.py:85-95` | `enable_v1_api` / `enable_v2_api` | 两者均 `deprecated_for_removal=True`，v1 默认 `False`；新接口不得加在此兼容流水线 | `cinder/common/config.py:93-95` 的 `enable_v3_api=true` 与 `cinder/api/v3/router.py:46` (`APIRouter._setup_routes`) |
| `cinder/common/config.py:186-215` | `os_privileged_user_name` / `os_privileged_user_password` / `os_privileged_user_tenant` / `os_privileged_user_auth_url` | 四项均 `deprecated_for_removal=True`，改为 `[nova]` 段配置；其中 password 标记 `secret=True`（`:194-201`），禁止回显 | `cinder/compute/nova.py:107` 的 `novaclient()`，通过 keystoneauth identity 读取 `[nova]` 鉴权配置 |
| `cinder/coordination.py:36-60` | `heartbeat` / `initial_reconnect_backoff` / `max_reconnect_backoff` | 三项均 `deprecated_for_removal=True`，帮助文本明示 no longer used；分布式协调内核自管心跳 | `cinder/volume/manager.py:649` (`coordination.COORDINATOR.get_lock`) 实际取得分布式锁；参见 [拓扑与映射](../integrations/topology-and-mapping.md) |
| `cinder/api/common.py:45-60` | `query_volume_filters`（待移除）/ `resource_query_filters_file`（`deprecated_name=query_volume_filters`） | 旧过滤键别名重定向与待移除选项并存；改 `query_volume_filters` 不影响用户可见过滤参数 | `cinder/api/common.py:45-49` 的 `resource_query_filters_file`，默认 `/etc/cinder/resource_filters.json` |
| `cinder/api/contrib/types_extra_specs.py:82-87` | `allow_inuse_volume_type_modification` 兼容分支 | 经 `versionutils.report_deprecated_feature` 告警后仍放行旧行为，未来默认禁止修改在用 type | `cinder/api/contrib/types_extra_specs.py:78-81` 的在用卷检查：查询到卷即抛 `HTTPBadRequest` |
| `cinder/api/contrib/cgsnapshots.py:152-156` | `Cgsnapshots`，`alias = 'cgsnapshots'` | v2 兼容扩展，控制器底层已转调 `group_api.API()`（`:40-42`）；新功能不得加在此处 | `cinder/api/v3/router.py:46` 注册的 `group_snapshots` / `groups` 路由 |
| `cinder/api/contrib/consistencygroups.py:293-297` | `Consistencygroups`，`alias = 'consistencygroups'` | 旧一致性组兼容层，group 能力已独立；同名搜索极易改错文件 | `cinder/api/v3/router.py:46` 的 `consistencygroups` / `group_types` 路由与 `cinder/volume/manager.py:2863` 起的 group/cgsnapshot 族 |
| `cinder/service.py:221-230` | `Service.is_svc_upgrading_to_n` | 源码注释标注将在 O 版本移除；当前仍为 M→N 滚动升级期临时门禁，删除前须确认升级场景已下线 | `cinder/service.py:160` 与 `cinder/service.py:271-272` 当前调用点 |

---

## 4. 共变耦合与修改清单（Co-Change Playbook）

符号级条件调用树（仅收录已核验行号）：

```text
cinder/volume/manager.py:583 VolumeManager.create_volume
  ├─ :590 _set_resource_host(volume) -> 集群态重写 DB host
  ├─ :592 context.elevated() -> cinder/context.py:155 RequestContext.elevated
  ├─ :602 create_volume.get_flow(...) -> taskflow 引擎
  ├─ [if snapshot_id/source_volid] :649 coordination.COORDINATOR.get_lock(locked_action)
  └─ finally :653 storage.fetch('refreshed') -> [revert] :658 get_revert_result(OnFailureRescheduleTask)
       └─ [if not rescheduled] :667 _update_allocated_capacity(volume)
```

联动修改清单：

- 改调度重试：同步 `cinder/scheduler/filter_scheduler.py:252-256` 的 `backends`/`hosts` 两键契约，并回归重调度次数与容量分布断言。
- 改创建流程：同步 `cinder/volume/manager.py:653-667` 的补偿分支与 `cinder/volume/manager.py:659` 的 `make_name([ACTION])` 命名契约。
- 改可用区默认：同步 `cinder/common/config.py:121-136`、后端级 `backend_availability_zone` 与 [单元测试](../unittest/unittest.md) 基线。
- 改加密实现：同步 `cinder/keymgr/conf_key_mgr.py:68-78` 的 `key_id` 固定逻辑，并复核 [密钥管理器下游契约](../integrations/downstream/key-manager.md) 的抽象边界。
- 改 rootwrap 命令：同步命令白名单与 `cinder/brick/local_dev/lvm.py:83-94` 的前缀构造方式，避免类全局污染。

以上任一处改动都须在 MR 中写明行为、验证命令与未验证项；本页为自动生成的草稿，实际生效状态以对应源码行为为准。
