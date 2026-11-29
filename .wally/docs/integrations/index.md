---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths:
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/manager.py
  - cinder/backup/manager.py
  - cinder/image/glance.py
  - cinder/compute/nova.py
  - cinder/keymgr/conf_key_mgr.py
  - cinder/zonemanager/fc_zone_manager.py
  - cinder/volume/drivers/lvm.py
  - cinder/rpc.py
symbols:
  - GlanceClientWrapper.call
  - nova.API.extend_volume
  - ConfKeyManager
  - ZoneManager
  - rpc.get_client
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md]
---

# 上下游集成与调用拓扑总览

本页汇总 Cinder 全部组件「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记所有外部下游依赖系统的业务封装入口；字段级映射见 [参数组装映射](topology-and-mapping.md)，各下游真实请求/返回字典在 `downstream/` 子页独立展开。

## 1. 上下游调用拓扑图

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        REST["REST / CLI<br/>cinder/api + cinder/cmd"]
        TIMER["定时心跳 / 周期任务<br/>cinder/service.py"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        VAPI["卷编排<br/>cinder/volume/api.py"]
        VMGR["执行引擎<br/>cinder/volume/manager.py"]
        SMGR["调度引擎<br/>cinder/scheduler/manager.py"]
        BMGR["备份引擎<br/>cinder/backup/manager.py"]
        BUS["RPC 总线<br/>cinder/rpc.py"]
    end
    subgraph outbound ["外部下游系统"]
        GL["Glance"]
        NOVA["Nova"]
        KM["KeyManager / Barbican"]
        FC["FC 交换机"]
        BK["备份存储"]
        ST["存储后端"]
    end
    REST --> VAPI
    REST --> BMGR
    TIMER --> VMGR
    VAPI --> BUS
    SMGR --> BUS
    BUS --> VMGR
    VAPI --> GL
    VMGR --> NOVA
    VAPI --> KM
    VMGR --> FC
    BMGR --> BK
    VMGR --> ST
```

## 2. 仓内组件双向速查表

| 本仓组件 | 源码路径 | 直接上游调用方 | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| API 接入 | `cinder/api/`、`cinder/wsgi/` | 外部客户端 / 其它 OpenStack 服务 | 卷编排、备份 API | — | [api-service.md](../architecture/api-service.md) |
| 卷编排 | `cinder/volume/api.py:218` | API 接入 | 配额、策略、SchedulerAPI、VolumeAPI | [Glance](downstream/glance.md)、[KeyManager](downstream/key-manager.md) | [volume-service.md](../architecture/volume-service.md) |
| 调度引擎 | `cinder/scheduler/manager.py:175` | 卷编排（RPC） | HostManager、DB API | — | [scheduler.md](../architecture/scheduler.md) |
| 执行引擎 | `cinder/volume/manager.py:583` | 调度引擎（RPC cast） | taskflow、驱动、DB、coordination | [Nova](downstream/nova.md)、[FC 分区](downstream/fc-zoning.md)、存储后端 | [volume-service.md](../architecture/volume-service.md) |
| 备份引擎 | `cinder/backup/manager.py:279` | 备份 API（RPC cast） | Volume 驱动、DB | [备份存储](downstream/backup-storage.md) | [备份流程](../business/backup-restore.md) |
| RPC 总线 | `cinder/rpc.py:55` | 全部服务进程 | oslo.messaging（外部消息总线） | — | [模块依赖矩阵](../architecture/module-dep-matrix.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> **强制区分传输底座与业务封装层**：`cinder/rpc.py:141` 的 `get_client`/`:150` 的 `get_server` 是仓内服务间传输底座，各具体外部系统的业务字典拼装分布在 `cinder/image/`、`cinder/compute/`、`cinder/keymgr/`、`cinder/zonemanager/`、`cinder/backup/drivers/`、`cinder/volume/drivers/`，逐一下表登记。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层客户端 / 底座 | 本仓业务封装文件（组装参数层） | 配置来源 | 出向字典契约专页 |
|---|---|---|---|---|---|---|
| Glance | 镜像元数据查询、镜像上传、镜像位置管理 | HTTP REST；`GlanceClientWrapper.call` 按 `glanceclient.exc` 判定，重试 `1+glance_num_retries` 次 | `glanceclient.Client` (`cinder/image/glance.py:104`) | `cinder/image/glance.py:147` (`GlanceClientWrapper`)、`:220` (`GlanceImageService`) | `cinder/image/glance.py:42-65` | [glance.md](downstream/glance.md) |
| Nova | 卷挂载/扩容事件通知、实例查询、辅助快照、卷更新 | HTTP REST；事件 response 逐项 `code == 200` 判定 (`cinder/compute/nova.py:192-203`) | `novaclient.Client` (`cinder/compute/nova.py:156`) | `cinder/compute/nova.py:170` (`API`) | `[nova]` 段 (`cinder/compute/nova.py:52-82`) | [nova.md](downstream/nova.md) |
| KeyManager / Barbican | 卷加密密钥创建/读取/存储/删除 | castellan 接口；`context is None` → `NotAuthorized`；id 不匹配 → `KeyError` | `castellan.key_manager` | `cinder/keymgr/conf_key_mgr.py:57` (`ConfKeyManager`) | `[key_manager] fixed_key` (`cinder/keymgr/conf_key_mgr.py:45`) | [key-manager.md](downstream/key-manager.md) |
| FC 交换机（Brocade / Cisco） | 光纤通道分区（zone/alias）增删与启用 | Brocade HTTP `errorCode` / SSH CLI；Cisco NX-OS CLI | `brcd_http_fc_zone_client` / `*_cli` | `cinder/zonemanager/fc_zone_manager.py`、`drivers/brocade/`、`drivers/cisco/` | zonemanager 配置 | [fc-zoning.md](downstream/fc-zoning.md) |
| 备份存储（Swift / Ceph / NFS / GlusterFS / GCS / TSM / Posix） | 卷备份数据落盘、恢复、导出/导入 | 各驱动 SDK/文件系统 API；异常转 `BackupDriverException` (`cinder/exception.py:154`) | 各后端 SDK / 文件 IO | `cinder/backup/drivers/`（swift/ceph/nfs/posix 等） | 各 backup backend 配置组 | [backup-storage.md](downstream/backup-storage.md) |
| 存储后端（LVM / NetApp / Dell EMC / Hitachi 等 30+ 驱动） | 卷/快照/连接协议的后端执行 | `VolumeDriver` 契约 (`cinder/volume/driver.py`)；经 rootwrap 执行特权命令 | driver SDK / CLI / iSCSI target（如 `LVMVolumeDriver` (`cinder/volume/drivers/lvm.py:85`)） | `cinder/volume/drivers/`、`cinder/volume/targets/`、`cinder/brick/` | `enabled_backends` (`cinder/common/config.py:170`) | [架构：驱动与 target](../architecture/drivers-and-targets.md) |
| oslo.messaging（RabbitMQ 等） | 服务间 RPC/notify 总线 | topic + 版本协商 | `oslo_messaging` | `cinder/rpc.py:55` (`init`)、`:141` (`get_client`) | `transport_url` 等（oslo.config） | [模块依赖矩阵](../architecture/module-dep-matrix.md) |
| Keystone | 鉴权令牌校验、服务目录查询 | keystonemiddleware / keystoneauth | `auth_token` filter (`etc/cinder/api-paste.ini:74`) | `cinder/api/middleware/auth.py`、`cinder/compute/nova.py:95` | `[keystone_authtoken]` / `[nova]` | [鉴权与配置](../contracts/configuration.md) |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- 给某下游方法新增入参键：改对应 `downstream/<target>.md` 记录的封装字典组装 → 核对第 2 节上游调用点 → 更新 [参数组装映射](topology-and-mapping.md) → 补下游 Mock 单测（映射见 [构建与单测](../operations/dev-and-test.md)）。
- 修改下游超时/重试：同步 [配置手册](../contracts/configuration.md) 的配置键与各下游页的「连接契约」段，禁止只改代码不改文档。
- 新增外部系统：在本表登记新行，并在 `integrations/downstream/` 新建独立契约页（每下游独立成篇），同时在 [认知边界](../operations/boundary.md) 补外部黑盒清单。
- 改动 RPC topic：同步 `cinder/common/constants.py:25-27`、`cinder/service.py:254-283` 与 [调用链全景](../overview/callchain-panorama.md) 的桥接表。
