---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths:
  - cinder/api/v3/router.py
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/db/api.py
  - cinder/volume/driver.py
  - cinder/backup/manager.py
  - cinder/common/config.py
  - cinder/image/glance.py
  - cinder/compute/nova.py
  - cinder/zonemanager/fc_zone_manager.py
  - cinder/keymgr/conf_key_mgr.py
  - cinder/objects/base.py
  - cinder/interface/volume_driver.py
  - cinder/transfer/api.py
  - cinder/hacking/checks.py
symbols:
  - APIRouter._setup_routes
  - API.create
  - VolumeManager.create_volume
  - FilterScheduler.schedule_create_volume
  - VolumeDriver
  - BackupManager.create_backup
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

本表按运行时框架模型（Archetype）汇总 Cinder 全部技术模块，并把无需独立成篇的 Tier 3 工具目录完整归档，确保顶层与二级源码目录 100% 被路由索引覆盖；组件边界与改动爆炸半径见 [模块依赖矩阵](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型 | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `api-service` | `API Service` | `cinder/api/`、`cinder/wsgi/`、`cinder/cmd/` | `APIRouter._setup_routes` (`cinder/api/v3/router.py:50`)、`WSGIService` (`cinder/service.py:533`) | Paste 中间件链、版本协商、鉴权、路由分发、worker fork | 外部客户端 / Nova / Glance | 卷编排、调度 RPC | [api-service.md](api-service.md) |
| `volume-service` | `Core Engine` | `cinder/volume/api.py`、`cinder/volume/manager.py`、`cinder/volume/rpcapi.py`、`cinder/volume/flows/` | `API.create` (`cinder/volume/api.py:218`)、`VolumeManager.create_volume` (`cinder/volume/manager.py:583`) | 卷生命周期编排、taskflow 补偿、RPC 扇出、状态机 | api-service、调度器 | 驱动层、DB、Glance/Nova | [volume-service.md](volume-service.md) |
| `scheduler` | `Core Engine` | `cinder/scheduler/` | `FilterScheduler.schedule_create_volume` (`cinder/scheduler/filter_scheduler.py:89`)、`HostManager` (`cinder/scheduler/host_manager.py:361`) | 后端过滤/加权、重试、能力缓存、组调度 | 卷编排（RPC） | cinder-volume（RPC） | [scheduler.md](scheduler.md) |
| `data-and-adapter` | `Data & Adapter` | `cinder/db/`、`cinder/objects/` | `volume_create` (`cinder/db/api.py:232`)、`register_all` (`cinder/objects/base.py`) | SQLAlchemy 参数化持久化、OVO 对象版本序列化、分布式锁 | 引擎与调度层 | 数据库/消息队列 | [data-and-adapter.md](data-and-adapter.md) |
| `drivers-and-targets` | `Data & Adapter` | `cinder/volume/drivers/`、`cinder/volume/targets/`、`cinder/brick/` | `VolumeDriver` (`cinder/volume/driver.py`)、`LVMVolumeDriver` (`cinder/volume/drivers/lvm.py`) | 插件化存储驱动、iSCSI/FC target、rootwrap 特权命令 | VolumeManager | 存储阵列 / 交换机 | [drivers-and-targets.md](drivers-and-targets.md) |
| `backup-service` | `Async Job Worker` | `cinder/backup/` | `BackupManager.create_backup` (`cinder/backup/manager.py:279`)、`BackupAPI` (`cinder/backup/api.py`) | 备份/恢复线程池、增量链、临时卷清理、导出导入 | api-service（RPC） | 备份存储封装 | [备份流程](../business/backup-restore.md) · [备份存储](../integrations/downstream/backup-storage.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 职责与归属文档 |
|---|---|---|---|
| `cinder/common/config.py` | `core_opts` (`:39`)、`global_opts` (`:47`)、`set_middleware_defaults` (`:222`) | 全部服务进程 | 全局配置项注册，详见 [配置手册](../contracts/configuration.md) |
| `cinder/common/constants.py` | `SCHEDULER_TOPIC`/`VOLUME_TOPIC`/`BACKUP_TOPIC` (`:25-27`) | service/rpc/各 manager | 服务 topic 常量，见 [系统架构](../overview/system-architecture.md) |
| `cinder/context.py` | `RequestContext` (`:46`)、`elevated` (`:155`)、`get_admin_context` (`:194`) | 全仓 | 请求上下文与权限提升，见 [系统架构](../overview/system-architecture.md) |
| `cinder/policy.py` | `enforce` (`:48`)、`check_is_admin` (`:75`) | 卷/快照/组 API | RBAC 策略执行，见 [错误码字典](../contracts/error-codes.md) |
| `cinder/quota.py` / `cinder/quota_utils.py` | `QUOTAS` (`:1234`)、`QuotaEngine` (`:822`) | 卷 API、flows | 配额预留/提交/回滚，见 [创建卷](../business/create-volume.md) |
| `cinder/rpc.py` / `cinder/coordination.py` | `init` (`rpc.py:55`)、`get_server` (`rpc.py:150`)、`COORDINATOR` (`coordination.py:116`) | service、manager | RPC 总线与分布式锁，见 [调用链全景](../overview/callchain-panorama.md) |
| `cinder/exception.py` | `CinderException` (`:76`)、`NotFound` (`:326`)、`VolumeBackendAPIException` (`:145`) | 全仓 | 异常字典，见 [错误码字典](../contracts/error-codes.md) |
| `cinder/utils.py` / `cinder/ssh_utils.py` / `cinder/flow_utils.py` | `monkey_patch` / `execute` / `DynamicLogListener` (`cinder/volume/manager.py:638` 使用) | cmd、manager、driver | 通用执行与日志工具，见 [高危雷区](../operations/pitfalls-and-adr.md) |
| `cinder/manager.py` / `cinder/service.py` | `CleanableManager`、`Service` (`service.py:118`)、`WSGIService` (`:533`) | 全部二进制 | 服务基类与定时循环，见 [部署与运行时](../operations/deployment-and-runtime.md) |
| `cinder/i18n.py` / `cinder/version.py` / `cinder/test.py` | `enable_lazy`、`version_string`、测试入口 | cmd、tests | 国际化/版本/测试基础，见 [构建与单测](../operations/dev-and-test.md) |
| `cinder/image/` | `GlanceClientWrapper` (`cinder/image/glance.py:147`)、`image_utils`、`cache` | 卷 API/manager | 镜像服务封装，见 [Glance 契约](../integrations/downstream/glance.md) |
| `cinder/compute/` | `novaclient` (`cinder/compute/nova.py:107`)、`API` (`:170`) | manager/scheduler | Nova 通知与查询，见 [Nova 契约](../integrations/downstream/nova.md) |
| `cinder/keymgr/` | `ConfKeyManager` (`cinder/keymgr/conf_key_mgr.py:57`) | 卷 API、加密卷流程 | 密钥抽象，见 [KeyManager 契约](../integrations/downstream/key-manager.md) |
| `cinder/zonemanager/` | `ZoneManager` (`cinder/zonemanager/fc_zone_manager.py`)、Brocade/Cisco 驱动 | FC 存储驱动 | FC 分区，见 [FC 分区契约](../integrations/downstream/fc-zoning.md) |
| `cinder/interface/` | `VolumeDriverCore` (`cinder/interface/volume_driver.py`)、FC zone driver 接口 | 驱动与 zonemanager | 插件接口契约，见 [驱动与 target](drivers-and-targets.md) |
| `cinder/message/` | message 字段与通知服务 | api/v3 messages、driver | 异步消息资源，见 [API 参考](../contracts/api-reference.md) |
| `cinder/transfer/` | `cinder/transfer/api.py` 的卷转移 API | api/contrib volume_transfer | 卷所有权转移，见 [扩展与管理接口](../contracts/api/extensions-and-admin.md) |
| `cinder/group/`、`cinder/consistencygroup/` | `group.api.API.create` (`cinder/group/api.py:131`) | api/v3、volume manager | 卷组/CG 兼容，见 [迁移与 retype](../business/migrate-retype.md) |
| `cinder/hacking/checks.py` | `no_translate_logs` (`cinder/hacking/checks.py:125`)、`CheckOptRegistrationArgs` (`:281`) | tox/CI | 代码规范检查，见 [构建与单测](../operations/dev-and-test.md) |
| `cinder/locale/` | gettext 目录（无业务源码） | i18n | 翻译资源，见 [认知边界](../operations/boundary.md) |
| `cinder/tests/` | 单元/功能/Tempest 测试 | CI/开发者 | 回归验证，见 [构建与单测](../operations/dev-and-test.md) |

## 3. 目录覆盖对账结论

顶层与二级源码目录 `cinder/api`、`backup`、`brick`、`cmd`、`common`、`compute`、`consistencygroup`、`db`、`group`、`hacking`、`image`、`interface`、`keymgr`、`locale`、`message`、`objects`、`scheduler`、`tests`、`transfer`、`volume`、`wsgi`、`zonemanager` 及 `cinder/*.py` 根模块已全部映射到本节或 [认知边界](../operations/boundary.md)；**未映射源码目录数 = 0**。

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 新增顶层源码目录：必须在本表补一行（架构模型、入口符号、详情文档），并同步 [模块依赖矩阵](module-dep-matrix.md) 与 [认知边界](../operations/boundary.md) 的已扫描目录清单。
- 调整组件归属：先核对 `source_paths` 的 `path:line` 是否仍有效，再更新 INDEX 的组件注册表与反向索引，避免 O(1) 路由失效。
- 新增厂商驱动目录：在 [驱动与 target](drivers-and-targets.md) 登记插件入口，并检查 [部署与运行时](../operations/deployment-and-runtime.md) 的 backend 配置组说明是否需要补充。
