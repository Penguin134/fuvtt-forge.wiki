# UI 槽位与覆盖层（`SlotHelper`）

> 适用版本：`Fu vtt v0.0.66` / `fu_runtime v2.0.0` · 获取方式：`runtime.create_slot_helper(context, logger)`

本文说明局内模块（`fus.desktop-module.v1` 与 `fus.plugin.v2`）的 9 个 UI 扩展接口；局外导入插件（`fus.session-plugin.v1`）不运行在桌面场景中，不提供这些槽位。`SlotHelper` 的 `register_*` 与 `mount_node` 成功返回 `{"ok": true, "token": ExtToken}`，失败返回 `{"ok": false, "reason": String}`。

* **槽位 ID**：`world.overlays`、`ui.desktop_panels`、`ui.module_settings`、`ui.mode_bar`、`ui.entity_actions`、`ui.canvas_actions`、`ui.entity_properties`
* **数值与枚举常量**：`OVERLAY_BANDS = ["below_entities", "above_entities", "above_fog"]`、`ACTION_SURFACES = ["action_bar", "context_wheel"]`、`MAX_ACTION_LABEL_LENGTH = 80`、`MAX_WHEEL_INDEX = 31`、`MAX_CANVAS_WHEEL_SLOT = 7`、`MAX_ENTITY_ACTION_ITEMS = 256`

---

### `register_world_overlay(id: String, band: String = "below_entities", options: Dictionary = {}) -> Dictionary`

在世界画布指定层级挂载随相机缩放平移的 `CanvasItem`（常用 `Node2D`）覆盖层，坐标采用 **`world` 世界画布像素坐标**。`band` 支持 `below_entities`（`z=-10`，受迷雾遮挡）、`above_entities`（`z=20`）与 `above_fog`（`CanvasLayer` 层级 `22`）。`options` 支持 `priority: int = 0`（升序）与 `scene: PackedScene` / `factory: Callable` / `node: CanvasItem`（未挂载节点）三选一；若节点实现了 `bind_provider(provider) -> bool` 与 `deactivate()`，宿主会自动调用。

```gdscript
var res: Dictionary = _slot_helper.call(&"register_world_overlay", "mod.demo.aura", "above_entities", {
	"priority": 20, "factory": Callable(self, &"_create_overlay_node"),
})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "overlay register failed", res)
```

![register_world_overlay 效果](ui-world-overlay.png)

---

### `register_desktop_panel(id: String, label: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`

向桌面右侧 `ModuleDrawer` 注册选项卡按钮与面板页。`scene` 根节点须继承 `Control` 并实现 `bind_provider(provider) -> bool`（返回 `true`）与 `deactivate()`（`activate()` 可选）。`options` 支持 `priority: int = 0`（降序）、`dm_only: bool = false` 与 `tab_scene: PackedScene`（根节点须为 `BaseButton`）。当玩家启用内置“分离侧栏”模块时，已注册面板会随宿主侧栏窗口一并分离显示。

```gdscript
var panel_scene := preload("res://mods/demo/desktop_panel.tscn")
var res: Dictionary = _slot_helper.call(&"register_desktop_panel", "mod.demo.panel", "战术笔记", panel_scene, self, {
	"priority": 20, "dm_only": false,
})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "desktop panel failed", res)
```

![register_desktop_panel 效果](ui-desktop-panel.png)

---

### `register_module_settings(id: String, label: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`

向“设置 -> 模块设置”对话框注册本模块配置页（`label` 为空时回退为 `id`）。`scene` 根节点须继承 `Control` 并实现 `bind_provider(provider) -> bool`（返回 `true`），可选实现 `refresh()` 与 `deactivate()`。`options` 支持 `priority: int = 0`（降序）与 `dm_only: bool = false`；当前宿主允许非 GM 玩家只读查看已启用模块的设置页，编辑控件请根据权限自行禁用。

```gdscript
var settings_scene := preload("res://mods/demo/settings_page.tscn")
var res: Dictionary = _slot_helper.call(&"register_module_settings", "mod.demo.settings", "示例模块设置", settings_scene, self, {
	"priority": 10, "dm_only": false,
})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "module settings failed", res)
```

![register_module_settings 效果](ui-module-settings.png)

---

### `register_mode_bar(id: String, label: String, on_enter: Callable, on_exit: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`

向左上角 `ModeBar`（主题包下呈 `CornerCompass` 扇区）注册自定义交互模式。`id` 必须包含 `.` 且不可与 `"select"`、`"edit"`、`"build"` 重名；回调签名为 `predicate(desktop: Node) -> bool`、`on_enter(desktop: Node) -> bool`（必须显式 `return true`，可用 `SlotHelper.safe_mode_enter_result(accepted)` 规范判定）及 `on_exit(desktop: Node) -> void`。

| `options` 字段 | 类型与默认值 | 取值与行为说明 |
| :--- | :--- | :--- |
| `tooltip` / `priority` | `String = ""` / `int = 0` | 悬停提示文案；`priority` 按降序排列 |
| `dm_only` / `player_visible` | `bool = false` / `false` | 非 GM 玩家仅在 `dm_only=false`、`player_visible=true` 且 `desktop.can_inspect_world()` 时可见 |
| `entity_editing` / `show_layer_details` | `bool = false` / `false` | 启用实体编辑能力；显示图层详情开关 |
| `active_module_layer` | `String = ""` | 进入模式时激活的模块结构图层名称 |
| `selection_filter` / `pick_boundary` | `Callable` | 自定义选区过滤 `fn(entity) -> bool` 与拾取边界回调 |

```gdscript
var res: Dictionary = _slot_helper.call(&"register_mode_bar", "mod.demo.measure", "测距",
	func(_d: Node) -> bool: return true,
	func(_d: Node) -> void: pass,
	func(_d: Node) -> bool: return true,
	{"tooltip": "战术测距模式", "priority": 20, "player_visible": true})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "mode bar failed", res)
```

![register_mode_bar 效果](ui-mode-bar.png)

---

### `register_entity_action(id: String, label: String, execute: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`

向选中棋子底部的 `EntityActionBar` 与右键轮盘 `ContextWheel` 注册实体动作（总上限 `256` 项）。`id` 必须包含 `.`，`label` 长度 `1–80`；回调签名为 `predicate(desktop: Node, targets: Array[BoardToken]) -> bool` 与 `execute(desktop: Node, targets: Array[BoardToken]) -> bool`。

| `options` 字段 | 类型与默认值 | 取值与行为说明 |
| :--- | :--- | :--- |
| `dm_only` / `priority` | `bool = true` / `int = 0` | 默认仅 GM 可见；非 GM 玩家使用需显式设为 `false` |
| `surfaces` | `["action_bar", "context_wheel"]` | 动作展示面数组（至少 1 项） |
| `wheel_ring` / `wheel_slot` | `int = 2` / `int = 0` | 轮盘环与槽位索引，有效范围 `0–31` |
| `danger` / `present_during_drag` | `bool = false` / `false` | 危险样式提示；拖拽过程中是否显示 |
| `shortcut_key` | `int`（`KEY_SPACE..KEY_Z`） | 可选快捷键枚举键值 |
| `presentation` / `target_matches` | `Callable` | 动态外观 `{label, enabled, reason}` 与单目标匹配回调 |

```gdscript
var res: Dictionary = _slot_helper.call(&"register_entity_action", "mod.demo.mark", "标记目标",
	func(_d: Node, _t: Array[BoardToken]) -> bool: return true,
	func(_d: Node, t: Array[BoardToken]) -> bool: return not t.is_empty(),
	{"dm_only": false, "surfaces": ["action_bar", "context_wheel"], "wheel_ring": 2, "wheel_slot": 0})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "entity action failed", res)
```

![register_entity_action 效果](ui-entity-action.png)

---

### `register_canvas_action(id: String, label: String, execute: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`

在画布空白处**按住右键**弹出的径向轮盘注册全局动作（短按普通菜单不展示画布动作，总上限 `128` 项，仅 GM 可见）。`id` 必须包含 `.`，回调签名为 `predicate(desktop: Node, context: Dictionary) -> bool` 与 `execute(desktop: Node, context: Dictionary) -> bool`。`options` 支持 `tooltip: String`、`priority: int = 0`（宿主按注册顺序排列）、`wheel_ring: int = 1`（`1` 或 `2`）与 `wheel_slot: int = 0`（`0–7`）。注意：`desktop_context_wheel.gd` 在右键选中棋子时仍会评估 `canvas.actions`；若动作仅面向画布空白处按住右键显示，请在 `predicate(desktop, context)` 中判断 `(context.get("ids", []) as Array).is_empty()`。

```gdscript
var res: Dictionary = _slot_helper.call(&"register_canvas_action", "mod.demo.ping", "战术信号",
	func(_d: Node, _ctx: Dictionary) -> bool: return true,
	func(_d: Node, _ctx: Dictionary) -> bool: return true,
	{"tooltip": "在画布空白处创建信号", "wheel_ring": 1, "wheel_slot": 0})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "canvas action failed", res)
```

![register_canvas_action 效果](ui-canvas-action.png)

---

### `register_entity_properties(id: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`

向右侧 `EntityDrawer -> 属性` 快捷面板注册扩展属性块（仅 GM 在选中至少 1 个棋子时显示）。`scene` 根节点**必须继承 `EntityComponentPage`**（`extends EntityComponentPage`），并实现 `bind_provider(provider) -> bool`（返回 `true`）、`bind_entities(entities: Array[BoardToken])` 与 `refresh()`；卸载时宿主直接调用 `cancel_edit()` 与 `queue_free()`（不调用 `deactivate()`）。`options` 支持 `label: String = id` 与 `priority: int = 0`（按注册顺序显示）；其中 `SlotHelper` 虽接收 `options.label`，但 `%QuickProperties`（`tab_container == null`）会直接渲染 `EntityComponentPage` 场景而不显示 `options.label`，因此区块标题应直接放在属性页场景内部。

```gdscript
# 属性页脚本须 extends EntityComponentPage 并实现 bind_provider / bind_entities / refresh
var prop_scene := preload("res://mods/demo/entity_prop_page.tscn")
var res: Dictionary = _slot_helper.call(&"register_entity_properties", "mod.demo.props", prop_scene, self, {
	"label": "战术摘要",
})
if not bool(res.get("ok", false)):
	_logger.call(&"warn", "demo", "entity properties failed", res)
```

![register_entity_properties 效果](ui-entity-properties.png)

---

### `mount_node(parent: Node, child: Node, index: int = -1) -> Dictionary`

通过 `ExtensionContext.mount_node` 将未挂载节点 `child`（`get_parent() == null`）挂载到 `desktop` 或其任意后代节点下，可选指定子节点插入索引 `index`。模块停用时宿主会自动调用 `child.deactivate()`（若存在）与 `queue_free()`；该方式不会自动将节点加入 `WorldInputArea.blocked_regions`。

```gdscript
var desktop: Node = _api_helper.call(&"get_desktop") as Node
var hud := CanvasLayer.new() # 添加横幅 PanelContainer 后挂载
var res: Dictionary = _slot_helper.call(&"mount_node", desktop, hud)
if not bool(res.get("ok", false)) and is_instance_valid(hud):
	hud.free()
```

![mount_node 效果](ui-mount-node.png)

---

### `context.get_screen_host().mount_floating_panel(panel: Control) -> bool`

将可拖动 `Control` 悬浮窗挂载至 `FloatingLayer/Panels`（层级 `32`），由 `WorldInputArea` 自动纳入 `blocked_regions` 拦截面板区域内的画布缩放与快捷键。注意：可选模块（`core: false`）在 `_on_register` 阶段尚处于暂存发布态，`context.get_screen_host()` 会返回 `null`，需通过 `_defer_registered(&"_on_deferred_mount")` 延后挂载；建议在 `_on_deferred_mount()` 内实例化 `_panel`（或同时在 `_on_unregister()` 中释放 `_panel`），避免模块在 `_on_deferred_mount` 执行前提前中止时发生 `_panel` 泄漏；且该调用返回 `bool` 而非 `ExtToken`，需配对 `context.add_revert(...)` 在卸载时移除并释放节点（或参阅 [挂载自定义 UI 槽位与覆盖层](Guide-Custom-UI-Slots)）。

```gdscript
func _on_register(_context: ExtensionContext) -> void:
	call(&"_defer_registered", &"_on_deferred_mount")

func _on_deferred_mount() -> void:
	var host: Node = ctx.get_screen_host()
	if not is_instance_valid(host):
		return
	_panel = PanelContainer.new() # 在延后挂载时实例化，避免提前中止泄漏
	if host.call(&"mount_floating_panel", _panel):
		ctx.add_revert(Callable(self, &"_teardown_panel"), "demo:floating_panel")
	elif is_instance_valid(_panel):
		_panel.free()
		_panel = null
```

![mount_floating_panel 效果](ui-floating-panel.png)

---

### `SlotHelper.validate_panel_node(node: Variant, require_deactivate: bool = true) -> Dictionary`

静态校验 `node` 是否为有效 `Control` 并完整实现了 `bind_provider` 及可选的 `deactivate` 方法，返回 `{"ok": true}` 或 `{"ok": false, "reason": String}`。
