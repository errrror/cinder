---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: []
symbols: []
upstream: [INDEX.md]
downstream: []
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

本页界定本套 `.wally/docs/` 的核验快照、仓库外不可见服务以及运行期动态注入点，防止 Agent 把仓外实现或弱命中当成本仓字面证据。本仓为单仓模式，所有 `path:line` 锚点相对仓库根，Agent 可直接 `Read(path, offset, limit)` 回读。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c48000` @ `50b6493bf563f7fdc11c82f6e856cabda111f1b3`（由 `git rev-parse HEAD` 与 `git rev-parse --abbrev-ref HEAD` 现场读取确认）。
- **生成模式与语言**：`FULL` 全量生成，`TARGET_LANG = zh-CN`；无 `TASK.md` / `kb_id`，按 Mode B 生成。
- **单仓模式**：`source_paths` 统一写仓库根相对路径，不引入多仓工作区前缀与 `repo_deps` 跨仓边。

**已建档源码目录清单（FULL 全量覆盖）**

| 领域 | 已完整扫描的源码目录 / 文件 | 代表锚点 |
|---|---|---|
| 入口与装配 | `cinder/cmd/`、`cinder/service.py`、`cinder/wsgi/`、`etc/cinder/api-paste.ini` | `cinder/cmd/api.py:50` (`CONF`)、`cinder/wsgi/wsgi.py:38-46` (`initialize_application`) |
| 核心业务与持久化 | `cinder/volume/`、`cinder/scheduler/`、`cinder/rpc.py`、`cinder/db/`、`cinder/objects/`、`cinder/volume/flows/` | `cinder/volume/manager.py:249`、`cinder/db/api.py:232` (`volume_create`) |
| 外部下游封装 | `cinder/image/glance.py`、`cinder/compute/nova.py`、`cinder/keymgr/`、`cinder/zonemanager/`、`cinder/volume/drivers/`、`cinder/volume/targets/`、`cinder/brick/local_dev/`、`cinder/backup/drivers/` | `cinder/image/glance.py:85-104` (`_create_glance_client`)、`cinder/compute/nova.py:107-167` (`novaclient`) |
| 配置 / 错误 / 安全 | `cinder/common/config.py`、`cinder/opts.py`、`cinder/exception.py`、`cinder/context.py`、`cinder/policy.py`、`cinder/quota.py` | `cinder/common/config.py:222` (`set_middleware_defaults`)、`cinder/opts.py:212` (`list_opts`) |
| 测试与依赖清单 | `cinder/tests/`、`tox.ini`、`requirements.txt`、`test-requirements.txt`、`setup.cfg` | `setup.cfg:27-58` (`entry_points`)、`requirements.txt:41` (`python-glanceclient`) |

**外部 SDK 依赖出处**：`requirements.txt:40` (`python-barbicanclient`)、`requirements.txt:41` (`python-glanceclient`)、`requirements.txt:43` (`python-novaclient`)、`requirements.txt:44` (`python-swiftclient`)、`requirements.txt:23` (`oslo.messaging`)、`requirements.txt:28` (`oslo.rootwrap`)、`requirements.txt:36` (`PasteDeploy`)、`requirements.txt:55` (`stevedore`)、`requirements.txt:59` (`oslo.vmware`)、`requirements.txt:64` (`castellan`)。这些 SDK 是出向黑盒的客户端侧，不含服务端实现。

**外部权威页（仅链接、不改写、不计入 codewiki 页）**：`apis/`、`devops/`、`sqls/`、`unittest/`、`integration_test/` 为 SOP 外部权威引用页，无 8 键 YAML 头且含模板占位符；本页与后续生成只在 [总索引](../INDEX.md) 中链接它们，不覆盖、不改写、不计入 codewiki 页统计。

**生成物可信度声明**：本套页面全部为 `status: draft`、`origin: generated`；全仓当前无 `origin: human` 或 `status: verified` 页。Agent 改动核心逻辑前必须按页内 `path:line` 回读源码字面核验，禁止以本页摘要代替源码。下游封装已生成的 5 个页面为 [Glance](../integrations/downstream/glance.md)、[Nova](../integrations/downstream/nova.md)、[Key Manager](../integrations/downstream/key-manager.md)、[FC 分区](../integrations/downstream/fc-zoning.md)、[备份存储](../integrations/downstream/backup-storage.md)，其字典契约以各页为准。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

以下目标仅在本仓库内存在出向调用封装、字符串驱动加载或 CLI 调用，其服务端内部实现不在本仓库内。出向请求 / 响应字典契约已按本仓代码记录于 [集成总览](../integrations/index.md) 及下游封装页，但远端内部逻辑严禁猜测。

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| Glance 镜像服务 | `cinder/image/glance.py:85-104` (`_create_glance_client`)、`cinder/image/glance.py:107-144` (`get_api_servers`)、`cinder/image/glance.py:147` (`GlanceClientWrapper`)、`cinder/image/glance.py:179-217` (`call`) | 请求字典键 `insecure` / `ssl_compression` / `cacert` / `token` / `timeout` / `global_request_id`；catalog 解析与 shuffle/cycle；`retry_excs` 为 ServiceUnavailable / InvalidEndpoint / CommunicationError，`num_attempts=1+CONF.glance_num_retries`，HTTPOverLimit 映射 `ImageLimitExceeded`；`_extract_query_params` 接受 filters / marker / limit / sort_key / sort_dir | Glance 服务端镜像元数据与存储后端、真实线上限流配额、`glance_api_servers` / catalog 端点的环境实际值 |
| Nova 计算服务 | `cinder/compute/nova.py:107-167` (`novaclient`)、`cinder/compute/nova.py:173-176` (`_get_volume_extended_event`)、`cinder/compute/nova.py:178-203` (`_send_events`) | keystoneauth 的 `identity.Token` / `identity.Password` + session；`NOVA_API_VERSION=2.1`；extensions 含 assisted_volume_snapshots / list_extensions / server_external_events；事件字典 `{"name": "volume-extended", "server_uuid": ..., "tag": volume_id}`；响应逐项校验 `code==200`；`extend_volume` 使用 `api_version='2.51'` | Nova server 内部状态、事件实际投递结果与重试、调度决策与配额 |
| Keystone 身份服务 | `cinder/compute/nova.py:121-154` (`load_auth_from_conf_options` / `identity.Token`)、`etc/cinder/api-paste.ini:74-75` (`authtoken`)、`cinder/context.py:83-91` (`service_catalog` 白名单) | token / 密码插件构造、`[nova]` 段认证选项；`authtoken` 指向 `keystonemiddleware.auth_token:filter_factory`；service catalog 白名单仅 identity / compute / object-store / image | Keystone token 签发与撤销、endpoint catalog 真值、角色 / 域策略判定 |
| Barbican 密钥服务 | `cinder/keymgr/__init__.py:41-52` (`api_class` / `BarbicanKeyManager`)、`cinder/keymgr/conf_key_mgr.py:57` (`ConfKeyManager`)、`cinder/keymgr/conf_key_mgr.py:80-88` (`_get_key`)、`cinder/keymgr/conf_key_mgr.py:132` (`delete`) | 经 `castellan.key_manager` 抽象对接；`fixed_key` 选项注册于 `key_manager` 组；`_get_key` 以 `unhexlify` → `SymmetricKey('AES', len*8, bytes)` 还原密钥；`key_id` 为固定 UUID | Barbican secret 存储后端、真实密钥材料、租户 ACL 与审计策略 |
| FC 交换机 | `cinder/zonemanager/fc_zone_manager.py:80` (`ZoneManager`)、`cinder/zonemanager/drivers/brocade/brcd_fc_zone_driver.py`、`cinder/zonemanager/drivers/brocade/brcd_http_fc_zone_client.py`、`cinder/zonemanager/drivers/brocade/brcd_fc_zone_client_cli.py`、`cinder/zonemanager/drivers/cisco/cisco_fc_zone_client_cli.py` | `zone_driver` / `zoning_policy` 配置选项；Brocade 的 HTTP 与 SSH CLI 客户端、Cisco 的 SSH CLI 客户端出向调用封装 | 交换机内部 zone / alias 配置、真实 WWPN 分区状态、设备凭据与固件行为 |
| 存储阵列与后端 | `cinder/volume/manager.py:249` (`importutils.import_object(volume_driver)`)、`cinder/volume/drivers/`、`cinder/volume/targets/`、`cinder/brick/local_dev/lvm.py` | 23 个顶层驱动 .py 与 netapp / emc 等厂商子目录；后端类由配置字符串动态加载；LVM 命令封装经 rootwrap 提权 | 阵列固件内部、真实 LUN / 快照 / 复制能力、厂商 SDK 远端实现与设备健康状态 |
| 备份存储 | `cinder/backup/manager.py:61` (`backup_driver` opt)、`cinder/backup/manager.py:103` (`_map_service_to_driver`)、`cinder/backup/drivers/`、`requirements.txt:44` (`python-swiftclient`) | Swift / Ceph / NFS / Posix / GlusterFS / TSM / Google 驱动封装；`backup_driver` 字符串映射与 `get_backup_driver` 调用链 | 对象存储 / 文件系统的真实远端后端、跨区域复制与限流配额 |
| 消息队列与 RPC 传输 | `cinder/rpc.py:55` (`init`)、`cinder/rpc.py:150` (`get_server`)、`cinder/rpc.py:79` (`cleanup`)、`cinder/volume/rpcapi.py:26` (`VolumeAPI`)、`cinder/scheduler/rpcapi.py:26` (`SchedulerAPI`)、`cinder/backup/rpcapi.py:30` (`BackupAPI`)、`cinder/common/constants.py:26` (`VOLUME_TOPIC`) | 服务间 RPC 封装是本仓内部总线（非外部黑盒）：topic / server 常量、cast / call 包装、volume host 专属 topic `cinder-volume.<host>` 与 cluster topic；已核实消息字典与端点方法名 | 底层 AMQP broker 守护进程、传输层拓扑、真实投递确认与消息堆积状态；broker 不在本仓内 |
| 数据库服务 | `cinder/db/api.py:132` (`service_create`)、`cinder/db/api.py:232` (`volume_create`)、`cinder/db/api.py:259` (`volume_get`)、`cinder/db/api.py:304` (`volume_update`)、`cinder/db/api.py:419` (`snapshot_create`)、`cinder/db/sqlalchemy/`、`cinder/objects/` | DB API 函数签名与参数化 SQL 调用、SQLAlchemy 模型与迁移脚本、objects 层的 `register_all` | 真实数据库实例、schema 迁移执行结果、DB 服务配置值与备份恢复策略（权威 SQL 口径见 `sqls/`，仅链接不改写） |

共 9 类仓外黑盒目标；其中消息队列一行特指“RPC 封装在本仓、broker 在仓外”的传输边界，与其余 8 行的纯服务端黑盒相区分。

## 3. 动态分发与运行期注入边界

下列机制依赖运行期外部文件、入口点注册或字符串反射；静态源码分析无法穷举实际生效的类与配置，修改或排障时必须结合运行环境确认。

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `setup.cfg:28-37` (`cinder.scheduler.filters`)、`setup.cfg:38-43` (`cinder.scheduler.weights`) | entry_points 注册 AvailabilityZoneFilter / CapacityFilter / DriverFilter 等过滤器与 ChanceWeigher / CapacityWeigher / GoodnessWeigher 等权重类，运行期由 `cinder/scheduler/host_manager.py:380-386` 的 `BackendFilterHandler` 与 `importutils.import_object(CONF.scheduler_weight_handler, ...)` 动态加载 | 候选类集合由已安装包 entry_points 决定，非源码硬编码；排障先核对环境中实际安装的入口点 |
| `setup.cfg:48-58` (`console_scripts` / `wsgi_scripts`) | 8 个 console 脚本与 `cinder-wsgi` 指向 `cinder.wsgi.wsgi:initialize_application`；`cinder/wsgi/wsgi.py:38-46` 通过 `wsgi.Loader(CONF).load_app('osapi_volume')` 交给 PasteDeploy 装配 | 进程入口由安装包决定；新增脚本须同步修改 entry_points 与部署单元 |
| `setup.cfg:44-47` (`oslo.config.opts` / `oslo.config.opts.defaults`) | `cinder.opts:list_opts` 与 `cinder.common.config:set_middleware_defaults` 由 oslo.config 动态发现，决定配置项清单与中间件默认值 | 配置清单依赖入口点注册；`cinder/opts.py:212` 与 `cinder/common/config.py:222` 改签名会影响全局配置解析 |
| `etc/cinder/api-paste.ini:5-28` (composite / pipeline)、`etc/cinder/api-paste.ini:30-59` (filter / app factory) | PasteDeploy 字符串映射：`call:cinder.api:root_app_factory`、`keystonemiddleware.auth_token:filter_factory`、`cinder.api.v3.router:APIRouter.factory`；noauth / keystone / keystone_nolimit 三种 pipeline 顺序由 INI 决定 | 中间件顺序与认证链由 INI 而非源码固定；修改 INI 需重启服务并核对 `auth_strategy` |
| `cinder/cmd/api.py:50`、`cinder/cmd/volume.py:73`、`cinder/cmd/scheduler.py:48` (`CONF(sys.argv[1:], project='cinder')`) | `--config-file` 等命令行参数由 oslo.config 在运行期解析，外部 INI 内容不在 Git 仓内 | 测试用临时配置文件模拟，禁止假定默认值即生产值；`cinder/cmd/volume.py:110-112` 起不支持 DEFAULT 段配驱动 |
| `cinder/utils.py:308`、`cinder/utils.py:315`、`cinder/utils.py:324` (`importutils.import_class`) | 字符串到类 / 函数的反射调用，类名来自配置或外部输入 | 未安装的类会触发 `ImportError`；符号重命名须全局搜字符串引用 |
| `cinder/volume/manager.py:249` (`import_object(volume_driver)`) | 卷后端驱动类由 `enabled_backends` 下的 `volume_driver` 字符串指定并动态实例化 | 驱动名拼写错误只在运行期暴露；厂商驱动不在本仓时须查外部 SDK |
| `cinder/backup/manager.py:61` (`backup_driver` opt)、`cinder/backup/manager.py:103` (`_map_service_to_driver`) | 备份驱动由配置字符串映射，经 `get_backup_driver` 在调用期解析 | 备份后端切换需同步验证 `cinder/backup/drivers/` 内的实现与凭据 |
| `etc/cinder/rootwrap.conf:1-16` (`filters_path` / `exec_dirs`)、`setup.cfg:52` (`cinder-rootwrap = oslo_rootwrap.cmd:main`) | rootwrap 从 `/etc/cinder/rootwrap.d`、`/usr/share/cinder/rootwrap` 加载 filter 定义，`exec_dirs` 指向系统可执行路径；`cinder/brick/local_dev/lvm.py` 的命令经此提权 | 宿主 rootwrap 文件不在 Git 仓内；提权命令白名单随环境变化，新增命令须同步 filter 定义 |
| `cinder/keymgr/__init__.py:41-52` (`api_class`)、`cinder/keymgr/conf_key_mgr.py:57` (`ConfKeyManager`) | 密钥后端由 `key_manager.api_class` 配置字符串决定，默认回退到 castellan / Barbican 抽象 | 后端切换会改变密钥生命周期；测试须用固定密钥替代，禁止依赖外部 Barbican |

共 10 处动态分发与运行期注入边界；任一处改动都必须连同对应外部配置或已安装包一起验证。

## 共变耦合与修改清单（Co-Change Playbook）

- **出向契约链**：`cinder/image/glance.py:85-104` (`_create_glance_client`) 的请求字典键变更 → 同步 `cinder/image/glance.py:243-259` (`_extract_query_params`) 的 `accepted_params` → 更新 [Glance 下游封装](../integrations/downstream/glance.md) 与对应 fixture，验证命令 `python -m unittest cinder.tests.image.test_glance`。
- **Nova 事件链**：`cinder/compute/nova.py:173-176` (`_get_volume_extended_event`) 的事件字典改键 → `cinder/compute/nova.py:178-203` (`_send_events`) 的 `code==200` 校验 → [Nova 下游封装](../integrations/downstream/nova.md)，验证命令 `python -m unittest cinder.tests.compute.test_nova`。
- **驱动与入口点链**：`setup.cfg:28-43` 的 filter / weight 入口点 → `cinder/scheduler/host_manager.py:380-386` 的动态加载 → `cinder/volume/manager.py:249` 的驱动实例化 → 部署侧 `enabled_backends` 配置；新增类必须同时改 entry_points 与配置样例，否则只在运行期失败。
- **隐式陷阱**：`etc/cinder/api-paste.ini` 的三条 pipeline 与 `cinder/common/config.py:222` (`set_middleware_defaults`) 同时影响认证链，改一处须回读另一处；`cinder/context.py:83-91` 的 catalog 白名单收窄会连带影响 Glance 与 Nova 的端点解析；`etc/cinder/rootwrap.conf` 属宿主文件，修改不进 Git 仓，部署时须单独下发。
- **文档边界**：本页只声明认知边界，不改写 `apis/`、`devops/`、`sqls/`、`unittest/`、`integration_test/` 下的外部权威页；任何新增黑盒目标须先在本仓找到 `path:line` 字面证据，再按 [总索引](../INDEX.md) 的导航规则登记。
