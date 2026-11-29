---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths:
  - cinder/api/v3/router.py
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/volume/rpcapi.py
  - cinder/scheduler/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/db/api.py
  - cinder/rpc.py
  - cinder/image/glance.py
  - cinder/compute/nova.py
  - cinder/backup/manager.py
  - cinder/service.py
symbols:
  - API.create
  - VolumeManager.create_volume
  - SchedulerManager.create_volume
  - FilterScheduler.schedule_create_volume
  - VolumeAPI.create_volume
  - BackupManager.create_backup
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本页提炼贯穿全仓的四条主干执行链：同步 REST 请求链、异步 RPC 编排链、定时心跳/周期任务链与备份线程池链，以符号级条件调用树与静态跳转桥接表帮助 Agent 追踪跨进程执行流。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号 | 终点落点 | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 创建卷请求链 | 同步 REST + RPC fan-out | `APIRouter._setup_routes` (`cinder/api/v3/router.py:50`) | DB `volumes` + 存储驱动 | [创建卷](../business/create-volume.md) |
| `CC-02` | 调度→执行回投链 | 异步 RPC cast | `SchedulerManager.create_volume` (`cinder/scheduler/manager.py:175`) | `VolumeManager.create_volume` (`cinder/volume/manager.py:583`) | [调度引擎](../architecture/scheduler.md) |
| `CC-03` | 心跳与周期任务链 | 定时循环 | `Service.start` (`cinder/service.py:232`) | DB `services` + 后端能力缓存 | [部署与运行时](../operations/deployment-and-runtime.md) |
| `CC-04` | 备份/恢复链 | RPC cast + 线程池 | `BackupManager.create_backup` (`cinder/backup/manager.py:279`) | Swift/Ceph/NFS 备份存储 | [备份与恢复](../business/backup-restore.md) |

## 2. 符号级条件调用树

### `CC-01`：创建卷请求链

```text
POST /v3/{project_id}/volumes -> cinder/api/v3/router.py:50 APIRouter._setup_routes
  └─ cinder/api/v3/volumes.py VolumeController.create
       └─ cinder/volume/api.py:218 API.create(ctx, size, name, ...)
            ├─ [guard: 策略] cinder/volume/api.py:105 check_policy(ctx, 'create'|'create_from_image', target)
            │    └─ denied -> cinder/policy.py:48 enforce -> PolicyNotAuthorized
            ├─ [guard: 配额预留] cinder/quota.py:1234 QUOTAS.reserve -> {volumes:1, gigabytes:size}
            │    └─ 超限 -> OverQuota (rollback 见 cinder/quota.py:822)
            ├─ [if image_id] cinder/image/glance.py:228 GlanceImageService.detail -> image meta
            │    └─ 连接失败 -> cinder/image/glance.py:210 GlanceConnectionFailed
            ├─ [outbound: 调度] cinder/scheduler/rpcapi.py SchedulerAPI.create_volume(request_spec, ...)
            └─ [return] cinder/api/v3/volumes.py view -> HTTP 202 + volume dict
```

### `CC-02`：调度→执行回投链

```text
cinder/scheduler/manager.py:175 SchedulerManager.create_volume(ctx, volume, ...)
  └─ cinder/scheduler/filter_scheduler.py:89 FilterScheduler.schedule_create_volume
       ├─ [core: 选后端] cinder/scheduler/filter_scheduler.py:507 _schedule
       │    └─ cinder/scheduler/host_manager.py:447 get_filtered_backends -> :455 get_weighed_backends
       │         └─ 无候选 -> cinder/scheduler/filter_scheduler.py:92 NoValidBackend
       ├─ [persist: 落 host] cinder/scheduler/driver.py volume_update_db(ctx, volume_id, host, cluster)
       ├─ [if retry] cinder/scheduler/filter_scheduler.py:236 _populate_retry -> filter_properties['retry']
       └─ [outbound: RPC cast] cinder/volume/rpcapi.py VolumeAPI.create_volume(..., allow_reschedule=True)
            └─ cinder/service.py:255 rpc.get_server(target, endpoints) -> cinder/volume/manager.py:583 VolumeManager.create_volume
                 ├─ [lock] cinder/volume/manager.py:649 coordination.COORDINATOR.get_lock(locked_action)
                 ├─ [engine] cinder/volume/manager.py:602 create_volume.get_flow(...).run()
                 │    └─ 失败 -> OnFailureRescheduleTask.revert -> 回投 CC-02
                 └─ [finish] cinder/volume/manager.py:667 _update_allocated_capacity -> DB 落盘
```

### `CC-03`：心跳与周期任务链

```text
cinder/service.py:232 Service.start()
  ├─ [1. coordination] cinder/service.py:238 coordination.COORDINATOR.start()
  ├─ [2. init_host] cinder/service.py:241 manager.init_host(added_to_cluster=..., service_id=...)
  ├─ [3. RPC servers] cinder/service.py:254-283 主 topic / cinder-volume.<host> / cluster topic
  ├─ [4. heartbeat] cinder/service.py:288 FixedIntervalLoopingCall(report_state) interval=report_interval(10s)
  │    └─ cinder/service.py:476 report_state -> cinder/db/api.py:304 volume_update? 否：objects.Service.save()
  │         └─ DB 断连 -> cinder/service.py:511 DBConnectionError -> 标记 model_disconnected，不杀死线程
  └─ [5. periodic] cinder/service.py:300 FixedIntervalLoopingCall(periodic_tasks) interval=periodic_interval(60s)
       └─ cinder/service.py:474 manager.run_periodic_tasks(ctxt)
```

### `CC-04`：备份/恢复链

```text
POST /v3/{project_id}/backups -> cinder/api/v3/backups.py BackupController.create
  └─ cinder/backup/api.py API.create -> cinder/backup/rpcapi.py BackupAPI.create_backup (cast)
       └─ cinder/backup/manager.py:279 BackupManager.create_backup (ThreadPoolManager)
            ├─ [guard: 状态] backup.status 必须为 creating/available 等合法前置
            ├─ [if in-use] cinder/volume/manager.py get_backup_device -> 临时卷或临时快照
            ├─ [attach] cinder/backup/manager.py:878 _attach_device -> initialize_connection -> 设备路径
            ├─ [engine] cinder/backup/manager.py:385 _run_backup -> ChunkedBackupDriver.backup
            └─ [cleanup] cinder/backup/manager.py:270 清理临时卷/快照 + 更新 backup 状态
```

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表

静态搜索在 RPC cast、线程池、Paste 分发处会断链；下表显式连接投递点与消费入口。

| 投递方符号 | 桥接机制 | 实际接收执行入口 | 载荷结构 |
|---|---|---|---|
| `SchedulerAPI.create_volume` (`cinder/scheduler/rpcapi.py`) | oslo.messaging `cast`（topic=`cinder-volume`） | `VolumeManager.create_volume` (`cinder/volume/manager.py:583`) | `volume` 对象、`request_spec`、`filter_properties` |
| `VolumeAPI.create_volume` (`cinder/volume/rpcapi.py`) | RPC cast + 后端专属 topic `cinder-volume.<host>` (`cinder/service.py:262-269`) | `VolumeManager.create_volume` (`cinder/volume/manager.py:583`) | 同上 + `allow_reschedule` |
| `SchedulerAPI.create_volume` (`cinder/scheduler/manager.py:175`) | RPC cast（topic=`cinder-scheduler`，`cinder/common/constants.py:25`） | `SchedulerManager.create_volume` (`cinder/scheduler/manager.py:175`) | `request_spec`、`filter_properties` |
| `BackupAPI.create_backup` (`cinder/backup/rpcapi.py`) | RPC cast + `ThreadPoolManager` | `BackupManager.create_backup` (`cinder/backup/manager.py:279`) | `backup` 对象 |
| `cinder/service.py:288` `FixedIntervalLoopingCall` | eventlet 定时循环 | `Service.report_state` (`cinder/service.py:476`)、`Service.periodic_tasks` (`cinder/service.py:471`) | 无入参，使用 admin context |
| Paste `mapper.connect/resource` (`cinder/api/v3/router.py:50`) | Routes URL 映射 + WSGI | 各 controller 方法（如 `cinder/api/v3/volumes.py`） | `req`、`body`、`**kwargs` |
| `cinder/compute/nova.py:178` `_send_events` | HTTP REST（novaclient `server_external_events.create`） | Nova 服务端（外部黑盒） | `[{name, server_uuid, tag}]` |
| `cinder/image/glance.py:179` `GlanceClientWrapper.call` | HTTP REST（glanceclient 动态 `getattr(controller, method)`） | Glance 服务端（外部黑盒） | `method` + `**params` 字典 |

所有跨进程投递都复用同一个 RPC 客户端工厂 `rpc.get_client` (`cinder/rpc.py:141`) 与服务端工厂 `rpc.get_server` (`cinder/rpc.py:150`)，目标序列化由 `RequestContextSerializer` (`cinder/rpc.py:104`) 统一处理。

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 修改 `request_spec` 或 `filter_properties` 的键：同步 [参数组装映射](../integrations/topology-and-mapping.md) 的字段矩阵、`cinder/scheduler/filter_scheduler.py:53-64` 的 `populate_filter_properties` 与所有 RPC 调用方。
2. 改动 RPC cast/call 参数：按上表逐一核对投递/接收两侧签名，并运行 RPC 相关回归（命令见 [构建与单测](../operations/dev-and-test.md)）。
3. 调整定时周期：同步 `cinder/service.py:57-82` 的 opt 定义、`cinder/common/config.py` 的默认值与 [配置项全集](../contracts/configuration.md)。
4. 新增跨服务事件：更新 [Nova 下游契约](../integrations/downstream/nova.md) 与 [错误码字典](../contracts/error-codes.md) 的翻译规则；禁止仅在本页新增桥接边而不改源码。
