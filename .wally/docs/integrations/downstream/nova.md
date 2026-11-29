---
kind: downstream-contract
scope: nova
status: draft
origin: generated
source_paths: [cinder/compute/nova.py, cinder/volume/manager.py, cinder/volume/drivers/remotefs.py, cinder/scheduler/filters/instance_locality_filter.py, cinder/compute/__init__.py, cinder/exception.py]
symbols: [novaclient, API.extend_volume, API._get_volume_extended_event, API._send_events, API.update_server_volume, API.create_volume_snapshot, API.delete_volume_snapshot, API.get_server, API.has_extension]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Nova（compute）

Nova 是本仓唯一的外部计算服务下游，由 `cinder/compute/nova.py:107-167` (`novaclient`) 用 keystoneauth1 插件 + session 构造 novaclient 客户端，再由 `cinder/compute/nova.py:170` (`API`) 暴露卷挂载点变更、扩容外部事件、在线快照辅助与实例查询四类出向能力。通信协议为 HTTPS/REST（novaclient SDK），公共成功判定分两路：事件上报走 `response` 列表逐项 `code == 200`（`cinder/compute/nova.py:192-203` (`API._send_events`)），其余写操作无返回体、以「不抛异常」为成功；工厂入口见 `cinder/compute/__init__.py:31-34` (`API`)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `cinder/compute/nova.py`，类 `API(base.Base)` | `cinder/compute/nova.py:170` (`API`) |
| 工厂与可替换实现 | `compute.API()` 读取 `compute_api_class`，默认 `cinder.compute.nova.API` | `cinder/compute/__init__.py:21-24`、`cinder/compute/__init__.py:31-34` (`API`) |
| 底层传输 | `novaclient.client.Client` + `keystoneauth1.loading` session | `cinder/compute/nova.py:151-154`、`cinder/compute/nova.py:156-165` (`novaclient`) |
| 默认 API 版本 | `NOVA_API_VERSION = "2.1"` | `cinder/compute/nova.py:86` (`NOVA_API_VERSION`) |
| 端点与超时配置键 | `[nova] region_name` / `[nova] interface`（默认 `public`，choices `public/admin/internal`）/ `[nova] token_auth_url` / `[nova] insecure` / `[nova] cafile`；`timeout` 为函数入参，`None` 表示关闭超时 | `cinder/compute/nova.py:52-67`、`cinder/compute/nova.py:73-82`、`cinder/compute/nova.py:114-116` |
| 扩展白名单 | `nova_extensions` 从 `discover_extensions("2.1")` 结果中仅保留 `assisted_volume_snapshots`、`list_extensions`、`server_external_events` | `cinder/compute/nova.py:88-92` (`nova_extensions`) |
| 公共请求信封 | 无需自组 JSON：由 novaclient 资源方法发请求（`server_external_events.create(events)`、`volumes.update_server_volume(...)`、`assisted_volume_snapshots.create/delete(...)`、`servers.get(...)`、`list_extensions.show_all()`） | `cinder/compute/nova.py:182`、`cinder/compute/nova.py:215-217`、`cinder/compute/nova.py:223-225`、`cinder/compute/nova.py:231-233`、`cinder/compute/nova.py:207`、`cinder/compute/nova.py:239` |
| 下游成功判定 | 事件：列表每项 `code == 200`；写操作：调用返回即视为成功，异常按第 6 节翻译 | `cinder/compute/nova.py:193-201`、`cinder/compute/nova.py:212-233` |

### 1.1 `novaclient()` 认证参数字典与 Client 构造字典

三选一认证分支（特权配置插件 → 旧版密码 → 当前用户 token），最终汇入同一个 `Client` 构造调用；下表按源码字面 Key 展开，含任务约定的 10 个键：

```python
# cinder/compute/nova.py:121-165
{
  # 认证插件三选一（分支条件，非 Client 直接参数）
  "auth_type": "CONF[nova].auth_type",              # :121-123 load_auth_from_conf_options
  "token": "context.auth_token",                    # :146-149 identity.Token
  "password": "CONF.os_privileged_user_password",   # :133-139 identity.Password
  # Client 关键字参数（:156-165）
  "region_name": "CONF[nova].region_name",
  "interface": "CONF[nova].interface",              # 落为 endpoint_type=
  "insecure": "CONF[nova].insecure",
  "cacert": "CONF[nova].cafile",                    # 落为 cacert=
  "timeout": "timeout 入参",                        # None 关闭超时
  "global_request_id": "context.global_id",
  "extensions": "nova_extensions",                  # 三项白名单
}
```

| 字典 Key | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `auth_type` | `str` | `privileged_user=True` 且 `[nova] auth_type` 已配置 | 无 | `ks_loading.load_auth_from_conf_options(CONF, NOVA_GROUP)` 读取配置插件 | `cinder/compute/nova.py:121-123` |
| `token` | `str` | 非特权分支 | `context.auth_token` | `identity.Token(auth_url, token, project_name, project_domain_id)`，`auth_url` 取 `[nova] token_auth_url` 或 `context.service_catalog` 中 `type=identity` 端点 | `cinder/compute/nova.py:141-149`、`cinder/compute/nova.py:95-104` |
| `password` | `str` | 特权且未配置 `[nova] auth_type`、但 `os_privileged_user_name` 已设置 | `CONF.os_privileged_user_password` | `identity.Password(auth_url, username, password, project_name, project_domain_id, user_domain_id)` | `cinder/compute/nova.py:124-139` |
| `region_name` | `str` | 构造 Client 必传 | `None` | `CONF[NOVA_GROUP].region_name` | `cinder/compute/nova.py:161` |
| `interface` | `str` | 构造 Client 必传 | `public` | `CONF[NOVA_GROUP].interface`，作为 `endpoint_type=` 传入 | `cinder/compute/nova.py:58-63`、`cinder/compute/nova.py:162` |
| `insecure` | `bool` | 构造 Client 必传 | session 配置默认 | `CONF[NOVA_GROUP].insecure` | `cinder/compute/nova.py:159` |
| `cacert` | `str` | 构造 Client 必传 | session 配置默认 | `CONF[NOVA_GROUP].cafile`（旧键 `nova_ca_certificates_file`） | `cinder/compute/nova.py:73-76`、`cinder/compute/nova.py:163` |
| `timeout` | `int/None` | 可选 | `None`（关闭） | 函数入参直接透传，仅 `get_server`/`has_extension` 调用方显式给值 | `cinder/compute/nova.py:160`、`cinder/compute/nova.py:207`、`cinder/compute/nova.py:238-239` |
| `global_request_id` | `str` | 构造 Client 必传 | `context.global_id` | 请求上下文透传，用于跨服务链路追踪 | `cinder/compute/nova.py:164` |
| `extensions` | `list` | 构造 Client 必传 | `nova_extensions` 三项白名单 | `discover_extensions(NOVA_API_VERSION)` 过滤 `name in (...)` | `cinder/compute/nova.py:88-92`、`cinder/compute/nova.py:165` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改本文件任一方法签名、事件字典 Key 或返回值前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `API.extend_volume` | `VolumeManager.extend_volume`（`compute.API()` 局部变量） | 卷扩容后在线通知 Nova | `cinder/volume/manager.py:2558-2562` |
| `API.update_server_volume` | `VolumeManager.migrate_volume_completion` 迁移分支 | 卷迁移（异步换挂载点） | `cinder/volume/manager.py:2083-2090` |
| `API.create_volume_snapshot` | `RemoteFsVolumeDriver._create_snapshot_online`（`self._nova`） | 在线快照创建（Nova assisted） | `cinder/volume/drivers/remotefs.py:712-718`、`cinder/volume/drivers/remotefs.py:1449-1459` |
| `API.delete_volume_snapshot` | `RemoteFsVolumeDriver._nova_assisted_vol_snap_delete` | 在线快照删除（Nova assisted） | `cinder/volume/drivers/remotefs.py:1560-1565` |
| `API.has_extension` | `InstanceLocalityFilter._nova_has_extended_server_attributes` | `local_to_instance` 调度过滤前置校验 | `cinder/scheduler/filters/instance_locality_filter.py:66-70` |
| `API.get_server` | `InstanceLocalityFilter.backend_passes` | 根据实例所在 host 过滤后端 | `cinder/scheduler/filters/instance_locality_filter.py:105-107` |
| `API._get_volume_extended_event` / `API._send_events` | 仅由 `API.extend_volume` 内部调用 | 扩容事件拼装与发送 | `cinder/compute/nova.py:247-249`、`cinder/compute/nova.py:178-180` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 资源方法 | 读写类型 | 幂等 / 重试 / 超时 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `novaclient(context, privileged_user=False, timeout=None, api_version=None)` | `novaclient.client.Client(...)` +keystoneauth session | 建连 | 无重试；`timeout=None` 关闭 | `cinder/compute/nova.py:107-167` |
| 2 | `API._get_volume_extended_event(server_id, volume_id)` | 无（纯本地字典拼装） | 本地 | 无 I/O | `cinder/compute/nova.py:173-176` |
| 3 | `API._send_events(context, events, api_version=None)` | `POST server_external_events.create(events)` | 写 | 异常吞掉仅记日志，不重试 | `cinder/compute/nova.py:178-203` |
| 4 | `API.has_extension(context, extension, timeout=None)` | `list_extensions.show_all()` | 读 | `Timeout` 转 `APITimeout` | `cinder/compute/nova.py:205-210` |
| 5 | `API.update_server_volume(context, server_id, src_volid, new_volume_id)` | `volumes.update_server_volume(...)` | 写 | 特权客户端，无显式重试 | `cinder/compute/nova.py:212-217` |
| 6 | `API.create_volume_snapshot(context, volume_id, create_info)` | `assisted_volume_snapshots.create(volume_id, create_info=...)` | 写 | 特权客户端，驱动侧轮询结果 | `cinder/compute/nova.py:219-225` |
| 7 | `API.delete_volume_snapshot(context, snapshot_id, delete_info)` | `assisted_volume_snapshots.delete(snapshot_id, delete_info=...)` | 写 | 特权客户端，驱动侧轮询结果 | `cinder/compute/nova.py:227-233` |
| 8 | `API.get_server(context, server_id, privileged_user=False, timeout=None)` | `servers.get(server_id)` | 读 | `NotFound`→`ServerNotFound`，`Timeout`→`APITimeout` | `cinder/compute/nova.py:235-243` |
| 9 | `API.extend_volume(context, server_ids, volume_id)` | 组合 2 → 3，`api_version='2.51'` | 写 | 每个 server 一条事件 | `cinder/compute/nova.py:245-249` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

> 全部字典 Key 按源码字面列出，含条件分支 Key。

### 4.1 `API.extend_volume` → `server_external_events.create`（`cinder/compute/nova.py:245-249`、`cinder/compute/nova.py:173-176`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "name": "volume-extended",
  "server_uuid": "server-id-1",
  "tag": "volume_id"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `name` | `str` | 必填 | `"volume-extended"` | 常量字面量，标识扩容完成事件 | `cinder/compute/nova.py:174` |
| `server_uuid` | `str` | 必填 | — | `server_ids` 列表逐项，列表推导 `# for server_id in server_ids` | `cinder/compute/nova.py:247-248`、`cinder/compute/nova.py:175` |
| `tag` | `str` | 必填 | — | `volume_id` 入参；由 `VolumeManager.extend_volume` 传 `volume.id` | `cinder/compute/nova.py:176`、`cinder/volume/manager.py:2562` |

**`api_version='2.51'` 触发条件**：`API.extend_volume` 固定用字面量 `'2.51'` 调用 `_send_events`（`cinder/compute/nova.py:246`、`cinder/compute/nova.py:249`），该客户端版本随 `novaclient(..., api_version=api_version)` 传入 `APIVersion(...)`（`cinder/compute/nova.py:157`）。上游仅在卷处于 `in-use` 且有附件时才触发整条链路：`VolumeManager.extend_volume` 中 `attachments = volume.volume_attachment`，`orig_volume_status = 'in-use'` 时构造 `instance_uuids = [attachment.instance_uuid for attachment in attachments]` 并调用 `nova_api.extend_volume(context, instance_uuids, volume.id)`（`cinder/volume/manager.py:2549-2562`）；无附件则状态为 `available`，不发事件。

#### B. 下游返回字典与解包规则表（Response Unpacking）

`response` 必须是 `list`，否则 `LOG.error` 并 `return`（`cinder/compute/nova.py:188-190`）。逐项按 `code` 判定：

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `response[]` | `list[dict]` | `isinstance(response, list)` 不成立直接记错返回，不抛异常 | `cinder/compute/nova.py:188-190` |
| `response[].code` | `int/None` | `event.get('code') is None` → 置 `response_error = True` 并 `continue`；`code != 200` → `LOG.warning`；`code == 200` → `LOG.info` | `cinder/compute/nova.py:193-201` |
| `response_error` | `bool` | 仅在 `code` 缺失/为 `None` 时置 `True`；循环结束后为 `True` 再 `LOG.error('Error response returned from nova: %s.', response)`（注意：`code != 200` 本身不置该标志） | `cinder/compute/nova.py:191`、`cinder/compute/nova.py:194-196`、`cinder/compute/nova.py:202-203` |

`NotFound` 与任意 `Exception` 均在发送阶段被捕获，只记录 `LOG.warning` / `LOG.exception`，不向上抛出（`cinder/compute/nova.py:183-186`）。

### 4.2 `API.create_volume_snapshot` → `assisted_volume_snapshots.create`（`cinder/compute/nova.py:219-225`）

调用形态：`nova.assisted_volume_snapshots.create(volume_id, create_info=create_info)`（`cinder/compute/nova.py:223-225`），使用 `privileged_user=True` 客户端（`cinder/compute/nova.py:220`）。本仓不拼装 `create_info`，原样透传上游驱动构造的字典：

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑（上游） | 组装行号 |
|---|---|---|---|---|---|
| `create_info` | `dict` | 必填 | — | 由 `RemoteFsVolumeDriver._create_snapshot_online` 的局部变量 `connection_info` 传入 | `cinder/volume/drivers/remotefs.py:1456-1459` |
| `create_info.type` | `str` | 必填 | `"qcow2"` | 驱动字面量 | `cinder/volume/drivers/remotefs.py:1450` |
| `create_info.new_file` | `str` | 必填 | `os.path.basename(new_snap_path)` | 新建快照文件名 | `cinder/volume/drivers/remotefs.py:1451` |
| `create_info.snapshot_id` | `str` | 必填 | `snapshot.id` | 快照对象 ID | `cinder/volume/drivers/remotefs.py:1452` |
| `volume_id`（位置参数） | `str` | 必填 | `snapshot.volume_id` | 由驱动传入，作为 `create()` 第一个位置参数，与 `create_info` 分开 | `cinder/volume/drivers/remotefs.py:1458` |

返回解包：封装方法不返回、不解析响应；驱动侧通过轮询快照进度（`progress == '90%'` 视为 Nova 完成）等待 Nova 反向调用 cinderclient 更新数据库（`cinder/volume/drivers/remotefs.py:1460`、`cinder/volume/drivers/remotefs.py:1465-1467`）。

### 4.3 `API.delete_volume_snapshot` → `assisted_volume_snapshots.delete`（`cinder/compute/nova.py:227-233`）

调用形态：`nova.assisted_volume_snapshots.delete(snapshot_id, delete_info=delete_info)`（`cinder/compute/nova.py:231-233`），同样使用特权客户端（`cinder/compute/nova.py:228`）。`delete_info` 由 `RemoteFsVolumeDriver` 按两条分支拼装：

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑（上游） | 组装行号 |
|---|---|---|---|---|---|
| `snapshot_id`（位置参数） | `str` | 必填 | `snapshot.id` | 驱动传入 `_nova_assisted_vol_snap_delete(context, snapshot, delete_info)` | `cinder/volume/drivers/remotefs.py:1560-1565` |
| `delete_info.file_to_merge` | `str/None` | 必填 | 分支一 `new_base`（可能为 `None`）；分支二 `info['snapshot_file']` | 分支一为 blockRebase 场景，libvirt 可能清空 qcow2 backing 指针；分支二为 blockCommit 场景 | `cinder/volume/drivers/remotefs.py:1525-1528`、`cinder/volume/drivers/remotefs.py:1531`、`cinder/volume/drivers/remotefs.py:1543` |
| `delete_info.merge_target_file` | `str/None` | 必填 | 分支一 `None`（表示 current）；分支二 `info['base_file']` | 合并目标文件 | `cinder/volume/drivers/remotefs.py:1532`、`cinder/volume/drivers/remotefs.py:1544` |
| `delete_info.type` | `str` | 必填 | `"qcow2"` | 驱动字面量 | `cinder/volume/drivers/remotefs.py:1533`、`cinder/volume/drivers/remotefs.py:1545` |
| `delete_info.volume_id` | `str` | 必填 | `snapshot.volume.id` | 快照所属卷 ID | `cinder/volume/drivers/remotefs.py:1534`、`cinder/volume/drivers/remotefs.py:1546` |

### 4.4 `API.update_server_volume` / `API.get_server` / `API.has_extension`

| 方法 | 下游调用与入参 | 返回 / 解包 | 源码锚点 |
|---|---|---|---|
| `update_server_volume` | `nova.volumes.update_server_volume(server_id, src_volid, new_volume_id)`，三参数位置顺序固定为「server、旧卷、新卷」 | 无返回解包；迁移完成由 Nova 异步回调 | `cinder/compute/nova.py:212-217`、`cinder/volume/manager.py:2088-2090` |
| `get_server` | `novaclient(context, privileged_user=privileged_user, timeout=timeout).servers.get(server_id)` | 直接 `return` server 对象；调度侧读取 `INSTANCE_HOST_PROP` 判断后端匹配 | `cinder/compute/nova.py:235-239`、`cinder/scheduler/filters/instance_locality_filter.py:105-109` |
| `has_extension` | `novaclient(context).list_extensions.show_all()` | `extension in [e.name for e in nova_exts]`，返回 `bool`；调度侧查询 `'ExtendedServerAttributes'` | `cinder/compute/nova.py:205-210`、`cinder/scheduler/filters/instance_locality_filter.py:67-68` |

## 5. 符号级条件调用树（Symbolic Call Tree）

```text
# 扩容在线通知
VolumeManager.extend_volume -> cinder/volume/manager.py:2518 (self.extend_volume)
  ├─ self.driver.extend_volume(volume, new_size) -> :2533  [fail: error_extending + QUOTAS.rollback]
  ├─ attachments = volume.volume_attachment -> :2549
  └─ [if orig_volume_status == 'in-use'] :2558
       └─ nova_api.extend_volume(ctx, instance_uuids, volume.id) -> :2562
            └─ API.extend_volume -> cinder/compute/nova.py:245 (api_version='2.51')
                 ├─ API._get_volume_extended_event(server_id, volume_id) -> :173
                 │    └─ {"name":"volume-extended","server_uuid":server_id,"tag":volume_id}
                 └─ API._send_events(ctx, events, api_version='2.51') -> :178
                      └─ server_external_events.create(events) -> :182
                           ├─ [NotFound] LOG.warning -> :183-184
                           ├─ [Exception] LOG.exception -> :185-186
                           └─ [list] for event: code -> :193  [200=INFO / !=200=WARN / None=ERROR]
# 在线快照
RemoteFsVolumeDriver._create_snapshot_online -> cinder/volume/drivers/remotefs.py:1440
  └─ API.create_volume_snapshot(ctx, snapshot.volume_id, connection_info) -> nova.py:219
       └─ assisted_volume_snapshots.create(volume_id, create_info=...) -> :223
RemoteFsVolumeDriver._nova_assisted_vol_snap_delete -> remotefs.py:1560
  └─ API.delete_volume_snapshot(ctx, snapshot.id, delete_info) -> nova.py:227
       └─ assisted_volume_snapshots.delete(snapshot_id, delete_info=...) -> :231
# 迁移换挂载点
VolumeManager.migrate_volume_completion -> cinder/volume/manager.py:2083-2090 (migration branch)
  └─ API.update_server_volume(ctx, instance_uuid, volume.id, new_volume.id) -> nova.py:212
# 调度过滤
InstanceLocalityFilter.backend_passes -> cinder/scheduler/filters/instance_locality_filter.py:72
  ├─ _nova_has_extended_server_attributes -> :59
  │    └─ API.has_extension(ctx, 'ExtendedServerAttributes', timeout=REQUESTS_TIMEOUT) -> nova.py:205
  └─ API.get_server(ctx, instance_uuid, privileged_user=True, timeout=REQUESTS_TIMEOUT) -> :105
```

## 6. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `nova_exceptions.NotFound`（`get_server`） | 实例不存在 | 抛 `exception.ServerNotFound(uuid=server_id)`，message `Instance %(uuid)s could not be found.` | `cinder/compute/nova.py:240-241`、`cinder/exception.py:420-421` |
| `request_exceptions.Timeout`（`get_server`） | HTTP 请求超时 | 抛 `exception.APITimeout(service='Nova')`，message `Timeout while requesting %(service)s API.` | `cinder/compute/nova.py:242-243`、`cinder/exception.py:312-313` |
| `request_exceptions.Timeout`（`has_extension`） | 扩展列表查询超时 | 抛 `exception.APITimeout(service='Nova')` | `cinder/compute/nova.py:208-209` |
| `nova_exceptions.NotFound`（`_send_events`） | 外部事件接口不存在或版本不匹配 | 吞异常，`LOG.warning('Nova returned NotFound for events: %s.', events)`，扩容主流程不受影响 | `cinder/compute/nova.py:183-184` |
| 任意 `Exception`（`_send_events`） | 网络/服务端错误 | 吞异常，`LOG.exception('Failed to notify nova on events: %s.', events)` | `cinder/compute/nova.py:185-186` |
| `response` 非 `list` / `code` 为 `None` | 响应体结构异常 | 仅 `LOG.error`，不抛异常、不改变卷状态 | `cinder/compute/nova.py:188-190`、`cinder/compute/nova.py:194-196`、`cinder/compute/nova.py:202-203` |
| `nova_exceptions.EndpointNotFound` | service catalog 中无 identity 端点 | 由 `novaclient` 直接向外抛出，本封装不翻译 | `cinder/compute/nova.py:104` |

`APITimeout` 继承 `APIException`，后者在 `service` 未显式传入时默认填 `'unknown'`（`cinder/exception.py:306-309`）；本封装两处均显式传 `service='Nova'`。`ServerNotFound` 继承 `NotFound`（`cinder/exception.py:420`）。

## 7. 共变耦合与修改清单（Co-Change Playbook）

- **改事件字典 Key**（`cinder/compute/nova.py:173-176`）：同步修改单测断言 `cinder/tests/unit/compute/test_nova.py:244-251`（断言三条 Key 完整）→ 核对第 2 节 `extend_volume` 上游 `cinder/volume/manager.py:2562` → 更新 [`topology-and-mapping.md`](../topology-and-mapping.md) 的事件字段映射。
- **改 `api_version='2.51'`**（`cinder/compute/nova.py:246`）：联动 `cinder/compute/nova.py:157` 的 `APIVersion` 构造与单测 `cinder/tests/unit/compute/test_nova.py:241-243`（断言 `api_version='2.51'`）；Nova 侧 `server_external_events` 扩展须在 `nova_extensions` 白名单内（`cinder/compute/nova.py:88-92`）。
- **改 `novaclient()` 认证参数字典**（`cinder/compute/nova.py:121-165`）：核对 `[nova]` 配置组声明 `cinder/compute/nova.py:52-67` 与 session 选项 `cinder/compute/nova.py:73-82` → 核对所有 `privileged_user=True` 调用点（扩容、迁移、在线快照）→ 避免硬编码内部平台地址，端点一律走 `[nova] token_auth_url` 或 service catalog。
- **改 `create_info` / `delete_info` 结构**（`cinder/compute/nova.py:219-233`）：本封装是透传层，必须同时改上游拼装点 `cinder/volume/drivers/remotefs.py:1449-1453`、`cinder/volume/drivers/remotefs.py:1531-1546` 及对应驱动轮询逻辑，否则 Nova 侧无法解析 qcow2 合并参数。
- **改异常翻译**（`cinder/compute/nova.py:208-209`、`cinder/compute/nova.py:240-243`）：联动 `cinder/exception.py:312`、`cinder/exception.py:420` 的 message 与 `cinder/api/middleware/fault.py` 的对外错误映射；新增异常类型时补 `cinder/compute/nova.py:29` 的 `exception` 引用面。
- **陷阱一**：`_send_events` 对下游失败「只记日志不抛」，卷状态在 `cinder/volume/manager.py:2555-2556` 已先置为 `in-use/available`，故 Nova 未收到扩容事件不会回滚卷状态，排障需查日志而非卷状态。
- **陷阱二**：`response_error` 仅在 `code is None` 时置位，`code != 200` 只告警；以「是否存在非 200 项」判断成功会与源码行为不一致。
- **陷阱三**：`has_extension` 只捕获 `Timeout`，不捕获 `NotFound`；`get_server` 同时捕获 `NotFound` 与 `Timeout`，两者不可互换复制。

关联阅读：[`integrations/index.md`](../index.md) 给出全局出向边界，[`overview/system-architecture.md`](../../overview/system-architecture.md) 给出 compute 适配层在整体架构中的位置。
