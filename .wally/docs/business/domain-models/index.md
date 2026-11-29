---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [cinder/db/sqlalchemy/models.py, cinder/objects/volume.py, cinder/objects/snapshot.py, cinder/objects/backup.py, cinder/objects/service.py, cinder/objects/request_spec.py, cinder/objects/base.py, cinder/db/api.py]
symbols: [Volume, Snapshot, Backup, Service, Group, RequestSpec, VolumeProperties, CinderPersistentObject, OBJ_VERSIONS, CinderObjectRegistry, volume_create, volume_update, volume_attach, volume_attached, snapshot_create, backup_create]
upstream: [business/index.md]
downstream: [architecture/data-and-adapter.md]
---

# Cinder 核心领域模型与数据模型总览

持久化权威在 SQLAlchemy ORM 模型（`cinder/db/sqlalchemy/models.py:240` (`Volume`)），版本化对象层定义字段契约与状态机（`cinder/objects/volume.py:52` (`Volume`)），所有写入收敛到 `cinder/db/api.py:232` (`volume_create`) 一类的 Writer 函数，读取消费方集中在卷 API、卷 Manager 与调度器。RequestSpec 为纯内存 OVO（`cinder/objects/request_spec.py:22` (`RequestSpec`)），不落数据库，仅随 RPC 传输。相关上下游：[存储与适配层架构](../../architecture/data-and-adapter.md)、[卷服务工作流](../../architecture/volume-service.md)、[调度器数据流](../../architecture/scheduler.md)。

## 1. 实体与存储关系图

```mermaid
erDiagram
    VOLUMES ||--o{ SNAPSHOTS : "volume_id"
    VOLUMES ||--o{ VOLUME_ATTACHMENT : "volume_id"
    VOLUMES ||--o{ VOLUME_METADATA : "volume_id"
    VOLUMES ||--o{ BACKUPS : "volume_id"
    BACKUPS ||--o{ BACKUPS : "parent_id"
    SNAPSHOTS ||--o{ SNAPSHOT_METADATA : "snapshot_id"
    BACKUPS ||--o{ BACKUP_METADATA : "backup_id"
    GROUPS ||--o{ VOLUMES : "group_id"
    GROUPS ||--o{ GROUP_SNAPSHOTS : "group_id"
    GROUP_SNAPSHOTS ||--o{ SNAPSHOTS : "group_snapshot_id"
    VOLUME_TYPES ||--o{ VOLUMES : "volume_type_id"
    CLUSTERS ||--o{ SERVICES : "cluster_name"

    VOLUMES {
        string id PK
        string status
        integer size
        string host
        string cluster_name
        string volume_type_id
        string group_id
    }
    SNAPSHOTS {
        string id PK
        string volume_id
        string status
        integer volume_size
        string progress
    }
    BACKUPS {
        string id PK
        string volume_id
        string status
        string parent_id
        integer object_count
    }
    VOLUME_ATTACHMENT {
        string id PK
        string volume_id
        string attach_status
        string attach_mode
        string mountpoint
    }
    VOLUME_METADATA {
        integer id PK
        string key
        string value
        string volume_id
    }
    SNAPSHOT_METADATA {
        integer id PK
        string key
        string value
        string snapshot_id
    }
    BACKUP_METADATA {
        integer id PK
        string key
        string value
        string backup_id
    }
    GROUPS {
        string id PK
        string group_type_id
        string status
        string cluster_name
    }
    GROUP_SNAPSHOTS {
        string id PK
        string group_id
        string group_type_id
        string status
    }
    VOLUME_TYPES {
        string id PK
        string name
        boolean is_public
        string qos_specs_id
    }
    CLUSTERS {
        integer id PK
        string name
        string binary
        integer race_preventer
    }
    SERVICES {
        integer id PK
        string host
        string binary
        string topic
        string cluster_name
    }
    QUOTAS {
        integer id PK
        string project_id
        string resource
        integer hard_limit
    }
}
```

图中 13 个节点全部来自真实表名：`volumes`（`cinder/db/sqlalchemy/models.py:242`）、`snapshots`（`cinder/db/sqlalchemy/models.py:658`）、`backups`（`cinder/db/sqlalchemy/models.py:724`）、`volume_attachment`（`cinder/db/sqlalchemy/models.py:343`）、`volume_metadata`（`cinder/db/sqlalchemy/models.py:315`）、`snapshot_metadata`（`cinder/db/sqlalchemy/models.py:708`）、`backup_metadata`（`cinder/db/sqlalchemy/models.py:761`）、`groups`（`cinder/db/sqlalchemy/models.py:180`）、`group_snapshots`（`cinder/db/sqlalchemy/models.py:221`）、`volume_types`（`cinder/db/sqlalchemy/models.py:364`）、`clusters`（`cinder/db/sqlalchemy/models.py:107`）、`services`（`cinder/db/sqlalchemy/models.py:66`）、`quotas`（`cinder/db/sqlalchemy/models.py:581`）。`QUOTAS` 无外键边，按 `project_id` + `resource` 唯一定位（`cinder/db/sqlalchemy/models.py:584`）。`BACKUPS.volume_id` 为逻辑引用，ORM 未声明 `ForeignKey`（`cinder/db/sqlalchemy/models.py:734`）。OVO 层用泛型承载懒加载关系，记法如下。

```mermaid
classDiagram
    class CinderPersistentObject {
        +created_at
        +updated_at
        +deleted_at
        +deleted
    }
    class ListOfObjectsField~T~ {
        +items
    }
    class ObjectField~T~ {
        +value
    }
    class Volume
    class VolumeList
    CinderPersistentObject <|-- Volume
    VolumeList --> ListOfObjectsField~T~ : "objects"
    Volume --> ObjectField~T~ : "cluster"
```

对应实例：`cinder/objects/volume.py:121` 的 `volume_attachment` 声明为 `ObjectField('VolumeAttachmentList')`，`cinder/objects/volume.py:571` 的 `objects` 声明为 `ListOfObjectsField('Volume')`；`cinder/objects/volume.py:65` 的 `OPTIONAL_FIELDS` 列出 9 个可懒加载属性。

## 2. 精确字段字典（Exact Schema Dictionary）

> 字段名、类型、默认值与枚举全部取自 ORM 列定义、OVO `fields` 字典及枚举类源码，未定义字段不列入。

### 2.1 Volume 与 Volume 附属表

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `volumes.id` | DB `String(36)` PK；OVO `UUIDField()` | 必填，创建时生成 | 不可变主键 | `cinder/db/sqlalchemy/models.py:243`；`cinder/objects/volume.py:70` |
| `volumes._name_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 仅供 `name_id` 属性间接访问 | `cinder/db/sqlalchemy/models.py:244`；`cinder/objects/volume.py:71` |
| `volumes.ec2_id` | DB `Integer`；OVO `UUIDField(nullable=True)` | 可空 | 兼容旧 EC2 标识 | `cinder/db/sqlalchemy/models.py:258`；`cinder/objects/volume.py:72` |
| `volumes.user_id` / `volumes.project_id` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 归属租户 | `cinder/db/sqlalchemy/models.py:259-260`；`cinder/objects/volume.py:73-74` |
| `volumes.snapshot_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 源快照引用 | `cinder/db/sqlalchemy/models.py:262`；`cinder/objects/volume.py:76` |
| `volumes.cluster_name` | DB `String(255)` nullable；OVO `StringField(nullable=True)` | 可空 | 集群名优先于 `host` 作为 RPC 目标（`cinder/objects/base.py:475-482`） | `cinder/db/sqlalchemy/models.py:264`；`cinder/objects/volume.py:78` |
| `volumes.host` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 后端 host | `cinder/db/sqlalchemy/models.py:265`；`cinder/objects/volume.py:81` |
| `volumes.size` | DB `Integer`；OVO `IntegerField(nullable=True)` | 可空，读取时按 `0` 回退 | 单位 GiB | `cinder/db/sqlalchemy/models.py:266`；`cinder/objects/volume.py:82` |
| `volumes.status` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 无枚举约束：ORM 定义处注释标注需后续枚举化 | `cinder/db/sqlalchemy/models.py:268`；`cinder/objects/volume.py:84` |
| `volumes.attach_status` | DB `String(255)`；OVO `VolumeAttachStatusField(nullable=True)` | 可空 | `attached`｜`attaching`｜`detached`｜`reserved`｜`error_attaching`｜`error_detaching`｜`deleted` | `cinder/db/sqlalchemy/models.py:269`；`cinder/objects/volume.py:85`；`cinder/objects/fields.py:151-161` |
| `volumes.migration_status` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 迁移结束时由 `finish_volume_migration` 重置 | `cinder/db/sqlalchemy/models.py:270`；`cinder/objects/volume.py:494-496` |
| `volumes.scheduled_at` / `launched_at` / `terminated_at` | DB `DateTime`；OVO `DateTimeField(nullable=True)` | 可空 | 生命周期时间戳 | `cinder/db/sqlalchemy/models.py:272-274`；`cinder/objects/volume.py:88-90` |
| `volumes.display_name` / `display_description` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 用户可见名称与描述 | `cinder/db/sqlalchemy/models.py:276-277`；`cinder/objects/volume.py:92-93` |
| `volumes.provider_location` / `provider_auth` / `provider_geometry` / `provider_id` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 驱动私有定位信息 | `cinder/db/sqlalchemy/models.py:279-282`；`cinder/objects/volume.py:95-98` |
| `volumes.volume_type_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 关联 `volume_types.id` | `cinder/db/sqlalchemy/models.py:284`；`cinder/objects/volume.py:100` |
| `volumes.source_volid` / `encryption_key_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 克隆源卷与密钥 ID | `cinder/db/sqlalchemy/models.py:285-286`；`cinder/objects/volume.py:101-102` |
| `volumes.consistencygroup_id` / `group_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 分别关联 `consistencygroups` 与 `groups` | `cinder/db/sqlalchemy/models.py:288-289`；`cinder/objects/volume.py:104-105` |
| `volumes.bootable` / `multiattach` | DB `Boolean`；OVO `BooleanField` | 默认 `False` | `multiattach` 决定 `volume_attachment` 行数 | `cinder/db/sqlalchemy/models.py:291-292`；`cinder/objects/volume.py:108-109` |
| `volumes.replication_status` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | Volume OVO 未使用枚举字段，类型自由字符串 | `cinder/db/sqlalchemy/models.py:294`；`cinder/objects/volume.py:111` |
| `volumes.replication_extended_status` / `replication_driver_data` / `previous_status` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | `previous_status` 用于状态回退 | `cinder/db/sqlalchemy/models.py:295-298`；`cinder/objects/volume.py:112-115` |
| `volumes.deleted` / `deleted_at` | DB `Boolean default=False` / `DateTime`；OVO `BooleanField(default=False)` | 默认 `False` | 软删除，由 `CinderBase.delete_values` 设值 | `cinder/db/sqlalchemy/models.py:46-53`；`cinder/objects/volume.py:107` |
| `volume_attachment.id` | DB `String(36)` PK；OVO `UUIDField()` | 必填 | 多挂载场景每挂载一行 | `cinder/db/sqlalchemy/models.py:344` |
| `volume_attachment.instance_uuid` / `attached_host` / `mountpoint` | DB `String(36)` / `String(255)` / `String(255)` | 可空 | Nova 实例或主机挂载点 | `cinder/db/sqlalchemy/models.py:352-354` |
| `volume_attachment.attach_time` / `detach_time` | DB `DateTime` | 可空 | 挂载与卸载时间 | `cinder/db/sqlalchemy/models.py:355-356` |
| `volume_attachment.attach_status` / `attach_mode` | DB `String(255)` | 可空 | `attach_mode` 常见取值 `rw` / `ro`（`cinder/db/api.py:225-226`） | `cinder/db/sqlalchemy/models.py:357-358` |
| `volume_attachment.connection_info` | DB `Text` | 可空 | 连接器字典序列化文本 | `cinder/db/sqlalchemy/models.py:359` |
| `volume_metadata.key` / `value` / `volume_id` | DB `String(255)` / `String(255)` / `String(36)` FK | `volume_id` 必填 | OVO 侧收敛为 `DictOfStringsField` | `cinder/db/sqlalchemy/models.py:317-319`；`cinder/objects/volume.py:117` |
| `volume_admin_metadata.key` / `value` / `volume_id` | DB `String(255)` / `String(255)` / `String(36)` FK | `volume_id` 必填 | 仅 admin 上下文可见（`cinder/objects/volume.py:136-138`） | `cinder/db/sqlalchemy/models.py:331-333`；`cinder/objects/volume.py:118` |

### 2.2 Snapshot / Backup / Group

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `snapshots.id` | DB `String(36)` PK；OVO `UUIDField()` | 必填 | 模板生成 `name` | `cinder/db/sqlalchemy/models.py:659`；`cinder/objects/snapshot.py:48` |
| `snapshots.volume_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | ORM 声明 `relationship(Volume)` | `cinder/db/sqlalchemy/models.py:672`；`cinder/objects/snapshot.py:53` |
| `snapshots.cgsnapshot_id` / `group_snapshot_id` | DB `String(36)`；OVO `UUIDField(nullable=True)` | 可空 | 一致性组快照与通用组快照引用 | `cinder/db/sqlalchemy/models.py:673-674`；`cinder/objects/snapshot.py:54-55` |
| `snapshots.status` | DB `String(255)`；OVO `SnapshotStatusField(nullable=True)` | 可空 | `error`｜`available`｜`creating`｜`deleting`｜`deleted`｜`updating`｜`error_deleting`｜`unmanaging`｜`backing-up`｜`restoring` | `cinder/db/sqlalchemy/models.py:675`；`cinder/objects/snapshot.py:56`；`cinder/objects/fields.py:119-132` |
| `snapshots.progress` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 进度百分比字符串 | `cinder/db/sqlalchemy/models.py:676`；`cinder/objects/snapshot.py:57` |
| `snapshots.volume_size` | DB `Integer`；OVO `IntegerField(nullable=True)` | 可空，读取按 `0` 回退 | 源卷大小 | `cinder/db/sqlalchemy/models.py:677`；`cinder/objects/snapshot.py:58` |
| `snapshots.provider_location` / `provider_id` / `provider_auth` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 驱动私有信息 | `cinder/db/sqlalchemy/models.py:685-687`；`cinder/objects/snapshot.py:66-69` |
| `snapshot_metadata.key` / `value` / `snapshot_id` | DB `String(255)` / `String(255)` / `String(36)` FK | `snapshot_id` 必填 | OVO 侧 `metadata` 非 DB 列 | `cinder/db/sqlalchemy/models.py:710-714`；`cinder/objects/snapshot.py:68` |
| `backups.id` | DB `String(36)` PK；OVO `UUIDField()` | 必填 | `backup_name_template % id` 生成 `name` | `cinder/db/sqlalchemy/models.py:725`；`cinder/objects/backup.py:47` |
| `backups.user_id` / `project_id` / `volume_id` | DB `String(255)` / `String(255)` / `String(36)`，均 nullable=False | 必填 | OVO 对应字段无 nullable 标记 | `cinder/db/sqlalchemy/models.py:731-734`；`cinder/objects/backup.py:49-52` |
| `backups.status` | DB `String(255)`；OVO `BackupStatusField(nullable=True)` | 可空 | `error`｜`error_deleting`｜`creating`｜`available`｜`deleting`｜`deleted`｜`restoring` | `cinder/db/sqlalchemy/models.py:741`；`cinder/objects/backup.py:57`；`cinder/objects/fields.py:31-41` |
| `backups.fail_reason` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | `@validates` 截断至 255 字符 | `cinder/db/sqlalchemy/models.py:742`；`cinder/db/sqlalchemy/models.py:754-756` |
| `backups.parent_id` | DB `String(36)`；OVO `StringField(nullable=True)` | 可空 | 非空即 `is_incremental` 为真 | `cinder/db/sqlalchemy/models.py:740`；`cinder/objects/backup.py:101-103` |
| `backups.container` / `service` / `service_metadata` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | `service_metadata` 存驱动任意字符串，非字典字段 | `cinder/db/sqlalchemy/models.py:739`；`cinder/db/sqlalchemy/models.py:743-744`；`cinder/objects/backup.py:64-67` |
| `backups.size` / `object_count` / `num_dependent_backups` | DB `Integer`；OVO `IntegerField(nullable=True)` | 可空，读取按 `0` 回退 | `num_dependent_backups` 驱动 `has_dependent_backups` | `cinder/db/sqlalchemy/models.py:745`；`cinder/db/sqlalchemy/models.py:746`；`cinder/db/sqlalchemy/models.py:749`；`cinder/objects/backup.py:105-107` |
| `backups.temp_volume_id` / `temp_snapshot_id` / `snapshot_id` / `restore_volume_id` | DB `String(36)`；OVO `StringField(nullable=True)` | 可空 | 备份链路上的临时与目标对象 | `cinder/db/sqlalchemy/models.py:747-750`；`cinder/db/sqlalchemy/models.py:752`；`cinder/objects/backup.py:71-76` |
| `backups.data_timestamp` | DB `DateTime`；OVO `DateTimeField(nullable=True)` | 可空 | 增量备份数据时间点 | `cinder/db/sqlalchemy/models.py:751`；`cinder/objects/backup.py:75` |
| `backup_metadata.key` / `value` / `backup_id` | DB `String(255)` / `String(255)` / `String(36)` FK | `backup_id` 必填 | OVO `metadata` 为懒加载字段 | `cinder/db/sqlalchemy/models.py:763-765`；`cinder/objects/backup.py:44` |
| `groups.id` | DB `String(36)` PK | 必填 | OVO 版本在 `cinder/objects/base.py:115-118` 引入 | `cinder/db/sqlalchemy/models.py:181` |
| `groups.user_id` / `project_id` | DB `String(255)` nullable=False | 必填 | 归属租户 | `cinder/db/sqlalchemy/models.py:183-184` |
| `groups.host` / `availability_zone` / `name` / `description` / `status` | DB `String(255)` | 可空 | 状态无 DB 枚举约束 | `cinder/db/sqlalchemy/models.py:187-191` |
| `groups.group_type_id` / `group_snapshot_id` / `source_group_id` | DB `String(36)` | 可空 | 关联组类型、组快照与源组 | `cinder/db/sqlalchemy/models.py:192-194` |
| `groups.replication_status` | DB `String(255)` | 可空 | 组级复制状态 | `cinder/db/sqlalchemy/models.py:196` |
| `group_snapshots.group_id` | DB `String(36)` nullable=False | 必填 | ORM `relationship(Group)` 反向 `group_snapshots` | `cinder/db/sqlalchemy/models.py:224`；`cinder/db/sqlalchemy/models.py:233-237` |

### 2.3 Service / Quota / RequestSpec

| 字段 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `services.id` | DB `Integer` PK；OVO `IntegerField()` | 必填 | 自增主键 | `cinder/db/sqlalchemy/models.py:67`；`cinder/objects/service.py:41` |
| `services.host` / `binary` / `topic` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 心跳与 RPC topic 依据 | `cinder/db/sqlalchemy/models.py:69-70`；`cinder/db/sqlalchemy/models.py:75`；`cinder/objects/service.py:42-47` |
| `services.cluster_name` | DB `String(255)` nullable；OVO `StringField(nullable=True)` | 可空 | 关联 `clusters.name`；`cluster` 为只读懒加载属性 | `cinder/db/sqlalchemy/models.py:68`；`cinder/objects/service.py:44-46` |
| `services.updated_at` | DB `DateTime default/onupdate=utcnow` | 创建即写 | 心跳时间；`is_up` 据此判定 | `cinder/db/sqlalchemy/models.py:73-74`；`cinder/objects/service.py:194-198` |
| `services.report_count` | DB `Integer nullable=False default=0`；OVO `IntegerField(default=0)` | 默认 `0` | 周期上报计数 | `cinder/db/sqlalchemy/models.py:76`；`cinder/objects/service.py:48` |
| `services.disabled` / `frozen` | DB `Boolean`；OVO `BooleanField` | 默认 `False`（均 nullable=False 于 DB 层 `frozen`） | 冻结后端禁止修改操作 | `cinder/db/sqlalchemy/models.py:77`；`cinder/db/sqlalchemy/models.py:95`；`cinder/objects/base.py:484-489` |
| `services.availability_zone` | DB `String(255) default='cinder'`；OVO `StringField(default='cinder')` | 默认 `"cinder"` | 可用区 | `cinder/db/sqlalchemy/models.py:78`；`cinder/objects/service.py:50-51` |
| `services.disabled_reason` / `modified_at` | DB `String(255)` / `DateTime` | 可空 | 手工启停时间 | `cinder/db/sqlalchemy/models.py:79`；`cinder/db/sqlalchemy/models.py:84` |
| `services.rpc_current_version` / `object_current_version` | DB `String(36)`；OVO `StringField(nullable=True)` | 可空 | 滚动升级协商；`None` 视为过旧版本 | `cinder/db/sqlalchemy/models.py:88-89`；`cinder/objects/service.py:161-183` |
| `services.replication_status` | DB `String(36) default="not-capable"`；OVO `ReplicationStatusField(nullable=True)` | 默认 `"not-capable"` | `error`｜`enabled`｜`disabled`｜`not-capable`｜`failing-over`｜`failover-error`｜`failed-over`｜`enabling`｜`disabling` | `cinder/db/sqlalchemy/models.py:93`；`cinder/objects/service.py:59`；`cinder/objects/fields.py:100-112` |
| `services.active_backend_id` | DB `String(255)`；OVO `StringField(nullable=True)` | 可空 | 故障切换后的后端 ID | `cinder/db/sqlalchemy/models.py:94`；`cinder/objects/service.py:61` |
| `quotas.project_id` / `resource` / `hard_limit` / `allocated` | DB `String(255)` / `String(255)` / `Integer nullable` / `Integer default=0` | `hard_limit` 为 `None` 表示不限 | 按项目与资源定位 | `cinder/db/sqlalchemy/models.py:584-588` |
| `RequestSpec.consistencygroup_id` / `group_id` / `cgsnapshot_id` / `image_id` / `snapshot_id` / `source_replicaid` / `source_volid` / `volume_id` | OVO `UUIDField(nullable=True)` | 可空 | 内存字段，无 DB 列 | `cinder/objects/request_spec.py:29-36` |
| `RequestSpec.volume` / `volume_type` / `volume_properties` | OVO `ObjectField(nullable=True)` | 可空 | 分别嵌套 `Volume` / `VolumeType` / `VolumeProperties` | `cinder/objects/request_spec.py:37-40` |
| `RequestSpec.CG_backend` / `group_backend` | OVO `StringField(nullable=True)` | 可空 | 调度后端选择结果 | `cinder/objects/request_spec.py:41-42` |
| `RequestSpec.resource_properties` | `obj_extra_fields` 别名，指向 `volume_properties` | 派生属性 | 兼容旧过滤器键 | `cinder/objects/request_spec.py:45-52` |
| `VolumeProperties.size` / `status` / `reservations` | OVO `IntegerField` / `StringField` / `ListOfStringsField` | 可空 | `status` 无枚举约束 | `cinder/objects/request_spec.py:119`；`cinder/objects/request_spec.py:123`；`cinder/objects/request_spec.py:118` |
| `VolumeProperties.metadata` / `qos_specs` | OVO `DictOfStringsField(nullable=True)` | 可空 | 调度过滤器输入 | `cinder/objects/request_spec.py:113`；`cinder/objects/request_spec.py:116` |

公共字段由 `CinderPersistentObject.fields` 提供：`created_at` / `updated_at` / `deleted_at` 为 `DateTimeField(nullable=True)`，`deleted` 为 `BooleanField(default=False, nullable=True)`，见 `cinder/objects/base.py:250-256`。对象版本注册表 `OBJ_VERSIONS` 从 Liberty 基线递进到 `1.27`（`cinder/objects/base.py:56-137`），注册钩子 `CinderObjectRegistry.registration_hook` 把类挂到 `cinder.objects` 命名空间（`cinder/objects/base.py:140-154`）。

## 3. 全库存储介质与读写归属矩阵

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writer + 锚点） | 读取消费方（Reader + 锚点） | 并发与原子性机制 |
|---|---|---|---|---|
| SQL 表 | `volumes` | `db.volume_create` (`cinder/db/api.py:232-234`)、`db.volume_update` (`cinder/db/api.py:304-310`)、`db.volume_destroy` (`cinder/db/api.py:249-251`)、`db.volume_include_in_cluster` (`cinder/db/api.py:321-337`)；OVO `Volume.save` (`cinder/objects/volume.py:342-390`) | `cinder/volume/api.py:218` (`create`)、`cinder/volume/api.py:542` (`get`)、`cinder/volume/api.py:728` (`attach`)、`cinder/volume/api.py:1013` (`create_snapshot`)、`cinder/volume/api.py:1551` (`retype`)；`cinder/volume/manager.py:583` (`create_volume`)；`cinder/scheduler/filter_scheduler.py:89` (`schedule_create_volume`) | `CinderPersistentObject.conditional_update` 比较并交换 (`cinder/objects/base.py:320-436`)，主键唯一约束；软删除不物理删行 |
| SQL 表 | `snapshots` | `db.snapshot_create` (`cinder/db/api.py:419-421`)、`db.snapshot_update` (`cinder/db/api.py:479-485`)、`db.snapshot_destroy` (`cinder/db/api.py:424-426`)；OVO `Snapshot.save` (`cinder/objects/snapshot.py:198-228`) | `cinder/volume/api.py:625` (`get_snapshot`)、`cinder/volume/api.py:1013` (`create_snapshot`)、`cinder/volume/api.py:1034` (`delete_snapshot`)；`cinder/volume/manager.py:1001` (`create_snapshot`) | OVO `update_single_status_where` (`cinder/objects/base.py:314-318`) 做状态 CAS；`_is_cleanable` 判定 `creating` 需清理 (`cinder/objects/snapshot.py:280-285`) |
| SQL 表 | `backups` | `db.backup_create` (`cinder/db/api.py:1181-1183`)、`db.backup_update` (`cinder/db/api.py:1220-1225`)、`db.backup_destroy` (`cinder/db/api.py:1228-1230`)；OVO `Backup.save` (`cinder/objects/backup.py:167-177`) | `db.backup_get_all_by_project` / `db.backup_get_all_by_volume` (`cinder/db/api.py:1194-1208`)，由备份 RPC 端消费 | `fail_reason` 写入前长度校验 (`cinder/db/sqlalchemy/models.py:754-756`)；软删除继承 `CinderBase` |
| SQL 表 | `services` | `db.service_create` (`cinder/db/api.py:132-134`)、`db.service_update` (`cinder/db/api.py:137-142`)、`db.service_destroy` (`cinder/db/api.py:96-98`)；OVO `Service.save` (`cinder/objects/service.py:145-152`) | `Service.get_by_host_and_topic` (`cinder/objects/service.py:123-127`)、`ServiceList.get_all_by_binary` (`cinder/objects/service.py:223-227`)、`get_minimum_rpc_version` (`cinder/objects/service.py:185-187`) | `updated_at` 心跳由 `onupdate` 维护 (`cinder/db/sqlalchemy/models.py:73-74`)；`is_up` 用 `service_expired_time` 判定 (`cinder/objects/service.py:194-198`) |
| SQL 表 | `clusters` | `db.cluster_create` / `db.cluster_update` (`cinder/db/api.py:196-206`) | `cinder/db/api.py:156-193` (`cluster_get` / `cluster_get_all`) | `UniqueConstraint(name, binary, race_preventer)` (`cinder/db/sqlalchemy/models.py:114`)，防止并发同名创建 |
| SQL 表 | `volume_attachment` | `db.volume_attach` (`cinder/db/api.py:220-222`)、`db.volume_attached` (`cinder/db/api.py:225-229`)、`db.volume_detached` (`cinder/db/api.py:254-256`)、`db.volume_attachment_update` (`cinder/db/api.py:340-342`)；OVO `Volume.begin_attach` / `finish_detach` (`cinder/objects/volume.py:532-560`) | `cinder/volume/api.py:728` (`attach`)、`cinder/volume/api.py:1989` (`attachment_create`)、`cinder/volume/api.py:2010` (`attachment_update`)、`cinder/volume/api.py:2032` (`attachment_delete`) | `attach_status` 驱动状态机 (`cinder/objects/fields.py:151-161`)；`finish_detach` 原子清理 `attached_mode` (`cinder/objects/volume.py:543-560`) |
| SQL 表 | `volume_metadata` / `volume_admin_metadata` | `db.volume_metadata_update` (`cinder/db/api.py:539-543`)、`db.volume_admin_metadata_update` (`cinder/db/api.py:559-563`) | OVO `Volume.obj_load_attr` (`cinder/objects/volume.py:407-424`) | `delete=True` 为全量覆盖写 (`cinder/objects/volume.py:368-377`)，凡未列键被删除 |
| SQL 表 | `snapshot_metadata` / `backup_metadata` | `db.snapshot_metadata_update` (`cinder/db/api.py:518-521`)、`db.backup_metadata_update` (`cinder/db/api.py:1190-1191`) | `Snapshot.obj_load_attr` (`cinder/objects/snapshot.py:235-262`)、`Backup._from_db_object` (`cinder/objects/backup.py:126-131`) | 缺失元数据抛 `MetadataAbsent` (`cinder/objects/snapshot.py:165-170`) |
| SQL 表 | `groups` / `group_snapshots` | `db.group_create` / `db.group_update` (`cinder/db/api.py:1397-1421`)、`db.group_snapshot_create` / `db.group_snapshot_update` (`cinder/db/api.py:1524-1552`) | `VolumeList.get_all_by_generic_group` (`cinder/objects/volume.py:626-633`)；`cinder/scheduler/filter_scheduler.py:507` (`_schedule`) | ORM `backref="volumes"` 关联 (`cinder/db/sqlalchemy/models.py:306-310`)；软删除继承 `CinderBase` |
| SQL 表 | `quotas` / `quota_usages` / `reservations` | `db.quota_create` (`cinder/db/api.py:1019-1022`)、`db.quota_allocated_update` (`cinder/db/api.py:1040-1047`) | `db.quota_get` / `db.quota_get_all_by_project` (`cinder/db/api.py:1025-1037`)；`cinder/volume/api.py:946` (`_create_snapshot_in_db_validate`) | `QuotaUsage.total` 为 `in_use + reserved` 计算属性 (`cinder/db/sqlalchemy/models.py:622-624`) |
| 内存 OVO（无表） | `RequestSpec` 序列化载荷 | `cinder/volume/api.py:218` (`create`) 构造 spec | `cinder/scheduler/filter_scheduler.py:89` (`schedule_create_volume`)、`cinder/scheduler/manager.py:175` (`create_volume`) | `CinderObjectSerializer` 依据 `OBJ_VERSIONS` 封顶回灌 (`cinder/objects/base.py:492-536`)；`RequestSpec.from_primitives` 兼容旧字典 (`cinder/objects/request_spec.py:54-87`) |

## 4. 字段增删改共变清单（Schema Change Playbook / Co-Change Playbook）

- **新增或重命名字段**：ORM 列 (`cinder/db/sqlalchemy/models.py:240-310`) → 迁移脚本 → OVO `fields` 字典 (`cinder/objects/volume.py:69-127` / `cinder/objects/snapshot.py:47-74` / `cinder/objects/backup.py:46-78`) → `_from_db_object` 映射与整数回退 (`cinder/objects/volume.py:248-318`) → `cinder_obj_get_changes` 时区归一 (`cinder/objects/base.py:163-183`) → Writer (`cinder/db/api.py:232-310`) → Reader (`cinder/volume/api.py:218` / `cinder/volume/manager.py:583` / `cinder/scheduler/filter_scheduler.py:89`) → 对外视图与单测 fixture。
- **修改状态枚举**：枚举类 (`cinder/objects/fields.py:31-165`) → OVO 字段类型替换（如 `StringField` 改为 `BackupStatusField`）→ `obj_make_compatible` 旧值回填 (`cinder/objects/snapshot.py:118-135`、`cinder/objects/service.py:64-73`、`cinder/objects/volume.py:233-245`) → `OBJ_VERSIONS.add` 版本登记 (`cinder/objects/base.py:97-137`) → RPC 封顶序列化 (`cinder/objects/base.py:510-536`)。
- **关系或外键变更**：ORM `relationship` 与 `primaryjoin` (`cinder/db/sqlalchemy/models.py:300-310`、`cinder/db/sqlalchemy/models.py:689-703`) → OVO `OPTIONAL_FIELDS` (`cinder/objects/volume.py:65-67`、`cinder/objects/snapshot.py:45`) → `_get_expected_attrs` 预加载清单 (`cinder/objects/volume.py:134-140`) → `obj_load_attr` 懒加载分支 (`cinder/objects/volume.py:398-461`) → 上文 ER 图关系名。
- **元数据字段变更**：`volume_metadata` / `snapshot_metadata` / `backup_metadata` 列定义 (`cinder/db/sqlalchemy/models.py:313-338`、`cinder/db/sqlalchemy/models.py:706-719`、`cinder/db/sqlalchemy/models.py:759-770`) → OVO `DictOfStringsField` (`cinder/objects/volume.py:117-119`) → `MetadataObject` 兼容包装 (`cinder/objects/volume.py:30-49`) → `delete=True` 全量覆盖写语义 (`cinder/objects/volume.py:368-377`)。
- **公共软删除字段变更**：`CinderBase.delete_values` (`cinder/db/sqlalchemy/models.py:50-60`) 与 `CinderPersistentObject.fields` (`cinder/objects/base.py:250-256`) 必须同步，否则 `deleted` 过滤条件与 `destroy()` 行为不一致。
- **隐式陷阱**：把 `RequestSpec` 当成持久化实体会写入不存在的表；把 `services.replication_status` 的字符串枚举误套到 `volumes.replication_status`（后者 OVO 为自由字符串，`cinder/objects/volume.py:111`）；忽略 `cluster_name` 优先于 `host` 的 RPC 路由规则 (`cinder/objects/base.py:475-482`)。以上共变链任一环节遗漏都会造成读写字段错位或跨版本反序列化失败；改动前须按本文锚点逐项核对源码并以对应模块单测回归。
