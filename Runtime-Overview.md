# 运行时入口总览（`FuRuntime`）

> 适用版本：`fu_runtime v2.0.0` · 脚本路径：`shared/sdk/fu_runtime/v2.gd`

`FuRuntime` 是局内双协议（`fus.desktop-module.v1` 与 `fus.plugin.v2`）共用的运行时入口。它不修改 `fu_sdk` 原有脚本，而是按 `runtime_manifest.json` 打包复用 `fu_sdk` 公共工具层与 `LogBus`、`ModuleRegistry`。

## 1. 包含脚本与打包清单（`fu_runtime.manifest.v1`）

| 分组 | 包含脚本 | 打包注入目标目录 |
| :--- | :--- | :--- |
| `runtime_scripts`（6 个） | `v2.gd`, `desktop_api_helper.gd`, `hook_helper.gd`, `slot_helper.gd`, `comp_helper.gd`, `network_helper.gd` | `<ns_root>/lib/fu_runtime/` |
| `shared_fu_sdk_scripts`（6 个） | `utils/dag_cloner.gd`, `utils/bounded_cloner.gd`, `utils/value_utils.gd`, `utils/validation_utils.gd`, `logging/log_bus.gd`, `plugins/module_registry.gd` | `<ns_root>/lib/fu_sdk/` |

其中 `<ns_root>` 在 `fus.desktop-module.v1` 中为 `mods/<plugin_id>`，在 `fus.plugin.v2` 中为 `external_modules/<plugin_id>`。

## 2. 工厂与注册表方法

### `create_logger(options: Dictionary = {}) -> RefCounted`
创建并缓存默认 `LogBus` 实例（`extends RefCounted`）。`options` 支持 `max_entries`、`min_level`、`emit_to_engine`、`host` 与 `forward_reports`。

### `get_logger() -> RefCounted` / `set_logger(logger: RefCounted) -> void`
读取或替换当前运行时默认缓存的 `LogBus` 实例。

### `create_module_registry(log_bus: RefCounted = null) -> RefCounted` / `get_module_registry() -> RefCounted`
创建或获取 `ModuleRegistry` 实例，用于检查宿主模块目录与依赖关系。

### `create_desktop_api_helper(context_or_api: Variant = null, log_bus: RefCounted = null) -> RefCounted`
创建并自动绑定 `DesktopApiHelper`，详见 [桌面交互 API](Desktop-API)。

### `create_hook_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted`
创建并自动绑定 `HookHelper`，详见 [事件钩子速查](Hooks)。

### `create_slot_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted`
创建并自动绑定 `SlotHelper`，详见 [UI 槽位与覆盖层](UI-Slots-and-Overlays)。

### `create_comp_helper(context: Variant = null, log_bus: RefCounted = null) -> RefCounted`
创建并自动绑定 `CompHelper`（用于 `fus.plugin.v2`），详见 [世界组件与联机同步](World-Components-and-Sync)。

### `create_network_helper(module_id: String = "", local_only: bool = false, context: Variant = null, log_bus: RefCounted = null) -> RefCounted`
创建并配置 `NetworkHelper`，当 `local_only == true` 时自动禁用 `network.*` 通道注册。

### `get_util_script(util_name: String) -> Script`
按短名称动态加载共享工具脚本，支持 `"dag_cloner"`、`"bounded_cloner"`、`"value_utils"` 与 `"validation_utils"`。

## 3. 透传工具方法

`FuRuntime` 实例直接透传常用的标量强转、标识符校验与有界克隆方法，避免业务脚本重复加载多个工具文件：

* **标量强转**：`coerce_bool(value, fallback = false, strip_bom = true) -> bool`、`coerce_int(value, fallback = 0, strict_int64 = true) -> int`、`coerce_float(value, fallback = 0.0, require_finite = true) -> float`、`coerce_string(value, fallback = "") -> String`、`as_str(value, fallback = "") -> String`
* **颜色与标识**：`coerce_color_value(raw, fallback = Color.BLACK) -> Dictionary`（返回 `{"ok": bool, "color": Color}`）、`is_valid_uid(uid) -> bool`（32 位小写十六进制）、`is_valid_hex64(val, allow_uppercase = false) -> bool`、`component_id_from_script(script_path) -> String`、`sanitize_line_text(text) -> String`
* **有界深拷贝**：`safe_clone_dict(raw, max_bytes = 16777216, max_depth = 32) -> Dictionary`、`has_cycle(value, depth = 0) -> bool`

## 4. `ExtensionBase` 与 `ExtensionContext` 宿主核心契约

| 类型 | 关键成员与方法 | 说明 |
| :--- | :--- | :--- |
| `ExtensionBase`（`Node2D`） | `_on_register(context)` / `_on_unregister()` | 进桌注册与退桌清理生命周期钩子 |
| `ExtensionBase` 持久化 | `serialize_module_state()` / `prepare_module_state(state)` / `apply_module_state(state)` | 默认拒绝非空存档状态；`v2` 世界模块按需覆写 |
| `ExtensionBase` 延迟激活 | `hold_activation()` / `finish_activation(ticket, accepted, reason)` / `activation_status()` | 支持异步准备完成前暂缓发布，或调用 `deregister_now()` 主动退出 |
| `ExtensionContext` | `is_active()` / `can_initialize()` / `get_screen_host()` / `publish_service(id, obj)` / `consume_service(id)` / `add_revert(cb, label)` | 所有注册均返回 `ExtToken`，停用时由 `revert_all()` 逆序自动撤回 |
