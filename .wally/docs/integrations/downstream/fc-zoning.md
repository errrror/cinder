---
kind: downstream-contract
scope: fc-zoning
status: draft
origin: generated
source_paths: [cinder/zonemanager/fc_zone_manager.py, cinder/zonemanager/fc_san_lookup_service.py, cinder/zonemanager/fc_common.py, cinder/zonemanager/fczm_constants.py, cinder/zonemanager/drivers/fc_zone_driver.py, cinder/zonemanager/drivers/brocade/brcd_fc_zone_driver.py, cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py, cinder/zonemanager/drivers/brocade/brcd_fc_zone_client_cli.py, cinder/zonemanager/drivers/brocade/brcd_fc_zone_connector_factory.py, cinder/zonemanager/drivers/brocade/fc_zone_constants.py, cinder/zonemanager/drivers/brocade/brcd_fc_san_lookup_service.py, cinder/zonemanager/drivers/cisco/cisco_fc_zone_driver.py, cinder/zonemanager/drivers/cisco/cisco_fc_zone_client_cli.py, cinder/zonemanager/drivers/cisco/fc_zone_constants.py, cinder/zonemanager/drivers/driver_utils.py, cinder/zonemanager/utils.py, cinder/interface/fczm_driver.py, cinder/volume/drivers/huawei/fc_zone_helper.py]
symbols: [ZoneManager._build_driver, ZoneManager.add_connection, ZoneManager.delete_connection, FCSanLookupService.get_device_mapping_from_network, FCZoneDriver, BrcdFCZoneDriver.add_connection, BrcdFCZoneFactory.get_connector, BrcdHTTPFCZoneClient.post_zone_data, BrcdFCZoneClientCLI.add_zones, CiscoFCZoneDriver.add_connection, CiscoFCZoneClientCLI._ssh_execute, driver_utils.get_friendly_zone_name, cinder.zonemanager.utils.add_fc_zone]
upstream: [integrations/index.md]
downstream: []
---

# 下游出向接口契约：FC 分区服务（`fc-zoning`）

Cinder 在 `zoning_mode = fabric` 时，把卷 attach/detach 产生的 initiator→target WWN 映射翻译成光纤交换机上的 zone/alias 配置：门面是 `cinder/zonemanager/` 下的 `ZoneManager` 与 `FCSanLookupService`，南向落到 Brocade Web 管理页（HTTP/HTTPS）、Brocade SSH CLI 或 Cisco NX-OS CLI。成功判定不统一：HTTP 通道看 `errorCode == "0"` 与 HTTP 200，SSH CLI 看退出码与输出是否为空，二者均由厂商客户端自行解包后转 `FCZoneDriverException`。拓扑定位见 [integrations/index.md](../index.md)，驱动分层见 [drivers-and-targets.md](../../architecture/drivers-and-targets.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `cinder/zonemanager/fc_zone_manager.py`（门面）、`cinder/zonemanager/fc_san_lookup_service.py`（SAN 上下文查询） | `cinder/zonemanager/fc_zone_manager.py:80` (`ZoneManager`)、`cinder/zonemanager/fc_san_lookup_service.py:39` (`FCSanLookupService`) |
| 公共基类 | `FCCommon` 仅提供 `VERSION`、`get_version()` | `cinder/zonemanager/fc_common.py:20-29` (`FCCommon`) |
| 驱动接口最小集 | `add_connection` / `delete_connection` / `get_san_context` | `cinder/interface/fczm_driver.py:26-78` (`FibreChannelZoneManagerDriver`) |
| 抽象驱动 | `FCZoneDriver` 继承 `FCCommon` 与上述接口，`SUPPORTED = True`，`supported` 只读属性 | `cinder/zonemanager/drivers/fc_zone_driver.py:40-56` (`FCZoneDriver`) |
| 配置组与注册 | `[fc-zone-manager]`；`CONF.register_opts(zone_manager_opts, group='fc-zone-manager')` | `cinder/zonemanager/fc_zone_manager.py:48-77` (`zone_manager_opts`) |
| 入口载荷字典 | `conn_info['data']` 下 `initiator_target_map`、可选 `host_name` / `storage_system`（后两者做 `.replace(" ", "_")`） | `cinder/zonemanager/fczm_constants.py:18-22` (`IT_MAP`, `DATA`, `HOST`, `STORAGE`)、`cinder/zonemanager/fc_zone_manager.py:203-215` (`add_connection`) |
| 公共成功判定 | HTTP：`response.status_code != 200` 即抛异常；CLI：`exit_status != 0` 即 `ProcessExecutionError`；事务：`errorCode == "0"` | `cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py:114-120` (`connect`)、`cinder/zonemanager/drivers/cisco/cisco_fc_zone_client_cli.py:484-491` (`_ssh_execute`)、`cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py:538-544` (`add_zones`) |

## 2. 驱动加载机制（配置项、工厂函数）

`ZoneManager` 是单例：`__new__` 缓存 `_instance`，`__init__` 构造 `config.Configuration(zone_manager_opts, 'fc-zone-manager')` 后立刻 `_build_driver()`；`_build_driver` 从 `configuration.zone_driver` 取点分类名，用 `importutils.import_object(zone_driver, configuration=zm_config)` 动态加载，若 `driver.supported` 为假且 `enable_unsupported_driver=False` 则保持未初始化，任何 `add_connection`/`delete_connection` 前的 `_require_initialized()` 抛 `ZoneManagerNotInitialized`（`cinder/zonemanager/fc_zone_manager.py:96-148`）。

| 配置项 | 默认值 / 取值 | 作用 | 锚点 |
|---|---|---|---|
| `zone_driver` | `cinder.zonemanager.drivers.brocade.brcd_fc_zone_driver.BrcdFCZoneDriver` | 动态加载的分区驱动类 | `cinder/zonemanager/fc_zone_manager.py:49-52` |
| `zoning_policy` | `initiator-target`（另可选 `initiator`） | 分区粒度：每 I-T 对一区，或每 initiator 一区 | `cinder/zonemanager/fc_zone_manager.py:53-56` |
| `fc_fabric_names` | 无默认 | 逗号分隔 fabric 名，逐 SAN 取凭据 | `cinder/zonemanager/fc_zone_manager.py:57-60` |
| `fc_san_lookup_service` | `cinder.zonemanager.drivers.brocade.brcd_fc_san_lookup_service.BrcdFCSanLookupService` | 动态加载的 SAN 查询服务类 | `cinder/zonemanager/fc_zone_manager.py:61-64` |
| `enable_unsupported_driver` | `False` | 是否允许未维护 CI 的驱动启动 | `cinder/zonemanager/fc_zone_manager.py:65-72` |
| `brcd_sb_connector` | `HTTP` | Brocade 南向协议选择 | `cinder/zonemanager/drivers/brocade/brcd_fc_zone_driver.py:51-58` (`brcd_opts`) |
| `cisco_sb_connector` | `cinder.zonemanager.drivers.cisco.cisco_fc_zone_client_cli.CiscoFCZoneClientCLI` | Cisco 南向客户端类 | `cinder/zonemanager/drivers/cisco/cisco_fc_zone_driver.py:50-58` (`cisco_opts`) |

工厂与二次加载链：

```text
@fczm_utils.add_fc_zone  cinder/zonemanager/utils.py:76-97
  └─ create_zone_manager() :30-51  [guard: zoning_mode == 'fabric']
     └─ ZoneManager.__init__/_build_driver  cinder/zonemanager/fc_zone_manager.py:101-133
        └─ import_object(conf.zone_driver) -> BrcdFCZoneDriver / CiscoFCZoneDriver
  └─ ZoneManager.add_connection  cinder/zonemanager/fc_zone_manager.py:173-248
     ├─ get_san_context :329-337 -> driver.get_san_context
     └─ driver.add_connection(fabric, valid_i_t_map, host_name, storage_system) :238-239
        ├─ [Brocade] BrcdFCZoneDriver._get_southbound_client :473-496
        │  └─ BrcdFCZoneFactory.get_connector :35-85 -> BrcdHTTPFCZoneClient | BrcdFCZoneClientCLI
        └─ [Cisco] import_object(conf.cisco_sb_connector) :238-244 -> CiscoFCZoneClientCLI
```

- Brocade：`BrcdFCZoneDriver.__init__` 按 `fc_fabric_names` 调 `fabric_opts.load_fabric_configurations()` 生成 `fabric_configs`（`cinder/zonemanager/drivers/brocade/brcd_fc_zone_driver.py:82-111`）。`_get_southbound_client` 先取每个 fabric 的 `fc_southbound_protocol`，回退到 `configuration.brcd_sb_connector`，`import_object` 出 `BrcdFCZoneFactory` 再 `get_connector(fabric_info, sb_connector.upper())`（`brcd_fc_zone_driver.py:473-496`）。`BrcdFCZoneFactory.get_connector` 按 `HTTP`/`HTTPS` 分派 `BrcdHTTPFCZoneClient`（传 `ipaddress/username/password/port/vfid/protocol`），否则分派 `BrcdFCZoneClientCLI`（传 `ipaddress/username/password/key/port`，`key` 来自 `fc_fabric_ssh_cert_path`），并按 `fc_fabric_address` 做客户端缓存（`cinder/zonemanager/drivers/brocade/brcd_fc_zone_connector_factory.py:35-85`）。
- Cisco：`CiscoFCZoneDriver` 逐 fabric 取 `cisco_fc_fabric_address/user/password/port`、`cisco_zoning_policy`、`cisco_zoning_vsan`，调用 `get_zoning_status()` 与 `get_active_zone_set()`；两者均以 `import_object(cisco_sb_connector, ipaddress=..., username=..., password=..., port=..., vsan=...)` 构造客户端（`cinder/zonemanager/drivers/cisco/cisco_fc_zone_driver.py:139-163`、`cinder/zonemanager/drivers/cisco/cisco_fc_zone_driver.py:509-549`）。`statusmap_from_fabric.get('session') == 'none'` 才继续改 zone（`cisco_fc_zone_driver.py:160`、`:310`）。
- SAN 查询侧：`FCSanLookupService.get_device_mapping_from_network` 自身也按 `fc_san_lookup_service` 做 `import_object` 并透传 `configuration`，失败统一转 `FCSanLookupServiceException`（`cinder/zonemanager/fc_san_lookup_service.py:55-97`）；`BrcdFCSanLookupService` 复用同一 `BrcdFCZoneFactory` 选择 HTTP/CLI（`cinder/zonemanager/drivers/brocade/brcd_fc_san_lookup_service.py:60-116`、`:166-190`）。

## 3. zone / alias 名称拼装规则

`driver_utils.get_friendly_zone_name` 是两厂共用的命名函数（`cinder/zonemanager/drivers/driver_utils.py:26-78`）：

| 分支 | 拼装表达式（WWN 先 `replace(':', '')`） | 截断规则 / 回退 | 锚点 |
|---|---|---|---|
| `initiator-target` 且 host 与 storage 均非空 | `host_name + "_" + initiator + "_" + storage_system + "_" + target` | `host_name[:14]`、`storage_system[:14]` | `driver_utils.py:50-57` |
| `initiator-target` 且缺 host 或 storage | `zone_name_prefix + initiator + target` | 用配置前缀兜底 | `driver_utils.py:58-63` |
| `initiator` 且 host 非空 | `host_name + "_" + initiator` | `host_name[:47]` | `driver_utils.py:64-68` |
| `initiator` 且 host 为空 | `zone_name_prefix + initiator` | 用配置前缀兜底 | `driver_utils.py:69-73` |
| 统一收尾 | `re.sub('[^%s]' % supported_chars, '', zone_name)` | 删除字符集外所有字符 | `driver_utils.py:75-78` |

- 字符集由各驱动给出：Brocade `string.ascii_letters + string.digits + '_'`（`cinder/zonemanager/drivers/brocade/brcd_fc_zone_driver.py:50`）；Cisco `string.ascii_letters + string.digits + '$' + '-' + '^' + '_'`（`cinder/zonemanager/drivers/cisco/cisco_fc_zone_driver.py:49`）。
- 前缀来源不同：Brocade 取 fabric 级 `zone_name_prefix`（`brcd_fc_zone_driver.py:134-135`）；Cisco 取 `cisco_zone_name_prefix`，默认 `"openstack"`（`cisco_fc_zone_driver.py:104-108`、`:187`）。
- WWN 格式化由 `get_formatted_wwn` 完成：长度恰为 16 的串每两字符插 `:` 并转小写，否则仅转小写（`cinder/zonemanager/utils.py:67-73`）；返回给上层 SAN 上下文时再去掉 `:`（`brcd_fc_zone_driver.py:437-441`、`cisco_fc_zone_driver.py:498-502`）。
- alias 仅在 Brocade HTTP 通道出现：解析 `--BEGIN ZONE INFO` 段时按 `ALIAS_DELIM = "\x03"` 读入 `self.alias`，拼 zone string 时按 key 排序回写（`cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py:374-379`、`:630-632`）。Cisco 客户端没有 alias 字典，成员统一以 `pwwn` 关键字表达（`cinder/zonemanager/drivers/cisco/fc_zone_constants.py:24`）。交换机侧如何校验 alias 与 zone 成员、以及 nameserver 内部实现为**外部黑盒：本仓未包含交换机服务端实现**。

## 4. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改 `ZoneManager.add_connection` / `delete_connection`、`FCSanLookupService.get_device_mapping_from_network` 的签名或返回字典前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `add_fc_zone` → `ZoneManager.add_connection` | `cinder.zonemanager.utils.add_fc_zone` 装饰器，校验 `driver_volume_type == 'fibre_channel'` 且 `data` 含 `initiator_target_map` | volume driver 的 FC attach / `initialize_connection` | `cinder/zonemanager/utils.py:76-97`（`zm.add_connection` 在 `:93`） |
| `remove_fc_zone` → `ZoneManager.delete_connection` | `cinder.zonemanager.utils.remove_fc_zone` 装饰器 | volume driver 的 FC terminate / `terminate_connection` | `cinder/zonemanager/utils.py:100-121`（`zm.delete_connection` 在 `:117`） |
| `create_zone_manager` / `create_lookup_service` | 各 volume driver 在构造期按需创建 | 受 `zoning_mode == 'fabric'` 门控 | `cinder/zonemanager/utils.py:30-64` |
| `get_device_mapping_from_network` | `FCZoneHelper._filter_by_fabric` 消费 `initiator_port_wwn_list` / `target_port_wwn_list` | 华为阵列端口与 initiator 的 fabric 过滤 | `cinder/volume/drivers/huawei/fc_zone_helper.py:31-33`、`:112-134`；`cinder/volume/drivers/huawei/huawei_driver.py:2127` |
| `get_device_mapping_from_network` | `pure.py` / `hpe_3par_fc.py` 构建 I-T map | Pure、3PAR FC attach | `cinder/volume/drivers/pure.py:1916`、`:1992`；`cinder/volume/drivers/hpe/hpe_3par_fc.py:411` |
| `get_device_mapping_from_network` | `falconstor/fc.py`、IBM/Hitachi 等驱动 | 其他 FC 后端 attach | `cinder/volume/drivers/falconstor/fc.py:61`、`:82`；`cinder/volume/drivers/hitachi/vsp_utils.py:653-658` |

## 5. 逐协议请求字典与响应解包契约

### 5.1 Brocade HTTP / HTTPS（`BrcdHTTPFCZoneClient`）

`connect(requestType, requestURL, payload='', header=None)` 统一发请求：`header.update({"User-Agent": "OpenStack Zone Driver"})`；URL 为 `protocol + "://" + self.switch_ip + requestURL`（`http` 或 `https`）；`GET` 用 `session.get(..., verify=False)`，`POST` 用 `session.post(url, payload, ..., verify=False)`；非 200 抛 `BrocadeZoningHttpException`，成功返回 `response.text`（`cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py:76-138`，协议与页面常量见 `cinder/zonemanager/drivers/brocade/fc_zone_constants.py:51-104`）。

| 环节 | 发往交换机的字典 / 字符串 Key | 返回解包 Key / 规则 | 锚点 |
|---|---|---|---|
| 认证令牌 | `GET /secinfo.html`；分隔符 `--BEGIN SECINFO` / `--END SECINFO`；NVP `RANDOM`；`auth_string = user + ":" + pwd + ":" + random_no` → `base64.encode_as_text` → `"Custom_Basic " + token` | `self.random_no`、`self.auth_header` | `brcd_http_fc_zone_client.py:140-171` (`create_auth_token`) |
| 登录校验 | `GET /authenticate.html`，请求头 `{"Authorization": auth_header}` | NVP `authenticated == "yes"` 成功；失败取 `errCode`；成功后把密码替换为 `xxx` 重建头 | `brcd_http_fc_zone_client.py:173-210` (`authenticate`) |
| VF 上下文 | `POST /session.html`，载荷 `zone_constant.CHANGE_VF.format(vfid=vfid)` | NVP `sessionLFId == vfid`；可管理列表取 `manageableLFList` | `brcd_http_fc_zone_client.py:266-317` (`change_vf_context`) |
| 读取分区 | `GET /gzoneinfo.htm`，请求头 `Authorization` | `--BEGIN ZONE INFO`~`--END ZONE INFO` 段 `split()`；`\x01`→`cfgs`、`\x02`→`zones`、`\x03`→`alias`、`\x04`→`qlps`、`\x06`→`ifas`、`\x07`→`active_cfg`；`d__efault__Cfg` 归一为空串 | `brcd_http_fc_zone_client.py:331-404` (`get_zone_info`) |
| 活动 zone set | 无新增请求（读本地缓存） | 返回 `{"active_zone_config": self.active_cfg, "zones": {n: self.zones[n].split(";")}}` | `brcd_http_fc_zone_client.py:445-484` (`get_active_zone_set`) |
| 写入 zone | `POST /gzoneinfo.htm`，载荷 `zonecfginfo=...`；`activate=True` 时以 `\x05&saveonly=false` 结尾，否则 `true` | 轮询 `GET /gzoneinfo.htm?txnId={txnId}`，`timeout=360`、`sleep=3`；取 NVP `errorCode` / `errorMessage`，`errorCode != "0"` 抛异常 | `brcd_http_fc_zone_client.py:486-544` (`add_zones`)、`:603-652` (`form_zone_string`)、`:866-912` (`post_zone_data`) |
| 更新 / 删除 | `update_zones` 以 `ZONE_ADD` / `ZONE_REMOVE` 走集合差集；`delete_zones` 入参按 `;` 切成 zone 名 | 复用 `post_zone_data` 的 `errorCode` 判定 | `brcd_http_fc_zone_client.py:546-601` (`update_zones`)、`:777-864` (`delete_zones`, `delete_zones_cfgs`) |
| nameserver | `GET /nsinfo.htm` | `--BEGIN NS INFO`~`--END NS INFO`；按 `;N    ;` 定位，偏移 7 后取 23 字符 | `brcd_http_fc_zone_client.py:753-775` (`get_nameserver_info`) |
| 固件版本 | `GET /switch.html` | NVP `swFWVersion` 去前导 `v`；`int(ver[0] + ver[1]) > 63` 视为 v6.4+ | `brcd_http_fc_zone_client.py:406-443` (`is_supported_firmware`) |

### 5.2 Brocade SSH CLI（`BrcdFCZoneClientCLI`）

客户端实现为 `cinder/zonemanager/drivers/brocade/brcd_fc_zone_client_cli.py:40-56` (`BrcdFCZoneClientCLI`)，命令字常量集中在 `cinder/zonemanager/drivers/brocade/fc_zone_constants.py:31-46`：`cfgactvshow`、`zonecreate `、`cfgcreate `、`cfgsave`、`cfgadd `、`cfgenable `、`cfgdisable`、`cfgdelete `、`cfgremove `、`zonedelete `、`zoneadd `、`zoneremove `、`cfgtransshow`、`cfgtransabort`、`nsshow`、`nscamshow`。

| 方法 | 真实命令字符串（含占位键） | 返回解包字段 | 锚点 |
|---|---|---|---|
| `add_zones` | `'zonecreate "%(zone)s", "%(zone_members_with_sep)s"'`；成员以 `';'.join(...)`；配置 `'cfgcreate "%(zoneset)s", "%(zones)s"'` 或 `'cfgadd "%(zoneset)s", "%(zones)s"'`，新 zoneset 名 `OpenStack_Cfg` | `apply_zone_change(cmd.split())`，stdout 非空即视为错误 | `brcd_fc_zone_client_cli.py:121-199`、`:372-387` (`apply_zone_change`) |
| `update_zones` | `'%(operation)s "%(zone)s", "%(zone_members_with_sep)s"'`，`operation` 取 `zoneadd ` / `zoneremove ` | 成功走 `activate_zoneset(cfg_name)` 或 `_cfg_save()` | `brcd_fc_zone_client_cli.py:201-264` |
| `delete_zones` | `'cfgdelete "%(active_zoneset_name)s"'`（删整组）或 `'cfgremove "%(active_zoneset_name)s", "%(zone_names)s"'`；逐区 `'zonedelete "%(zone_name)s"'` | 入参 `zone_names` 以 `;` 切分；异常 `_cfg_trans_abort()` | `brcd_fc_zone_client_cli.py:275-319`、`:346-353` |
| `activate_zoneset` | `[ACTIVATE_ZONESET, cfgname]`（`cfgenable ` + 名） | `_ssh_execute(cmd_list, True, 1)` | `brcd_fc_zone_client_cli.py:266-273` |
| `get_active_zone_set` | `cfgactvshow` | 按 `\t` 切列：`cfg:` 后取 `line_split[1]` 作 zoneset 名；`line_split[1]` 作 zone 名、`line_split[2]` 作成员；返回 `zones` 与 `active_zone_config` | `brcd_fc_zone_client_cli.py:58-119` |
| `get_nameserver_info` | `'%(nsshow)s;%(nscamshow)s'` → `nsshow;nscamshow` | 仅保留含 `" NL "` 或 `" N "` 的行，取 `line.split(';')[2]` | `brcd_fc_zone_client_cli.py:321-341`、`:430-449` |
| 传输层 | `command = ' '.join(cmd_list)`；`SSHPool(..., min_size=1, max_size=5)`；`processutils.ssh_execute` 或 `ssh.exec_command` 后写 `YES='y'` | 退出码 `0` 视为成功；失败重抛 `ProcessExecutionError` | `brcd_fc_zone_client_cli.py:451-567` |

### 5.3 Cisco CLI（`CiscoFCZoneClientCLI`）

命令字常量见 `cinder/zonemanager/drivers/cisco/fc_zone_constants.py:21-33`：`zoneset`、`zone`、`pwwn`、`zones`、`zoneadd`、`zoneremove`，以及 `show zoneset active vsan `、`show fcns database vsan `、`show zone status vsan `。

| 方法 | 真实命令结构（列表即参数顺序） | 返回解包字段 | 锚点 |
|---|---|---|---|
| `get_active_zone_set` | `[GET_ACTIVE_ZONE_CFG, self.fabric_vsan, ' \| no-more']` | `re.split(r'[\s\[\]]+', line)`；`zoneset` 后 `+2` 取名、`zone` 后 `+2` 取名、`pwwn` 后 `+1` 取成员；返回 `zones` / `active_zone_config` | `cisco_fc_zone_client_cli.py:63-134` |
| `get_zoning_status` | `[GET_ZONE_STATUS, self.fabric_vsan]` | `mode:` → `zone_status['mode']`（`enhanced`/`basic`）；`session:` → `zone_status['session']`；驱动以 `session == 'none'` 为写入前置 | `cisco_fc_zone_client_cli.py:280-316`、`cisco_fc_zone_driver.py:160` |
| `add_zones` | `[['conf'], ['zoneset','name',cfg_name,'vsan',fabric_vsan], ['zone','name',zone], ['member','pwwn',member], ['end']]` | `_ssh_execute(zone_cmds, True, 1)`；`activate` 时再 `activate_zoneset` | `cisco_fc_zone_client_cli.py:136-197` |
| `update_zones` | `zone_mod_cmd = ['member','pwwn']`（`ZONE_ADD`）或 `['no','member','pwwn']`（`ZONE_REMOVE`）；追加 `zone_mod_cmd + [member]` | 同上，末尾 `_cfg_save()` | `cisco_fc_zone_client_cli.py:199-263` |
| `delete_zones` | `[['conf'], ['zoneset','name',active_zoneset_name,'vsan',fabric_vsan]]`，再对 `set(zone_names.split(';'))` 追加 `['no','zone','name',zone]`，末尾 `['end']` | 异常处理后转 `CiscoZoningCliException` | `cisco_fc_zone_client_cli.py:318-353` |
| `activate_zoneset` | `['conf']` + `['zoneset','activate','name',cfgname,'vsan',vsan]`；`zone_status['mode'] == 'enhanced'` 时追加 `['zone','commit','vsan',fabric_vsan]`；末尾 `['end']` | `_ssh_execute(cmd_list, True, 1)` | `cisco_fc_zone_client_cli.py:265-278` |
| `get_nameserver_info` | `[FCNS_SHOW, self.fabric_vsan]` | 仅保留含 `" N "` 的行，取 `line.split()[2]` | `cisco_fc_zone_client_cli.py:355-378`、`:400-419` |
| 传输层 | 逐条 `utils.check_ssh_injection(cmd)`；`command = ' ; '.join(map(lambda x: ' '.join(x), cmd_list))`；`_cfg_save` 为 `['copy','running-config','startup-config']` 且 `@utils.retry(..., retries=5)` | 退出码非 0 重抛 `ProcessExecutionError` | `cisco_fc_zone_client_cli.py:380-383`、`:444-521` |

### 5.4 SAN 上下文返回契约

`FCSanLookupService.get_device_mapping_from_network` 公开返回结构由 `BrcdFCSanLookupService` 落地：以 fabric 名为 key，每个 value 含 `initiator_port_wwn_list` 与 `target_port_wwn_list` 两个列表；nameserver 数据经 `get_formatted_wwn` 后做包含过滤，返回前再去掉 `:`（`cinder/zonemanager/drivers/brocade/brcd_fc_san_lookup_service.py:134-164`）。`FCSanLookupServiceException` 在缺 `fc_fabric_names`、SSH 失败或封装调用失败时抛出（`cinder/zonemanager/fc_san_lookup_service.py:86-96`、`brcd_fc_san_lookup_service.py:91-127`）。

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **改 `conn_info['data']` 键**：动 `cinder/zonemanager/fczm_constants.py:18-22` → 同步 `ZoneManager.add_connection/delete_connection` 取键逻辑（`cinder/zonemanager/fc_zone_manager.py:203-215`、`:280-290`）→ 核对第 4 节全部 volume driver 装饰器入口与 `initiator_target_map` 构造点（`cinder/zonemanager/utils.py:86-93`、`:110-117`）→ 更新 [integrations/index.md](../index.md)。
- **改 `get_friendly_zone_name` 拼装或截断长度**：`cinder/zonemanager/drivers/driver_utils.py:26-78` → 复核 Brocade/Cisco 两个 `SUPPORTED_CHARS`（`brcd_fc_zone_driver.py:50`、`cisco_fc_zone_driver.py:49`）→ 复核前缀配置读取（`brcd_fc_zone_driver.py:134-135`、`cisco_fc_zone_driver.py:104-108`）→ 同步更新 `tests/` 中 zone 名精确断言。
- **改南向请求字典 / 命令字**：Brocade HTTP 头与事务字段（`brcd_http_fc_zone_client.py:90`、`:885-912`）或 `fc_zone_constants.py:51-104`；Brocade CLI 命令串（`brcd_fc_zone_client_cli.py:160-186`、`:240-243`、`:297-305`）；Cisco 命令列表（`cisco_fc_zone_client_cli.py:173-182`、`:236-248`、`:331-339`）→ 逐一核对第 5 节的返回解包键，避免交换机侧返回字段变化后仍按旧键取值。
- **改驱动加载方式**：`zone_driver` / `fc_san_lookup_service` / `*_sb_connector` 三项默认值与 `import_object` 调用点（`fc_zone_manager.py:110-119`、`fc_san_lookup_service.py:79-84`、`brcd_fc_zone_connector_factory.py:62-83`）必须成组修改；新驱动需实现 `FibreChannelZoneManagerDriver` 的三个方法（`cinder/interface/fczm_driver.py:26-78`）并注册 `@interface.fczmdriver`（`brcd_fc_zone_driver.py:61`、`cisco_fc_zone_driver.py:61`）。
- **隐式陷阱**：Brocade HTTP 用 `\x01`~`\x07` 控制符作 zone string 分隔符，字符串末尾还带 `&saveonly=`，序列化时不可转义；Brocade CLI 的 zone 成员以 `;` 连接但走 SSH 时不对 `;` 做注入校验（`brcd_fc_zone_client_cli.py:451-455`）；Cisco `activate_zoneset` 在 `enhanced` 模式额外执行 `zone commit`，`basic` 模式不执行；两厂 `host_name` 处理不一致——add 路径 `replace(" ", "_")`，delete 路径 Brocade 不再替换（`fc_zone_manager.py:206-209`、`:283-284`），会直接影响 friendly zone name 命中，改名规则时须一并验证 attach/detach 对称性。
