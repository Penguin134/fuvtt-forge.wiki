# UI 槽位与覆盖层（`SlotHelper`）

> 适用版本：`fu_runtime v2.0.0` · 获取方式：`runtime.create_slot_helper(context, logger)`

`SlotHelper` 统一管理 7 类宿主槽位注册、标准规格构造与节点自由挂载（`mount_node`），所有 `register_*` 方法成功时均返回 `{"ok": true, "token": ExtToken}`（`"spec"` 仅由 `make_*_spec` 返回），失败返回 `{"ok": false, "reason": String}`（若宿主已返回失效令牌则附带 `"token": ExtToken`）。

## 1. 槽位与限制常量

* **槽位 ID**：`world.overlays`、`ui.desktop_panels`、`ui.module_settings`、`ui.mode_bar`、`ui.entity_actions`、`ui.canvas_actions`、`ui.entity_properties`
* **覆盖层层级（`OVERLAY_BANDS`）**：`["below_entities", "above_entities", "above_fog"]`
* **动作展示面（`ACTION_SURFACES`）**：`["action_bar", "context_wheel"]`
* **数值上限**：`MAX_ACTION_LABEL_LENGTH = 80`、`MAX_WHEEL_INDEX = 31`、`MAX_CANVAS_WHEEL_SLOT = 7`、`MAX_ENTITY_ACTION_ITEMS = 256`

## 2. 注册方法与规格字段

### `register_world_overlay(id: String, band: String = "below_entities", options: Dictionary = {}) -> Dictionary`
在世界画布指定层级挂载随镜头缩放平移的 `Node2D` 覆盖层（对应构造 `make_world_overlay_spec`）。

| `options` 字段 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `priority` | `int = 0` | 同层绘制排序优先级 |
| `scene` / `factory` / `node` | 三选一 | `PackedScene`、返回 `Node2D` 的 `Callable` 或直接传入 `Node2D` 实例 |

### `register_desktop_panel(id: String, label: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`
在桌面右侧栏注册面板标签页（对应构造 `make_desktop_panel_spec`）。面板场景须实现 `bind_provider(provider) -> bool`、`activate()` 与 `deactivate()`。`options` 支持 `priority: int = 0`、`dm_only: bool = false`、`tab_scene: PackedScene`。

### `register_module_settings(id: String, label: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`
在模块设置弹窗注册本模块设置页（对应构造 `make_module_settings_spec`）。场景根节点须继承 `Control` 并实现 `bind_provider(provider) -> bool`、`refresh()` 与 `deactivate()`；宿主允许非 GM 玩家只读查看，页内编辑控件需依据写权限控制。`options` 支持 `priority: int = 0`、`dm_only: bool = false`。

### `register_mode_bar(id: String, label: String, on_enter: Callable, on_exit: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`
向顶部模式栏追加自定义工具模式。`on_enter(desk)` **必须显式返回 `true`**（可用静态方法 `safe_mode_enter_result(accepted)` 规范判定）。

| `options` 字段 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `tooltip` | `String = ""` | 悬停提示文案 |
| `priority` | `int = 0` | 按钮排序优先级 |
| `dm_only` / `player_visible` | `bool = false` / `false` | 权限与玩家可见性（`dm_only` 默认 `false`） |
| `entity_editing` / `show_layer_details` | `bool = false` | 进入模式时的画布编辑与图层详情显示开关 |
| `active_module_layer` | `String = ""` | 进入模式时激活的模块图层名称 |
| `selection_filter` / `pick_boundary` | `Callable` | 自定义选区过滤与拾取边界回调 |

### `register_entity_action(id: String, label: String, execute: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`
向棋子动作栏或右键轮盘注册实体交互动作。`options` 支持 `tooltip`、`priority`、`dm_only`、`surfaces`（`["action_bar", "context_wheel"]`）、`wheel_ring`（`0–31`，默认 `2`）、`wheel_slot`（`0–31`）、`danger`、`present_during_drag`、`shortcut_key`（`KEY_SPACE..KEY_Z`）、`presentation` 与 `target_matches`。

### `register_canvas_action(id: String, label: String, execute: Callable, predicate: Callable, options: Dictionary = {}) -> Dictionary`
在画布空白处右键轮盘注册全局动作。`options` 支持 `tooltip`、`priority`、`wheel_ring`（`1` 或 `2`）、`wheel_slot`（`0–7`）。

### `register_entity_properties(id: String, scene: Variant, provider: Object, options: Dictionary = {}) -> Dictionary`
注册实体属性检查器扩展页（`options` 支持 `label`、`priority`）。

## 3. 自由节点挂载与悬浮面板

### `mount_node(parent: Node, child: Node, index: int = -1) -> Dictionary`
通过 `ExtensionContext.mount_node` 将 `child` 挂载至 `desktop` 或其后代 `parent` 下，返回 `{"ok": true, "token": ExtToken}` 或 `{"ok": false, "reason": String}`；模块停用时宿主自动调用 `deactivate()` 与 `queue_free()`。

### `validate_panel_node(node: Variant, require_deactivate: bool = true) -> Dictionary`
静态校验面板节点是否完整实现了 `bind_provider` 及 `deactivate`。

> [!NOTE]
> 若通过 `context.get_screen_host().mount_floating_panel(panel)` 挂载可拖动悬浮窗（由 `WorldInputArea` 自动管理 `blocked_regions` 拦截画布滚轮与快捷键），该调用不返回 `ExtToken`，请务必配对 `context.add_revert(...)` 在卸载时移除并 `free()` 面板（详见 [挂载自定义 UI 槽位与覆盖层](Guide-Custom-UI-Slots)）。
