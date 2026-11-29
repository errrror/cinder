---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [cinder/volume/api.py, cinder/scheduler/filter_scheduler.py, cinder/scheduler/rpcapi.py, cinder/volume/manager.py, cinder/volume/rpcapi.py, cinder/volume/flows/api/create_volume.py, cinder/image/glance.py, cinder/compute/nova.py]
symbols: [API.create, API.attach, API.initialize_connection, API.copy_volume_to_image, API._extend, EntryCreateTask.execute, VolumeCastTask._cast_create_volume, FilterScheduler.populate_filter_properties, FilterScheduler.schedule_create_volume, FilterScheduler._post_select_populate_filter_properties, VolumeManager.create_volume, VolumeManager.initialize_connection, VolumeManager.extend_volume, VolumeAPI.create_volume, VolumeAPI.attach_volume, VolumeAPI.initialize_connection, VolumeAPI.extend_volume, VolumeAPI.copy_volume_to_image, SchedulerRPCAPI.create_volume, SchedulerRPCAPI.extend_volume, _create_glance_client, GlanceImageService.detail, GlanceImageService._extract_query_params, nova.API._get_volume_extended_event, nova.API._send_events, nova.API.extend_volume]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/glance.md, integrations/downstream/nova.md, integrations/downstream/key-manager.md]
---

# 上下游参数组装与字段映射矩阵

面向「上游入参加字段 → 中间转换/校验 → 下游请求字典键」以及「下游返回键 → 回填本仓对象/上游出参」两类改动，精确固化四个核心场景的字段变形链。所有字典键均取自源码字面，路径相对仓库根。下游系统的完整契约另见 [Glance 下游契约](downstream/glance.md)、[KeyManager 下游契约](downstream/key-manager.md) 与 [集成总览](index.md)。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Action / 路由 / 任务） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| 创建卷（含 `image_id` / `snapshot` 源） | `API.create` (`cinder/volume/api.py:218-366`) | `1. check_policy('create_from_image' if image_id else 'create')` → `2. list_availability_zones(enable_cache=True)` → `3. utils.check_metadata_properties(metadata)` → `4. create_volume.get_flow(...)` → `5. EntryCreateTask.execute`（写 DB、`volume_properties`）→ `6. VolumeCastTask._cast_create_volume` → `7. [if 无 source_ref] scheduler_rpcapi.create_volume` / `[else] volume_rpcapi.create_volume(allow_reschedule=False)` → `8. FilterScheduler.schedule_create_volume` → `9. volume_rpcapi.create_volume(allow_reschedule=True)` → `10. VolumeManager.create_volume` | `source_replica` 直接 `InvalidInput`（`:229-233`）；`size` 非整型或 ≤0 中止（`:244-249`）；`cgsnapshot/source_cg/group_snapshot/source_group` 存在时不注入 rpcapi（`:328-335`）；`NoValidBackend` 抛错（filter_scheduler `:92-94`） |
| 挂载卷 | `API.attach` (`cinder/volume/api.py:728-753`) | `1. [if status=='maintenance'] raise InvalidVolume` → `2. update_volume_admin_metadata(context.elevated(), volume, {'readonly': 'False'}, update=False)` → `3. [if readonly=='True' and mode!='ro'] raise InvalidVolumeAttachMode` → `4. volume_rpcapi.attach_volume` → `5. VolumeAPI.attach_volume` → `cctxt.call('attach_volume')` | 维护态与只读冲突均在 RPC 前短路；RPC 版本 <3.3 时 `msg_args.pop('volume')`（rpcapi `:205-206`） |
| 初始化连接 | `API.initialize_connection` (`cinder/volume/api.py:769-782`) | `1. [if status=='maintenance'] raise InvalidVolume` → `2. volume_rpcapi.initialize_connection` → `3. VolumeAPI.initialize_connection` → `4. VolumeManager.initialize_connection`：`require_driver_initialized` → `driver.validate_connector` → `driver.create_export` → `volume.update(model_update)+save` → `driver.initialize_connection` → `_parse_connection_options` | `InvalidConnectorException` 转 `InvalidInput`（manager `:1641-1642`）；export/initialize 失败回滚 `driver.remove_export`（`:1664`、`:1676`） |
| 扩容并通知 Nova | `API.extend` / `API.extend_attached_volume` (`cinder/volume/api.py:1401-1409`) | `1. API._extend`（组装 `request_spec`）→ `2. scheduler_rpcapi.extend_volume` → `3. VolumeAPI.extend_volume` → `4. VolumeManager.extend_volume`：`driver.extend_volume` → `QUOTAS.commit` → `volume.update(size/status)` → `5. [if in-use] nova.API.extend_volume` → `6. nova.API._send_events` → `nova.server_external_events.create(events)` | 驱动失败回滚配额并置 `error_extending`（manager `:2534-2545`）；仅 `orig_volume_status=='in-use'` 才通知 Nova（`:2558-2562`） |
| 上传卷到 Glance 镜像 | `API.copy_volume_to_image` (`cinder/volume/api.py:1229-1288`) | `1. [if force and !enable_force_upload] force=False` → `2. volume.conditional_update` → `3. image_service._translate_to_glance(metadata)` → `4. image_service.create`（`_create_glance_client` 拼装 client params）→ `5. volume_rpcapi.copy_volume_to_image` → `6. [失败] conditional_update 回滚 status` | 状态不满足预期抛 `InvalidVolume`（`:1244-1248`）；Glance `create` 失败回滚 `previous_status`（`:1270-1277`） |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景 A：创建卷（`image_id` / `snapshot` 源）

#### A1. 上游入参字段 → 下游请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `size` (`int`/`str`) | `strutils.is_int_like` 且 `int(size)>0`，否则 `InvalidInput` | `create_what` 任务流 | `create_what['raw_size']` | `cinder/volume/api.py:244-249,308` |
| `name` / `description` | 无校验，重命名注入 DB 属性 | `EntryCreateTask.execute` | `volume_properties['display_name']` / `['display_description']` | `cinder/volume/flows/api/create_volume.py:542-543` |
| `metadata` (`dict`) | `metadata or {}` 默认空字典；`utils.check_metadata_properties` 校验 | `create_what` → `RequestSpec` | `create_what['metadata']`、`request_spec['volume_properties']['metadata']` | `cinder/volume/api.py:304,314`；`cinder/scheduler/filter_scheduler.py:62` |
| `availability_zone` (`str`) | 与 `list_availability_zones` 结果、`CONF.storage_availability_zone` 合并为集合校验 | `create_what` → 调度 | `create_what['raw_availability_zone']`、`filter_properties['availability_zone']` | `cinder/volume/api.py:299-302,315`；`cinder/scheduler/filter_scheduler.py:60` |
| `image_id` (`str`) | 触发 `create_from_image` 策略；无 source_ref 时透传调度 | `SchedulerRPCAPI.create_volume` | `msg_args['image_id']`、`request_spec['image_id']` | `cinder/volume/api.py:226,312`；`cinder/scheduler/rpcapi.py:98-100` |
| `snapshot` (`Snapshot`) | 与 `volume_type.id` 比对，`_retype_is_possible` 兜底 | `VolumeCastTask._cast_create_volume` | `request_spec['snapshot_id']`、`msg_args['snapshot_id']` | `cinder/volume/api.py:286-294`；`cinder/volume/flows/api/create_volume.py:734,771` |
| `source_volume` (`Volume`) | 类型不兼容时 `_retype_is_possible` 校验 | `VolumeCastTask` 分支 | `request_spec['source_volid']` | `cinder/volume/api.py:275-284`；`cinder/volume/flows/api/create_volume.py:732,762` |
| `volume_type` (`VolumeType`) | `cg_voltypeids`/`vol_type_ids` 成员校验 | `EntryCreateTask` | `request_spec['volume_type']`、`['volume_type_id']` | `cinder/volume/api.py:251-273`；`cinder/volume/flows/api/create_volume.py:487-488` |
| `scheduler_hints` (`dict`) | 非空才注入 | `SchedulerRPCAPI.create_volume` | `filter_properties['scheduler_hints']` | `cinder/volume/flows/api/create_volume.py:799-801` |
| *(上下文隐式注入)* | `context.user_id/project_id` 写入 DB 实体 | `EntryCreateTask.execute` | `volume_properties['user_id']`、`['project_id']`、`filter_properties['user_id']` | `cinder/volume/flows/api/create_volume.py:536-537`；`cinder/scheduler/filter_scheduler.py:61` |
| *(调度后置注入)* | `_schedule` 选出 backend 后写 retry 记录，剔除不可序列化上下文 | `VolumeAPI.create_volume` | `filter_properties['retry']['hosts'/'backends']`；`filter_properties.pop('context')` | `cinder/scheduler/filter_scheduler.py:102-106,193-208` |

RPC 出口字面字典：`cinder/scheduler/rpcapi.py:98-101` 的 `msg_args = {'snapshot_id', 'image_id', 'request_spec', 'filter_properties', 'volume'}`；`cinder/volume/rpcapi.py:163-167` 的 `cast(..., request_spec=..., filter_properties=..., allow_reschedule=..., volume=...)`。

#### A2. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `flow_engine.storage.fetch('volume')` (`Volume`) | 取任务流产物 | `API.create` 返回值 `vref` | `cinder/volume/api.py:353,361` |
| `flow_engine.storage.fetch('refresh_az')` (`bool`) | 为真时强制刷新 AZ 缓存 | `list_availability_zones(enable_cache=True, refresh_cache=True)` | `cinder/volume/api.py:356-358` |
| `driver.volume_update_db(...)` → `updated_volume` | 无候选 backend 抛 `NoValidBackend` | `volume_rpcapi.create_volume(volume=updated_volume)` | `cinder/scheduler/filter_scheduler.py:99-110` |
| `VolumeManager.create_volume` → `volume.id` (`str`) | 流失败由 taskflow revert 并抛异常 | RPC cast 端不等待返回 | `cinder/volume/manager.py:670` |

### 场景 B：挂载 / 初始化连接

#### B1. 上游入参字段 → 下游请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `volume` (`Volume`) | 取 `volume.id` 并携带对象（受 RPC 版本门禁） | `VolumeAPI.attach_volume` | `msg_args['volume_id']`、`msg_args['volume']` | `cinder/volume/rpcapi.py:198-206` |
| `instance_uuid` (`str`) | 原样透传 | `VolumeAPI.attach_volume` | `msg_args['instance_uuid']` | `cinder/volume/rpcapi.py:199` |
| `host_name` / `mountpoint` (`str`) | 原样透传 | `VolumeAPI.attach_volume` | `msg_args['host_name']`、`msg_args['mountpoint']` | `cinder/volume/rpcapi.py:200-201` |
| `mode` (`str`) | 只读卷要求 `mode=='ro'` | `VolumeAPI.attach_volume` | `msg_args['mode']` | `cinder/volume/api.py:741-743`；`cinder/volume/rpcapi.py:202` |
| *(管理员元数据注入)* | `update=False` 只读取不落库 | `API.attach` | `{'readonly': 'False'}` | `cinder/volume/api.py:737-740` |
| `connector` (`dict`) | 驱动侧 `validate_connector` 校验，文档约定含 `ip`、`initiator` | `VolumeManager.initialize_connection` | `connector['ip']`、`connector['initiator']`（由驱动读取） | `cinder/volume/manager.py:1602-1605,1640`；`cinder/volume/rpcapi.py:225-226` |

#### B2. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `driver.create_export(...)` → `model_update` (`dict`) | 非空才 `volume.update(model_update)` 并 `volume.save()`；失败 `remove_export` | `Volume` DB 行 | `cinder/volume/manager.py:1650-1667` |
| `driver.initialize_connection(...)` → `conn_info['driver_volume_type']`、`conn_info['data']` | `_parse_connection_options` 规范化；`data` 必须可 JSON 序列化 | `API.initialize_connection` 返回值 | `cinder/volume/manager.py:1618-1621,1670-1683`；`cinder/volume/api.py:777-782` |

### 场景 C：扩容通知 Nova

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `new_size` (`int`) | `request_spec` 内嵌；manager 侧 `size_increase = int(new_size) - volume.size` | `SchedulerRPCAPI.extend_volume` / `VolumeAPI.extend_volume` | `msg_args['new_size']` | `cinder/volume/api.py:1388-1395`；`cinder/scheduler/rpcapi.py:145-151`；`cinder/volume/manager.py:2530` |
| `volume` (`Volume`) | `volume_properties` 内嵌对象，`jsonutils.to_primitive` 序列化 | 调度与卷 RPC | `request_spec['volume_properties']`、`request_spec['volume_id']`、`msg_args['volume']` | `cinder/volume/api.py:1389-1391`；`cinder/scheduler/rpcapi.py:144-150` |
| `reservations` (`dict`) | 失败 `QUOTAS.rollback`，成功 `QUOTAS.commit` | 调度与卷 RPC | `msg_args['reservations']` | `cinder/scheduler/rpcapi.py:148`；`cinder/volume/manager.py:2544,2547` |
| `volume.volume_attachment[i].instance_uuid` (`str`) | 仅在 `in-use` 时收集为列表 | `nova.API.extend_volume` | `events[i]['server_uuid']`（来自 `_get_volume_extended_event`） | `cinder/volume/manager.py:2549-2562`；`cinder/compute/nova.py:173-176` |
| `volume.id` (`str`) | 作为事件 tag | `nova.API._send_events` | `events[i]['tag']`、`events[i]['name'] = 'volume-extended'` | `cinder/compute/nova.py:174-176,245-249` |
| *(API 版本硬编码)* | `api_version='2.51'` | `novaclient(context, privileged_user=True)` | `nova.server_external_events.create(events)` | `cinder/compute/nova.py:178-182,246` |

回填规则：Nova 返回 `response` 列表，逐项取 `event.get('code')`，`None` 记 `response_error=True`，`!=200` 仅告警，不抛异常（`cinder/compute/nova.py:188-203`）。卷侧 `volume.update({'size': int(new_size), 'status': orig_volume_status})` 在通知前落库（`cinder/volume/manager.py:2555-2562`）。

### 场景 D：上传镜像到 Glance

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `force` (`bool`) | `!CONF.enable_force_upload` 时置 `False`，影响 `expected['status']` | 本地状态机 | `expected['status'] = ('available','in-use') if force else 'available'` | `cinder/volume/api.py:1231-1241` |
| `volume.model.status` (`str`) | 写入 `previous_status` 供回滚 | 本地状态机 | `values['status']='uploading'`、`values['previous_status']` | `cinder/volume/api.py:1240-1243,1274-1277` |
| `metadata` (`dict`) | `_translate_to_glance` 转键；`CONF.glance_core_properties` 差集写入自定义属性 | `image_service.create` | `metadata['properties'][custom_prop]` | `cinder/volume/api.py:1251-1269` |
| `context.auth_token` (`str`) | `CONF.auth_strategy=='keystone'` 才注入 | `_create_glance_client` | `params['token']` | `cinder/image/glance.py:98-99` |
| `context.global_id` (`str`) | 无条件注入 | `_create_glance_client` | `params['global_request_id']` | `cinder/image/glance.py:103` |
| `CONF.glance_api_insecure` / `glance_api_ssl_compression` / `glance_ca_certificates_file` | `use_ssl=True` 才注入 | `_create_glance_client` | `params['insecure']`、`params['ssl_compression']`、`params['cacert']` | `cinder/image/glance.py:90-95` |
| `CONF.glance_request_timeout` | 非 `None` 才注入 | `_create_glance_client` | `params['timeout']` | `cinder/image/glance.py:100-101` |
| `filters` / `marker` / `limit` / `sort_key` / `sort_dir` | 白名单筛选；v1 注入 `is_public='none'` | `GlanceImageService.detail` | `_params[param]`、`_params['filters']['is_public']` | `cinder/image/glance.py:245-259`；`cinder/image/glance.py:228-239` |

回填规则：`image_service.create` 返回 `recv_metadata`，作为 `image_meta` 交给 `copy_volume_to_image` 的 `msg_args['image_meta']`（`cinder/volume/rpcapi.py:218-221`）；查询侧逐项经 `_is_image_available` 与 `_translate_from_glance` 转换后 Append 到 `_images`（`cinder/image/glance.py:236-241`）；API 最终响应字典键为 `id`、`updated_at`、`status`、`display_description`、`size`、`volume_type`（`cinder/volume/api.py:1283-1288`）。

## 3. 通用字典拼装模式（Dictionary Assembly Patterns）

- **任务流输入信封**：`create_what`（`cinder/volume/api.py:306-326`）—— 固定键集合 `context / raw_size / name / description / snapshot / image_id / raw_volume_type / metadata / raw_availability_zone / source_volume / scheduler_hints / key_manager / optional_args / consistencygroup / cgsnapshot / multiattach / group / group_snapshot / source_group`，其中 `optional_args = {'is_quota_committed': False}`；`key_manager` 直接注入任务流供加密卷使用（见 [KeyManager 下游契约](downstream/key-manager.md)）。
- **条件 RPC 门禁**：`sched_rpcapi`/`volume_rpcapi` 在 `cgsnapshot/source_cg/group_snapshot/source_group` 任一存在时置 `None`（`cinder/volume/api.py:328-335`）；`attach_volume`/`detach_volume` 在 RPC 版本不支持 3.3/3.4 时 `msg_args.pop('volume')`（`cinder/volume/rpcapi.py:205-206,213-216`）。
- **版本化序列化**：`SchedulerRPCAPI.extend_volume` 用 `jsonutils.to_primitive(request_spec)`（`cinder/scheduler/rpcapi.py:144`），`RequestSpec` 对象在 `VolumeCastTask.execute` 由 `objects.RequestSpec(**kwargs)` 构造（`cinder/volume/flows/api/create_volume.py:798`）；而 `create_volume` 路径直接透传对象（RPC 2.4+）。
- **客户端参数拼装**：`_create_glance_client` 按 `use_ssl`/`auth_strategy`/超时条件增量写 `params`，最后 `glanceclient.Client(str(version), endpoint, **params)`（`cinder/image/glance.py:85-104`）；Nova 侧 `novaclient(context, privileged_user=True, api_version=api_version)`（`cinder/compute/nova.py:179-180`）。
- **查询白名单过滤**：`_extract_query_params` 仅接受 `accepted_params` 中的键，v1 额外补 `filters.is_public='none'`（`cinder/image/glance.py:243-261`）。

## 4. 符号级条件调用树（Symbolic Call Tree）

```text
POST /volumes -> cinder/volume/api.py:218 API.create(context, size, image_id, snapshot, ...)
  ├─ [guard] :226 check_policy('create_from_image' if image_id else 'create')
  ├─ [guard] :244-249 size 非整型/<=0 -> InvalidInput
  ├─ [:306] create_what{raw_size, image_id, snapshot, metadata, raw_availability_zone, ...}
  ├─ [:336] create_volume.get_flow(db, image_service, availability_zones, create_what, sched_rpcapi, volume_rpcapi)
  ├─ cinder/volume/flows/api/create_volume.py:516 EntryCreateTask.execute -> volume_properties{display_name, display_description, user_id, project_id, ...}
  ├─ cinder/volume/flows/api/create_volume.py:790 VolumeCastTask.execute -> RequestSpec(**kwargs); filter_properties['scheduler_hints']
  ├─ [:730] _cast_create_volume
  │   ├─ [if CG/group] request_spec['CG_backend'|'group_backend'] = extract_host(...)
  │   ├─ [if no source_ref] cinder/scheduler/rpcapi.py:94 create_volume(msg_args{snapshot_id, image_id, request_spec, filter_properties, volume})
  │   └─ [else] cinder/volume/rpcapi.py:160 create_volume(allow_reschedule=False)
  ├─ cinder/scheduler/filter_scheduler.py:53 populate_filter_properties -> filter_properties{size, availability_zone, user_id, metadata, qos_specs}
  ├─ cinder/scheduler/filter_scheduler.py:89 schedule_create_volume -> volume_update_db -> :106 pop('context') -> :108 create_volume(allow_reschedule=True)
  └─ cinder/volume/manager.py:583 create_volume -> taskflow run -> coordination lock -> _update_allocated_capacity -> volume.id
POST /volumes/{id}/action:initialize_connection -> cinder/volume/api.py:769 API.initialize_connection
  └─ cinder/volume/rpcapi.py:223 call(connector=..., volume=...) -> cinder/volume/manager.py:1592
      ├─ driver.validate_connector -> driver.create_export -> volume.update(model_update)
      └─ driver.initialize_connection -> _parse_connection_options -> conn_info{driver_volume_type, data}
POST /volumes/{id}/action:os-extend -> cinder/volume/api.py:1401 API._extend -> request_spec{volume_properties, volume_type, volume_id}
  └─ cinder/volume/manager.py:2518 extend_volume -> driver.extend_volume -> QUOTAS.commit -> volume.update(size/status)
      └─ [if in-use] cinder/compute/nova.py:245 extend_volume -> _get_volume_extended_event{name, server_uuid, tag} -> _send_events
POST /volumes/{id}/action:os-volume_upload_image -> cinder/volume/api.py:1229 API.copy_volume_to_image
  ├─ conditional_update{status:'uploading', previous_status} -> _translate_to_glance(metadata) -> image_service.create
  ├─ cinder/image/glance.py:85 _create_glance_client(params{token, timeout, global_request_id, insecure, cacert, ssl_compression})
  └─ cinder/volume/rpcapi.py:218 cast(volume_id=..., image_meta=recv_metadata)
```

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增透传字段标准改动链**：入向校验 `cinder/volume/api.py:244-304` → 任务流输入 `cinder/volume/api.py:306-326` → `volume_properties`/`RequestSpec` 构造 `cinder/volume/flows/api/create_volume.py:482-496,798` → 调度过滤属性 `cinder/scheduler/filter_scheduler.py:53-63` → 调度 RPC 字典 `cinder/scheduler/rpcapi.py:98-101` → 卷 RPC 字典 `cinder/volume/rpcapi.py:160-167` → manager 消费 `cinder/volume/manager.py:583-670`。
- **下游字典改键联动**：`params`/`msg_args`/`filter_properties` 三处均为字面量字典，改键必须同步 `Glance`/`Nova`/`KeyManager` 契约页与对应 Mock 夹具；Glance 参数拼装见 `cinder/image/glance.py:85-104`，Nova 事件字典见 `cinder/compute/nova.py:173-176`。
- **隐式陷阱 1**：`create_what` 中的 `raw_*` 前缀字段（`raw_size`、`raw_volume_type`、`raw_availability_zone`）由任务流任务解包为正式字段，直接在 `RequestSpec` 中查找同名键会落空。
- **隐式陷阱 2**：`filter_properties['context']` 在调度后被显式弹出（`cinder/scheduler/filter_scheduler.py:106`），下游不可依赖该键；`retry` 键仅在重试上下文存在时才被 `_add_retry_backend` 追加（`:201-203`）。
- **隐式陷阱 3**：`attach`/`detach` 的 `msg_args['volume']` 受 RPC 版本门禁，老版本消费者拿不到完整对象，`volume_id` 才是稳定键。
- **隐式陷阱 4**：Nova `server_external_events.create` 的非 200 响应只记日志不抛错（`cinder/compute/nova.py:192-203`），扩容通知失败不会回滚已完成的卷扩容。
- **验证入口**：相关调度/卷行为回归用例位于 `cinder/tests/`（详见 [集成总览](index.md) 与 [调度器架构](../architecture/scheduler.md)），改动字典键后须同步更新断言所引用的字面键。
