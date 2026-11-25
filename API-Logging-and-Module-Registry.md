# 结构化日志 (`LogBus`) 与模块治理 (`ModuleRegistry`)

> 本页收录 `fu_sdk v1.3.0` 的两大横切基础设施：**`LogBus` 结构化分级日志总线（`logging/log_bus.gd`）**与 **`ModuleRegistry` 原生模块启用治理注册表（`plugins/module_registry.gd`）**，并附有仓库内置诊断插件 `mods/sdk-log-console/` 的推荐联调模式。

## 1. `LogBus` 结构化日志总线（`logging/log_bus.gd`）

通过 `session.get_logger()`、`builder.get_logger()` 或 `sdk.create_logger(options)` 获取。`LogBus` 将导入过程中的调试、信息、警告与错误日志统一收口到有界环形缓冲区，并提供可订阅的回调通道与面向宿主 `ImportBridge` 的防淹没保护。

### 1.1 级别常量、容量上限与条目结构

| 常量名 | 值 | 说明 |
| :--- | :--- | :--- |
| `LEVEL_DEBUG` / `LEVEL_INFO` / `LEVEL_WARNING` / `LEVEL_ERROR` | `10` / `20` / `30` / `40` | 四级日志优先级阈值。 |
| `DEFAULT_MAX_ENTRIES` | `512` | 环形缓冲区默认最大保留条目数（最小可设为 `1`）。 |
| `HOST_MAX_WARNINGS` | `100` | 单次导入向宿主 `host.warn()` 转发的最大警告条数上限（与客户端限制对齐）。 |
| `HOST_MAX_NOTES_CHARS` | `7000` | 单次导入向宿主 `host.warn()` 转发的累计文本字符上限（超出后自动截断或跳过转发，防止撑爆导入确认/结果弹窗）。 |
| `MAX_CONTEXT_DEPTH` / `MAX_CLONE_VISITS` / `MAX_CLONE_BYTES` | `32` / `2097152` / `4 * 1024 * 1024`（`4 MiB`） | 单条日志 `context` 字典的有界 DAG 深拷贝上限（严控 `4 MiB` 防止高并发日志导致内存膨胀）。 |
| `MAX_NOTIFY_DEPTH` | `32` | 订阅回调重入嵌套保护深度上限。 |

每条写入 `LogBus` 的标准日志 `Dictionary` 包含以下 7 个固定字段：

```gdscript
{
	"seq": 1,                   # int：单调递增序列号（从 1 开始）
	"level": 30,                # int：10 / 20 / 30 / 40
	"level_name": "WARNING",    # String："DEBUG" | "INFO" | "WARNING" | "ERROR"
	"source": "simple_fog",     # String：来源模块或组件名（经 sanitize_line_text 清理后为空则回退 "sdk"）
	"message": "...",           # String：经 sanitize_line_text 清理后的日志正文
	"context": {},              # Dictionary：受 4 MiB / 深度 32 保护的上下文副本
	"timestamp_msec": 123456,   # int：Time.get_ticks_msec() 毫秒时间戳
}
```

### 1.2 配置、宿主桥接与日志写入方法

| 方法签名 | 用途与行为说明 |
| :--- | :--- |
| `configure(max_entries: int = 512, min_level: int = 10, emit_to_engine: bool = true) -> void` | 一次性配置缓冲区上限、最低记录级别与引擎错误同步开关。 |
| `set_max_entries(max_entries: int) -> void` / `get_max_entries() -> int` | 调整环形缓冲容量（自动钳位 `>= 1`；缩小时裁剪最旧条目）。 |
| `set_min_level(level: int) -> void` / `get_min_level() -> int` | 设置或查询过滤阈值，低于 `min_level` 的日志会被静默忽略并返回 `{}`。 |
| `set_emit_to_engine(enabled: bool) -> void` / `is_emit_to_engine() -> bool` | 控制 `LEVEL_ERROR` 是否同步调用引擎 `push_error()`。**重要**：详见下方“安全重放 `ERROR` 日志”模式。 |
| `attach_import_host(host: RefCounted, forward_reports: bool = false) -> void` | 绑定宿主 `ImportBridge` 对象。默认将 `WARNING` 与 `ERROR` 同步转发到 `host.warn()`（受 `100` 条 / `7000` 字符去重保护）；仅当 `forward_reports = true` 时才把 `DEBUG` / `INFO` 转发至 `host.report()`。 |
| `detach_import_host() -> void` / `get_import_host() -> RefCounted` / `has_import_host() -> bool` | 解除或查询当前绑定的宿主对象（内部以 `WeakRef` 持有或按生命周期清理）。 |
| `get_host_warning_count() -> int` / `get_host_warning_chars() -> int` | 查询本次导入已成功转发给宿主 `host.warn()` 的警告条数与累计字符数。 |
| `forward_host_warning(source: String, message: String) -> bool` | 直接通过受 `100 / 7000` 预算和去重保护的宿主警告通道转发一条消息至 `host.warn()`，**不额外推入 `_entries` 环形缓冲区**（避免重复入库）。成功转发返回 `true`，被预算截断或无宿主时返回 `false`。 |
| `debug(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_DEBUG`（10）日志，返回生成条目（被阈值过滤返回 `{}`）。 |
| `info(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_INFO`（20）日志。 |
| `warn(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_WARNING`（30）日志并按预算转发至宿主 `host.warn()`。 |
| `error(source: String, message: String, context: Dictionary = {}) -> Dictionary` | 记录 `LEVEL_ERROR`（40）日志，按预算转发至宿主 `host.warn()`（带 `[ERROR]` 前缀），并在 `emit_to_engine == true` 时调用 `push_error()`。 |
| `log(level: int, source: String, message: String, context: Dictionary = {}) -> Dictionary` | 通用级别写入入口（`log_entry(...)` 为等价别名）。 |

### 1.3 订阅、查询与内存防泄漏规则

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `subscribe(callback: Callable) -> int` | 注册单参数实时日志回调函数（如 `func(entry: Dictionary) -> void:`）。内部校验回调有效性及命名方法签名，非法回调返回 `-1`；成功返回正整数 `token`。 |
| `unsubscribe(token: int) -> bool` | 注销指定 `token` 的回调订阅。 |
| `get_entries(min_level: int = 0, since_seq: int = 0, limit: int = 0) -> Array` | 按最低级别、起始序列号（不含 `since_seq` 本身）与最大返回条数查询缓冲区快照副本（`0` 表示不限制）。 |
| `get_warnings(since_seq: int = 0) -> Array` | 等价于 `get_entries(LEVEL_WARNING, since_seq, 0)`，快速提取所有警告与错误条目。 |
| `clear() -> void` / `size() -> int` / `get_last_seq() -> int` | 清空缓冲区（保留自增 `seq`）、查询当前缓存条目数及最新序列号。 |

> **防内存泄漏铁律（`unsubscribe`）与无头校验安全重放 `ERROR`**：
> 1. **订阅必注销**：在 GDScript 中，通过 `logger.subscribe(func(entry): ...)` 传入的匿名 Lambda `Callable` 会强引用捕获外层变量（如数组或宿主脚本实例）。如果在 `prepare_import()` 结束前未调用 `logger.unsubscribe(token)`，将在无头校验退出时触发 `ObjectDB / resources leaked at exit`。**务必在每一条正常返回和异常提前返回路径上注销订阅。**
> 2. **安全记录预期内的 `ERROR` 数据**：无头验证器会将任何真正触发的引擎 `ERROR:`  stderr 行判定为脚本异常。如果你编写诊断工具需要**将外部文本里的 `[ERROR]` 历史日志重放进 `LogBus` 而不希望引擎打印真实异常**，应先临时关闭 `set_emit_to_engine(false)`，调用 `logger.error(...)` 后再恢复原值：
>
> ```gdscript
> var prev_emit: bool = bool(logger.is_emit_to_engine())
> logger.set_emit_to_engine(false)
> logger.error("log_input", line_text, {"line": line_no})
> logger.set_emit_to_engine(prev_emit)
> ```

---

## 2. `ModuleRegistry` 原生模块治理注册表（`plugins/module_registry.gd`）

Fu vtt 桌面宿主由多个核心模块与可选功能模块组成，不同客户端版本或玩家房间开启的模块可能不同。`ModuleRegistry` 负责在导入期声明目标世界所启用的模块集合、检查依赖关系、识别 Steam Playtest 暂时阻塞的模块，并决定当插件调用了一个未启用模块时的处理策略。

可通过 `builder.get_module_registry()` 或 `sdk.create_module_registry(log_bus, session)` 获取。

### 2.1 策略、状态常量与 33 个模块完整目录

* **未启用模块处置策略（`disabled_module_policy`）**：
  * `POLICY_PRESERVE = "preserve"`（**默认**）：即使模块当前未启用或处于 `playtest_blocked`，依然将校验通过的组件或 `world.modules` 状态**安全保留写入存档**（对应组件在未启用时可通过 `parked = true` 停放），同时通过 `LogBus` 记录一条提示性警告（若该模块是可选/候选模块且宿主未显式启用）。
  * `POLICY_SKIP = "skip"`：当调用被禁用的可选模块、候选模块或 `playtest_blocked` 模块时，直接跳过写入操作并返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<module_id>"}`。

* **模块状态枚举**：`STATUS_CORE = "core"`、`STATUS_ENABLED = "enabled"`、`STATUS_DISABLED = "disabled"`、`STATUS_PLAYTEST_BLOCKED = "playtest_blocked"`、`STATUS_UNCALOGUED_CANDIDATE = "uncatalogued_candidate"`、`STATUS_UNKNOWN = "unknown"`。
* **Playtest 阻塞说明**：在 Steam Playtest `v0.0.61–v0.0.62` 中，`campaign_time` 与 `dnd_opportunity` 默认标记为 `playtest_blocked = true`（理由：`PLAYTEST_BLOCKED_REASON_V061`）。

**全部 33 个模块目录（9 个核心模块 + 21 个可选目录模块 + 3 个未编目候选模块）**：

#### A. 9 个核心模块（`core = true`，始终启用，不可关闭）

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
| `room_chat` | — | 无状态聊天模块（纯宿主 UI，无状态写入） |
| `player_cursors` | — | 无状态玩家光标同步 |
| `map_fog_editor` | — | 无状态迷雾编辑工具 |
| `detached_sidebar` | — | 无状态分离式侧边栏 |

#### C. 3 个未编目候选模块（`candidate = true`，状态恒为 `uncatalogued_candidate`）

| 规范 `module_id` | 关联组件 / 别名 | 说明 |
| :--- | :--- | :--- |
| `entity_notes` | `comp_entity_note.gd` | 交互式图钉笔记，有配套 SDK；写入后宿主反序列化默认自动停放（`parked = true`） |
| `music_board` | — | 无状态候选音乐面板 |
| `module_example` | `comp_example_badge.gd`（别名 `feature_module_example`） | 无状态候选示例模块 |

### 2.2 `ModuleRegistry` 全部公开方法

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `configure(log_bus: RefCounted = null, session: RefCounted = null) -> void` | 绑定或重置日志总线与会话上下文（`set_logger` / `get_logger` / `set_session` 可单独调整）。 |
| `resolve_module_id(module_id: String) -> String` | 将别名（如 `"mode_bar"`、`"net"`、`"feature_module_example"`）解析为规范 `module_id`。 |
| `set_disabled_module_policy(policy: String) -> bool` / `get_disabled_module_policy() -> String` | 设置或读取 `"preserve"` / `"skip"` 策略（非法策略字符串返回 `false`）。 |
| `set_enabled_modules(modules: Array) -> void` | 批量声明当前启用模块（支持 `"simple_fog"` 字符串列表或 `{"id": "simple_fog", "enabled": true}` 字典列表；核心模块与未编目候选模块不受覆盖）。 |
| `set_module_enabled(module_id: String, enabled: bool) -> bool` | 单独开启或关闭某个可选模块。核心模块传 `enabled = true` 返回 `true`（`false` 返回 `false`）；未编目候选模块不可通过此方法强制启用。 |
| `set_module_blocked(module_id: String, blocked: bool, reason: String = "") -> bool` | 覆写或解除某个模块的 Playtest 阻塞标记。 |
| `is_module_blocked(module_id: String) -> bool` / `get_blocked_reason(module_id: String) -> String` | 查询模块当前是否处于 `playtest_blocked` 及其阻塞原因字符串。 |
| `is_module_enabled(module_id: String) -> bool` | 综合检查模块是否可用（同时要求未被阻塞且所有 `requires` 前置依赖均已启用）。 |
| `get_module_status(module_id: String) -> String` | 返回 `STATUS_*` 状态码之一。 |
| `get_module_entry(module_id: String) -> Dictionary` | 返回模块目录元数据字典深拷贝（含 `id`、`core`、`candidate`、`requires`、`playtest_blocked` 等；未知模块返回 `{}`）。 |
| `list_modules(include_candidates: bool = true) -> Array` | 列出所有已登记模块元数据列表（`include_candidates = false` 时仅含 30 个目录模块）。 |
| `find_module_for_component(script_path: String) -> String` | 根据组件脚本路径（如 `"res://modules/simple_fog/comp_simple_vision.gd"`）反查所属规范 `module_id`。 |
| `get_missing_dependencies(module_id: String) -> Array[String]` | 返回该模块当前尚未启用的前置依赖模块 ID 列表。 |
| `probe_feature_manager(feature_manager: Variant) -> bool` / `get_last_probe_report() -> Dictionary` | 探测宿主 `FeatureManager` 快照字典或对象（支持 `snapshot()` / `module_choices()`），自动同步其已启用与阻塞模块状态并保存最近一次探针报告。 |
| `check_and_warn(module_id: String, action: String = "") -> Dictionary` | 执行门控检查并在必要时向 `LogBus` 发送警告。返回 `{"ok": bool, "enabled": bool, "module_id": String, "status": String, "policy": String, "skipped": bool, ...}`；当策略为 `"skip"` 且模块未启用/被阻塞/为候选模块时，返回 `ok: false, skipped: true, reason: "module_disabled:<module_id>"`。 |

---

## 3. 实战参考：`mods/sdk-log-console/` 诊断工作流

仓库内置的 `mods/sdk-log-console/` 演示了在真实插件中组合使用 `LogBus`、`ModuleRegistry` 与分插件 SDK 的标准模式：

1. **配置与初始化**：在 `prepare_import` 中获取 `var logger = session.get_logger()`，按插件设置调用 `logger.set_min_level(...)` 与 `logger.attach_import_host(host, forward_reports)`，再调用 `builder.set_enabled_modules(...)` 和 `builder.set_disabled_module_policy(...)`。
2. **订阅收集实时日志**：调用 `var sub_token: int = int(logger.subscribe(func(entry: Dictionary) -> void: live_entries.append(entry)))`。
3. **跨模块审计与安全重放**：遍历待审计模块调用 `registry.check_and_warn(mid, "console_audit")` 与 `builder.get_plugin_sdk(mid).get_availability()`；对文本/JSON 中的错误行先用 `set_emit_to_engine(false)` 临时静音引擎报错后再记录，避免误触发无头脚本异常。
4. **写入诊断看板并无泄漏退出**：通过 `builder.checklist()` 与 `builder.drawing()` 把日志摘要输出到世界内，并将尾部明细存入 `builder.set_module_state("sdk_log_console", 1, ...)`；在 `finish_geometry_preview()` 失败和最终 `build_result()` 返回前均调用 `logger.unsubscribe(sub_token)`。

> **上一页**：[门面、会话与公共工具 (`utils/`)](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) · **下一页**：[WorldBuilder 与五大核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder)
