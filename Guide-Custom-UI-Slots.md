# 挂载自定义 UI 槽位与覆盖层

本指南演示如何在 `fus.desktop-module.v1` 或 `fus.plugin.v2` 局内模块中，根据交互场景选择世界画布覆盖层（`world.overlays`）、全局 HUD 节点挂载（`mount_node`）、可拖动悬浮窗（`mount_floating_panel`）以及侧栏/设置/模式栏等原生槽位，并确保退出时零对象泄漏。

## 1. 五类常见挂载方式选型

| 视觉/交互需求 | 推荐机制 | 自动回收方式 |
| :--- | :--- | :--- |
| 随地图缩放平移的地面光环、选区高亮 | `world.overlays`（`below_entities` / `above_entities` / `above_fog`） | `SlotHelper` 返回 `ExtToken`，退桌自动撤回 |
| 固定在屏幕上的轻量提示条、HUD 横幅 | `SlotHelper.mount_node(desktop, node)` | `ExtToken` 自动调用 `deactivate()` 与 `queue_free()` |
| 可自由拖动、屏蔽画布输入的可交互悬浮窗 | `screen_host.mount_floating_panel(panel)` + `context.add_revert(...)` | 通过 `add_revert` 回调执行 `deactivate()` 与 `free()` |
| 常驻桌面右侧栏、模块设置弹窗 | `ui.desktop_panels` / `ui.module_settings` | 宿主管理面板切换与 `deactivate()` |
| 桌面顶部编辑模式切换按钮、实体右键动作 | `ui.mode_bar` / `ui.entity_actions` / `ui.canvas_actions` | `SlotHelper` `ExtToken` 自动撤回 |

## 2. 注册世界画布覆盖层与 `mount_node` HUD

在 `_on_register(context)` 中绑定 `SlotHelper` 后，使用工厂回调按需创建 `Node2D` 覆盖层，并将屏幕横幅挂载到 `desktop`：

```gdscript
var ov_res: Dictionary = _slot_helper.call(&"register_world_overlay", "mod.demo.overlay", "above_entities", {
	"priority": 50,
	"factory": Callable(self, &"_create_overlay_node"),
})
if not bool(ov_res.get("ok", false)):
	_logger.call(&"warn", PLUGIN_ID, "overlay register failed", ov_res)

var desktop: Node = _api_helper.call(&"get_desktop") as Node
if is_instance_valid(desktop):
	var mount_res: Dictionary = _slot_helper.call(&"mount_node", desktop, _banner_layer)
	if not bool(mount_res.get("ok", false)) and is_instance_valid(_banner_layer):
		_banner_layer.free()
```

> [!NOTE]
> `SlotHelper.mount_node(parent, child)` 要求 `parent` 等于 `desktop` 或在其子树下，且 `child.get_parent() == null`。

## 3. 挂载可拖动悬浮面板与 `WeakRef` 防环

对于 `mods/sdk-log-console/` 这类需要独立拖动的悬浮终端窗口，可选模块在 `_on_register` 期间处于暂存发布态（`get_screen_host()` 返回 `null`），需通过 `_defer_registered(&"_on_deferred_mount")` 延后挂载；建议优先探测 `ctx.get_screen_host().mount_floating_panel(panel)` 以接入宿主 `blocked_regions` 滚轮/快捷键隔离，并配对 `ctx.add_revert(...)` 确保停用卸载；当探针宿主缺少该方法时回退 `SlotHelper.mount_node`：

```gdscript
var screen_host: Node = ctx.get_screen_host()
if is_instance_valid(screen_host) and screen_host.has_method(&"mount_floating_panel"):
	if bool(screen_host.call(&"mount_floating_panel", _window)):
		ctx.add_revert(Callable(self, &"_teardown_window"), "demo:floating_window")
elif is_instance_valid(screen_host):
	_slot_helper.call(&"mount_node", screen_host, _window)
```

所有子面板、设置页与悬浮窗均须通过 `WeakRef` 持有主模块提供方（`_provider_ref = weakref(provider)`），并在 `deactivate()` 中断开信号，防止循环引用引起 `ObjectDB` 泄漏：

```gdscript
var _provider_ref: WeakRef = null

func bind_provider(provider: Object) -> bool:
	_provider_ref = weakref(provider) if is_instance_valid(provider) else null
	return _provider_ref != null

func deactivate() -> void:
	_disconnect_signals()
	_provider_ref = null
```

## 4. 注册 `ui.mode_bar` 与 `ui.module_settings` 常见要点

* **`ui.mode_bar` 回调**：`on_enter(desk)` **必须显式 `return true`**，若省略返回值（返回 `null`）会被宿主判定为进入模式失败。
* **`ui.module_settings` 权限**：非 GM 玩家在设置页打开期间，宿主可能保留只读视图或停用编辑控件；若需切换页签后保留绑定以便刷新（如 `console_settings_page.gd`），可在 `deactivate()` 中仅断开信号，而在 `_exit_tree()` 时清空 `_provider_ref`。

更多参数与全部 7 类槽位规格请参阅 [UI 槽位与覆盖层](UI-Slots-and-Overlays) 与 [让插件同时在局外&局内激活](Guide-Hybrid-Dual-Activation)。
