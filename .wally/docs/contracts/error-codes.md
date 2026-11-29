---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [cinder/exception.py, cinder/api/middleware/fault.py, cinder/api/openstack/wsgi.py, cinder/image/glance.py, cinder/compute/nova.py, cinder/keymgr/conf_key_mgr.py, cinder/scheduler/manager.py, cinder/scheduler/filter_scheduler.py, cinder/backup/drivers/swift.py, cinder/backup/drivers/google.py, cinder/volume/drivers/veritas/vrtshyperscale.py]
symbols: [CinderException, ConvertedException, VolumeBackendAPIException, NotAuthorized, PolicyNotAuthorized, Invalid, InvalidInput, ImageTooBig, APITimeout, RPCTimeout, NotFound, VolumeNotFound, ServerNotFound, NoValidBackend, OverQuota, QuotaError, KeyManagerError, FaultWrapper._error, FaultWrapper.status_to_type, ExceptionHelper.__exit__, Fault.__call__, OverLimitFault, GlanceClientWrapper.call, _reraise_translated_exception, _reraise_translated_image_exception, _translate_image_exception, _translate_plain_exception, API.get_server, API.has_extension, ConfKeyManager._get_key, SchedulerManager._set_volume_state_and_notify, gcs_logger]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md]
---

# 错误码、异常传播与降级标识字典

全量归档 Cinder 自定义异常、API 异常到 HTTP Fault 的映射、下游封装（Glance/Nova/Swift/GCS/KeyManager）的错误翻译，以及调度与复制路径的异步失败降级标识。只记录源码字面存在的异常类、状态码与 `reason` 字符串，不虚构错误码编号；接口契约见 [集成契约总览](../integrations/index.md)，调用链上下文见 [系统架构总览](../overview/system-architecture.md)。

## 1. 异常捕获与协议状态映射规则

`CinderException` 定义默认 `code = 500`、`safe = False`、空 `headers`，`message` 通过 `self.message % kwargs` 格式化（`cinder/exception.py:76` (`CinderException`)、`cinder/exception.py:89-135` (`CinderException.__init__` / `_should_format`)）；`ConvertedException` 直接继承 `webob.exc.WSGIHTTPException`，`code` 由构造参数给定，缺省 500（`cinder/exception.py:50-69` (`ConvertedException`)）。

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外状态码 / 错误结构 | 是否阻断写盘或重试 |
|---|---|---|---|
| `cinder/api/middleware/fault.py:78-82` (`FaultWrapper.__call__`) | 任意 `Exception` | 统一转入 `_error` 生成 `wsgi.Fault` | 不回滚根因，仅转换为故障响应 |
| `cinder/api/middleware/fault.py:46-75` (`FaultWrapper._error`) | `CinderException` 及任意异常 | 状态码取 `inner.code`，缺省 `http_client.INTERNAL_SERVER_ERROR`（500）；`code is None` 亦回落 500 | 阻断请求，不写盘 |
| `cinder/api/middleware/fault.py:51-74` (`FaultWrapper._error`) | `safe=True` 的异常 | `explanation` 暴露 `ClassName: msg`；`safe=False` 时刻意留空以防敏感信息外泄 | 决定响应体是否含明细 |
| `cinder/api/middleware/fault.py:39-44` (`FaultWrapper.status_to_type`) | 未知 `code` | `_status_to_type` 由 `utils.walk_class_hierarchy(webob.exc.HTTPError)` 构建，查不到回落 `webob.exc.HTTPInternalServerError`（500） | 不影响业务状态 |
| `cinder/api/openstack/wsgi.py:595-620` (`ExceptionHelper.__exit__`) | `exception.NotAuthorized` | `Fault(webob.exc.HTTPForbidden)` → HTTP 403 | 阻断访问 |
| `cinder/api/openstack/wsgi.py:602-603` (`ExceptionHelper.__exit__`) | `exception.VersionNotFoundForAPIMethod` | 原样 `raise`，交给上层版本协商处理 | 不在本层终结 |
| `cinder/api/openstack/wsgi.py:604-606` (`ExceptionHelper.__exit__`) | `exception.Invalid` / `exception.NotFound` | `Fault(ConvertedException(code=ex_value.code, explanation=...))` → 400 / 404 / 413 等 | 阻断写入或查询 |
| `cinder/api/openstack/wsgi.py:607-611` (`ExceptionHelper.__exit__`) | `TypeError` | 记 `LOG.error` 后 `Fault(webob.exc.HTTPBadRequest())` → 400 | 阻断请求 |
| `cinder/api/openstack/wsgi.py:612-617` (`ExceptionHelper.__exit__`) | `Fault` / `webob.exc.HTTPException` | `Fault` 原样抛出，HTTPException 包装为 `Fault` | 透传 |
| `cinder/api/openstack/wsgi.py:1320-1373` (`Fault.__call__`) | 已包装的 `wrapped_exc` | `_fault_names` 映射：`400 badRequest`、`401 unauthorized`、`403 forbidden`、`404 itemNotFound`、`405 badMethod`、`409 conflictingRequest`、`413 overLimit`、`415 badMediaType`、`501 notImplemented`、`503 serviceUnavailable`；未列出的 code（如 `RPCTimeout` 的 502）用 `computeFault` | 序列化为 `{fault_name: {code, message}}`，并置 `X-OpenStack-Volume-API-Version` 与 `Vary` |
| `cinder/api/openstack/wsgi.py:1351-1354` (`Fault.__call__`) | 413 `REQUEST_ENTITY_TOO_LARGE` | 读取 `Retry-After` 头写入 `fault_data[fault_name]['retryAfter']` | 告知客户端重试窗口 |
| `cinder/api/openstack/wsgi.py:1390-1433` (`OverLimitFault`) | 限流判定 | HTTP 413 `overLimitFault` 结构 `{code, message, details}`，`_retry_after` 生成 `Retry-After` | 阻断并给出退避时间 |
| `cinder/api/middleware/fault.py:47-50` (`FaultWrapper._error`) | `exception.QuotaError` | 跳过 `LOG.exception`，避免配额超限被记为异常栈 | 不影响返回 |

## 2. 对外接口与领域层错误全表

下表状态码遵循继承规则：`NotAuthorized` 为 403（`cinder/exception.py:166`）、`Invalid` 为 400（`cinder/exception.py:187`）、`NotFound` 为 404 且 `safe=True`（`cinder/exception.py:326`）、`QuotaError` 为 413 且 `safe=True`、`headers={'Retry-After': '0'}`（`cinder/exception.py:614-618`）、`NotSupportedOperation` 为 405（`cinder/exception.py:1331`）、`RPCTimeout` 为 502（`cinder/exception.py:316`），其余未覆写 `code` 的类均为 500。

| 错误码 / 异常类型 / 关键错误前缀 | 状态码 | 产出函数与精确源码行（`路径:行号`） | 精确触发条件 | 调用方或排障处置动作 |
|---|---|---|---|---|
| `ConvertedException("...", code=N)` | 构造参数决定 | `cinder/exception.py:50-69` (`ConvertedException`) | 需直接指定 HTTP code 的转换场景 | 按 `code` 查 `status_reasons` 生成 title |
| `CinderException("An unknown exception occurred.")` | 500 | `cinder/exception.py:76-135` (`CinderException`) | 基类兜底 | 检查 `message % kwargs` 是否匹配 |
| `ProgrammingError("Programming error in Cinder: %(reason)s")` | 500 | `cinder/exception.py:162-163` (`ProgrammingError`) | DB 条件更新字段类型错误等内部错误 | 属代码缺陷，查 `cinder/db/sqlalchemy/api.py:5672` |
| `APITimeout("Timeout while requesting %(service)s API.")` | 500 | `cinder/exception.py:312-313` (`APITimeout`)、`cinder/compute/nova.py:209` (`API.has_extension`) | Nova/Keystone 请求超时 | 检查 `[nova]` 超时与服务可达性 |
| `RPCTimeout("Timeout while requesting capabilities from backend %(service)s.")` | 502 | `cinder/exception.py:316-319` (`RPCTimeout`) | 向后端请求 capabilities 超时 | 502 不在 `_fault_names` 中，响应名为 `computeFault` |
| `NotSupportedOperation("Operation not supported: %(operation)s.")` | 405 | `cinder/exception.py:1331-1333` (`NotSupportedOperation`) | 后端不支持该操作 | 换用受支持操作 |
| `NotAuthorized("Not authorized.")` | 403 | `cinder/exception.py:166-168` (`NotAuthorized`)、`cinder/keymgr/conf_key_mgr.py:97-98` (`ConfKeyManager.create_key`) | `context is None` 或签名无效 | 补全认证上下文 |
| `AdminRequired("User does not have admin privileges")` | 403 | `cinder/exception.py:171-172` (`AdminRequired`) | 非管理员调用管理接口 | 切换管理员凭证 |
| `PolicyNotAuthorized("Policy doesn't allow %(action)s to be performed.")` | 403 | `cinder/exception.py:175-176` (`PolicyNotAuthorized`) | `etc/cinder/policy.json` 策略拒绝 | 调整策略或权限 |
| `ImageNotAuthorized("Not authorized for image %(image_id)s.")` | 500 | `cinder/exception.py:179-180` (`ImageNotAuthorized`)、`cinder/image/glance.py:593-595` (`_translate_image_exception`) | Glance 返回 403/401 | 校验 image 归属与租户 |
| `Invalid("Unacceptable parameters.")` | 400 | `cinder/exception.py:187-189` (`Invalid`) | 通用非法参数 | 修正请求参数 |
| `InvalidInput("Invalid input received: %(reason)s")` | 400 | `cinder/exception.py:209-210` (`InvalidInput`)、`cinder/db/sqlalchemy/api.py:2477` | 条件更新字段非法 | 按 `reason` 调整字段 |
| `InvalidParameterValue("%(err)s")` | 400 | `cinder/exception.py:239-240` (`InvalidParameterValue`)、`cinder/scheduler/filter_scheduler.py:213` | 调度参数格式错误 | 校验调度参数 |
| `ValidationError("%(detail)s")` / `MissingRequired(...)` | 400 | `cinder/exception.py:295-300` (`MissingRequired` / `ValidationError`) | 请求体缺必填元素或校验失败 | 补齐字段后重传 |
| `ImageTooBig("Image %(image_id)s size exceeded available disk space: %(reason)s")` | 400 | `cinder/exception.py:264-266` (`ImageTooBig`) | 镜像尺寸超过可用磁盘 | 换小镜像或扩容后端 |
| `ImageUnacceptable("Image %(image_id)s is unacceptable: %(reason)s")` | 400 | `cinder/exception.py:260-261` (`ImageUnacceptable`) | 镜像格式/属性不可接受 | 检查 `disk_format` 等属性 |
| `InvalidUUID` / `InvalidAvailabilityZone` / `InvalidVolumeType` / `InvalidHost` | 400 | `cinder/exception.py:213-234` (`InvalidAvailabilityZone` 等) | UUID、AZ、卷类型、主机非法 | 更正对应标识 |
| `ServiceUnavailable("Service is unavailable at this time.")` | 400 | `cinder/exception.py:252-253` (`ServiceUnavailable`) | 服务临时不可用 | 退避重试 |
| `NotFound("Resource could not be found.")` | 404（safe） | `cinder/exception.py:326-329` (`NotFound`)、`cinder/image/glance.py:607-608` (`_translate_plain_exception`) | Glance 404 或资源缺失 | 确认资源 ID 存在 |
| `VolumeNotFound("Volume %(volume_id)s could not be found.")` | 404 | `cinder/exception.py:332-333` (`VolumeNotFound`) | 卷不存在 | 核对卷 ID |
| `ServerNotFound("Instance %(uuid)s could not be found.")` | 404 | `cinder/exception.py:420-421` (`ServerNotFound`)、`cinder/compute/nova.py:240-241` (`API.get_server`) | Nova 抛 `nova_exceptions.NotFound` | 核对实例 ID 与 region |
| `ImageNotFound("Image %(image_id)s could not be found.")` | 404 | `cinder/exception.py:445-446` (`ImageNotFound`)、`cinder/image/glance.py:410-411` (`GlanceImageService.delete`) | Glance 返回 NotFound 或镜像不可见 | 核对 image 可见性 |
| `BackupNotFound` / `SnapshotNotFound` / `GroupNotFound` / `ClusterNotFound` | 404 | `cinder/exception.py:781-782`、`cinder/exception.py:416-417`、`cinder/exception.py:1097-1098`、`cinder/exception.py:484-485` | 对应资源 ID 缺失 | 查询资源列表确认 |
| `WorkerNotFound` / `HostNotFound` / `QoSSpecsNotFound` | 404 | `cinder/exception.py:465-472`、`cinder/exception.py:496-497`、`cinder/exception.py:823-824` | worker/host/QoS 不存在 | 重新选择目标 |
| `OverQuota("Quota exceeded for resources: %(overs)s")` | 500 | `cinder/exception.py:546-547` (`OverQuota`) | 通用配额超限判定 | 区别于 `QuotaError`，此项为 500 |
| `QuotaError("Quota exceeded: code=%(code)s")` | 413（safe，Retry-After=0） | `cinder/exception.py:614-618` (`QuotaError`) | 配额族基类 | 按 `Retry-After` 退避 |
| `VolumeSizeExceedsAvailableQuota` / `VolumeLimitExceeded` | 413 | `cinder/exception.py:621-649` | 卷容量或数量越界 | 提升配额或缩减请求 |
| `SnapshotLimitExceeded` / `BackupLimitExceeded` / `GroupLimitExceeded` | 413 | `cinder/exception.py:652-691` | 快照/备份/组数量越界 | 清理资源或提升配额 |
| `ImageLimitExceeded("Image quota exceeded")` | 413 | `cinder/exception.py:664-665` (`ImageLimitExceeded`)、`cinder/image/glance.py:216-217` (`GlanceClientWrapper.call`) | Glance 抛 `HTTPOverLimit` | 检查镜像配额 |
| `VolumeBackendAPIException("Bad or unexpected response from the storage volume backend API: %(data)s")` | 500 | `cinder/exception.py:145-147` (`VolumeBackendAPIException`) | 后端 API 返回异常响应 | 查后端驱动日志 |
| `VolumeDriverException("Volume driver reported an error: %(message)s")` | 500 | `cinder/exception.py:150-151` (`VolumeDriverException`) | 驱动上报错误 | 对照驱动实现定位 |
| `BackupDriverException("Backup driver reported an error: %(message)s")` | 500 | `cinder/exception.py:154-155` (`BackupDriverException`) | 备份驱动上报错误 | 对照备份驱动日志 |
| `GlanceConnectionFailed("Connection to glance failed: %(reason)s")` | 500 | `cinder/exception.py:158-159` (`GlanceConnectionFailed`)、`cinder/image/glance.py:205-210` (`GlanceClientWrapper.call`) | 重试次数耗尽仍连不上 Glance | 检查 `glance_api_servers` 与网络 |
| `SwiftConnectionFailed("Connection to swift failed: %(reason)s")` | 500 | `cinder/exception.py:793-794` (`SwiftConnectionFailed`)、`cinder/backup/drivers/swift.py:281-282` | Swift 对象写入抛 `socket.error` | 检查 Swift 连通性 |
| `GCSApiFailure` / `GCSOAuth2Failure` / `GCSConnectionFailure` | 500 | `cinder/exception.py:1357-1366`、`cinder/backup/drivers/google.py:106-111` (`gcs_logger`) | GCS SDK 抛 `errors.Error` / `client.Error` / 其他异常 | 检查 GCS 凭证与网络 |
| `KeyManagerError("key manager error: %(reason)s")` | 500 | `cinder/exception.py:850-851` (`KeyManagerError`)、`cinder/keymgr/conf_key_mgr.py:111-113`、`cinder/keymgr/conf_key_mgr.py:142-144` | 存入非固定密钥或删除不存在密钥 | 核对 `key_manager.fixed_key` 与 `key_id` |
| `NoValidBackend("No valid backend was found. %(reason)s")` | 500 | `cinder/exception.py:605-606` (`NoValidBackend`)、`cinder/scheduler/filter_scheduler.py:78-79` | 调度无可用后端 | 查 filter/weight 与容量，见第 4 节 |
| `VolumeMigrationFailed` / `ExtendVolumeError` | 500 | `cinder/exception.py:801-802`、`cinder/exception.py:892-893` | 迁移或扩容失败 | 检查目标后端状态 |
| `InvalidBackup("Invalid backup: %(reason)s")` | 400 | `cinder/exception.py:789-790` (`InvalidBackup`)、`cinder/backup/drivers/swift.py:288-292` | Swift 对象 MD5 与本地不一致 | 检查备份数据完整性 |
| `UnknownCmd` / `MalformedResponse` / `FailedCmdWithDump` / `InvalidConnectorException` | 500 | `cinder/exception.py:694-707` (`VolumeDriverException` 子类) | 驱动命令未知、响应畸形、连接器缺字段 | 对照驱动协议 |
| `RemoteFSException` 族（NFS/Smbfs/VzStorage） | 500 | `cinder/exception.py:987-1041` | 共享未挂载或无合适 share | 检查共享挂载与容量 |
| `ZoneManagerException` 族（FC/Cisco/Brocade） | 500 | `cinder/exception.py:1045-1070` | FC 分区操作失败 | 检查交换机连通与 Zoning 配置 |
| 厂商驱动异常（Dell/Pure/SolidFire/NetApp/EMC 等） | 500 | `cinder/exception.py:942-957`、`cinder/exception.py:960-965`、`cinder/exception.py:1073-1084` | 厂商后端返回错误 | 查对应厂商驱动实现 |
| `CappedVersionUnknown` / `LockCreationFailed` / `LockingFailed` | 500 | `cinder/exception.py:916-921`、`cinder/exception.py:900-905` | 版本对象封顶、coordination 未启动或加锁失败 | 检查服务版本一致性与 coordination 后端 |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

Glance 的 `retry_excs` 明确为 `ServiceUnavailable` / `InvalidEndpoint` / `CommunicationError`，尝试次数为 `1 + CONF.glance_num_retries`（`cinder/image/glance.py:187-190` (`GlanceClientWrapper.call`)）；Nova 侧超时统一来自 `requests.exceptions.Timeout`。

| 下游系统 | 下游原始错误码 / HTTP 状态 | 本仓拦截位置（`路径:行号`） | 翻译后的本仓错误码 / 降级返回值 |
|---|---|---|---|
| Glance | `ServiceUnavailable` / `InvalidEndpoint` / `CommunicationError` | `cinder/image/glance.py:187-210` (`GlanceClientWrapper.call`) | 重试耗尽后抛 `GlanceConnectionFailed(reason=e)`，每次间隔 `time.sleep(1)` |
| Glance | `glanceclient.exc.HTTPOverLimit` | `cinder/image/glance.py:216-217` (`GlanceClientWrapper.call`) | 抛 `ImageLimitExceeded(e)` → HTTP 413 |
| Glance | `Forbidden` / `Unauthorized`（带 image_id） | `cinder/image/glance.py:593-595` (`_translate_image_exception`) | `ImageNotAuthorized(image_id=...)` |
| Glance | `Forbidden` / `Unauthorized`（通用列表） | `cinder/image/glance.py:604-606` (`_translate_plain_exception`) | `NotAuthorized(exc_value)` → HTTP 403 |
| Glance | `NotFound`（带 image_id / 通用） | `cinder/image/glance.py:596-597`、`cinder/image/glance.py:607-608` | `ImageNotFound(image_id=...)` / `NotFound(exc_value)` |
| Glance | `BadRequest` | `cinder/image/glance.py:598-599`、`cinder/image/glance.py:609-610` | `Invalid(exc_value)` → HTTP 400 |
| Glance | `NotFound`（delete 专用） | `cinder/image/glance.py:408-411` (`GlanceImageService.delete`) | `ImageNotFound(image_id=...)` |
| Glance | 其他未匹配异常 | `cinder/image/glance.py:578-589` (`_reraise_translated_image_exception` / `_reraise_translated_exception`) | 原异常带原 traceback 经 `six.reraise` 透传 |
| Nova | `nova_exceptions.NotFound` | `cinder/compute/nova.py:240-241` (`API.get_server`) | `ServerNotFound(uuid=server_id)` → HTTP 404 |
| Nova | `requests.exceptions.Timeout` | `cinder/compute/nova.py:208-209`、`cinder/compute/nova.py:242-243` | `APITimeout(service='Nova')` |
| Nova | `nova_exceptions.NotFound`（事件上报） | `cinder/compute/nova.py:183-184` (`API._send_events`) | 仅 `LOG.warning`，不抛错，事件通知失败降级 |
| Nova | 事件响应 `code != 200` / 缺 `code` | `cinder/compute/nova.py:191-203` (`API._send_events`) | `response_error=True` 并记 `LOG.error`，不阻断卷扩容 |
| Swift（备份） | `socket.error` | `cinder/backup/drivers/swift.py:281-282` | `SwiftConnectionFailed(reason=err)` |
| Swift（备份） | 上传对象 MD5 不匹配 | `cinder/backup/drivers/swift.py:288-292` | `InvalidBackup(reason=err)` → HTTP 400 |
| GCS（备份） | `errors.Error` / `client.Error` / `Exception` | `cinder/backup/drivers/google.py:104-111` (`gcs_logger`) | `GCSApiFailure` / `GCSOAuth2Failure` / `GCSConnectionFailure` |
| KeyManager（castellan） | `fixed_key` 未配置 | `cinder/keymgr/conf_key_mgr.py:80-83` (`ConfKeyManager._get_key`) | `ValueError('config option key_manager.fixed_key is not defined')` |
| KeyManager（castellan） | `context is None` | `cinder/keymgr/conf_key_mgr.py:97-98`、`cinder/keymgr/conf_key_mgr.py:124-125`、`cinder/keymgr/conf_key_mgr.py:139-140` | `NotAuthorized()` → HTTP 403 |
| KeyManager（castellan） | `managed_object_id != self.key_id` | `cinder/keymgr/conf_key_mgr.py:127-128` / `cinder/keymgr/conf_key_mgr.py:142-144` | `KeyError` / `KeyManagerError` |
| Barbican 服务端 | 外部实现 | `[外部黑盒：本仓未包含服务端实现]` | 仅在 `cinder/keymgr/conf_key_mgr.py` 通过 castellan 抽象调用 |

## 4. 后台异步任务失败与优雅降级标识表（`degraded` / `reason` Literals）

调度器在 `_set_volume_state_and_notify` 中把异常作为 `reason` 写入 notifier payload（`cinder/scheduler/manager.py:364-389` (`SchedulerManager._set_volume_state_and_notify`)），并在 `db.volume_update` 后把 `error_managing` 归一为 `error`。`NoValidBackend` 的 `reason` 字面量集中在 `filter_scheduler.py`，复制降级标识 `'degraded'` 出现在 Veritas 驱动（非调度路径，但属后台异步复制的优雅降级）。

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `"Failed to schedule_%(method)s: %(ex)s"` | `cinder/scheduler/manager.py:367-369` | `msg` 未显式传入且调度抛异常 | 记 `LOG.error`，作为通用调度失败日志前缀 |
| `reason=ex`（notifier payload 键） | `cinder/scheduler/manager.py:382-389` | `_set_volume_state_and_notify` 被任一调度失败路径调用 | `rpc.get_notifier("scheduler").error(context, 'scheduler.' + method, payload)` |
| `'error_managing'` → `'error'` | `cinder/scheduler/manager.py:380-381` | `volume_state.get('status') == 'error_managing'` | 将管理失败状态归一为 `error` 后写库 |
| `'scheduler.' + method` | `cinder/scheduler/manager.py:387-389` | 通知事件主题拼装 | 发出 `scheduler.create_volume` / `scheduler.retype` 等错误事件 |
| `"No weighed backends available"` | `cinder/scheduler/filter_scheduler.py:77-79`、`cinder/scheduler/filter_scheduler.py:92-94` | `schedule_create_group` / `schedule_create_volume` 后无候选后端 | 抛 `NoValidBackend`，组状态置 `ERROR`（`cinder/scheduler/manager.py:160-165`），卷走状态通知 |
| `"Cannot place volume %(id)s on %(backend)s"` | `cinder/scheduler/filter_scheduler.py:126-129` | 指定 backend 不在加权候选中 | 抛 `NoValidBackend`，调用方回填卷状态 |
| `"No valid backends for volume %(id)s with type %(type)s"` | `cinder/scheduler/filter_scheduler.py:145-149` | `_schedule` 得到空 `weighed_backends` | 抛 `NoValidBackend`，触发 reschedule 判定 |
| `"Current backend not valid for volume %(id)s with type %(type)s, migration not allowed"` | `cinder/scheduler/filter_scheduler.py:172-176` | `migration_policy == 'never'` 且当前后端不合格 | 抛 `NoValidBackend`，禁止迁移 |
| `"Exceeded max scheduling attempts %(max_attempts)d for volume %(volume_id)s"` | `cinder/scheduler/filter_scheduler.py:262-267` | `retry['num_attempts'] > max_attempts` | 抛 `NoValidBackend`，结束重试循环 |
| `QUOTAS.rollback(...)`（extend 失败兜底） | `cinder/scheduler/manager.py:359-361` | `extend_volume` 捕获 `NoValidBackend` | 回滚预留并把卷置回 `available`（`cinder/scheduler/manager.py:340-343`） |
| `'degraded'`（`DN_Resiliency`） | `cinder/volume/drivers/veritas/vrtshyperscale.py:373`、`cinder/volume/drivers/veritas/vrtshyperscale.py:442` | 创建副本抛 `VolumeNotFound` / `UnableToProcessHyperScaleCmdOutput` / `ErrorInSendingMsg`，或 `_create_replica` 返回 `ret is False` | 标记元数据降级，不使卷创建失败，仅创建一个副本 |
| `'NA'`（`Secondary_datanode_key` / `Secondary_datanode_ip`） | `cinder/volume/drivers/veritas/vrtshyperscale.py:371-372` | 同上副本创建异常分支 | 次级数据节点字段占位为 `NA`，配合 `'degraded'` 标识 |

## 共变耦合与修改清单（Co-Change Playbook）

修改异常契约时按以下链路联动，避免状态码与错误结构漂移：

```text
异常定义 cinder/exception.py:76 (CinderException.code/safe/message)
  → 资源包装 cinder/api/openstack/wsgi.py:595 (ExceptionHelper.__exit__) 选择 HTTPForbidden/ConvertedException/HTTPBadRequest
  → 全局兜底 cinder/api/middleware/fault.py:46 (FaultWrapper._error) 取 code 与 safe 生成 explanation
  → 响应序列化 cinder/api/openstack/wsgi.py:1320 (Fault.__call__ / _fault_names) 决定 fault_name 与 retryAfter
  → 下游翻译 cinder/image/glance.py:592 / cinder/compute/nova.py:235 同步异常类型
  → 后台降级 cinder/scheduler/manager.py:364 (reason 载荷) 与 cinder/scheduler/filter_scheduler.py:78 对齐 reason 字面量
  → 验证：cinder/tests/ 下对应 API/调度单测，校验 status_int 与 fault_name
```

隐式陷阱：新增异常类若未覆写 `code` 会默认 500，且 `safe=False` 会使 explanation 为空，排障只能依赖服务端日志；新增状态码若未加入 `Fault._fault_names`（`cinder/api/openstack/wsgi.py:1323-1332`）将退化为 `computeFault`；`NoValidBackend` 的 `reason` 文案被调度错误事件消费，改写会影响告警规则；Veritas 的 `'degraded'` 写入卷元数据，语义变更需同步备份/恢复流程。关联契约见 [集成契约总览](../integrations/index.md) 与 [系统架构总览](../overview/system-architecture.md)，运维告警口径见 `operations/runbook-and-observability.md`。
