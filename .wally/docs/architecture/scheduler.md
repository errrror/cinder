---
kind: component
scope: scheduler
status: draft
origin: generated
source_paths: [cinder/scheduler/filter_scheduler.py, cinder/scheduler/manager.py, cinder/scheduler/host_manager.py, cinder/scheduler/rpcapi.py, cinder/scheduler/driver.py, cinder/scheduler/base_filter.py, cinder/scheduler/base_weight.py, cinder/scheduler/base_handler.py, cinder/scheduler/evaluator/evaluator.py, cinder/scheduler/flows/create_volume.py, cinder/scheduler/scheduler_options.py, cinder/scheduler/weights/capacity.py, cinder/scheduler/weights/__init__.py, setup.cfg]
symbols: [FilterScheduler.schedule_create_volume, FilterScheduler._schedule, FilterScheduler._get_weighted_candidates, FilterScheduler._populate_retry, SchedulerManager.create_volume, HostManager.get_filtered_backends, HostManager.get_weighed_backends, BackendState, PoolState, SchedulerAPI.create_volume, evaluate]
upstream: [architecture/api-service.md, architecture/volume-service.md]
downstream: [architecture/data-and-adapter.md]
---

# `scheduler`（Cinder 卷调度核心引擎）

本引擎解决「为一个卷请求从若干存储后端中选出唯一落点」的问题：输入是 `request_spec` 与 `filter_properties`，输出是被虚拟消费后的 `BackendState` 快照，再交给 volume 服务实际建卷。必须死守的引擎级不变量是——调度只改内存中的后端容量快照、不直接操作真实卷；落点先经 `volume_update_db` 固化到数据库，再以 `allow_reschedule=True` 把建卷请求 cast 给目标 volume 服务。上游请求入口见 [api-service](api-service.md) 与 [volume-service](volume-service.md)，下游存储适配见 [data-and-adapter](data-and-adapter.md)。

## 1. 引擎核心不变量（Hard Invariants）

1. **只读快照 + 虚拟消费不变量**：`HostManager.get_all_backend_states` (`cinder/scheduler/host_manager.py:607`) 先 `_update_backend_state_map(context)` 重建缓存（`:617`）再返回 `all_pools.values()`（`:629`）；`FilterScheduler._get_weighted_candidates` (`cinder/scheduler/filter_scheduler.py:269`) 明确注释「using an iterator here, so only traverse this list once」（`:318-319`）。选中后只调用 `BackendState.consume_from_volume` (`cinder/scheduler/host_manager.py:291-304`) 在内存里扣减 `free_capacity_gb`、累加 `allocated_capacity_gb`，不写数据库。
2. **Fail-Closed 准入不变量**：无候选时 `_schedule` (`cinder/scheduler/filter_scheduler.py:507`) 返回 `None`（`:520-524`），`schedule_create_volume` 随即抛 `NoValidBackend`（`:92-94`）；`_max_attempts` 对 `scheduler_max_attempts < 1` 抛 `InvalidParameterValue`（`:210-216`）。
3. **写时固化不变量**：只有选定后端后才由 `volume_update_db` (`cinder/scheduler/driver.py:44-57`) 写入 `host` / `cluster_name` / `scheduled_at` 并 `save()`（`:49-53`）；最后一步才是 `volume_rpcapi.create_volume(..., allow_reschedule=True)`（`cinder/scheduler/filter_scheduler.py:108-110`）。
4. **重试有界与去重不变量**：`retry['num_attempts'] > max_attempts` 抛 `NoValidBackend`（`:262-267`）；已选后端经 `_add_retry_backend`（`:195-208`）写入 `retry` 的 `hosts` / `backends`，下一轮由 RetryFilter 排除。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class Scheduler {
        +host_manager
        +volume_rpcapi
        +is_ready
    }
    class FilterScheduler {
        +max_attempts
        +cost_function_cache
        +options
    }
    class SchedulerManager {
        +driver
        +volume_api
        +sch_api
    }
    class SchedulerAPI {
        +RPC_API_VERSION
        +TOPIC
    }
    class HostManager {
        +backend_state_map
        +filter_classes
        +weight_classes
    }
    class BackendState {
        +free_capacity_gb
        +pools
        +backend_id
    }
    class PoolState {
        +pool_name
    }
    class BaseHandler~T~ {
        +extension_manager
        +get_all_classes
    }
    class BaseFilterHandler
    class BaseWeightHandler
    class BaseFilter {
        +run_filter_once_per_request
    }
    class BaseWeigher {
        +minval
        +maxval
    }
    class WeighedObject {
        +obj
        +weight
    }
    class ExtractSchedulerSpecTask
    class ScheduleCreateVolumeTask
    Scheduler <|-- FilterScheduler
    SchedulerManager --> FilterScheduler : driver
    SchedulerAPI --> SchedulerManager : cast create_volume
    Scheduler --> HostManager
    HostManager --> BackendState : backend_state_cls
    BackendState <|-- PoolState
    BaseHandler~T~ <|-- BaseFilterHandler
    BaseHandler~T~ <|-- BaseWeightHandler
    HostManager --> BaseFilterHandler
    HostManager --> BaseWeightHandler
    BaseFilterHandler --> BaseFilter
    BaseWeightHandler --> BaseWeigher
    BaseWeightHandler --> WeighedObject
    SchedulerManager --> ScheduleCreateVolumeTask : flow
    ScheduleCreateVolumeTask --> ExtractSchedulerSpecTask : flow
    ScheduleCreateVolumeTask --> FilterScheduler : driver_api
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `Scheduler` | `cinder/scheduler/driver.py:71` | `host_manager` / `volume_rpcapi` | 抽象基类，定义 `schedule_*` 契约（`:125-145`），由管理器装配单例 |
| `FilterScheduler` | `cinder/scheduler/filter_scheduler.py:37` | `max_attempts` / `cost_function_cache` / `options` | 默认调度驱动，经 `scheduler_driver` 注入（`cinder/scheduler/manager.py:52-55`） |
| `SchedulerManager` | `cinder/scheduler/manager.py:65` | `driver` / `volume_api` / `sch_api` | RPC 服务端端点，`create_volume` 走 taskflow（`:174-193`） |
| `SchedulerAPI` | `cinder/scheduler/rpcapi.py:26` | `RPC_API_VERSION` / `TOPIC` | RPC 客户端，`create_volume` 以 `cast` 投递（`:94-101`） |
| `HostManager` | `cinder/scheduler/host_manager.py:361` | `backend_state_map` / `filter_classes` / `weight_classes` | 维护后端状态缓存与扩展类注册表（`:377-390`） |
| `BackendState` | `cinder/scheduler/host_manager.py:92` | `free_capacity_gb` / `pools` / `capabilities` | 可变容量快照，`backend_id` 优先取 `cluster_name`（`:132-134`） |
| `PoolState` | `cinder/scheduler/host_manager.py:316` | `pool_name`，`pools=None`（`:323`） | 池级状态，继承 `BackendState`，无嵌套池 |
| `BaseHandler~T~` | `cinder/scheduler/base_handler.py:27` | `extension_manager` | stevedore 入口点加载（`:32`）与子类过滤（`:43-47`） |
| `BaseFilter` / `BaseFilterHandler` | `cinder/scheduler/base_filter.py:26` / `:59` | `run_filter_once_per_request` | 逐过滤器短路（`:103-116`） |
| `BaseWeigher` / `BaseWeightHandler` | `cinder/scheduler/base_weight.py:67` / `:121` | `minval` / `maxval` | 归一化后按权重降序排序（`:124-145`） |
| `WeighedObject` | `cinder/scheduler/base_weight.py:56` | `obj` / `weight` | `WeighedHost` 的载体（`cinder/scheduler/weights/__init__.py:23`） |
| `ExtractSchedulerSpecTask` / `ScheduleCreateVolumeTask` | `cinder/scheduler/flows/create_volume.py:31` / `:75` | `FAILURE_TOPIC`（`:85`） | 线性流两任务（`:167-172`） |

## 3. 符号级调用树（create_volume 调度链路）

```text
create_volume 请求 (POST /v3/volumes)
  ├─ cinder/scheduler/rpcapi.py:94 SchedulerAPI.create_volume
  │    └─ :101 cctxt.cast(ctxt, 'create_volume', **msg_args)
  ├─ cinder/scheduler/manager.py:175 SchedulerManager.create_volume (@objects.Volume.set_workers :174)
  │    ├─ :177 _wait_for_scheduler() -> driver.is_ready() (cinder/scheduler/driver.py:83)
  │    ├─ :180 cinder/scheduler/flows/create_volume.py:141 get_flow
  │    │    ├─ :167 ExtractSchedulerSpecTask.execute (:64) -> request_spec
  │    │    └─ :172 ScheduleCreateVolumeTask.execute (:119)
  │    └─ :193 flow_engine.run()
  ├─ cinder/scheduler/flows/create_volume.py:121 ScheduleCreateVolumeTask.execute -> driver_api.schedule_create_volume
  ├─ cinder/scheduler/filter_scheduler.py:89 FilterScheduler.schedule_create_volume
  │    ├─ :90 _schedule (:507)
  │    │    ├─ :508 _get_weighted_candidates (:269)
  │    │    │    ├─ :287 _populate_retry (:236) -> num_attempts+1 / NoValidBackend
  │    │    │    ├─ :320 host_manager.get_all_backend_states (cinder/scheduler/host_manager.py:607)
  │    │    │    ├─ :323 host_manager.get_filtered_backends (:447)
  │    │    │    │    └─ cinder/scheduler/base_filter.py:82 get_filtered_objects (filters 顺序短路)
  │    │    │    └─ :331 host_manager.get_weighed_backends (:455)
  │    │    │         └─ cinder/scheduler/base_weight.py:124 get_weighed_objects (weighers 归一化 + 降序)
  │    │    └─ :525 _choose_top_backend (:540) -> weighed_backends[0] (:541)
  │    │         └─ :545 cinder/scheduler/host_manager.py:291 BackendState.consume_from_volume
  │    ├─ :99 cinder/scheduler/driver.py:44 volume_update_db -> Volume.save
  │    ├─ :102 _post_select_populate_filter_properties (:185) -> _add_retry_backend (:195)
  │    └─ :108 self.volume_rpcapi.create_volume(..., allow_reschedule=True)
  └─ 失败分支 -> cinder/scheduler/flows/create_volume.py:112 notifier.error('scheduler.create_volume')
```

## 4. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
SchedulerAPI.create_volume (cinder/scheduler/rpcapi.py:94)
  ├─ [Stage 0 装配] SchedulerManager.create_volume (cinder/scheduler/manager.py:175)
  │    -> _wait_for_scheduler (:177) -> get_flow (:180) -> flow_engine.run (:193)
  ├─ [Stage 1 重试准入] _populate_retry (cinder/scheduler/filter_scheduler.py:236)
  │    -> max_attempts == 3 (cinder/scheduler/driver.py:35-37)
  ├─ [Stage 2 快照召回] get_all_backend_states (cinder/scheduler/host_manager.py:607)
  │    -> 迭代器只遍历一次 (cinder/scheduler/filter_scheduler.py:318-320)
  ├─ [Stage 3 过滤] get_filtered_backends (cinder/scheduler/host_manager.py:447)
  │    -> get_filtered_objects (cinder/scheduler/base_filter.py:82) -> 空集则返回 []
  ├─ [Stage 4 加权排序] get_weighed_backends (cinder/scheduler/host_manager.py:455)
  │    -> get_weighed_objects (cinder/scheduler/base_weight.py:124) -> 降序
  ├─ [Stage 5 选优] _choose_top_backend (cinder/scheduler/filter_scheduler.py:540)
  │    -> weighed_backends[0] -> consume_from_volume (:545)
  └─ [Stage 6 固化与投递] volume_update_db (cinder/scheduler/driver.py:44)
       -> create_volume(allow_reschedule=True) (cinder/scheduler/filter_scheduler.py:108)
```

| 关键常量 / 算法阈值 | 代码值 | 源码位置 | 业务 / 性能作用（修改影响） |
|---|---|---|---|
| `scheduler_max_attempts` | `3` | `cinder/scheduler/driver.py:35-37` | 超限抛 `NoValidBackend`；小于 1 时启动即失败 |
| `retry` 初值 `num_attempts` | `1` | `cinder/scheduler/filter_scheduler.py:252-256` | 每次重调度 `+1`（`:250`） |
| `max_attempts == 1` | 禁用重调度 | `cinder/scheduler/filter_scheduler.py:244-246` | 直接 `return`，不写 `retry` |
| `scheduler_default_filters` | `[AvailabilityZoneFilter, CapacityFilter, CapabilitiesFilter]` | `cinder/scheduler/host_manager.py:44-51` | 列表顺序即过滤执行顺序 |
| `scheduler_default_weighers` | `[CapacityWeigher]` | `cinder/scheduler/host_manager.py:52-56` | 列表顺序即加权执行顺序 |
| `scheduler_weight_handler` | `OrderedHostWeightHandler` | `cinder/scheduler/host_manager.py:57-60` | 决定加权后排序处理器 |
| `scheduler_driver` | `FilterScheduler` | `cinder/scheduler/manager.py:52-55` | 可替换的调度驱动类 |
| `scheduler_host_manager` | `HostManager` | `cinder/scheduler/driver.py:32-34` | 可替换的后端状态管理器 |
| `RPC_API_VERSION` / `RPC_DEFAULT_VERSION` | `3.7` / `3.0` | `cinder/scheduler/rpcapi.py:73-74` | migrate 在 3.3 / 3.0 分叉（`:108-117`） |
| `migration_policy` 默认 | `never` | `cinder/scheduler/filter_scheduler.py:133`；`cinder/scheduler/manager.py:274-277` | 禁止跨后端迁移 |
| multiattach `extra_specs` | `<is> True` | `cinder/scheduler/filter_scheduler.py:311-312` | 注入后触发能力过滤 |
| 配置重载间隔 | `5` 分钟 | `cinder/scheduler/scheduler_options.py:92` | JSON 动态配置缓存时效 |
| `capacity_weight_multiplier` | `1.0` | `cinder/scheduler/weights/capacity.py:28-31` | 正值分散、负值堆叠 |
| `allocated_capacity_weight_multiplier` | `-1.0` | `cinder/scheduler/weights/capacity.py:32-35` | 正值改为按已分配堆叠 |
| `OFFSET_MIN` / `OFFSET_MULT` | `10000` / `100` | `cinder/scheduler/weights/capacity.py:41-42` | 无限容量权重的替代值 |
| `BaseWeigher.weight_multiplier` | `1.0` | `cinder/scheduler/base_weight.py:79-86` | 默认权重乘数 |
| `normalize` 全相等 | `0` | `cinder/scheduler/base_weight.py:49-50` | 所有权重归零 |
| `REQUIRED_KEYS` | 9 键 `frozenset` | `cinder/scheduler/host_manager.py:366-375` | pool 上报缺键则不通知容量 |
| `FAILURE_TOPIC` | `scheduler.create_volume` | `cinder/scheduler/flows/create_volume.py:85` | 调度失败通知 topic |

## 5. 扩展点：入口点注册表与 evaluator

- 过滤器入口点 `setup.cfg:28-37` 注册 9 项：`AvailabilityZoneFilter`、`CapabilitiesFilter`、`CapacityFilter`、`DifferentBackendFilter`、`DriverFilter`、`JsonFilter`、`RetryFilter`（`IgnoreAttemptedHostsFilter`）、`SameBackendFilter`、`InstanceLocalityFilter`；加权入口点 `setup.cfg:38-43` 注册 5 项：`AllocatedCapacityWeigher`、`CapacityWeigher`、`ChanceWeigher`、`GoodnessWeigher`、`VolumeNumberWeigher`。
- `BaseHandler` 通过 `ExtensionManager(modifier_namespace)`（`cinder/scheduler/base_handler.py:32`）加载入口点，`get_all_classes` 以子类检查过滤（`:43-47`）。`HostManager._choose_backend_filters` (`cinder/scheduler/host_manager.py:392`) 对未知名称抛 `SchedulerHostFilterNotFound`（`:415-416`），`_choose_backend_weighers`（`:419-445`）对未知名称抛 `SchedulerHostWeigherNotFound`（`:443-444`）。
- `evaluate` (`cinder/scheduler/evaluator/evaluator.py:275`) 用 pyparsing `operatorPrecedence` 构造表达式文法（`:259-270`）：`EvalComparisonOp` 支持 `<`、`<=`、`>`、`>=`、`!=`、`==`、`>`（`:131-140`），`EvalFunction` 支持 `abs` / `max` / `min`（`:170-185`），解析失败抛 `EvaluatorParseException`（`:293-295`）；该 evaluator 为 `DriverFilter` / `JsonFilter` 解析 `extra_specs` 表达式提供支撑。

## 6. 共变耦合与修改清单（Co-Change Playbook）

- **新增过滤器**：在 `setup.cfg:28-37` 增加入口点 → 新类继承 `BaseBackendFilter`（`cinder/scheduler/filters/__init__.py:23`）并实现 `backend_passes`（`:31-36`）→ 若需默认启用则加入 `scheduler_default_filters`（`cinder/scheduler/host_manager.py:44-51`）→ 验证空集短路逻辑（`cinder/scheduler/base_filter.py:110-114`）→ 运行调度相关单测。
- **新增加权器**：在 `setup.cfg:38-43` 增加入口点 → 继承 `BaseHostWeigher`（`cinder/scheduler/weights/__init__.py:35`）并实现 `_weigh_object`（`cinder/scheduler/base_weight.py:88-90`）→ 按需覆写 `weight_multiplier` → 注意归一化全相等归零（`:49-50`）与降序排序（`:145`）→ 同步 `scheduler_default_weighers`（`cinder/scheduler/host_manager.py:52-56`）。
- **调整重试 / 容量阈值**：`scheduler_max_attempts`（`cinder/scheduler/driver.py:35-37`）必须与 `_populate_retry`（`cinder/scheduler/filter_scheduler.py:236-267`）联动；`_add_retry_backend`（`:195-208`）写入的 `backends` / `hosts` 键须与 RetryFilter 读取的键一致，否则重调度去重失效。
- **变更 RPC 端点**：`rpcapi.py:73-76` 的版本常量与 `cinder/scheduler/manager.py:68-70` 的 `target` 版本必须一致；migrate 的版本分叉（`cinder/scheduler/rpcapi.py:108-117`）与兼容端点 `migrate_volume_to_host`（`cinder/scheduler/manager.py:239-242`）需同步保留。
- **隐式陷阱**：`get_all_backend_states` 返回迭代器且只遍历一次（`cinder/scheduler/filter_scheduler.py:318-320`），提前重复消费会导致第二轮为空；`backend_id` 优先取 `cluster_name`（`cinder/scheduler/host_manager.py:132-134`），与 host 名比较需经 `utils.extract_host`（`cinder/scheduler/filter_scheduler.py:517`）。
- **上下游联动**：请求建模见 [api-service](api-service.md) 与 [volume-service](volume-service.md)，落点后的后端适配见 [data-and-adapter](data-and-adapter.md)，任一处 `request_spec` 字段变更都需同步 `populate_filter_properties`（`cinder/scheduler/filter_scheduler.py:53-63`）与 `ExtractSchedulerSpecTask._populate_request_spec`（`cinder/scheduler/flows/create_volume.py:43-62`）。
