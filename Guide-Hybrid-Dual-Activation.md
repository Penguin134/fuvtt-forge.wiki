# 让插件同时在局外&局内激活（`sdk-log-console`）

> 适用版本：`fu_sdk v1.3.0` + `fu_runtime v2.0.0` · 仓库真实示例路径：`mods/sdk-log-console/`

本指南以仓库内随仓跟踪的 `mods/sdk-log-console/` 为例，说明如何让单个插件包通过 `scope: "hybrid"` 同时支持**局外会话导入**（`.json` / `.log` 诊断并写入世界存档）与**局内本机调试激活**（注册 `ui.module_settings` 设置页并开关可拖动悬浮终端控制台窗口），且局内模块保持 `local_only: true` 不影响房间联机。

## 1. 清单配置与双 ID 分离设计

`mods/sdk-log-console/plugin.json` 采用 `fus.desktop-module.v1` 协议与 `scope: "hybrid"`，在保留局外 `entry.gd` 与 `import_extensions` 的同时声明一个 `local_only: true` 局内模块：

```json
{
  "schema": "fus.desktop-module.v1",
  "host_api": 2,
  "scope": "hybrid",
  "id": "sdk_log_console",
  "entry": "entry.gd",
  "import_extensions": ["json", "log"],
  "import_action_label": "运行 SDK 日志控制台诊断",
  "modules": [
    {
      "id": "mod.sdk_log_console",
      "display_name": "SDK 日志控制台",
      "entry_scene": "res://mods/sdk_log_console/module.tscn",
      "version": 1,
      "network_version": 0,
      "local_only": true,
      "isolated_lifecycle": true
    }
  ]
}
```

**关键架构决策：顶层 `id`（`sdk_log_console`）与 `modules[0].id`（`mod.sdk_log_console`）保持分离**。原因如下：
1. 局外 `entry.gd` 通过 `builder.set_module_state("sdk_log_console", 1, {...})` 将导入摘要与 `entries_tail` 写入 `world.modules.entries["sdk_log_console"]`。
2. 局内默认 `ExtensionBase.prepare_module_state(state)` 会拒绝非空存档状态；将局内模块命名为 `mod.sdk_log_console` 后，进桌阶段不会与局外写入的 `sdk_log_console` 存档冲突。
3. 主持人（GM）进桌后，`module.gd` 仍可通过 `DesktopApiHelper.read_saved_module_entry("sdk_log_console")` 只读回溯此前导入的诊断记录。

## 2. 局内模块初始化与多源日志采集（`module.gd`）

在 `mods/sdk-log-console/mods/sdk_log_console/module.gd` 的 `_on_register(context)` 中：
1. 动态加载 `lib/fu_runtime/v2.gd`（开发态回退 `../../../../shared/sdk/fu_runtime/v2.gd`），创建 `emit_to_engine = false` 的 `LogBus`（512 条环形缓冲），并订阅 `_on_log_bus_entry`。
2. 绑定 `DesktopApiHelper`、`HookHelper`、`SlotHelper`，订阅 11 个单参内置钩子、`mode.changed` 与自定义事件 `mod.sdk_log_console.diagnostic`，并可选消费 `context.consume_service("debug_hooks")` 快照。
3. **GM 导入历史采集**：调用 `read_saved_module_entry("sdk_log_console")`（非 GM 玩家安全返回 `{}`）。
4. **受保护引擎日志增量采集**：通过 `get_node_or_null("/root/DevTools")` 安全探测 `_engine_logger.capture()`，结合 64 行尾部重叠窗口去重，避免重复刷屏。

## 3. 注册 `ui.module_settings` 与挂载悬浮终端窗口

设置页 `console_settings_page.tscn` 通过 `SlotHelper.register_module_settings(...)` 注册到 `ui.module_settings`（`dm_only: false`，便于所有本地开发者在设置弹窗开关自己的控制台）。悬浮窗 `console_floating_window.tscn` 默认隐藏，挂载时优先调用宿主 `mount_floating_panel` 并配合 `context.add_revert` 注册显式卸载，否则回退 `SlotHelper.mount_node`：

```gdscript
var screen_host: Node = context.get_screen_host()
if is_instance_valid(screen_host) and screen_host.has_method(&"mount_floating_panel"):
	if bool(screen_host.call(&"mount_floating_panel", _window)):
		context.add_revert(Callable(self, &"_teardown_window"), "sdk_log_console:floating_window")
elif is_instance_valid(screen_host) and _slot_helper != null:
	_slot_helper.call(&"mount_node", screen_host, _window)
```

终端窗口内置级别筛选（`ALL` / `DEBUG` / `INFO` / `WARNING` / `ERROR`）、关键字搜索与 8 个本地诊断命令：`help`（或 `?`）、`status`、`clear`、`level <debug|info|warning|error>`、`hooks`、`engine`、`imported`、`entities`。

## 4. `WeakRef` 防环与停用回收

* `console_settings_page.gd` 与 `console_floating_window.gd` 均以 `weakref(provider)` 持有 `module.gd`，避免子树强引用导致 `ObjectDB` 泄漏。
* **标签页切换细节**：宿主切换设置页签时会调用 `deactivate()`，因此 `console_settings_page.gd` 在 `deactivate()` 中仅断开信号而保留 `_provider_ref` 以便切回刷新，直到 `_exit_tree()` 或重新绑定时才调用 `_unbind_provider()` 清空弱引用。
* `module.gd` 在 `_teardown_window()` 与 `_on_unregister()` 中依次调用 `_window.deactivate()`、移出节点树并 `free()`，取消 `LogBus.unsubscribe` 并对所有 Helper 调用 `unbind()`。

## 5. 校验、构建与宿主联调命令

```bash
python shared/tools/fuvtt_cli.py validate sdk-log-console
python shared/tools/fuvtt_cli.py build sdk-log-console
python shared/tools/fuvtt_cli.py verify-host sdk-log-console --fus-repo
```

<details>
<summary><strong>点击展开 module.gd 核心注册与窗口卸载片段</strong></summary>

```gdscript
func _on_register(context: ExtensionContext) -> void:
	set_meta(&"module_id", MODULE_ID)
	_runtime_sdk = _load_runtime_sdk()
	if _runtime_sdk == null:
		return
	_logger = _runtime_sdk.call(&"create_logger", {"max_entries": 512, "min_level": 10, "emit_to_engine": false}) as RefCounted
	if _logger != null:
		_log_sub_token = int(_logger.call(&"subscribe", Callable(self, &"_on_log_bus_entry")))
	_api_helper = _runtime_sdk.call(&"create_desktop_api_helper", context, _logger) as RefCounted
	_hook_helper = _runtime_sdk.call(&"create_hook_helper", context, _logger) as RefCounted
	_slot_helper = _runtime_sdk.call(&"create_slot_helper", context, _logger) as RefCounted
	context.publish_service(SERVICE_ID, self)
	if _slot_helper != null and _settings_scene_cache != null:
		_slot_helper.call(&"register_module_settings", SETTINGS_ITEM_ID, "SDK 日志控制台", _settings_scene_cache, self, {"priority": 10, "dm_only": false})

func _teardown_window() -> void:
	if is_instance_valid(_window):
		if _window.has_method(&"deactivate"):
			_window.call(&"deactivate")
		if _window.get_parent() != null:
			_window.get_parent().remove_child(_window)
		_window.free()
	_window = null
```
</details>
