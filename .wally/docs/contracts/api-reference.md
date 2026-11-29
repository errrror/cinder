---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [cinder/api/v3/router.py, cinder/api/v3/volumes.py, cinder/api/v3/attachments.py, cinder/api/v3/snapshots.py, cinder/api/v3/backups.py, cinder/api/v3/groups.py, cinder/api/v3/group_snapshots.py, cinder/api/v2/router.py, cinder/api/v2/volumes.py, cinder/api/v2/snapshots.py, cinder/api/v1/router.py, cinder/api/v2/views/volumes.py, cinder/api/v3/views/volumes.py, cinder/api/openstack/wsgi.py, cinder/api/middleware/auth.py, etc/cinder/api-paste.ini, cinder/api/contrib/volume_actions.py, cinder/api/contrib/admin_actions.py]
symbols: [APIRouter._setup_routes, Resource.get_method, ControllerMetaclass.__new__, VolumeController.create, VolumeController.revert, AttachmentsController.create, SnapshotsController._items, GroupsController.reset_status, ViewBuilder.detail]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（Inbound API Reference）

本仓入向接口为 OpenStack Cinder 的 WSGI REST API，统一由 `etc/cinder/api-paste.ini:5-10` (`composite:osapi_volume`) 按 `/`、`/v1`、`/v2`、`/v3` 前缀分流，三个版本应用工厂分别为 `etc/cinder/api-paste.ini:52-59` (`apiv1`/`apiv2`/`apiv3`)。路由由 `cinder/api/v3/router.py:46` (`APIRouter`) 和 `cinder/api/v2/router.py:33` (`APIRouter`) 的 `_setup_routes` 注册；`/v1` 兼容入口见 `cinder/api/v1/router.py:33` (`APIRouter`)。`cinder/api/v3/volumes.py:50` (`VolumeController`) 继承 `cinder/api/v2/volumes.py:43` (`VolumeController`)，所以 v3 卷的 CRUD 与扩展动作分散在 v2 基类与 `cinder/api/contrib/` 中。

> **拆分导航**：本页保留全量路由总表与核心端点（volume / attachment / snapshot）精确契约。contrib 扩展端点、管理端点及备份/组/集群/消息等端点逐参契约见拆分页 [`contracts/api/extensions-and-admin.md`](api/extensions-and-admin.md)。错误码映射见 [`contracts/error-codes.md`](error-codes.md)，调用链落点见 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点 |
|---|---|---|
| 统一前缀与版本分流 | `/` → 版本清单；`/v3` 为 microversion 主入口；`/v2`、`/v1` 为 legacy 兼容入口 | `etc/cinder/api-paste.ini:5-10` |
| 中间件链 | `cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler → authtoken → keystonecontext → apivN`；按 `auth_strategy` 选择 `noauth`/`keystone`/`keystone_nolimit` | `etc/cinder/api-paste.ini:12-28`、`cinder/api/middleware/auth.py:49-61` (`pipeline_factory`) |
| 鉴权凭据 | keystone 模式由 `authtoken` 校验 `X-Auth-Token`，`CinderKeystoneContext` 读 `X_TENANT_NAME`、`X_SERVICE_CATALOG`、`X-Forwarded-For` 构造 `RequestContext`；`user_id` 为空即 `HTTPUnauthorized` | `cinder/api/middleware/auth.py:77-114` (`CinderKeystoneContext.__call__`) |
| 免鉴权模式 | `NoAuthMiddleware` 接受 `X-Auth-User`/`X-Auth-Project-Id`，缺 token 时返回 204 并下发 `X-Auth-Token`；构造 `is_admin=True` 上下文 | `cinder/api/middleware/auth.py:117-148` (`NoAuthMiddleware.__call__`) |
| microversion 协商 | 仅 `/v3` 识别 `OpenStack-API-Version: volume <ver>`；`latest` 映射最大版本，越界抛 `InvalidGlobalAPIVersion`；`/v1`、`/v2` 分别固定为 legacy 1.0/2.0 | `cinder/api/openstack/wsgi.py:281-327` (`Request.set_api_version_request`) |
| 动作分发 | `POST /{resource}/{id}/action` 由 body 首个 key 决定动作名；`Resource.get_method` 在 `wsgi_actions` 中查表；`ControllerMetaclass` 由 `@wsgi.action` 装饰器自动汇总该字典 | `cinder/api/openstack/wsgi.py:963-994` (`Resource.get_method`)、`cinder/api/openstack/wsgi.py:1052-1107` (`ControllerMetaclass.__new__`) |
| 响应包络（单资源） | `{"volume": {...}}`，详情字段含 `id`/`status`/`size`/`availability_zone`/`attachments`/`name`/`description`/`volume_type`/`metadata`/`links`/`bootable`/`encrypted`/`multiattach` 等 | `cinder/api/v2/views/volumes.py:68-109` (`ViewBuilder.detail`) |
| 响应包络（集合） | `{"volumes": [...], "volumes_links": [...]}`；列表项复用单资源包络；v3 追加 `group_id`，admin 且 ≥3.21 追加 `provider_id` | `cinder/api/v2/views/volumes.py:147-169` (`ViewBuilder._list_view`)、`cinder/api/v3/views/volumes.py:39-54` (`ViewBuilder.detail`) |
| 摘要包络 | `{"volume-summary": {"total_count": int, "total_size": int, "metadata": ...}}`；`metadata` 仅在 ≥3.36 出现 | `cinder/api/v3/views/volumes.py:22-37` (`ViewBuilder.quick_summary`) |
| 状态码语义 | 200 读/更新；202 异步创建、删除、动作；204 消息删除；400 参数非法；403 越权；404 不存在或 microversion 未命中；409 状态冲突 | `cinder/api/openstack/wsgi.py:996-1005` (`Resource.dispatch`)、`cinder/api/v3/messages.py:79-89` (`MessagesController.delete`) |

## 2. 全量入向接口路由总表（Master Inbound Inventory）

### 2.1 v3 全部 19 组资源路由

下表逐组列出 `cinder/api/v3/router.py:50-194` (`APIRouter._setup_routes`) 注册的 19 组资源与根版本端点，`mapper.resource` 的标准成员/集合动作（index/detail/show/create/update/delete）与显式 `mapper.connect` 均已展开。

| 分组 | 方法 / 精确路径 | Handler（`path:line` (`Symbol`)） | 执行模式 | 下游落点 |
|---|---|---|---|---|
| versions | `GET /v3/` | `cinder/api/v3/router.py:51-54` (`versions.create_resource`) | 200 | 版本清单 |
| volumes | `GET /v3/{project_id}/volumes` | `cinder/api/v3/volumes.py:101` (`VolumeController._get_volumes`) | 200 | `volume_api.get_all` |
| volumes | `GET /v3/{project_id}/volumes/detail` | `cinder/api/v3/volumes.py:137-141` (`_get_volumes` detail 分支) | 200 | `volume_api.get_all` |
| volumes | `GET /v3/{project_id}/volumes/summary` | `cinder/api/v3/volumes.py:143-163` (`VolumeController.summary`) | 200 | `volume_api.get_volume_summary` |
| volumes | `POST /v3/{project_id}/volumes` | `cinder/api/v3/volumes.py:196-327` (`VolumeController.create`) | 202 | `volume_api.create` |
| volumes | `GET /v3/{project_id}/volumes/{id}` | `cinder/api/v2/volumes.py:54-64` (`VolumeController.show`) | 200 | `volume_api.get` |
| volumes | `PUT /v3/{project_id}/volumes/{id}` | `cinder/api/v2/volumes.py:280-334` (`VolumeController.update`) | 200 | `volume_api.update` |
| volumes | `DELETE /v3/{project_id}/volumes/{id}` | `cinder/api/v3/volumes.py:59-86` (`VolumeController.delete`) | 202 | `volume_api.delete` |
| volumes | `POST /v3/{project_id}/volumes/{id}/action` | `cinder/api/v3/router.py:58-62`、`cinder/api/openstack/wsgi.py:984-994` | 见 2.2 | `wsgi_actions` 查表 |
| messages | `GET /v3/{project_id}/messages`、`GET /messages/detail` | `cinder/api/v3/router.py:64-67`、`cinder/api/v3/messages.py:91` (`MessagesController.index`) | 200 | `message_api.get_all` |
| messages | `GET /v3/{project_id}/messages/{id}` | `cinder/api/v3/messages.py:66-76` (`MessagesController.show`) | 200 | `message_api.get` |
| messages | `DELETE /v3/{project_id}/messages/{id}` | `cinder/api/v3/messages.py:79-89` (`MessagesController.delete`) | 204 | `message_api.delete` |
| clusters | `GET /v3/{project_id}/clusters`、`/clusters/detail` | `cinder/api/v3/clusters.py:49-62` (`ClusterController.index`/`detail`) | 200 | `service_api.get_all` |
| clusters | `GET /v3/{project_id}/clusters/{id}` | `cinder/api/v3/clusters.py:37-46` (`ClusterController.show`) | 200 | `service_api.get` |
| clusters | `PUT /v3/{project_id}/clusters/{id}` | `cinder/api/v3/clusters.py:93-130` (`ClusterController.update`) | 200 | `service_api.update` |
| types | `GET /v3/{project_id}/types`、`GET /types/{id}` | `cinder/api/v2/types.py:35-57` (`VolumeTypesController.index`/`show`) | 200 | `volume_type_api` |
| types | `POST /v3/{project_id}/types/{id}/action` | `cinder/api/v3/router.py:74-77` | 见 2.2 | `wsgi_actions` 查表 |
| group_types | `GET/POST /v3/{project_id}/group_types` | `cinder/api/v3/group_types.py:190-215` (`GroupTypesController.index`)、`:60-104` (`create`) | 200/202 | `group_types.create` |
| group_types | `GET/PUT/DELETE /v3/{project_id}/group_types/{id}` | `cinder/api/v3/group_types.py:197-215`、`107-165`、`167-188` | 200/202 | `group_types` API |
| group_specs | `GET/POST /v3/{project_id}/group_types/{group_type_id}/group_specs` | `cinder/api/v3/group_specs.py:55-62`、`64-82` (`GroupTypeSpecsController`) | 200/202 | `group_specs` API |
| group_specs | `GET/PUT/DELETE /v3/{project_id}/group_types/{group_type_id}/group_specs/{id}` | `cinder/api/v3/group_specs.py:112-145` (`show`/`update`/`delete`) | 200 | `group_specs` API |
| groups | `GET/POST /v3/{project_id}/groups`、`GET /groups/detail` | `cinder/api/v3/groups.py:153-161` (`index`/`detail`)、`200-244` (`create`) | 200/202 | `group_api.create` |
| groups | `GET/PUT /v3/{project_id}/groups/{id}` | `cinder/api/v3/groups.py:56-69` (`show`)、`311-374` (`update`) | 200/202 | `group_api.update` |
| groups | `POST /v3/{project_id}/groups/{id}/action`、`POST /groups/action` | `cinder/api/v3/router.py:90-104` | 见 2.2 | `wsgi_actions` 查表 |
| group_snapshots | `GET/POST /v3/{project_id}/group_snapshots`、`GET /group_snapshots/detail` | `cinder/api/v3/group_snapshots.py:96-104`、`148-184` (`create`) | 200/202 | `group_api.create_group_snapshot` |
| group_snapshots | `GET/DELETE /v3/{project_id}/group_snapshots/{id}` | `cinder/api/v3/group_snapshots.py:55-94` (`show`/`delete`) | 200/202 | `group_api.delete_group_snapshot` |
| group_snapshots | `POST /v3/{project_id}/group_snapshots/{id}/action` | `cinder/api/v3/router.py:111-115` | 见 2.2 | `wsgi_actions` 查表 |
| snapshots | `GET/POST /v3/{project_id}/snapshots`、`GET /snapshots/detail` | `cinder/api/v3/snapshots.py:70-108` (`SnapshotsController._items`)、`cinder/api/v2/snapshots.py:112-161` (`create`) | 200/202 | `volume_api.create_snapshot` |
| snapshots | `GET/PUT/DELETE /v3/{project_id}/snapshots/{id}` | `cinder/api/v2/snapshots.py:48-68` (`show`/`delete`)、`163-211` (`update`) | 200/202 | `volume_api.update_snapshot` |
| snapshots | `POST /v3/{project_id}/snapshots/{id}/action` | `cinder/api/v3/router.py:116-120` | 见 2.2 | `wsgi_actions` 查表 |
| limits | `GET /v3/{project_id}/limits` | `cinder/api/v3/limits.py:27` (`LimitsController.index`) | 200 | `quota` API |
| snapshot_metadata | `GET/POST/PUT /v3/{project_id}/snapshots/{snapshot_id}/metadata` | `cinder/api/v2/snapshot_metadata.py:42-57`、`79-89` (`update_all`) | 200/202 | `volume_api.update_snapshot_metadata` |
| snapshot_metadata | `GET/PUT/DELETE /v3/{project_id}/snapshots/{snapshot_id}/metadata/{id}` | `cinder/api/v2/snapshot_metadata.py:59-77`、`111-131` | 200 | `volume_api` metadata API |
| volume_metadata | `GET/POST/PUT /v3/{project_id}/volumes/{volume_id}/metadata` | `cinder/api/v3/volume_metadata.py:46-58`、`70-88` (`update_all`) | 200/202 | `volume_api.update_volume_metadata` |
| volume_metadata | `GET/PUT/DELETE /v3/{project_id}/volumes/{volume_id}/metadata/{id}` | `cinder/api/v2/volume_metadata.py:59-77`、`113-133` | 200 | `volume_api` metadata API |
| consistencygroups | `GET/POST /v3/{project_id}/consistencygroups`、`GET /consistencygroups/detail` | `cinder/api/contrib/consistencygroups.py:87-93`、`130-174` (`create`) | 200/202 | `group_api` CG 兼容路径 |
| consistencygroups | `GET/PUT/DELETE /v3/{project_id}/consistencygroups/{id}` | `cinder/api/v3/consistencygroups.py:48` (`update`)、`cinder/api/contrib/consistencygroups.py:46-85` (`show`/`delete`) | 200/202 | `group_api` CG 兼容路径 |
| manageable_volumes | `GET /v3/{project_id}/manageable_volumes`、`/detail` | `cinder/api/v3/router.py:163-166` | 200 | `volume_api.get_manageable_volumes` |
| manageable_volumes | `POST /v3/{project_id}/manageable_volumes` | `cinder/api/v3/volume_manage.py:29` (`VolumeManageController.create`) | 202 | `volume_api.manage_existing` |
| manageable_snapshots | `GET /v3/{project_id}/manageable_snapshots`、`/detail` | `cinder/api/v3/router.py:168-172` | 200 | `volume_api.get_manageable_snapshots` |
| manageable_snapshots | `POST /v3/{project_id}/manageable_snapshots` | `cinder/api/v3/snapshot_manage.py:29` (`SnapshotManageController.create`) | 202 | `volume_api.manage_existing_snapshot` |
| backups | `GET/POST /v3/{project_id}/backups`、`GET /backups/detail` | `cinder/api/contrib/backups.py:70-78`、`130-177` (`create`) | 200/202 | `backup_api.create` |
| backups | `GET/PUT/DELETE /v3/{project_id}/backups/{id}` | `cinder/api/v3/backups.py:69-100` (`show`/`detail`)、`37-62` (`update`)、`cinder/api/contrib/backups.py:57-68` (`delete`) | 200/202 | `backup_api` |
| backups | `POST /v3/{project_id}/backups/{id}/action` | `cinder/api/contrib/backups.py:272-273` (`member_actions`) | 202 | `restore`/`export_record`/`import_record` |
| attachments | `GET /v3/{project_id}/attachments`、`/detail`、`/{id}` | `cinder/api/v3/attachments.py:53-63` (`index`/`detail`)、`46-51` (`show`) | 200 | `objects.VolumeAttachment` |
| attachments | `POST /v3/{project_id}/attachments` | `cinder/api/v3/attachments.py:97-193` (`AttachmentsController.create`) | 202 | `volume_api.attachment_create` |
| attachments | `PUT/DELETE /v3/{project_id}/attachments/{id}` | `cinder/api/v3/attachments.py:195-253` (`update`)、`255-268` (`delete`) | 200/202 | `volume_api.attachment_update`/`attachment_delete` |
| attachments | `POST /v3/{project_id}/attachments/{id}/action` | `cinder/api/v3/attachments.py:270-284` (`complete`) | 202 | `os-complete` |
| workers | `POST /v3/{project_id}/workers/cleanup` | `cinder/api/v3/workers.py:101-103` (`WorkerController.cleanup`) | 202 | `db.worker_*` 清理 |
| resource_filters | `GET /v3/{project_id}/resource_filters` | `cinder/api/v3/resource_filters.py:33-34` (`ResourceFiltersController.index`) | 200 | `scheduler` 过滤能力 |

### 2.2 动作字典（`wsgi_actions`：动作名 → 处理方法）

`ControllerMetaclass.__new__` 在 `cinder/api/openstack/wsgi.py:1092-1102` 把每个 `@wsgi.action` 的 `func.wsgi_action` 汇总为 `wsgi_actions[动作名] = 方法名`；`Resource.register_actions` 在 `cinder/api/openstack/wsgi.py:667-672` 绑定为可调用方法。本仓没有手写字面量 `_actions = {}` 字典，以下为 grep 得到的真实装饰器清单，逐条列出。

| 所属 controller / 资源 | 动作名 | 处理方法与锚点 |
|---|---|---|
| `VolumeController`（v3） | `revert` | `revert` — `cinder/api/v3/volumes.py:165-194` |
| `VolumeActionsController`（contrib） | `os-attach` | `_attach` — `cinder/api/contrib/volume_actions.py:57-105` |
| `VolumeActionsController` | `os-detach` | `_detach` — `cinder/api/contrib/volume_actions.py:107-132` |
| `VolumeActionsController` | `os-reserve` | `_reserve` — `cinder/api/contrib/volume_actions.py:134-142` |
| `VolumeActionsController` | `os-unreserve` | `_unreserve` — `cinder/api/contrib/volume_actions.py:144-152` |
| `VolumeActionsController` | `os-begin_detaching` | `_begin_detaching` — `cinder/api/contrib/volume_actions.py:154-162` |
| `VolumeActionsController` | `os-roll_detaching` | `_roll_detaching` — `cinder/api/contrib/volume_actions.py:164-172` |
| `VolumeActionsController` | `os-initialize_connection` | `_initialize_connection` — `cinder/api/contrib/volume_actions.py:174-200` |
| `VolumeActionsController` | `os-terminate_connection` | `_terminate_connection` — `cinder/api/contrib/volume_actions.py:202-218` |
| `VolumeActionsController` | `os-volume_upload_image` | `_volume_upload_image` — `cinder/api/contrib/volume_actions.py:220-306` |
| `VolumeActionsController` | `os-extend` | `_extend` — `cinder/api/contrib/volume_actions.py:308-329` |
| `VolumeActionsController` | `os-update_readonly_flag` | `_volume_readonly_update` — `cinder/api/contrib/volume_actions.py:331-353` |
| `VolumeActionsController` | `os-retype` | `_retype` — `cinder/api/contrib/volume_actions.py:355-368` |
| `VolumeActionsController` | `os-set_bootable` | `_set_bootable` — `cinder/api/contrib/volume_actions.py:370-394` |
| `AdminController` / `VolumeAdminController` | `os-reset_status` | `_reset_status` — `cinder/api/contrib/admin_actions.py:94-127` |
| `AdminController` | `os-force_delete` | `_force_delete` — `cinder/api/contrib/admin_actions.py:129-137` |
| `VolumeAdminController` | `os-force_detach` | `_force_detach` — `cinder/api/contrib/admin_actions.py:201-237` |
| `VolumeAdminController` | `os-migrate_volume` | `_migrate_volume` — `cinder/api/contrib/admin_actions.py:239-253` |
| `VolumeAdminController` | `os-migrate_volume_completion` | `_migrate_volume_completion` — `cinder/api/contrib/admin_actions.py:255-273` |
| `BackupAdminController` | `os-reset_status` | `_reset_status` — `cinder/api/contrib/admin_actions.py:312-330` |
| `GroupsController` | `reset_status` | `reset_status` — `cinder/api/v3/groups.py:71-74` |
| `GroupsController` | `delete` | `delete_group` — `cinder/api/v3/groups.py:112-115` |
| `GroupsController` | `create-from-src` | `create_from_src` — `cinder/api/v3/groups.py:246-249` |
| `GroupsController` | `enable_replication` | `enable_replication` — `cinder/api/v3/groups.py:376-378` |
| `GroupsController` | `disable_replication` | `disable_replication` — `cinder/api/v3/groups.py:400-402` |
| `GroupsController` | `failover_replication` | `failover_replication` — `cinder/api/v3/groups.py:424-426` |
| `GroupsController` | `list_replication_targets` | `list_replication_targets` — `cinder/api/v3/groups.py:460-462` |
| `GroupSnapshotsController` | `reset_status` | `reset_status` — `cinder/api/v3/group_snapshots.py:186-189` |
| `AttachmentsController` | `os-complete` | `complete` — `cinder/api/v3/attachments.py:270-273` |
| `SnapshotActionsController` | `os-update_snapshot_status` | `_update_snapshot_status` — `cinder/api/contrib/snapshot_actions.py:38-39` |
| `VolumeUnmanageController` | `os-unmanage` | `unmanage` — `cinder/api/contrib/volume_unmanage.py:33-34` |
| `SnapshotUnmanageController` | `os-unmanage` | `unmanage` — `cinder/api/contrib/snapshot_unmanage.py:35-36` |
| `VolumeImageMetadataController` | `os-set_image_metadata` | `create` — `cinder/api/contrib/volume_image_metadata.py:87-88` |
| `VolumeImageMetadataController` | `os-show_image_metadata` | `index` — `cinder/api/contrib/volume_image_metadata.py:124-125` |
| `VolumeImageMetadataController` | `os-unset_image_metadata` | `delete` — `cinder/api/contrib/volume_image_metadata.py:129-130` |
| `VolumeTypeAccessController` | `addProjectAccess` | `_addProjectAccess` — `cinder/api/contrib/volume_type_access.py:110-111` |
| `VolumeTypeAccessController` | `removeProjectAccess` | `_removeProjectAccess` — `cinder/api/contrib/volume_type_access.py:124-125` |
| `volume types（管理扩展）` | `create` / `update` / `delete` | `_create`/`_update`/`_delete` — `cinder/api/contrib/types_manage.py:52-53`、`102-103`、`163-164` |

另有非 `/action` 的扩展资源动作：`restore`、`export_record`、`import_record` 由 `cinder/api/contrib/backups.py:272-273` 的 `member_actions`/`collection_actions` 注册。全部动作的逐参展开统一收敛到 [`contracts/api/extensions-and-admin.md`](api/extensions-and-admin.md)。

### 2.3 v2 / v1 兼容端点

| 版本 | 分组与路由 | 注册锚点 | 说明 |
|---|---|---|---|
| v2 | versions、volumes、types、snapshots、limits、snapshot_metadata、volume_metadata 共 7 组 | `cinder/api/v2/router.py:37-94` (`APIRouter._setup_routes`) | `volumes` 仅有 `detail` 集合动作，无 `summary`；卷动作通过 `member={'action': 'POST'}` 分发到 contrib |
| v1 | versions、volumes、types、snapshots、limits、snapshot_metadata、volume_metadata 共 7 组 | `cinder/api/v1/router.py:37-92` (`APIRouter._setup_routes`) | `types` 无 `action` 成员；`volumes`/`snapshots` 保留 `action` 兼容入口 |
| 协商 | `/v1` → 1.0，`/v2` → 2.0，忽略 microversion 头 | `cinder/api/openstack/wsgi.py:320-327` | 向 `/v1`/`/v2` 发送 microversion 头不生效 |

## 3. 逐接口入参/出参精确契约（核心端点）

### `POST /v3/{project_id}/volumes` — 创建卷

- **入口与编排链**：`cinder/api/v3/volumes.py:196` (`VolumeController.create`) → `cinder/api/v3/volumes.py:319-323` (`self.volume_api.create`) → `cinder/volume/api.py:218` (`API.create`)。
- **入参字典**（位置 `body`，外层键 `volume`）：

| 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|
| `size` | `int` | 否 | 缺省时从 `snapshot.volume_size` 或 `source_volume.size` 继承（`cinder/api/v3/volumes.py:300-304`） | 卷容量 GB |
| `name` / `description` | `str` | 否 | 经 `validate_name_and_description`；分别改名为 `display_name`/`display_description`（`:239-246`） | 名称/描述 |
| `volume_type` | `str` | 否 | 按名称或 UUID 解析为 `VolumeType`（`:251-255`） | `kwargs['volume_type']` |
| `snapshot_id` | `str(uuid)` | 否 | 非 UUID 抛 400（`:259-268`） | `kwargs['snapshot']` |
| `source_volid` | `str(uuid)` | 否 | 非 UUID 抛 400（`:270-281`） | `kwargs['source_volume']` |
| `group_id` / `consistencygroup_id` | `str(uuid)` | 否 | <3.13 时 `group_id` 被移除（`:211-225`）；经 `group_api.get` 解析（`:283-298`） | `kwargs['group']` |
| `metadata` | `dict` | 否 | 原样透传（`:257`） | `kwargs['metadata']` |
| `availability_zone` / `scheduler_hints` | `str` / `dict` | 否 | 原样透传（`:314-315`） | 调度约束 |
| `multiattach` | `bool` | 否 | `False`（`:316-317`） | 多挂载标志 |
| `imageRef` / `image_id` | `str` | 否 | 仅在 `os-image-create` 扩展加载时解析为 `image_id`（`:308-312`） | Glance 镜像 |
| `source_replica` | `str` | 否 | 非空值直接抛 `InvalidInput`（`:231-237`） | 旧复制 v1 已移除 |

- **出参（`HTTP 202`）**：`{"volume": {...}}`，由 `cinder/api/v3/views/volumes.py:39-54` (`ViewBuilder.detail`) 构造。
- **错误分支**：`400`（body 缺 `volume`、UUID 非法）、`403`（策略拒绝）、`404`（卷类型/快照不存在）、`409`（配额或状态冲突，见 [`contracts/error-codes.md`](error-codes.md)）。

### `GET /v3/{project_id}/volumes` 与 `/detail`、`/summary` — 卷列表与摘要

- **入口与编排链**：`cinder/api/v3/router.py:58-62` → `cinder/api/v3/volumes.py:101` (`VolumeController._get_volumes`) → `cinder/api/v3/volumes.py:125-130` (`volume_api.get_all`)；摘要走 `cinder/api/v3/volumes.py:153-154` (`get_volume_summary`)。
- **入参（query）**：`marker`/`limit`/`offset`（分页，`:108`）、`sort_key`/`sort_dir`（排序，`:109`）、`name`（映射为 `display_name`，`:119-120`）、`status`/`volume_id`/`group_id`/`glance_metadata`（动态过滤，`:88-99`）；<3.3 剔除 `glance_metadata`，<3.9 剔除 `group_id`。
- **出参（`HTTP 200`）**：`{"volumes": [...], "volumes_links": [...]}`（`cinder/api/v2/views/volumes.py:147-169`）；`/summary` 返回 `{"volume-summary": {...}}`（`cinder/api/v3/views/volumes.py:29-37`）。
- **错误分支**：`400`（过滤键非法，`cinder/api/v3/volumes.py:122-123` 的 `check_volume_filters`）。

### `GET /v3/{project_id}/volumes/{id}` 与 `PUT`、`DELETE` — 卷单资源

- **入口与编排链**：`cinder/api/v2/volumes.py:54-64` (`show`) → `volume_api.get(..., viewable_admin_meta=True)`；`cinder/api/v2/volumes.py:280-334` (`update`) → `volume_api.update`；`cinder/api/v3/volumes.py:59-86` (`delete`) → `volume_api.delete`。
- **入参**：`path.id`（卷 UUID）；`PUT` body 仅接受 `name`/`description`/`display_name`/`display_description`/`metadata`（`cinder/api/v2/volumes.py:295-305`）；`DELETE` query 支持 `cascade`（`:64`）与 ≥3.23 的 `force`（`:68-69`，触发 `check_policy(context, 'force_delete')`）。
- **出参**：`GET`/`PUT` 为 `{"volume": {...}}`；`DELETE` 为 `HTTP 202` 空包络（`cinder/api/v3/volumes.py:86`）。
- **错误分支**：`400`（body 缺 `volume`）、`404`（卷不存在）、`413`（metadata 超限，`cinder/api/v2/volumes.py:324-325`）。

### `POST /v3/{project_id}/volumes/{id}/action` — `revert` 动作

- **入口与编排链**：`cinder/api/v3/volumes.py:165-168` (`@wsgi.action('revert')`) → `cinder/api/v3/volumes.py:190` (`volume_api.revert_to_snapshot`)。仅 microversion ≥3.40 生效。
- **入参**：`body.revert.snapshot_id`（`str(uuid)`，必填且必须等于该卷最新快照 id，`:172-185`）。
- **出参**：`HTTP 202` 空包络（`@wsgi.response(http_client.ACCEPTED)`，`:165`）。
- **错误分支**：`400`（无快照或 snapshot_id 不匹配）、`409`（`InvalidVolume`/`InvalidSnapshot`，`:191-192`）、`403`（`VolumeSizeExceedsAvailableQuota`，`:193-194`）。

### `POST /v3/{project_id}/attachments` — 创建挂载

- **入口与编排链**：`cinder/api/v3/attachments.py:97-193` (`AttachmentsController.create`) → `cinder/api/v3/attachments.py:176-180` (`volume_api.attachment_create`) → `cinder/volume/api.py:1989` (`attachment_create`)。
- **入参字典**（外层键 `attachment`）：

| 字段名 | 类型 | 必填 | 默认值 / 校验约束 | 含义与透传去向 |
|---|---|---|---|---|
| `instance_uuid` | `str(uuid)` | 是 | 缺失抛 400（`cinder/api/v3/attachments.py:158-162`） | 实例/服务器 UUID |
| `volume_uuid` | `str(uuid)` | 是 | 缺失抛 400（`:164-168`），经 `objects.Volume.get_by_id` 解析（`:170-172`） | 目标卷 |
| `connector` | `dict` 或 `null` | 否 | `null` 表示仅预留（`:173`） | `initiator`/`ip`/`platform`/`host`/`os_type`/`multipath`/`mountpoint`/`mode` |

- **出参（`HTTP 202`）**：`attachment_views.ViewBuilder.detail(attachment_ref)`（`cinder/api/v3/attachments.py:193`）。
- **错误分支**：`400`（缺必填字段）、`403`（`NotAuthorized` 直接上抛，`:181-182`）、`500`（其他异常，`:187-192`）。

### `PUT /v3/{project_id}/attachments/{id}` 与 `DELETE`、`os-complete`

- **入口与编排链**：`cinder/api/v3/attachments.py:195-253` (`update`) → `volume_api.attachment_update`；`cinder/api/v3/attachments.py:255-268` (`delete`) → `volume_api.attachment_delete`；动作 `os-complete` 见 `cinder/api/v3/attachments.py:270-284`。
- **入参**：`PUT` body 必须含 `attachment.connector`（缺失抛 400，`:227-231`）；`DELETE` 无 body，返回共享该连接的 attachment id 列表（`:262-268`）；`os-complete` 入参可为空，直接把 `attach_status` 置 `attached`、卷 `status` 置 `in-use`（`:281-284`），需 microversion ≥3.44（`:30`、`:271`）。
- **出参**：`PUT`/`DELETE` 均为 `ViewBuilder` 包络；`os-complete` 为 `HTTP 202`。
- **错误分支**：`400`（缺 connector）、`403`（越权）、`500`（后端异常）。

### `GET/POST /v3/{project_id}/snapshots` 与 `GET/PUT/DELETE /snapshots/{id}` — 快照

- **入口与编排链**：`cinder/api/v3/snapshots.py:70-108` (`SnapshotsController._items`) → `cinder/api/v2/snapshots.py:96-102` (`volume_api.get_all_snapshots`)；创建见 `cinder/api/v2/snapshots.py:112-161` (`create`)，更新/删除见 `:163-211`、`:58-68`。
- **入参**：列表 query 支持 `status`/`volume_id`/`name`/`metadata`（`cinder/api/v3/snapshots.py:36-39`），`metadata` 由 `ast.literal_eval` 解析（`:41-52`），≤3.21 被剔除（`:59-62`）；创建 body `snapshot` 必含 `volume_id`（`cinder/api/v2/snapshots.py:123-127`），可选 `force`（strict bool，`:130`、`:138-143`）、`name`/`description`/`metadata`；更新仅接受四类名称描述字段（`:179-198`）。
- **出参**：`{"snapshots": [...]}` / `{"snapshot": {...}}`，由 `cinder/api/v3/views/snapshots.py` 的 `ViewBuilder` 构造；创建/删除分别为 `HTTP 202`。
- **错误分支**：`400`（缺 `volume_id`、非法 `force`）、`404`（快照不存在）、`413`（metadata 超限）。

完整调用链与内部 RPC 落点见 [`integrations/topology-and-mapping.md`](../integrations/topology-and-mapping.md)，错误码到 HTTP 状态映射见 [`contracts/error-codes.md`](error-codes.md)。

## 4. 共变耦合与修改清单（Co-Change Playbook）

1. **新增 v3 资源**：先在 `cinder/api/v3/router.py:50-194` (`APIRouter._setup_routes`) 注册 `mapper.resource`，再补 controller 的 `create_resource`；同步更新本页 2.1 总表与 YAML `source_paths`，否则路由与文档漂移。
2. **新增动作**：装饰 `@wsgi.action('name')` 即可由 `cinder/api/openstack/wsgi.py:1092-1102` (`ControllerMetaclass.__new__`) 自动登记；必须同步更新本页 2.2 动作字典；如需 microversion 门控叠加 `@wsgi.Controller.api_version`（`cinder/api/openstack/wsgi.py:1188-1236`）。
3. **字段/包络变更**：`cinder/api/v2/views/volumes.py:68-109` (`ViewBuilder.detail`) 与 `cinder/api/v3/views/volumes.py:39-54` 双层继承，改 v3 字段须同时检查 v2 基类与 microversion 分支；响应新增字段需补契约表。
4. **鉴权变更**：`cinder/api/middleware/auth.py:49-61` (`pipeline_factory`) 与 `etc/cinder/api-paste.ini:12-28` 的 pipeline 字符串必须同改；`noauth` 模式默认 `is_admin=True`，不可用于生产安全断言。
5. **隐式陷阱**：v3 volume controller 继承 v2，很多「v3 接口」的实现与错误分支实际位于 `cinder/api/v2/volumes.py`；扩展动作通过 `ControllerExtension`（`cinder/api/contrib/volume_actions.py:404-407`）挂到 `volumes` 资源，不出现在 v3 router 文件中。
6. **验证命令**：`python -m pytest cinder/tests/unit/api/v3 -q` 与 `python -m pytest cinder/tests/unit/api/contrib -q`（测试基线见 `cinder/tests/`，执行前以仓库 `tox.ini` 的解释器约束为准）；未验证项：未在真实 keystone 环境执行端到端鉴权与 microversion 协商。

本节收尾：以上契约以本仓源码行号为唯一事实来源，拆分页 [`contracts/api/extensions-and-admin.md`](api/extensions-and-admin.md) 承载 contrib 扩展与管理端点的逐参细节。
