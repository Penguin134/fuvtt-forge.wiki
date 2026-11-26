# 结构化日志 (`LogBus`) 与模块治理 (`ModuleRegistry`)

> 本页收录 **`LogBus` 结构化分级日志总线（`logging/log_bus.gd`）** 与 **`ModuleRegistry` 原生模块启用治理注册表（`plugins/module_registry.gd`）**，并附有 `mods/sdk-log-console/` 的推荐联调代码模板。  
> **双模复用说明**：`fu_sdk v1.3.0`（局外）与 `fu_runtime v2.0.0`（局内 `runtime.create_logger()` / `runtime.create_module_registry()`）**共享完全一致的 `LogBus` 与 `ModuleRegistry` 实现**，以下所有常量、字段与方法在两套模式中均适用。

---

## 1. `LogBus` 结构化日志总线（`logging/log_bus.gd`）

* **业务用途**：将导入过程中的调试、信息、警告与错误日志统一收口到有界环形缓冲区，提供实时回调订阅、序列游标读取与面向宿主 `ImportBridge` 的防淹没保护。
* **模块分类**：核心基础设施（随 `ImportSession` / `WorldBuilder` 自动创建并共享，无需在 `set_enabled_modules` 中开启）。
* **前置与互斥**：**日常场景请直接调用 `session.get_logger()` 或 `builder.get_logger()` 获取共享实例**；请避免在业务导入中另行调用 `sdk.create_logger()`，否则新建的独立日志实例会与宿主警告弹窗及 `WorldBuilder` 内置日志脱节。

### 1.1 实例化与最小调用示例

```gdscript
# 1. 从当前导入会话获取共享日志总线（与 builder.get_logger() 为同一实例）
var logger: RefCounted = session.get_logger()
# 2. 按需设置最低记录级别，并写入 info / warn 结构化日志（可附带上下文字典）
logger.set_min_level(int(logger.LEVEL_DEBUG))
var info_entry: Dictionary = logger.info("my_mod", "开始解析地图图层", {"layer": "walls"})
var warn_entry: Dictionary = logger.warn("my_mod", "跳过缺失贴图引用", {"ref": "missing.png"})
# 3. 检查写入返回的条目字典（被级别过滤时返回 {}）并读取警告集合
if not info_entry.is_empty():
	session.report_progress("日志已记录 seq=" + str(int(info_entry.get("seq", 0))))
var warnings: Array = logger.get_warnings(0)
if not warn_entry.is_empty() and not warnings.is_empty():
	session.report_progress("本次累计警告条目数：" + str(warnings.size()))
```

### 1.2 级别常量、容量上限与日志条目字段表

| 常量名 | 值 | 说明 |
| :--- | :--- | :--- |
| `LEVEL_DEBUG` / `LEVEL_INFO` / `LEVEL_WARNING` / `LEVEL_ERROR` | `10` / `20` / `30` / `40` | 四级日志优先级阈值。 |
| `DEFAULT_MAX_ENTRIES` | `512` | 环形缓冲区默认最大保留条目数（最小可设为 `1`）。 |
| `HOST_MAX_WARNINGS` | `100` | 单次导入向宿主 `host.warn()` 转发的最大警告条数上限（与客户端限制对齐）。 |
| `HOST_MAX_NOTES_CHARS` | `7000` | 单次导入向宿主 `host.warn()` 转发的累计文本字符上限（超出后自动截断或跳过转发，防止撑爆导入确认/结果弹窗）。 |

每条写入 `LogBus` 的标准日志 `Dictionary` 包含以下 7 个固定字段（若日志被 `min_level` 过滤，则返回空字典 `{}`）：

| 字段名 | GDScript 类型 | 说明与约束 |
| :--- | :--- | :--- |
| `seq` | `int` | 单调递增序列号（从 `1` 开始，`clear()` 后不重置）。 |
| `level` | `int` | 数值优先级（常见为 `10` / `20` / `30` / `40`）。 |
| `level_name` | `String` | 级别名称：`"DEBUG"` \| `"INFO"` \| `"WARNING"` \| `"ERROR"`。 |
| `source` | `String` | 来源模块或组件名（经控制字符清理与首尾去空后若为空则回退 `"sdk"`）。 |
| `message` | `String` | 经控制字符与换行清理后的单行日志正文。 |
| `context` | `Dictionary` | 经有界深拷贝隔离后的上下文字典副本（默认 `{}`）。 |
| `timestamp_msec` | `int` | 写入时刻的 `Time.get_ticks_msec()` 毫秒时间戳。 |

### 1.3 `LogBus` 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `configure(max_entries: int = DEFAULT_MAX_ENTRIES, min_level: int = LEVEL_DEBUG, emit_to_engine: bool = true) -> void` | 一次性配置缓冲区上限、最低记录级别与引擎错误同步开关。 |
| `set_max_entries(max_entries: int) -> void` / `get_max_entries() -> int` | 调整环形缓冲容量（自动钳位 `>= 1`；缩小时从头部裁剪最旧条目）。 |
| `set_min_level(level: int) -> void` / `get_min_level() -> int` | 设置或查询过滤阈值，低于 `min_level` 的日志会被静默忽略并返回 `{}`。 |
| `set_emit_to_engine(enabled: bool) -> void` / `is_emit_to_engine() -> bool` | 控制 `LEVEL_ERROR` 是否同步调用引擎 `push_error()`（`WARNING` 调 `push_warning()`，其余调 `print()`）。 |
| `attach_import_host(host: RefCounted, forward_reports: bool = false) -> void` | 绑定宿主 `ImportBridge` 对象。默认将 `WARNING` 与 `ERROR` 同步转发到 `host.warn()`（受 `100` 条 / `7000` 字符与去重保护）；仅当 `forward_reports = true` 时才把 `DEBUG` / `INFO` 转发至 `host.report()`。 |
| `detach_import_host() -> void` / `get_import_host() -> RefCounted` / `has_import_host() -> bool` | 解除绑定、查询当前宿主引用或判断是否已绑定宿主。 |
| `get_host_warning_count() -> int` / `get_host_warning_chars() -> int` | 查询本次导入已成功转发给宿主 `host.warn()` 的警告条数与累计字符数。 |
| `forward_host_warning(source: String, message: String) -> bool` | 直接通过受 `100` 条 / `7000` 字符预算和去重保护的宿主警告通道转发一条消息至 `host.warn()`，**不额外推入环形缓冲区**。成功返回 `true`，被拦截或无宿主返回 `false`。 |
| `debug(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_DEBUG`（10）日志，返回生成条目（被阈值过滤返回 `{}`）。 |
| `info(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_INFO`（20）日志，返回生成条目。 |
| `warn(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_WARNING`（30）日志并按预算转发至宿主 `host.warn()`。 |
| `error(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_ERROR`（40）日志，按预算转发至宿主 `host.warn()`，并在 `emit_to_engine == true` 时调用 `push_error()`。 |
| `log(level: int, source: String, message: String, context: Dictionary = {}) -> Dictionary` | 通用级别写入入口；`log_entry(level, source, message, context)` 为其底层等价方法。 |
| `subscribe(callback: Callable) -> int` | 注册单参数实时日志回调函数（如 `func(entry: Dictionary) -> void:`）。内部校验回调有效性及命名方法签名，非法回调返回 `-1`；成功返回正整数 `token`。 |
| `unsubscribe(token: int) -> bool` | 注销指定 `token` 的回调订阅（成功返回 `true`，无效返回 `false`）。 |
| `get_entries(min_level: int = 0, since_seq: int = 0, limit: int = 0) -> Array` | 按最低级别、起始序列号（严格大于 `since_seq`）与最大返回条数查询缓冲区快照副本（`0` 表示不限制）。 |
| `get_warnings(since_seq: int = 0) -> Array` | 等价于 `get_entries(LEVEL_WARNING, since_seq, 0)`，快速提取所有警告与错误条目。 |
| `clear() -> void` / `size() -> int` / `get_last_seq() -> int` | 清空缓冲区（保留自增 `seq`）、查询当前缓存条目数及最新序列号。 |

> **内存释放注意事项（`unsubscribe`）与无头校验安全重放 `ERROR`**：
> 1. **订阅后需注销**：在 GDScript 中，通过 `logger.subscribe(func(entry): ...)` 传入的匿名 Lambda `Callable` 会强引用捕获外层变量（如数组或宿主脚本实例）。如果在 `prepare_import()` 结束前未调用 `logger.unsubscribe(token)`，将在无头校验退出时触发 `ObjectDB / resources leaked at exit`。**请在每一条正常返回和异常提前返回路径上注销订阅。**
> 2. **安全记录预期内的 `ERROR` 数据**：无头验证器会将任何真正触发的引擎 `ERROR:` stderr 行判定为脚本异常。如果你编写诊断工具需要**将外部文本里的 `[ERROR]` 历史日志重放进 `LogBus` 而不希望引擎打印真实异常**，应先临时关闭 `set_emit_to_engine(false)`，调用 `logger.error(...)` 后再恢复原值：
>
> ```gdscript
> var prev_emit: bool = bool(logger.is_emit_to_engine())
> logger.set_emit_to_engine(false)
> logger.error("log_input", line_text, {"line": line_no})
> logger.set_emit_to_engine(prev_emit)
> ```

---

## 2. `ModuleRegistry` 原生模块治理注册表（`plugins/module_registry.gd`）

* **业务用途**：在导入期声明目标世界启用的原生模块集合、解析别名与前置依赖、识别 Playtest 阻塞模块，并控制未启用模块写入时的降级策略（保留或跳过）。
* **模块分类**：核心基础设施（由 `WorldBuilder` 自动内建并持有，日常启用声明也可直接通过 `builder.set_enabled_modules(...)` 转发）。
* **前置与互斥**：日常优先使用 `builder.get_module_registry()`（仅在无 `WorldBuilder` 的离线审计中才用 `sdk.create_module_registry(log_bus, session)`）；3 个未编目候选模块（`entity_notes`、`music_board`、`module_example`）不可通过 `set_enabled_modules` 强制启用。

### 2.1 实例化与最小调用示例

```gdscript
# 1. 从 WorldBuilder 获取内置模块治理注册表
var registry: RefCounted = builder.get_module_registry()
# 2. 声明本存档启用的可选模块，并设置未启用模块的处理策略（"preserve" 或 "skip"）
registry.set_enabled_modules(["simple_fog", "grid_alignment"])
registry.set_disabled_module_policy(registry.POLICY_SKIP)
# 3. 查询模块状态与门控结果（注意：GDScript 中非空失败字典在 if gate: 下也为真，必须显式检查字段！）
var fog_status: String = registry.get_module_status("simple_fog")
var gate: Dictionary = registry.check_and_warn("campaign_time", "write_calendar")
if not bool(gate.get("ok", false)) or bool(gate.get("skipped", false)):
	session.add_warning("模块未启用或被跳过：%s (status=%s, simple_fog=%s)" % [
		str(gate.get("reason", "")), str(gate.get("status", "")), fog_status
	])
```

### 2.2 策略常量、状态枚举与核心返回值字段表

* **未启用模块处置策略（`disabled_module_policy`）**：
  * `POLICY_PRESERVE = "preserve"`（**默认**）：即使模块当前未启用、未编目或处于 `playtest_blocked`，依然将校验通过的组件或 `world.modules` 状态**安全保留写入存档**（对应组件在未启用时可通过 `parked = true` 停放），同时通过 `LogBus` 记录一条提示性警告。
  * `POLICY_SKIP = "skip"`：当调用被禁用的可选模块、候选模块或 `playtest_blocked` 模块时，直接跳过写入操作并返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<module_id>"}`。
* **模块状态枚举常量（`STATUS_*`）**：
  * `STATUS_CORE = "core"`（核心模块，始终启用）
  * `STATUS_ENABLED = "enabled"`（已声明启用的可选模块）
  * `STATUS_DISABLED = "disabled"`（未启用的可选模块）
  * `STATUS_PLAYTEST_BLOCKED = "playtest_blocked"`（当前客户端版本阻塞模块，如 Steam Playtest `v0.0.61–v0.0.62` 中的 `campaign_time` 与 `dnd_opportunity` 默认标记为此状态并保留已有数据）
  * `STATUS_UNCALOGUED_CANDIDATE = "uncatalogued_candidate"`（未入正式目录的候选模块）
  * `STATUS_UNKNOWN = "unknown"`（未登记的未知模块 ID）

> **返回值判断提示**：在 GDScript 中，**任何非空 `Dictionary`（哪怕内容是 `{"ok": false, "skipped": true, "reason": "module_disabled:campaign_time"}`）在 `if gate:` 条件判断中都会被视为真值（truthy）**。调用 `check_and_warn()` 或分插件写入接口后，请使用 `bool(gate.get("ok", false))` 与 `bool(gate.get("skipped", false))` 显式判错。

**`check_and_warn(module_id, action)` 返回字典字段表**：

| 字段名 | GDScript 类型 | 出现条件与值说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 门控检查是否允许继续执行（`POLICY_SKIP` 拦截时为 `false`，其余为 `true`）。 |
| `enabled` | `bool` | 目标模块当前是否处于 `core` 或 `enabled` 可用状态。 |
| `module_id` | `String` | 经 `resolve_module_id()` 解析后的规范模块 ID。 |
| `status` | `String` | `STATUS_*` 状态枚举值之一。 |
| `policy` | `String` | 当前生效的策略（`"preserve"` 或 `"skip"`）。 |
| `skipped` | `bool` | 是否因 `"skip"` 策略被跳过。 |
| `reason` | `String` | 仅当 `skipped == true` 时存在，固定为 `"module_disabled:" + module_id`。 |
| `warning` | `String` | 仅当模块未启用/被阻塞/为候选模块时附带，记录发出警告的完整文本。 |

**`get_module_entry(module_id)` 返回字典字段表**（未知模块返回 `{}`）：

| 字段名 | GDScript 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | `String` | 规范模块 ID（与入参别名解析后一致）。 |
| `display_name` | `String` | 模块中文显示名称。 |
| `core` | `bool` | 是否为 9 个核心模块之一。 |
| `default_enabled` | `bool` | 默认是否随客户端开启（核心模块为 `true`，其余为 `false`）。 |
| `version` / `network_version` | `int` | 模块内部版本与联机协议版本号。 |
| `requires` / `conflicts` | `Array` | 前置依赖模块 ID 列表与互斥列表。 |
| `path` | `String` | 宿主内建场景资源路径（如 `res://modules/...`）。 |
| `world_module_key` | `String` | 写入 `world.modules` 时的键名（无世界级状态时为 `""`）。 |
| `component_scripts` | `Array` | 关联组件脚本路径列表（用于 `find_module_for_component` 反查）。 |
| `floor_content_records` | `String` | 关联的楼层内容集合字段名（如 `"strokes"`，无则为 `""`）。 |
| `stateless` / `runtime_only` | `bool` | 是否为无持久化状态的纯运行时模块。 |
| `candidate` | `bool` | 是否为 3 个未编目候选模块之一。 |
| `playtest_blocked` / `blocked_reason` | `bool` / `String` | 动态计算后的 Playtest 阻塞状态及阻塞说明文本。 |
| `services` / `aliases` | `Array` | 注册的扩展服务名与模块别名列表。 |
| `status` / `enabled` | `String` / `bool` | 动态注入的当前 `STATUS_*` 状态与 `is_module_enabled()` 布尔结果。 |

**`get_last_probe_report()` 返回字典字段表**（未调用 `probe_feature_manager()` 前返回 `{}`）：

| 字段名 | GDScript 类型 | 出现条件与值说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 探针读取是否成功（`true` \| `false`）。 |
| `source` | `String` | 成功时存在：`"snapshot_dict"` \| `"feature_manager_snapshot"` \| `"feature_manager_choices"`。 |
| `probed_rows` | `int` | 解析到的模块行或选项总数（失败时为 `0`）。 |
| `healthy` | `bool` | 成功时存在，反映宿主快照健康标志（默认 `true`）。 |
| `campaign_blockers` | `Array` | 成功时存在，宿主快照报告的战役级阻塞项数组。 |
| `reason` | `String` | 失败时存在：`"null_feature_manager"` \| `"unsupported_probe_source"` \| `"missing_rows_or_choices"`。 |

### 2.3 全部 33 个模块完整目录（9 核心 + 21 可选 + 3 候选）

#### A. 9 个核心模块（`core = true`，始终启用）

| 规范 `module_id` | 常见别名 | 依赖模块（`requires`） | 关联组件 / 说明 |
| :--- | :--- | :--- | :--- |
| `feature_networking` | `net` | — | 多人联机网络会话核心 |
| `feature_component_sync` | `component_sync` | `feature_networking`, `feature_layer_stack` | 实体组件同步框架 |
| `feature_edit_mode` | `mode_bar` | — | 桌面编辑模式与 `comp_unit.gd`（有配套 SDK） |
| `feature_floor_system` | `floor_system` | — | 楼层系统（有配套 SDK） |
| `feature_layer_stack` | `layer_stack` | `feature_floor_system` | 权限图层栈（有配套 SDK） |
| `feature_obstacle_authoring` | `obstacle_authoring` | `feature_edit_mode`, `feature_layer_stack` | 障碍物与 `comp_obstacle.gd`（有配套 SDK） |
| `feature_debug_hooks` | `debug_hooks` | — | 调试钩子 |
| `feature_component_library` | `component_brush` | `feature_edit_mode` | 组件画刷 |
| `feature_entity_library` | `entity_placement` | `feature_edit_mode` | 实体放置与全局素材库（有配套 SDK） |

#### B. 21 个可选目录模块（默认未开启，需通过 `set_enabled_modules` 或 `probe_feature_manager` 声明）

| 规范 `module_id` | 依赖模块（`requires`） | 说明与状态 |
| :--- | :--- | :--- |
| `scene_box` | `feature_edit_mode`, `feature_layer_stack`, `feature_component_sync` | 场景传送盒与 `SceneRepository v2`（有配套 SDK） |
| `portal` | `areas` | 同存档双向传送门（有配套 SDK） |
| `grid_alignment` | `feature_edit_mode`, `feature_layer_stack`, `feature_component_sync` | 方格网格与磁吸对齐（有配套 SDK） |
| `simple_fog` | `feature_obstacle_authoring`, `feature_component_sync`, `feature_edit_mode` | 战争迷雾、棋子视野与点光源（有配套 SDK） |
| `image_flip` | `feature_edit_mode`, `feature_component_sync` | 实体水平/垂直镜像翻转（有配套 SDK） |
| `drag_movement` | `feature_edit_mode`, `feature_component_sync`, `feature_obstacle_authoring` | 拖拽移动与移动速度组件（有配套 SDK） |
| `drawing` | `feature_layer_stack`, `feature_edit_mode`, `feature_component_sync` | 桌面画笔、文本墨水与实体手绘（有配套 SDK） |
| `areas` | `feature_layer_stack`, `feature_edit_mode`, `feature_component_sync` | 空间区域标记层与 `comp_area.gd`（有配套 SDK） |
| `checklist` | `feature_component_sync` | 任务清单与规则自动化宏（有配套 SDK） |
| `resource_pool` | `feature_edit_mode`, `feature_component_sync` | 数值资源条与消费凭据（有配套 SDK） |
| `character_roster` | `feature_component_sync`, `feature_edit_mode` | 角色名册与认领归属（有配套 SDK） |
| `backpack` | `feature_edit_mode`, `feature_component_sync` | 16 格实体背包（有配套 SDK） |
| `follow` | `drag_movement` | 棋子自动跟随（有配套 SDK） |
| `candidate_initiative` | `feature_networking`, `feature_component_sync`, `feature_edit_mode` | 先攻回合与战斗追踪，提供 `initiative.manual`（有配套 SDK） |
| `dice` | `feature_networking`, `feature_component_sync` | 3D 骰子表达式、工作区与历史记录（有配套 SDK） |
| `campaign_time` | `feature_component_sync` | 战役时间线（**`playtest_blocked` v0.0.61–v0.0.62**，有配套 SDK） |
| `dnd_opportunity` | `drag_movement`, `simple_fog` | D&D 借机与扩展角色卡（**`playtest_blocked` v0.0.61–v0.0.62**，有配套 SDK） |
| `room_chat` | `feature_component_sync`, `feature_edit_mode` | 无状态聊天模块（纯宿主 UI，无状态写入） |
| `player_cursors` | `feature_component_sync` | 无状态玩家光标同步 |
| `map_fog_editor` | `feature_edit_mode`, `feature_layer_stack`, `feature_component_sync`, `feature_obstacle_authoring` | 无状态迷雾编辑工具 |
| `detached_sidebar` | — | 无状态分离式侧边栏 |

#### C. 3 个未编目候选模块（`candidate = true`，状态恒为 `uncatalogued_candidate`）

| 规范 `module_id` | 依赖 / 别名 | 关联组件与说明 |
| :--- | :--- | :--- |
| `entity_notes` | — | 关联 `comp_entity_note.gd`；交互式图钉笔记，有配套 SDK；写入后宿主反序列化默认自动停放（`parked = true`） |
| `music_board` | — | 无状态候选音乐面板（提供 `music_board` 服务） |
| `module_example` | 依赖 `feature_edit_mode`, `feature_component_library`；别名 `feature_module_example` | 关联 `comp_example_badge.gd`；无状态候选示例模块 |

### 2.4 `ModuleRegistry` 全部公开方法

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `configure(log_bus: RefCounted = null, session: RefCounted = null) -> void` | 绑定或重置日志总线与会话上下文（`set_logger` / `get_logger` / `set_session` 可单独调整）。 |
| `resolve_module_id(module_id: String) -> String` | 将别名（如 `"mode_bar"`、`"net"`、`"feature_module_example"`）解析为规范 `module_id`。 |
| `set_disabled_module_policy(policy: String) -> bool` / `get_disabled_module_policy() -> String` | 设置或读取 `"preserve"` / `"skip"` 策略（非法策略字符串返回 `false`）。 |
| `set_enabled_modules(modules: Array) -> void` | 批量声明当前启用模块（支持 `"simple_fog"` 字符串列表或 `{"id": "simple_fog", "enabled": true}` 字典列表；核心模块与未编目候选模块不受覆盖）。 |
| `set_module_enabled(module_id: String, enabled: bool) -> bool` | 单独开启或关闭某个可选模块。核心模块传 `enabled = true` 返回 `true`（`false` 返回 `false`）；未编目候选模块不可通过此方法强制启用。 |
| `set_module_blocked(module_id: String, blocked: bool, reason: String = "") -> bool` | 覆写或解除某个模块的 Playtest 阻塞标记（核心模块不允许设为阻塞）。 |
| `is_module_blocked(module_id: String) -> bool` / `get_blocked_reason(module_id: String) -> String` | 查询模块当前是否处于 `playtest_blocked` 及其阻塞原因字符串。 |
| `is_module_enabled(module_id: String) -> bool` | 检查 `get_module_status(module_id)` 是否为 `STATUS_CORE` 或 `STATUS_ENABLED`（前置依赖是否缺失由 `get_missing_dependencies()` 与 `check_and_warn()` 单独检查）。 |
| `get_module_status(module_id: String) -> String` | 返回 `STATUS_*` 状态枚举字符串之一。 |
| `get_module_entry(module_id: String) -> Dictionary` | 返回模块目录元数据字典深拷贝（含动态 `status` / `enabled` 等字段；未知模块返回 `{}`）。 |
| `list_modules(include_candidates: bool = true) -> Array` | 列出所有已登记模块元数据列表（`include_candidates = false` 时仅含 30 个目录模块）。 |
| `find_module_for_component(script_path: String) -> String` | 根据组件脚本路径（如 `"res://modules/simple_fog/comp_simple_vision.gd"`）反查所属规范 `module_id`。 |
| `get_missing_dependencies(module_id: String) -> Array[String]` | 返回该模块当前尚未启用的前置依赖模块 ID 列表。 |
| `probe_feature_manager(feature_manager: Variant) -> bool` / `get_last_probe_report() -> Dictionary` | 探测宿主 `FeatureManager` 快照字典或对象（支持 `snapshot()` / `module_choices()`），自动同步其已启用与阻塞模块状态并保存最近一次探针报告。 |
| `check_and_warn(module_id: String, action: String = "") -> Dictionary` | 执行门控检查并在模块未启用或缺失前置依赖时向 `LogBus` 发送警告。返回包含 `ok`、`enabled`、`module_id`、`status`、`policy`、`skipped` 等键的字典（`skip` 策略拦截时返回 `ok: false, skipped: true`）。 |

---

## 3. 实战参考：`mods/sdk-log-console/` 诊断工作流

仓库内置的 `mods/sdk-log-console/` 演示了在真实插件中组合使用 `LogBus`、`ModuleRegistry` 与分插件 SDK 的标准模式。以下为直接提炼自 `mods/sdk-log-console/entry.gd` 的核心诊断订阅、跨模块审计与全路径安全注销模板：

```gdscript
func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	var session = sdk.create_session(host, options)
	var builder = sdk.create_world_builder(session, 150.0)
	if not builder.is_ready():
		return builder.get_setup_result()

	# 1. 获取共享日志总线并开启实时订阅（订阅之后的所有返回分支都必须调用 unsubscribe）
	var logger: RefCounted = session.get_logger()
	logger.set_min_level(int(logger.LEVEL_DEBUG))
	logger.attach_import_host(host, true)
	var live_entries: Array[Dictionary] = []
	var sub_token: int = int(logger.subscribe(func(entry: Dictionary) -> void:
		live_entries.append(entry)
	))

	# 2. 对目标模块执行 R2 审计与可用性检查（未启用模块按当前策略记录警告或跳过）
	var registry: RefCounted = builder.get_module_registry()
	for mid: String in ["simple_fog", "campaign_time", "checklist", "drawing"]:
		var check_res: Dictionary = registry.check_and_warn(mid, "console_audit")
		var psdk: RefCounted = builder.get_plugin_sdk(mid)
		var avail: Dictionary = psdk.get_availability() if psdk != null else {}
		logger.info("sdk_log_console", "审计 %s: status=%s" % [mid, str(check_res.get("status", avail.get("status", "unknown")))])

	# 3. 无论几何预览失败提前返回还是正常完成，均须注销订阅以防止无头退出对象泄漏
	if not builder.finish_geometry_preview():
		logger.unsubscribe(sub_token)
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("几何预览未能完成，请重试。")
	logger.unsubscribe(sub_token)
	return builder.build_result(live_entries.size(), 0)
```

> 完整实现（包含 `.json` / `.log` 文本回放时临时关闭 `set_emit_to_engine(false)`、通过 `builder.checklist()` / `builder.drawing()` 写入世界内诊断看板，以及 `builder.set_module_state("sdk_log_console", 1, ...)` 汇总输出）请直接查阅仓库内的 `mods/sdk-log-console/entry.gd` 与 `mods/sdk-log-console/README.md`。

上一页: [玩法与规则插件 SDK](API-Gameplay-Plugins) | 下一页: [CLI 工具与常见排错](CLI-and-Troubleshooting)
