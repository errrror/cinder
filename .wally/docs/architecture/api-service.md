---
kind: component
scope: api-service
status: draft
origin: generated
source_paths:
  - cinder/api/v3/router.py
  - cinder/api/v3/volumes.py
  - cinder/api/v3/attachments.py
  - cinder/api/middleware/auth.py
  - cinder/api/middleware/fault.py
  - cinder/api/openstack/wsgi.py
  - cinder/wsgi/wsgi.py
  - cinder/service.py
  - etc/cinder/api-paste.ini
symbols:
  - APIRouter._setup_routes
  - VolumeController
  - VolumeController.revert
  - AttachmentsController
  - AttachmentsController.complete
  - pipeline_factory
  - CinderKeystoneContext
  - NoAuthMiddleware
  - FaultWrapper
  - Resource.__call__
  - Resource._process_stack
  - ResourceExceptionHandler
  - ControllerMetaclass
  - initialize_application
  - WSGIService
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [contracts/api-reference.md, integrations/index.md]
---

# api-service（Cinder OpenStack Volume API 接入组件）

基于 eventlet 与 oslo.service 的 WSGI 接入层：`etc/cinder/api-paste.ini:5` (`composite:osapi_volume`) 通过 `cinder.api.root_app_factory` 挂载 `/`、`/v1`、`/v2`、`/v3` 四段前缀，v3 由 `cinder/api/v3/router.py:46` (`APIRouter`) 展开为 20 组资源。paste 洋葱链承担 request_id、限流、认证与上下文注入、异常到 fault 的映射；`cinder/service.py:533` (`WSGIService`) 按 `osapi_volume_workers` 以多进程 fork 承载全部请求，业务执行经 `cinder.volume.api` 同步发起 oslo.messaging RPC，长任务以 HTTP 202 语义返回。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

两种入口共用同一 paste 装配：`cinder/wsgi/wsgi.py:38` (`initialize_application`) 供 `cinder-wsgi` 脚本调用，`cinder/cmd/api.py:60` (`main`) 由 `process_launcher` 直接构造 `WSGIService`；二者最终都落到 `wsgi.Loader.load_app(name='osapi_volume')`（`cinder/wsgi/wsgi.py:46`）。

```text
HTTP 请求（Header: OpenStack-API-Version: volume 3.x）
  ├─ [0. 装配] cinder/wsgi/wsgi.py:38 initialize_application() → Loader.load_app('osapi_volume')
  │    └─ etc/cinder/api-paste.ini:5 composite osapi_volume → root_app_factory 分发 /、/v1、/v2、/v3
  ├─ [1. pipeline 选择] cinder/api/middleware/auth.py:49 pipeline_factory()
  │    ├─ noauth: cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler → noauth → apiv3
  │    ├─ keystone: cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler → authtoken → keystonecontext → apiv3
  │    └─ keystone_nolimit: cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler → authtoken → keystonecontext → apiv3
  │         （auth.py:52-54：CONF.api_rate_limit=False 时回退到 auth_strategy + '_nolimit'）
  ├─ [2. 认证/上下文注入] cinder/api/middleware/auth.py:80 CinderKeystoneContext.__call__()
  │    ├─ auth.py:84-107 解析 X_TENANT_NAME / X_SERVICE_CATALOG / X-Forwarded-For → RequestContext.from_environ()
  │    ├─ auth.py:109-111 user_id 为空 → HTTPUnauthorized(401)
  │    └─ auth.py:121 NoAuthMiddleware.__call__()（noauth 分支）：伪造 token，构造 is_admin=True 上下文
  ├─ [3. 路由匹配] cinder/api/v3/router.py:50 APIRouter._setup_routes() → ProjectMapper + RoutesMiddleware
  ├─ [4. 版本协商] cinder/api/openstack/wsgi.py:814 Resource.__call__() → wsgi.py:281 set_api_version_request()
  │    ├─ wsgi.py:304-308 'latest' 映射 max_api_version()
  │    └─ wsgi.py:826-831 非法版本串 → Fault(400)；越出全局版本区间 → Fault(406)
  ├─ [5. 校验与归属] cinder/api/openstack/wsgi.py:848 Resource._process_stack()
  │    ├─ wsgi.py:892-896 URL 中 project_id ≠ context.project_id → Fault(400) Malformed request url
  │    ├─ wsgi.py:1254 assert_valid_body() / wsgi.py:1267 validate_name_and_description() → 400
  │    ├─ cinder/api/v3/volumes.py:39 check_policy() → cinder/policy.py:48 enforce() → 403
  │    └─ cinder/api/v3/attachments.py:92 get_all_by_project() 租户过滤；admin 且带 all_tenants 时走 :88 get_all()
  ├─ [6. 执行分派] cinder/api/openstack/wsgi.py:996 Resource.dispatch()
  │    ├─ wsgi.py:1138 Controller.__getattribute__() → version_select() 按 api_version_request 选版本
  │    ├─ wsgi.py:963 get_method() → action_peek_json()（wsgi.py:566）识别 @wsgi.action 键
  │    ├─ 同步直出：cinder/api/v3/volumes.py:196 create() → self.volume_api.create()
  │    └─ 异步语义：volumes.py:165 revert、attachments.py:98 create、attachments.py:270 complete 均 @wsgi.response(202)
  └─ [7. 错误映射] cinder/api/openstack/wsgi.py:595 ResourceExceptionHandler.__exit__()
       ├─ NotAuthorized → Fault(403)；Invalid/NotFound → ConvertedException；TypeError → Fault(400)
       ├─ wsgi.py:1320 Fault.__call__() 按 _fault_names 生成 badRequest / itemNotFound 等错误体
       └─ cinder/api/middleware/fault.py:46 FaultWrapper._error() 兜底：status_to_type(code)、safe 才回显 explanation、未知状态 500
```

`@wsgi.action` 的完整集合：v3 自有 `volumes.py:167` (`revert`)、`attachments.py:272` (`os-complete`)、`cinder/api/v3/groups.py:72` (`reset_status`)、`:113` (`delete`)、`:247` (`create-from-src`)、`:377` (`enable_replication`)、`:401` (`disable_replication`)、`:425` (`failover_replication`)、`:461` (`list_replication_targets`)、`cinder/api/v3/group_snapshots.py:187` (`reset_status`)；注册由 `cinder/api/openstack/wsgi.py:1052` (`ControllerMetaclass`) 汇总 `wsgi_action` 后经 `wsgi.py:667` (`register_actions`) 注入 `Resource.wsgi_actions`。

## 2. 路由分组与并发执行模型表

> 逐端点入参/出参字段字典见 [`contracts/api-reference.md`](../contracts/api-reference.md)，跨模块执行依赖见 [`integrations/index.md`](../integrations/index.md)。端点数按 `mapper.resource` 默认 index/create/show/update/delete 五个动作，加 `collection`、`member` 与显式 `connect` 扩展计。

| 路由组前缀 | 端点数 | 鉴权依赖 | 并发/IO 模型（直出 / 卸载 / 202 队列） | 关联读缓存失效动作 | 下游模块 |
|---|---|---|---|---|---|
| `/` | 1 | keystone 上下文 | 直出 `versions.create_resource()` | 无 | `cinder.api.versions` |
| `/{project_id}/volumes` | 8 | policy `volume:*` + project_id 比对 | eventlet greenlet 同步；create/delete 跨 RPC，delete 返 202 | `req.cache_db_volumes()`（volumes.py:135，wsgi.py:179） | `cinder.volume.api`、`cinder.group.api` |
| `/{project_id}/messages` | 6 | 上下文租户过滤 | DB 只读直出 | 无 | `cinder.db.api` |
| `/{project_id}/clusters` | 6 | 管理员策略 | DB 只读直出 | 无 | `cinder.db.api` |
| `/{project_id}/types` | 6 | policy `volume:type:*` | DB 只读 + member action | `cache_db_volume_types()`（wsgi.py:197） | `cinder.objects.VolumeType` |
| `/{project_id}/group_types` | 6 | policy + 归属 | DB 只读 + action | 无 | `cinder.group.api` |
| `/{project_id}/group_types/{id}/group_specs` | 5 | 继承父资源策略 | DB 读写直出 | 无 | `cinder.group.api` |
| `/{project_id}/groups` | 8 | policy + 归属 | 7 个 `@wsgi.action` 经 RPC 到 volume manager | 无 | `cinder.group.api` |
| `/{project_id}/group_snapshots` | 7 | policy + 归属 | `@wsgi.action` 经 RPC | 无 | `cinder.group.api` |
| `/{project_id}/snapshots` | 7 | policy `volume:snapshot:*` | RPC 到 cinder-volume | `cache_db_snapshots()`（wsgi.py:209） | `cinder.volume.api` |
| `/{project_id}/limits` | 5 | 上下文租户 | 同步计算配额 | 无 | `cinder.quota` |
| `/{project_id}/snapshots/{id}/metadata` | 6 | 父资源归属 | DB 写 + `update_all` PUT | 无 | `cinder.db.api` |
| `/{project_id}/volumes/{id}/metadata` | 6 | 父资源归属 | DB 写 + `update_all` PUT | 无 | `cinder.db.api` |
| `/{project_id}/consistencygroups` | 7 | policy + 归属 | `@wsgi.action` 经 RPC | 无 | `cinder.group.api` |
| `/{project_id}/manageable_volumes` | 6 | 管理员策略 | 后端可管理卷发现（RPC 转发驱动） | 无 | `cinder.volume.api` |
| `/{project_id}/manageable_snapshots` | 6 | 管理员策略 | 后端可管理快照发现（RPC 转发驱动） | 无 | `cinder.volume.api` |
| `/{project_id}/backups` | 6 | policy `backup:*` | RPC 到 cinder-backup | `cache_db_backups()`（wsgi.py:221） | `cinder.backup.rpcapi` |
| `/{project_id}/attachments` | 8 | `get_all_by_project()` 租户过滤 / admin `all_tenants` | 同步 DB + RPC；create、complete 返 202 | 无 | `cinder.volume.api.attachment_create` / `attachment_update` / `attachment_delete` |
| `/{project_id}/workers` | 6 | 管理员策略 | `cleanup` POST 清理失效 worker | 无 | `cinder.db.api` |
| `/{project_id}/resource_filters` | 5 | 管理员策略 | DB 只读 | 无 | `cinder.db.api` |

并发执行模型要点：`cinder/cmd/api.py:21` (`eventlet.monkey_patch`) 与 `:55` (`utils.monkey_patch`) 把阻塞 IO 绿色化，`cinder/service.py:551-559` 由 `osapi_volume_workers` 或 `processutils.get_worker_count()` 决定 worker 数，`cinder/cmd/api.py:62` 以 `launcher.launch_service(server, workers=server.workers)` fork 进程；greenlet 内 RPC/DB 由 oslo 库协作式让出，无 `asyncio.to_thread` 卸载路径。读缓存为请求级字典（wsgi.py:73 `_resource_cache`），生命周期仅限单请求，故无跨请求失效动作；`cinder/service.py:629-630` (`process_launcher`) 使用 `restart_method='mutate'` 回收 worker。

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `etc/cinder/api-paste.ini` | `composite:osapi_volume` (`:5-10`), `composite:openstack_volume_api_v1/v2/v3` (`:12-28`), `filter:keystonecontext` (`:71-72`), `filter:authtoken` (`:74-75`), `app:apiv3` (`:58-59`) | 声明三种 pipeline 与 cors/http_proxy_to_wsgi/request_id/faultwrap/sizelimit/osprofiler 过滤链；绑定 v3 app factory |
| `cinder/wsgi/wsgi.py` | `initialize_application` (`:38-46`) | 注册对象与全局配置、初始化 RPC，load_app('osapi_volume') |
| `cinder/service.py` | `WSGIService` (`:533`), `__init__` (`:536-567`), `start` (`:590-602`), `process_launcher` (`:629-630`), `serve` (`:639-644`), `wait` (`:647-664`) | 装载 paste app、计算 worker 数、构造 oslo WSGI Server；wait 屏蔽 password/key 配置日志 |
| `cinder/api/middleware/auth.py` | `pipeline_factory` (`:49-61`), `CinderKeystoneContext.__call__` (`:80-114`), `NoAuthMiddleware.__call__` (`:121-148`), `InjectContext` (`:64-74`) | 按 auth_strategy 与 api_rate_limit 选 pipeline；从 keystone 头构造 cinder.context；noauth  admin 上下文 |
| `cinder/api/middleware/fault.py` | `FaultWrapper` (`:33`), `status_to_type` (`:38-44`), `_error` (`:46-75`), `__call__` (`:77-82`) | 最外层异常兜底：状态码映射、safe 标记控制 explanation 回显 |
| `cinder/api/v3/router.py` | `APIRouter` (`:46`), `_setup_routes` (`:50-194`) | 注册 20 组资源、父资源嵌套路由、action 与 metadata update_all 显式路由 |
| `cinder/api/v3/volumes.py` | `check_policy` (`:39-47`), `VolumeController` (`:50`), `delete` (`:59-86`), `_get_volumes` (`:101-141`), `summary` (`:143-163`), `revert` (`:165-194`), `create` (`:196-327`), `create_resource` (`:330-331`) | 卷 CRUD、summary 聚合、revert action；微版本过滤与 group_id 兼容；force_delete 策略校验 |
| `cinder/api/v3/attachments.py` | `AttachmentsController` (`:33`), `allowed_filters` (`:38`), `_items` (`:71-95`), `create` (`:97-193`), `update` (`:195-253`), `delete` (`:255-268`), `complete` (`:270-284`), `create_resource` (`:287-289`) | 挂载点预留/初始化/删除/完成；租户隔离与管理员 all_tenants 分支；异常收敛为 500 |
| `cinder/api/openstack/wsgi.py` | `Request` (`:68`), `set_api_version_request` (`:281-327`), `Resource` (`:623`), `__call__` (`:814-846`), `_process_stack` (`:848-961`), `get_method` (`:963-994`), `dispatch` (`:996-1005`), `ResourceExceptionHandler` (`:584`), `__exit__` (`:595-620`), `ControllerMetaclass` (`:1052`), `api_version` (`:1187-1235`), `Fault` (`:1320`), `OverLimitFault` (`:1390`) | 版本协商、(反)序列化、扩展前后处理、action 解析、异常到标准 fault、微版本方法表 |

## 4. 上下游调用关系

- **上游调用方**：外部 HTTP 客户端（`cinderclient`、Nova 的卷启动/挂载流程）通过 `OpenStack-API-Version: volume 3.x` 请求头进入；入口为 `cinder/cmd/api.py:47` (`main`) 或 `cinder-wsgi` 脚本；整体定位见 [`INDEX.md`](../INDEX.md) 与 [`overview/system-architecture.md`](../overview/system-architecture.md)。
- **下游被调模块**：仓内 `cinder.volume.api`、`cinder.group.api`、`cinder.objects`、`cinder.policy`、`cinder.db.api` 与 oslo.messaging RPC（scheduler/volume/backup）；外部 Glance/Nova/KeyManager 等封装详见 [`integrations/index.md`](../integrations/index.md)，字段契约见 [`contracts/api-reference.md`](../contracts/api-reference.md)。

```mermaid
graph LR
  C["HTTP 客户端"] --> P["paste composite osapi_volume"]
  P --> F["pipeline_factory 三种 pipeline"]
  F --> R["APIRouter._setup_routes 20 组资源"]
  R --> S["Resource._process_stack 分派"]
  S --> K["VolumeController / AttachmentsController"]
  K --> POL["cinder.policy.enforce 归属校验"]
  K --> V["cinder.volume.api.API"]
  V --> RPC["oslo.messaging RPC"]
  RPC --> SCH["cinder-scheduler"]
  RPC --> VOL["cinder-volume"]
  S --> E["Fault / FaultWrapper 错误映射"]
  V --> EXT["Glance / Nova / KeyManager"]
```

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. 定义请求/响应 Schema：`cinder/api/v3/volumes.py:196` (`create`) 与 `cinder/api/v3/attachments.py:97` (`create`) 增删字段时，同步 `cinder/api/openstack/wsgi.py:1254` (`assert_valid_body`) 与 `:1267` (`validate_name_and_description`) 的校验分支，并更新 `../contracts/api-reference.md`。
2. 设定微版本门槛：`cinder/api/openstack/wsgi.py:1187` (`Controller.api_version`) 绑定最小/最大版本，`cinder/api/openstack/wsgi.py:281` (`set_api_version_request`) 解析请求头，响应头在 `:954-959` 写入；新动作须在 `cinder/api/v3/volumes.py:36` 或 `cinder/api/v3/attachments.py:29-30` 新增版本常量。
3. 注册路由并绑定鉴权：`cinder/api/v3/router.py:50` (`_setup_routes`) 增加 `self.resources[...]` 与 `mapper.resource`；`@wsgi.action` 由 `cinder/api/openstack/wsgi.py:1052` (`ControllerMetaclass`) 汇总、`:667` (`register_actions`) 注入。阻塞 IO 不得新建线程池，沿用 eventlet greenlet 与 RPC 协作让出。
4. 补齐归属校验：策略目标沿用 `cinder/api/v3/volumes.py:39` (`check_policy`) 与 `cinder/policy.py:48` (`enforce`)；列表类接口按 `cinder/api/v3/attachments.py:92` (`get_all_by_project`) 做租户过滤，并保留 `cinder/api/openstack/wsgi.py:892-896` 的 URL project_id 一致性检查。
5. 同步异常映射：新增业务异常须带可识别的 `code`、`msg`、`safe` 字段，才能经 `cinder/api/openstack/wsgi.py:595` (`ResourceExceptionHandler.__exit__`) 与 `:1320` (`Fault`) 转成标准 fault，并由 `cinder/api/middleware/fault.py:46` (`FaultWrapper._error`) 兜底。
6. 处理执行语义与 worker：需异步的端点加 `@wsgi.response(202)`（`cinder/api/openstack/wsgi.py:415`）；调整并发能力时改 `cinder/service.py:551` (`WSGIService.workers`) 与 `cinder/cmd/api.py:62`，并确认 `cinder/service.py:629` (`process_launcher`) 的 mutate 重启策略。
7. 校验请求级缓存：若新控制器复用 `cinder/api/openstack/wsgi.py:179` (`cache_db_volumes`) 一类方法，确认 `:73` (`_resource_cache`) 的键与 `volumes.py:135` 写入一致；跨请求数据一律重新查询，不依赖该缓存。
8. 补回归单测并精确验证：卷与挂载点分别跑 `python -m pytest cinder/tests/unit/api/v3/test_volumes.py cinder/tests/unit/api/v3/test_attachments.py`；分发与错误映射跑 `cinder/tests/unit/api/openstack/test_wsgi.py`、`cinder/tests/unit/api/middleware/test_faults.py`、`cinder/tests/unit/api/middleware/test_auth.py`。

隐式陷阱：`noauth` pipeline 构造的上下文恒为 `is_admin=True`，在此分支做的归属断言在 keystone 分支才真正生效；`keystone_nolimit` 与 `keystone` 中间件序列相同，差异仅在 `cinder/api/middleware/auth.py:52-54` 的限流回退选择；`FaultWrapper._error` 对未标记 `safe` 的异常清空 `explanation`，新增异常若忘记设置 `safe` 会在响应中丢失排查信息；`cinder/api/v3/volumes.py:283-284` 对 `group` 与 `consistencygroup` 共用同一 kwargs 键，新增组相关入参时须避免覆盖。
