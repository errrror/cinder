---
kind: downstream-contract
scope: glance
status: draft
origin: generated
source_paths: [cinder/image/glance.py, cinder/image/image_utils.py, cinder/exception.py, cinder/common/config.py, cinder/api/v2/volumes.py]
symbols: [_create_glance_client, get_api_servers, GlanceClientWrapper.call, GlanceImageService.detail, _extract_query_params, show, get_location, add_location, download, create, update, delete, _translate_from_glance, _translate_to_glance, _is_image_available, _reraise_translated_exception, _reraise_translated_image_exception]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：`glance`

Glance 是本仓镜像服务的唯一出向后端，提供镜像元数据查询与镜像数据流读取能力；Cinder 在 `cinder/image/glance.py:85-104` (`_create_glance_client`) 构造 `glanceclient.Client`，在 `cinder/image/glance.py:179-217` (`GlanceClientWrapper.call`) 统一做端点轮换、重试与异常翻译，并由 `cinder/image/glance.py:220-492` (`GlanceImageService`) 完成业务字典拼装与返回解包。成功判定分为两层：传输层由 `call()` 无异常返回决定，业务层由 `_is_image_available` 的可见性判定决定。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `cinder/image/glance.py`，`GlanceImageService` 负责出向字典组装与返回解包 | `cinder/image/glance.py:220-224` (`GlanceImageService.__init__`) |
| 底层传输客户端 | `glanceclient.Client(str(version), endpoint, **params)` | `cinder/image/glance.py:104` (`_create_glance_client`) |
| 端点配置键 | `glance_api_servers`（默认 `None`，取自 catalog）与 `glance_catalog_info`（默认 `image:glance:publicURL`） | `cinder/common/config.py:51-55`、`cinder/image/glance.py:48-53` |
| 版本与重试键 | `glance_api_version`（默认 `2`）、`glance_num_retries`（默认 `0`，总尝试数 `1 + N`） | `cinder/common/config.py:56-61`、`cinder/common/config.py:62-65` |
| 公共请求信封格式 | `GlanceClientWrapper.call(context, method, *args, **kwargs)`：`version` 与 `controller` 从 `kwargs` 弹出后，剩余 `kwargs` 原样透传给 `glanceclient` 控制器方法 | `cinder/image/glance.py:185`、`cinder/image/glance.py:196-198` (`call`) |
| 下游成功判定条件 | `getattr(controller, method)(*args, **kwargs)` 正常返回；可见性不足时由 `_is_image_available` 返回 `False`，`show`/`get_location` 转 `ImageNotFound` | `cinder/image/glance.py:198`、`cinder/image/glance.py:464-492` |

`_create_glance_client` 的客户端参数字典按条件注入，真实键如下（`cinder/image/glance.py:85-104`）：

| 客户端参数键 | 注入条件 | 值来源 | 行号 |
|---|---|---|---|
| `version` | `version is None` 时取配置值，最终以 `str(version)` 传给构造器 | `CONF.glance_api_version` | `:87-88`、`:104` |
| `insecure` | 仅 `use_ssl is True` | `CONF.glance_api_insecure` | `:90-93` |
| `ssl_compression` | 仅 `use_ssl is True` | `CONF.glance_api_ssl_compression` | `:94` |
| `cacert` | 仅 `use_ssl is True` | `CONF.glance_ca_certificates_file` | `:95` |
| `token` | 仅 `CONF.auth_strategy == 'keystone'` | `context.auth_token` | `:98-99` |
| `timeout` | 仅 `CONF.glance_request_timeout is not None` | `CONF.glance_request_timeout` | `:100-101` |
| `global_request_id` | 无条件 | `context.global_id` | `:103` |
| `endpoint` | 无条件，格式 `%(scheme)s://%(netloc)s` | `https` 或 `http` 由 `use_ssl` 决定 | `:90-97`、`:102` |

端点发现链：`get_api_servers` 先在 `CONF.glance_api_servers is None` 时按 `service_type:service_name:endpoint_type` 三段拆分 `glance_catalog_info`，拆分失败抛 `InvalidConfigurationValue`（`cinder/image/glance.py:118-126`）；随后从 `context.service_catalog` 中筛 `entry['type']` 命中项并取 `endpoints[0][endpoint_type]`（`:127-130`），否则直接采用配置列表（`:131-133`）。每个地址缺失 `//` 时补 `http://`（`:135-137`），`netloc = url.netloc + url.path`、`use_ssl = (scheme == 'https')`（`:138-141`），最后 `random.shuffle` + `itertools.cycle` 生成无限轮换迭代器（`:143-144`）；单次客户端由 `_create_onetime_client` 用 `next()` 取下一个端点（`cinder/image/glance.py:170-177`）。静态客户端由 `get_remote_image_service` 解析 href 后固定 netloc（`cinder/image/glance.py:632-640`）。

符号级条件调用树：

```text
GlanceImageService.<method>(context, ...)
  ├─ [query] detail -> _extract_query_params -> {filters, marker, limit, sort_key, sort_dir}
  │    └─ v1 注入 filters.is_public='none' -> call(controller='images', 'list', **params)
  ├─ [transport] GlanceClientWrapper.call -> version/controller 弹出 kwargs -> getattr(controller, method)
  │    ├─ [retry_excs] ServiceUnavailable|InvalidEndpoint|CommunicationError -> sleep(1) -> 第 N 次 GlanceConnectionFailed
  │    └─ [HTTPOverLimit] -> ImageLimitExceeded
  ├─ [availability] _is_image_available -> False -> ImageNotFound
  └─ [unpack] _translate_from_glance -> base props + properties + datetime + json loads
```

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改本文件任一方法签名或返回值前，必须逐一核对以下全部调用点；完整业务流视图见 [`integrations/topology-and-mapping.md`](../topology-and-mapping.md) 与 [`integrations/index.md`](../index.md)。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `get_default_image_service` / `detail` / `show` | `VolumeController._image_uuid_from_ref` | `cinder/api/v2/volumes.py:130-164`，`filters={'name': image_ref}` 走 `detail` | `cinder/api/v2/volumes.py:140`、`cinder/api/v2/volumes.py:145`、`cinder/api/v2/volumes.py:154-155` |
| `create` | `VolumeAPI.create_volume_from_snapshot` 注册镜像元数据 | 卷创建业务流 | `cinder/volume/api.py:1268` |
| `add_location` / `get_location` / `show` / `delete` | `VolumeManager.copy_volume_to_image` | 卷转镜像业务流 | `cinder/volume/manager.py:1440`、`cinder/volume/flows/manager/create_volume.py:306`、`cinder/volume/manager.py:1522`、`cinder/volume/manager.py:1529` |
| `get_remote_image_service` / `show` | `CreateVolumeFromImage.get_image` / 校验流 | taskflow 卷创建前置校验 | `cinder/volume/flows/manager/create_volume.py:301`、`cinder/volume/flows/api/create_volume.py:207`、`cinder/volume/flows/api/create_volume.py:241` |
| `show` | `netapp_nfs_cmode` / `VMDKDriver` / `SheepdogDriver` | 厂商驱动镜像元数据读取 | `cinder/volume/drivers/netapp/dataontap/nfs_cmode.py:624`、`cinder/volume/drivers/vmware/vmdk.py:1186`、`cinder/volume/drivers/sheepdog.py:573` |
| `download` / `show` / `update` | `image_utils.fetch` / `fetch_verify_image` / `upload_volume` | 镜像下载、校验与上传 | `cinder/image/image_utils.py:223`、`cinder/image/image_utils.py:289`、`cinder/image/image_utils.py:347`、`cinder/image/image_utils.py:446` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 控制器方法 | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `detail(context, **kwargs) -> list[dict]` | `images.list(**params)` | 读 | 可重试；`filters/marker/limit/sort_key/sort_dir` 白名单；单批由 `limit` 控制 | `cinder/image/glance.py:228-241` |
| 2 | `show(context, image_id) -> dict` | `images.get(image_id)` | 读 | 可重试；单镜像 | `cinder/image/glance.py:263-274` |
| 3 | `get_location(context, image_id) -> (str, list)` | `images.get(image_id)`，强制 `version=2` | 读 | v1 直接返回空二元组；可重试 | `cinder/image/glance.py:276-300` |
| 4 | `add_location(context, image_id, url, metadata) -> dict` | `images.add_location(...)`，强制 `version=2` | 写 | 仅 v2 允许，非幂等，**禁自动重试语义由调用方保证** | `cinder/image/glance.py:302-314` |
| 5 | `download(context, image_id, data=None) -> generator|None` | `images.data(image_id)` 或 `file://` 直读 | 读 | 可重试；`file` scheme 命中 `allowed_direct_url_schemes` 时走本地拷贝 | `cinder/image/glance.py:316-342` |
| 6 | `create(context, image_meta, data=None) -> dict` | `images.create(**meta)` | 写 | **本方法无异常翻译包裹**，非幂等 | `cinder/image/glance.py:344-354` |
| 7 | `update(context, image_id, image_meta, data=None, purge_props=True) -> dict` | `images.upload` + `images.update` 或 `images.get` | 写 | v2 拆分为 upload/update；v1 单步 update | `cinder/image/glance.py:356-399` |
| 8 | `delete(context, image_id) -> bool` | `images.delete(image_id)` | 写 | 幂等失败转 `ImageNotFound`；成功固定返回 `True` | `cinder/image/glance.py:401-412` |
| 9 | `_translate_from_glance(context, image)` | `schemas.get(schema_name='image')`，强制 `version=2` | 读 | schema 对象在实例内惰性缓存 | `cinder/image/glance.py:414-447` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `detail` → `images.list`（`cinder/image/glance.py:228-259`）

**A. 发往下游的组装字典表（Outbound Payload Dict）**

```json
{
  "filters": {"name": "cirros", "is_public": "none"},
  "marker": "image-uuid",
  "limit": 100,
  "sort_key": "created_at",
  "sort_dir": "desc"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `filters` | `dict` | 上游 `kwargs` 含该键才写入 | 不传该键 | `accepted_params` 白名单命中后 `_params[param] = params.get(param)` | `cinder/image/glance.py:245-249` |
| `marker` | `str` | 上游 `kwargs` 含该键才写入 | 不传该键 | 同上，透传分页游标 | `cinder/image/glance.py:245-249` |
| `limit` | `int` | 上游 `kwargs` 含该键才写入 | 不传该键 | 同上，透传单批上限 | `cinder/image/glance.py:245-249` |
| `sort_key` | `str` | 上游 `kwargs` 含该键才写入 | 不传该键 | 同上 | `cinder/image/glance.py:245-249` |
| `sort_dir` | `str` | 上游 `kwargs` 含该键才写入 | 不传该键 | 同上 | `cinder/image/glance.py:245-249` |
| `filters.is_public` | `str` | **仅 `CONF.glance_api_version <= 1`** | `'none'` | 先 `_params.setdefault('filters', {})`，再 `filters.setdefault('is_public', 'none')`；v2 不注入，依赖 `visible` 默认返回全部 | `cinder/image/glance.py:255-259` |

调用形态为 `self._client.call(context, 'list', **params)`（`cinder/image/glance.py:232`），`controller` 未显式传入时默认 `'images'`（`cinder/image/glance.py:197`）。

**B. 下游返回字典与解包规则表（Response Unpacking）**

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `images[]` | `list[glance image]` | 逐个 `_is_image_available` 过滤，不可用项直接丢弃 | `cinder/image/glance.py:236-239` |
| `image.properties` | `dict` | 供 `_is_image_available` 比对 `owner_id` / `project_id` / `user_id` | `cinder/image/glance.py:479-492` |
| `image` 基础属性 | `dict` | `_translate_from_glance` 按 schema 拆为顶层键与 `properties` 键 | `cinder/image/glance.py:431-441` |
| `created_at` / `updated_at` / `deleted_at` | `datetime` | `timeutils.parse_isotime` 原地转换 | `cinder/image/glance.py:445`、`cinder/image/glance.py:495-500` |
| `properties.block_device_mapping` / `properties.mappings` | `any` | `jsonutils.loads` 仅在值为字符串时反序列化 | `cinder/image/glance.py:446`、`cinder/image/glance.py:504-508`、`:516-527` |

**C. 下游错误码拦截与翻译**

`except Exception` 统一进入 `_reraise_translated_exception`（`cinder/image/glance.py:233-234`、`:585-589`），映射表见 4.10；`call` 内 `HTTPOverLimit` 已先转为 `ImageLimitExceeded`（`cinder/image/glance.py:216-217`）。

### 4.2 `show` → `images.get`（`cinder/image/glance.py:263-274`）

**A. 发往下游的组装字典表**：无业务字典，单个位置参数 `image_id` 随 `call(context, 'get', image_id)` 透传（`cinder/image/glance.py:266`）；`kwargs` 中无 `version`/`controller` 时分别取 `self.version` 与 `'images'`（`:185`、`:197`）。

**B. 返回解包**：`_is_image_available` 为 `False` 抛 `ImageNotFound(image_id=image_id)`（`:270-271`）；否则 `_translate_from_glance` 产出顶层基础属性 + `properties` 子字典（`:273`），并做时间戳与 JSON 反解包。

**C. 错误翻译表**

| 下游异常 / 条件 | 下游语义 | 本仓异常 | 行号 |
|---|---|---|---|
| `glanceclient.exc.Forbidden` / `Unauthorized` | 无权限 | `ImageNotAuthorized(image_id=...)` | `cinder/image/glance.py:593-595` |
| `glanceclient.exc.NotFound` | 镜像不存在 | `ImageNotFound(image_id=...)` | `cinder/image/glance.py:596-597` |
| `glanceclient.exc.BadRequest` | 非法请求 | `Invalid(exc_value)` | `cinder/image/glance.py:598-599` |
| 其他异常 | 未识别 | 原异常经 `six.reraise` 保留 traceback | `cinder/image/glance.py:600`、`cinder/image/glance.py:578-582` |
| 可见性判定失败 | 无 auth_token 且非 public/非同租户/非同用户 | `ImageNotFound` | `cinder/image/glance.py:270-271` |

### 4.3 `get_location` → `images.get`（强制 v2，`cinder/image/glance.py:276-300`）

**A. 组装字典表**

| 键 | 注入条件 | 值 | 行号 |
|---|---|---|---|
| `version`（`call` 弹出键，非 glanceclient 参数） | 无条件 | `2`，覆盖 `self.version` | `cinder/image/glance.py:288` |
| 位置参数 `image_id` | 无条件 | 入参原值 | `cinder/image/glance.py:289` |

v1 时短路返回 `(None, None)`，不发任何下游请求（`:283-285`）。

**B. 返回解包**：`direct_url = getattr(image_meta, 'direct_url', None)`、`locations = getattr(image_meta, 'locations', None)`（`:299-300`）；`locations` 元素由调用方以 `loc.get('url')` 取地址（`cinder/image/glance.py:320`）。

**C. 错误翻译表**：同 4.2（`_reraise_translated_image_exception`，`:290-291`），可见性失败抛 `ImageNotFound`（`:293-294`）。

### 4.4 `add_location` → `images.add_location`（强制 v2，`cinder/image/glance.py:302-314`）

**A. 组装字典表**

| 键 | 注入条件 | 值 | 行号 |
|---|---|---|---|
| `version`（`call` 弹出键） | 无条件 | `2` | `cinder/image/glance.py:309` |
| 位置参数 `image_id` / `url` / `metadata` | 无条件 | 三个入参按序透传 | `cinder/image/glance.py:311-312` |

`CONF.glance_api_version != 2` 时直接抛 `Invalid("Image API version 2 is disabled.")`，不下发请求（`:307-308`）。

**B. 返回解包**：直接返回 glanceclient 结果字典，不做 `_translate_from_glance`（`:311`）。

**C. 错误翻译表**：同 4.2，`_reraise_translated_image_exception(image_id)`（`:313-314`）。

### 4.5 `download` → `images.data` / `file://`（`cinder/image/glance.py:316-342`）

**A. 组装字典表**：无业务字典，位置参数 `image_id` 随 `call(context, 'data', image_id)` 下发（`:334`）。旁路分支：当 `data` 非空且 `'file' in CONF.allowed_direct_url_schemes` 时，先 `get_location` 得到 `direct_url` 与 `locations`，拼 `urls = [direct_url] + [loc.get('url') for loc in locations or []]`（`:318-320`），过滤 `None` 后仅接受 `parsed_url.scheme == 'file'`，用 `open(..., 'r')` + `shutil.copyfileobj(f, data)` 本地拷贝并 `return`（`:321-331`）。

**B. 返回解包**：`data` falsy 时直接返回 `image_chunks` 生成器（`:338-339`）；否则逐 `chunk` 调 `data.write(chunk)`（`:341-342`）。上游 `image_utils.fetch` 以 `open(path, "wb")` 作为 `data` 写入（`cinder/image/image_utils.py:220-223`）。

**C. 错误翻译表**

| 下游异常 / 条件 | 本仓异常 | 行号 |
|---|---|---|
| Forbidden / Unauthorized / NotFound / BadRequest | 按 4.2 映射 | `cinder/image/glance.py:335-336`、`:578-600` |
| `IOError` 且 `errno == errno.ENOSPC` | `ImageTooBig(image_id, reason)` | `cinder/image/image_utils.py:224-233`、`cinder/exception.py:264-266` |
| 镜像格式或 qemu-img 信息异常 | `ImageUnacceptable` | `cinder/image/image_utils.py:269-280`、`:304-323` |

### 4.6 `create` → `images.create`（`cinder/image/glance.py:344-354`）

**A. 发往下游的组装字典表**

| 字典键路径 | 注入条件 | 值来源与转换逻辑 | 行号 |
|---|---|---|---|
| `properties.block_device_mapping` / `properties.mappings` | `properties` 中含该键时 | `_convert_to_string`：`jsonutils.dumps` 非字符串值 | `cinder/image/glance.py:450-451`、`:510-516`、`:534-535` |
| `status` / `updated_at` / `created_at` / `deleted_at` | 原 meta 含该键时**移除** | `_remove_read_only` 深拷贝后 `del` | `cinder/image/glance.py:569-575` |
| `properties.*` | **仅 v1** 保留在 `properties` 子字典 | v1 不展平 | `cinder/image/glance.py:456-460` |
| `properties` 展平后的任意自定义键 | **仅 `glance_api_version >= 2` 且 `properties` 非空** | `image_meta.update(properties)` 后 `del image_meta['properties']` | `cinder/image/glance.py:456-460` |
| `data` | 仅 `data` 为真值 | `sent_service_image_meta['data'] = data` | `cinder/image/glance.py:348-349` |

调用形态 `self._client.call(context, 'create', **sent_service_image_meta)`（`:351-352`）。

**B. 返回解包**：`recv_service_image_meta` 经 `_translate_from_glance` 转为本仓 dict（`:354`），解包规则同 4.1 的 B 表。

**C. 错误翻译表**：源码中 `create` 未包裹 `try/except`，`glanceclient` 原异常与 `call` 内的 `GlanceConnectionFailed` / `ImageLimitExceeded` 直接向上抛出（`:351-354`）。

### 4.7 `update` → `images.upload` + `images.update`（`cinder/image/glance.py:356-399`）

**A. 条件注入键表**

| 字典键路径 | 注入条件 | 值来源与转换逻辑 | 行号 |
|---|---|---|---|
| `props_to_update`（局部变量） | `glance_api_version > 1 and purge_props` | `image_meta.get('properties', {}).keys()`，翻译前保存 | `cinder/image/glance.py:363-364` |
| `purge_props` | **仅 v1** | 固定取入参 `purge_props` | `cinder/image/glance.py:368-369` |
| `id` | 入参含该键时**移除** | `image_meta.pop('id', None)`，id 不可编辑 | `cinder/image/glance.py:370-372` |
| `data`（v2 位置参数） | `glance_api_version > 1 and data` | `call(context, 'upload', image_id, data)` | `cinder/image/glance.py:375-377` |
| `remove_props` | v2 且 `purge_props` 且 `image_meta` 非空 | `list(set(cur_props) - set(props_to_update))`，`cur_props` 来自 `self.show(context, image_id)['properties'].keys()` | `cinder/image/glance.py:379-386` |
| `data`（v1 字典键） | v1 且 `data` | `image_meta['data'] = data` | `cinder/image/glance.py:391-393` |
| `properties.*` | `glance_api_version >= 2` 且 `properties` 非空 | `_translate_to_glance` 展平并删除 `properties` 键 | `cinder/image/glance.py:449-462` |

v2 分支：若有 `image_meta` 则 `call(context, 'update', image_id, **image_meta)`（`:387-388`），否则退化为 `call(context, 'get', image_id)`（`:389-390`）；v1 分支直接 `call(context, 'update', image_id, **image_meta)`（`:394-395`）。上游 `image_utils.upload_volume` 以空字典 `{}` + 文件对象调用（`cinder/image/image_utils.py:446`、`:450`、`:489`）。

**B. 返回解包**：`self._translate_from_glance(context, image_meta)`（`:398-399`）。

**C. 错误翻译表**：`except Exception` → `_reraise_translated_image_exception(image_id)`（`:396-397`），映射同 4.2；`self.show` 内部可再抛 `ImageNotFound`。

### 4.8 `delete` → `images.delete`（`cinder/image/glance.py:401-412`）

**A. 组装字典表**：无字典，位置参数 `image_id` 随 `call(context, 'delete', image_id)` 下发（`:409`）。

**B. 返回解包**：成功固定返回 `True`（`:412`）。

**C. 错误翻译表**：`glanceclient.exc.NotFound` → `ImageNotFound(image_id=image_id)`（`:410-411`）；连接类异常由 `call` 转 `GlanceConnectionFailed`（`cinder/image/glance.py:199-210`）。

### 4.9 `_translate_from_glance` 的 schema 请求（`cinder/image/glance.py:414-447`）

**A. 组装字典表**

| `call` 弹出键 | 注入条件 | 值 | 行号 |
|---|---|---|---|
| `controller` | `glance_api_version == 2 and self._image_schema is None` | `'schemas'` | `cinder/image/glance.py:423-428` |
| `version` | 同上 | `2` | `cinder/image/glance.py:428` |
| `schema_name` | 同上 | `'image'`，唯一透传给 `schemas.get` 的 kwargs | `cinder/image/glance.py:427` |

schema 在实例内缓存到 `self._image_schema`，后续调用不再请求（`cinder/image/glance.py:424-425`）。v1 不取 schema，改走 `_extract_attributes`（`:442-443`）。

**B. 返回解包键**

| 返回键路径 | 规则 | 行号 |
|---|---|---|
| `image.<base property>` | `self._image_schema.is_base_property(key) is True and key != 'schema'` 的属性经 `getattr` 提取 | `cinder/image/glance.py:431-434` |
| `image_meta['properties']` | `is_base_property(key) is False` 的属性全部归入自定义属性 | `cinder/image/glance.py:436-441` |
| `is_public` / `visibility` | v1 取 `is_public`，v2 取 `visibility` | `cinder/image/glance.py:549-552` |
| `deleted_at` / `checksum` | `deleted` 为假时 `deleted_at=None`；`status != 'active'` 时 `checksum=None` | `cinder/image/glance.py:557-560` |

**C. 错误翻译表**：schema 请求异常同样由 `call` 的 `GlanceConnectionFailed` / `ImageLimitExceeded` 透出；`_translate_from_glance` 自身无额外捕获（`:414-447`）。

### 4.10 全局重试字典语义与错误翻译总表

`GlanceClientWrapper.call` 的重试与翻译规则（`cinder/image/glance.py:179-217`）：

| 语义项 | 精确规则 | 行号 |
|---|---|---|
| `retry_excs` | `(ServiceUnavailable, InvalidEndpoint, CommunicationError)` | `cinder/image/glance.py:187-189` |
| `num_attempts` | `1 + CONF.glance_num_retries`，默认 `0` → 仅 1 次 | `cinder/image/glance.py:190`、`cinder/common/config.py:62-65` |
| 每次尝试客户端 | `self.client or self._create_onetime_client(context, version)`，静态客户端固定 netloc，轮换客户端每次 `next()` | `cinder/image/glance.py:193-194`、`:170-177` |
| 重试间隔 | 非末次 `time.sleep(1)`，末次 `LOG.exception` 后抛 `GlanceConnectionFailed(reason=e)` | `cinder/image/glance.py:199-215`、`cinder/exception.py:158-159` |
| 限流拦截 | `glanceclient.exc.HTTPOverLimit` → `ImageLimitExceeded(e)` | `cinder/image/glance.py:216-217`、`cinder/exception.py:664-665` |

| 翻译函数 | 下游异常 | 本仓异常 | 行号 |
|---|---|---|---|
| `_translate_image_exception`（带 image_id） | `Forbidden` / `Unauthorized` | `ImageNotAuthorized` | `cinder/image/glance.py:592-595`、`cinder/exception.py:179-180` |
| `_translate_image_exception` | `NotFound` | `ImageNotFound` | `cinder/image/glance.py:596-597`、`cinder/exception.py:445-446` |
| `_translate_image_exception` | `BadRequest` | `Invalid` | `cinder/image/glance.py:598-599`、`cinder/exception.py:187-189` |
| `_translate_plain_exception`（无 image_id） | `Forbidden` / `Unauthorized` | `NotAuthorized` | `cinder/image/glance.py:603-606`、`cinder/exception.py:166-168` |
| `_translate_plain_exception` | `NotFound` | `NotFound` | `cinder/image/glance.py:607-608`、`cinder/exception.py:326` |
| `_translate_plain_exception` | `BadRequest` | `Invalid` | `cinder/image/glance.py:609-610` |
| `_reraise_translated_exception` / `_reraise_translated_image_exception` | 任意 | `six.reraise` 保留 traceback | `cinder/image/glance.py:578-589` |
| `get_api_servers` | catalog info 格式非法 | `InvalidConfigurationValue` | `cinder/image/glance.py:122-126`、`cinder/exception.py:247-249` |
| `get_remote_image_service` | href 解析 `ValueError` | `InvalidImageRef` | `cinder/image/glance.py:632-638`、`cinder/exception.py:441-442` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增或修改客户端连接字典键**：改 `cinder/image/glance.py:85-104` 的 `params` 注入 → 同步核对 `cinder/common/config.py:51-84` 的配置项默认值 → 更新 `get_api_servers` 的端点解析（`cinder/image/glance.py:107-144`）→ 补 `cinder/tests/unit/image/test_glance.py` 的客户端构造断言；执行 `python -m testtools.run cinder.tests.unit.image.test_glance`。
- **改动 `detail` 查询字典**：`_extract_query_params` 白名单（`cinder/image/glance.py:243-259`）与调用方 `cinder/api/v2/volumes.py:154-155` 的 `filters` 必须同时调整；v1 的 `filters.is_public='none'` 不能删除，否则私有镜像默认不可见。
- **改动返回解包结构**：`_translate_from_glance` 的 base/自定义属性拆分（`cinder/image/glance.py:431-441`）牵动 `cinder/image/image_utils.py:289`、`:347` 的 `image_meta['disk_format']`、`image_meta['size']` 消费；`block_device_mapping` / `mappings` 的 JSON 字符串化与反解包（`cinder/image/glance.py:504-535`）必须成对修改。
- **改动异常翻译**：`_translate_image_exception` 与 `_translate_plain_exception`（`cinder/image/glance.py:592-611`）分别服务带 id 与不带 id 路径，修改其一必须核对 `cinder/exception.py:158-180`、`:445-446`、`:664-665` 的 `message` 模板，并复核 API 层 fault 映射。
- **隐式陷阱**：`create` 无异常翻译包裹（`cinder/image/glance.py:344-354`），`add_location` / `get_location` 强制 `version=2`（`:288`、`:309`），`update` 在 v2 下将 `upload` 与 `update` 拆成两次调用且 `purge_props` 会二次调用 `show`（`:375-390`）；`download` 的 `file://` 直读分支依赖 `allowed_direct_url_schemes` 白名单（`:318`、`:42-47`），修改 scheme 列表需同步验证本地拷贝与 `image_utils.fetch` 的 ENOSPC 兜底（`cinder/image/image_utils.py:224-233`）。
