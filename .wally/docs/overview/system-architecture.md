---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths:
  - cinder/cmd/api.py
  - cinder/cmd/volume.py
  - cinder/cmd/scheduler.py
  - cinder/cmd/backup.py
  - cinder/service.py
  - cinder/wsgi/wsgi.py
  - etc/cinder/api-paste.ini
  - cinder/api/v3/router.py
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/scheduler/host_manager.py
  - cinder/db/api.py
  - cinder/rpc.py
  - cinder/context.py
  - cinder/policy.py
  - cinder/coordination.py
symbols:
  - WSGIService
  - Service.start
  - APIRouter._setup_routes
  - API.create
  - VolumeManager.create_volume
  - FilterScheduler.schedule_create_volume
  - HostManager
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

Cinder 是以事件驱动 + RPC 解耦的多进程分布式块存储服务：REST API 进程负责协议与鉴权，Scheduler 负责后端选择，cinder-volume 按后端进程承载驱动执行，cinder-backup 独立处理备份；在线读写路径与核心状态机严格分层，禁止跨层直连。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        HTTP["cinder-api WSGI<br/>cinder/cmd/api.py"]
        CLI["cinder-manage / rtstool<br/>cinder/cmd/manage.py"]
    end
    subgraph orch ["编排与调度层"]
        VAPI["卷 API 编排<br/>cinder/volume/api.py"]
        SCHED["FilterScheduler<br/>cinder/scheduler/filter_scheduler.py"]
    end
    subgraph exec ["执行与引擎层"]
        VMGR["VolumeManager + taskflow<br/>cinder/volume/manager.py"]
        BMGR["BackupManager<br/>cinder/backup/manager.py"]
    end
    subgraph infra ["存储与适配层"]
        DB["cinder/db/api.py"]
        RPC["oslo.messaging<br/>cinder/rpc.py"]
        DRV["VolumeDriver / targets<br/>cinder/volume/driver.py"]
        EXT["外部下游封装<br/>glance / nova / keymgr"]
    end
    HTTP --> VAPI
    CLI --> DB
    VAPI --> SCHED
    VAPI --> RPC
    SCHED --> RPC
    RPC --> VMGR
    RPC --> BMGR
    VMGR --> DB
    VMGR --> DRV
    BMGR --> EXT
    VAPI --> EXT
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `cinder/api/`、`cinder/wsgi/`、`cinder/cmd/` | Paste 中间件洋葱链、版本协商、鉴权、路由分发、CLI 入口 | 禁止在 controller 内直拼 SQL 或驱动私有字典；所有业务下沉到 `cinder/volume/api.py:122` |
| 编排与调度层 | `cinder/volume/api.py:218`、`cinder/scheduler/` | 策略校验、配额、RequestSpec 组装、过滤/加权选后端 | 禁止在 scheduler 内直接调用存储驱动（`cinder/scheduler/filter_scheduler.py:108` 只经 RPC 回投） |
| 执行与引擎层 | `cinder/volume/manager.py:184`、`cinder/volume/flows/`、`cinder/backup/manager.py:84` | taskflow 事务编排、状态机、驱动作执行、失败补偿 | 禁止跳过 taskflow 直接写状态；写操作必须可 revert（详见 [高危雷区](../operations/pitfalls-and-adr.md)） |
| 存储与适配层 | `cinder/db/`、`cinder/objects/`、`cinder/rpc.py:55`、`cinder/volume/drivers/` | 参数化 SQL、对象版本序列化、消息总线、驱动插件 | 外部域名与凭据一律走配置项（`cinder/common/config.py:47`），禁止硬编码 |

## 2. 进程启动装配与停机序列

```text
cinder/cmd/api.py:47 main()
  ├─ [1. 对象注册] objects.register_all() → 载入全部 OVO 与版本表
  ├─ [2. 配置] CONF(sys.argv[1:], project='cinder') → config.set_middleware_defaults() (cinder/common/config.py:222)
  ├─ [3. 日志/补丁] logging.setup + utils.monkey_patch() (cinder/cmd/api.py:53-55)
  ├─ [4. 总线] rpc.init(CONF) (cinder/rpc.py:55)
  └─ [5. 服务] WSGIService('osapi_volume') (cinder/service.py:533) + process_launcher().launch_service(workers=...) → wait()

cinder/cmd/volume.py:70 main()
  ├─ [1. 配置] priv_context.init(root_helper=...) (cinder/cmd/volume.py:77)
  ├─ [2. 逐后端] for backend in CONF.enabled_backends (cinder/cmd/volume.py:84-108)
  │    ├─ host = "%s@%s" % (backend_host or CONF.host, backend) (:88)
  │    └─ Service.create(binary='cinder-volume', coordination=True, cluster=...) (:94-98)
  └─ [3. 启动] Service.start() (cinder/service.py:232) → manager.init_host → RPC server → 定时心跳与周期任务

cinder/cmd/scheduler.py:45 main()
  └─ Service.create(binary='cinder-scheduler') (:54) → service.serve/wait (:55-56)

备份进程：cinder/cmd/backup.py:47 main() → service.Service.create(binary='cinder-backup') (cinder/cmd/backup.py:57)；后端过滤与加权由 HostManager (cinder/scheduler/host_manager.py:361) 提供，维护 BackendState/PoolState 能力视图。

停机：Service.stop() (cinder/service.py:429-453) → 依次停 RPC server / 定时循环 / coordination，再 graceful 停根服务；wait() (:455-469) 等待各 RPC server 收尾。
```

WSGI 应用由 `cinder/wsgi/wsgi.py:38-46` 的 `initialize_application()` 通过 Paste 加载 `osapi_volume`；`etc/cinder/api-paste.ini:5-10` 将 `/`、`/v1`、`/v2`、`/v3` 分流，`:14-28` 定义 noauth/keystone/keystone_nolimit 三条中间件链，`:52-59` 把 apiv3 绑定到 `cinder/api/v3/router.py:46` 的 `APIRouter`。

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `check_policy` (`cinder/volume/api.py:105-119`)、`enforce` (`cinder/policy.py:48`)、`check_is_admin` (`cinder/policy.py:75`) | 从 `RequestContext` 提取 `project_id`/`user_id` 作为策略 target；`cinder/context.py:83-91` 仅保留 identity/compute/object-store/image 四类服务目录 |
| 并发、锁与线程卸载 | `COORDINATOR` (`cinder/coordination.py:116`)、`get_lock` (`cinder/volume/manager.py:649`)、`eventlet.monkey_patch()` (`cinder/cmd/api.py:21`) | 删除中的快照/卷以 `snap_id-delete_snapshot` 形式的锁键互斥；WSGI 由 oslo.service 多 worker 进程并发，非单进程线程池 |
| 缓存与指纹失效 | `az_cache_duration` (`cinder/common/config.py:73`)、`list_availability_zones` (`cinder/volume/api.py:137-175`) | AZ 列表按 `az_cache_duration` 秒缓存；写路径无通用指纹缓存，状态以 DB 为准 |
| 异常到协议状态映射 | `FaultWrapper` (`cinder/api/middleware/fault.py`)、`ConvertedException` (`cinder/exception.py:50`) | 内部异常统一转 HTTP 错误体（全表见 [错误码字典](../contracts/error-codes.md)） |
| 外部边界与默认降级 | `GlanceClientWrapper.call` (`cinder/image/glance.py:179`)、`novaclient` (`cinder/compute/nova.py:107`) | 外部服务未配置或超时抛领域异常，不做静默数据造假；下游字典契约见 [上下游集成总览](../integrations/index.md) |
| 分布式状态一致性 | `report_state` (`cinder/service.py:476-526`)、`report_interval` (`cinder/service.py:58`) | 心跳 10s、周期任务 60s；服务 down 阈值 `service_down_time` 默认 60s 且会被自动上调到 `2.5×report_interval` |

## 4. 分层间的强制契约

1. **API 层到编排层**：HTTP controller 只做校验与视图序列化，业务入口统一为 `API.create` (`cinder/volume/api.py:218`)、`API.delete` (`cinder/volume/api.py:388`) 等；策略与配额在入口处前置。
2. **编排层到调度层**：`cinder/volume/api.py:130-131` 持有 `SchedulerAPI` 与 `VolumeAPI`，所有跨进程调用经 `cinder/rpc.py:141` 的 `get_client`，不允许直接 import manager 方法。
3. **调度层到执行层**：`FilterScheduler.schedule_create_volume` (`cinder/scheduler/filter_scheduler.py:89-110`) 先 `driver.volume_update_db` 落 host，再 `volume_rpcapi.create_volume(..., allow_reschedule=True)`，保证失败可回投。
4. **执行层到存储层**：`VolumeManager.create_volume` (`cinder/volume/manager.py:583-670`) 经 taskflow 执行，所有 DB 写入走 `cinder/db/api.py:232` 等参数化函数（详见 [数据适配层](../architecture/data-and-adapter.md)）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增服务二进制：同步 `setup.cfg:48-58` 入口、`cinder/cmd/` 启动脚本、`cinder/service.py:118` 的 Service 子类参数与 [部署拓扑](../operations/deployment-and-runtime.md)。
- 修改 RPC topic 或对象版本：回查 `cinder/common/constants.py:25-27`、`cinder/service.py:162-165` 的版本写入与 [主干调用链](callchain-panorama.md) 的桥接表。
- 改动 Paste 中间件顺序：同步 `etc/cinder/api-paste.ini:14-28`、`cinder/common/config.py:222-247` 的 CORS 默认值与 [入向接口契约](../contracts/api-reference.md) 的鉴权章节。
- 调整 taskflow 阶段：必须同步 [创建卷流程](../business/create-volume.md) 的符号调用树与 [高危雷区](../operations/pitfalls-and-adr.md) 的补偿条目，并运行对应回归用例（命令见 [构建与单测](../operations/dev-and-test.md)）。
