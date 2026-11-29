# Cinder · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图最短路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。本套全为 `origin: generated` / `status: draft`，无保护页。基准提交：`chore/wally-init-20261129-c48000` @ `50b6493`。
> 4. **外部权威页**：`apis/`、`devops/`、`integration_test/`、`sqls/`、`unittest/` 为 SOP 专用权威引用页，本套未改写；按需直接打开，不套用 codewiki 模板。

Cinder 是 OpenStack 的分布式块存储服务（Python 2.7 / eventlet / oslo.* / taskflow / SQLAlchemy），以 REST API + RPC 解耦的 cinder-api、cinder-scheduler、cinder-volume、cinder-backup 四类进程协同工作；核心输入输出是 `RequestSpec`/`volume` 对象与驱动协议字典，在全局块存储资源池中承担卷生命周期与数据保护职责。

---

## 1. 任务意图路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（Nova 事件、Glance 参数） | [参数组装与字段映射](integrations/topology-and-mapping.md) → `integrations/downstream/nova.md` / `integrations/downstream/glance.md` → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [扩展与管理接口](contracts/api/extensions-and-admin.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/<目标下游>.md` → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → `business/<目标流程>.md` → [核心数据模型](business/domain-models/index.md) |
| **新增/修改定时任务或后台队列** | [调度引擎](architecture/scheduler.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解系统分层与进程装配** | [系统技术架构](overview/system-architecture.md) → [组件技术架构总表](architecture/index.md) → [部署与运行时](operations/deployment-and-runtime.md) |
| **术语 ↔ 代码符号翻译** | [领域术语映射表](overview/glossary.md) → [核心数据模型](business/domain-models/index.md) |

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `cinder/api/`、`cinder/wsgi/`、`cinder/cmd/` | `API Service` | [architecture/api-service.md](architecture/api-service.md) | [contracts/api-reference.md](contracts/api-reference.md) |
| `cinder/volume/api.py`、`cinder/volume/manager.py`、`cinder/volume/flows/` | `Core Engine` | [architecture/volume-service.md](architecture/volume-service.md) | [business/create-volume.md](business/create-volume.md) |
| `cinder/scheduler/` | `Core Engine（调度）` | [architecture/scheduler.md](architecture/scheduler.md) | [business/migrate-retype.md](business/migrate-retype.md) |
| `cinder/db/`、`cinder/objects/` | `DAO / OVO` | [architecture/data-and-adapter.md](architecture/data-and-adapter.md) | [business/domain-models/index.md](business/domain-models/index.md) |
| `cinder/volume/drivers/`、`cinder/volume/targets/`、`cinder/brick/` | `Storage Adapter` | [architecture/drivers-and-targets.md](architecture/drivers-and-targets.md) | [operations/pitfalls-and-adr.md](operations/pitfalls-and-adr.md) |
| `cinder/backup/` | `Async Job Worker` | [business/backup-restore.md](business/backup-restore.md) | [integrations/downstream/backup-storage.md](integrations/downstream/backup-storage.md) |
| `cinder/image/glance.py`、`cinder/image/image_utils.py` | `Downstream Wrapper` | [integrations/downstream/glance.md](integrations/downstream/glance.md) | [integrations/topology-and-mapping.md](integrations/topology-and-mapping.md) |
| `cinder/compute/nova.py` | `Downstream Wrapper` | [integrations/downstream/nova.md](integrations/downstream/nova.md) | [business/attach-detach-volume.md](business/attach-detach-volume.md) |
| `cinder/keymgr/conf_key_mgr.py` | `Downstream Wrapper` | [integrations/downstream/key-manager.md](integrations/downstream/key-manager.md) | [contracts/configuration.md](contracts/configuration.md) |
| `cinder/zonemanager/` | `Downstream Wrapper` | [integrations/downstream/fc-zoning.md](integrations/downstream/fc-zoning.md) | [architecture/drivers-and-targets.md](architecture/drivers-and-targets.md) |
| `cinder/common/config.py`、`cinder/opts.py`、`etc/cinder/` | `Configuration` | [contracts/configuration.md](contracts/configuration.md) | [operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) |
| `cinder/exception.py`、`cinder/api/middleware/fault.py` | `Error Dictionary` | [contracts/error-codes.md](contracts/error-codes.md) | [operations/runbook-and-observability.md](operations/runbook-and-observability.md) |
| `cinder/quota.py`、`cinder/policy.py`、`cinder/context.py`、`cinder/rpc.py` | `Cross-cutting Base` | [overview/system-architecture.md](overview/system-architecture.md) | [architecture/module-dep-matrix.md](architecture/module-dep-matrix.md) |
| `cinder/tests/`、`tox.ini`、`setup.cfg` | `Verification` | [operations/dev-and-test.md](operations/dev-and-test.md) | [operations/deployment-and-runtime.md](operations/deployment-and-runtime.md) |

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型 | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `api-service` | `API Service` | `cinder/api/`、`cinder/wsgi/` | `APIRouter._setup_routes` (`cinder/api/v3/router.py:50`)、`WSGIService` (`cinder/service.py:533`) | 外部客户端 | 卷/备份 API | [查看](architecture/api-service.md) |
| `volume-service` | `Core Engine` | `cinder/volume/` | `API.create` (`cinder/volume/api.py:218`)、`VolumeManager.create_volume` (`cinder/volume/manager.py:583`) | api-service、scheduler | 驱动、DB、Glance/Nova | [查看](architecture/volume-service.md) |
| `scheduler` | `Core Engine` | `cinder/scheduler/` | `FilterScheduler.schedule_create_volume` (`cinder/scheduler/filter_scheduler.py:89`) | volume-service（RPC） | cinder-volume（RPC） | [查看](architecture/scheduler.md) |
| `data-and-adapter` | `DAO / OVO` | `cinder/db/`、`cinder/objects/` | `volume_create` (`cinder/db/api.py:232`)、`COORDINATOR` (`cinder/coordination.py:116`) | 全部引擎 | SQL DB / MQ | [查看](architecture/data-and-adapter.md) |
| `drivers-and-targets` | `Storage Adapter` | `cinder/volume/drivers/`、`cinder/brick/` | `VolumeDriver` (`cinder/volume/driver.py`)、`LVMVolumeDriver` (`cinder/volume/drivers/lvm.py`) | VolumeManager | 存储阵列 / FC 交换机 | [查看](architecture/drivers-and-targets.md) |
| `backup-service` | `Async Job Worker` | `cinder/backup/` | `BackupManager.create_backup` (`cinder/backup/manager.py:279`) | 备份 API（RPC） | 备份存储 | [查看](business/backup-restore.md) |

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [扩展与管理接口](contracts/api/extensions-and-admin.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [创建卷](business/create-volume.md) · [挂载卸载](business/attach-detach-volume.md) · [快照回滚](business/snapshot-volume.md) · [备份恢复](business/backup-restore.md) · [迁移与 retype](business/migrate-retype.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

## 5. SOP 外部权威引用页（仅链接，不改写）

| 目录 | 用途 | 入口 |
|---|---|---|
| `apis/` | API 契约模板与索引（SOP 专用） | [apis/index.md](apis/index.md) |
| `devops/` | 开发环境与测试环境部署（SOP 专用） | [devops/env.md](devops/env.md) · [devops/test-env-deploy.md](devops/test-env-deploy.md) |
| `integration_test/` | 集成测试执行指引（SOP 专用） | [integration_test/integration_test.md](integration_test/integration_test.md) |
| `sqls/` | 数据库与 SQL 文档约定（SOP 专用） | [sqls/README.md](sqls/README.md) |
| `unittest/` | 单元测试规范（SOP 专用） | [unittest/unittest.md](unittest/unittest.md) |

> 以上页面由 `wally-init` 预置，含模板占位字段但不属于 codewiki 管理页；本套不复制正文、不自动套用模板、不计入 `.wiki-meta.json` 的 `pageOrder`。
