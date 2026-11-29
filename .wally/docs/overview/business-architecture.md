---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths:
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/scheduler/filter_scheduler.py
  - cinder/backup/manager.py
  - cinder/group/api.py
  - cinder/quota.py
  - cinder/policy.py
  - cinder/common/config.py
  - cinder/compute/nova.py
  - cinder/image/glance.py
symbols:
  - API.create
  - API.attach
  - VolumeManager.create_volume
  - FilterScheduler.schedule_create_volume
  - BackupManager.create_backup
  - group.api.API.create
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

Cinder 面向云主机用户、运维管理员与外部 OpenStack 服务三类触发角色，围绕「卷生命周期」形成创建→挂载→快照/备份→迁移/retype→删除的端到端闭环，并由调度器、配额与策略三条红线约束每个动作。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        User["用户 / python-cinderclient"]
        Admin["运维 / cinder-manage"]
        Service["Nova / Glance / Keystone"]
    end
    subgraph domains ["业务能力域"]
        D1["卷生命周期<br/>cinder/volume/api.py"]
        D2["数据保护<br/>cinder/backup/manager.py"]
        D3["资源调度<br/>cinder/scheduler/filter_scheduler.py"]
        D4["卷组与复制<br/>cinder/group/api.py"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["VolumeManager + taskflow"]
        C2["调度过滤/加权"]
        C3["Glance / Nova / KeyManager"]
    end
    User --> D1
    Admin --> D1
    Service --> D1
    User --> D2
    D1 --> D3
    D1 --> C1
    D2 --> C1
    D3 --> C2
    D1 --> C3
    D2 --> C3
    D1 --> D4
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 卷生命周期 | 创建、查询、删除、扩容、挂载/卸载、连接握手 | `volume`, `attachment` | `cinder/volume/api.py:218`、`cinder/volume/manager.py:583` | `QUOTAS` 两阶段预留（`cinder/quota.py:1234`）、`check_policy`（`cinder/volume/api.py:105`） | [业务总表](../business/index.md) |
| `DOM-02` | 数据保护 | 快照创建/删除/回滚、备份创建/恢复/导出导入 | `snapshot`, `backup` | `cinder/volume/api.py:809`、`cinder/backup/manager.py:279` | in-use 卷快照需 force；增量备份依赖 `parent_id` | [备份与恢复](../business/backup-restore.md) |
| `DOM-03` | 资源调度 | 按容量/AZ/能力过滤并加权选后端，支持重试 | `request_spec`, `filter_properties` | `cinder/scheduler/filter_scheduler.py:89`、`host_manager.py:361` | `scheduler_max_attempts`（`cinder/scheduler/filter_scheduler.py:210`）、`NoValidBackend` 短路 | [调度引擎](../architecture/scheduler.md) |
| `DOM-04` | 卷组与复制 | 一致性组/通用卷组、组快照、复制 failover/freeze | `group`, `group_snapshot` | `cinder/group/api.py:131`、`cinder/volume/manager.py:2863` | 组类型 extra_specs 与复制状态校验 | [迁移与 retype](../business/migrate-retype.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口 | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 创建卷（含镜像/快照源） | `POST /v3/{project_id}/volumes` (`cinder/api/v3/volumes.py:52` → `cinder/volume/api.py:218`) | `API → QuotaReserve → SchedulerAPI → FilterScheduler → VolumeRPC → VolumeManager/taskflow → Driver` | `creating → available` | [创建卷](../business/create-volume.md) |
| `WF-02` | 挂载/卸载与连接握手 | `POST /v3/{project_id}/attachments` (`cinder/api/v3/attachments.py`) | `API.attach → VolumeRPC → VolumeManager.attach_volume → Driver.initialize_connection → Nova 事件` | `available → in-use → available` | [挂载与卸载](../business/attach-detach-volume.md) |
| `WF-03` | 快照与回滚 | `POST /v3/{project_id}/snapshots`、`POST .../volumes/{id}/action` (`revert`) | `API._create_snapshot → VolumeManager.create_snapshot → Driver` | `creating → available → deleting` | [快照与回滚](../business/snapshot-volume.md) |
| `WF-04` | 备份与恢复 | `POST /v3/{project_id}/backups` (`cinder/api/v3/backups.py`) | `BackupAPI → BackupRPC → BackupManager → ChunkedBackupDriver → Swift/Ceph/NFS` | `creating → available → restoring → available` | [备份与恢复](../business/backup-restore.md) |
| `WF-05` | 迁移 / retype / 扩容 | `POST .../volumes/{id}/action` (`migrate`/`retype`/`extend`) | `API → SchedulerManager → FilterScheduler.find_retype_backend → VolumeRPC → VolumeManager.generic migration` | `migrating → success/error` | [迁移与 retype](../business/migrate-retype.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **权限与资源归属不变量**：每次业务动作前置 `check_policy(context, action, target_obj)`，target 由 `project_id`/`user_id` 构造（`cinder/volume/api.py:105-119`）；管理员判定走 `check_is_admin`（`cinder/policy.py:75`）。
2. **配额与容量不变量**：卷数量/容量必须先 reserve 后 commit，回滚走 `QUOTAS.rollback`（`cinder/quota.py:822`、`cinder/quota.py:1234`）；`per_volume_gigabytes` 超限直接拒绝。
3. **写时补偿不变量**：创建卷经 taskflow 执行，任一阶段失败必须 revert（`cinder/volume/manager.py:633-667`），且 reschedule 时不做重复容量累加。
4. **并发互斥不变量**：删除中的快照/源卷以 `"%s-%s" % (id, 'delete_snapshot')` 为锁键通过 `COORDINATOR.get_lock` 保护（`cinder/volume/manager.py:624-650`、`cinder/coordination.py:116`）。
5. **外部状态不变量**：对 Nova 的扩容通知是 best-effort（`cinder/compute/nova.py:178-203`），不得因外部返回异常而回滚本地已提交状态；对 Glance 的镜像元数据读取失败则显式抛 `GlanceConnectionFailed`（`cinder/image/glance.py:179-217`）。

业务域的准入阈值与开关集中在 `cinder/common/config.py`：后端枚举来自 `enabled_backends` (`cinder/common/config.py:170`)，可用区回退来自 `allow_availability_zone_fallback` (`cinder/common/config.py:131`)，认证策略来自 `auth_strategy` (`cinder/common/config.py:165`)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

- 新增业务动作：先登记本表 `WF-*` 并补 [业务总表](../business/index.md)，再补入向契约（[API 参考](../contracts/api-reference.md)）与策略规则（`etc/cinder/policy.json`）。
- 修改配额阈值：同步 `cinder/quota.py` 资源类、`cinder/quota_utils.py` 换算与 [创建卷流程](../business/create-volume.md) 的 reserve/commit 步骤。
- 调整跨服务通知：同步 [Nova 下游契约](../integrations/downstream/nova.md) 的事件字典与 [错误码字典](../contracts/error-codes.md) 的翻译矩阵。
- 改动卷组语义：必须同时检查 `cinder/group/api.py:131` 与 `cinder/volume/manager.py:2863` 起的 group 流程，并运行组相关单测（映射见 [构建与单测](../operations/dev-and-test.md)）。
