# 结构化日志（`LogBus`）与模块注册门控

> 适用版本：`fu_sdk v1.3.0` & `fu_runtime v2.0.0`（局外与局内共用同一实现）

`LogBus` 提供固定容量的分级环形日志缓冲与防淹没宿主警告转发；`ModuleRegistry` 维护 Fu vtt 全部 33 个官方原生模块目录、启用状态、Playtest 阻塞标志与未启用策略（`"preserve"` / `"skip"`）。

## 1. `LogBus`（`logging/log_bus.gd`）

* **级别常量**：`LEVEL_DEBUG = 10`、`LEVEL_INFO = 20`、`LEVEL_WARNING = 30`、`LEVEL_ERROR = 40`
* **安全上限**：`DEFAULT_MAX_ENTRIES = 512`、`HOST_MAX_WARNINGS = 100`、`HOST_MAX_NOTES_CHARS = 7000`、`MAX_CONTEXT_DEPTH = 32`、`MAX_CLONE_BYTES = 4 MiB`

每条日志条目包含以下 7 项字段：`seq`（`int`）、`level`（`int`）、`level_name`（`String`）、`source`（`String`）、`message`（`String`）、`context`（`Dictionary`）、`timestamp_msec`（`int`）。

### `configure(max_entries = 512, min_level = LEVEL_DEBUG, emit_to_engine = true) -> void`
配置环形缓冲容量、最低记录级别及是否同步输出到引擎控制台（局内悬浮终端建议将 `emit_to_engine` 设为 `false`）。

### `debug` / `info` / `warn` / `error(source, message, context = {}) -> Dictionary`
按级别记录日志；同时提供通用入口 `log(level, source, message, context = {})` 与 `log_entry(...)`。

### `subscribe(callback: Callable) -> int` / `unsubscribe(token: int) -> bool`
订阅实时日志回调（返回令牌），**退出前请务必调用 `unsubscribe(token)`**。

### `get_entries(min_level = 0, since_seq = 0, limit = 0) -> Array` / `get_warnings(since_seq = 0) -> Array` / `clear() -> void`
查询或清空环形缓冲区；另有 `size()`、`get_last_seq()`、`attach_import_host(host, forward_reports)`、`detach_import_host()` 与 `forward_host_warning(source, message)`。

## 2. `ModuleRegistry`（`plugins/module_registry.gd`）

* **策略常量**：`POLICY_PRESERVE = "preserve"`（默认：禁用时依然写入世界状态并强制组件 `parked = true`）、`POLICY_SKIP = "skip"`（禁用时跳过写入并返回 `{"ok": false, "skipped": true, ...}`）
* **状态枚举**：`core`、`enabled`、`disabled`、`playtest_blocked`、`uncatalogued_candidate`、`unknown`

### `set_enabled_modules(modules: Array)` / `set_module_enabled(module_id: String, enabled: bool) -> bool`
声明当前世界启用的可选模块；内部会自动调用 `resolve_module_id(module_id)` 解析别名（如 `"net" -> "feature_networking"`、`"mode_bar" -> "feature_edit_mode"`）。

### `set_disabled_module_policy(policy: String) -> bool` / `is_module_enabled(module_id) -> bool` / `get_module_status(module_id) -> String`
切换未启用策略或查询模块状态；另有 `get_module_entry(id)`、`list_modules(include_candidates = true)`、`find_module_for_component(script_path)`、`get_missing_dependencies(id)`、`probe_feature_manager(fm)` 与 `check_and_warn(id, action)`。

### 官方目录全景（共 33 项，含 23 个带数据构建 `.gd` 的分插件 + 10 个纯运行时模块）

| 分类 | 数量 | 模块 ID 一览 |
| :--- | :--- | :--- |
| 核心（`core = true`，默认启用） | 9 | `feature_networking`, `feature_component_sync`, `feature_edit_mode`, `feature_floor_system`, `feature_layer_stack`, `feature_obstacle_authoring`, `feature_debug_hooks`, `feature_component_library`, `feature_entity_library` |
| 可选视觉与交互（`optional`） | 12 | `scene_box`, `portal`, `grid_alignment`, `simple_fog`, `image_flip`, `drag_movement`, `drawing`, `areas`, `room_chat`*, `player_cursors`*, `map_fog_editor`*, `detached_sidebar`* |
| 可选玩法与规则（`optional`） | 7 | `checklist`, `resource_pool`, `character_roster`, `backpack`, `follow`, `candidate_initiative`, `dice` |
| Playtest 阻塞（`playtest_blocked = true`） | 2 | `campaign_time`, `dnd_opportunity`（在 `"preserve"` 下保留写入但暂不启用） |
| 候选模块（`candidate = true`） | 3 | `entity_notes`, `music_board`*, `module_example`* |

注：标 `*` 项为 `stateless = true, runtime_only = true` 纯运行时模块，在 `fu_sdk/plugins/` 中无对应静态数据写入脚本。
