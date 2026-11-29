---
kind: downstream-contract
scope: backup-storage
status: draft
origin: generated
source_paths:
  - cinder/backup/manager.py
  - cinder/backup/rpcapi.py
  - cinder/backup/api.py
  - cinder/backup/driver.py
  - cinder/backup/chunkeddriver.py
  - cinder/backup/drivers/swift.py
  - cinder/backup/drivers/ceph.py
  - cinder/backup/drivers/nfs.py
  - cinder/backup/drivers/posix.py
  - cinder/backup/drivers/glusterfs.py
  - cinder/backup/drivers/google.py
  - cinder/backup/drivers/tsm.py
  - cinder/exception.py
  - cinder/interface/__init__.py
  - cinder/common/config.py
symbols:
  - BackupManager.create_backup
  - BackupManager._run_backup
  - BackupManager.restore_backup
  - BackupManager._run_restore
  - BackupManager.delete_backup
  - BackupManager.export_record
  - BackupManager.import_record
  - BackupAPI
  - BackupDriver
  - BackupDriverWithVerify.verify
  - ChunkedBackupDriver.backup
  - ChunkedBackupDriver.restore
  - ChunkedBackupDriver.delete_backup
  - SwiftBackupDriver
  - CephBackupDriver
  - PosixBackupDriver
  - NFSBackupDriver
  - GlusterfsBackupDriver
  - GoogleBackupDriver
  - TSMBackupDriver
  - BackupDriverException
upstream: [integrations/index.md, business/index.md]
downstream: []
---

# 下游出向接口契约：备份存储后端

备份存储是 Cinder 的独立出向面：`cinder-backup` 服务把卷数据写入 Swift/Ceph/GCS 对象存储或 NFS/Posix/GlusterFS/TSM 仓库，业务封装层为 `cinder/backup/chunkeddriver.py:59` (`ChunkedBackupDriver`) 与 `cinder/backup/drivers/ceph.py:161` (`CephBackupDriver`) 两族；上游经 `cinder/backup/api.py:72` (`API.backup_rpcapi`) 走 oslo.messaging 到 `cinder/backup/manager.py:84` (`BackupManager`)，再由各模块的 `get_backup_driver` 工厂注入具体驱动。成功判定统一为方法正常返回且备份对象状态推进到 `available`。关联入口见 [integrations/index.md](../index.md)、[business/index.md](../../business/index.md) 与 [data-and-adapter.md](../../architecture/data-and-adapter.md)。

## 1. 封装定位与驱动加载契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 服务类配置键 | `backup_manager` 默认 `cinder.backup.manager.BackupManager` | `cinder/common/config.py:110` (`backup_manager`) |
| 驱动配置键 | `backup_driver` 默认 `cinder.backup.drivers.swift`；另有 `backup_service_inithost_offload=True` | `cinder/backup/manager.py:60-70` (`backup_manager_opts`) |
| 旧服务名映射字典 | `{'cinder.backup.services.swift': 'cinder.backup.drivers.swift', 'cinder.backup.services.ceph': 'cinder.backup.drivers.ceph'}` | `cinder/backup/manager.py:74-75` (`mapper`) |
| 动态加载 | `importutils.import_module(self.driver_name)`，经 `driver_name` → `_map_service_to_driver` | `cinder/backup/manager.py:91-110` (`BackupManager.driver_name`) |
| 插件注册 | 每个具体驱动类被 `@interface.backupdriver` 注册到 `_backup_register` | `cinder/interface/__init__.py:28-31` (`backupdriver`) |
| 实例化工厂 | 各驱动模块导出 `get_backup_driver(context)`，Swift 在 `context.user is None` 时返回无上下文实例 | `cinder/backup/manager.py:129-133` (`_setup_backup_driver`)、`cinder/backup/drivers/swift.py:396-403` (`get_backup_driver`) |
| 启动自检 | `FixedIntervalLoopingCall(_setup_backup_driver, ctxt)`，成功靠 `LoopingCallDone` 跳出，失败仅记日志 | `cinder/backup/manager.py:135-145` (`setup_backup_backend`) |
| RPC 通道 | `BackupAPI` version `2.1`/default `2.0`，`BACKUP_TOPIC`，binary `cinder-backup` | `cinder/backup/rpcapi.py:30-54` (`BackupAPI`) |
| 公共基类 | `BackupDriver`：`support_force_delete=False`，抽象 `backup/restore/delete_backup`，`export_record` 默认 `{}`、`import_record` 默认空操作 | `cinder/backup/driver.py:347-415` (`BackupDriver`) |
| 可选校验接口 | `BackupDriverWithVerify.verify(backup_id)`；非该子类在 import/reset 时降级为告警 | `cinder/backup/driver.py:418-430` (`BackupDriverWithVerify.verify`) |

后端清单（7 个真实驱动，`backup_driver` 取值即模块路径）：

| 后端 | 类与基类 | 加载/工厂锚点 | 配置组锚点 |
|---|---|---|---|
| Swift | `SwiftBackupDriver` ← `ChunkedBackupDriver` | `cinder/backup/drivers/swift.py:143-144` (`SwiftBackupDriver`) | `cinder/backup/drivers/swift.py:62-137` (`swiftbackup_service_opts`) |
| Ceph RBD | `CephBackupDriver` ← `BackupDriver` | `cinder/backup/drivers/ceph.py:160-161` (`CephBackupDriver`) | `cinder/backup/drivers/ceph.py:75-97` (`service_opts`) |
| Posix 文件系统 | `PosixBackupDriver` ← `ChunkedBackupDriver` | `cinder/backup/drivers/posix.py:68-69` (`PosixBackupDriver`) | `cinder/backup/drivers/posix.py:38-62` (`posixbackup_service_opts`) |
| NFS | `NFSBackupDriver` ← `PosixBackupDriver` | `cinder/backup/drivers/nfs.py:47-48` (`NFSBackupDriver`) | `cinder/backup/drivers/nfs.py:31-41` (`nfsbackup_service_opts`) |
| GlusterFS | `GlusterfsBackupDriver` ← `PosixBackupDriver` | `cinder/backup/drivers/glusterfs.py:45-46` (`GlusterfsBackupDriver`) | `cinder/backup/drivers/glusterfs.py:31-39` (`glusterfsbackup_service_opts`) |
| Google Cloud Storage | `GoogleBackupDriver` ← `ChunkedBackupDriver` | `cinder/backup/drivers/google.py:118-119` (`GoogleBackupDriver`) | `cinder/backup/drivers/google.py:50-98` (`gcsbackup_service_opts`) |
| IBM TSM | `TSMBackupDriver` ← `BackupDriver` | `cinder/backup/drivers/tsm.py:269-272` (`TSMBackupDriver`) | `cinder/backup/drivers/tsm.py:44-55` (`tsm_opts`) |

符号级调用树（create/restore/delete/export/import 五条主链）：

```text
cinder/backup/api.py:338 create / :409 restore / :117 delete / :463 export / :556 import
  └─ cinder/backup/rpcapi.py:56-90 BackupAPI.{create,restore,delete,export,import}_backup -> cast/call(BACKUP_TOPIC)
      └─ cinder/backup/manager.py:279 create_backup -> :385 _run_backup
          ├─ :390 volume_rpcapi.get_backup_device -> attach_info['device']['path']
          └─ :403/:408/:413 backup_service.backup(backup, device_file|device_path) -> updates 字典
      └─ cinder/backup/manager.py:426 restore_backup -> :501 _run_restore -> :515/:519/:523 backup_service.restore(...)
      └─ cinder/backup/manager.py:528 delete_backup -> :567 backup_service.delete_backup(backup) -> :585 backup.destroy()
      └─ cinder/backup/manager.py:612 export_record -> :651 driver_info -> :652 backup.encode_record
      └─ cinder/backup/manager.py:661 import_record -> :702 decode_record -> :705 driver_info -> :707 import_record -> :759 verify
```

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改 `BackupDriver` 任一方法签名或返回值前，必须逐一核对以下全部调用点：

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `create_backup` | `API.create` → `BackupAPI.create_backup` | 备份创建 | `cinder/backup/api.py:338`、`cinder/backup/rpcapi.py:56-59` |
| `create_backup` → `backup` | `BackupManager.create_backup` → `_run_backup` | 驱动写入 | `cinder/backup/manager.py:347`、`cinder/backup/manager.py:403-413` |
| `restore_backup` | `API.restore` → `BackupAPI.restore_backup` | 备份恢复 | `cinder/backup/api.py:409`、`cinder/backup/rpcapi.py:61-65` |
| `restore` | `BackupManager._run_restore` | 驱动回写 | `cinder/backup/manager.py:515-523` |
| `delete_backup` | `API.delete` → `BackupAPI.delete_backup` | 备份删除 | `cinder/backup/api.py:117`、`cinder/backup/rpcapi.py:67-70` |
| `delete_backup`（驱动） | `BackupManager.delete_backup` | 后端对象清理 | `cinder/backup/manager.py:565-570` |
| `export_record` | `API.export_record` → `BackupAPI.export_record`（`call` 同步取返回值） | 元数据导出 | `cinder/backup/api.py:463`、`cinder/backup/rpcapi.py:72-78` |
| `import_record` | `API.import_record` → `BackupAPI.import_record` | 元数据导入 | `cinder/backup/api.py:556`、`cinder/backup/rpcapi.py:80-90` |
| `import_record` / `verify` | `BackupManager.import_record` | 后端记录反序列化与校验 | `cinder/backup/manager.py:707`、`cinder/backup/manager.py:756-768` |
| `check_support_to_force_delete` | `API._check_support_to_force_delete` → `BackupAPI.check_support_to_force_delete` | 强制删除准入 | `cinder/backup/api.py:80-83`、`cinder/backup/rpcapi.py:99-103`、`cinder/backup/manager.py:870-876` |
| `reset_status` | `API.reset_status` → `BackupAPI.reset_status` | 状态复位及 verify | `cinder/backup/api.py:433`、`cinder/backup/manager.py:777-820` |

## 3. 业务封装字典层（ChunkedBackupDriver 通用契约）

Swift / Posix / NFS / GlusterFS / GCS 五个后端共用同一套字典拼装与解包层，后端只实现 `put_container`、`get_container_entries`、`get_object_writer`、`get_object_reader`、`delete_object`、`_generate_object_name_prefix`、`update_container_name`、`get_extra_metadata` 八个抽象方法（`cinder/backup/chunkeddriver.py:111-163`）。

### 3.1 出站字典（写入后端）

`_prepare_backup` 构造两个累加器（`cinder/backup/chunkeddriver.py:278-312`）：

```json
{
  "object_meta": {"id": 1, "list": [], "prefix": "volume_vol-1/20261129120000/az_nova_backup_bak-1", "volume_meta": null, "extra_metadata": null},
  "object_sha256": {"id": 1, "sha256s": [], "prefix": "volume_vol-1/20261129120000/az_nova_backup_bak-1"}
}
```

| 字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `object_meta.id` | `int` | 必填 | `1` | 每个 chunk 成功后自增 | `cinder/backup/chunkeddriver.py:304-305`、`cinder/backup/chunkeddriver.py:339-341` |
| `object_meta.list` | `list[dict]` | 必填 | `[]` | 逐块 append 单元素字典 | `cinder/backup/chunkeddriver.py:322-338` |
| `object_meta.prefix` | `str` | 必填 | `_generate_object_name_prefix(backup)` | 同时写入 `backup.service_metadata` 并 `save()` | `cinder/backup/chunkeddriver.py:288-290` |
| `object_meta.volume_meta` | `str` 或 `None` | 可选 | `None` | `get_metadata(volume_id)` 的 JSON 串 | `cinder/backup/chunkeddriver.py:391-404` |
| `object_meta.extra_metadata` | `any` | 仅 `extra_metadata is not None` | 不写入 | 后端 `get_extra_metadata`，透传给 reader/writer | `cinder/backup/chunkeddriver.py:307-309` |
| `object_sha256.sha256s` | `list[str]` | 必填 | `[]` | 每 `sha_block_size_bytes` 一片做 `hashlib.sha256(chunk).hexdigest()` | `cinder/backup/chunkeddriver.py:500-514` |
| `list[i][object_name].offset` | `int` | 必填 | `volume_file.tell()` | 数据块在卷内偏移 | `cinder/backup/chunkeddriver.py:322-325` |
| `list[i][object_name].length` | `int` | 必填 | `len(data)` | 原始块长度（压缩前） | `cinder/backup/chunkeddriver.py:325` |
| `list[i][object_name].compression` | `str` | 必填 | `'none'` 或算法名 | `_prepare_output_data` 返回；压缩后不小于原长则回落 `'none'` | `cinder/backup/chunkeddriver.py:327-328`、`cinder/backup/chunkeddriver.py:346-368` |
| `list[i][object_name].md5` | `str` | 必填 | 32 位十六进制 | `hashlib.md5(data).hexdigest()`（原始块） | `cinder/backup/chunkeddriver.py:334-335` |

对象名格式 `'%s-%05d' % (object_prefix, object_id)`（`cinder/backup/chunkeddriver.py:321`）；元数据/校验文件名分别为 `<prefix>_metadata`、`<prefix>_sha256file`（`cinder/backup/chunkeddriver.py:194-202`）。元数据字典键为 `version`、`backup_id`、`volume_id`、`backup_name`、`backup_description`、`created_at`、`objects`、`parent_id`、`volume_meta`，仅 `extra_metadata` 非空时追加同名键（`cinder/backup/chunkeddriver.py:204-227`）；校验文件字典键为 `version`、`backup_id`、`volume_id`、`backup_name`、`backup_description`、`created_at`、`chunk_size`、`sha256s`（`cinder/backup/chunkeddriver.py:229-248`）。

### 3.2 返回解包与恢复字典

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `metadata.version` | `str` | 查 `DRIVER_VERSION_MAPPING`；`1.0.0` → `_restore_v1`，否则 `InvalidBackup` | `cinder/backup/chunkeddriver.py:72-73`、`cinder/backup/chunkeddriver.py:666-675` |
| `metadata.objects[]` | `list[dict]` | 取元素键名组成期望对象列表，与后端实际列表排序比对，不一致抛 `InvalidBackup` | `cinder/backup/chunkeddriver.py:591-604` |
| `objects[i][name].compression` | `str` | `_get_compressor` 选择解压器，`None` 直接写原文 | `cinder/backup/chunkeddriver.py:622-631` |
| `objects[i][name].offset` | `int` | `volume_file.seek(obj['offset'])` 后写入 | `cinder/backup/chunkeddriver.py:624` |
| `metadata.extra_metadata` | `any` | `metadata.get('extra_metadata')` 透传回 `get_object_reader` | `cinder/backup/chunkeddriver.py:589`、`cinder/backup/chunkeddriver.py:618-620` |
| `metadata.volume_meta` | `str` 或 `None` | 非空则 `put_metadata(volume_id, volume_meta)`；版本不兼容转 `BackupOperationError` | `cinder/backup/chunkeddriver.py:697-706` |
| `sha256file.sha256s` / `chunk_size` | `list[str]` / `int` | 增量备份读取父备份校验表；块大小不等或卷变大则要求全量 | `cinder/backup/chunkeddriver.py:439-457` |
| `volume_file.fileno()` | `int` | `IOError` 时跳过 `os.fsync`，仅告警 | `cinder/backup/chunkeddriver.py:636-643` |

增量恢复先按 `parent_id` 串成备份链，再从最老的全量备份依次叠加（`cinder/backup/chunkeddriver.py:677-695`）；删除按 `get_container_entries(container, prefix)` 列表逐个 `delete_object`，列表失败仅告警继续（`cinder/backup/chunkeddriver.py:711-741`）。

## 4. 逐后端真实调用字典与返回解包契约

### 4.1 Swift：container/object 调用字典（`cinder/backup/drivers/swift.py`）

连接字典（两种鉴权模式，`cinder/backup/drivers/swift.py:160-257`）：

```python
# single_user: cinder/backup/drivers/swift.py:200-219
os_options = {}                       # 条件键：user_domain_name / project_domain_name / project_name
self.conn = swift.Connection(authurl=self.auth_url,
                             auth_version=CONF.backup_swift_auth_version,
                             tenant_name=CONF.backup_swift_tenant,
                             user=CONF.backup_swift_user,
                             key=CONF.backup_swift_key,
                             os_options=os_options, retries=self.swift_attempts,
                             starting_backoff=self.swift_backoff,
                             insecure=self.backup_swift_auth_insecure,
                             cacert=CONF.backup_swift_ca_cert_file)
# per_user: cinder/backup/drivers/swift.py:251-257
self.conn = swift.Connection(retries=self.swift_attempts,
                             preauthurl=self.swift_url,
                             preauthtoken=self.context.auth_token,
                             starting_backoff=self.swift_backoff,
                             insecure=self.backup_swift_auth_insecure,
                             cacert=CONF.backup_swift_ca_cert_file)
```

| 出站调用 | 真实参数字典 / 拼装规则 | 返回解包 Key | 锚点 |
|---|---|---|---|
| `put_container` | `conn.put_container(container)` | 无返回；`socket.error` → `SwiftConnectionFailed` | `cinder/backup/drivers/swift.py:315-321` |
| `get_container_entries` | `conn.get_container(container, prefix=prefix, full_listing=True)[1]` | 取元组下标 `[1]`，逐元素 `swift_obj['name']` 组成列表 | `cinder/backup/drivers/swift.py:323-332` |
| `put_object`（writer `close`） | `conn.put_object(self.container, self.object_name, reader, content_length=len(self.data))` | 返回 `etag`；与 `hashlib.md5(self.data).hexdigest()` 比对，不等 → `InvalidBackup` | `cinder/backup/drivers/swift.py:275-293` |
| `get_object`（reader `read`） | `conn.get_object(self.container, self.object_name)` | `(_resp, body)` 二元组解包，只取 `body` | `cinder/backup/drivers/swift.py:307-313` |
| `delete_object` | `conn.delete_object(container, object_name)` | 无返回 | `cinder/backup/drivers/swift.py:350-355` |
| 对象名前缀 | `volume_<volume_id>/<YYYYmmddHHMMSS>/az_<az>_backup_<backup_id>` | 写入 `backup.service_metadata` | `cinder/backup/drivers/swift.py:357-365` |
| 容器名 / 额外元数据 | `update_container_name` 原样返回；`get_extra_metadata` 返回 `None` | 不写入字典 | `cinder/backup/drivers/swift.py:367-373` |

关键配置键与默认值：`backup_swift_container='volumebackups'`、`backup_swift_object_size=52428800`、`backup_swift_block_size=32768`、`backup_swift_retry_attempts=3`、`backup_swift_retry_backoff=2`、`backup_swift_auth='per_user'`（可选 `single_user`）、`backup_swift_auth_version='1'`、`backup_swift_enable_progress_timer=True`，均为 `secret=True` 的 `backup_swift_key` 除外（`cinder/backup/drivers/swift.py:62-137`）。端点解析：显式 URL 时 `swift_url = '%s%s' % (CONF.backup_swift_url, context.project_id)`，否则从 service catalog 按 `swift_catalog_info` 三段匹配（`cinder/backup/drivers/swift.py:221-249`）。

### 4.2 Ceph：pool/image 调用字典与 diff 命令（`cinder/backup/drivers/ceph.py`）

| 出站调用 | 真实参数字典 / 命令拼装 | 返回解包 Key | 锚点 |
|---|---|---|---|
| RADOS 连接 | `self.rados.Rados(rados_id=self._ceph_backup_user, conffile=self._ceph_backup_conf)` → `client.connect()` → `client.open_ioctx(pool_to_open)` | `(client, ioctx)` 二元组 | `cinder/backup/drivers/ceph.py:288-300` |
| `_ceph_args` | `['--id', user]`；`conf` 非空追加 `['--conf', conf]`，`pool` 非空追加 `['--pool', pool]` | `list[str]`；user 空 → `BackupInvalidCephArgs` | `cinder/backup/drivers/ceph.py:197-216` |
| `rbd.RBD().create` | `ioctx=rados_client.ioctx, name=<base_name>, size=<length>, old_format=<bool>, features=<bitmask>, stripe_unit, stripe_count` | 无返回 | `cinder/backup/drivers/ceph.py:399-412`、`cinder/backup/drivers/ceph.py:763-769` |
| `rbd.Image(...)` | `self.rbd.Image(client.ioctx, backup_name, snapshot=src_snap, read_only=True)`，用 `linuxrbd.RBDImageMetadata(dest_rbd, backup.container, backup_user, backup_conf)` 包成 `RBDVolumeIOWrapper` | 文件状对象供 `_transfer_data` | `cinder/backup/drivers/ceph.py:772-780`、`cinder/backup/drivers/ceph.py:977-986` |
| `rbd export-diff` | `['rbd', 'export-diff'] + src_ceph_args`；`from_snap` 非空追加 `['--from-snap', from_snap]`；路径 `<pool>/<name>@<snap>` 或 `<pool>/<name>`，末尾 `'-'` | 交给管道 | `cinder/backup/drivers/ceph.py:585-596` |
| `rbd import-diff` | `['rbd', 'import-diff'] + dest_ceph_args + ['-', '<dest_pool>/<dest_name>']` | `_piped_execute` 返回 `p2.returncode, stderr`；`ret` 真 → `BackupRBDOperationFailed` | `cinder/backup/drivers/ceph.py:598-607`、`cinder/backup/drivers/ceph.py:538-566` |
| 元数据 RADOS 对象 | 对象名 `backup.<backup_id>.meta`，`rados.Object(ioctx, name)` → `stat()` / `write(json_meta)` / `read()` / `remove()` | `exists` 为 `stat()` 是否抛 `ObjectNotFound`；`get()` 缺失返回 `None` | `cinder/backup/drivers/ceph.py:103-157` |
| 快照名 / 解析 | 新快照 `backup.<backup_id>.snap.<time.time()>`；正则 `^backup\.([a-z0-9\-]+?)\.snap\.(.+)$` | `get_backup_snaps` 提取 `{'name', 'backup_id', 'timestamp'}` 三键 | `cinder/backup/drivers/ceph.py:817-819`、`cinder/backup/drivers/ceph.py:784-815` |
| base 名 | 增量 `volume-<volume_id>.backup.base`；全量 `volume-<volume_id>.backup.<backup_id>` | 字符串，缺 `backup_id` 抛 `InvalidParameterValue` | `cinder/backup/drivers/ceph.py:308-323` |
| feature bitmask | layering/stripingv2 由 `hasattr` 探测；`backup_ceph_image_journals=True` 时叠加 `EXCLUSIVE_LOCK | JOURNALING`，不支持则抛 `BackupInvalidCephArgs` | `(old_format, features)` 二元组 | `cinder/backup/drivers/ceph.py:218-268` |
| `_backup_rbd` 更新 | `from_snap.split('.')` 取下标 1 作为父备份 ID | `updates = {'parent_id': parent_id[1]}` | `cinder/backup/drivers/ceph.py:734-741` |

配置键：`backup_ceph_conf='/etc/ceph/ceph.conf'`、`backup_ceph_user='cinder'`、`backup_ceph_chunk_size=128Mi`、`backup_ceph_pool='backups'`、`backup_ceph_stripe_unit=0`、`backup_ceph_stripe_count=0`、`backup_ceph_image_journals=False`、`restore_discard_excess_bytes=True`（`cinder/backup/drivers/ceph.py:75-97`）。降级链：RBD 源走 `_backup_rbd`，捕获 `BackupRBDOperationFailed` 回落 `_full_backup` 并在失败时 `delete_backup`；元数据写失败同样清理（`cinder/backup/drivers/ceph.py:899-955`）。恢复先判 `_diff_restore_allowed` 五项条件（目标为 RBD、零 extent、base 存在、有 restore point、目标卷非源卷），不满足或 `BackupRBDOperationFailed` 则全量恢复（`cinder/backup/drivers/ceph.py:1092-1150`、`cinder/backup/drivers/ceph.py:1152-1183`）。删除对 `rbd.ImageBusy` 重试 `retries=3`、`delay=5`，`ImageNotFound`/`rados.ObjectNotFound` 降级为告警（`cinder/backup/drivers/ceph.py:445-537`、`cinder/backup/drivers/ceph.py:1236-1267`）。

### 4.3 Posix / NFS / GlusterFS：路径拼装字典

| 操作 | 路径拼装 / 参数字典 | 返回解包 Key | 锚点 |
|---|---|---|---|
| 容器目录名 | `update_container_name`：`backup['id'][0:2]` / `[2:4]` / 全 ID 三段 `os.path.join`，已有 `container` 则原样返回 | `str` | `cinder/backup/drivers/posix.py:89-93` |
| 建目录 | `os.path.join(self.backup_path, container)`，`os.makedirs` 后 `os.chmod(path, S_IRUSR|S_IWUSR|S_IXUSR|S_IRGRP|S_IWGRP|S_IXGRP)` | 无 | `cinder/backup/drivers/posix.py:95-106` |
| 列对象 | `os.listdir(os.path.join(self.backup_path, container))`，按 `i.startswith(prefix)` 过滤 | `list[str]` 文件名 | `cinder/backup/drivers/posix.py:108-110` |
| 写对象 | `open(os.path.join(self.backup_path, container, object_name), 'wb')` 后 `os.chmod(..., S_IRUSR|S_IWUSR|S_IRGRP|S_IWGRP)` | 文件句柄，直接 `write` | `cinder/backup/drivers/posix.py:112-121` |
| 读对象 / 删对象 | `open(os.path.join(self.backup_path, container, object_name), 'rb')` / `os.remove(path)` | 文件句柄 / 无 | `cinder/backup/drivers/posix.py:123-130` |
| 对象名前缀 | `volume_<volume_id>_<YYYYmmddHHMMSS>_backup_<backup_id>` | 写入 `backup.service_metadata` | `cinder/backup/drivers/posix.py:132-137` |
| NFS 挂载 | `RemoteFsClient('nfs', utils.get_root_helper(), nfs_mount_point_base=..., nfs_mount_options=...)` → `mount(backup_share)` → `get_mount_point(backup_share)` | 挂载点字符串作为 `backup_path` 传给 Posix | `cinder/backup/drivers/nfs.py:69-76` |
| GlusterFS 挂载 | `RemoteFsClient('glusterfs', root_helper, glusterfs_mount_point_base=...)` → `mount` → `get_mount_point`，再用 `putils.execute` 执行 `chgrp`/`chmod g+w` | 挂载点字符串；组 ID 与写权限由 `os.getegid()`/`utils.get_file_gid`/`get_file_mode` 判定 | `cinder/backup/drivers/glusterfs.py:67-91` |

配置键：Posix 的 `backup_file_size=61035*32768`、`backup_sha_block_size_bytes=32768`、`backup_enable_progress_timer=True`、`backup_posix_path='$state_path/backup'`、`backup_container`（`cinder/backup/drivers/posix.py:34-62`）；NFS 的 `backup_mount_point_base='$state_path/backup_mount'`、`backup_share`、`backup_mount_options`（`cinder/backup/drivers/nfs.py:31-41`）；GlusterFS 的 `glusterfs_backup_mount_point`、`glusterfs_backup_share`（`cinder/backup/drivers/glusterfs.py:31-39`）。挂载后端复用 Posix 的 chunked 字典层，无需对象存储信封。

### 4.4 GCS：bucket/object 调用字典

| 出站调用 | 真实参数字典 / 拼装规则 | 返回解包 Key | 锚点 |
|---|---|---|---|
| 建 bucket | `conn.buckets().list(project=<project_id>, prefix=<bucket>, fields="items(name)").execute(num_retries).get('items', [])`；不存在则 `buckets().insert(project=..., body={'name': bucket, 'location': bucket_location, 'storageClass': storage_class}).execute(num_retries)` | `items[].name` 比对；`get('items', [])` 空列表兜底 | `cinder/backup/drivers/google.py:164-178` |
| 列对象 | `conn.objects().list(bucket=<bucket>, fields="items(name)", prefix=<prefix>).execute(num_retries).get('items', [])` | 逐元素 `obj_dict.get('name')` | `cinder/backup/drivers/google.py:180-188` |
| 写对象 | `objects().insert(bucket, name, body={}, media_body=MediaIoBaseUpload(BytesIO(data), 'application/octet-stream', chunksize=writer_chunk_size, resumable)).execute(num_retries)` | `resp['md5Hash']` 与 `base64.b64encode(hashlib.md5(data).digest())` 比对，不等 → `InvalidBackup` | `cinder/backup/drivers/google.py:265-293` |
| 读对象 | `objects().get_media(bucket, object)` → `GoogleMediaIoBaseDownload(fh, req, chunksize=reader_chunk_size).next_chunk(num_retries)` | 请求头 `{'range': 'bytes=%d-%d' % (progress, progress+chunksize)}`；HTTP `200`/`206` 写入，`content-range`/`content-length` 解析总长 | `cinder/backup/drivers/google.py:311-323`、`cinder/backup/drivers/google.py:326-363` |
| 删对象 | `objects().delete(bucket=<bucket>, object=<object_name>).execute(num_retries)` | 无返回 | `cinder/backup/drivers/google.py:211-216` |
| 对象名前缀 | `volume_<volume_id>/<YYYYmmddHHMMSS>/az_<az>_backup_<backup_id>`；`update_container_name`/`get_extra_metadata` 返回空 | 写入 `backup.service_metadata` | `cinder/backup/drivers/google.py:218-242` |

配置键：`backup_gcs_bucket`、`backup_gcs_object_size=52428800`、`backup_gcs_block_size=32768`、`backup_gcs_reader_chunk_size=2097152`、`backup_gcs_writer_chunk_size=2097152`（`-1` 表示单块上传）、`backup_gcs_num_retries=3`、`backup_gcs_retry_error_codes=['429']`、`backup_gcs_bucket_location='US'`、`backup_gcs_storage_class='NEARLINE'`、`backup_gcs_credential_file`、`backup_gcs_project_id`、`backup_gcs_user_agent='gcscinder'`、`backup_gcs_enable_progress_timer=True`、`backup_gcs_proxy_url`（`secret=True`）（`cinder/backup/drivers/google.py:50-98`）。`gcs_logger` 装饰器统一翻译 `errors.Error`→`GCSApiFailure`、`client.Error`→`GCSOAuth2Failure`、其余→`GCSConnectionFailure`（`cinder/backup/drivers/google.py:104-115`）。

### 4.5 TSM：dsmc 命令字典与输出解析

`service_metadata` 字典落库：`{'backup_mode': <'image'|'file'>, 'backup_path': <hardlink_path>}` 经 `json.dumps` 写入 `backup.service_metadata`；恢复/删除时 `json.loads` 后按 `backup_path`、`backup_mode` 两键解包，老数据 `TypeError` 回落到 `backup_tsm_volume_prefix + '-' + backup_id` 的 `image` 模式（`cinder/backup/drivers/tsm.py:63-89`、`cinder/backup/drivers/tsm.py:384-392`）。

| 出站命令 / 字典 | 真实参数拼装 | 返回解包 Key | 锚点 |
|---|---|---|---|
| `backup` | `['dsmc', 'backup', ('image' 可选), '-quiet', '-compression=yes|no', '-password=<tsm_password>', backup_path]`，`utils.execute(..., run_as_root=True, check_exit_code=False)` | `{'Total number of objects backed up': '1'}`，`exact_match=False` | `cinder/backup/drivers/tsm.py:282-315` |
| `restore` | `['dsmc', 'restore', ('image' + '-noprompt') 或 '-replace=yes', '-quiet', '-password=<tsm_password>', backup_path]`，`restore_path != backup_path` 时追加目标路径 | `{'Total number of objects restored': '1'}`，精确匹配 | `cinder/backup/drivers/tsm.py:317-355` |
| `delete` | `['dsmc', 'delete', 'backup', '-quiet', '-noprompt', '-objtype=<backup_mode>', '-password=<tsm_password>', delete_path]` | `{'Total number of objects deleted': '1'}`；失败只记日志不抛 | `cinder/backup/drivers/tsm.py:485-540` |
| 输出解析 | 按行 `line.partition(':')` 得到 `parsed_attrs[key] = val.strip()`，逐键比对；非精确匹配时 `int(实际) < int(期望)` 判失败 | `dict[str, str]` | `cinder/backup/drivers/tsm.py:154-187` |
| 硬链接路径 | image 模式 `utils.make_dev_path('<prefix>-<backup_id>')`；file 模式 `<目录>/<prefix>-<backup_id>`；`utils.execute('ln', volume_path, backup_path, run_as_root=True)` | 路径字符串 | `cinder/backup/drivers/tsm.py:97-151` |

配置键：`backup_tsm_volume_prefix='backup'`、`backup_tsm_password='password'`（`secret=True`）、`backup_tsm_compression=True`，合法模式仅 `['image', 'file']`（`cinder/backup/drivers/tsm.py:44-60`）。`backup(backup_metadata=True)` 直接抛 `InvalidBackup`（`cinder/backup/drivers/tsm.py:369-374`）。

## 5. 错误翻译与降级策略

| 触发条件 | 下游 / 后端语义 | 本仓转换后的异常 / 兜底 | 代码行号 |
|---|---|---|---|
| Swift `socket.error` | 连接/读写失败 | `SwiftConnectionFailed(reason=err)` | `cinder/backup/drivers/swift.py:281-282`、`cinder/backup/drivers/swift.py:311-312`、`cinder/backup/drivers/swift.py:319-320`、`cinder/backup/drivers/swift.py:329-330`、`cinder/backup/drivers/swift.py:354-355` |
| Swift etag ≠ MD5 / GCS md5Hash ≠ MD5 | 后端对象校验失败 | `InvalidBackup(reason=...)` | `cinder/backup/drivers/swift.py:288-292`、`cinder/backup/drivers/google.py:282-287` |
| catalog 串解析失败 / 端点为空 | Swift 或 Keystone 端点不可判定 | `BackupDriverException` | `cinder/backup/drivers/swift.py:176-180`、`cinder/backup/drivers/swift.py:191-195`、`cinder/backup/drivers/swift.py:227-230`、`cinder/backup/drivers/swift.py:242-246` |
| `single_user` 缺 user | 参数缺失 | `ParameterNotFound(param='backup_swift_user')` | `cinder/backup/drivers/swift.py:166-170` |
| 必填配置缺失 | NFS/Gluster/GCS/Ceph 配置不完整 | `InvalidConfigurationValue(option=..., value=...)` | `cinder/backup/drivers/nfs.py:60-67`、`cinder/backup/drivers/glusterfs.py:58-65`、`cinder/backup/drivers/google.py:155-162`、`cinder/backup/drivers/ceph.py:276-281` |
| `rados`/`rbd` 未安装 | Ceph 客户端库缺失 | `BackupDriverException(message=...)` | `cinder/backup/drivers/ceph.py:270-274` |
| 空 user / journaling 不受支持 | Ceph 参数或特性不合法 | `BackupInvalidCephArgs` | `cinder/backup/drivers/ceph.py:206-208`、`cinder/backup/drivers/ceph.py:263-266` |
| `rbd export-diff/import-diff` 返回非零 | 差量传输失败 | `BackupRBDOperationFailed`，随后回落全量备份/恢复 | `cinder/backup/drivers/ceph.py:602-607`、`cinder/backup/drivers/ceph.py:921-927`、`cinder/backup/drivers/ceph.py:1175-1183` |
| 元数据版本不支持 | `backup_metadata_version` 不兼容 | `BackupMetadataUnsupportedVersion`，恢复路径再转 `BackupOperationError` | `cinder/backup/driver.py:328-336`、`cinder/backup/drivers/ceph.py:1200-1203`、`cinder/backup/chunkeddriver.py:703-706` |
| `rbd.ImageBusy` | 镜像被占用 | 重试 3 次、间隔 5 秒，超限重抛 | `cinder/backup/drivers/ceph.py:462-463`、`cinder/backup/drivers/ceph.py:501-516` |
| `ImageNotFound` / `rados.ObjectNotFound` | 删除时镜像或 pool 已不存在 | 记录 warning 后继续删元数据，不抛 | `cinder/backup/drivers/ceph.py:1244-1254` |
| dsmc 进程错误 / 参数错误 | TSM 客户端失败 | `InvalidBackup`（含 stdout/stderr） | `cinder/backup/drivers/tsm.py:396-416`、`cinder/backup/drivers/tsm.py:456-476`、`cinder/backup/drivers/tsm.py:511-527` |
| TSM 输出校验不通过 | 对象计数不符 | backup/restore 抛 `InvalidBackup`；delete 仅告警 | `cinder/backup/drivers/tsm.py:306-315`、`cinder/backup/drivers/tsm.py:347-355`、`cinder/backup/drivers/tsm.py:529-538` |
| GCS 客户端/协议错误 | API、OAuth2、连接异常 | `GCSApiFailure` / `GCSOAuth2Failure` / `GCSConnectionFailure` | `cinder/backup/drivers/google.py:104-115`、`cinder/exception.py:1357-1366` |
| chunked 列对象失败 | 后端列举异常 | warning 后继续逐对象删除 | `cinder/backup/chunkeddriver.py:723-727` |
| 备份过程中状态转 DELETING/DELETED | 强制删除抢占 | 立即调用 `delete_backup` 并终止 chunk 循环 | `cinder/backup/chunkeddriver.py:487-495` |
| 状态/服务不匹配 | volume/snapshot/backup 状态异常，或配置服务与创建服务不同 | `InvalidSnapshot`/`InvalidVolume`/`InvalidBackup` | `cinder/backup/manager.py:308-340`、`cinder/backup/manager.py:438-482`、`cinder/backup/manager.py:536-563`、`cinder/backup/manager.py:627-646`、`cinder/backup/manager.py:724-730` |
| import 无 `verify` 支持 | 驱动非 `BackupDriverWithVerify` | 告警跳过校验；reset_status 则抛 `BackupVerifyUnsupportedDriver` | `cinder/backup/manager.py:756-765`、`cinder/backup/manager.py:803-820`、`cinder/exception.py:765-766` |
| 驱动层原始错误 | 未能归类的后端报错 | `BackupDriverException(message=...)` 基类 | `cinder/exception.py:154-155` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **改 chunked 元数据字典键**：先改 `cinder/backup/chunkeddriver.py:204-248` 的两个写方法 → 同步 `cinder/backup/chunkeddriver.py:250-276` 读方法、`cinder/backup/chunkeddriver.py:585-650` 解包与 `DRIVER_VERSION`/`DRIVER_VERSION_MAPPING`（`cinder/backup/chunkeddriver.py:72-73`）→ 复核 Swift/GCS/Posix 的 `service_metadata` 前缀拼装 → 更新 [business/index.md](../../business/index.md) 中 create/restore 流描述。
- **改块大小约束**：`backup_swift_object_size` 必须是 `backup_swift_block_size` 的整数倍，`backup_file_size` 必须是 `backup_sha_block_size_bytes` 的整数倍，否则 `cinder/backup/chunkeddriver.py:430-433` 直接抛 `InvalidBackup`；父备份 `chunk_size` 变化或卷变大还会让增量备份失败（`cinder/backup/chunkeddriver.py:444-457`）。
- **改容器/bucket 命名**：`update_container_name` 在 Posix 会重写为 ID 三段目录（`cinder/backup/drivers/posix.py:89-93`），Swift/GCS 原样返回；同时核对 `cinder/backup/manager.py:713-721` 的 `required_import_options` 必含 `container`，否则导入报 `InvalidBackup`。
- **切换 `backup_driver`**：restore/delete/export/reset 都比对 `backup['service']` 与当前 `driver_name`（`cinder/backup/manager.py:469-482`、`cinder/backup/manager.py:552-563`、`cinder/backup/manager.py:637-646`、`cinder/backup/manager.py:786-798`），旧备份跨后端不可恢复；`mapper` 仅覆盖两个旧服务名（`cinder/backup/manager.py:74-75`）。
- **改 export/import 负载**：基类 `export_record` 返回空字典、`import_record` 空操作（`cinder/backup/driver.py:380-411`），新增驱动专属键必须同时改 `cinder/backup/manager.py:649-656` 的 `encode_record` 与 `cinder/backup/manager.py:702-707` 的 `decode_record`/`pop('driver_info')`，并保留 `driver_info` 键。
- **隐式陷阱**：Swift 自检方法名为复数 `check_for_setup_errors`（`cinder/backup/drivers/swift.py:375`），而 manager 调用单数 `check_for_setup_error`（`cinder/backup/manager.py:131`），实际走基类空实现；TSM 的 `check_for_setup_error` 校验的是不存在的 `backup_share`（`cinder/backup/drivers/tsm.py:274-280`）；GCS/TSM 的密码与代理 URL 为 `secret=True`，禁止落到日志；Ceph 全量与增量 base 名不同（`cinder/backup/drivers/ceph.py:308-323`），删除要两种格式都尝试（`cinder/backup/drivers/ceph.py:467-481`）。
- **改 RPC 签名**：`BackupAPI` 的 `create/delete/import` 用 `cast`、`export` 用 `call`（`cinder/backup/rpcapi.py:56-90`），版本 `2.1` 的 `set_log_levels`/`get_log_levels` 带 `@rpc.assert_min_rpc_version`（`cinder/backup/rpcapi.py:105-113`）；签名变更需同步 `cinder/backup/api.py:72` 的调用与 `cinder/backup/manager.py` 的端点实现，并回归 [integrations/index.md](../index.md) 的调用拓扑。
- **异常族联动**：新增后端异常应继承 `BackupDriverException`（`cinder/exception.py:154-155`），已有子类包括 `BackupInvalidCephArgs`、`BackupRBDOperationFailed`、`SwiftConnectionFailed`、`GCSConnectionFailure`（`cinder/exception.py:748-794`、`cinder/exception.py:1357-1366`）；新增翻译分支须同步本页第 5 节与 API 错误映射页。
