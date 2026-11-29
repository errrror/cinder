---
kind: api-contract
scope: inbound-api-extensions
status: draft
origin: generated
source_paths: [cinder/common/config.py, cinder/api/extensions.py, cinder/api/contrib/__init__.py, cinder/api/v2/router.py, cinder/api/v3/router.py, cinder/api/openstack/__init__.py, etc/cinder/policy.json, cinder/api/contrib/admin_actions.py, cinder/api/contrib/availability_zones.py, cinder/api/contrib/backups.py, cinder/api/contrib/capabilities.py, cinder/api/contrib/cgsnapshots.py, cinder/api/contrib/consistencygroups.py, cinder/api/contrib/extended_services.py, cinder/api/contrib/extended_snapshot_attributes.py, cinder/api/contrib/hosts.py, cinder/api/contrib/image_create.py, cinder/api/contrib/qos_specs_manage.py, cinder/api/contrib/quota_classes.py, cinder/api/contrib/quotas.py, cinder/api/contrib/resource_common_manage.py, cinder/api/contrib/scheduler_hints.py, cinder/api/contrib/scheduler_stats.py, cinder/api/contrib/services.py, cinder/api/contrib/snapshot_actions.py, cinder/api/contrib/snapshot_manage.py, cinder/api/contrib/snapshot_unmanage.py, cinder/api/contrib/types_extra_specs.py, cinder/api/contrib/types_manage.py, cinder/api/contrib/used_limits.py, cinder/api/contrib/volume_actions.py, cinder/api/contrib/volume_encryption_metadata.py, cinder/api/contrib/volume_host_attribute.py, cinder/api/contrib/volume_image_metadata.py, cinder/api/contrib/volume_manage.py, cinder/api/contrib/volume_mig_status_attribute.py, cinder/api/contrib/volume_tenant_attribute.py, cinder/api/contrib/volume_transfer.py, cinder/api/contrib/volume_type_access.py, cinder/api/contrib/volume_type_encryption.py, cinder/api/contrib/volume_unmanage.py, cinder/api/v3/clusters.py, cinder/api/v3/workers.py, cinder/api/v3/resource_filters.py, cinder/api/v3/limits.py, cinder/api/v3/messages.py, cinder/api/v3/group_types.py, cinder/api/v3/group_specs.py, cinder/api/v3/groups.py, cinder/api/v3/group_snapshots.py]
symbols: [ExtensionManager, load_standard_extensions, standard_extensions, APIRouter._setup_routes, AdminController, VolumeActionsController, VolumeTypesManageController, QoSSpecsController, ServiceController, HostController, ClusterController, WorkerController, GroupsController, GroupSnapshotsController]
upstream: [contracts/api-reference.md]
downstream: [contracts/error-codes.md]
---

# Contrib 扩展与管理端点契约（Contrib Extensions & Admin Endpoints）

> 本页是 [入向接口契约全集](../api-reference.md) 的拆分页，完整承载 `cinder/api/contrib/` 下 34 个扩展模块与 v3 管理型资源控制器。统一前缀为 `POST /v3/{project_id}/...`（v2 同构，`/v2/{project_id}/...`）；动作型接口走 `POST /{collection}/{id}/action` 并以请求体键名分发到 `@wsgi.action` 注册的方法。鉴权由 `cinder.policy` 的 `authorize`/`extension_authorizer` 或 `wsgi.Controller.get_policy_checker` 执行，策略原文见 `etc/cinder/policy.json:5`；错误映射见 [错误码契约](../error-codes.md)。

## 1. 扩展加载机制与路由装配

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 加载开关 | `MultiStrOpt('osapi_volume_extension')`，默认 `['cinder.api.contrib.standard_extensions']`；`osapi_volume_ext_list` 控制白名单 | `cinder/common/config.py:104` (`osapi_volume_extension`)、`cinder/common/config.py:100` |
| 扩展工厂 | `standard_extensions(ext_mgr)` 调用 `load_standard_extensions`；`select_extensions(ext_mgr)` 按白名单过滤 | `cinder/api/contrib/__init__.py:32` (`standard_extensions`)、`cinder/api/contrib/__init__.py:36` (`select_extensions`) |
| 目录扫描 | 遍历 `contrib/` 下 `.py`/`.pyc`，按 `模块名+首字母大写` 推导类路径并 `load_extension` | `cinder/api/extensions.py:252` (`load_standard_extensions`)、`cinder/api/extensions.py:279`、`cinder/api/extensions.py:288` |
| 跳过清单 | `FILES_TO_SKIP = ['resource_common_manage.py']`，该文件仅为 `get_manageable_resources` 公共函数，不注册扩展 | `cinder/api/extensions.py:34` (`FILES_TO_SKIP`)、`cinder/api/contrib/resource_common_manage.py:22` (`get_manageable_resources`) |
| 管理器 | `ExtensionManager.__init__` 读 `CONF.osapi_volume_extension`；`register` 按 `alias` 去重；`get_resources` 汇总 `ResourceExtension`；`get_controller_extensions` 汇总 `ControllerExtension` | `cinder/api/extensions.py:116` (`ExtensionManager`)、`cinder/api/extensions.py:124`、`cinder/api/extensions.py:127`、`cinder/api/extensions.py:134`、`cinder/api/extensions.py:146`、`cinder/api/extensions.py:162` |
| 装载/校验 | `load_extension` 用 `importutils.import_class` 导入并回调工厂；`_check_extension` 强制 `name/alias/__doc__/updated`；`_load_extensions` 吞掉单扩展异常 | `cinder/api/extensions.py:189`、`cinder/api/extensions.py:175`、`cinder/api/extensions.py:207` |
| 路由注册 | v2/v3 `APIRouter.ExtensionManager = extensions.ExtensionManager`；v3 在 `_setup_routes` 注册 clusters/workers/resource_filters/groups 等 | `cinder/api/v2/router.py:35`、`cinder/api/v3/router.py:48` (`APIRouter`)、`cinder/api/v3/router.py:50` (`_setup_routes`) |
| 应用工厂 | `OpenStackAPIApplication.__init__` 实例化 `ExtensionManager`，未指定则抛异常 | `cinder/api/openstack/__init__.py:67`、`cinder/api/openstack/__init__.py:76`、`cinder/api/openstack/__init__.py:79` |
| 容器对象 | `ControllerExtension(extension, collection, controller)` 与 `ResourceExtension(collection, controller, ...)` | `cinder/api/extensions.py:221`、`cinder/api/extensions.py:234` |

符号级调用树（以管理动作扩展为例）：

```text
CONF.osapi_volume_extension -> cinder/api/extensions.py:124 ExtensionManager.__init__
  ├─ cinder/api/contrib/__init__.py:32 standard_extensions -> cinder/api/extensions.py:252 load_standard_extensions
  │    └─ cinder/api/extensions.py:288 load_extension(classpath) -> cinder/api/extensions.py:134 register(alias)
  ├─ cinder/api/extensions.py:162 get_controller_extensions()
  │    └─ cinder/api/contrib/admin_actions.py:340 Admin_actions.get_controller_extensions
  │         -> ControllerExtension(self, class_.collection, controller)  # volumes/snapshots/backups
  └─ cinder/api/v3/router.py:50 APIRouter._setup_routes -> mapper.resource(..., member={'action':'POST'})
       -> POST /{project_id}/volumes/{id}/action {body-key} -> @wsgi.action handler
```

## 2. os-admin-actions 管理动作全集

扩展描述符 `Admin_actions`（`cinder/api/contrib/admin_actions.py:333`，alias `os-admin-actions` 见 `:337`，`get_controller_extensions` 见 `:340`）。基类 `AdminController`（`:38`）含 `authorize`（`:80`）与 **2 个共享动作**；`VolumeAdminController`（`:140`）追加 3 个动作；`SnapshotAdminController`（`:276`）、`BackupAdminController`（`:297`）继承或覆写。所有策略均为 `rule:admin_api`。

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `os-admin-actions` | `volumes/{id}/action` · `os-reset_status` | POST | `AdminController._reset_status` (`cinder/api/contrib/admin_actions.py:95`) | `volume_extension:volume_admin_actions:reset_status` = admin_api（`etc/cinder/policy.json:62`） |
| `os-admin-actions` | `volumes/{id}/action` · `os-force_delete` | POST | `AdminController._force_delete` (`cinder/api/contrib/admin_actions.py:130`) | admin_api（`etc/cinder/policy.json:65`） |
| `os-admin-actions` | `volumes/{id}/action` · `os-force_detach` | POST | `VolumeAdminController._force_detach` (`cinder/api/contrib/admin_actions.py:202`) | admin_api（`etc/cinder/policy.json:66`） |
| `os-admin-actions` | `volumes/{id}/action` · `os-migrate_volume` | POST | `VolumeAdminController._migrate_volume` (`cinder/api/contrib/admin_actions.py:240`) | admin_api（`etc/cinder/policy.json:69`）；迁移链见 [迁移与 retype 业务流](../../business/migrate-retype.md) |
| `os-admin-actions` | `volumes/{id}/action` · `os-migrate_volume_completion` | POST | `VolumeAdminController._migrate_volume_completion` (`cinder/api/contrib/admin_actions.py:256`) | admin_api（`etc/cinder/policy.json:70`） |
| `os-admin-actions` | `snapshots/{id}/action` · `os-reset_status`（继承） | POST | `AdminController._reset_status` (`cinder/api/contrib/admin_actions.py:95`) | admin_api（`etc/cinder/policy.json:63`） |
| `os-admin-actions` | `snapshots/{id}/action` · `os-force_delete`（继承） | POST | `AdminController._force_delete` (`cinder/api/contrib/admin_actions.py:130`) | admin_api（`etc/cinder/policy.json:67`） |
| `os-admin-actions` | `backups/{id}/action` · `os-reset_status`（覆写） | POST | `BackupAdminController._reset_status` (`cinder/api/contrib/admin_actions.py:313`) | admin_api（`etc/cinder/policy.json:64`） |
| `os-admin-actions` | `backups/{id}/action` · `os-force_delete`（继承） | POST | `AdminController._force_delete` (`cinder/api/contrib/admin_actions.py:130`) | admin_api（`etc/cinder/policy.json:68`） |

## 3. 卷与快照动作扩展全集

描述符 `Volume_actions`（`cinder/api/contrib/volume_actions.py:397`，alias `os-volume-actions` `:401`，注入 `volumes` 控制器 `:404`）；`authorize` 辅助见 `:38`。`Snapshot_actions`（`cinder/api/contrib/snapshot_actions.py:105`，alias `os-snapshot-actions` `:109`，注入 `snapshots` 控制器 `:112`）。

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `os-volume-actions` | `volumes/{id}/action` · `os-attach` | POST | `VolumeActionsController._attach` (`cinder/api/contrib/volume_actions.py:58`) | 租户级；`@wsgi.action` 见 `:57` |
| `os-volume-actions` | `volumes/{id}/action` · `os-detach` | POST | `VolumeActionsController._detach` (`cinder/api/contrib/volume_actions.py:108`) | 租户级；`:107` |
| `os-volume-actions` | `volumes/{id}/action` · `os-reserve` | POST | `VolumeActionsController._reserve` (`cinder/api/contrib/volume_actions.py:135`) | 租户级；`:134` |
| `os-volume-actions` | `volumes/{id}/action` · `os-unreserve` | POST | `VolumeActionsController._unreserve` (`cinder/api/contrib/volume_actions.py:145`) | 租户级；`:144` |
| `os-volume-actions` | `volumes/{id}/action` · `os-begin_detaching` | POST | `VolumeActionsController._begin_detaching` (`cinder/api/contrib/volume_actions.py:155`) | 租户级；`:154` |
| `os-volume-actions` | `volumes/{id}/action` · `os-roll_detaching` | POST | `VolumeActionsController._roll_detaching` (`cinder/api/contrib/volume_actions.py:165`) | 租户级；`:164` |
| `os-volume-actions` | `volumes/{id}/action` · `os-initialize_connection` | POST | `VolumeActionsController._initialize_connection` (`cinder/api/contrib/volume_actions.py:175`) | 租户级；`:174` |
| `os-volume-actions` | `volumes/{id}/action` · `os-terminate_connection` | POST | `VolumeActionsController._terminate_connection` (`cinder/api/contrib/volume_actions.py:203`) | 租户级；`:202` |
| `os-volume-actions` | `volumes/{id}/action` · `os-volume_upload_image` | POST | `VolumeActionsController._volume_upload_image` (`cinder/api/contrib/volume_actions.py:222`) | `202` Accepted（`:220`）；`upload_image` admin_or_owner（`:242`、`etc/cinder/policy.json:73`），公开镜像 `upload_public` admin_api（`:280`） |
| `os-volume-actions` | `volumes/{id}/action` · `os-extend` | POST | `VolumeActionsController._extend` (`cinder/api/contrib/volume_actions.py:310`) | `202` Accepted（`:308`）；`volume:extend` admin_or_owner（`etc/cinder/policy.json:27`） |
| `os-volume-actions` | `volumes/{id}/action` · `os-update_readonly_flag` | POST | `VolumeActionsController._volume_readonly_update` (`cinder/api/contrib/volume_actions.py:332`) | `volume:update_readonly_flag` admin_or_owner（`etc/cinder/policy.json:29`） |
| `os-volume-actions` | `volumes/{id}/action` · `os-retype` | POST | `VolumeActionsController._retype` (`cinder/api/contrib/volume_actions.py:356`) | `volume:retype` admin_or_owner（`etc/cinder/policy.json:30`） |
| `os-volume-actions` | `volumes/{id}/action` · `os-set_bootable` | POST | `VolumeActionsController._set_bootable` (`cinder/api/contrib/volume_actions.py:371`) | 租户级；`:370` |
| `os-snapshot-actions` | `snapshots/{id}/action` · `os-update_snapshot_status` | POST | `SnapshotActionsController._update_snapshot_status` (`cinder/api/contrib/snapshot_actions.py:39`) | `authorize` 见 `:48`；策略为空规则（`etc/cinder/policy.json:110`） |

## 4. 服务、主机、集群、调度器管理端点

覆盖 `os-services`、`os-hosts`、v3 `clusters`/`workers`、`scheduler-stats`、`capabilities`、`resource_filters`、`os-availability-zone`。

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `os-services` | `os-services` | GET | `ServiceController.index` (`cinder/api/contrib/services.py:57`) | `services:index` admin_api（`:63`、`etc/cinder/policy.json:79`）；描述符 `:284`、alias `:288`、资源 `:291` |
| `os-services` | `os-services/{id}`（`id` ∈ `enable`/`disable`/`disable-log-reason`） | PUT | `ServiceController.update` (`cinder/api/contrib/services.py:213`) | `services:update` admin_api（`:222`、`etc/cinder/policy.json:80`） |
| `os-services` | `os-services/freeze` | PUT | `ServiceController._freeze` (`cinder/api/contrib/services.py:127`) | `volume:freeze_host` admin_api（`:237`、`etc/cinder/policy.json:95`） |
| `os-services` | `os-services/thaw` | PUT | `ServiceController._thaw` (`cinder/api/contrib/services.py:132`) | `volume:thaw_host` admin_api（`:239`、`etc/cinder/policy.json:96`） |
| `os-services` | `os-services/failover_host` | PUT | `ServiceController._failover` (`cinder/api/contrib/services.py:137`) | `volume:failover_host` admin_api（`:241`、`etc/cinder/policy.json:94`） |
| `os-services` | `os-services/failover`（microversion 3.26+） | PUT | `ServiceController._failover` (`cinder/api/contrib/services.py:137`) | admin_api；分支见 `:243` |
| `os-services` | `os-services/set-log`（microversion 3.32+） | PUT | `ServiceController._set_log` (`cinder/api/contrib/services.py:170`) | admin_api；分支见 `:245` |
| `os-services` | `os-services/get-log`（microversion 3.32+） | PUT | `ServiceController._get_log` (`cinder/api/contrib/services.py:189`) | admin_api；分支见 `:248` |
| `os-hosts` | `os-hosts` | GET | `HostController.index` (`cinder/api/contrib/hosts.py:93`) | `volume_extension:hosts` admin_api（`etc/cinder/policy.json:78`）；描述符 `:191`、资源 `:198` |
| `os-hosts` | `os-hosts/{id}` | GET | `HostController.show` (`cinder/api/contrib/hosts.py:133`) | admin_api |
| `os-hosts` | `os-hosts/{id}` | PUT | `HostController.update` (`cinder/api/contrib/hosts.py:98`) | admin_api；`context.is_admin` 硬校验见 `:147`，`_set_enabled_status` 见 `:119` |
| `clusters` | `clusters` | GET | `ClusterController.index` (`cinder/api/v3/clusters.py:49`) | `policy_checker(req, 'get_all')` `:66`；admin_api（`etc/cinder/policy.json:158`） |
| `clusters` | `clusters/detail` | GET | `ClusterController.detail` (`cinder/api/v3/clusters.py:57`) | admin_api；路由见 `cinder/api/v3/router.py:69` |
| `clusters` | `clusters/{id}`（`binary` 默认 `cinder-volume`） | GET | `ClusterController.show` (`cinder/api/v3/clusters.py:37`) | `policy_checker(req, 'get')` `:40`；admin_api（`etc/cinder/policy.json:157`） |
| `clusters` | `clusters/{id}` | PUT | `ClusterController.update` (`cinder/api/v3/clusters.py:93`) | `policy_checker(req, 'update')` `:99`；admin_api（`etc/cinder/policy.json:159`） |
| `workers` | `workers/cleanup` | POST | `WorkerController.cleanup` (`cinder/api/v3/workers.py:103`) | `202`（`:102`）、microversion 3.24+（`:101`）；`workers:cleanup` admin_api（`:106`、`etc/cinder/policy.json:161`）；路由 `cinder/api/v3/router.py:186` |
| `scheduler-stats` | `scheduler-stats/get_pools` | GET | `SchedulerStatsController.get_pools` (`cinder/api/contrib/scheduler_stats.py:48`) | `scheduler_extension:scheduler_stats:get_pools` admin_api（`:51`、`etc/cinder/policy.json:152`）；`collection_actions` 见 `:83` |
| `capabilities` | `capabilities/{id}` | GET | `CapabilitiesController.show` (`cinder/api/contrib/capabilities.py:43`) | `volume_extension:capabilities` admin_api（`:46`、`etc/cinder/policy.json:86`）；描述符 `:61`、资源 `:68` |
| `resource_filters` | `resource_filters` | GET | `ResourceFiltersController.index` (`cinder/api/v3/resource_filters.py:34`) | 无显式 policy 调用；路由 `cinder/api/v3/router.py:191` |
| `os-availability-zone` | `os-availability-zone` | GET | `Controller.index` (`cinder/api/contrib/availability_zones.py:31`) | 无显式 policy 调用；描述符 `:37`、alias `:41`、资源 `:44` |

## 5. 配额、卷类型、QoS 管理端点

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `os-quota-sets` | `os-quota-sets/{project_id}` | GET | `QuotaSetsController.show` (`cinder/api/contrib/quotas.py:160`) | `quotas:show` 空规则（`:115`、`etc/cinder/policy.json:56`）；描述符 `:455`、alias `:459` |
| `os-quota-sets` | `os-quota-sets/{project_id}/defaults` | GET | `QuotaSetsController.defaults` (`cinder/api/contrib/quotas.py:355`) | `member_actions` 见 `:465` |
| `os-quota-sets` | `os-quota-sets/validate_setup_for_nested_quota_use` | GET | `QuotaSetsController.validate_setup_for_nested_quota_use` (`cinder/api/contrib/quotas.py:435`) | `collection_actions` 见 `:466`；admin_api（`etc/cinder/policy.json:60`） |
| `os-quota-sets` | `os-quota-sets/{project_id}` | PUT | `QuotaSetsController.update` (`cinder/api/contrib/quotas.py:202`) | `quotas:update` admin_api（`:79`、`etc/cinder/policy.json:57`） |
| `os-quota-sets` | `os-quota-sets/{project_id}` | DELETE | `QuotaSetsController.delete` (`cinder/api/contrib/quotas.py:363`) | `quotas:delete` admin_api（`etc/cinder/policy.json:58`）；`_delete_nested_quota` 见 `:384` |
| `os-quota-class-sets` | `os-quota-class-sets/{class_name}` | GET | `QuotaClassSetsController.show` (`cinder/api/contrib/quota_classes.py:43`) | `volume_extension:quota_classes` admin_api（`:45`、`etc/cinder/policy.json:59`）；描述符 `:86`、资源 `:93` |
| `os-quota-class-sets` | `os-quota-class-sets/{class_name}` | PUT | `QuotaClassSetsController.update` (`cinder/api/contrib/quota_classes.py:56`) | admin_api（`:58`） |
| `os-types-manage` | `types/{id}/action` · `create` | POST | `VolumeTypesManageController._create` (`cinder/api/contrib/types_manage.py:53`) | `types_manage` admin_api（`:56`、`etc/cinder/policy.json:34`）；描述符 `:188`、alias `:192`、注入 `types` `:195` |
| `os-types-manage` | `types/{id}/action` · `update` | POST | `VolumeTypesManageController._update` (`cinder/api/contrib/types_manage.py:103`) | admin_api（`:106`） |
| `os-types-manage` | `types/{id}/action` · `delete` | POST | `VolumeTypesManageController._delete` (`cinder/api/contrib/types_manage.py:164`) | admin_api（`:167`） |
| `os-types-extra-specs` | `types/{type_id}/extra_specs` | GET | `VolumeTypeExtraSpecsController.index` (`cinder/api/contrib/types_extra_specs.py:66`) | `types_extra_specs:index` admin_api（`:69`、`etc/cinder/policy.json:37`）；资源 `:196` |
| `os-types-extra-specs` | `types/{type_id}/extra_specs` | POST | `VolumeTypeExtraSpecsController.create` (`cinder/api/contrib/types_extra_specs.py:90`) | `types_extra_specs:create` admin_api（`:92`、`etc/cinder/policy.json:35`） |
| `os-types-extra-specs` | `types/{type_id}/extra_specs/{id}` | PUT | `VolumeTypeExtraSpecsController.update` (`cinder/api/contrib/types_extra_specs.py:115`) | `types_extra_specs:update` admin_api（`:117`、`etc/cinder/policy.json:39`） |
| `os-types-extra-specs` | `types/{type_id}/extra_specs/{id}` | GET | `VolumeTypeExtraSpecsController.show` (`cinder/api/contrib/types_extra_specs.py:147`) | `types_extra_specs:show` admin_api（`:150`、`etc/cinder/policy.json:38`） |
| `os-types-extra-specs` | `types/{type_id}/extra_specs/{id}` | DELETE | `VolumeTypeExtraSpecsController.delete` (`cinder/api/contrib/types_extra_specs.py:159`) | `types_extra_specs:delete` admin_api（`:163`、`etc/cinder/policy.json:36`） |
| `qos-specs` | `qos-specs` | GET | `QoSSpecsController.index` (`cinder/api/contrib/qos_specs_manage.py:65`) | `qos_specs_manage:get_all` admin_api（`etc/cinder/policy.json:52`）；描述符 `:382`、alias `:386` |
| `qos-specs` | `qos-specs` | POST | `QoSSpecsController.create` (`cinder/api/contrib/qos_specs_manage.py:85`) | `qos_specs_manage:create` admin_api（`etc/cinder/policy.json:50`） |
| `qos-specs` | `qos-specs/{id}` | GET | `QoSSpecsController.show` (`cinder/api/contrib/qos_specs_manage.py:158`) | `qos_specs_manage:get` admin_api（`etc/cinder/policy.json:51`） |
| `qos-specs` | `qos-specs/{id}` | PUT | `QoSSpecsController.update` (`cinder/api/contrib/qos_specs_manage.py:129`) | `qos_specs_manage:update` admin_api（`etc/cinder/policy.json:53`） |
| `qos-specs` | `qos-specs/{id}` | DELETE | `QoSSpecsController.delete` (`cinder/api/contrib/qos_specs_manage.py:168`) | `qos_specs_manage:delete` admin_api（`etc/cinder/policy.json:54`） |
| `qos-specs` | `qos-specs/{id}/associations` | GET | `QoSSpecsController.associations` (`cinder/api/contrib/qos_specs_manage.py:232`) | `member_actions` 见 `:394`；admin_api |
| `qos-specs` | `qos-specs/{id}/associate` | GET | `QoSSpecsController.associate` (`cinder/api/contrib/qos_specs_manage.py:262`) | `member_actions` 见 `:395`；admin_api |
| `qos-specs` | `qos-specs/{id}/disassociate` | GET | `QoSSpecsController.disassociate` (`cinder/api/contrib/qos_specs_manage.py:311`) | `member_actions` 见 `:396`；admin_api |
| `qos-specs` | `qos-specs/{id}/disassociate_all` | GET | `QoSSpecsController.disassociate_all` (`cinder/api/contrib/qos_specs_manage.py:351`) | `member_actions` 见 `:397`；admin_api |
| `qos-specs` | `qos-specs/{id}/delete_keys` | PUT | `QoSSpecsController.delete_keys` (`cinder/api/contrib/qos_specs_manage.py:204`) | `member_actions` 见 `:398`；admin_api |
| `os-volume-type-access` | `types/{type_id}/os-volume-type-access` | GET | `VolumeTypeAccessController.index` (`cinder/api/contrib/volume_type_access.py:45`) | `volume_type_access` admin_or_owner（`:47`、`etc/cinder/policy.json:42`）；资源 `:143`，父资源 `type` `:147` |
| `os-volume-type-access` | `types/{id}` / `types` / `types/detail` / `types`（响应注入） | GET/POST | `VolumeTypeActionController.show` (`cinder/api/contrib/volume_type_access.py:78`)、`VolumeTypeActionController.index` (`:85`)、`VolumeTypeActionController.detail` (`:94`)、`VolumeTypeActionController.create` (`:103`) | `soft_authorize` 注入项目可见性（`:80`/`:87`/`:96`/`:105`）；注入 `types` `:152` |
| `os-volume-type-access` | `types/{id}/action` · `addProjectAccess` | POST | `VolumeTypeActionController._addProjectAccess` (`cinder/api/contrib/volume_type_access.py:111`) | `addProjectAccess` admin_api（`:113`、`etc/cinder/policy.json:43`） |
| `os-volume-type-access` | `types/{id}/action` · `removeProjectAccess` | POST | `VolumeTypeActionController._removeProjectAccess` (`cinder/api/contrib/volume_type_access.py:125`) | `removeProjectAccess` admin_api（`:127`、`etc/cinder/policy.json:44`） |
| `encryption`（alias `os-volume-type-encryption`） | `types/{type_id}/encryption` | GET | `VolumeTypeEncryptionController.index` (`cinder/api/contrib/volume_type_encryption.py:84`) | `volume_type_encryption` admin_api（`:87`、`etc/cinder/policy.json:45`）；资源 `:181` |
| `encryption` | `types/{type_id}/encryption` | POST | `VolumeTypeEncryptionController.create` (`cinder/api/contrib/volume_type_encryption.py:91`) | admin_api（`:94`） |
| `encryption` | `types/{type_id}/encryption/{id}` | PUT | `VolumeTypeEncryptionController.update` (`cinder/api/contrib/volume_type_encryption.py:118`) | admin_api（`:121`） |
| `encryption` | `types/{type_id}/encryption/{id}` | GET | `VolumeTypeEncryptionController.show` (`cinder/api/contrib/volume_type_encryption.py:145`) | admin_api（`:148`） |
| `encryption` | `types/{type_id}/encryption/{id}` | DELETE | `VolumeTypeEncryptionController.delete` (`cinder/api/contrib/volume_type_encryption.py:159`) | admin_api（`:162`） |
| `os-used-limits` | `limits`（响应 `os-used-limits` 注入） | GET | `UsedLimitsController.index` (`cinder/api/contrib/used_limits.py:27`) | `authorize` `:29`；非 admin 在 3.38+ 受限（`:35`）；注入 `limits` `:66` |

## 6. 备份、传输、纳管与属性增强端点

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `backups` | `backups` | GET | `BackupsController.index` (`cinder/api/contrib/backups.py:70`) | `backup:get_all` admin_or_owner（`etc/cinder/policy.json:101`）；描述符 `:261`、alias `:265`、资源 `:268` |
| `backups` | `backups/detail` | GET | `BackupsController.detail` (`cinder/api/contrib/backups.py:74`) | `collection_actions` 见 `:270` |
| `backups` | `backups/{id}` | GET | `BackupsController.show` (`cinder/api/contrib/backups.py:45`) | `backup:get` admin_or_owner（`etc/cinder/policy.json:100`） |
| `backups` | `backups` | POST | `BackupsController.create` (`cinder/api/contrib/backups.py:130`) | `202` Accepted（`:129`）；`backup:create` 空规则（`etc/cinder/policy.json:98`） |
| `backups` | `backups/{id}` | DELETE | `BackupsController.delete` (`cinder/api/contrib/backups.py:57`) | `202` Accepted（`:56`）；`backup:delete` admin_or_owner（`etc/cinder/policy.json:99`） |
| `backups` | `backups/{id}/restore` | POST | `BackupsController.restore` (`cinder/api/contrib/backups.py:179`) | `202` Accepted（`:178`）；`backup:restore` admin_or_owner（`etc/cinder/policy.json:102`） |
| `backups` | `backups/{id}/export_record` | GET | `BackupsController.export_record` (`cinder/api/contrib/backups.py:213`) | `backup:backup-export` admin_api（`etc/cinder/policy.json:103`） |
| `backups` | `backups/import_record` | POST | `BackupsController.import_record` (`cinder/api/contrib/backups.py:230`) | `201` Created（`:229`）；`backup:backup-import` admin_api（`etc/cinder/policy.json:104`） |
| `os-volume-transfer` | `os-volume-transfer` | GET | `VolumeTransferController.index` (`cinder/api/contrib/volume_transfer.py:50`) | `volume:get_all_transfers` admin_or_owner（`etc/cinder/policy.json:92`）；描述符 `:154`、alias `:158`、资源 `:161` |
| `os-volume-transfer` | `os-volume-transfer/detail` | GET | `VolumeTransferController.detail` (`cinder/api/contrib/volume_transfer.py:54`) | `collection_actions` 见 `:164` |
| `os-volume-transfer` | `os-volume-transfer/{id}` | GET | `VolumeTransferController.show` (`cinder/api/contrib/volume_transfer.py:41`) | `volume:get_transfer` admin_or_owner（`etc/cinder/policy.json:91`） |
| `os-volume-transfer` | `os-volume-transfer` | POST | `VolumeTransferController.create` (`cinder/api/contrib/volume_transfer.py:77`) | `202` Accepted（`:76`）；`volume:create_transfer` admin_or_owner（`etc/cinder/policy.json:88`） |
| `os-volume-transfer` | `os-volume-transfer/{id}/accept` | POST | `VolumeTransferController.accept` (`cinder/api/contrib/volume_transfer.py:112`) | `202` Accepted（`:111`）；`volume:accept_transfer` 空规则（`etc/cinder/policy.json:89`） |
| `os-volume-transfer` | `os-volume-transfer/{id}` | DELETE | `VolumeTransferController.delete` (`cinder/api/contrib/volume_transfer.py:143`) | `volume:delete_transfer` admin_or_owner（`etc/cinder/policy.json:90`） |
| `os-volume-manage` | `os-volume-manage` | GET | `VolumeManageController.index` (`cinder/api/contrib/volume_manage.py:153`) | `list_manageable` admin_api（`:155`、`etc/cinder/policy.json:84`）；描述符 `:171`、alias `:175` |
| `os-volume-manage` | `os-volume-manage/detail` | GET | `VolumeManageController.detail` (`cinder/api/contrib/volume_manage.py:162`) | admin_api |
| `os-volume-manage` | `os-volume-manage` | POST | `VolumeManageController.create` (`cinder/api/contrib/volume_manage.py:47`) | `202` Accepted（`:46`）；`volume_manage` admin_api（`etc/cinder/policy.json:82`） |
| `os-volume-unmanage` | `volumes/{id}/action` · `os-unmanage` | POST | `VolumeUnmanageController.unmanage` (`cinder/api/contrib/volume_unmanage.py:34`) | `202` Accepted（`:32`）；admin_api（`:50`、`etc/cinder/policy.json:83`）；注入 `volumes` `:67` |
| `os-snapshot-manage` | `os-snapshot-manage` | GET | `SnapshotManageController.index` (`cinder/api/contrib/snapshot_manage.py:130`) | `list_manageable` admin_api（`etc/cinder/policy.json:115`）；描述符 `:148`、alias `:152` |
| `os-snapshot-manage` | `os-snapshot-manage/detail` | GET | `SnapshotManageController.detail` (`cinder/api/contrib/snapshot_manage.py:139`) | admin_api |
| `os-snapshot-manage` | `os-snapshot-manage` | POST | `SnapshotManageController.create` (`cinder/api/contrib/snapshot_manage.py:45`) | `202` Accepted（`:44`）；`snapshot_manage` admin_api（`etc/cinder/policy.json:113`） |
| `os-snapshot-unmanage` | `snapshots/{id}/action` · `os-unmanage` | POST | `SnapshotUnmanageController.unmanage` (`cinder/api/contrib/snapshot_unmanage.py:36`) | `202` Accepted（`:34`）；admin_api（`:49`、`etc/cinder/policy.json:114`）；注入 `snapshots` `:70` |
| `os-vol-image-meta` | `volumes/{id}` / `volumes/detail` | GET | `VolumeImageMetadataController.show` (`cinder/api/contrib/volume_image_metadata.py:73`)、`VolumeImageMetadataController.detail` (`:79`) | `volume_image_metadata` admin_or_owner（`:75/:81`、`etc/cinder/policy.json:48`）；注入 `volumes` `:162` |
| `os-vol-image-meta` | `volumes/{id}/action` · `os-set_image_metadata` | POST | `VolumeImageMetadataController.create` (`cinder/api/contrib/volume_image_metadata.py:88`) | `@wsgi.action` `:87`；admin_or_owner（`:90`） |
| `os-vol-image-meta` | `volumes/{id}/action` · `os-show_image_metadata` | POST | `VolumeImageMetadataController.index` (`cinder/api/contrib/volume_image_metadata.py:125`) | `@wsgi.action` `:124` |
| `os-vol-image-meta` | `volumes/{id}/action` · `os-unset_image_metadata` | POST | `VolumeImageMetadataController.delete` (`cinder/api/contrib/volume_image_metadata.py:130`) | `@wsgi.action` `:129`；admin_or_owner（`:133`） |
| `os-extended-snapshot-attributes` | `snapshots/{id}` / `snapshots/detail` | GET | `ExtendedSnapshotAttributesController.show` (`cinder/api/contrib/extended_snapshot_attributes.py:34`)、`ExtendedSnapshotAttributesController.detail` (`:42`) | `extended_snapshot_attributes` admin_or_owner（`:36/:44`、`etc/cinder/policy.json:47`）；注入 `snapshots` `:57` |
| `os-vol-host-attr` | `volumes/{id}` / `volumes/detail` | GET | `VolumeHostAttributeController.show` (`cinder/api/contrib/volume_host_attribute.py:30`)、`VolumeHostAttributeController.detail` (`:37`) | `volume_host_attribute` admin_api（`:32/:39`、`etc/cinder/policy.json:75`）；注入 `volumes` `:51` |
| `os-vol-tenant-attr` | `volumes/{id}` / `volumes/detail` | GET | `VolumeTenantAttributeController.show` (`cinder/api/contrib/volume_tenant_attribute.py:30`)、`VolumeTenantAttributeController.detail` (`:37`) | `volume_tenant_attribute` admin_or_owner（`:32/:39`、`etc/cinder/policy.json:76`）；注入 `volumes` `:51` |
| `os-vol-mig-status-attr` | `volumes/{id}` / `volumes/detail` | GET | `VolumeMigStatusAttributeController.show` (`cinder/api/contrib/volume_mig_status_attribute.py:31`)、`VolumeMigStatusAttributeController.detail` (`:37`) | `volume_mig_status_attribute` admin_api（`:33/:39`、`etc/cinder/policy.json:77`）；注入 `volumes` `:51` |
| `os-volume-encryption-metadata` | `volumes/{volume_id}/encryption` | GET | `VolumeEncryptionMetadataController.index` (`cinder/api/contrib/volume_encryption_metadata.py:29`) | `volume_encryption_metadata` admin_or_owner（`:32`、`etc/cinder/policy.json:46`）；资源名为 `encryption` `:53` |
| `os-volume-encryption-metadata` | `volumes/{volume_id}/encryption/{id}` | GET | `VolumeEncryptionMetadataController.show` (`cinder/api/contrib/volume_encryption_metadata.py:35`) | admin_or_owner；描述符 `:44`、alias `:48` |
| `OS-SCH-HNT` | `volumes`（创建请求注入 scheduler_hints） | POST | `SchedulerHintsController.create` (`cinder/api/contrib/scheduler_hints.py:39`) | `scheduler_hints` 提取见 `:25`；注入 `volumes` `:54` |
| `cgsnapshots` | `cgsnapshots` | GET | `CgsnapshotsController.index` (`cinder/api/contrib/cgsnapshots.py:75`) | `consistencygroup:get_all_cgsnapshots`（`etc/cinder/policy.json:126`）；描述符 `:152`、资源 `:159` |
| `cgsnapshots` | `cgsnapshots/detail` | GET | `CgsnapshotsController.detail` (`cinder/api/contrib/cgsnapshots.py:79`) | `collection_actions` 见 `:161` |
| `cgsnapshots` | `cgsnapshots/{id}` | GET | `CgsnapshotsController.show` (`cinder/api/contrib/cgsnapshots.py:44`) | `consistencygroup:get_cgsnapshot`（`etc/cinder/policy.json:125`） |
| `cgsnapshots` | `cgsnapshots` | POST | `CgsnapshotsController.create` (`cinder/api/contrib/cgsnapshots.py:113`) | `202` Accepted（`:112`）；`consistencygroup:create_cgsnapshot`（`etc/cinder/policy.json:123`） |
| `cgsnapshots` | `cgsnapshots/{id}` | DELETE | `CgsnapshotsController.delete` (`cinder/api/contrib/cgsnapshots.py:54`) | `consistencygroup:delete_cgsnapshot`（`etc/cinder/policy.json:124`） |
| `consistencygroups` | `consistencygroups` | GET | `ConsistencyGroupsController.index` (`cinder/api/contrib/consistencygroups.py:87`) | `consistencygroup:get_all`（`etc/cinder/policy.json:121`）；描述符 `:293`、资源 `:300` |
| `consistencygroups` | `consistencygroups/detail` | GET | `ConsistencyGroupsController.detail` (`cinder/api/contrib/consistencygroups.py:91`) | admin_or_owner |
| `consistencygroups` | `consistencygroups/{id}` | GET | `ConsistencyGroupsController.show` (`cinder/api/contrib/consistencygroups.py:46`) | `consistencygroup:get`（`etc/cinder/policy.json:120`） |
| `consistencygroups` | `consistencygroups` | POST | `ConsistencyGroupsController.create` (`cinder/api/contrib/consistencygroups.py:131`) | `202` Accepted（`:130`）；`create` policy check `:159` |
| `consistencygroups` | `consistencygroups/{id}` | PUT | `ConsistencyGroupsController.update` (`cinder/api/contrib/consistencygroups.py:254`) | `admin_or_owner`；`_check_update_parameters` `:231` |
| `consistencygroups` | `consistencygroups/{id}` | DELETE | `ConsistencyGroupsController.delete` (`cinder/api/contrib/consistencygroups.py:56`) | `delete` policy check `:79` |
| `consistencygroups` | `consistencygroups/{id}/action`（创建/删除 cgsnapshot） | POST | `@wsgi.response` 注册于 `cinder/api/contrib/consistencygroups.py:175`；`check_policy` 见 `:219` | `202` Accepted（`:175`） |
| `os-image-create` | 无独立路由（v1 创建卷请求的能力声明） | — | `Image_create` (`cinder/api/contrib/image_create.py:23`)、alias `"os-image-create"` (`:27`) | 纯 `ExtensionDescriptor`，不含 controller/resource |
| `os-extended-services` | 无独立路由（`os-services` 响应的 `disabled_reason` 增强） | — | `Extended_services` (`cinder/api/contrib/extended_services.py:18`)、alias `"os-extended-services"` (`:22`) | 纯 `ExtensionDescriptor`；由 `ServiceController.update` 的 `ext_mgr.is_loaded` 分支激活（`cinder/api/contrib/services.py:226`） |

## 7. v3 组、组快照、组类型、消息与限制端点

由 `cinder/api/v3/router.py:79`–`:124` 注册，控制器均为 v3 核心资源（非 contrib 扩展），但同属管理面入口。

| 扩展名 | 路由/Action | 方法 | Handler 符号与源码锚点 | 权限/备注 |
|---|---|---|---|---|
| `groups` | `groups` | GET | `GroupsController.index` (`cinder/api/v3/groups.py:154`) | `group:get_all` admin_or_owner（`etc/cinder/policy.json:137`） |
| `groups` | `groups/detail` | GET | `GroupsController.detail` (`cinder/api/v3/groups.py:159`) | admin_or_owner；路由 `cinder/api/v3/router.py:90` |
| `groups` | `groups/{id}` | GET | `GroupsController.show` (`cinder/api/v3/groups.py:57`) | `group:get` admin_or_owner（`etc/cinder/policy.json:136`） |
| `groups` | `groups` | POST | `GroupsController.create` (`cinder/api/v3/groups.py:202`) | `202` Accepted（`:201`）；`group:create` 空规则（`etc/cinder/policy.json:133`） |
| `groups` | `groups/{id}` | PUT | `GroupsController.update` (`cinder/api/v3/groups.py:312`) | `group:update` admin_or_owner（`etc/cinder/policy.json:135`） |
| `groups` | `groups/{id}/action` · `reset_status` | POST | `GroupsController.reset_status` (`cinder/api/v3/groups.py:73`) | `group:reset_status` admin_api（`etc/cinder/policy.json:145`） |
| `groups` | `groups/{id}/action` · `delete` | POST | `GroupsController.delete_group` (`cinder/api/v3/groups.py:114`) | `group:delete` admin_or_owner（`etc/cinder/policy.json:134`） |
| `groups` | `groups/action` · `create-from-src` | POST | `GroupsController.create_from_src` (`cinder/api/v3/groups.py:249`) | `202` Accepted（`:248`）；路由 `cinder/api/v3/router.py:100` |
| `groups` | `groups/{id}/action` · `enable_replication` | POST | `GroupsController.enable_replication` (`cinder/api/v3/groups.py:378`) | `group:enable_replication` admin_or_owner（`etc/cinder/policy.json:147`） |
| `groups` | `groups/{id}/action` · `disable_replication` | POST | `GroupsController.disable_replication` (`cinder/api/v3/groups.py:402`) | admin_or_owner（`etc/cinder/policy.json:148`） |
| `groups` | `groups/{id}/action` · `failover_replication` | POST | `GroupsController.failover_replication` (`cinder/api/v3/groups.py:426`) | admin_or_owner（`etc/cinder/policy.json:149`） |
| `groups` | `groups/{id}/action` · `list_replication_targets` | POST | `GroupsController.list_replication_targets` (`cinder/api/v3/groups.py:462`) | admin_or_owner（`etc/cinder/policy.json:150`） |
| `group_snapshots` | `group_snapshots` | GET | `GroupSnapshotsController.index` (`cinder/api/v3/group_snapshots.py:97`) | `group:get_all_group_snapshots` admin_or_owner（`etc/cinder/policy.json:143`） |
| `group_snapshots` | `group_snapshots/detail` | GET | `GroupSnapshotsController.detail` (`cinder/api/v3/group_snapshots.py:102`) | admin_or_owner；路由 `cinder/api/v3/router.py:106` |
| `group_snapshots` | `group_snapshots/{id}` | GET | `GroupSnapshotsController.show` (`cinder/api/v3/group_snapshots.py:56`) | `group:get_group_snapshot` admin_or_owner（`etc/cinder/policy.json:142`） |
| `group_snapshots` | `group_snapshots` | POST | `GroupSnapshotsController.create` (`cinder/api/v3/group_snapshots.py:150`) | `202` Accepted（`:149`）；`group:create_group_snapshot` 空规则（`etc/cinder/policy.json:139`） |
| `group_snapshots` | `group_snapshots/{id}` | DELETE | `GroupSnapshotsController.delete` (`cinder/api/v3/group_snapshots.py:70`) | `group:delete_group_snapshot` admin_or_owner（`etc/cinder/policy.json:140`） |
| `group_snapshots` | `group_snapshots/{id}/action` · `reset_status` | POST | `GroupSnapshotsController.reset_status` (`cinder/api/v3/group_snapshots.py:187`) | `group:reset_group_snapshot_status` admin_api（`etc/cinder/policy.json:144`）；路由 `cinder/api/v3/router.py:111` |
| `group_types` | `group_types` | GET | `GroupTypesController.index` (`cinder/api/v3/group_types.py:190`) | `group:group_types_manage` admin_api（`:39`、`etc/cinder/policy.json:128`） |
| `group_types` | `group_types/{id}` | GET | `GroupTypesController.show` (`cinder/api/v3/group_types.py:197`) | admin_api |
| `group_types` | `group_types` | POST | `GroupTypesController.create` (`cinder/api/v3/group_types.py:60`) | `202` Accepted（`:59`）；admin_api（`:63`） |
| `group_types` | `group_types/{id}` | PUT | `GroupTypesController.update` (`cinder/api/v3/group_types.py:107`) | admin_api（`:110`） |
| `group_types` | `group_types/{id}` | DELETE | `GroupTypesController.delete` (`cinder/api/v3/group_types.py:167`) | admin_api（`:170`）；路由 `cinder/api/v3/router.py:79` |
| `group_specs` | `group_types/{group_type_id}/group_specs` | GET | `GroupTypeSpecsController.index` (`cinder/api/v3/group_specs.py:55`) | `group:group_types_specs` admin_api（`:34`、`etc/cinder/policy.json:129`）；父资源见 `cinder/api/v3/router.py:84` |
| `group_specs` | `group_types/{group_type_id}/group_specs` | POST | `GroupTypeSpecsController.create` (`cinder/api/v3/group_specs.py:64`) | `202` Accepted（`:63`）；admin_api（`:66`） |
| `group_specs` | `group_types/{group_type_id}/group_specs/{id}` | GET | `GroupTypeSpecsController.show` (`cinder/api/v3/group_specs.py:112`) | admin_api（`:115`） |
| `group_specs` | `group_types/{group_type_id}/group_specs/{id}` | PUT | `GroupTypeSpecsController.update` (`cinder/api/v3/group_specs.py:84`) | admin_api（`:86`） |
| `group_specs` | `group_types/{group_type_id}/group_specs/{id}` | DELETE | `GroupTypeSpecsController.delete` (`cinder/api/v3/group_specs.py:127`) | admin_api（`:130`） |
| `messages` | `messages` | GET | `MessagesController.index` (`cinder/api/v3/messages.py:91`) | `message:get_all` admin_or_owner（`:95`、`etc/cinder/policy.json:155`）；路由 `cinder/api/v3/router.py:64` |
| `messages` | `messages/{id}` | GET | `MessagesController.show` (`cinder/api/v3/messages.py:66`) | `message:get` admin_or_owner（`:73`、`etc/cinder/policy.json:154`） |
| `messages` | `messages/{id}` | DELETE | `MessagesController.delete` (`cinder/api/v3/messages.py:79`) | `message:delete` admin_or_owner（`:85`、`etc/cinder/policy.json:153`）；`check_policy` 见 `:31` |
| `limits` | `limits` | GET | `LimitsController.index` (`cinder/api/v3/limits.py:27`) | 继承 `cinder/api/v2/limits.py` 的 `LimitsController`（`cinder/api/v3/limits.py:24`）；路由 `cinder/api/v3/router.py:122` |

## 8. 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 联动修改链 | 隐式陷阱 |
|---|---|---|
| 新增 contrib 扩展 | `cinder/api/contrib/<module>.py` 定义 `ExtensionDescriptor` + `alias` + `get_resources`/`get_controller_extensions` → `cinder/api/extensions.py:252` 自动扫描 → `etc/cinder/policy.json` 增规则 → 本页第 2–7 节对应表增行 | 模块名首字母大写即类名（`cinder/api/extensions.py:279`）；`resource_common_manage.py` 在跳过清单（`cinder/api/extensions.py:34`）；alias 重复会抛 `exception.Error`（`cinder/api/extensions.py:143`） |
| 新增动作型端点 | `@wsgi.action` 装饰（`cinder/api/contrib/volume_actions.py:57`）→ `authorize` 调用的 action 字符串（`cinder/api/contrib/volume_actions.py:242`）→ `etc/cinder/policy.json:72` → `../error-codes.md` 的错误码映射 | `@wsgi.response(202)` 不改 `action` 名；`action` body 键名须与装饰器参数逐字一致，否则落到 400 |
| 调整 microversion 分支 | `req.api_version_request.matches(...)`（如 `cinder/api/contrib/services.py:224`、`:243`、`:245`）→ `cinder/api/v3/workers.py:101` → 本页「权限/备注」列的版本标注 | 版本守卫只影响分支走向，不改变已注册路由；遗漏会导致旧客户端误用新行为 |
| 修改 admin 策略 | `etc/cinder/policy.json:62`–`:70`、`:78`–`:86` → `AdminController.authorize`（`cinder/api/contrib/admin_actions.py:80`）→ 本页第 2 节 9 行 | `SnapshotAdminController`/`BackupAdminController` 继承基类动作，策略键分别独立（`etc/cinder/policy.json:63`/`:64`），只改一处会留越权缺口 |
| 新增 v3 管理资源 | `cinder/api/v3/<module>.py` 的 `Controller` + `create_resource()` → `cinder/api/v3/router.py:50` 的 `mapper.resource` → `etc/cinder/policy.json` → 本页第 7 节 | `mapper.resource` 的 `member={'action':'POST'}` 决定 `/{id}/action` 可用性（`cinder/api/v3/router.py:94`）；缺此项 `@wsgi.action` 不可达 |

验证命令（仅校验源码锚点未漂移，不改动业务代码）：

```sh
grep -rnE 'class .*Controller|@wsgi\.action|_actions = ' cinder/api/contrib cinder/api/v3 --include='*.py'
grep -n 'osapi_volume_extension\|FILES_TO_SKIP' cinder/common/config.py cinder/api/extensions.py
```

共 34 个 contrib 模块（33 个 `ExtensionDescriptor` + 1 个公共函数模块）、9 个 v3 管理型资源控制器，合计 157 行端点清单已在上表逐项锚定；关联协议约定见 [入向接口契约全集](../api-reference.md)，错误映射见 [错误码契约](../error-codes.md)，服务装配见 [API 服务架构](../../architecture/api-service.md)。
