---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [setup.py, setup.cfg, requirements.txt, cinder/cmd/api.py, cinder/cmd/volume.py, cinder/cmd/scheduler.py, cinder/cmd/backup.py, cinder/cmd/manage.py, cinder/cmd/rtstool.py, cinder/cmd/volume_usage_audit.py, cinder/service.py, cinder/wsgi/wsgi.py, cinder/wsgi/eventlet_server.py, etc/cinder/api-paste.ini, etc/cinder/api-httpd.conf, etc/cinder/rootwrap.conf, etc/cinder/rootwrap.d/volume.filters, cinder/common/config.py, cinder/common/constants.py, cinder/coordination.py, cinder/rpc.py]
symbols: [main, Service.create, Service.start, Service.stop, Service.wait, WSGIService.__init__, get_launcher, process_launcher, initialize_application, Server._set_socket_opts, Coordinator.start, Coordinator.get_lock, synchronized, set_middleware_defaults]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md]
---

# 部署产物、进程拓扑与持久化目录契约

本页从打包入口与真实启动脚本出发，给出 Cinder 的运行期进程拓扑、磁盘与配置目录契约、IPC/网络/提权边界及停机序列。**仓库未包含容器镜像定义，部署由 OpenStack 发行版打包**：本仓交付物是 Python 源码分发包，运行期由发行版（如 distro 软件包）落到 `/etc/cinder`、`/var/lib/cinder` 并由服务管理器拉起。配置项完整字典见 [配置契约](../contracts/configuration.md)。

## 1. 构建与打包资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与运行约束 |
|---|---|---|
| `setup.py:27-29` (`setuptools.setup`) | Python 源码分发包 | `setup_requires=['pbr>=2.0.0']`，全部元数据由 `pbr` 从 `setup.cfg` 与 `git` 读取，无编译型构建步骤。 |
| `setup.cfg:23-25` (`[files] packages`) | 安装包 `cinder` 顶层包 | 仅声明 `packages = cinder`，不含 `data_files` 段落；`/etc/cinder/*` 配置文件随发行版打包而非本仓 pip 安装。 |
| `setup.cfg:48-58` (`[entry_points] console_scripts / wsgi_scripts`) | 8 个命令行入口 + 1 个 WSGI 入口 | `cinder-api`/`cinder-scheduler`/`cinder-volume`/`cinder-backup`/`cinder-manage`/`cinder-rootwrap`/`cinder-rtstool`/`cinder-volume-usage-audit`；`cinder-wsgi` 供 Apache `mod_wsgi` 调用。 |
| `setup.cfg:28-43` (`[entry_points] cinder.scheduler.filters / weights`) | 调度器插件（stevedore 命名空间） | `AvailabilityZoneFilter`、`CapacityFilter` 等过滤器与 `ChanceWeigher`、`CapacityWeigher` 等权重器通过入口点装载，无需改调度代码。 |
| `setup.cfg:44-47` (`oslo.config.opts`) | 配置注册入口 | `cinder.opts:list_opts` 与 `cinder.common.config:set_middleware_defaults` 为配置生成/中间件默认值提供元数据。 |
| `setup.cfg:70-71` (`cinder.database.migration_backend`) | 数据库迁移后端 | `sqlalchemy = oslo_db.sqlalchemy.migration`，由 `cinder-manage db sync` 调用。 |
| `requirements.txt:5-65` (`运行时依赖清单`) | 运行期依赖集合 | 关键约束：`requirements.txt:9` `eventlet<0.21.0`、`requirements.txt:23` `oslo.messaging>=5.24.2`（RPC 总线）、`requirements.txt:26` `oslo.privsep`、`requirements.txt:28` `oslo.rootwrap>=5.0.0`、`requirements.txt:36` `PasteDeploy`、`requirements.txt:49` `taskflow`、`requirements.txt:62` `tooz`（分布式锁）。 |

`cinder-rootwrap` 入口指向外部库 `oslo_rootwrap.cmd:main`（`setup.cfg:52`），并非本仓实现；`cinder-wsgi` 仅暴露 `cinder/wsgi/wsgi.py:38-46` (`initialize_application`)，该函数解析参数、`rpc.init(CONF)` 后用 `wsgi.Loader(CONF).load_app(name='osapi_volume')` 返回 paste 应用。

## 2. 运行期进程拓扑

所有长驻进程共享同一套启动骨架：`objects.register_all()` → `CONF(sys.argv[1:], project='cinder', ...)` → `logging.setup` → `rpc.init(CONF)`，差异仅在 manager 与 launcher。

| 进程（入口） | 启动骨架（`路径:行号`） | 实例数与运行形态 |
|---|---|---|
| `cinder-api` | `cinder/cmd/api.py:47-63` (`main`) | `WSGIService('osapi_volume')` + `process_launcher().launch_service(server, workers=server.workers)`；多 worker WSGI。 |
| `cinder-scheduler` | `cinder/cmd/scheduler.py:45-56` (`main`) | `Service.create(binary='cinder-scheduler')` + `service.serve/wait`；典型单实例，可多实例竞争。 |
| `cinder-volume` | `cinder/cmd/volume.py:70-119` (`main`) | 遍历 `CONF.enabled_backends`，**每个 backend 一个 `Service` 子进程**：`host = "%s@%s" % (backend_host or CONF.host, backend)`（`:88`），`coordination=True`、`cluster=...`（`:94-98`），`session.dispose_engine()` 后再 `launch_service`（`:103-107`）。 |
| `cinder-backup` | `cinder/cmd/backup.py:47-60` (`main`) | `Service.create(binary='cinder-backup', coordination=True)` + `serve/wait`；与卷服务解耦。 |
| `cinder-manage` | `cinder/cmd/manage.py:781-810` (`main`) | 一次性运维 CLI：`CATEGORIES`（`:699-711`）含 `db/host/service/cluster/volume/backup/logs/config/shell/version` 等类别。 |
| `cinder-rtstool` | `cinder/cmd/rtstool.py:268-351` (`main`) | 一次性 LIO/iSCSI 目标配置工具，直接读写 `/sys/kernel/config` 与默认保存文件（`:200-226`），需 root。 |
| `cinder-volume-usage-audit` | `cinder/cmd/volume_usage_audit.py:197-247` (`main`) | 定时审计任务，统计窗口内 volume/snapshot/backup 的 `exists` 通知（`:218-246`），常以 cron 调度。 |

`Service` 的通用装配在 `cinder/service.py:118-124` (`Service`)：`create()`（`:387-427`）按 `topic = binary`、`manager = CONF.get('%s_manager' % subtopic)` 推导 manager；`start()`（`:232-304`）依次启动 coordination（`:238-239`）、`manager.init_host`（`:241-242`）、RPC server（`:254-256`）、可选后端/cluster RPC（`:262-283`），再挂 `report_state`（默认 10s）与 `periodic_tasks`（默认 60s）定时器（`:287-304`，选项见 `:57-82`）。

进程与总线拓扑（节点文本含括号/冒号均已加英文双引号）：

```mermaid
graph LR
    CLI["客户端 / 负载均衡"] -->|"HTTP 8776"| API["cinder-api (多 worker WSGI)"]
    API -->|"RPC topic=cinder-scheduler"| SCHED["cinder-scheduler"]
    API -->|"RPC topic=cinder-volume"| VOL1["cinder-volume backend A"]
    API -->|"RPC topic=cinder-volume"| VOL2["cinder-volume backend B"]
    API -->|"RPC topic=cinder-backup"| BAK["cinder-backup"]
    SCHED -->|"RPC cast 调度创建"| VOL1
    SCHED -->|"RPC cast 调度创建"| VOL2
    API --> DB["cinder 数据库"]
    SCHED --> DB
    VOL1 --> DB
    BAK --> DB
    VOL1 --> MQ["消息队列 oslo.messaging"]
    SCHED --> MQ
    BAK --> MQ
    VOL1 -->|"rootwrap / privsep 提权"| RW["特权命令边界"]
```

### 符号级启动调用树

```text
cinder-api     -> cinder/cmd/api.py:47 main
  -> :59 rpc.init(CONF)
  -> :60 service.process_launcher()  # restart_method='mutate'
  -> :61 service.WSGIService('osapi_volume')
       -> cinder/service.py:551-559 workers = osapi_volume_workers or CPU 数
       -> cinder/service.py:562-567 wsgi.Server(CONF, name, app, host, port, use_ssl)
  -> :62 launch_service(server, workers=server.workers) -> :63 launcher.wait()
cinder-volume  -> cinder/cmd/volume.py:70 main
  -> :77 priv_context.init(root_helper=shlex.split(utils.get_root_helper()))
  -> :84-108 for backend in CONF.enabled_backends
       -> :94 service.Service.create(host, service_name, binary, coordination=True, cluster)
       -> :106 session.dispose_engine() -> :107 launcher.launch_service(server)
cinder-scheduler -> cinder/cmd/scheduler.py:45 main -> :54 Service.create -> :55-56 serve/wait
cinder-backup    -> cinder/cmd/backup.py:47 main -> :54 priv_context.init -> :57-60 Service.create/serve/wait
```

Apache 替代部署路径由 `etc/cinder/api-httpd.conf:1-16` 给出：`Listen 8776`、`WSGIDaemonProcess osapi_volume processes=2 threads=1 user=cinder`（`:5`）、`WSGIScriptAlias / /var/www/cgi-bin/cinder/osapi_volume`（`:7`）、`WSGIPassAuthorization On`（`:9`），日志落 `/var/log/apache2/cinder_error.log` 与 `/var/log/apache2/cinder.log`（`:13-14`）。此路径复用 `cinder-wsgi` 入口，与 `cinder-api` 的 eventlet 多 worker 路径二选一。

## 3. 磁盘与配置目录契约（Disk Layout Contract）

> 编写涉及文件读写的逻辑前，必须对齐以下运行期目录层次；默认路径来自 `cinder/common/config.py:39-45` (`core_opts`) 与 `cinder/common/config.py:145-148` (`rootwrap_config`)。

```text
/etc/cinder/
├── cinder.conf                       # 主配置（auth_strategy / enabled_backends / host 等）
├── api-paste.ini                     # WSGI pipeline 定义（etc/cinder/api-paste.ini:5-75）
├── api-httpd.conf                    # Apache mod_wsgi 部署样例（etc/cinder/api-httpd.conf:1-16）
├── rootwrap.conf                     # 提权命令边界（etc/cinder/rootwrap.conf:4-27）
├── rootwrap.d/volume.filters         # 具体命令白名单（etc/cinder/rootwrap.d/volume.filters:4-233）
└── policy.json                       # API 策略
/var/lib/cinder/                      # state_path，默认见 cinder/common/config.py:40-43
├── database/                         # 数据库由 [database] connection 配置定义，非本地文件（setup.cfg:70-71）
└── coordination 后端文件              # coordination.backend_url 默认 file://$state_path（cinder/coordination.py:33-35）
/var/log/cinder/                      # 进程日志目录，由 oslo.log 的 log_dir/log_file 决定
/var/www/cgi-bin/cinder/osapi_volume  # Apache 部署时的 WSGI 脚本别名目标（etc/cinder/api-httpd.conf:7）
/var/log/apache2/{cinder.log,cinder_error.log}  # Apache 部署日志（etc/cinder/api-httpd.conf:13-14）
```

关键目录与边界的配置锚点：

| 契约项 | 值/默认值 | 源码锚点 |
|---|---|---|
| 状态根目录 | `/var/lib/cinder` | `cinder/common/config.py:40-43` (`state_path` StrOpt，`deprecated_name='pybasedir'`) |
| 鉴权策略 | `keystone`，选项 `noauth`/`keystone` | `cinder/common/config.py:165-169` (`auth_strategy`) |
| 多后端清单 | 列表，每项对应同名 `[backend]` 配置段 | `cinder/common/config.py:170-173` (`enabled_backends`) |
| 主机标识 | `socket.gethostname()` | `cinder/common/config.py:116-120` (`host`) |
| 可用区 | `nova`，可被后端 `backend_availability_zone` 覆盖 | `cinder/common/config.py:122-126` (`storage_availability_zone`) |
| rootwrap 配置 | `/etc/cinder/rootwrap.conf` | `cinder/common/config.py:145-148` (`rootwrap_config`) |
| 日志检索 | 扫描 `CONF.log_dir` 下 `*.log`；系统日志读 `/var/log/syslog` 或 `/var/log/messages` | `cinder/cmd/manage.py:416-438` (`GetLogCommands.errors`)、`:447-450` (`syslog`) |
| 数据库迁移 | `cinder-manage db sync` / `version` / `purge` | `cinder/cmd/manage.py:213-251` (`DbCommands`) |
| DB 与消息队列边界 | 两者均为外部服务，进程仅持连接；`rpc.cleanup()` 释放连接 | `cinder/rpc.py:79-80` (`cleanup`)、`cinder/service.py:664` |

## 4. IPC、网络与特权命令边界

| 边界类型 | 方向与协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 入向监听 | HTTP `0.0.0.0:8776`，可 `osapi_volume_use_ssl` 包裹 SSL | `cinder/service.py:70-82` (`service_opts`)、`cinder/service.py:548-567` (`WSGIService.__init__`) | worker 数由 `osapi_volume_workers` 决定，默认 CPU 数（`:551-552`），<1 抛 `InvalidInput`（`:553-559`）。 |
| paste pipeline | `cors → http_proxy_to_wsgi → request_id → faultwrap → sizelimit → osprofiler → authtoken → keystonecontext → apiv1/v2/v3` | `etc/cinder/api-paste.ini:12-28` (`openstack_volume_api_vN`)、`:30-50` (`filters`)、`:52-59` (`app:apivN`) | `noauth`/`keystone`/`keystone_nolimit` 三条 pipeline（`:14-16`）；composite 路由 `/`、`/v1`、`/v2`、`/v3`（`:5-10`）；CORS 头与方法由 `cinder/common/config.py:222-247` (`set_middleware_defaults`) 注入。 |
| Socket 选项 | TCP_KEEPALIVE、`SO_REUSEADDR` | `cinder/wsgi/eventlet_server.py:42-57` (`Server._set_socket_opts`) | `tcp_keepalive` 默认 True（`:24-35`），避免连接悬挂。 |
| RPC topic | `cinder-scheduler` / `cinder-volume` / `cinder-backup`；volume 额外 `cinder-volume.<host>` 与 `cinder-volume.<cluster>` | `cinder/common/constants.py:20-27`（`VOLUME_TOPIC = VOLUME_BINARY`）、`cinder/service.py:254-283`（`messaging.Target(topic, server)`） | `CinderObjectSerializer(obj_version_cap)` 做对象版本封顶（`:249-252`）；`rpc.get_client/get_server` 见 `cinder/rpc.py:141-158`。 |
| 分布式锁 | coordination 后端 URL，默认 `file://$state_path` | `cinder/coordination.py:32-35` (`backend_url`)、`:84-93` (`Coordinator.start`)、`:102-113` (`Coordinator.get_lock`)、`:119-187` (`synchronized`) | 成员 ID 前缀 `cinder-`（`:116`）；锁名按 `f_name`/参数格式化（`:163-165`），阻塞语义由 `blocking` 控制（`:123-126`）。 |
| 特权命令（rootwrap） | `filters_path=/etc/cinder/rootwrap.d,/usr/share/cinder/rootwrap`；`exec_dirs=/sbin,/usr/sbin,/bin,/usr/bin,...` | `etc/cinder/rootwrap.conf:4-27`（`filters_path`/`exec_dirs`/`syslog_log_level`） | 目录必须仅 root 可写（`:2`、`:6`、`:12`）；`syslog_log_level=ERROR`（`:27`）仅记录失败尝试。 |
| 命令白名单 | `CommandFilter`/`EnvFilter`/`RegExpFilter`/`ChainingRegExpFilter` | `etc/cinder/rootwrap.d/volume.filters:4-11`（iSCSI `ietadm`/`tgtadm`/`cinder-rtstool`）、`:45`（`privsep-rootwrap`）、`:52-82`（LVM `vgcreate`/`lvcreate`/`lvextend`）、`:105-106`（`qemu-img`） | os-brick 通过 `privsep-helper --config-file /etc/... --privsep_context os_brick.privileged.default` 提权（`:45`）；`priv_context.init(root_helper=...)` 见 `cinder/cmd/volume.py:77`、`cinder/cmd/backup.py:54`。 |
| 存储网络（LIO） | iSCSI target 3260 端口，绑定 `0.0.0.0`/`[::0]` | `cinder/cmd/rtstool.py:43-110` (`create`)、`:84-87`（默认 portal） | CHAP 用户/口令由 `NodeACL` 写入（`:75-79`）；`configfs` 需挂载于 `/sys/kernel/config`（`:52`）。 |

`cinder-volume` 每 backend 一进程且 `coordination=True`（`cinder/cmd/volume.py:94-98`），因此卷创建类操作在 manager 层再用 `coordination.COORDINATOR.get_lock` 串行化；数据库侧 `service` 表按 `(host, binary)` 唯一识别实例（`cinder/service.py:159-207`），心跳由 `report_state()` 维护（`:476-526`）。

## 5. 停机序列与共变约束

正常停机由 `Service.stop()`（`cinder/service.py:429-453`）与模块级 `wait()`（`:647-664`）协同完成：

```text
SIGTERM / KeyboardInterrupt
  -> Service.stop()  :433-437 停 rpcserver / backend_rpcserver / cluster_rpcserver
  -> :441-446 停 timers（report_state / periodic_tasks）
  -> :448-452 coordination.COORDINATOR.stop() 释放锁并停心跳
  -> :453 super().stop(graceful=True) 宽限退出
  -> service.wait() :647-659 打印 CONF（含 _password/_key 与 mysql/postgresql 连接串脱敏）
  -> :663 launcher.stop()（KeyboardInterrupt 路径）
  -> :664 rpc.cleanup()
```

推荐停机顺序：`cinder-api`（先摘流量）→ `cinder-backup`（停止新备份）→ `cinder-scheduler`（停止新调度）→ `cinder-volume` 各 backend（等待在途任务结束；依赖 coordination 锁避免双主）→ 最后关闭数据库/消息队列。`cinder/cmd/volume.py:103-106` 在拉起子进程前 `session.dispose_engine()`，反向 implication 是停机时每个子进程持有独立 DB 连接池，不能复用父进程连接。Apache 部署路径的停止单位是 `WSGIDaemonProcess`（`etc/cinder/api-httpd.conf:5`），由 Apache 直接回收 worker。

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **新增/改名命令行入口**：`setup.cfg:48-58` 的 `console_scripts` → 对应 `cinder/cmd/*.py` 的 `main()` → 发行版 service 单元与 `cinder-manage`/`api-httpd.conf` 样例 → 验证命令 `python setup.py --version` 与 `pip install -e .` 后逐个 `<binary> --help`（实际执行时替换为具体二进制名）。
- **调整 WSGI worker 或监听**：`cinder/service.py:76-82` (`osapi_volume_workers` 等 `service_opts`) → `cinder/service.py:551-567` (`WSGIService.__init__`) → `cinder/wsgi/eventlet_server.py:42-57` (socket 选项) → `etc/cinder/api-httpd.conf:5-9`（Apache 路径需同步 `processes`/`threads`/`Listen`）；两路径 worker 数须分别核对。
- **新增 root 级命令**：`cinder/cmd/rtstool.py:43-110` 或任一 driver 命令 → `etc/cinder/rootwrap.d/volume.filters` 增加精确 `CommandFilter`/`EnvFilter` → `etc/cinder/rootwrap.conf:7` 的 `filters_path` 可见性 → 以非 root 用户触发路径验证 `ERROR` 级 syslog 记录。禁止放宽 `exec_dirs` 或把目录设为非 root 可写。
- **变更 RPC topic 或对象版本**：`cinder/common/constants.py:20-27` → `cinder/service.py:254-283` 的 `messaging.Target` → `cinder/rpc.py:141-158` 客户端序列化 → 滚动升级期间 `cinder/service.py:223-230` (`is_svc_upgrading_to_n`) 的版本判定；漏改会导致服务不可达或版本封顶失效。
- **变更持久化路径**：`cinder/common/config.py:40-43` (`state_path`) → `cinder/coordination.py:33-35` (`backend_url` 默认引用 `$state_path`) → 部署侧目录属主与权限 → `cinder/cmd/manage.py:416-438` 的日志检索路径。
- **隐式陷阱**：`cinder/cmd/volume.py:109-112` 在未配置 `enabled_backends` 时直接报错退出（自 Ocata 起不支持 DEFAULT 段配驱动）；`cinder/service.py:262-269` 依赖 oslo.messaging 实现细节维持老版本兼容；`service_down_time` 小于 `report_interval` 时会被强制改为 2.5 倍（`cinder/service.py:306-321`）。
- **运行时验证基线**：`cinder-manage service list`（`cinder/cmd/manage.py:531-557`）、`cinder-manage db version`（`:227-231`）、`cinder-manage logs errors`（`:419-438`）；完整观测与告警口径见 [运行手册与可观测性](../operations/runbook-and-observability.md)，整体架构拓扑见 [系统架构总览](../overview/system-architecture.md)。

停机后应以 `cinder-manage service list` 确认各 `(binary, host)` 记录状态为 down 再操作存储网络，避免遗留心跳造成调度误判。
