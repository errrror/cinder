---
kind: workflow
scope: WF-02
status: draft
origin: generated
source_paths: [cinder/api/v3/attachments.py, cinder/api/contrib/volume_actions.py, cinder/volume/api.py, cinder/volume/manager.py, cinder/compute/nova.py, cinder/volume/targets/iscsi.py, cinder/volume/targets/scst.py, cinder/objects/volume.py, cinder/objects/volume_attachment.py, cinder/exception.py]
symbols: [AttachmentsController.create, AttachmentsController.update, AttachmentsController.delete, AttachmentsController.complete, API._attachment_reserve, API.reserve_volume, API.unreserve_volume, API.begin_detaching, API.roll_detaching, API.attach, API.detach, API.initialize_connection, API.terminate_connection, API.attachment_create, API.attachment_update, API.attachment_delete, VolumeManager.attach_volume, VolumeManager.detach_volume, VolumeManager.initialize_connection, VolumeManager.terminate_connection, VolumeManager._connection_create, VolumeManager.attachment_update, VolumeManager._connection_terminate, VolumeManager.attachment_delete, nova.API.extend_volume]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [integrations/downstream/nova.md, business/domain-models/index.md]
---

# WF-02 · 卷挂载与卸载（Attach / Detach Volume）

本流程覆盖两类入口：v3 attachments 资源（`cinder/api/v3/attachments.py:33` `AttachmentsController`）以 `attachment` 记录为中心的 reserve→update→complete→delete 编排，以及 v2 action 风格的 `os-reserve`/`os-initialize_connection`/`os-attach`/`os-begin_detaching`/`os-terminate_connection` 步骤式调用（`cinder/api/contrib/volume_actions.py:134-218`）。两条链最终经 RPC 汇聚到 `cinder/volume/manager.py` 的 `attach_volume`/`detach_volume` 与 `attachment_update`/`attachment_delete`，同步驱动调用并把卷状态与 `attach_status` 落库；Nova 侧事件为 best-effort 旁路（见第 1、4 节）。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: POST /v3/attachments -> cinder/api/v3/attachments.py:99 AttachmentsController.create(req, body)
  ├─ [guard] cinder/api/v3/attachments.py:158-168 not instance_uuid / not volume_uuid -> HTTPBadRequest(400)
  ├─ cinder/volume/api.py:1989 attachment_create(ctxt, volume_ref, instance_uuid, connector)
  │    ├─ cinder/volume/api.py:1946 _attachment_reserve -> conditional_update status='reserved'
  │    │    expected = multiattach ? (available,in-use,downloading) : (available,downloading)   [api.py:1958-1962]
  │    │    └─ 比较交换失败且非同 instance_uuid(live-migrate) -> InvalidVolume  [api.py:1964-1979]
  │    ├─ db.volume_attach(attach_status='reserved')  [api.py:1981-1986]
  │    └─ [if connector] cinder/volume/api.py:2001 volume_rpcapi.attachment_update(...)
  │         -> cinder/volume/manager.py:4328 attachment_update(vref, connector, attachment_id)
  │            ├─ connector dict = {initiator, ip, platform, host, os_type, multipath, mountpoint, mode}
  │            │    入参样例 cinder/api/v3/attachments.py:134-150；契约 cinder/volume/manager.py:1598-1605
  │            ├─ mode = connector.get('mode','rw')  [manager.py:4345]
  │            ├─ notify attach.start  [manager.py:4346 -> manager.py:2462]
  │            ├─ cinder/volume/manager.py:4275 _connection_create
  │            │    ├─ driver.validate_connector(connector)  [manager.py:4277]
  │            │    │    ├─ iSCSI 缺 'initiator' -> InvalidConnectorException -> InvalidInput(400)
  │            │    │    │    [cinder/volume/targets/iscsi.py:293-300]
  │            │    │    └─ SCST 缺 'initiator' -> VolumeBackendAPIException  [cinder/volume/targets/scst.py:42-49]
  │            │    ├─ driver.create_export -> driver.initialize_connection -> _parse_connection_options
  │            │    │    [manager.py:4286-4310]
  │            │    └─ conn_info['data'] 拆包平铺 + 注入 attachment_id；attach_status='attaching'；
  │            │       connector 写入 attachment_specs  [manager.py:4312-4326]
  │            ├─ readonly=='True' 且 mode!='ro' -> InvalidVolumeAttachMode  [manager.py:4362-4364]
  │            ├─ driver.attach_volume 失败 -> message_api + ERROR_ATTACHING + 重抛  [manager.py:4366-4380]
  │            └─ db.volume_attached + notify attach.end  [manager.py:4382-4391]
  ├─ PUT /v3/attachments/{id} -> cinder/api/v3/attachments.py:196 update；not connector -> 400  [:227-231]
  │    └─ cinder/volume/api.py:2010 attachment_update -> manager.py:4328 同上 attachment_update
  └─ POST /v3/attachments/{id}/action os-complete -> cinder/api/v3/attachments.py:273 complete
       [版本门 3.44 :30,:270-272] -> attach_status='attached'；volume.status='in-use', attach_status='attached'  [:281-284]

Trigger B: POST /v2/{id}/action os-reserve -> cinder/api/contrib/volume_actions.py:134 _reserve
  -> cinder/volume/api.py:664 reserve_volume -> status='attaching'（multiattach 允许 in-use）[:665-677]
  ├─ os-initialize_connection -> volume_actions.py:174 -> cinder/volume/api.py:769 initialize_connection
  │    -> cinder/volume/manager.py:1592 initialize_connection -> validate_connector/create_export/initialize_connection
  │       [manager.py:1639-1683] -> connection_info = {driver_volume_type, data}  [:1614-1621]
  └─ os-attach -> cinder/volume/api.py:728 attach -> volume_rpcapi.attach_volume
       -> cinder/volume/manager.py:1130 attach_volume
       ├─ [幂等] 命中同 volume_id 的 attachment -> status='in-use' 直接返回  [manager.py:1158-1164]
       ├─ [in-use 守卫] status=='in-use' and not multiattach and not migration_status -> InvalidVolume  [manager.py:1166-1169]
       └─ volume.begin_attach / driver.attach_volume / attachment.finish_attach  [manager.py:1174-1217]

Nova 事件旁路（best-effort，不阻塞卷状态提交）：
  cinder/compute/nova.py:173 _get_volume_extended_event -> {"name":"volume-extended","server_uuid":...,"tag":volume_id}
  -> cinder/compute/nova.py:178 _send_events -> nova.server_external_events.create(events)  [:182]
  -> cinder/compute/nova.py:245 extend_volume(server_ids, volume_id) 使用 api_version='2.51'  [:246-249]
  NOTE: 本仓 attach/detach 本体仅走 usage 通知 manager.py:2462；未找到 volume-attach/volume-detach 外部事件实现 [仓库内未找到字面实现]。

Trigger C: DELETE /v3/attachments/{id} -> cinder/api/v3/attachments.py:256 delete
  -> cinder/volume/api.py:2032 attachment_delete
  ├─ attach_status=='reserved' -> db.volume_detached + 删 attached_mode + notify detach.end  [api.py:2034-2040]
  └─ rpcapi.attachment_delete -> cinder/volume/manager.py:4427 attachment_delete
       -> cinder/volume/manager.py:4447 _do_attachment_delete
       ├─ notify detach.start  [manager.py:4449]
       ├─ cinder/volume/manager.py:4396 _connection_terminate：attachment_specs_get 取 connector
       │    -> driver.terminate_connection(force)；返回非 bool 视为 False  [manager.py:4402-4411]
       ├─ driver.detach_volume；if not shared_connection -> driver.remove_export  [manager.py:4457-4459]
       ├─ 异常 -> 写 error_detaching  [manager.py:4460-4468]；成功 -> db.volume_detached + 删 attached_mode  [:4470-4474]
       └─ notify detach.end  [manager.py:4475]
  └─ cinder/volume/api.py:2045-2052 remaining_attachments<1 -> status='available', attach_status='detached'

Trigger D: POST /v2/{id}/action os-begin_detaching -> cinder/api/contrib/volume_actions.py:154
  -> cinder/volume/api.py:701 begin_detaching（in-use -> detaching）
  -> os-terminate_connection -> volume_actions.py:202 -> cinder/volume/api.py:785 terminate_connection（force 透传 + unreserve_volume）
  -> cinder/volume/manager.py:1225 detach_volume @coordination.synchronized('{volume_id}-{f_name}')  [:1224]
       [attachment_id 缺失且多挂载 -> InvalidVolume :1252-1258；不存在 -> finish_detach 幂等返回 :1235-1246]
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

> **Agent 必读精度**：下表全部取自真实 `if/else`、`conditional_update` expected 字典与校验函数。

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 入向必填 | `AttachmentsController.create` (`cinder/api/v3/attachments.py:158-168`) | `not instance_uuid` 或 `not volume_uuid` | 拒绝：HTTPBadRequest(400) | 无写入 |
| 入向必填 | `AttachmentsController.update` (`cinder/api/v3/attachments.py:227-231`) | `not connector` | 拒绝：HTTPBadRequest(400) | 无写入 |
| 版本门 | `AttachmentsController.complete` (`cinder/api/v3/attachments.py:270-284`) | `ATTACHMENT_COMPLETION_VERSION='3.44'`（`:30`），`@wsgi.action('os-complete')` | 低版本不注册该 action；命中则直接置位 | `attach_status='attached'`；`volume.status='in-use'` |
| reserve 状态守卫 | `_attachment_reserve` (`cinder/volume/api.py:1958-1962`) | expected = multiattach ? `('available','in-use','downloading')` : `('available','downloading')` → `status='reserved'` | CAS 成功进入建记录 | `status='reserved'` |
| reserve 同实例覆盖 | `_attachment_reserve` (`cinder/volume/api.py:1964-1979`) | `instance_uuid` 存在且所有 `vref.volume_attachment[].instance_uuid == instance_uuid` → `override=True` | live-migrate 放行；否则抛 `InvalidVolume` | 仍 `db.volume_attach` |
| legacy reserve | `reserve_volume` (`cinder/volume/api.py:664-677`) | multiattach ? `('available','in-use')` : `'available'` → `'attaching'`；失败抛 `InvalidVolume` | 拒绝或置 attaching | `status='attaching'` |
| unreserve | `unreserve_volume` (`cinder/volume/api.py:683-698`) | expected `status='attaching'`；`volume_has_attachments_filter()` → `in-use`，else `available` | CAS 失败仅 LOG.debug，不抛 | 状态回退 |
| 开始卸载 | `begin_detaching` (`cinder/volume/api.py:701-715`) | `status=='in-use'` AND `attach_status=='attached'` AND `migration_status==AVAILABLE_MIGRATION_STATUS` → `detaching` | 迁移中 `_is_volume_migrating` 放行；否则 `InvalidVolume` | `status='detaching'` |
| 回滚卸载 | `roll_detaching` (`cinder/volume/api.py:720-725`) | `status='detaching'` → `in-use` | 无条件回滚 | `status='in-use'` |
| 只读模式 | `attach` (`cinder/volume/api.py:737-743`) | `readonly=='True' and mode!='ro'` → `InvalidVolumeAttachMode` | 拒绝 RPC 转发 | 无写入 |
| 维护态守卫 | `attach` / `detach` / `initialize_connection` (`cinder/volume/api.py:730-734`,`:757-761`,`:770-776`) | `volume.status=='maintenance'` → `InvalidVolume` | 拒绝 | 无写入 |
| 已挂载守卫 | `attach_volume` (`cinder/volume/manager.py:1166-1169`) | `status=='in-use' and not multiattach and not migration_status` → `InvalidVolume` | 拒绝 | 无写入 |
| 挂载幂等 | `attach_volume` (`cinder/volume/manager.py:1158-1164`) | 既有 attachment 的 `volume_id==volume_id` | 直接返回该 attachment | `status='in-use'` |
| 模式冲突 | `attach_volume` (`cinder/volume/manager.py:1142-1146`) | `status=='attaching' and attached_mode and attached_mode!=mode` → `InvalidVolume` | 拒绝 | 无写入 |
| UUID 校验 | `attach_volume` (`cinder/volume/manager.py:1176-1180`) | `instance_uuid and not uuidutils.is_uuid_like(instance_uuid)` | `InvalidUUID` | `attach_status=ERROR_ATTACHING` |
| connector 必填 | `_initialize_connection` / `_terminate_connection` (`cinder/api/contrib/volume_actions.py:181-184`,`:209-212`) | `KeyError('connector')` | HTTPBadRequest(400) | 无写入 |
| connector 校验 | `initialize_connection` / `_connection_create` (`cinder/volume/manager.py:1639-1647`,`:4276-4284`) | `InvalidConnectorException` → `InvalidInput(400)`；其他异常 → `VolumeBackendAPIException` | 拦截且不建 export | 无 export |
| iSCSI 必填字段 | `IscsiTarget.validate_connector` (`cinder/volume/targets/iscsi.py:293-300`) | `'initiator' not in connector` → `InvalidConnectorException(missing='initiator')` | 400 | 无 |
| SCST 必填字段 | `ScstTarget.validate_connector` (`cinder/volume/targets/scst.py:42-49`) | `'initiator' not in connector` → `VolumeBackendAPIException` | 后端错误 | 无 |
| attachment_id 存在性 | `detach_volume` (`cinder/volume/manager.py:1235-1246`) | `VolumeAttachmentNotFound` → `volume.finish_detach(attachment_id)` 后返回 | 幂等容错 | 纠正残留 `detaching` |
| 缺少 attachment_id | `detach_volume` (`cinder/volume/manager.py:1247-1269`) | `len(attachments)>1` → `InvalidVolume`；`==1` 退化用唯一项；`==0` → `available`/`detached` 返回 | 兼容或拒绝 | `status='available'` |
| force 分支 | `terminate_connection` / `_connection_terminate` (`cinder/volume/api.py:785-792`,`cinder/volume/manager.py:4406-4411`) | `force` 透传 `driver.terminate_connection`；返回非 bool → `False`；随后 `unreserve_volume` | 释放共享连接 | 状态回退 |
| multiattach 保留 | `attachment_delete` (`cinder/volume/api.py:2045-2052`) | `len(remaining_attachments)<1` 才置 `available`/`detached` | 多挂载时保持 `in-use` | 仅最后一个删除才回退 |
| 设备不可用 | `DeviceUnavailable` (`cinder/exception.py:269`; driver 层 `cinder/volume/manager.py:1861`) | 驱动路径设备不存在 | 经 fault middleware 映射 400/500 | 无状态提交 |

## 3. 实体状态机与合法迁移约束（如涉及有状态实体）

```mermaid
stateDiagram-v2
    [*] --> available: 卷创建完成
    state "in-use" as in_use
    state "error_detaching" as err_detach
    state "error_attaching" as err_attach
    available --> reserved: _attachment_reserve 置 reserved
    reserved --> attaching: _connection_create 置 attaching
    available --> attaching: reserve_volume 置 attaching
    in_use --> attaching: reserve_volume multiattach 复用
    attaching --> in_use: os-complete 或 finish_attach
    attaching --> available: unreserve_volume 无 attachment
    in_use --> detaching: begin_detaching
    detaching --> in_use: roll_detaching 回滚
    detaching --> available: detach_volume 无剩余 attachment
    in_use --> available: attachment_delete 最后一个 attachment
    detaching --> err_detach: driver.detach_volume 异常
    attaching --> err_attach: driver.attach_volume 异常
    err_detach --> available: 修复后重试 detach
    err_attach --> available: 修复后重试 attach
```

- **不可违反的业务不变量**：`status='attaching'` 只能由 `cinder/volume/api.py:669` `conditional_update` 或 `cinder/volume/api.py:1962` CAS 取得；`status='in-use'` 必须存在至少一条 `attachment`（`cinder/volume/api.py:2049`）；`attach_status='attached'` 的翻转点在 `attachment.finish_attach` (`cinder/objects/volume_attachment.py:136-147`) 或 `os-complete` (`cinder/api/v3/attachments.py:281-284`)；`detaching` 只允许来自 `in-use` 且 `attach_status='attached'` (`cinder/volume/api.py:705-709`)。`VolumeAttached` (`cinder/exception.py:201-202`) 是"仍被挂载、需先卸载"的终态守卫，`InvalidVolumeAttachMode` (`cinder/exception.py:196-198`) 是 `rw/ro` 与 `readonly` 元数据冲突的守卫。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| attach 重复请求 | `cinder/volume/manager.py:1158-1164` | 查 volume_attachment，命中同 volume_id 直接置 `in-use` 返回既有 attachment，不重复调驱动 |
| detach 重复 / attachment_id 不存在 | `cinder/volume/manager.py:1235-1246` | `VolumeAttachmentNotFound` → `volume.finish_detach(id)` 纠正残留后返回 |
| 同卷并发 detach | `cinder/volume/manager.py:1224` | `@coordination.synchronized('{volume_id}-{f_name}')` 分布式锁互斥 |
| 并发 reserve | `cinder/volume/api.py:669`,`:1962` | `conditional_update` 比较并交换，状态不符返回 False → `InvalidVolume` |
| 迁移中 detach | `cinder/volume/api.py:711` | `_is_volume_migrating(volume)` 为真时不抛 `InvalidVolume`，维持 `in-use` |
| attach 驱动异常 | `cinder/volume/manager.py:1202-1211` | `save_and_reraise_exception` + `message_api.create(ATTACH_VOLUME)` + `ERROR_ATTACHING` |
| attach 非法 UUID | `cinder/volume/manager.py:1176-1180` | 写 `ERROR_ATTACHING` 后抛 `InvalidUUID` |
| export / 初始化失败 | `cinder/volume/manager.py:1657-1678`,`:4294-4309` | `driver.remove_export` 清理后抛 `ExportFailure` / `VolumeBackendAPIException` |
| detach 驱动异常 | `cinder/volume/manager.py:1284-1289` | 写 `ERROR_DETACHING` 并原样重抛 |
| remove_export 失败 | `cinder/volume/manager.py:1298-1311` | `DriverNotInitialized` 重抛；其他异常转 `RemoveExportException` |
| attachment_delete 失败 | `cinder/volume/manager.py:4460-4468` | 写 `error_detaching`，保留 attachment 记录与 `attached_mode`，可重试 |
| reserved 记录删除 | `cinder/volume/api.py:2034-2040` | 直接 `db.volume_detached` + 删 `attached_mode` + `detach.end`，跳过 RPC |
| force 终止共享连接 | `cinder/volume/api.py:785-792`,`cinder/volume/manager.py:4406-4411` | force 仅透传 driver；`shared_connections` 非 bool 视为 False，决定是否 remove_export |
| Nova 事件失败 | `cinder/compute/nova.py:183-203`,`:245-249` | `NotFound`、非 list、`code!=200` 仅记日志，不回滚卷状态 |
| API 层异常归一 | `cinder/api/v3/attachments.py:181-192`,`:238-249` | `NotAuthorized` 原抛；`CinderException`/其他统一转 HTTPInternalServerError(500) |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向参数与权限入口：`cinder/api/v3/attachments.py:157-180`、`:224-237`、`:265-268`、`:275-284`，以及 `cinder/api/contrib/volume_actions.py:134-218`。
  2. API 状态守卫与 RPC 转发：`cinder/volume/api.py:664-792`、`:1946-2053`（`conditional_update` expected 字典须与状态机同步）。
  3. Manager 编排与落库：`cinder/volume/manager.py:1130-1316`、`:1592-1782`、`:4275-4475`，含 `db.volume_attached`/`db.volume_detached` 调用点。
  4. connector 数据契约与对象状态迁移：`cinder/volume/targets/iscsi.py:293-300`、`cinder/volume/targets/scst.py:42-52`、`cinder/objects/volume.py:532-560`、`cinder/objects/volume_attachment.py:136-147`；Nova 事件契约见 [Nova 下游契约](../integrations/downstream/nova.md)，服务装配见 [卷服务架构](../architecture/volume-service.md) 与 [集成总览](../integrations/index.md)。
  5. 异常定义与映射：`cinder/exception.py:196`、`:201`、`:225`、`:269`、`:340`、`:706`，配合 fault middleware 的 HTTP 状态码。
  6. 必跑流程闭环回归单测：`python -m unittest cinder.tests.unit.attachments.test_attachments_api cinder.tests.unit.attachments.test_attachments_manager cinder.tests.unit.api.v3.test_attachments cinder.tests.unit.compute.test_nova`。

- **隐式陷阱（按源码事实）**：
  1. `cinder/volume/api.py:1964-1975` 的 live-migrate 覆盖仅当**所有**既有 attachment 指向同一 `instance_uuid` 才放行，否则拒绝 reserve。
  2. `cinder/volume/api.py:2049-2052` 仅在 `remaining_attachments<1` 时回退 `available`，多挂载场景保持 `in-use`，勿误改为无条件回退。
  3. `cinder/api/v3/attachments.py:270-284` 的 `os-complete` 为 microversion 3.44 引入，低版本客户端不会触发，`attach_status` 可能停留在 `reserved`/`attaching`。
  4. `cinder/volume/manager.py:4312-4326` 会把 `connection_info['data']` 拆包平铺并注入 `attachment_id`，修改返回结构需同步所有消费者。
  5. `cinder/volume/manager.py:4406-4411` 的 `force` 只透传给 `driver.terminate_connection`，并不绕过 `remove_export` 判定；`shared_connections` 非 bool 一律按 False 处理。
  6. `cinder/compute/nova.py:245-249` 仅 `extend_volume` 发送 `volume-extended` 外部事件；attach/detach 本体是 `manager.py:2462` 的 usage 通知，二者不可混写为同一事件通道。
  7. `cinder/exception.py:269` 的 `DeviceUnavailable` 由驱动层（如 `cinder/volume/manager.py:1861`）抛出，须确认 fault middleware 的映射后再改文案。
