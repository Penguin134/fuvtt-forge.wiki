# 局内桌面表现与运行时 API（`fu_runtime v2.0.0`）

> 本页收录 `fu_runtime v2.0.0` 面向 **`fus.desktop-module.v1`** 与 **`fus.plugin.v2`** 的基础运行时模块参考：运行时入口 `v2.gd`、`DesktopApiHelper`（`desktop_api` 服务）、`HookHelper`（61 个内置事件与自定义命名空间事件）以及 `SlotHelper` 中的世界覆盖层（`world.overlays`）与自由节点挂载（`mount_node`）。关于 `CompBase`、三阶段持久化、`network.*` 联机与 UI 槽位，请参阅 [世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync)。

---

## 1. `FuRuntime` 运行时入口（`lib/fu_runtime/v2.gd`）

### 模块速览卡片
* **一句话用途**：局内插件统一运行时入口，负责实例化 `LogBus`、`ModuleRegistry` 与五大运行时 Helper，并透传共享标量强转与安全克隆原语。
* **模块分类**：局内运行时入口（`fu_runtime/v2.gd`，`SDK_VERSION = "2.0.0"`；无 `class_name`、无 `preload()`）。
* **前置依赖**：由 `ExtensionBase` 入口脚本通过相对路径动态加载；`build` 时自动随 6 个共享 `fu_sdk` 脚本一同注入 `<ns_root>/lib/`。

### 最小调用示例（`gdscript`）

```gdscript
var sdk_script := load(base_dir.path_join("lib/fu_runtime/v2.gd")) as Script
var runtime: RefCounted = sdk_script.new() as RefCounted
var logger: RefCounted = runtime.create_logger({"emit_to_engine": true})
var api: RefCounted = runtime.create_desktop_api_helper(context, logger)
var hooks: RefCounted = runtime.create_hook_helper(context, logger)
var slots: RefCounted = runtime.create_slot_helper(context, logger)
var clean_label: String = runtime.sanitize_line_text(raw_title)
```

### 常量与工具枚举表

| 常量 / 工具名 | 值或可传入参数 | 说明 |
| :--- | :--- | :--- |
| `SDK_VERSION` | `"2.0.0"` | 运行时 SDK 版本号 |
| `RUNTIME_SCHEMA_DESKTOP` | `"fus.desktop-module.v1"` | 纯本机桌面模块协议标识 |
| `RUNTIME_SCHEMA_WORLD` | `"fus.plugin.v2"` | 联机世界模块协议标识 |
| `get_util_script(util_name)` | `"dag_cloner"` \| `"bounded_cloner"` \| `"value_utils"` \| `"validation_utils"` | 返回对应共享 `fu_sdk/utils/*.gd` `Script` 句柄 |

### 公开方法签名表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `create_logger(options: Dictionary = {}) -> RefCounted` | 创建共享 `LogBus` 实例并缓存；支持 `max_entries`、`min_level`、`emit_to_engine`、`host`、`forward_reports` |
| `get_logger() -> RefCounted` / `set_logger(logger: RefCounted) -> void` | 获取或替换当前运行时入口绑定的 `LogBus` |
| `create_module_registry(log_bus: RefCounted = null) -> RefCounted` / `get_module_registry() -> RefCounted` | 创建或获取共享 `ModuleRegistry` 实例 |
| `create_desktop_api_helper(context_or_api: Variant = null, log_bus: RefCounted = null) -> RefCounted` | 创建 `DesktopApiHelper`（自动绑定 `context` 或 `DesktopApiService`） |
| `create_hook_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted` | 创建 `HookHelper` |
| `create_slot_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted` | 创建 `SlotHelper` |
| `create_comp_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted` | 创建 `CompHelper` |
| `create_network_helper(module_id: String = "", local_only: bool = false, context: Variant = null, log_bus: RefCounted = null) -> RefCounted` | 创建 `NetworkHelper` |
| `coerce_bool(value, fallback = false, strip_bom = true) -> bool` / `coerce_int(value, fallback = 0, strict_int64 = true) -> int` / `coerce_float(value, fallback = 0.0, require_finite = true) -> float` / `coerce_string(value, fallback = "") -> String` / `as_str(value, fallback = "") -> String` | 透传 `fu_sdk/utils/value_utils.gd` 安全标量强转 |
| `coerce_color_value(raw, fallback = Color.BLACK) -> Dictionary` | 解析并钳位 RGBA 颜色（`{"ok": bool, "color": Color}`） |
| `is_valid_uid(uid: String) -> bool` / `is_valid_hex64(val: String, allow_uppercase = false) -> bool` / `component_id_from_script(script_path: String) -> String` / `sanitize_line_text(text: String) -> String` | 透传 `fu_sdk/utils/validation_utils.gd` 校验与文本清理 |
| `safe_clone_dict(raw: Dictionary, max_bytes = 16 MiB, max_depth = 32) -> Dictionary` / `has_cycle(value: Variant, depth = 0) -> bool` | 透传 `dag_cloner.gd` / `bounded_cloner.gd` 安全深拷贝与环检测 |

---

## 2. `DesktopApiHelper` — `desktop_api` 宿主服务封装（`desktop_api_helper.gd`）

### 模块速览卡片
* **一句话用途**：安全消费宿主 `"desktop_api"` 服务（全部 26 个公开方法），提供身份权限、场景楼层、世界网格坐标、相机与模式、实体生命查询与 GM 专有模块存档读取。
* **模块分类**：局内基础读写服务（`fus.desktop-module.v1` 与 `fus.plugin.v2` 均可用）。
* **前置依赖**：需绑定活跃 `ExtensionContext`（或直接传入 `DesktopApiService` 对象），退出 `_on_unregister()` 时请调用 `unbind()`。

### 最小调用示例（`gdscript`）

```gdscript
var api: RefCounted = runtime.create_desktop_api_helper(context, logger)
if bool(api.is_available()):
	var cell_px: float = api.world_units_per_cell() # 默认世界单位 64.0
	var tokens: Array = api.selected_entities()
	if not tokens.is_empty():
		var vitals: Dictionary = api.read_entity_vitals(tokens[0])
		if bool(vitals.get("ok", false)) and not api.is_vitals_masked(vitals):
			var hp_cur: int = int(vitals.get("hp_cur", 0))
			var hp_max: int = int(vitals.get("hp_max", 0))
			logger.info("my_mod", "生命读取成功", {"hp_cur": hp_cur, "hp_max": hp_max, "cell_px": cell_px})
	if api.is_gm():
		var saved: Dictionary = api.read_saved_module_entry("my_mod")
```

### 返回数据结构 Schema 表

**1. `read_entity_vitals(entity_or_id)` 返回字典字段**（桥接 `dnd_entity_stats_bridge` 与 `stat_bubble`）：

| 字段名 | GDScript 类型 | 出现条件与值说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 实体存在且查询成功为 `true`；否则为 `false` |
| `masked` | `bool` | **关键权限字段**：非 GM 对无操控权或隐藏生命的单位查询时返回 `true`（`Helper` 会在 `ok == true` 且缺省该键时自动补 `false`）。**必须用 `api.is_vitals_masked(vitals)` 检查** |
| `entity_id` / `name` / `source_kind` | `String` | `ok == true` 时返回（`source_kind` 为 `"monster"` \| `"pc"` \| `"stat_bubble"`） |
| `hp_cur` / `hp_max` / `shield` / `ac` | `int` | 仅当 `ok == true` 且 `masked == false` 时包含（分别对应当前 HP、最大 HP、临时护盾、护甲值） |
| `hp_locked` | `bool` | 是否对非操控玩家隐藏/锁定生命（`"monster"` / `"pc"` 另附 `has_ac`、`can_edit`，以及 `"pc"` 的 `card_id`、`"monster"` 的 `statblock_locked`） |
| `reason` | `String` | 仅当 `ok == false` 时说明失败原因（如 `"desktop_api_unavailable"`、`"entity_unavailable"`、`"invalid_vitals_response"`、`"no_vitals_provider"`） |

**2. `joined_players()` 元素字典字段**（经 `safe_clone_dict` 隔离返回）：

| 字段名 | GDScript 类型 | 说明 |
| :--- | :--- | :--- |
| `peer` | `int` | 原始网络连接 peer ID（房主通常为 `1`） |
| `peer_id` | `int` | 当前网络连接 peer ID（与 `peer` 对齐，房主通常为 `1`） |
| `player_id` | `String` | 房主准入表签发的稳定玩家身份 ID |
| `name` | `String` | 玩家显示昵称 |

### 公开方法签名表（共 26 项接口封装）

| 分组 | 方法签名 | 默认兜底 / 权限与行为说明 |
| :--- | :--- | :--- |
| **绑定管理** | `bind(context_or_api: Variant) -> bool` / `unbind() -> void` / `get_api() -> Object` / `is_available() -> bool` | 绑定或释放 `desktop_api` 服务引用 |
| **身份与权限** | `get_desktop() -> Node` | 获取当前 `DesktopScreen` 节点（用于 `mount_node` 等） |
| **身份与权限** | `is_gm() -> bool` / `network_role() -> String` / `local_peer_id() -> int` / `local_player_id() -> String` | 查询主持人身份、网络角色（默认 `"solo"`）、peer ID（默认 `1`）与稳定玩家 ID |
| **身份与权限** | `joined_players() -> Array[Dictionary]` / `can_command_entity(entity_or_id: Variant, peer: int = 0) -> bool` | 返回已加入玩家列表深拷贝；判断指定 peer 是否具备实体操控权限 |
| **场景与网格** | `active_scene_uid() -> String` / `active_scene_name() -> String` / `active_floor_uid() -> String` / `active_floor_id() -> int` | 查询当前活动场景与楼层标识（楼层 ID 未就绪返回 `-1`） |
| **场景与网格** | `world_units_per_cell() -> float` | 获取当前世界每格单位数（若 `< 8.0` 或非有限则自动回退 `DEFAULT_CELL_SIZE = 64.0`） |
| **坐标与相机** | `screen_to_world(screen_pos: Vector2) -> Vector2` / `world_to_screen(world_pos: Vector2) -> Vector2` | **屏幕坐标**与**世界坐标**互转（不可用时回退原坐标） |
| **坐标与相机** | `camera_position() -> Vector2` / `camera_zoom() -> Vector2` / `focus_camera(world_pos: Vector2) -> bool` / `focus_entity(entity_id: String) -> bool` | 读写桌面相机位置/缩放；`focus_camera` 会拒绝非有限 `Vector2` |
| **编辑模式** | `current_mode() -> String` / `set_mode(mode_id: String) -> bool` | 查询或切换当前桌面模式 |
| **实体与生命** | `find_entity(entity_id: String) -> Object` / `get_entities(active_floor_only: bool = true) -> Array` / `selected_entities() -> Array` | 按 ID 查实体、列举当前楼层或全图实体、获取选中实体 |
| **实体与生命** | `read_entity_vitals(entity_or_id: Variant) -> Dictionary` / `static is_vitals_masked(vitals: Dictionary) -> bool` | 读取实体生命信息；未授权非 GM 返回 `masked: true` 脱敏结果 |
| **骰点与存档** | `request_roll(expression: String, label: String = "") -> Dictionary` | 向宿主骰子模块提交表达式投骰请求 |
| **骰点与存档** | `read_saved_module_entry(module_id: String) -> Dictionary` | **仅 GM 可用**：读取 `world.modules.entries[module_id]` 克隆副本；非 GM 调用直接返回 `{}` |

---

## 3. `HookHelper` — `HookBus` 61 个内置事件与自定义命名空间事件（`hook_helper.gd`）

### 模块速览卡片
* **一句话用途**：安全订阅宿主 61 个内置生命周期与战局事件，或注册/派发合法命名的外部扩展自定义事件。
* **模块分类**：局内事件总线封装（`fus.desktop-module.v1` 与 `fus.plugin.v2` 均可用）。
* **约束**：内置钩子回调的参数个数必须严格等于 `BUILTIN_HOOKS[id].arity`；自定义钩子固定 **arity = 1 `Dictionary`** 且长度 `<= 128`。

### 最小调用示例（`gdscript`）

```gdscript
var hooks: RefCounted = runtime.create_hook_helper(context, logger)
hooks.subscribe(&"combat.started", Callable(self, &"_on_combat_started"))
var custom_hook: StringName = hooks.build_custom_hook_id("mod", "my_mod", "spell_cast")
if custom_hook != &"":
	hooks.subscribe(custom_hook, Callable(self, &"_on_spell_cast"))
	var emit_res: Dictionary = hooks.emit_custom(custom_hook, {"spell": "Fireball", "level": 3})
	if not bool(emit_res.get("ok", false)):
		logger.warn("my_mod", "自定义事件派发被拒", emit_res)
```

### 常量、自定义钩子规范与 61 个内置 `HookIds` 总表

* **核心常量**：`MAX_HOOK_ID_LENGTH = 128`、`MAX_BUILTIN_ARITY = 6`。
* **自定义命名空间钩子正则**：`^(ext|mod)\.[a-z0-9_]+(\.[a-z0-9_]+)+$`（如 `mod.crit_banner.burst` 或 `ext.aura.pulse`），固定 `arity = 1`，载荷必须为无循环引用的 `Dictionary`；在宿主 `configuration_is_publishing` 期间派发会被拒绝。
* **4 个可取消内置钩子（`cancellable = true`）**：`mode.pre_change`（arity 2）、`input.mouse_button`（arity 1）、`input.mouse_motion`（arity 1）、`input.key`（arity 1）。

| 领域分类 | 内置 `hook_id` 及参数个数 (`arity`) |
| :--- | :--- |
| **实体与组件 (12)** | `entity.spawned`(1), `entity.removed`(1), `entity.trashed`(1), `entity.restored`(1), `entity.property_changed`(4), `entity.moved`(3), `entity.motion_committed`(1), `entity.selected`(1), `entity.deselected`(1), `comp.added`(2), `comp.removed`(2), `comp.state_changed`(2) |
| **模式、选择与视口 (4)** | `mode.pre_change`(2, **可取消**), `mode.changed`(2), `selection.changed`(1), `viewpoint.changed`(1) |
| **输入与帧循环 (5)** | `input.mouse_button`(1, **可取消**), `input.mouse_motion`(1, **可取消**), `input.key`(1, **可取消**), `frame.process`(1), `frame.physics`(1) |
| **房间与存档 (8)** | `room.player_joined`(2), `room.player_left`(1), `room.player_connection_info_changed`(2), `room.permission_changed`(3), `save.pre_capture`(1), `save.post_capture`(1), `save.pre_restore`(1), `save.post_restore`(1) |
| **调色板、地形机关与场景/楼层 (13)** | `palette.armed`(2), `palette.placed`(1), `area.enter`(1), `area.exit`(1), `area.stay_tick`(1), `door.toggled`(1), `portal.teleported`(1), `trap.triggered`(1), `transform.changed`(1), `floor.changed`(1), `module.toggled`(1), `scene.switched`(1), `scene.created`(1) |
| **战斗、休息、生命与骰点 (11)** | `combat.started`(1), `combat.ended`(1), `combat.round_start`(1), `combat.round_end`(1), `combat.turn_start`(2), `combat.turn_end`(2), `rest.short`(1), `rest.long`(1), `vitals.changed`(1), `vitals.downed`(1), `dice.rolled`(1) |
| **绘图、相机、UI 与规则/盒子扩展 (8)** | `camera.navigated`(1), `drawing.stroke_committed`(1), `ui.panel_opened`(1), `entity_box.acted`(1), `chat.message_received`(1), `avg.stage_changed`(1), `avg.dialogue_shown`(1), `checklist.completed`(1) |

### 公开方法签名表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `bind(context: Variant) -> bool` / `unbind() -> void` | 绑定上下文或在注销时调用 `revert_tracked()` 清理全部订阅 |
| `static is_builtin_hook(hook_id: StringName) -> bool` / `static is_custom_namespaced(hook_id: StringName) -> bool` / `static is_registered_hook(hook_id: StringName) -> bool` | 校验钩子是否为 61 个内置事件或合法 `ext.*`/`mod.*` 自定义事件 |
| `static expected_arity(hook_id: StringName) -> int` / `static is_cancellable(hook_id: StringName) -> bool` | 返回期望参数个数（自定义固定 `1`，未知 `-1`）及是否允许取消 |
| `build_custom_hook_id(prefix: String, plugin_id: String, event_name: String) -> StringName` | 构造合法的 `StringName` 自定义钩子 ID（`prefix` 须为 `"ext"` 或 `"mod"`） |
| `subscribe(hook_id: StringName, callback: Callable, priority: int = 0) -> Variant` | 校验 `callback.get_argument_count() == want_arity` 后向 `HookBus` 注册并追踪句柄 |
| `emit(hook_id: StringName, arguments: Array = []) -> Dictionary` / `emit_custom(hook_id: StringName, payload: Dictionary = {}) -> Dictionary` | 校验参数与无环载荷后派发事件，返回 `{"ok": true, "emitted": bool}` 或 `{"ok": false, "reason": ...}` |
| `revert_tracked() -> void` | 立即撤销由本 `HookHelper` 注册的所有订阅回调 |

---

## 4. `SlotHelper` — `world.overlays` 与 `mount_node`（`slot_helper.gd`）

### 模块速览卡片
* **一句话用途**：向世界画布层注册 `world.overlays` 绘制节点，或通过 `ExtensionContext.mount_node` 安全挂载随模块卸载自动销毁的 HUD 节点。
* **模块分类**：空间渲染与节点挂载（`fus.desktop-module.v1` 与 `fus.plugin.v2` 均可用；UI 交互槽位见下一页）。
* **前置与反引约束**：`world.overlays` 节点须实现 `bind_provider(provider) -> bool`（返回 `true`）并在内部用 `WeakRef` 持有提供方、实现 `deactivate()`；`mount_node` 传入的 `child` 必须尚未拥有父节点。

### 最小调用示例（`gdscript`）

```gdscript
var slots: RefCounted = runtime.create_slot_helper(context, logger)
# 1. 注册位于棋子上方的世界覆盖层（priority 按升序绘制）
var ov_res: Dictionary = slots.register_world_overlay("mod.my_mod.fx", "above_entities", {
	"priority": 50,
	"factory": Callable(self, &"_create_overlay_canvas"),
})
if not bool(ov_res.get("ok", false)):
	logger.warn("my_mod", "覆盖层注册失败", ov_res)

# 2. 在桌面挂载临时 HUD 层（模块注销时由宿主自动 deactivate + queue_free）
var banner := CanvasLayer.new()
var mount_res: Dictionary = slots.mount_node(desktop_node, banner)
if not bool(mount_res.get("ok", false)):
	banner.free()
```

### `world.overlays` 规格 Schema 表

| 字段名 | 类型 | 必填 / 默认值 | 约束与宿主行为说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | **必填** | 唯一覆盖层槽位 ID（非空） |
| `band` | `String` | `"below_entities"` | 绘制层级，**仅允许 `"below_entities"` \| `"above_entities"` \| `"above_fog"`** |
| `priority` | `int` | `0` | **按升序绘制**（数值越大越晚绘制，显示在更上层） |
| `scene` / `factory` / `node` | `PackedScene` / `Callable` / `CanvasItem` | 三选一（互斥优先级） | 宿主实例化后调用 `node.bind_provider(provider) -> true`，卸载时调用 `node.deactivate()`；直接传 `node` 时必须未进树（`get_parent() == null`） |

### 公开方法签名表（覆盖层与节点挂载部分）

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_world_overlay_spec(id: String, band: String = "below_entities", options: Dictionary = {}) -> Dictionary` | 校验 `band` 与 `scene`/`factory`/`node` 并构造规格字典（`{"ok": true, "spec": ...}`） |
| `register_world_overlay(id: String, band: String = "below_entities", options: Dictionary = {}) -> Dictionary` | 校验并向 `context.register_slot_item(&"world.overlays", spec)` 注册，返回 `{"ok": true, "token": ...}` |
| `mount_node(parent: Node, child: Node, index: int = -1) -> Dictionary` | 校验 `parent` 有效且 `child` 无父节点后调用 `context.mount_node(...)`；返回 `{"ok": true, "token": tok_obj}` 或 `{"ok": false, "reason": ...}` |

> **上一页**：[清单规范与生命周期](Manifest-and-Lifecycle) · **下一页**：[世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync)
