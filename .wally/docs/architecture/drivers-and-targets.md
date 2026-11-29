---
kind: component
scope: drivers-and-targets
status: draft
origin: generated
source_paths: [cinder/volume/driver.py, cinder/volume/manager.py, cinder/interface/volume_driver.py, cinder/volume/drivers/lvm.py, cinder/volume/targets/driver.py, cinder/volume/targets/iscsi.py, cinder/volume/targets/tgt.py, cinder/brick/local_dev/lvm.py, cinder/common/constants.py, etc/cinder/rootwrap.d/volume.filters, cinder/volume/drivers/netapp/dataontap/iscsi_cmode.py]
symbols: [BaseVD, VolumeDriver, VolumeManager.__init__, volume_backend_opts, VolumeDriverCore, LVMVolumeDriver, Target, ISCSITarget, TgtAdm, LVM, target_mapping]
upstream: [architecture/volume-service.md]
downstream: [integrations/index.md, operations/pitfalls-and-adr.md]
---

# 存储后端驱动与传输目标适配层（VolumeDriver / Target）

> **边界切分铁律**：本页聚焦**后端驱动插件框架、VolumeDriver 控制面抽象契约、target 传输目标委派与 rootwrap 特权命令边界**。各外部存储阵列后端的真实请求字典拼装与返回字段解包（NetApp / Dell EMC / HPE 等）一律在 [`integrations/downstream/`](../integrations/index.md) 独立展开；本页只讲适配器框架与边界，不展开任何厂商阵列报文细节。

本层把 cinder-volume 下发的 RPC 调用翻译为后端控制面操作（LV / LUN 的增删改查）与数据面导出（iSCSI target、connector）。它以 `BaseVD` 抽象基类 + `@interface.volumedriver` 注册构成多后端插件体系，控制面与数据面通过「has-a」target 对象解耦，所有特权 shell 命令经 rootwrap 白名单收敛。

相关页面：上游 [卷服务与装配](volume-service.md)；下游 [集成总览](../integrations/index.md)、[陷阱与 ADR](../operations/pitfalls-and-adr.md)；全局 [系统架构概览](../overview/system-architecture.md)。

## 1. 插件化加载：backend 配置组到 driver 类

每个 `[enabled_backends:<name>]` 配置组经 `volume_driver` 字符串反射实例化为一个后端实例，整个过程由 `VolumeManager.__init__` 完成。

| 加载环节 | 实现与契约 | 源码锚点 |
|---|---|---|
| 驱动选项定义 | `volume_driver` 默认 `cinder.volume.drivers.lvm.LVMVolumeDriver`，连同 `zoning_mode` / `extra_capabilities` 注册进 `config.SHARED_CONF_GROUP` | `cinder/volume/manager.py:125-144` (`volume_backend_opts`)、`cinder/volume/manager.py:148` |
| 废弃路径兼容 | `MAPPING` 把旧 `emc.*` / `dell.*` 路径映射到 `dell_emc.*` 新路径，命中后告警并改写 | `cinder/volume/manager.py:150-181` (`MAPPING`)、`cinder/volume/manager.py:219-222` |
| 反射实例化 | `importutils.import_object(volume_driver, configuration, db, host, cluster_name, active_backend_id)` 生成 `self.driver` | `cinder/volume/manager.py:249-255` |
| 能力声明 | `VolumeDriverCore` 为所有后端最小接口；子类以 `@interface.volumedriver` 注册 | `cinder/interface/volume_driver.py:26` (`VolumeDriverCore`)、`cinder/volume/drivers/lvm.py:84` (`LVMVolumeDriver`) |
| 服务标识 | `VOLUME_BINARY` / `VOLUME_TOPIC` 均为 `cinder-volume`，用于 RPC topic 与后端 host 解析 | `cinder/common/constants.py:23` (`VOLUME_BINARY`)、`cinder/common/constants.py:26` (`VOLUME_TOPIC`) |

`cinder/volume/drivers/__init__.py` 与 `cinder/volume/targets/__init__.py` 均为空文件，仅作命名空间包标记；插件发现依赖完整点分路径而非包内导出列表。

符号级加载调用树（电报体）：

```text
[enabled_backends:<name>] 配置组
  └─ VolumeManager.__init__  cinder/volume/manager.py:203
       ├─ configuration.volume_driver  cinder/volume/manager.py:218
       ├─ [if path in MAPPING] 改写为兼容路径  cinder/volume/manager.py:219-222
       └─ importutils.import_object  cinder/volume/manager.py:249-255
            └─ driver 实例 -> VolumeManager.driver  cinder/volume/manager.py:249
```

```mermaid
graph LR
    A["backend 配置组"] --> B["volume_driver 字符串"]
    B --> C["MAPPING 兼容改写"]
    C --> D["importutils.import_object"]
    D --> E["VolumeDriver 实例"]
```

## 2. VolumeDriver 抽象契约（控制面 / 数据面方法族）

`BaseVD` 由 `abc.ABCMeta` 修饰，强制子类实现 8 个控制面与数据面核心抽象方法；`VolumeDriver` 再组合 `ManageableVD`、`CloneableImageVD`、`ManageableSnapshotsVD`、`MigrateVD` 形成完整契约，未实现的方法以 `NotImplementedError` 兜底。

| 方法族 | 核心方法（抽象 / 通用实现） | 职责 | 源码锚点 |
|---|---|---|---|
| 生命周期（抽象） | `check_for_setup_error` / `create_volume` / `delete_volume` | 后端资源分配与回收，仅分配存储不导出 | `cinder/volume/driver.py:524-526`、`cinder/volume/driver.py:528-548` (`create_volume`)、`cinder/volume/driver.py:550-557` |
| 数据面导出（抽象） | `ensure_export` / `create_export` / `remove_export` | 建立或撤销 LUN 到 target 的导出映射 | `cinder/volume/driver.py:1351-1354`、`cinder/volume/driver.py:1356-1363`、`cinder/volume/driver.py:1373-1376` |
| 连接协商（抽象） | `initialize_connection` / `terminate_connection` | 返回 `conn_info` 字典或撤销访问；connector 字典描述发起端 | `cinder/volume/driver.py:1382-1391` (`initialize_connection`)、`cinder/volume/driver.py:1411-1419` |
| 通用实现 | `copy_image_to_volume` / `copy_volume_to_image` / `_attach_volume` / `_detach_volume` / `_connect_device` | 镜像Transfer、临时挂载与 os-brick 设备发现 | `cinder/volume/driver.py:786-792`、`cinder/volume/driver.py:843-862`、`cinder/volume/driver.py:934-1013` (`_attach_volume`)、`cinder/volume/driver.py:1057-1089` (`_connect_device`) |
| 能力上报 | `get_volume_stats` / `init_capabilities` / `_init_vendor_properties` | 返回 `volume_backend_name` / `vendor_name` / `driver_version` / `storage_protocol` 等字段供调度器过滤 | `cinder/volume/driver.py:568-576`、`cinder/volume/driver.py:689-748` (`init_capabilities`)、`cinder/interface/volume_driver.py:56-142` |
| 复制与高可用 | `failover_host` / `REPLICATION_FEATURE_CHECKERS` | 主备切换与 A/A 能力探测 | `cinder/volume/driver.py:348-350`、`cinder/volume/driver.py:1500-1536` (`failover_host`) |

`VolumeDriver` 组合类在 `cinder/volume/driver.py:2114-2138` 把 `create_volume`、`create_snapshot`、`create_volume_from_snapshot` 等统一实现为 `NotImplementedError`，迫使具体后端覆写；`attach_volume` / `detach_volume` / `do_setup` / `validate_connector` 在 `cinder/volume/driver.py:1297-1312` 提供空操作默认实现，属于可选的实例化回调。

控制面与数据面的分界在 `BaseVD` 类注释中被明确固化：驱动只实现 create / delete / extend 等控制路径，transport / data path 交给名为 connector 的成员对象（`cinder/volume/driver.py:320-331`）。

## 3. 三层职责边界：LVM 驱动 / 厂商驱动 / iSCSI target

### 3.1 LVM 驱动：控制面 LV 操作 + 委托数据面

`LVMVolumeDriver` 继承 `driver.VolumeDriver`，版本号 `3.0.0`（`cinder/volume/drivers/lvm.py:84-88`）。其 `__init__` 从 `iscsi_helper` 查 `target_mapping` 得到 target 类路径，再用 `importutils.import_object` 注入 `configuration` / `db` / `executor` 生成 `self.target_driver`，并取 `self.protocol = self.target_driver.protocol`（`cinder/volume/drivers/lvm.py:107-119`）。`target_mapping` 本身定义在基类 `cinder/volume/driver.py:387-393`，把 `tgtadm` / `lioadm` / `ietadm` / `scstadmin` / `iscsictl` / `fake` 映射到 `cinder.volume.targets.*` 具体类。

| 职责 | LVM 驱动自身 | 委托对象 |
|---|---|---|
| LV 创建 / 删除 / 快照 | `create_volume` (`cinder/volume/drivers/lvm.py:364-373`)、`delete_volume` (`:440-457`)、`create_snapshot` (`:459-464`) 经 `self.vg` 下发 | brick `LVM` 对象 |
| brick 命令封装 | `_create_volume` → `self.vg.create_volume` (`cinder/volume/drivers/lvm.py:195-200`) | `cinder/brick/local_dev/lvm.py:37` (`LVM`)、`:150-152` (`_create_vg`) |
| 导出与连接 | `ensure_export` / `create_export` / `remove_export` / `initialize_connection` 仅拼 `volume_path` 后转发 | `cinder/volume/drivers/lvm.py:806-814`、`:816-829`、`:831-832`、`:834-835` |
| 连接回收 | `terminate_connection` 先判断 `volume_attachment` 数量再转发 | `cinder/volume/drivers/lvm.py:840-853` (`terminate_connection`) |

`create_export` 把 target 返回的 `export_info['location']` / `['auth']` 转成 `provider_location` / `provider_auth` 落库（`cinder/volume/drivers/lvm.py:824-829`），这是控制面与数据面之间唯一的字典契约。

### 3.2 iSCSI target：纯数据面实现

`cinder/volume/targets/driver.py:21-22` (`Target`) 是 target 抽象基类，强制 `ensure_export` / `create_export` / `remove_export` / `initialize_connection` / `terminate_connection` 五个方法（`cinder/volume/targets/driver.py:42-69`），并默认注入 `sudo cinder-rootwrap <config>` 作为 `_root_helper`（`cinder/volume/targets/driver.py:35-40`）。

- `ISCSITarget` 在 `cinder/volume/targets/iscsi.py:27` 实现 `create_export` / `ensure_export` / `initialize_connection` / `terminate_connection`（`:186`、`:247`、`:263`、`:290`），`protocol` 固定为 `'iSCSI'`（`:42`）。
- `_get_iscsi_properties` 在 `cinder/volume/targets/iscsi.py:45-146` 把 `provider_location` 解析为 `target_portal` / `target_iqn` / `target_lun` / `target_portals` / `auth_method` / `auth_username` / `auth_password` 等连接字段，这是**适配器框架返回给 connector 的 conn_info 结构**，不是外部阵列请求字典。
- `TgtAdm` 在 `cinder/volume/targets/tgt.py:28` 继承 `ISCSITarget`，用 `tgt-admin` / `tgtadm` 操作 target，并固定 lun 从 1 起（`cinder/volume/targets/tgt.py:108-111` (`_get_target_and_lun`)）；`_get_target` 以 `utils.execute('tgt-admin', '--show', run_as_root=True)` 读取状态（`cinder/volume/targets/tgt.py:47-56`）。

### 3.3 厂商驱动：薄壳 + library + 协议子类

以 NetApp Data ONTAP C-mode iSCSI 为例：`NetAppCmodeISCSIDriver` 以 `@interface.volumedriver` 注册，继承 `driver.BaseVD` 与 `driver.ManageableVD`，仅作薄壳，把 `create_volume` / `create_snapshot` / `get_volume_stats` 等转发给 `self.library`（`cinder/volume/drivers/netapp/dataontap/iscsi_cmode.py:24-38`、`:46-67`）。真正的控制面在 `NetAppBlockStorageLibrary`（`cinder/volume/drivers/netapp/dataontap/block_base.py:75`），其 `create_volume` / `create_export` / `initialize_connection_iscsi` / `initialize_connection_fc` 分别位于 `:214`、`:303`、`:794`、`:893`。该库向阵列发出的真实报文字典由下游页展开，不在本页复述。

`manager.py` 的 `MAPPING` 同时证明插件路径可整体迁移：旧 `emc.scaleio` → `dell_emc.scaleio.driver`、旧 `dell.dell_storagecenter_iscsi` → `dell_emc.sc.storagecenter_iscsi`（`cinder/volume/manager.py:157-180`）。多后端即多个配置组各自实例化不同 driver 类，彼此以 `volume_backend_name` 区分。

## 4. rootwrap 特权命令边界与数据面收敛

### 4.1 特权命令白名单

`etc/cinder/rootwrap.d/volume.filters` 是 volume 节点特权命令的唯一入口，文件头明确要求仅 root 可写（`etc/cinder/rootwrap.d/volume.filters:1-6`），`[Filters]` 段按命令名分类（`:4`）。

| 命令类别 | 代表过滤器 | 边界含义 | 源码锚点 |
|---|---|---|---|
| iSCSI 管理工具 | `ietadm` / `tgtadm` / `tgt-admin` / `scstadmin` | target 创建与更新必须以 root 运行 | `etc/cinder/rootwrap.d/volume.filters:6-11` |
| LVM 只读 | `pvs` / `vgs` / `lvs` 用 `EnvFilter` 固定 `LC_ALL=C` | 环境变量作为过滤器参数匹配，杜绝注入 | `etc/cinder/rootwrap.d/volume.filters:17-19` |
| LVM 变更 | `lvcreate` / `lvremove` / `lvrename` / `lvextend` / `lvchange` | LV 生命周期命令全部受控 | `etc/cinder/rootwrap.d/volume.filters:57`、`:66`、`:69`、`:73`、`:79` |
| 数据搬运 | `dd` / `iscsiadm` / `qemu-img` / `mount` | 卷拷贝、发现与镜像转换 | `etc/cinder/rootwrap.d/volume.filters:63`、`:86`、`:105`、`:115` |
| os-brick privsep | `privsep-rootwrap` 以 `RegExpFilter` 限定 `os_brick.privileged.default` | 把 superuser 权限绑定到配置文件与 privsep 上下文 | `etc/cinder/rootwrap.d/volume.filters:45` |

### 4.2 命令执行链

- brick `LVM` 继承 `executor.Executor`，`LVM_CMD_PREFIX = ['env', 'LC_ALL=C']`，并可按配置追加 `LVM_SYSTEM_DIR` / `LVM_SUPPRESS_FD_WARNINGS`（`cinder/brick/local_dev/lvm.py:37-39`、`:83-94`）；`_vg_exists` 与 `_create_vg` 均以 `root_helper=self._root_helper` 调用 `_execute`（`cinder/brick/local_dev/lvm.py:130-152`）。
- `BaseVD.__init__` 的 `execute` 默认为 `utils.execute`，`_try_execute` 按 `num_shell_tries` 对 `ProcessExecutionError` 做退避重试（`cinder/volume/driver.py:352-377`、`:413-434` (`_try_execute`)）。
- 数据面最终由 os-brick connector 落地：`_connect_device` 用 `utils.brick_get_connector` 取 connector，调 `connect_volume(conn['data'])` 并用 `check_valid_device` 校验（`cinder/volume/driver.py:1057-1089`）。`conn['driver_volume_type']` 决定协议分支，框架层不感知具体阵列 API。

### 4.3 Tier-3 工具归档表

| `iscsi_helper` 取值 | target 类路径 | 对应 rootwrap 命令 |
|---|---|---|
| `tgtadm` | `cinder.volume.targets.tgt.TgtAdm` | `tgtadm` / `tgt-admin` |
| `lioadm` | `cinder.volume.targets.lio.LioAdm` | `cinder-rtstool` |
| `ietadm` | `cinder.volume.targets.iet.IetAdm` | `ietadm` |
| `scstadmin` | `cinder.volume.targets.scst.SCSTAdm` | `scstadmin` |
| `iscsictl` | `cinder.volume.targets.cxt.CxtAdm` | `iscsictl` |
| `fake` | `cinder.volume.targets.fake.FakeTarget` | 无（测试替身） |

映射来源为 `cinder/volume/driver.py:387-393` (`target_mapping`) 与 `iscsi_helper` 的 `choices`（`cinder/volume/driver.py:91-99`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增后端驱动**：实现 `VolumeDriverCore` 契约（`cinder/interface/volume_driver.py:26`），继承 `VolumeDriver` 或其 mixin 组合（`cinder/volume/driver.py:2114-2115`），加 `@interface.volumedriver` 注册，并在 backend 配置组写 `volume_driver` 点分路径；路径若变更须同步 `MAPPING`（`cinder/volume/manager.py:150-181`）。
- **修改 target 映射**：同时改 `target_mapping`（`cinder/volume/driver.py:387-393`）、`iscsi_helper` 的 `choices`（`cinder/volume/driver.py:91-99`）与 `etc/cinder/rootwrap.d/volume.filters:6-11` 的命令过滤器，三者漏一处会导致实例化失败或命令被拒。
- **修改 LVM 命令形态**：brick `LVM_CMD_PREFIX` 的每种环境变量组合（`cinder/brick/local_dev/lvm.py:83-94`）必须在 `etc/cinder/rootwrap.d/volume.filters:17-38` 有对应 `EnvFilter` 变体，否则 rootwrap 拒绝执行；`lvcreate` / `lvextend` 的四档变体即为此设计。
- **变更抽象契约方法**：`BaseVD` 抽象方法、`VolumeDriver` 的 `NotImplementedError` 兜底（`cinder/volume/driver.py:2116-2138`）、`VolumeDriverCore` 接口与下游 `integrations/downstream/` 契约页须同步，否则厂商驱动静默降级。
- **变更连接信息字典**：target 的 `_get_iscsi_properties` 返回字段（`cinder/volume/targets/iscsi.py:45-146`）与 os-brick connector 期望字段必须对齐，并回归 `_connect_device` 的协议分支（`cinder/volume/driver.py:1057-1089`）。

本页仅描述适配器框架与权限边界，任何厂商阵列的真实请求字典与解包字段请查阅下游页 [`integrations/downstream/`](../integrations/index.md)。
