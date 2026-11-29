---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [cinder/common/config.py, cinder/opts.py, cinder/service.py, cinder/volume/api.py, cinder/image/glance.py, cinder/compute/nova.py, cinder/keymgr/conf_key_mgr.py, cinder/context.py, cinder/scheduler/scheduler_options.py, cinder/__init__.py, cinder/test.py, cinder/tests/fixtures.py, cinder/policy.py, cinder/volume/drivers/hitachi/hbsd_iscsi.py, cinder/volume/drivers/hitachi/hbsd_fc.py, cinder/volume/drivers/hitachi/vsp_utils.py, etc/cinder/api-paste.ini, etc/cinder/policy.json]
symbols: [core_opts, global_opts, set_middleware_defaults, list_opts, service_opts, SchedulerOptions.get_configuration, ConfKeyManager, novaclient, RequestContext, policy.init]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md]
---

# 配置项、环境变量与动态开关全集

本页收敛 Cinder 全进程的 oslo.cfg 选项分组、进程环境变量、运行时动态策略与下游凭据安全规则。配置唯一入口是 `cinder/common/config.py:36-37` (`CONF`, `logging.register_options`)；`cinder/opts.py:212-407` (`list_opts`) 以 `oslo.config.opts` 入口导出全部分组供 `tox -e genopts` 再生成。

## 1. 配置覆盖优先级链

优先级链为：`命令行显式参数` > `实例配置文件 cinder.conf 中的分组选项` > `调度器 JSON 动态文件（scheduler_json_config_location）` > `代码内 default 默认值`。环境变量**不**参与业务配置覆盖——全仓 `os.getenv` / `os.environ` 仅命中测试基座、测试 fixtures 与 Hitachi 驱动的 locale 写入（见第 2 节）。

符号级装配链：

```text
进程启动（cinder-api / cinder-volume / cinder-scheduler）
  ├─ cinder/common/config.py:36-37  CONF = cfg.CONF; logging.register_options(CONF)
  ├─ cinder/common/config.py:45     CONF.register_cli_opts(core_opts)          # state_path
  ├─ cinder/common/config.py:218-219 CONF.register_opts(core_opts/global_opts)
  ├─ 模块导入期分组注册
  │   ├─ cinder/service.py:86          service_opts（周期/监听/workers）
  │   ├─ cinder/volume/api.py:80-83    allow_force_upload/volume_host/volume_same_az/az_cache_time
  │   ├─ cinder/image/glance.py:63-64  glance_opts + glance_core_properties_opts
  │   ├─ cinder/compute/nova.py:79-82  old_opts(DEFAULT) + nova/session/auth 三组注册到 [nova]
  │   ├─ cinder/keymgr/conf_key_mgr.py:52  key_mgr_opts -> [key_manager]
  │   ├─ cinder/context.py:41          context_opts(DEFAULT)
  │   └─ cinder/scheduler/scheduler_options.py:39  scheduler_json_config_location
  ├─ cinder/cmd/api.py:47-63           config.set_middleware_defaults() -> cinder/common/config.py:222-247 cors.set_defaults(...)
  └─ cinder/scheduler/scheduler_options.py:84-103  SchedulerOptions.get_configuration() 按 mtime 重载 JSON
```

`list_opts()` 导出 9 个顶层组：`backend`（`cinder/opts.py:214-217`）、`brcd_fabric_example`（`:218-222`）、`cisco_fabric_example`（`:223-227`）、`coordination`（`:228-231`）、`DEFAULT`（`:232-282`）、`fc-zone-manager`（`:283-288`）、`key_manager`（`:289-292`）、`nova_group`（`:293-298`）、`backend_defaults`（`:299-407`）。注意 `nova_group` 只是导出名，实际注册组名是 `nova`（`cinder/compute/nova.py:70,80-82`）。

## 2. 进程环境变量全集（100% 扫描 getenv / environ）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为与边界影响 | 读取锚点（`路径:行号`） |
|---|---|---|---|---|---|
| `EVENTLET_NO_GREENDNS` | `str` | 被强制写为 `yes` | 否（代码赋值） | 兼容 pythondsn，禁用 eventlet green DNS；影响所有进程解析行为，不是外部注入项 | `cinder/__init__.py:18` |
| `OS_TEST_TIMEOUT` | `int`（字符串解析） | `0` | 否 | 单测全局超时秒数；非整数退化为 `0`（不设超时），大于 0 时装 `Timeout` fixture | `cinder/test.py:132-139` |
| `OS_STDOUT_CAPTURE` | `bool`（`bool_from_string`） | 无（`None` 视为假） | 否 | 单测将 stdout 换为 `StringStream`，不加载则保持真实 stdout | `cinder/test.py:143-147` |
| `OS_STDERR_CAPTURE` | `bool`（`bool_from_string`） | 无（`None` 视为假） | 否 | 单测将 stderr 换为 `StringStream` | `cinder/test.py:143-144,148-150` |
| `OS_DEBUG` | `bool`（白名单真值） | 无 | 否 | 测试 fixtures 提升调试输出 | `cinder/tests/fixtures.py:79` |
| `LANG` | `str` | 被强制写为 `C` | 否（驱动赋值） | Hitachi HBSD iSCSI/FC 与 VSP 命令行工具统一 locale，避免输出本地化后解析失败；仅在驱动调用路径生效 | `cinder/volume/drivers/hitachi/hbsd_iscsi.py:68`、`cinder/volume/drivers/hitachi/hbsd_fc.py:60`、`cinder/volume/drivers/hitachi/vsp_utils.py:576` |

边界结论：`cinder/api`、`cinder/volume`、`cinder/scheduler`、`cinder/db` 业务路径没有 `os.getenv` 读取；上表 6 项全部来自测试基座、测试 fixtures 或厂商驱动。部署时调配置应改 `cinder.conf` 分组，而非注入环境变量。环境侧说明见 [环境说明](../devops/env.md)。

## 3. 关键 oslo.cfg 选项表（按分组）

### 3.1 DEFAULT：核心与 API 服务

| 配置键 | 类型 | 默认值 | 取值范围 / 说明 | 生效与副作用 | 锚点 |
|---|---|---|---|---|---|
| `state_path` | `StrOpt` | `/var/lib/cinder` | CLI 级注册；旧名 `pybasedir` | 状态文件根目录 | `cinder/common/config.py:39-45` |
| `my_ip` | `HostAddressOpt` | `netutils.get_my_ipv4()` | 自动探测本机 IPv4 | 对外通告地址 | `cinder/common/config.py:48-50` |
| `host` | `HostAddressOpt` | `socket.gethostname()` | 不要求是 FQDN | 服务主机标识，参与 RPC topic | `cinder/common/config.py:116-120` |
| `storage_availability_zone` | `StrOpt` | `nova` | 可按后端用 `backend_availability_zone` 覆盖 | 节点默认可用域 | `cinder/common/config.py:121-126` |
| `default_availability_zone` | `StrOpt` | 无 | 未设时回退 `storage_availability_zone` | 新建卷默认域 | `cinder/common/config.py:127-130` |
| `allow_availability_zone_fallback` | `BoolOpt` | `false` | 请求域不可用时回退默认域而非失败 | 改变调度失败语义 | `cinder/common/config.py:131-136` |
| `enabled_backends` | `ListOpt` | 无 | 每个名字对应一个同名 `[CONFIG]` 组 | 决定 `cinder-volume` 启动哪些 backend 实例 | `cinder/common/config.py:170-173` |
| `auth_strategy` | `StrOpt` | `keystone` | `noauth` / `keystone` | 选择 api-paste 认证流水线 | `cinder/common/config.py:165-169` |
| `enable_v1_api` / `enable_v2_api` / `enable_v3_api` | `BoolOpt` | `false` / `true` / `true` | 前两项已标记弃用 | 控制版本装配；paste 仍保留 `/v1`、`/v2`、`/v3` 路由 | `cinder/common/config.py:85-95`、`etc/cinder/api-paste.ini:7-10` |
| `api_rate_limit` | `BoolOpt` | `true` | 遗留开关 | 请求体大小限制实际由 `sizelimit` 过滤器承担 | `cinder/common/config.py:96-98`、`etc/cinder/api-paste.ini:49-50` |
| `volume_manager` / `backup_manager` / `scheduler_manager` | `StrOpt` | `cinder.volume.manager.VolumeManager` 等三类全限定名 | 可替换为自定义 Manager | 决定服务加载类 | `cinder/common/config.py:107-115` |
| `volume_api_class` / `backup_api_class` / `transfer_api_class` / `group_api_class` | `StrOpt` | 各自 `cinder.*.api.API` 全限定名 | 可替换 | 决定 API 层实现类 | `cinder/common/config.py:159-185` |
| `rootwrap_config` | `StrOpt` | `/etc/cinder/rootwrap.conf` | LVM 等本地命令提权配置 | 影响 rootwrap 命令白名单 | `cinder/common/config.py:145-148` |
| `monkey_patch` / `monkey_patch_modules` | `BoolOpt` / `ListOpt` | `false` / `[]` | 模块/装饰器列表 | eventlet 打补丁范围 | `cinder/common/config.py:149-154` |
| `service_down_time` | `IntOpt` | `60` | 秒 | 超时未上报即判定服务宕机 | `cinder/common/config.py:155-158` |
| `report_interval` / `periodic_interval` / `periodic_fuzzy_delay` | `IntOpt` | `10` / `60` / `60` | 秒；`periodic_fuzzy_delay=0` 关闭抖动 | 状态上报与周期任务节奏 | `cinder/service.py:57-69` |
| `osapi_volume_listen` / `osapi_volume_listen_port` / `osapi_volume_workers` / `osapi_volume_use_ssl` | `StrOpt` / `PortOpt` / `IntOpt` / `BoolOpt` | `0.0.0.0` / `8776` / 无（等于 CPU 数）/ `false` |  workers 为空时按 CPU 数 | API 监听套接字与 SSL 包装 | `cinder/service.py:70-82` |
| `enable_force_upload` | `BoolOpt` | `false` | 打开后允许在支持后端对 in-use 卷强制上传 | 扩大 `upload_to_image` 能力面 | `cinder/volume/api.py:58-64` |
| `snapshot_same_host` | `BoolOpt` | `true` | 从快照建卷固定在快照所在 host | 影响调度与数据拷贝路径 | `cinder/volume/api.py:65-68` |
| `cloned_volume_same_az` | `BoolOpt` | `true` | 克隆卷与快照/源卷同 AZ | 约束调度候选 | `cinder/volume/api.py:69-72` |
| `az_cache_duration` | `IntOpt` | `3600` | 秒 | AZ 查询内存缓存时长 | `cinder/volume/api.py:73-77` |
| `cinder_internal_tenant_project_id` / `cinder_internal_tenant_user_id` | `StrOpt` | 无 | 内部租户身份 | 卷操作使用的内部上下文 | `cinder/context.py:31-38` (`RequestContext`) |
| `scheduler_json_config_location` | `StrOpt` | 空串 | 调度器 JSON 绝对路径 | 为空则禁用动态配置重载 | `cinder/scheduler/scheduler_options.py:32-39` |

### 3.2 Glance 与镜像（DEFAULT）

| 配置键 | 类型 | 默认值 | 生效与副作用 | 锚点 |
|---|---|---|---|---|
| `glance_api_servers` | `ListOpt` | `None` | 非空时直接作为端点列表，跳过 catalog 查询 | `cinder/common/config.py:51-55` |
| `glance_api_version` | `IntOpt` | `2` | 已标记计划移除（自 11.0.0） | `cinder/common/config.py:56-61` |
| `glance_num_retries` | `IntOpt` | `0`（`min=0`） | 实际尝试次数为 `1 + 该值` | `cinder/common/config.py:62-65` |
| `glance_api_insecure` | `BoolOpt` | `false` | 为 `true` 时跳过 TLS 证书校验，属安全边界放宽 | `cinder/common/config.py:66-70` |
| `glance_api_ssl_compression` | `BoolOpt` | `false` | 关闭协商可提升高带宽场景吞吐 | `cinder/common/config.py:71-77` |
| `glance_ca_certificates_file` | `StrOpt` | 无 | CA 证书路径 | `cinder/common/config.py:78-80` |
| `glance_request_timeout` | `IntOpt` | 无 | 为空时采用 glanceclient 默认超时 | `cinder/common/config.py:81-84` |
| `allowed_direct_url_schemes` | `ListOpt` | `[]` | 允许 `file` / `cinder` 直接下载 | `cinder/image/glance.py:43-47` |
| `glance_catalog_info` | `StrOpt` | `image:glance:publicURL` | service_type:service_name:endpoint_type 三段式，仅在未提供 `glance_api_servers` 时使用 | `cinder/image/glance.py:48-53` |
| `glance_core_properties` | `ListOpt` | `checksum, container_format, disk_format, image_name, image_id, min_disk, min_ram, name, size` | 决定镜像核心属性注入范围 | `cinder/image/glance.py:55-60` |

### 3.3 [nova] 与遗留 nova_* 项

| 配置键 | 类型 | 默认值 | 生效与副作用 | 锚点 |
|---|---|---|---|---|
| `region_name` | `StrOpt` | 无 | 多 region Keystone 选择；旧名 `os_region_name`（DEFAULT 组）已弃用 | `cinder/compute/nova.py:52-57` |
| `interface` | `StrOpt` | `public` | `public` / `admin` / `internal`，决定 catalog 端点类型 | `cinder/compute/nova.py:58-63` |
| `token_auth_url` | `StrOpt` | 无 | 使用当前用户 token 连接 Nova 时的认证地址 | `cinder/compute/nova.py:64-67` |
| session / auth 公共项 | `ks_loading.get_session_conf_options` / `get_auth_common_conf_options` | 由 keystoneauth 决定 | `privileged_user=True` 且配置了 `auth_type` 时优先走该组构造认证插件 | `cinder/compute/nova.py:73-77,121-123` |
| `nova_catalog_info` / `nova_catalog_admin_info` | `StrOpt` | `compute:Compute Service:publicURL` | DEFAULT 组遗留项，已标记弃用 | `cinder/compute/nova.py:31-42` |
| `nova_endpoint_template` / `nova_endpoint_admin_template` | `StrOpt` | 无 | DEFAULT 组遗留项，覆盖 catalog 查询，已标记弃用 | `cinder/compute/nova.py:43-49` |

### 3.4 [key_manager]

| 配置键 | 类型 | 默认值 | 生效与副作用 | 锚点 |
|---|---|---|---|---|
| `fixed_key` | `StrOpt` | 无 | 十六进制固定密钥；`ConfKeyManager` 返回单一密钥，旧组名 `keymgr` 已弃用 | `cinder/keymgr/conf_key_mgr.py:45-52` |

通过 `castellan.key_manager` 抽象可切换到 Barbican 等外部实现；本组只描述本地固定密钥后端。

### 3.5 [backend] / [backend_defaults] 及其他导出组

| 导出组名 | 主要内容 | 锚点 |
|---|---|---|
| `backend` | `cinder_cmd_volume.host_opt`，单 backend 的 host 覆盖 | `cinder/opts.py:214-217` |
| `backend_defaults` | 通用卷驱动项 + 五十余个厂商/协议选项集（block_device、LVM、NFS、RBD、NetApp、Hitachi、EMC、IBM、VMware 等） | `cinder/opts.py:299-407` |
| `coordination` | `cinder_coordination.coordination_opts`，服务间锁与协调 | `cinder/opts.py:228-231` |
| `fc-zone-manager` | Brocade/Cisco 交换机分区项与 zone manager 项 | `cinder/opts.py:283-288` |
| `brcd_fabric_example` / `cisco_fabric_example` | 示例 fabric 配置组 | `cinder/opts.py:218-227` |

`cinder/opts.py:16-22` 明确声明该文件由 `tox -e genopts` 生成，禁止手改；新增选项必须先改定义模块再重新生成。相关下游见 [镜像服务契约](../integrations/downstream/glance.md)、[Nova 契约](../integrations/downstream/nova.md) 与 [密钥管理契约](../integrations/downstream/key-manager.md)。

## 4. 动态运行时策略

| 所属配置域（存储位置） | 配置键 / 规则 | 类型 | 默认值 | 生效时机与副作用 | 读写校验锚点 |
|---|---|---|---|---|---|
| `etc/cinder/policy.json` | `admin_or_owner` | 策略表达式 | `is_admin:True or (role:admin and is_admin_project:True) or project_id:...` | 默认规则基线，`default` 指向它 | `etc/cinder/policy.json:2-3` |
| `etc/cinder/policy.json` | `admin_api` | 策略表达式 | `is_admin:True or (role:admin and is_admin_project:True)` | 管理动作门禁 | `etc/cinder/policy.json:5` |
| `etc/cinder/policy.json` | `volume:create`、`backup:create`、`group:create`、`volume:attachment_create`、`volume:accept_transfer` | 空表达式 | 空串（放开） | 允许普通项目调用；空串是显式放行而非缺配置 | `etc/cinder/policy.json:7,98,133,108,89` |
| `etc/cinder/policy.json` | `volume:force_delete`、`volume_extension:types_manage:*`、`clusters:*`、`workers:cleanup` | `rule:admin_api` | 管理员限定 | 特权操作，误放开会越权 | `etc/cinder/policy.json:10,34-41,157-161` |
| `etc/cinder/policy.json` | `consistencygroup:*` | `group:nobody` | 全部拒绝 | 遗留 CG API 在本版本实质禁用 | `etc/cinder/policy.json:117-126` |
| 策略引擎 | `policy_opts.set_defaults(CONF, 'policy.json')` + `policy.init()` | 文件 + 单例 `Enforcer` | 默认文件名 `policy.json` | `_ENFORCER` 只初始化一次，因此文件变更需重启 API 进程才生效 | `cinder/policy.py:25-34` |
| `cinder.conf` | `enabled_backends` | `ListOpt` | 无 | 每名字必须对应同名 `[CONFIG]` 组；改动需重启 `cinder-volume`，Ocata 起不支持在 DEFAULT 段直接配驱动 | `cinder/common/config.py:170-173`、`cinder/opts.py:214-217` |
| 调度器 JSON 文件 | `scheduler_json_config_location` | 文件绝对路径 | 空串（禁用） | 路径为空直接返回缓存；`last_checked` 5 分钟内不重复读；mtime 变大才重载；解码失败记异常并返回空字典 | `cinder/scheduler/scheduler_options.py:32-39,72-103` |
| `etc/cinder/api-paste.ini` | composite `/`、`/v1`、`/v2`、`/v3` | paste 路由 | 见文件 | 由 `cinder.api:root_app_factory` 分发到各版本应用 | `etc/cinder/api-paste.ini:5-10` |
| `etc/cinder/api-paste.ini` | `noauth` / `keystone` / `keystone_nolimit` 三条流水线 | 中间件链 | 每条链以 `apiv1` / `apiv2` / `apiv3` 结尾 | 顺序为 cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler →（authtoken → keystonecontext 或 noauth）→ apivN；`auth_strategy` 决定走哪条 | `etc/cinder/api-paste.ini:12-28,46-50,71-75`、`cinder/common/config.py:165-169` |
| oslo.middleware CORS | `cors.set_defaults` 的 allow/expose headers 与 allow_methods | 代码内默认值 | 10 个允许头、5 个暴露头、6 个方法 | API 进程启动时经 `set_middleware_defaults()` 注入，覆盖 paste `cors` 过滤器默认值 | `cinder/common/config.py:222-247`、`etc/cinder/api-paste.ini:36-38` |

## 5. 下游端点与凭据安全规则

| 下游目标 | 地址 / 模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 源码锚点 |
|---|---|---|---|---|
| Glance | `glance_api_servers` 优先；否则 `glance_catalog_info` 查 catalog；TLS 由 `glance_api_insecure`、`glance_ca_certificates_file` 控制 | token 取自请求上下文，不写入配置文件；`insecure=true` 会跳过证书校验，需显式评审 | 无端点时按 catalog 解析；重试次数为 `1 + glance_num_retries` | `cinder/common/config.py:51-84`、`cinder/image/glance.py:42-65` |
| Nova | `[nova]` 的 `region_name`、`interface`、`token_auth_url` + keystoneauth session/auth 选项 | 密码类选项一律只登记配置名，不写真实值；`privileged_user=True` 时优先 `[nova].auth_type` | 无 `auth_type` 时回退遗留 `os_privileged_user_*`；再无则使用请求 token 构造 `identity.Token` | `cinder/compute/nova.py:52-82,107-146`、`cinder/common/config.py:186-215` |
| Key Manager | `[key_manager] fixed_key`（hex） | 按敏感值处理：不回显、不写日志；虽未显式标 `secret=True`，仍视为密钥 | 本地 `ConfKeyManager` 返回固定密钥；可经 castellan 切换到 Barbican | `cinder/keymgr/conf_key_mgr.py:45-52` |
| 存储后端 / 备份驱动 | `[backend_defaults]` 与各 `[CONFIG]` 后端组；备份驱动项在 DEFAULT | 各厂商密码项遵循 `secret=True` 约定；本页只列配置名与脱敏规则 | 未启用 backend 时不启动对应 `cinder-volume` 实例 | `cinder/opts.py:238-247,299-407` |
| FC 分区交换机 | `[fc-zone-manager]`、`[brcd_fabric_example]`、`[cisco_fabric_example]` | 交换机登录凭据不写入本页；按各驱动选项的 `secret=True` 标记处理 | 未配置 fabric 时分区操作不可用 | `cinder/opts.py:218-227,283-288` |
| 数据库与 RPC | `db_opts`、`db_driver_opt`、`coordination_opts` | `sql_connection` 含内联凭据时由 `wait()` 整体屏蔽 | RPC 为 oslo.messaging 内部总线，非外部黑盒 | `cinder/opts.py:228-231,255-256`、`cinder/service.py:647-659` |

凭据类选项的脱敏规则统一如下：

| 配置名 | 所属组 | 敏感标记 | 脱敏规则 | 锚点 |
|---|---|---|---|---|
| `os_privileged_user_password` | DEFAULT | 显式 `secret=True` | 只写配置名，绝不写真实值；日志按 `_password` 子串整体屏蔽 | `cinder/common/config.py:194-201`、`cinder/service.py:651-656` |
| `os_privileged_user_name` / `os_privileged_user_tenant` / `os_privileged_user_auth_url` | DEFAULT | 未标 `secret=True`，已弃用 | 账户与租户标识可输出但属凭据组；优先改用 `[nova]` 认证 | `cinder/common/config.py:186-215`、`cinder/compute/nova.py:124-139` |
| keystoneauth 生成的 password / auth_secret 类项 | nova | 由 `ks_loading` 生成 | 只写配置名，不写真实值；以 `[nova].auth_type` 为启用前提 | `cinder/compute/nova.py:75-77,121-123` |
| `fixed_key` | key_manager | 未标 `secret=True`（hex 密钥） | 按敏感值处理，不回显、不写日志；日志按 `_key` 子串屏蔽 | `cinder/keymgr/conf_key_mgr.py:45-52`、`cinder/service.py:653` |
| `sql_connection` | DEFAULT（DB） | 含内联凭据 | 连接串含 `mysql:` / `postgresql:` 时不打印具体值 | `cinder/service.py:653-655` |

## 6. 共变耦合与修改清单（Co-Change Playbook）

| 变更点 | 联动修改 | 隐式陷阱 | 验证命令 / 证据 |
|---|---|---|---|
| 新增或改选项 | 定义模块 `cfg.*Opt` → `CONF.register_opts` → 重生成 `cinder/opts.py` → 更新本页表格 → 补齐对应单测 | `cinder/opts.py:16-22` 禁止手改；漏重生成会导致 `list_opts()` 与运行期注册不一致 | `tox -e genopts` 后确认 `cinder/opts.py` 无残留 diff；配置单测基线 `cinder/tests/unit/test_volume_configuration.py` |
| 调整 `[nova]` 认证 | `cinder/compute/nova.py:31-82` 注册 → `novaclient()` 认证优先级 `:107-146` → 下游 Nova 契约页 → 密码脱敏规则 | `auth_type` 存在时会绕过遗留 `os_privileged_user_*`；两者并存时行为漂移 | 校验 `privileged_user` 两条分支均可构造认证插件 |
| 调整 Glance 连接 | `cinder/common/config.py:47-84` → `cinder/image/glance.py:42-65` → 下游 Glance 契约页 | `insecure=true` 放宽 TLS 校验；`glance_num_retries` 决定实际尝试次数 | 核对 catalog 与直连端点两条路径 |
| 轮换 `fixed_key` | `cinder/keymgr/conf_key_mgr.py:45-52` → 密钥管理契约页 → 数据重加密 | 更换密钥会使既有加密卷无法解密，须先完成数据迁移 | 核对 `ConfKeyManager` 读取路径与 `_get_key` 派生 |
| 修改 `etc/cinder/policy.json` | 策略表达式 → 集成测试权限矩阵 → 下游部署页 | 空串是放行；`_ENFORCER` 单例导致不重启不生效 | 逐条比对 `admin_or_owner` / `admin_api` / `group:nobody` 三类规则 |
| 修改 `etc/cinder/api-paste.ini` | 中间件顺序 → CORS 默认值 `cinder/common/config.py:222-247` → API 服务页 | `keystone_nolimit` 链仍包含 `sizelimit`；`enable_v1_api=false` 时 paste 路由仍存在 | 按 `auth_strategy` 走通 noauth 与 keystone 两条链 |
| 修改 `enabled_backends` | 每 backend 同名 `[CONFIG]` 组 → 调度器统计 → 重启 `cinder-volume` | Ocata 起不支持 DEFAULT 段直接配驱动；缺同名组会导致启动失败 | 核对 `cinder/opts.py:214-217` 导出与各 backend 分组一一对应 |

全仓配置唯一真相源是 `cinder/common/config.py` 与各选项定义模块；`cinder/opts.py` 只是生成产物，运行时策略分别落在 `etc/cinder/policy.json`、`etc/cinder/api-paste.ini` 与调度器 JSON 文件中，三者更新节奏彼此独立。整体架构与进程装配见 [系统架构总览](../overview/system-architecture.md)，集成入口见 [集成索引](../integrations/index.md)。
