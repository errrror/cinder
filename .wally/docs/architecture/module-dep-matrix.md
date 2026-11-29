---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths:
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/scheduler/manager.py
  - cinder/db/api.py
  - cinder/rpc.py
  - cinder/coordination.py
  - cinder/context.py
  - cinder/policy.py
  - cinder/quota.py
  - cinder/volume/driver.py
  - cinder/image/glance.py
  - cinder/compute/nova.py
  - cinder/objects/base.py
symbols:
  - API.create
  - VolumeManager.create_volume
  - SchedulerManager.create_volume
  - FilterScheduler.schedule_create_volume
  - volume_create
  - rpc.get_client
  - COORDINATOR
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

本页刻画 Cinder 各模块之间的真实调用边、高扇入底座枢纽与循环/延迟导入边界，供 Agent 在跨模块重构前评估爆炸半径；跨仓依赖按单仓模式声明，外部服务依赖统一指向 [集成总览](../integrations/index.md)。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    API["API 接入<br/>cinder/api + cinder/wsgi"] --> VAPI["卷编排<br/>cinder/volume/api.py"]
    API --> BAPI["备份 API<br/>cinder/backup/api.py"]
    VAPI --> QUOTA["配额<br/>cinder/quota.py"]
    VAPI --> POLICY["策略<br/>cinder/policy.py"]
    VAPI --> SRPC["SchedulerAPI<br/>cinder/scheduler/rpcapi.py"]
    VAPI --> VRPC["VolumeAPI<br/>cinder/volume/rpcapi.py"]
    SRPC --> SMGR["SchedulerManager<br/>cinder/scheduler/manager.py"]
    SMGR --> FSCHED["FilterScheduler<br/>cinder/scheduler/filter_scheduler.py"]
    VRPC --> VMGR["VolumeManager<br/>cinder/volume/manager.py"]
    VMGR --> FLOW["taskflow flows<br/>cinder/volume/flows"]
    FLOW --> DRV["VolumeDriver<br/>cinder/volume/driver.py"]
    VMGR --> DB["DB API<br/>cinder/db/api.py"]
    SMGR --> DB
    BAPI --> BMGR["BackupManager<br/>cinder/backup/manager.py"]
    BMGR --> DB
    VAPI --> GL["Glance 封装<br/>cinder/image/glance.py"]
    VMGR --> NOVA["Nova 封装<br/>cinder/compute/nova.py"]
    DB --> OVO["OVO<br/>cinder/objects/base.py"]
    VMGR --> LOCK["coordination<br/>cinder/coordination.py"]
```

## 2. 模块×模块真实调用边明细

| 调用方模块 | 被调方模块 | 耦合介质 | 契约符号 | 证据锚点 |
|---|---|---|---|---|
| [api-service](api-service.md) | [volume-service](volume-service.md) | 同步函数调用 | `API.create` (`cinder/volume/api.py:218`) | `cinder/api/v3/volumes.py` controller 调用卷 API |
| volume-service | [scheduler](scheduler.md) | oslo.messaging RPC cast | `SchedulerAPI.create_volume` (`cinder/scheduler/rpcapi.py`) | `cinder/volume/api.py:130-131` 构造两个 RPC 客户端 |
| scheduler | volume-service | RPC cast（回投） | `VolumeAPI.create_volume(..., allow_reschedule=True)` (`cinder/scheduler/filter_scheduler.py:108`) | `cinder/scheduler/filter_scheduler.py:89-110` |
| scheduler | [data-and-adapter](data-and-adapter.md) | 参数化 SQL | `driver.volume_update_db` (`cinder/scheduler/driver.py`) | `cinder/scheduler/filter_scheduler.py:99-101` |
| volume-service | data-and-adapter | SQLAlchemy session | `volume_create`/`volume_update` (`cinder/db/api.py:232`、`:304`) | `cinder/volume/manager.py:583-670` 全流程 |
| volume-service | [drivers-and-targets](drivers-and-targets.md) | 插件方法调用 | `VolumeDriver.create_volume` (`cinder/volume/driver.py`) | taskflow 的驱动任务调用 |
| volume-service | Glance 封装 | HTTP SDK | `GlanceImageService.detail` (`cinder/image/glance.py:228`) | `cinder/volume/api.py:128-129` 构造 image_service |
| volume-service | Nova 封装 | HTTP SDK | `nova.API.extend_volume` (`cinder/compute/nova.py:245`) | 扩容事件经 `cinder/volume/manager.py` 发出 |
| volume/backup/scheduler | [context](../overview/glossary.md) | 进程内对象 | `RequestContext.elevated` (`cinder/context.py:155`) | 各 manager 入口普遍调用 |
| 全仓 | [policy](../contracts/error-codes.md) | 进程内函数调用 | `check_policy` (`cinder/volume/api.py:105`)、`enforce` (`cinder/policy.py:48`) | 每个业务 API 入口 |
| 全仓 | [quota](../business/create-volume.md) | reserve/commit 两阶段 | `QUOTAS.reserve`/`commit`/`rollback` (`cinder/quota.py:822`、`:1234`) | 创建/删除/扩容路径 |
| VolumeManager | coordination | 分布式锁 | `COORDINATOR.get_lock` (`cinder/coordination.py:116`) | `cinder/volume/manager.py:649` |
| DB API | OVO | 对象序列化 | `register_all`/`OBJ_VERSIONS` (`cinder/objects/base.py`) | `cinder/service.py:162-165` 记录版本 |

## 3. 变更爆炸半径与架构审计

- **高扇入核心底座（改签名必须全仓搜索调用点并跑全量单测）**：
  1. `cinder/context.py:46` `RequestContext`：被 api/manager/scheduler/backup 全量依赖，修改字段会波及策略、RPC 序列化与 DB 审计。
  2. `cinder/rpc.py:141` `get_client` / `:150` `get_server`：所有跨进程调用的唯一入口，改目标序列化需同步 OVO 版本（`cinder/service.py:162-165`）。
  3. `cinder/db/api.py:232` 起的 volume/snapshot/backup CRUD：被卷、调度、备份三条链共用，表结构变更需联动 [领域模型](../business/domain-models/index.md)。
  4. `cinder/quota.py:822` `QuotaEngine`：创建/删除/扩容/resize 都走 reserve/commit，改预留键会破坏一致性。
- **循环依赖与函数内延迟导入记录**：本仓服务间通过 RPC 解耦，未发现跨包 import 环；`cinder/volume/api.py:49-55` 顶部同时导入 scheduler_rpcapi、volume_rpcapi、flows 等，属于分层单向依赖，不存在运行时环。`cinder/cmd/*.py` 通过 `import` 触发 opt 注册（如 `cinder/common/config.py` 的副作用导入），属于启动期依赖，不属于业务循环。
- **内嵌/插件边界约定**：`cinder/volume/drivers/` 与 `cinder/zonemanager/drivers/` 通过 `setup.cfg:28-43` 的 entry_points 动态加载，源码修改无需改核心 import，但必须同步 [驱动与 target](drivers-and-targets.md) 与 [认知边界](../operations/boundary.md) 的动态分发清单。

## 4. 跨仓依赖矩阵（`repo_deps`）

本仓库为**单仓模式**，不存在仓到仓的代码依赖边；下表外部依赖均为「本仓 → 外部黑盒服务」，非跨仓源码依赖，故 `repoDeps = []`。

| 源仓 | 目标仓 | 依赖类型 | 具体契约接口 | 真实证据锚点 |
|---|---|---|---|---|
| `cinder`（本仓） | Glance（外部服务） | `http` | `GlanceClientWrapper.call` (`cinder/image/glance.py:179`) | `cinder/volume/api.py:128-129` |
| `cinder`（本仓） | Nova（外部服务） | `http` | `server_external_events.create` (`cinder/compute/nova.py:182`) | `cinder/volume/manager.py` 扩容路径 |
| `cinder`（本仓） | Keystone / Barbican（外部服务） | `sdk` | `novaclient` (`cinder/compute/nova.py:107`)、`ConfKeyManager` (`cinder/keymgr/conf_key_mgr.py:57`) | 配置 `auth_strategy` (`cinder/common/config.py:165`) |

**跨仓环检测结论**：未发现跨仓循环依赖；所有外部服务均为单向出向调用，无反向源码依赖。外部服务内部实现不可见，见 [认知边界](../operations/boundary.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 修改高扇入底座（context/rpc/db/quota/policy）前：必须按本页依赖边列出全部调用方，逐一核对签名，并运行 [构建与单测](../operations/dev-and-test.md) 中的全量回归。
- 新增 RPC 方法或改 cast/call 参数：同步 [调用链全景](../overview/callchain-panorama.md) 的桥接表与订阅端 manager 方法，避免消息无人消费。
- 新增驱动插件目录：按 entry_points 注册（`setup.cfg:28-43`），并在 [组件总表](index.md) 与 [认知边界](../operations/boundary.md) 更新归档记录。
