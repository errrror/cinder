---
kind: downstream-contract
scope: key-manager
status: draft
origin: generated
source_paths:
  - cinder/keymgr/conf_key_mgr.py
  - cinder/keymgr/__init__.py
  - cinder/volume/api.py
  - cinder/volume/manager.py
  - cinder/volume/utils.py
  - cinder/volume/flows/api/create_volume.py
  - cinder/api/contrib/volume_actions.py
  - cinder/exception.py
  - requirements.txt
symbols:
  - key_mgr_opts
  - ConfKeyManager
  - ConfKeyManager.__init__
  - ConfKeyManager._get_key
  - ConfKeyManager.create_key
  - ConfKeyManager.create_key_pair
  - ConfKeyManager.store
  - ConfKeyManager.get
  - ConfKeyManager.delete
  - keymgr.API
  - keymgr.set_overrides
  - create_encryption_key
upstream: [integrations/index.md]
downstream: []
---

# 下游出向接口契约：密钥管理器（castellan / ConfKeyManager）

Cinder 通过 `castellan` 抽象层调用密钥管理器，为加密卷提供对称密钥的创建、注册、读取与删除语义；本仓自带唯一实现 `ConfKeyManager`（`cinder/keymgr/conf_key_mgr.py:57` (`ConfKeyManager`)），它从配置文件读取一个固定密钥而非向外部密钥服务发起网络请求。公共成功判定为：调用方拿到 `str` 类型的 `key_id` 或 `castellan.common.objects.symmetric_key.SymmetricKey` 对象，异常路径统一落到 Cinder 异常体系。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `cinder/keymgr/conf_key_mgr.py`，实现 `key_manager.KeyManager` 子类 | `cinder/keymgr/conf_key_mgr.py:36-37`、`cinder/keymgr/conf_key_mgr.py:57` (`ConfKeyManager`) |
| 底层抽象基类 | `castellan.key_manager.key_manager.KeyManager` | `cinder/keymgr/conf_key_mgr.py:37`；`castellan>=0.7.0` 见 `requirements.txt:64` |
| API 工厂与装配 | `castellan_opts.set_defaults(CONF)` → `set_overrides(conf)` → `importutils.import_class(conf.key_manager.api_class)` → `cls(conf)` | `cinder/keymgr/__init__.py:26`、`cinder/keymgr/__init__.py:77-80` (`keymgr.API`) |
| 实现选择配置项 | `[key_manager] api_class`；缺省值被 `set_overrides` 改写 | `cinder/keymgr/__init__.py:37-74` (`keymgr.set_overrides`) |
|  Barbican 对接边界 | **外部黑盒：本仓未包含 Barbican 服务端实现，仅通过 castellan 抽象对接**；旧类名映射 `cinder.keymgr.barbican.BarbicanKeyManager` → `castellan.key_manager.barbican_key_manager.BarbicanKeyManager` | `cinder/keymgr/__init__.py:51-52`、`cinder/keymgr/__init__.py:57-60` |
| 未设置 `api_class` 时 | 回落到 castellan 的 `MockKeyManager`，并告警使用非安全默认实现 | `cinder/keymgr/__init__.py:65-71` |
| 公共成功判定 | `create_key`/`store` 返回固定 `key_id`；`get` 返回 `SymmetricKey`；`delete` 仅记 warning 不抛异常 | `cinder/keymgr/conf_key_mgr.py:100`、`cinder/keymgr/conf_key_mgr.py:115`、`cinder/keymgr/conf_key_mgr.py:130`、`cinder/keymgr/conf_key_mgr.py:146` |

连接拓扑与更多出向封装见 [`integrations/index.md`](../index.md)，服务内调用位置见 [`architecture/volume-service.md`](../../architecture/volume-service.md)。

## 2. 配置键字典与密钥构造

`key_mgr_opts` 在 `cinder/keymgr/conf_key_mgr.py:45-49` (`key_mgr_opts`) 定义，并在模块级与实例级各注册一次（`cinder/keymgr/conf_key_mgr.py:52`、`cinder/keymgr/conf_key_mgr.py:77`），因此 `ConfKeyManager` 实例复用全局 `CONF` 对象。

| 配置键路径 | 类型 | 声明签名 | 默认值 | 敏感处理 | 源码锚点 |
|---|---|---|---|---|---|
| `[key_manager] fixed_key` | `str` | `cfg.StrOpt('fixed_key', help='Fixed key returned by key manager, specified in hex', deprecated_group='keymgr')` | 未声明默认值，即 `None` | **未设置 `secret=True`**：为普通 `StrOpt`，密钥以十六进制串明文落在配置文件中，声明层不做屏蔽 | `cinder/keymgr/conf_key_mgr.py:46-48` |
| `[key_manager] api_class` | `str` | castellan 提供的选项，由 `castellan_opts.set_defaults(CONF)` 注入 | 未设置时被改写为 castellan `MockKeyManager` | 非密钥值，仅为类名 | `cinder/keymgr/__init__.py:26`、`cinder/keymgr/__init__.py:65-74` |

配置片段形态（密钥值不明文落库、不回显，此处仅给出键名与格式）：

```ini
[key_manager]
# fixed_key = 十六进制对称密钥字符串，值不在本文档或日志中给出
api_class = cinder.keymgr.conf_key_mgr.ConfKeyManager
```

`_get_key` 的构造链（`cinder/keymgr/conf_key_mgr.py:80-88` (`ConfKeyManager._get_key`)）：先判空 `self.conf.key_manager.fixed_key` 为 `None` 则抛 `ValueError`；再 `binascii.unhexlify(hex_key)` 得到 `key_bytes`；最后构造 `SymmetricKey('AES', len(key_bytes) * 8, key_bytes)`。

| 构造参数位 | 实参 | 语义 | 源码锚点 |
|---|---|---|---|
| 第 1 位 `algorithm` | 字面量 `'AES'` | 固定对称算法，**与上游传入的 `algorithm` 参数无关** | `cinder/keymgr/conf_key_mgr.py:86` |
| 第 2 位 `length` | `len(key_bytes) * 8` | 由 `fixed_key` 字节长度推导的位宽，**忽略上游 `length` 参数** | `cinder/keymgr/conf_key_mgr.py:87` |
| 第 3 位 `key_bytes` | `bytes(binascii.unhexlify(hex_key))` | 配置十六进制串解码后的原始密钥字节 | `cinder/keymgr/conf_key_mgr.py:85`、`cinder/keymgr/conf_key_mgr.py:88` |

`SymmetricKey` 由 castellan 依赖提供，本仓未包含其实现，只按上述三参数位置调用。

## 3. 固定 `key_id` 的语义与风险

`self.key_id = '00000000-0000-0000-0000-000000000000'` 在构造时一次性赋值（`cinder/keymgr/conf_key_mgr.py:78` (`ConfKeyManager.__init__`)），是全实现唯一的哨兵 UUID。

| 语义面 | 实情 | 后果 |
|---|---|---|
| `create_key` 返回值 | 无论 `algorithm`、`length` 或任意 `**kwargs`，一律返回该固定 UUID（`cinder/keymgr/conf_key_mgr.py:90-100`） | 所有加密卷拿到同一个 `encryption_key_id` |
| `store`/`get`/`delete` 入参校验 | 三者均以 `managed_object_id != self.key_id` 判定非法（`cinder/keymgr/conf_key_mgr.py:111`、`cinder/keymgr/conf_key_mgr.py:127`、`cinder/keymgr/conf_key_mgr.py:142`） | 只认该哨兵 ID，其他 ID 一律进入错误分支 |
| 实际密钥内容 | 所有 `get` 返回同一个 `_get_key()` 构造的 AES 密钥 | 模块自述：不同卷共享同一把密钥，一旦固定密钥泄露，任意卷均可被解密（`cinder/keymgr/conf_key_mgr.py:28-31`） |
| `delete` 行为 | 仅 `LOG.warning("Not deleting key %s", managed_object_id)`，不释放密钥（`cinder/keymgr/conf_key_mgr.py:146`） | 卷删除在密钥层面不可逆，与调用方注释一致（`cinder/volume/api.py:500-502`） |
| 自我保护告警 | 类级 `warning_logged` 标志保证只告警一次：`This key manager is insecure and is not recommended for production deployments`（`cinder/keymgr/conf_key_mgr.py:66`、`cinder/keymgr/conf_key_mgr.py:69-72`） | 生产环境不应使用该实现 |

## 4. 逐方法参数与返回契约

方法均定义在 `cinder/keymgr/conf_key_mgr.py`；返回为标量 ID 或对象而非字典，下表给出精确签名与返回类型。

| 方法 | 入参 | 关键校验 | 返回 | 定义锚点 |
|---|---|---|---|---|
| `create_key(context, **kwargs)` | `context`；`kwargs` 可含 `algorithm`、`length`，被忽略 | `context is None` → `NotAuthorized` | `str` 固定 `key_id` | `cinder/keymgr/conf_key_mgr.py:90-100` |
| `create_key_pair(context, **kwargs)` | `context`；`kwargs` | 无条件失败 | 无返回，抛 `NotImplementedError("ConfKeyManager does not support asymmetric keys")` | `cinder/keymgr/conf_key_mgr.py:102-104` |
| `store(context, managed_object, **kwargs)` | `context`、`managed_object`（`SymmetricKey`）、`kwargs` | `context is None` → `NotAuthorized`；`managed_object != self._get_key()` → `KeyManagerError` | `str` 固定 `key_id` | `cinder/keymgr/conf_key_mgr.py:106-115` |
| `get(context, managed_object_id)` | `context`、`managed_object_id` | `context is None` → `NotAuthorized`；ID 不匹配 → `KeyError` | `SymmetricKey` 对象 | `cinder/keymgr/conf_key_mgr.py:117-130` |
| `delete(context, managed_object_id)` | `context`、`managed_object_id` | `context is None` → `NotAuthorized`；ID 不匹配 → `KeyManagerError` | `None`（仅记 warning） | `cinder/keymgr/conf_key_mgr.py:132-146` |

典型消费模式是 `store(context, get(context, existing_id))`（`cinder/volume/flows/api/create_volume.py:376-377`、`cinder/api/contrib/volume_actions.py:268-270`）：先 `get` 取出密钥对象再 `store` 注册，在 `ConfKeyManager` 下两步都收敛到同一固定 ID 与同一密钥内容。

## 5. 错误翻译与异常边界

| 触发条件 | 抛出 / 转换后的异常 | 异常定义与语义 | 源码锚点 |
|---|---|---|---|
| `context is None` | `exception.NotAuthorized()` | `CinderException` 子类，`message = "Not authorized."`，`code = 403` | `cinder/keymgr/conf_key_mgr.py:97-98`、`cinder/keymgr/conf_key_mgr.py:108-109`、`cinder/keymgr/conf_key_mgr.py:124-125`、`cinder/keymgr/conf_key_mgr.py:139-140`；`cinder/exception.py:166-168` |
| `fixed_key` 为 `None` | `ValueError("config option key_manager.fixed_key is not defined")` | 配置缺失，非 Cinder 异常 | `cinder/keymgr/conf_key_mgr.py:81-83` |
| `get` 中 ID 不匹配 | `KeyError(str(managed_object_id) + " != " + str(self.key_id))` | 原生 `KeyError`，消息含期望与实际 ID | `cinder/keymgr/conf_key_mgr.py:127-128` |
| `store` 中密钥对象不匹配 | `exception.KeyManagerError(reason="cannot store arbitrary keys")` | `message = "key manager error: %(reason)s"` | `cinder/keymgr/conf_key_mgr.py:111-113`；`cinder/exception.py:850-851` |
| `delete` 中 ID 不匹配 | `exception.KeyManagerError(reason="cannot delete non-existent key")` | 同上 | `cinder/keymgr/conf_key_mgr.py:142-144`；`cinder/exception.py:850-851` |
| 非对称密钥请求 | `NotImplementedError` | 接口不支持 | `cinder/keymgr/conf_key_mgr.py:102-104` |
| castellan 侧 `castellan_exc.KeyManagerError` | 捕获后转为 `exception.Invalid(message="Key manager error")` | 对外消息刻意精简，避免泄露敏感细节 | `cinder/volume/flows/api/create_volume.py:14`、`cinder/volume/flows/api/create_volume.py:394-399` |
| `volume delete` 时密钥删除失败 | 吞异常并 `LOG.warning` / `LOG.exception` | 删除卷不因密钥删除失败而中断 | `cinder/volume/api.py:506-512` |

注意两类 `KeyManagerError` 不可混用：`cinder/exception.py:850` 的 Cinder 异常由 `ConfKeyManager` 主动抛出，`castellan.common.exception.KeyManagerError` 则由调用方在 `cinder/volume/flows/api/create_volume.py:394` 捕获。

## 6. 本仓上游调用方反查表与符号级调用树

> 修改封装方法签名、返回类型或固定 `key_id` 前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `keymgr.API` | `volume.api.API.__init__` | 卷 API 启动装配 | `cinder/volume/api.py:42`、`cinder/volume/api.py:134` |
| `keymgr.API` | `volume.manager.VolumeManager.__init__` | 卷服务启动装配 | `cinder/volume/manager.py:67`、`cinder/volume/manager.py:248` |
| `create_key` | `volume.utils.create_encryption_key(context, key_manager, volume_type_id)` | 卷类型加密 → retype 迁移建钥 | `cinder/volume/utils.py:886-899`、`cinder/volume/manager.py:2017-2019` |
| `create_key`、`get`、`store` | `volume.flows.api.create_volume.CreateVolumeFromSpecTask._get_encryption_key_id` | 建卷 flow 加密键决策 | `cinder/volume/flows/api/create_volume.py:357-401` |
| `get`、`store` | `api.contrib.volume_actions.VolumeActionsController._upload_image` | 卷上传镜像时克隆密钥 | `cinder/api/contrib/volume_actions.py:261-272` |
| `delete` | `volume.api.API.delete` | 卷删除时清理加密键 | `cinder/volume/api.py:503-512` |

```text
cinder/volume/api.py:134 API.__init__ -> key_manager.API(CONF)
  └─ cinder/keymgr/__init__.py:77 API(conf) -> set_overrides -> import_class(api_class) -> cls(conf)
       └─ cinder/keymgr/conf_key_mgr.py:68 ConfKeyManager.__init__ -> key_id = 固定 UUID
cinder/volume/api.py:318 create_what['key_manager'] -> 建卷 flow
  └─ cinder/volume/flows/api/create_volume.py:357 _get_encryption_key_id
       ├─ [if 已有 key_id] :376 store(context, get(context, encryption_key_id))
       └─ [else 加密卷类型] :390 create_key(context, algorithm=..., length=...)
            └─ [except castellan_exc.KeyManagerError] :399 -> exception.Invalid
cinder/volume/manager.py:2018 _migrate_volume_generic -> volume/utils.py:895 create_key
cinder/volume/api.py:506 API.delete -> delete(context, encryption_key_id) -> [CinderException 吞掉]
cinder/api/contrib/volume_actions.py:268 _upload_image -> store(context, get(context, volume.encryption_key_id))
```

## 7. 共变耦合与修改清单（Co-Change Playbook）

- **修改 `fixed_key` 声明（如增加 `secret=True`、改组名或默认值）**：改 `cinder/keymgr/conf_key_mgr.py:45-52` → 同步实例级注册 `cinder/keymgr/conf_key_mgr.py:77` → 核对部署配置 `[key_manager]` 段 → 核对 `cinder/keymgr/conf_key_mgr.py:81-88` 的判空与解码逻辑 → 更新 [`integrations/index.md`](../index.md) 与 [`overview/system-architecture.md`](../../overview/system-architecture.md)。
- **修改 `key_id` 或返回类型**：牵动 `cinder/keymgr/conf_key_mgr.py:111`、`cinder/keymgr/conf_key_mgr.py:127`、`cinder/keymgr/conf_key_mgr.py:142` 三处校验，以及第 6 节全部上游调用点；持久化字段 `encryption_key_id` 以 `String(36)` / `UUIDField` 约束（`cinder/db/sqlalchemy/models.py:286`、`cinder/objects/volume.py:102`），超长或格式变化会触发 DB/对象校验失败。
- **切换 `api_class` 到真实 Barbican 实现**：改 `cinder/keymgr/__init__.py:37-74` 的回落与映射逻辑 → 复核 `cinder/volume/flows/api/create_volume.py:394` 的 castellan 异常翻译 → 删除操作由 no-op 变为真实删除，需重审 `cinder/volume/api.py:500-512` 的不可逆语义与镜像上传密钥克隆 `cinder/api/contrib/volume_actions.py:265-272`。
- **密钥机密性陷阱**：配置中的 `fixed_key` 为十六进制明文且未声明 `secret=True`，禁止写入源码、日志、测试夹具与本文档；本页任何位置不给出密钥值。单元测试覆盖见 [`unittest/unittest.md`](../../unittest/unittest.md)（`cinder/tests/unit/test_volume_utils.py:971-998`）。
- **验证命令**：`python -m unittest cinder.tests.unit.test_volume_utils cinder.tests.unit.keymgr.test_conf_key_mgr cinder.tests.unit.keymgr.test_init`；对应夹具在 `cinder/tests/unit/keymgr/fake.py`，密钥值仅存在于测试替身中，禁止替换为真实凭证。
