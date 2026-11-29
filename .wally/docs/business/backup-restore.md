---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths:
  - cinder/api/v3/backups.py
  - cinder/api/contrib/backups.py
  - cinder/backup/api.py
  - cinder/backup/rpcapi.py
  - cinder/backup/manager.py
  - cinder/backup/driver.py
  - cinder/backup/chunkeddriver.py
  - cinder/backup/drivers/swift.py
  - cinder/backup/drivers/ceph.py
  - cinder/backup/drivers/nfs.py
  - cinder/backup/drivers/posix.py
  - cinder/volume/driver.py
  - cinder/volume/manager.py
  - cinder/volume/rpcapi.py
  - cinder/objects/backup.py
  - cinder/objects/fields.py
  - cinder/exception.py
symbols:
  - BackupsController.create
  - API.create
  - API.delete
  - API.restore
  - API.export_record
  - API.import_record
  - API.reset_status
  - BackupAPI.create_backup
  - BackupAPI.restore_backup
  - BackupAPI.delete_backup
  - BackupAPI.export_record
  - BackupAPI.import_record
  - BackupAPI.check_support_to_force_delete
  - BackupManager.create_backup
  - BackupManager._run_backup
  - BackupManager.restore_backup
  - BackupManager._run_restore
  - BackupManager.delete_backup
  - BackupManager.export_record
  - BackupManager.import_record
  - BackupManager.reset_status
  - BackupManager._cleanup_incomplete_backup_operations
  - BackupManager._detach_all_attachments
  - BackupManager.check_support_to_force_delete
  - BackupDriver.backup
  - BackupDriver.export_record
  - BackupDriver.import_record
  - ChunkedBackupDriver.backup
  - VolumeDriver.get_backup_device
  - VolumeDriver._get_backup_volume_temp_volume
  - VolumeDriver._get_backup_volume_temp_snapshot
  - Backup.encode_record
  - Backup.decode_record
  - Backup.has_dependent_backups
  - BackupStatus
  - BackupDriverException
upstream: [business/index.md]
downstream: [integrations/downstream/backup-storage.md, business/domain-models/index.md]
---

# WF-04 · 卷备份与恢复工作流

触发条件为 REST 入口 `POST /v3/backups`、`POST /v3/backups/{id}/restore`、`DELETE /v3/backups/{id}` 以及 export/import action；业务目标是把卷或快照数据以分块或增量方式落盘到备份后端，并可在任意足够容量的卷上重建。API 节点只做准入校验、状态预留与配额预留，数据面通过 `cast` 异步投递给 `cinder-backup` 服务，由 `BackupManager` 经 `call` 取得设备后调用具体驱动；最终产物是备份记录状态推进与后端对象，出向封装契约见 [backup-storage.md](../integrations/downstream/backup-storage.md)，实体字段口径见 [domain-models/index.md](domain-models/index.md)，上游入口见 [business/index.md](index.md)。

备份后端的业务封装分布在多个真实驱动文件：`SwiftBackupDriver` (`cinder/backup/drivers/swift.py:144`)、`NFSBackupDriver` (`cinder/backup/drivers/nfs.py:48`) 与 `PosixBackupDriver` (`cinder/backup/drivers/posix.py:69`) 分别实现对象存储与文件存储的读写路径，完整请求/返回字典见 [backup-storage.md](../integrations/downstream/backup-storage.md)。

## 1. 符号级端到端执行调用树

```text
链 A 备份创建：
POST /v3/backups -> cinder/api/contrib/backups.py:130 (BackupsController.create)
  ├─ [同步校验] cinder/backup/api.py:203 (API.create)
  │    ├─ [guard] cinder/backup/api.py:214-233 -> volume/snapshot status、force、volume_id 不匹配 -> InvalidVolume/InvalidSnapshot
  │    ├─ [配额] cinder/backup/api.py:241-249 QUOTAS.reserve(backups=1, backup_gigabytes=volume.size)
  │    ├─ [增量父备份] cinder/backup/api.py:253-290 BackupList.get_all_by_volume + data_timestamp 取 max -> parent_id
  │    ├─ [落库] cinder/backup/api.py:304-326 objects.Backup.create(status=creating)，源卷置 backing-up
  │    └─ [失败补偿] cinder/backup/api.py:327-333 backup.destroy() + QUOTAS.rollback
  ├─ [RPC cast] cinder/backup/rpcapi.py:56-59 (BackupAPI.create_backup) cctxt.cast(server=backup.host)
  └─ [执行端] cinder/backup/manager.py:279 (BackupManager.create_backup)
       ├─ [状态守卫] cinder/backup/manager.py:308-340 backing-up / creating 双重校验
       ├─ [取设备] cinder/backup/manager.py:390 volume_rpcapi.get_backup_device (RPC call)
       │    └─ cinder/volume/rpcapi.py:335-344 -> cinder/volume/manager.py:4258 -> cinder/volume/driver.py:1111 (VolumeDriver.get_backup_device)
       │         ├─ backup_use_temp_snapshot=True -> cinder/volume/driver.py:1172 临时快照
       │         └─ backup_use_temp_snapshot=False -> cinder/volume/driver.py:1128 临时克隆卷
       ├─ [挂载] cinder/backup/manager.py:393 _attach_device -> :886 _attach_volume / :906 _attach_snapshot
       ├─ [写后端] cinder/backup/manager.py:403/408/413 backup_service.backup(backup, device_file|device_path)
       │    └─ cinder/backup/chunkeddriver.py:424 (ChunkedBackupDriver.backup) / cinder/backup/drivers/ceph.py:899
       ├─ [finally 卸载] cinder/backup/manager.py:415-419 _detach_device(force=True, ignore_errors=True)
       └─ [finally 清理] cinder/backup/manager.py:421-423 _cleanup_temp_volumes_snapshots_when_backup_created

链 B 恢复：
POST /v3/backups/{id}/restore -> cinder/api/contrib/backups.py:179 (BackupsController.restore)
  ├─ [同步校验] cinder/backup/api.py:342-410 (API.restore)：backup=available、size 非空、目标卷 available、size >= backup.size
  │    ├─ 未指定 volume_id -> cinder/backup/api.py:357-379 volume_api.create + greenthread.sleep(1) 轮询 creating
  │    └─ [状态预留] backup=restoring、restore_volume_id、卷置 restoring-backup
  ├─ [RPC cast] cinder/backup/rpcapi.py:61-65 (BackupAPI.restore_backup) cctxt.cast(server=volume_host)
  └─ [执行端] cinder/backup/manager.py:426 (BackupManager.restore_backup)
       ├─ [状态守卫] cinder/backup/manager.py:438-458 restoring-backup / restoring
       ├─ [驱动匹配] cinder/backup/manager.py:469-482 _map_service_to_driver(backup.service) != driver_name -> 回滚
       ├─ [挂载] cinder/backup/manager.py:501-508 (BackupManager._run_restore) _attach_device(volume)
       ├─ [读后端] cinder/backup/manager.py:515/519/523 backup_service.restore(backup, volume.id, file)
       └─ [finally 卸载] cinder/backup/manager.py:524-526 _detach_device(force=True)

链 C 删除：
DELETE /v3/backups/{id} -> cinder/api/contrib/backups.py:57 (BackupsController.delete)
  ├─ [同步校验] cinder/backup/api.py:85-117 (API.delete)
  │    ├─ [guard] :97-100 非 force 时 status 必须 available/error，否则 InvalidBackup
  │    ├─ [force] :101-104 _check_support_to_force_delete -> cinder/backup/rpcapi.py:99-103 (RPC call)
  │    ├─ [子备份] :108-111 get_all(parent_id=backup.id) 非空 -> InvalidBackup
  │    └─ [状态预留] :113-117 backup=deleting + _get_available_backup_service_host
  ├─ [RPC cast] cinder/backup/rpcapi.py:67-70 (BackupAPI.delete_backup) cctxt.cast
  └─ [执行端] cinder/backup/manager.py:528 (BackupManager.delete_backup)
       ├─ [状态守卫] :536-550 deleting + is_working()，失败置 error_deleting
       ├─ [驱动匹配] :552-563 服务不一致 -> error
       ├─ [删后端] :565-570 backup_service.delete_backup(backup)
       ├─ [配额返还] :572-583 backups=-1, backup_gigabytes=-size
       ├─ [父备份] :588-593 num_dependent_backups -= 1（has_dependent_backups 为真时）
       └─ [落库] :585 backup.destroy()

链 D 导出与导入：
POST /v3/backups/{id}/action(export) -> cinder/api/contrib/backups.py:213 (BackupsController.export_record)
  ├─ [同步校验] cinder/backup/api.py:436-465 (API.export_record)：status=available，重选 host
  ├─ [RPC call] cinder/backup/rpcapi.py:72-78 (BackupAPI.export_record) cctxt.call（同步取记录）
  └─ [执行端] cinder/backup/manager.py:612 (BackupManager.export_record)
       ├─ [状态守卫] :627-646 available + 驱动一致
       └─ [序列化] :650-653 driver_info -> backup.encode_record，返回 backup_url/backup_service
POST /v3/backups/action(import) -> cinder/api/contrib/backups.py:230 (BackupsController.import_record)
  ├─ [同步校验] cinder/backup/api.py:530-561 (API.import_record)：_list_backup_hosts 非空
  │    └─ cinder/backup/api.py:467-528 (_get_import_backup)：decode_record 需 id；非 deleted 记录拒绝；deleted 记录复用
  ├─ [RPC cast] cinder/backup/rpcapi.py:80-90 (BackupAPI.import_record) cctxt.cast(first_host, backup_hosts=hosts)
  └─ [执行端] cinder/backup/manager.py:661 (BackupManager.import_record)
       ├─ [主机转发] :680-697 驱动不匹配则 backup_hosts.pop() 续投，空列表 -> ServiceNotFound
       ├─ [反序列化] :702-710 decode_record -> driver_info -> backup_service.import_record
       ├─ [字段校验] :713-739 required_import_options 缺字段 / meta id 不等于 DB id -> InvalidBackup
       ├─ [覆盖与保存] :742-754 service/availability_zone/host 重置后 backup.save()
       ├─ [校验] :756-768 BackupDriverWithVerify.verify，否则告警跳过
       └─ [提交] :771-772 status=available

链 E 启动补偿（线程池）：
cinder/backup/manager.py:118 (BackupManager.init_host) -> :121 setup_backup_backend -> :129-133 _setup_backup_driver
  └─ cinder/backup/manager.py:152-170 (_cleanup_incomplete_backup_operations)
       ├─ :188-216 _cleanup_one_backup：creating->error；restoring->available；deleting 续删
       │    └─ :209-213 backup_service_inithost_offload=True -> _add_to_threadpool(self.delete_backup, ctxt, backup)
       └─ :257-268 _cleanup_temp_volumes_snapshots_for_one_backup：error 状态清理临时卷/快照
```

## 2. 分阶段业务规则与精确分支判定表

> 精度说明：下表全部取自真实 `if/else` 与常量；本仓不存在字面符号 `depends_on`，增量依赖由 `parent_id`、`num_dependent_backups`、`has_dependent_backups` 承载。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 卷/快照准入 | `API.create` (`cinder/backup/api.py:203-233`) | `snapshot_id` 存在且 `volume_id != snapshot.volume_id` | `InvalidVolume`；HTTP 400（`contrib/backups.py:166-170`） | 无写入 |
| 快照准入 | `API.create` (`cinder/backup/api.py:220-224`) | `snapshot['status'] not in ["available"]` | `InvalidSnapshot`，HTTP 400 | 快照状态不变 |
| 卷状态准入 | `API.create` (`cinder/backup/api.py:225-233`) | `volume['status'] not in ["available", "in-use"]` | `InvalidVolume` | 无写入 |
| in-use 强制标志 | `API.create` (`cinder/backup/api.py:230-233`) | `volume['status'] in ["in-use"] and not force` | `InvalidVolume`；`force=True` 才放行并触发临时设备 | `previous_status` 记录原状态 |
| 配额预留 | `API.create` (`cinder/backup/api.py:241-249`) | `QUOTAS.reserve(backups=1, backup_gigabytes=volume['size'])` 抛 `OverQuota` | 走 `process_reserve_over_quota`；失败回滚 | 预留计数或回滚 |
| 增量父备份选取 | `API.create` (`cinder/backup/api.py:253-290`) | `incremental=True`；`max(backups, key=data_timestamp)`，快照场景还需 `data_timestamp < snapshot.created_at`；父备份 `status != AVAILABLE` | 无备份 -> `InvalidBackup`；父非 available -> `InvalidBackup` | 写入 `parent_id`、`data_timestamp` |
| 源对象状态预留 | `API.create` (`cinder/backup/api.py:292-302`) | `snapshot_id` 存在 -> 快照置 `BACKING_UP`；否则卷置 `backing-up` 且 `previous_status` 保存 | 同步落库后再异步建记录 | 源对象临时状态 |
| 临时设备路由 | `VolumeDriver.get_backup_device` (`cinder/volume/driver.py:1111-1126`) | `backup_use_temp_snapshot()` 默认 `False`（`cinder/volume/driver.py:259-264`） | True 走临时快照，False 走临时克隆卷 | 返回 `(device, is_snapshot)` |
| 临时卷创建条件 | `VolumeDriver._get_backup_volume_temp_volume` (`cinder/volume/driver.py:1128-1170`) | `backup.snapshot_id` 存在 -> 从快照建临时卷；否则 `previous_status == "in-use"` -> 克隆临时卷；`available` 直接备源卷 | 仅前两分支设置 `backup.temp_volume_id` | 临时卷待清理 |
| 临时快照创建条件 | `VolumeDriver._get_backup_volume_temp_snapshot` (`cinder/volume/driver.py:1172-1210`) | `backup.snapshot_id` 存在 -> 直接备快照、`is_snapshot=True`、不清理；否则 `previous_status == "in-use"` -> 建临时快照 | 前者无需清理，后者设置 `backup.temp_snapshot_id` | 临时快照待清理 |
| 创建状态守卫 | `BackupManager.create_backup` (`cinder/backup/manager.py:308-340`) | 快照或卷 `status != "backing-up"`；backup `status != CREATING`；`not is_working()` | `_update_backup_error` + `InvalidSnapshot`/`InvalidVolume`/`InvalidBackup` | backup 置 `error` + `fail_reason` |
| 增量块校验 | `ChunkedBackupDriver.backup` (`cinder/backup/chunkeddriver.py:439-457`) | `parent_backup_shafile['chunk_size'] != sha_block_size_bytes` 或 `backup.size > parent_backup.size` | 抛 `InvalidBackup` 要求全量 | 不发增量块 |
| Ceph 增量降级 | `CephBackupDriver.backup` (`cinder/backup/drivers/ceph.py:899-955`) | RBD 差分失败 `BackupRBDOperationFailed` -> 全量；`not updates and backup.parent_id` | 返回 `{'parent_id': None}` | 增量记录降为全量 |
| 恢复状态守卫 | `BackupManager.restore_backup` (`cinder/backup/manager.py:438-482`) | 卷 `status != "restoring-backup"` 或 backup `status != RESTORING`；`_map_service_to_driver(backup.service) != driver_name` | 备份回 `available`、卷回 `error` 或 `error_restoring` + `InvalidBackup` | 不写后端 |
| 恢复目标容量 | `API.restore` (`cinder/backup/api.py:350-393`) | `size is None` 或 `size > volume['size']` | `InvalidBackup` / `InvalidVolume`，HTTP 400 | 无写入 |
| 删除状态守卫 | `API.delete` (`cinder/backup/api.py:97-111`) | `not force and backup.status not in [AVAILABLE, ERROR]`；`get_all(parent_id=backup.id)` 非空 | `InvalidBackup` | 不置 `deleting` |
| force delete 能力 | `BackupManager.check_support_to_force_delete` (`cinder/backup/manager.py:870-876`) | `backup_service.support_force_delete`；基类 `False`（`cinder/backup/driver.py:357`），分块驱动 `True`（`cinder/backup/chunkeddriver.py:106`） | 不支持 -> `NotSupportedOperation`，HTTP 400 | 不置 `deleting` |
| 强制删取消备份 | `ChunkedBackupDriver.backup` (`cinder/backup/chunkeddriver.py:487-493`) | 循环内 `backup.status in (DELETING, DELETED)` | 置 `is_backup_canceled` 并再次 `delete_backup` 清理残块 | 后端对象删除 |
| 删除驱动匹配 | `BackupManager.delete_backup` (`cinder/backup/manager.py:552-570`) | `backup_service != configured_service` 或 `not is_working()` | 后者置 `error_deleting`，前者置 `error` | 不删后端对象 |
| 导出状态守卫 | `BackupManager.export_record` (`cinder/backup/manager.py:627-646`) | `backup.status != AVAILABLE`；服务名不一致 | `InvalidBackup` | 不生成 `backup_url` |
| 导入主机转发 | `BackupManager.import_record` (`cinder/backup/manager.py:680-697`) | `backup_service != self.driver_name` 且 `len(backup_hosts) > 0` | `backup_hosts.pop()` 后 `cast` 续投；空列表 -> `ServiceNotFound` | 记录暂留 `creating` |
| 导入字段校验 | `BackupManager.import_record` (`cinder/backup/manager.py:713-739`) | `required_import_options - set(backup_options)` 非空；`backup_options['id'] != backup.id` | `_update_backup_error` + `InvalidBackup` | backup 置 `error` |
| 状态重置 | `BackupManager.reset_status` (`cinder/backup/manager.py:807-832`) | `status == AVAILABLE and backup.status != RESTORING` -> 需 `BackupDriverWithVerify.verify`；`status == ERROR` 或 `RESTORING -> AVAILABLE` 直接置位 | 不支持 verify -> `BackupVerifyUnsupportedDriver` | 状态改写 + 临时对象清理 |
| 后端异常归一化 | `BackupDriverException` (`cinder/exception.py:154`) | 驱动抛出任意异常经 manager `except Exception` 包装 | `_update_backup_error` 写 `fail_reason` 后原样抛出 | backup = `error` |

## 3. 实体状态机与合法迁移约束

备份状态枚举取自 `cinder/objects/fields.py:31-41` (`BackupStatus`)，完整集合为 `error`、`error_deleting`、`creating`、`available`、`deleting`、`deleted`、`restoring`。

```mermaid
stateDiagram-v2
    [*] --> creating: API.create 建记录
    creating --> available: create_backup 成功
    creating --> error: _update_backup_error
    available --> restoring: API.restore
    restoring --> available: restore 成功或 reset_status
    restoring --> error: reset_status 置 error
    available --> deleting: API.delete
    deleting --> deleted: backup.destroy
    deleting --> error_deleting: 服务未就绪
    error --> deleting: force delete
    deleted --> [*]
```

- **不可违反的业务不变量 1**：任何执行端先验 `expected_status`（`cinder/backup/manager.py:308-340`、`cinder/backup/manager.py:438-458`、`cinder/backup/manager.py:536-550`、`cinder/backup/manager.py:627-646`），不符即 `_update_backup_error`，禁止静默推进；API 侧的状态预留先于 `cast`（`cinder/backup/api.py:113-117`、`cinder/backup/api.py:401-410`）。
- **不可违反的业务不变量 2**：父备份存在依赖的子记录时不可删除，守卫在 `cinder/backup/api.py:108-111`；子备份成功/删除分别增减 `num_dependent_backups`（`cinder/backup/manager.py:377-381`、`cinder/backup/manager.py:588-593`），判定字段为 `Backup.has_dependent_backups`（`cinder/objects/backup.py:106-107`）。
- **不可违反的业务不变量 3**：`creating`/`restoring` 期间源卷或目标卷必处于 `backing-up`/`restoring-backup`，成功或异常都必须复位（`cinder/backup/manager.py:360-367`、`cinder/backup/manager.py:493-495`），状态枚举定义在 `cinder/objects/fields.py:31-41` (`BackupStatus`)。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护 / 回滚 / 降级动作 |
|---|---|---|
| 创建落库或配额失败 | `cinder/backup/api.py:327-333` 任意异常 | `backup.destroy()` 后 `QUOTAS.rollback`，再 `save_and_reraise_exception` |
| 创建数据面失败 | `cinder/backup/manager.py:348-358` `_run_backup` 抛错 | 快照回 `AVAILABLE`；卷回 `previous_status` 且 `previous_status=error_backing-up`；backup 置 `error` 记录 `fail_reason` |
| 创建中途服务重启 | `cinder/backup/manager.py:188-197` `status == CREATING` | 卷经 `_cleanup_one_volume` 复位，backup 置 `error`，错误串 `incomplete backup reset on manager restart` |
| 恢复中途失败 | `cinder/backup/manager.py:486-491` `_run_restore` 抛错 | 卷置 `error_restoring`，backup 回 `available` |
| 恢复中途服务重启 | `cinder/backup/manager.py:198-206` `status == RESTORING` | 卷置 `error_restoring`，backup 回 `available`，不做断点续传 |
| 删除中途重启 | `cinder/backup/manager.py:207-216` `status == DELETING` | `backup_service_inithost_offload=True` 时 `_add_to_threadpool(self.delete_backup, ...)` 续删；否则串行删除，避免主服务线程阻塞 |
| 多挂载点残留连接 | `cinder/backup/manager.py:218-229` `_detach_all_attachments` 遍历 `volume['volume_attachment']` | 仅当 `attached_host == self.host and instance_uuid is None` 才 `volume_rpcapi.detach_volume`，逐个吞异常；`cinder/backup/manager.py:173-186` 对 `backing-up`/`restoring-backup` 卷调用 |
| 临时卷 / 快照残留 | `cinder/backup/manager.py:257-268` `temp_volume_id`/`temp_snapshot_id` 存在且 `status == ERROR` | `_delete_temp_volume` / `_delete_temp_snapshot` 经 `volume_rpcapi` 删除，`VolumeNotFound`/`SnapshotNotFound` 记 debug 并将字段置 `None` |
| 备份成功后的临时对象 | `cinder/backup/manager.py:421-423` `_run_backup` 的 finally | `_cleanup_temp_volumes_snapshots_when_backup_created` 无条件清理两类临时对象 |
| 设备连接建立失败 | `cinder/backup/manager.py:889-922` `_attach_volume`/`_attach_snapshot` 异常 | `terminate_connection`/`terminate_connection_snapshot` 带 `force=True`，失败仅告警 |
| 设备卸载失败 | `cinder/backup/manager.py:938-954` `_detach_device` | `connector.disconnect_volume(force=force, ignore_errors=ignore_errors)`，再 `terminate_connection` + `remove_export`（快照走 `*_snapshot` 变体） |
| 强制删与备份写并发 | `cinder/backup/chunkeddriver.py:487-493` 每轮读 DB 状态 | 发现 `DELETING`/`DELETED` 立刻中断分块循环并清理已写对象 |
| 驱动初始化失败 | `cinder/backup/manager.py:135-145` `setup_backup_backend` 捕获非 `LoopingCallDone` 异常 | 仅记日志，`is_initialized` 保持 False；后续 `is_working()` 拒绝创建/删除 |
| 导入校验失败 | `cinder/backup/manager.py:766-768`、`cinder/backup/manager.py:722-739` | 统一 `_update_backup_error` 置 `error` + `fail_reason`，不落残缺字段 |
| 下游后端异常 | `cinder/exception.py:154` (`BackupDriverException`)、`cinder/exception.py:765` (`BackupVerifyUnsupportedDriver`) | manager 层归一化为 `InvalidBackup` 或明确异常，通知经 `cinder/backup/manager.py:602-610` 发出 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本工作流业务规则时必查联动点**：
  1. REST 入向与错误映射：`cinder/api/v3/backups.py:34-62` (`BackupsController.update`) 的 microversion 守卫、`cinder/api/contrib/backups.py:130-258` 的 create/restore/export/import action 与 HTTP 状态码。
  2. 同步编排与状态预留：`cinder/backup/api.py:85-117` (`API.delete`)、`cinder/backup/api.py:203-340` (`API.create`)、`cinder/backup/api.py:342-416` (`API.restore`)、`cinder/backup/api.py:436-465` (`API.export_record`)、`cinder/backup/api.py:467-563` (`_get_import_backup` 与 `API.import_record`)。
  3. RPC 契约：`cinder/backup/rpcapi.py:56-97` 的 `cast`/`call` 选择、`RPC_API_VERSION = 2.1` 与 `TOPIC = BACKUP_TOPIC`；任一方法签名变更须同步执行端 `cinder/backup/manager.py` 对应端点。
  4. 设备与临时对象：`cinder/volume/driver.py:1111-1210` 的临时卷/快照分支、`cinder/volume/rpcapi.py:335-344` 的 `get_backup_device` 版本协商、以及 `cinder/backup/manager.py:231-277` 的清理函数。
  5. 驱动接口与后端字典：`cinder/backup/driver.py:365-415` 的抽象方法与 `export_record`/`import_record` 默认实现、`cinder/backup/chunkeddriver.py:424-493` 的增量分块、`cinder/backup/drivers/ceph.py:899-955` 的 RBD 差分降级；出向字段契约见 [backup-storage.md](../integrations/downstream/backup-storage.md)，实体字段见 [domain-models/index.md](domain-models/index.md)。
  6. 状态枚举与展示：新增状态须同时改 `cinder/objects/fields.py:31-41` (`BackupStatus.ALL`) 与 `cinder/objects/backup.py:80-107` 的 `obj_extra_fields`/`has_dependent_backups`，并复核状态机守卫。
  7. 异常语义：新增驱动异常参照 `cinder/exception.py:154` (`BackupDriverException`) 与 `cinder/exception.py:789` (`InvalidBackup`)，确认 manager 的 `except Exception` 仍写入 `fail_reason`。
  8. 必跑闭环回归：`python -m unittest cinder.tests.unit.backup.test_backup cinder.tests.unit.backup.test_rpcapi`；改恢复/删除路径时追加 `cinder.tests.unit.backup.test_backup` 中状态守卫与 `force delete` 用例。

- **隐式陷阱**：`_update_backup_error` 默认写 `error`，但删除路径的服务未就绪分支必须显式传 `status=ERROR_DELETING`（`cinder/backup/manager.py:546-550`）；恢复前 `backup.host` 被重选（`cinder/backup/api.py:401-402`），若只改 `cast` 目标而不改 `backup.host` 会导致 `create_backup`/`delete_backup` 落错服务节点。修改 `parent_id` 语义时必须同时调整父备份计数增减与 `chunkeddriver` 的 sha 块大小校验，否则增量链会静默退化为全量。
