---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [cinder/service.py, cinder/scheduler/manager.py, cinder/scheduler/filter_scheduler.py, cinder/volume/manager.py, cinder/api/middleware/fault.py, cinder/api/contrib/services.py, cinder/api/v3/volumes.py, cinder/api/v3/messages.py, cinder/api/v3/workers.py, cinder/api/v3/clusters.py, cinder/backup/manager.py, cinder/exception.py, cinder/context.py, cinder/api/middleware/auth.py, etc/cinder/logging_sample.conf, tox.ini]
symbols: [Service.report_state, Service.basic_config_check, SchedulerManager.create_volume, SchedulerManager._set_volume_state_and_notify, SchedulerManager._do_cleanup, SchedulerManager.request_service_capabilities, FilterScheduler.schedule_create_volume, VolumeManager._report_driver_status, VolumeManager.publish_service_capabilities, FaultWrapper._error, FaultWrapper.status_to_type, ServiceController.index, VolumeController._get_volumes, MessagesController.index, MessagesController._build_user_message, WorkerController.cleanup, BackupManager._cleanup_incomplete_backup_operations, BackupManager._cleanup_one_backup, RequestContext.to_dict, NoValidBackend, QuotaError, CinderException]
upstream: [contracts/error-codes.md]
downstream: []
---

# 可观测性信号与故障定位决策树（Agent Runbook）

面向 Cinder（cinder-api / cinder-scheduler / cinder-volume / cinder-backup）的确定性排障手册：把服务心跳、卷状态与用户消息、worker 清理、日志与 `request_id` 四类内建信号映射到真实源码锚点，再给出四类高频症状的根因决策树。错误码语义与异常到 HTTP 的映射见上游 [错误码与异常传播字典](../contracts/error-codes.md)，服务进程与配置项见 [部署与运行时](../operations/deployment-and-runtime.md)，调度链路见 [调度器架构](../architecture/scheduler.md)。所有结论只取源码字面证据，不虚构错误码编号。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 服务状态与心跳（up/down） | `GET /v3/{project_id}/os-services`，按 `host` / `binary` 过滤 | `status`（enabled/disabled）、`state`（up/down）、`updated_at`、`disabled_reason`、`replication_status` | `cinder/api/contrib/services.py:57-95` (`ServiceController.index`)；`cinder/api/contrib/services.py:78-86` 计算 `delta_sec` 并与 `CONF.service_down_time` 比较得 `art` |
| 心跳上报与维护窗口 | cinder-volume/scheduler 进程内定时循环；`report_state` 每次 `report_count += 1` 并 `save()` | `report_count`、`availability_zone`、`model_disconnected` | `cinder/service.py:287-304` (`Service.start` 装配 `report_state` / `periodic_tasks` 循环)；`cinder/service.py:476-526` (`Service.report_state`) |
| 心跳周期与服务下线阈值 | 启动时 `basic_config_check` 自动抬高 `service_down_time` | `report_interval`、`service_down_time`、`new_down_time` | `cinder/service.py:306-321` (`Service.basic_config_check`) |
| 后端能力状态 | cinder-volume 周期向调度器推送 `volume_stats` | `volume_stats`、`pools`、`allocated_capacity_gb`、`replication_status`、`filter_function` / `goodness_function` | `cinder/volume/manager.py:2343-2412` (`VolumeManager._report_driver_status`)；`cinder/volume/manager.py:2457-2460` (`VolumeManager.publish_service_capabilities`)；`cinder/scheduler/manager.py:204-205` (`SchedulerManager.request_service_capabilities`) |
| 卷状态与用户消息 | `GET /v3/{project_id}/volumes/detail`、`GET /v3/{project_id}/volumes/{id}`、`GET /v3/{project_id}/messages` | volume `status`、`error`（管理员元数据）；message `event_id` / `action_id` / `detail_id` / `user_message` | `cinder/api/v3/volumes.py:101-141` (`VolumeController._get_volumes`)；`cinder/api/v3/messages.py:91-123` (`MessagesController.index`)；`cinder/api/v3/messages.py:52-63` (`MessagesController._build_user_message`) |
| 调度失败异步信号 | notifier 以 `scheduler.` 拼接 `method` 命名的 error 事件；日志 `Failed to schedule_%(method)s: %(ex)s` | payload `state.status`、`reason`（异常对象）、`volume_id`、`method` | `cinder/scheduler/manager.py:364-392` (`SchedulerManager._set_volume_state_and_notify`) |
| task / worker 残留清理 | `POST /v3/{project_id}/workers/cleanup`（microversion 3.24）；cinder-backup 重启时 `_cleanup_incomplete_backup_operations` | `cleaning`、`unavailable`、`is_up`、`resource_type`、`resource_id`；backup `status` = creating/restoring/deleting | `cinder/api/v3/workers.py:101-120` (`WorkerController.cleanup`)；`cinder/scheduler/manager.py:195-202` (`SchedulerManager._do_cleanup`)；`cinder/backup/manager.py:152-170` (`BackupManager._cleanup_incomplete_backup_operations`) |
| 集群聚合健康度 | `GET /v3/{project_id}/clusters`、`GET /v3/{project_id}/clusters/{id}` | `num_down_hosts`、`binary`、`replication_status`、`frozen`、`active_backend_id` | `cinder/api/v3/clusters.py:36-55` (`ClustersController.show` / `index`) |
| 错误响应体 | `cinder/api/middleware/fault.py` 中间件，状态码来自异常 `code` | `code`、`safe`、`headers`、`explanation`；`QuotaError` 为 413 + `Retry-After: 0` | `cinder/api/middleware/fault.py:46-75` (`FaultWrapper._error`)；`cinder/api/middleware/fault.py:39-44` (`FaultWrapper.status_to_type`)；`cinder/exception.py:76-87` (`CinderException`)；`cinder/exception.py:614-618` (`QuotaError`) |
| 日志与 `request_id` | `cinder.log`、`tasks.log`；`ContextFormatter` 注入上下文字段；API 请求头 `X-Openstack-Request-Id` | `request_id`、`user_id`、`project_id`、`domain`、`read_deleted`；taskflow 独立日志文件 | `etc/cinder/logging_sample.conf:89-93` (`formatter_context` / `ContextFormatter`)；`etc/cinder/logging_sample.conf:21-29` (`logger_cinder_flow_utils` / `logger_taskflow` → `tasks.log`)；`cinder/context.py:116-128` (`RequestContext.to_dict`)；`cinder/api/middleware/auth.py:83-107` (`req_id` 注入 `RequestContext`) |

符号级诊断调用树（异常沿 RPC 回传，日志与 DB 状态各有独立落点）：

```text
GET /os-services -> cinder/api/contrib/services.py:57 ServiceController.index
  ├─ [时钟差] :79-86 now - updated_at > CONF.service_down_time -> state="down"
  └─ [开关] :88-89 svc.disabled -> status="disabled"
POST /volumes (创建) -> cinder/scheduler/manager.py:175 SchedulerManager.create_volume
  ├─ [异常] :187-190 flow 构造失败 -> CinderException
  ├─ [失败回写] cinder/scheduler/manager.py:364 _set_volume_state_and_notify
  │    ├─ :367-369 msg = "Failed to schedule_%(method)s: %(ex)s"
  │    ├─ :380-381 status error_managing -> error
  │    └─ :390-392 notifier.error("scheduler." + method, payload{reason=ex})
  └─ [无后端] cinder/scheduler/filter_scheduler.py:93 raise NoValidBackend("No weighed backends available")
心跳 -> cinder/service.py:476 Service.report_state
  ├─ [守卫] :478-486 manager.is_working() false -> 不发心跳，Service 显示 "down"
  ├─ [恢复] :493-498 service 行消失 -> _create_service_ref 重建
  └─ [容错] :511-526 DBConnectionError / DBError / Exception -> model_disconnected=true，静默跳过
```

---

## 2. 症状 → 根因定位与修复决策树

### 症状 A：卷创建卡在 `creating` 或直接变 `error`

1. 查卷状态：`GET /v3/{project_id}/volumes/detail?status=creating`，view builder 与过滤见 `cinder/api/v3/volumes.py:101-141` (`VolumeController._get_volumes`)。若卷长时间停留 `creating`，跳步 2；若已变 `error`，跳步 3。
2. 查调度流是否完成：`cinder/scheduler/manager.py:174-193` (`SchedulerManager.create_volume`) 以 `create_volume.get_flow` 运行 taskflow。流内失败进入 `cinder/scheduler/manager.py:364-392` (`SchedulerManager._set_volume_state_and_notify`)：日志字面量为 `Failed to schedule_%(method)s: %(ex)s`（`cinder/scheduler/manager.py:367-369`），`error_managing` 被强制改为 `error`（`cinder/scheduler/manager.py:380-381`），`reason=ex` 随 notifier 以 `scheduler.` 拼接 method 命名的 error 事件发出（`cinder/scheduler/manager.py:383-392`）。从事件 `reason` 与 message API（`cinder/api/v3/messages.py:52-63`）取具体异常文本。
3. 查调度器是否重启过：`cinder/scheduler/manager.py:195-202` (`SchedulerManager._do_cleanup`) 会把残留 `creating` 卷无条件置为 `error`（源码注释明确指出调度器在调度中死亡的情形）；对存留 worker 用 `POST /v3/{project_id}/workers/cleanup`（`cinder/api/v3/workers.py:101-120`）触发 `work_cleanup`。
4. 查后端能力是否上报：`cinder/volume/manager.py:2344-2355` 在 `driver.initialized` 为假时打 `Update driver status failed ... is uninitialized` 警告且不推送 stats；能力推送入口为 `cinder/volume/manager.py:2457-2460` (`publish_service_capabilities`)。stats 缺失会让调度在 `cinder/scheduler/filter_scheduler.py:89-94` 直接 `NoValidBackend`。

### 症状 B：服务列表显示 `down`

1. 查 `GET /v3/{project_id}/os-services` 的 `state` 与 `updated_at`：`cinder/api/contrib/services.py:78-95` 用 `now - (svc.updated_at or svc.created_at)` 的 `delta_sec` 与 `CONF.service_down_time` 比较，`alive = abs(delta_sec) <= service_down_time`，否则 `state="down"`（`:85-86`）。注意服务状态端点实际落在 `cinder/api/contrib/services.py`，而非 v3 目录。
2. 查心跳守卫：`cinder/service.py:476-486` 中 `manager.is_working()` 为假时主动不发送心跳，日志原文 `Manager for service ... is reporting problems, not sending heartbeat. Service will appear "down".` 这是「进程还活着但显示 down」的根因。
3. 查阈值是否被自动改写：`cinder/service.py:306-321` (`Service.basic_config_check`) 在 `service_down_time <= report_interval` 时打 warning 并把 `service_down_time` 覆盖为 `report_interval * 2.5`；若日志出现 `Report interval must be less than service down time`，说明原阈值过小。
4. 查 DB 连接：`cinder/service.py:511-526` 对 `DBConnectionError` / `DBError` / 通用 `Exception` 只置 `model_disconnected = True` 并记 `LOG.exception`，心跳线程不退出，因此 DB 断连会静默制造 down。日志 `model server went away` / `DBError encountered` / `Exception encountered` 是判据。
5. 查集群视图：`cinder/api/v3/clusters.py:36-55` 的 `num_down_hosts` 可确认是否整个 cluster 多节点同时 down。

### 症状 C：调度报 `NoValidBackend`（无可用后端）

1. 确认异常字面量：`cinder/exception.py:605-606` 定义 `NoValidBackend`，消息为 `No valid backend was found. %(reason)s`。对外由 `cinder/api/middleware/fault.py:46-75` (`FaultWrapper._error`) 转 HTTP，`safe=False` 时 `explanation` 刻意留空，须到服务端日志看 `reason`。
2. 定位抛出点：`cinder/scheduler/filter_scheduler.py:89-94` (`FilterScheduler.schedule_create_volume`) 在 `_schedule` 返回空时抛 `reason="No weighed backends available"`；同文件 `:77-79`、`:127`、`:146`、`:173`、`:263` 还有容量、放置约束与最大重试耗尽后的同类抛出点。
3. 核对手端 stats 是否新鲜：`cinder/volume/manager.py:2357-2412` 的 `get_volume_stats(refresh=True)` → `_append_volume_stats` → `_append_filter_goodness_functions` → `update_service_capabilities`；其中 `cinder/volume/manager.py:2365-2402` 在 `replication_status == error` 时还会批量同步 group/volume 的模型更新。调度器主动拉取入口为 `cinder/scheduler/manager.py:204-205` (`request_service_capabilities`)。
4. 查卷最终状态：`cinder/scheduler/manager.py:364-392` 会把失败卷写入 `volume_state` 并发 notifier error 事件；`cinder/scheduler/manager.py:380-381` 保证对外状态为 `error`，而非停留在 `creating`。
5. 配额类混淆排除：`cinder/exception.py:614-618` (`QuotaError`) 为 413 且 `safe=True`、带 `Retry-After: 0`，`FaultWrapper._error` 在 `cinder/api/middleware/fault.py:47-50` 对其跳过 `LOG.exception`，不要把它误判为调度失败。

### 症状 D：备份 / 快照失败或状态残留

1. 查重启清理结果：`cinder/backup/manager.py:152-170` (`BackupManager._cleanup_incomplete_backup_operations`) 按 host 拉 `BackupList`，逐个调用 `_cleanup_one_backup` 与 `_cleanup_temp_volumes_snapshots_for_one_backup`，异常仅 `LOG.exception` 不中断循环。
2. 按 backup 状态对号入座：`cinder/backup/manager.py:188-197` 把 `creating` 重置为 `error`，错误串字面量 `incomplete backup reset on manager restart`；`cinder/backup/manager.py:198-206` 把 `restoring` 回退为 `available`；`cinder/backup/manager.py:207-216` 恢复 `deleting`，并按 `backup_service_inithost_offload` 决定线程池或串行删除。
3. 查卷侧连带状态：`cinder/backup/manager.py:172-186` (`_cleanup_one_volume`) 把 `backing-up` 还原为 `previous_status`，把 `restoring-backup` 置为 `error_restoring`；若卷仍卡在 `backing-up`，说明该清理未跑到。
4. 查临时卷 / 临时快照：`cinder/backup/manager.py:257-268` 仅在 backup `status == ERROR` 且 `temp_volume_id` / `temp_snapshot_id` 非空时删除，否则残留需结合 `cinder/api/v3/volumes.py:101-141` 的卷列表人工核对。
5. 查驱动异常根因：`cinder/exception.py:145` (`VolumeBackendAPIException`)、`cinder/exception.py:150` (`VolumeDriverException`)、`cinder/exception.py:154` (`BackupDriverException`) 是后端 / 驱动侧抛出类型；对外是否暴露明细由 `cinder/api/middleware/fault.py:51-74` 的 `safe` 标志决定，`safe=False` 时 `explanation` 为空，须回服务端日志按 `request_id` 串联。

---

## 3. 排障处置动作与修复后验证命令

处置动作按「先取信号、再改配置、最后触发清理」排序；验证命令均来自仓库真实测试入口（`tox.ini:6-23`：`commands` 先清理 `*.pyc` 再执行 `ostestr {posargs}`，故 `tox -epy27 --` 后接测试类正则即可直接定位测试类）。

| 处置动作 | 对应症状 | 精确验证命令 | 锚点 |
|---|---|---|---|
| 拉高 `service_down_time` 或调低 `report_interval`，确保前者大于后者 | B | `tox -epy27 -- cinder.tests.unit.test_service.ServiceTestCase.test_service_with_long_report_interval` | `cinder/service.py:306-321`；`cinder/tests/unit/test_service.py:349` |
| 修复 DB 连接后确认心跳恢复、`model_disconnected` 复位 | B | `tox -epy27 -- cinder.tests.unit.test_service` | `cinder/service.py:511-526`；`cinder/tests/unit/test_service.py:267-330` |
| 调用 worker cleanup 重置残留 `creating` 卷 | A | `tox -epy27 -- cinder.tests.unit.scheduler.test_scheduler` | `cinder/api/v3/workers.py:101-120`；`cinder/scheduler/manager.py:195-202` |
| 核对调度失败 notifier 的 `reason` 与 `scheduler.` 前缀事件名 | A、C | `tox -epy27 -- cinder.tests.unit.api.middleware.test_faults` | `cinder/scheduler/manager.py:364-392`；`cinder/tests/unit/api/middleware/test_faults.py:24-78` |
| 确认 `NoValidBackend` 文案与后端能力上报链路 | C | `tox -epy27 -- cinder.tests.unit.volume.test_capabilities` | `cinder/exception.py:605-606`；`cinder/volume/manager.py:2343-2460` |
| 重启 cinder-backup 触发未完成操作清理，核对状态回退 | D | `tox -epy27 -- cinder.tests.unit.backup.test_backup` | `cinder/backup/manager.py:152-268`；`cinder/tests/unit/backup/test_backup.py` |
| 按 `request_id` 串联 API 与 worker 日志，确认 `safe` 异常是否暴露明细 | A–D | `tox -epy27 -- cinder.tests.unit.api.contrib.test_services` | `cinder/api/middleware/auth.py:83-107`；`cinder/context.py:116-128`；`cinder/tests/unit/api/contrib/test_services.py` |

命令说明：`tox.ini:4` 的 `envlist = py35,py27,compliance,pep8` 表明 py27 / py35 为默认测试环境；需要全量回归时用 `tox -epy27` 或 `tox -epy35`。日志侧用 `ContextFormatter`（`etc/cinder/logging_sample.conf:89-93`）输出的 `request_id` 字段与 `tasks.log`（`etc/cinder/logging_sample.conf:74-77`）的 taskflow 记录交叉比对。

## 4. 共变耦合与修改清单（Co-Change Playbook）

| 改动点 | 联动修改对象 | 隐式陷阱与验证 |
|---|---|---|
| 调整 `cinder/service.py:287-292` 的 `report_interval` | `cinder/service.py:306-321` 的 `service_down_time` 自动抬升逻辑；`cinder/api/contrib/services.py:85-86` 的 up/down 判定 | 阈值关系被破坏会触发 warning 并覆盖全局阈值；跑 `cinder.tests.unit.test_service.ServiceTestCase.test_service_with_long_report_interval` |
| 修改 `Service.report_state` 的异常吞掉分支（`cinder/service.py:511-526`） | `model_disconnected` 复位日志（`:507-509`）、服务 up/down 语义 | 吞异常会让服务静默显示 down；跑 `cinder.tests.unit.test_service` 中 `test_report_state_*` 系列 |
| 改 `SchedulerManager._set_volume_state_and_notify` 的 `msg` / `reason` 字面量（`cinder/scheduler/manager.py:364-392`） | notifier 事件名 `scheduler.` 拼接 method、`error_managing` 到 `error` 的改写；`cinder/tests/unit/scheduler/test_scheduler.py:132` 的 mock 断言 | 文案或 payload 键变更会打破日志检索与测试；跑 `cinder.tests.unit.scheduler.test_scheduler` |
| 改 `VolumeManager._report_driver_status` 的 stats 拼装（`cinder/volume/manager.py:2343-2412`） | `_append_volume_stats` / `_append_filter_goodness_functions`（`:2414-2455`）、调度 `_schedule` 的候选过滤 | `pools` 非 list 会抛 `ProgrammingError`（`:2428-2430`）；跑 `cinder.tests.unit.volume.test_capabilities` |
| 改备份清理的状态分支（`cinder/backup/manager.py:188-216`） | `_cleanup_one_volume`（`:172-186`）、临时卷 / 快照清理（`:257-268`） | 状态字面量 creating/restoring/deleting 与卷 backing-up/error_restoring 必须同步；跑 `cinder.tests.unit.backup.test_backup` |
| 改异常 `safe` / `code`（如 `cinder/exception.py:614-618` 的 `QuotaError`） | `cinder/api/middleware/fault.py:51-74` 的 `explanation` 暴露策略、`:47-50` 的日志跳过规则 | `safe=False` 时响应体无明细，排障须回到日志；跑 `cinder.tests.unit.api.middleware.test_faults` |
| 改 `RequestContext.to_dict` / `from_dict` 的上下文字段（`cinder/context.py:116-146`） | `cinder/api/middleware/auth.py:102-107` 注入的 `request_id`、日志 `ContextFormatter` | 字段缺失会导致跨进程日志无法串联；跑 `cinder.tests.unit.api.contrib.test_services` |

本页只承载「信号读取 → 根因定位 → 处置 → 验证」闭环；卷创建业务语义见 [创建卷流程](../business/create-volume.md)，备份恢复语义见 [备份与恢复流程](../business/backup-restore.md)，对外端点契约见 [API 参考](../contracts/api-reference.md)。以上任一源码改动后，必须重跑对应验证命令并同步更新上游 [错误码与异常传播字典](../contracts/error-codes.md) 中受影响的异常映射。
