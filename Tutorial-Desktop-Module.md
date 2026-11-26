# 编写局内本机桌面模块

本教程以仓库内标准骨架 `mods/_template-desktop-module/` 为蓝本，演示如何开发一个基于 `fus.desktop-module.v1` 协议的纯本机桌面表现模块。该协议打包为纯 `.zip`，无需安装 Godot 即可构建，固定 `local_only: true` 且不参与房间联机握手。

## 1. 初始化脚手架并检查清单

```bash
python shared/tools/fuvtt_cli.py init crit-banner --mode desktop-module --name "暴击横幅表现"
cd mods/crit-banner
```

生成的 `plugin.json` 会将 `schema` 设为 `"fus.desktop-module.v1"`、`host_api` 设为 `2`，并在 `modules[0]` 中固定以下关键属性（不可填写 `pack_file`）：

```json
{
  "id": "mod.crit_banner",
  "display_name": "暴击横幅表现",
  "entry_scene": "res://mods/crit_banner/module.tscn",
  "version": 1,
  "network_version": 0,
  "local_only": true,
  "isolated_lifecycle": true
}
```

## 2. 在 `module.gd` 中绑定 `fu_runtime` 助手

模块主场景根脚本必须继承 `ExtensionBase`，且不可声明全局 `class_name` 或调用 `preload()`。在 `_on_register(context)` 中设置 `module_id` 元数据，动态加载 `lib/fu_runtime/v2.gd` 并创建核心助手：

```gdscript
extends ExtensionBase

const PLUGIN_ID := "crit_banner"
const MODULE_ID := "mod.crit_banner"

var _runtime_sdk: RefCounted = null
var _api_helper: RefCounted = null
var _hook_helper: RefCounted = null
var _slot_helper: RefCounted = null
var _banner_layer: CanvasLayer = null

func _on_register(context: ExtensionContext) -> void:
	set_meta(&"module_id", MODULE_ID)
	_runtime_sdk = _load_runtime_sdk() # 先查 lib/fu_runtime/v2.gd，回退 ../../../../shared/sdk/fu_runtime/v2.gd
	if _runtime_sdk == null:
		return
	var logger: RefCounted = _runtime_sdk.call(&"create_logger", {"emit_to_engine": true}) as RefCounted
	_api_helper = _runtime_sdk.call(&"create_desktop_api_helper", context, logger) as RefCounted
	_hook_helper = _runtime_sdk.call(&"create_hook_helper", context, logger) as RefCounted
	_slot_helper = _runtime_sdk.call(&"create_slot_helper", context, logger) as RefCounted
```

## 3. 订阅桌面事件、读取生命值与挂载本地 UI

通过 `SlotHelper` 注册 `world.overlays` 世界绘制层（`below_entities` / `above_entities` / `above_fog`）并用 `mount_node` 挂载本机 `CanvasLayer` 横幅；读取实体生命值时请始终检查 `is_vitals_masked`，避免误显示未授权的暗骰/隐藏血量：

```gdscript
	var ov_res: Dictionary = _slot_helper.call(&"register_world_overlay", "mod.crit_banner.overlay", "above_entities", {
		"priority": 50,
		"factory": Callable(self, &"_create_overlay_node"),
	})
	var desktop: Node = _api_helper.call(&"get_desktop") as Node
	if is_instance_valid(desktop):
		_build_banner_layer() # 构建并赋值给 _banner_layer
		_slot_helper.call(&"mount_node", desktop, _banner_layer)

	_hook_helper.call(&"subscribe", &"dice.rolled", Callable(self, &"_on_dice_rolled"))
	_hook_helper.call(&"subscribe", &"vitals.changed", Callable(self, &"_on_vitals_changed"))

func _on_vitals_changed(payload: Dictionary) -> void:
	var eid: String = str(payload.get("entity_id", ""))
	var vitals: Dictionary = _api_helper.call(&"read_entity_vitals", eid) as Dictionary
	if not bool(vitals.get("ok", false)) or bool(_api_helper.call(&"is_vitals_masked", vitals)):
		return # 读取失败或非 GM 且无权限处于脱敏状态
```

> [!NOTE]
> `SlotHelper.mount_node` 返回的 `ExtToken` 会在停用时自动调用节点 `deactivate()` 并 `queue_free()`。在 `_on_unregister()` 中仍请按序对 `_hook_helper`、`_slot_helper`、`_api_helper` 调用 `unbind()`，并将节点引用置为 `null`。

## 4. 校验与无头宿主检查

```bash
python shared/tools/fuvtt_cli.py validate crit-banner
python shared/tools/fuvtt_cli.py build crit-banner
python shared/tools/fuvtt_cli.py verify-host crit-banner --fus-repo
```

更多接口参数请参阅 [桌面交互 API](Desktop-API)、[事件钩子速查](Hooks) 与 [UI 槽位与覆盖层](UI-Slots-and-Overlays)。

<details>
<summary><strong>点击展开 _template-desktop-module 完整退出清理示例</strong></summary>

```gdscript
func _on_unregister() -> void:
	set_process(false)
	_event_log.clear()
	_custom_burst_hook = &""
	if _hook_helper != null:
		_hook_helper.call(&"unbind")
	if _slot_helper != null:
		_slot_helper.call(&"unbind")
	if _api_helper != null:
		_api_helper.call(&"unbind")
	_hook_helper = null
	_slot_helper = null
	_api_helper = null
	_logger = null
	_runtime_sdk = null
	_banner_layer = null
	_banner_panel = null
	_banner_label = null
```
</details>
