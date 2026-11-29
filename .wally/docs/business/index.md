---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths:
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/backup/manager.py
  - cinder/group/api.py
  - cinder/api/v3/router.py
  - cinder/quota.py
  - cinder/common/config.py
symbols:
  - API.create
  - API.attach
  - BackupManager.create_backup
  - group.api.API.create
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

本页全量归档 Cinder 对外业务用例与后台自动化闭环流程（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」结构化索引；业务域边界与全局不变量见 [业务架构全景](../overview/business-architecture.md)。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（`路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | 卷生命周期 | 创建卷（普通/镜像源/快照源/克隆源） | `POST /v3/{project_id}/volumes` (`cinder/api/v3/router.py:58-62` → `cinder/volume/api.py:218`) | `API → Quota → SchedulerAPI → FilterScheduler → VolumeRPC → VolumeManager/taskflow → Driver` | `volume`：`creating → available` | [create-volume.md](create-volume.md) |
| `WF-02` | 卷生命周期 | 挂载 / 卸载 / 连接握手 | `POST /v3/{project_id}/attachments` (`cinder/api/v3/router.py:180-184` → `cinder/volume/api.py:1989`) | `API.attach → VolumeRPC → VolumeManager.attach_volume → Driver.initialize_connection → Nova 事件` | `attachment` + `volume.status`：`available ↔ in-use` | [attach-detach-volume.md](attach-detach-volume.md) |
| `WF-03` | 数据保护 | 快照创建 / 删除 / 回滚 | `POST /v3/{project_id}/snapshots` (`cinder/api/v3/router.py:116-120` → `cinder/volume/api.py:809`)、`revert` (`cinder/api/v3/volumes.py:167`) | `API._create_snapshot → VolumeManager.create_snapshot → Driver` | `snapshot`：`creating → available → deleting` | [snapshot-volume.md](snapshot-volume.md) |
| `WF-04` | 数据保护 | 备份创建 / 恢复 / 删除 / 导出导入 | `POST /v3/{project_id}/backups` (`cinder/api/v3/router.py:174-178` → `cinder/backup/manager.py:279`) | `BackupAPI → BackupRPC → BackupManager(ThreadPool) → ChunkedBackupDriver → Swift/Ceph/NFS` | `backup`：`creating → available → restoring → deleted` | [backup-restore.md](backup-restore.md) |
| `WF-05` | 卷生命周期 | 迁移 / retype / 扩容 | `POST .../volumes/{id}/action` (`cinder/api/v3/router.py:59-62` → `cinder/volume/api.py:1412`、`:1551`、`:1401`) | `API → SchedulerManager → FilterScheduler.find_retype_backend → VolumeRPC → VolumeManager.generic migration` | `volume.migration_status`：`None → migrating → success/error` | [migrate-retype.md](migrate-retype.md) |
| `WF-06` | 卷组与复制 | 卷组/一致性组创建、组快照、复制 failover | `POST /v3/{project_id}/groups` (`cinder/api/v3/router.py:90-104` → `cinder/group/api.py:131`) | `GroupAPI → VolumeAPI → VolumeManager.create_group (cinder/volume/manager.py:2863) → Driver` | `group` / `group_snapshot` / 复制状态 | [业务架构全景](../overview/business-architecture.md) · [数据模型](domain-models/index.md) |

## 2. 业务域 ↔ 接口组 ↔ 下游封装 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属异常 / 降级标识 | 核心控制配置键 |
|---|---|---|---|---|
| 卷生命周期 | `/v3/{project_id}/volumes/*`（见 [API 参考](../contracts/api-reference.md)） | [Glance](../integrations/downstream/glance.md)、[KeyManager](../integrations/downstream/key-manager.md)、[Nova](../integrations/downstream/nova.md) | `VolumeNotFound` (`cinder/exception.py:332`)、`VolumeIsBusy` (`:428`)、`OverQuota` (`:546`)（见 [错误码字典](../contracts/error-codes.md)） | `enabled_backends` (`cinder/common/config.py:170`)、`default_volume_type` (`:137`)、`az_cache_duration` (`cinder/volume/api.py:73`) |
| 数据保护 | `/v3/{project_id}/snapshots/*`、`/v3/{project_id}/backups/*` | [备份存储](../integrations/downstream/backup-storage.md)、[Glance](../integrations/downstream/glance.md) | `SnapshotIsBusy` (`cinder/exception.py:432`)、`BackupDriverException` (`:154`)、`ImageTooBig` (`:264`) | `no_snapshot_gb_quota` (`cinder/common/config.py:174`)、`snapshot_same_host` (`cinder/volume/api.py:65`) |
| 资源调度 | 经卷创建/迁移间接触发（无独立入向路由） | 无外部下游，经 RPC 回投 cinder-volume | `NoValidBackend`、``reason=ex` (`cinder/scheduler/manager.py:364`) | `scheduler_max_attempts` (`cinder/scheduler/filter_scheduler.py:210`)、`scheduler_default_filters` |
| 卷组与复制 | `/v3/{project_id}/groups/*`、`group_types/*`、`group_snapshots/*` | 存储后端复制能力（[驱动与 target](../architecture/drivers-and-targets.md)） | `GroupTypeNotFound` (`cinder/exception.py:392`)、`ClusterNotFound` (`:484`) | `[nova]` / 后端复制配置组 |

## 3. 辅助能力索引（非 WF 主流程）

| 能力 | 源码锚点 | 归属文档 |
|---|---|---|
| 卷转移（transfer） | `cinder/transfer/api.py` | [扩展与管理接口](../contracts/api/extensions-and-admin.md) |
| 配额类/项目配额 | `cinder/quota.py:90` (`DbQuotaDriver`)、`:1234` (`QUOTAS`) | [创建卷流程](create-volume.md)、[配置手册](../contracts/configuration.md) |
| 消息资源（messages） | `cinder/api/v3/messages.py`、`cinder/message/` | [API 参考](../contracts/api-reference.md)、[排障 Runbook](../operations/runbook-and-observability.md) |
| Worker 清理 | `cinder/api/v3/workers.py`、`cinder/scheduler/manager.py:430` (`work_cleanup`) | [排障 Runbook](../operations/runbook-and-observability.md) |
| 服务/主机管理 | `cinder/api/contrib/services.py`、`hosts.py` | [扩展与管理接口](../contracts/api/extensions-and-admin.md) |

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. 新增业务流程：先在此表登记 `WF-*` 与触发入口，再补 [业务架构](../overview/business-architecture.md) 的域矩阵、对应流程专页与 [入向接口契约](../contracts/api-reference.md)。
2. 修改既有流程规则：改源码后同步对应流程页的符号调用树与精确规则表，并核对 [错误码字典](../contracts/error-codes.md) 的异常翻译是否仍成立。
3. 变更实体字段：联动 [领域数据模型](domain-models/index.md)、[数据适配层](../architecture/data-and-adapter.md) 与 [参数组装映射](../integrations/topology-and-mapping.md)。
4. 调整 WF 步骤涉及的下游：同步 [集成总览](../integrations/index.md) 的下游注册表与对应 `integrations/downstream/<target>.md` 契约页。
