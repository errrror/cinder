---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [tox.ini, setup.cfg, setup.py, requirements.txt, test-requirements.txt, .testr.conf, cinder/test.py, cinder/tests/fixtures.py, cinder/tests/unit/volume/__init__.py, cinder/tests/unit/conf_fixture.py, cinder/tests/unit/volume/test_volume.py, cinder/tests/unit/api/v3/test_volumes.py, cinder/cmd/manage.py, HACKING.rst, CONTRIBUTING.rst, cinder/tests/unit/volume/test_rpcapi.py, cinder/tests/unit/scheduler/test_filter_scheduler.py, cinder/tests/unit/scheduler/test_rpcapi.py, cinder/tests/unit/backup/test_backup.py, cinder/tests/unit/backup/test_rpcapi.py, cinder/tests/unit/db/test_volume_type.py, cinder/tests/unit/objects/test_volume.py, cinder/tests/unit/volume/drivers/disco/test_create_volume.py]
symbols: [TestCase.setUp, Database, StandardLogging, BaseVolumeTestCase, VolumeTestCase, VolumeApiTest, conf_fixture.set_defaults, TestCase.override_config]
upstream: [INDEX.md]
downstream: []
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本仓为 OpenStack Cinder（块存储），运行约束固定在 `setup.cfg:16-17`（Python 2.7）与 `tox.ini:4`（envlist `py35,py27,compliance,pep8`）。本地闭环为「安装依赖 → CLI/服务自检 → `ostestr` 冒烟 → 精准单测 → `tox -epep8` 静态检查」；修改代码后按第 2 节模块映射表只跑受影响套件，再以第 3 节隔离规范新增用例。所有命令均取自仓库真实配置，未引入配置外的命令。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 / 前置环境变量 |
|---|---|---|---|
| 安装运行依赖 | `pip install -r requirements.txt` | `requirements.txt:5-65` | Python 2.7；含 eventlet 上限 0.21.0（`requirements.txt:9`）、`oslo.config>=4.0.0`（`requirements.txt:18`）、`SQLAlchemy>=1.0.10`（`requirements.txt:53`） |
| 安装测试依赖 | `pip install -r test-requirements.txt` | `tox.ini:15`、`test-requirements.txt:6-27` | tox 的 `deps` 直接引用该文件；含 `fixtures>=3.0.0`、`mock>=2.0.0`、`os-testr>=0.8.0` |
| 带上限约束安装 | `pip install -c{env:UPPER_CONSTRAINTS_FILE} {opts} {packages}` | `tox.ini:13` | 默认 `upper-constraints.txt`；可用 `UPPER_CONSTRAINTS_FILE` 覆盖 |
| 启动服务 / CLI | `cinder-api`、`cinder-volume`、`cinder-scheduler`、`cinder-backup`、`cinder-manage`、`cinder-rootwrap`、`cinder-rtstool`、`cinder-volume-usage-audit` | `setup.cfg:48-56`（`console_scripts`） | 入口分别为 `cinder.cmd.api:main`、`cinder.cmd.volume:main`、`cinder.cmd.scheduler:main` 等；需自行准备配置文件，仓库未内置 `etc/cinder/cinder.conf.sample` |
| 启动 WSGI | `cinder-wsgi` | `setup.cfg:57-58`（`wsgi_scripts`） | 入口 `cinder.wsgi.wsgi:initialize_application` |
| 冒烟自检 | `cinder-manage db version` | `cinder/cmd/manage.py:227-230` | 打印当前数据库版本，验证 CLI + oslo.config + db migration 装配；需先配置数据库连接 |
| 全量单测（py27） | `tox -epy27` | `tox.ini:4`、`tox.ini:21-23` | 执行 `ostestr {posargs}`；`PYTHONHASHSEED=0`、`PYTHONWARNINGS=default::DeprecationWarning`（`tox.ini:9-11`） |
| 全量单测（py35） | `tox -epy35` | `tox.ini:4` | 与 py27 共用 `[testenv]` 命令 |
| 直跑 ostestr | `ostestr` | `tox.ini:23`、`.testr.conf:2-5` | `OS_TEST_PATH` 默认 `./cinder/tests/unit`；`OS_TEST_TIMEOUT=60`；stdout/stderr 捕获开关默认 1 |
| 指定并发 | `tox -epy27 -- --concurrency=4` | `tox.ini:17-20` | 默认并发为 ncpu，`--concurrency` 覆盖 |
| 单文件验证 | `tox -epy27 -- cinder/tests/unit/volume/test_volume.py` | `tox.ini:20`（`posargs` 透传） | 改单模块优先跑对应测试文件 |
| 单用例验证 | `tox -epy27 -- cinder.tests.unit.volume.test_volume.VolumeTestCase.test_reset` | `cinder/tests/unit/volume/test_volume.py:88`、`cinder/tests/unit/volume/test_volume.py:102` | 定位到方法级；`test_id_option` 见 `.testr.conf:7` |
| 覆盖率 | `tox -ecover` | `tox.ini:73-79` | 排除 `test.*coverage` 后 `coverage report` |
| 功能测试 | `tox -efunctional` | `tox.ini:42-44` | 设 `OS_TEST_PATH=./cinder/tests/functional` |
| 合规测试 | `tox -ecompliance` | `tox.ini:52-54` | 设 `OS_TEST_PATH=./cinder/tests/compliance` |
| 静态检查 / Lint | `tox -epep8` | `tox.ini:56-60`、`tox.ini:126-139` | `flake8 .` + `tools/config/check_uptodate.sh` + `tools/check_exec.py`；忽略 `E251`，启用 `H106,H203,H904`，`max-complexity=30` |
| 安全扫描 | `tox -ebandit` | `tox.ini:107-109` | `bandit -r cinder -n5 -x tests -ll` |
| pylint | `tox -epylint` | `tox.ini:68-71` | `bash tools/lintstack.sh`，依赖 `pylint==0.26.0` |
| 生成配置样例 | `tox -egenconfig` | `tox.ini:81-84` | `oslo-config-generator --config-file=tools/config/cinder-config-generator.conf` |
| 系统依赖检查 | `tox -ebindep` | `tox.ini:115-124` | `usedevelop = False`，仅报告缺失系统包 |
| 文档构建 | `tox -edocs` | `tox.ini:94-99`、`setup.cfg:76-80` | `build_sphinx` + `doc8` |

`setup.py:27-29` 仅以 `setup_requires=['pbr>=2.0.0']` + `pbr=True` 委托给 pbr，无自定义 install 子命令；贡献流程见 `CONTRIBUTING.rst:1-16`（Gerrit 评审，GitHub PR 与 GitHub Issue 不被接受），风格门禁见 `HACKING.rst:8-27`。

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

> **Agent 改代码后必查此表**，按被修改层精准运行对应套件；全量回归再叠加 `tox -epy27`。

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键测试函数 / 覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `cinder/volume/api.py` | `cinder/tests/unit/volume/test_volume.py:88`（`VolumeTestCase`）、`cinder/tests/unit/api/v3/test_volumes.py:46`（`VolumeApiTest`） | `test_reset`（`cinder/tests/unit/volume/test_volume.py:102`）校验 scheduler_rpcapi 版本上限；`test_check_volume_filters_called`（`cinder/tests/unit/api/v3/test_volumes.py:56`）校验过滤参数透传 | `tox -epy27 -- cinder/tests/unit/volume/test_volume.py` |
| `cinder/volume/manager.py` | `cinder/tests/unit/volume/test_volume.py:88`、`cinder/tests/unit/volume/test_init_host.py`、`cinder/tests/unit/volume/test_volume_migration.py` | `VolumeManager` 初始化与 reschedule、init_host、migrate 契约 | `tox -epy27 -- cinder/tests/unit/volume/test_volume.py` |
| `cinder/api/v3/router.py` 与 `cinder/api/v3/volumes.py` | `cinder/tests/unit/api/v3/test_volumes.py:46`、`cinder/tests/unit/api/v3/test_attachments.py` | REST 版本头 `OpenStack-API-Version`（`cinder/tests/unit/api/v3/test_volumes.py:39`）、`volume 3.2` 严格过滤（`cinder/tests/unit/api/v3/test_volumes.py:71`） | `tox -epy27 -- cinder/tests/unit/api/v3/test_volumes.py` |
| `cinder/scheduler/filter_scheduler.py`、`cinder/scheduler/manager.py` | `cinder/tests/unit/scheduler/test_filter_scheduler.py:34`（`FilterSchedulerTestCase`）、`cinder/tests/unit/scheduler/test_weights.py` | host 过滤与 weigher 排序、调度失败重投 | `tox -epy27 -- cinder/tests/unit/scheduler/test_filter_scheduler.py` |
| `cinder/rpc.py`、`cinder/volume/rpcapi.py`、`cinder/scheduler/rpcapi.py` | `cinder/tests/unit/volume/test_rpcapi.py:41`（`VolumeRPCAPITestCase`）、`cinder/tests/unit/scheduler/test_rpcapi.py:34`（`SchedulerRPCAPITestCase`） | `_test_rpc_api` 断言 cast/call、target 与版本（`cinder/test.py:413`） | `tox -epy27 -- cinder/tests/unit/volume/test_rpcapi.py` |
| `cinder/backup/` | `cinder/tests/unit/backup/test_backup.py:208`（`BackupTestCase`）、`cinder/tests/unit/backup/test_rpcapi.py:28`（`BackupRPCAPITestCase`） | backup 创建/删除/恢复、备份 RPC 端点与 driver 抽象 | `tox -epy27 -- cinder/tests/unit/backup/test_backup.py` |
| `cinder/volume/drivers/` | `cinder/tests/unit/volume/drivers/disco/test_create_volume.py:23`（`CreateVolumeTestCase`） | 厂商 driver 的 create/delete/snapshot 契约；对应 `cinder/tests/unit/volume/drivers/` 子目录 | `tox -epy27 -- cinder/tests/unit/volume/drivers/disco/test_create_volume.py` |
| `cinder/db/` 与 `cinder/db/sqlalchemy/` | `cinder/tests/unit/db/test_volume_type.py:26`（`VolumeTypeTestCase`）、`cinder/tests/unit/db/test_purge.py` | sqlite 内存库 CRUD、purge、volume_type 持久化 | `tox -epy27 -- cinder/tests/unit/db/test_volume_type.py` |
| `cinder/objects/` | `cinder/tests/unit/objects/test_volume.py:34`（`TestVolume`）、`cinder/tests/unit/objects/test_objects.py` | OVO 字段契约、对象注册表与 indirection_api 复位 | `tox -epy27 -- cinder/tests/unit/objects/test_volume.py` |

共 9 条映射，覆盖 volume、api、manager、scheduler、backup、drivers、db、objects 八层及内部 RPC 总线。测试目录分部见 `cinder/tests/unit/`、`cinder/tests/functional/`、`cinder/tests/compliance/`、`cinder/tests/tempest/`，其中 tempest 插件入口在 `setup.cfg:73-74`（`cinder.tests.tempest.plugin:CinderTempestPlugin`）。

## 3. 测试隔离与 Mock / Fixture 编写规范

所有单测继承自 `cinder/test.py:91` 的 `TestCase`（testtools.TestCase），其 `setUp`（`cinder/test.py:106-257`）已在每个用例前后建立隔离边界；新增用例必须复用，禁止自创破坏隔离的写法。

1. **临时目录与 HOME 隔离**：`fixtures.NestedTempfile()` 与 `fixtures.TempHomeDir()` 在 `cinder/test.py:140-141` 注册；锁目录另用 `fixtures.TempDir()`（`cinder/test.py:220`）。用例内产生的临时文件随 cleanup 自动销毁，不得手工写死 `/tmp` 路径。
2. **数据库隔离**：`CONF.set_default('connection', 'sqlite://', 'database')` 与 `sqlite_synchronous=False`（`cinder/test.py:189-190`）强制内存库；`Database` fixture（`cinder/test.py:67-88`）通过 `iterdump` 缓存 schema 到 `_DB_CACHE`（`cinder/test.py:192-196`），每个用例 `executescript` 重置，避免跨用例数据串扰。
3. **消息与后台守护静默**：`messaging_conf.transport_driver='fake'`、`response_timeout=15`（`cinder/test.py:159-162`），通知驱动覆写为 `test`（`cinder/test.py:169-170`）；`cinder.rpc.cleanup` 与 exmods 清理在 `cinder/test.py:155-157`；`MOCK_WORKER`/`MOCK_TOOZ`（`cinder/test.py:96-97`）默认屏蔽 worker 与 `Coordinator.start/stop/get_lock`（`cinder/test.py:118-127`），防止定时任务并发读写临时库。
4. **下游 / 服务假实现注入点**：fake notifier 由 `cinder/tests/unit/fake_notifier.py:77` 的 `get_fake_notifier` 构造并经 `cinder/test.py:110-116` 注入 `cinder.rpc.get_notifier`；`fake_notifier.mock_notifier`（`cinder/tests/unit/fake_notifier.py:67`）在 `cinder/test.py:216` 启用；日志用 `cinder/tests/fixtures.py:44` 的 `StandardLogging`（`cinder/test.py:153`）。
5. **oslo.config 隔离**：`conf_fixture.set_defaults`（`cinder/tests/unit/conf_fixture.py:36`）在 `cinder/test.py:181-182` 配合 `CONF([], default_config_files=[])` 清空外部配置；`override_config`（`cinder/test.py:309-312`）通过 `addCleanup(CONF.clear_override)` 回滚，`flags`（`cinder/test.py:314-317`）批量覆盖；`CONF.reset` 注册于 `cinder/test.py:211`。对象注册表与 `indirection_api` 在 `cinder/test.py:198-204` 备份/恢复，`rpc.LAST_*_VERSIONS` 在 `cinder/test.py:178-179` 清空。
6. **Mock 用法**：统一用 `self.patch`（`cinder/test.py:340-345`）与 `self.mock_object`（`cinder/test.py:328-338`），二者自带 `addCleanup`；`HACKING.rst:51-52` 明确新测试只用 mock 不用 mox。断言禁用 `assertTrue(str)`（`cinder/test.py:358-363`），日志断言遵循 `HACKING.rst:23`（单测不打日志）与 `HACKING.rst:27`（`assertTrue` 而非 `assertEqual(True, ...)`）。
7. **超时与输出捕获**：`OS_TEST_TIMEOUT` 由 `cinder/test.py:132-139` 解析并转成 `fixtures.Timeout(gentle=True)`；`OS_STDOUT_CAPTURE`/`OS_STDERR_CAPTURE` 经 `strutils.bool_from_string`（`cinder/test.py:143-144`）决定是否替换为 `StringStream`（`cinder/test.py:145-150`），与 `.testr.conf:2-4` 默认值一致。
8. **层基类与提交禁令**：volume 层用例继承 `cinder/tests/unit/volume/__init__.py:40` 的 `BaseVolumeTestCase`（`cinder/tests/unit/volume/test_volume.py:88`）；api v3 用例同样继承 `TestCase`（`cinder/test.py:91`），具体类为 `VolumeApiTest`（`cinder/tests/unit/api/v3/test_volumes.py:46`）。禁止提交测试生成的临时数据库、日志、向量快照或会话记录；但 `tox -ecover` 的 `coverage report`（`tox.ini:79`）只输出到控制台。

测试发现调用链（符号级）：

```text
tox -epy27 -> [testenv] commands (tox.ini:21-23)
  ├─ find . -type f -name "*.pyc" -delete   (tox.ini:22)
  └─ ostestr {posargs}                       (tox.ini:23)
       └─ .testr.conf:5 test_command
            └─ python -m subunit.run discover -t ./ ${OS_TEST_PATH:-./cinder/tests/unit}
                 ├─ OS_TEST_PATH=./cinder/tests/functional   (tox.ini:44)
                 └─ OS_TEST_PATH=./cinder/tests/compliance   (tox.ini:54)
```

## 4. 共变耦合与修改清单（Co-Change Playbook）

改源码时按下列链路同步联动，避免「代码改了、门禁没跟上」：

1. `cinder/volume/api.py` 方法签名变更 → `cinder/volume/rpcapi.py` 版本上限 → `cinder/tests/unit/volume/test_rpcapi.py:41`（`_test_rpc_api` 断言 `version`/`target`）→ `cinder/tests/unit/api/v3/test_volumes.py:46` 版本头用例 → `tox -epy27 -- cinder/tests/unit/volume/test_rpcapi.py`。
2. `cinder/scheduler/filter_scheduler.py` 调度契约变更 → `cinder/tests/unit/scheduler/test_filter_scheduler.py:34` 与 `cinder/tests/unit/scheduler/test_rpcapi.py:34` → `tox -epy27 -- cinder/tests/unit/scheduler/test_filter_scheduler.py`。
3. `cinder/backup/` 或 `cinder/volume/drivers/` 新增/改动 → 对应 `cinder/tests/unit/backup/test_backup.py:208`、`cinder/tests/unit/volume/drivers/disco/test_create_volume.py:23` → `tox -epy27 -- cinder/tests/unit/backup/test_backup.py`。
4. `cinder/db/` 模型或 `cinder/objects/` 字段变更 → `cinder/tests/unit/db/test_volume_type.py:26` + `cinder/tests/unit/objects/test_volume.py:34` → `tox -epy27 -- cinder/tests/unit/objects/test_volume.py`。
5. 新增依赖 → 同步 `requirements.txt` 与 `test-requirements.txt`，并按 `HACKING.rst:8-27` 过 `tox -epep8`；改动配置注册须跑 `tox -egenconfig` 并用 `tox -epep8` 内的 `tools/config/check_uptodate.sh` 校验配置样例同步（`tox.ini:59`）。

隐式陷阱：`PYTHONHASHSEED=0`（`tox.ini:10`）掩盖了随机哈希种子导致的不稳定用例，移除该设置前需先修复字典序依赖；`MOCK_TOOZ=True`（`cinder/test.py:97`）默认屏蔽协调锁，真并发缺陷需用 `self.flags(MOCK_TOOZ=False)` 或显式解除 patch 才能暴露；`sqlite://` 内存库（`cinder/test.py:189`）无法覆盖真实迁移，涉及 schema 的改动须另跑 `cinder-manage db sync`（`cinder/cmd/manage.py:215-224`）。

相关阅读：[系统架构总览](../overview/system-architecture.md)、[集成契约索引](../integrations/index.md)、[API 索引](../apis/index.md)。
