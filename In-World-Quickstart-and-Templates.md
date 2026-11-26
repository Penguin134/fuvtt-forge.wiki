# 局内模块快速上手与双协议模板解析（`fus.desktop-module.v1` & `fus.plugin.v2`）

> **适用版本**：`fu_runtime v2.0.0`（打包时 CLI 会将 `fu_runtime` 与复用的 `fu_sdk` 共享脚本自动注入模块 `<namespace>/lib/` 目录）。若你需要开发**导入外部文件生成 `.world` 存档**的局外插件，请前往 [快速上手：从零构建并导入完整 Demo](Quickstart-and-Demo)。

本页以工作区内置的两个局内参考模板 **`mods/_template-desktop-module/`** 与 **`mods/_template-world-plugin/`** 为蓝本，演示如何在桌面对局内实时响应游戏事件、读取棋子生命值、绘制世界覆盖层，以及开发可联机同步、可持久化、带自定义组件与桌面 UI 面板的世界扩展模块。

---

## 1. 协议选型：选 `desktop-module` 还是 `world-plugin`？

| 维度 | `fus.desktop-module.v1`（`--mode desktop-module`） | `fus.plugin.v2`（`--mode world-plugin`） |
| :--- | :--- | :--- |
| **适用场景** | 仅在本机运行的 HUD 播报、骰点/倒地特效、只读面板、本地覆盖层 | 需向实体挂载自定义数据、联机同步、持久化模块状态、自定义侧栏/模式栏/动作轮盘 |
| **产物格式** | 纯 `.zip`（`build/<mod>/<mod>.zip`） | `.fup` 容器（含 `plugin.json` + `content.pck` + `SHA256SUMS.txt`） |
| **是否需要 `GODOT_BIN` 打包** | **不需要**（纯 Python 标准库打包） | **需要**（导出 `content.pck`，除非传 `--pack-file ""` 改用纯 `.zip`） |
| **联机与存档边界** | 需设置 `local_only: true`、`network_version: 0`；**不参与联机握手**，**不支持注册 `network.*` 槽位** | 支持 `local_only: false`、`network_version >= 1`；支持 `WorldModuleState` 与 `network.actions`/`projections` |
| **推荐命名空间** | `mods/<plugin_id>/module.tscn` + `module.gd` | `external_modules/<plugin_id>/feature_<plugin_id>.tscn` + `.gd` |

---

## 2. 快速跑通纯本机桌面模块（`fus.desktop-module.v1`）

### 步骤 1：生成脚手架并检查目录结构

在仓库根目录执行：

```powershell
python shared/tools/fuvtt_cli.py init crit-banner --mode desktop-module --name "暴击横幅表现"
```

CLI 会自动生成 `mods/crit-banner/`（`id` 为 `crit_banner`，模块 ID 为 `mod.crit_banner`）：

```text
mods/crit-banner/
├── plugin.json
└── mods/
    └── crit_banner/
        ├── module.tscn        # 根节点继承 ExtensionBase (Node2D)，挂载 module.gd
        ├── module.gd          # 主入口脚本（动态加载 lib/fu_runtime/v2.gd）
        └── overlay_canvas.gd  # world.overlays 画布脚本（bind_provider / deactivate）
```

> **注意：请不要使用全局 `class_name` 与 `preload()`**：所有局内 `.gd` 脚本均运行于动态挂载的资源包中，请避免声明 `class_name` 或调用 `preload()`，跨脚本引用统一使用相对路径或 `res://mods/<plugin_id>/...` 配合运行时 `load()`。

### 步骤 2：精简可运行入口骨架（`module.gd`）

以下为核心结构（完整模板见仓库 `mods/_template-desktop-module/mods/template_desktop_module/module.gd` 与 `overlay_canvas.gd`）：

```gdscript
extends ExtensionBase

const PLUGIN_ID := "crit_banner"
const MODULE_ID := "mod.crit_banner"
const _RUNTIME_PACKAGED_REL := "lib/fu_runtime/v2.gd"
const _RUNTIME_DEV_REL := "../../../../shared/sdk/fu_runtime/v2.gd"

var _sdk: RefCounted = null
var _api: RefCounted = null
var _hooks: RefCounted = null
var _slots: RefCounted = null

func _load_runtime_sdk() -> RefCounted:
	var self_scr := get_script() as Script
	var base_dir: String = self_scr.resource_path.split("::")[0].get_base_dir() if self_scr != null else ""
	for rel: String in [_RUNTIME_PACKAGED_REL, _RUNTIME_DEV_REL]:
		var p: String = base_dir.path_join(rel).simplify_path() if not base_dir.is_empty() else ""
		if not p.is_empty() and (ResourceLoader.exists(p) or FileAccess.file_exists(p)):
			var scr := load(p) as Script
			if scr != null:
				return scr.new() as RefCounted
	return null

func _on_register(context: ExtensionContext) -> void:
	set_meta(&"module_id", MODULE_ID)
	_sdk = _load_runtime_sdk()
	if _sdk == null:
		return
	var logger: RefCounted = _sdk.call(&"create_logger", {"emit_to_engine": true}) as RefCounted
	_api = _sdk.call(&"create_desktop_api_helper", context, logger) as RefCounted
	_hooks = _sdk.call(&"create_hook_helper", context, logger) as RefCounted
	_slots = _sdk.call(&"create_slot_helper", context, logger) as RefCounted

	# 1. 注册 world.overlays 世界覆盖层（above_entities）
	var ov_res: Dictionary = _slots.call(&"register_world_overlay", MODULE_ID + ".overlay", "above_entities", {
		"priority": 50,
		"factory": func() -> Node2D:
			var ov_scr := load("res://mods/%s/overlay_canvas.gd" % PLUGIN_ID) as Script
			return ov_scr.new() as Node2D if ov_scr != null else Node2D.new(),
	}) as Dictionary
	if not bool(ov_res.get("ok", false)):
		logger.call(&"warn", PLUGIN_ID, "覆盖层注册失败", ov_res)

	# 2. 订阅内置骰点钩子并注册自定义事件 mod.crit_banner.triggered
	_hooks.call(&"subscribe", &"dice.rolled", Callable(self, &"_on_dice_rolled"))
	var custom_id: StringName = _hooks.call(&"build_custom_hook_id", "mod", PLUGIN_ID, "triggered") as StringName
	if custom_id != &"":
		_hooks.call(&"subscribe", custom_id, Callable(self, &"_on_custom_triggered"))

func _on_dice_rolled(payload: Dictionary) -> void:
	if bool(payload.get("is_nat20", false)) and _api != null:
		var role: String = str(_api.call(&"network_role"))
		var selected: Array = _api.call(&"selected_entities") as Array
		if not selected.is_empty():
			var vitals: Dictionary = _api.call(&"read_entity_vitals", selected[0]) as Dictionary
			if not bool(_api.call(&"is_vitals_masked", vitals)):
				print("[%s] NAT20 role=%s hp=%s/%s" % [PLUGIN_ID, role, str(vitals.get("hp_cur", "")), str(vitals.get("hp_max", ""))])

func _on_custom_triggered(_payload: Dictionary) -> void:
	pass

func _on_unregister() -> void:
	if _hooks != null:
		_hooks.call(&"unbind")
	if _slots != null:
		_slots.call(&"unbind")
	if _api != null:
		_api.call(&"unbind")
	_hooks = null
	_slots = null
	_api = null
	_sdk = null
```

> **覆盖层与节点反引注意事项**：`overlay_canvas.gd` 在 `bind_provider(provider)` 中请使用 `weakref(provider)` 保存弱引用，并在 `deactivate()` 与 `_exit_tree()` 中断开信号与清空引用，最后返回 `true`。

### 步骤 3：校验、打包与验证

```powershell
python shared/tools/fuvtt_cli.py validate crit-banner
python shared/tools/fuvtt_cli.py build crit-banner
# （可选，需配置 GODOT_BIN；加 --fus-repo 可与只读官方宿主联动验证）
python shared/tools/fuvtt_cli.py verify-host crit-banner --fus-repo
```

打包会在 `build/crit-banner/crit-banner.zip` 生成纯 `.zip`（内含 `mods/crit_banner/lib/fu_runtime/*.gd` 与 `mods/crit_banner/lib/fu_sdk/`）。随后可通过 `serve` 或 `sync` 装入游戏，在新建或编辑战役的**模块选择**列表中启用即可进入桌面生效。

---

## 3. 快速跑通联机世界模块（`fus.plugin.v2`）

### 步骤 1：生成世界模块脚手架

```powershell
python shared/tools/fuvtt_cli.py init aura-marker --mode world-plugin --name "光环战术标记"
```

生成的目录结构对齐仓库模板 `mods/_template-world-plugin/`（默认命名空间 `external_modules`，`pack_file: "content.pck"`）：

```text
mods/aura-marker/
├── plugin.json
└── external_modules/
    └── aura_marker/
        ├── feature_aura_marker.tscn         # ExtensionBase 主入口场景
        ├── feature_aura_marker.gd           # 主入口（组件/持久化/network.*/UI 槽位）
        ├── comp_aura_marker__marker.tscn    # CompBase 自定义组件场景
        ├── comp_aura_marker__marker.gd      # 组件逻辑与 public_state 披露过滤
        ├── marker_component_page.tscn/.gd   # EntityComponentPage 撤销属性页
        ├── marker_sidebar_panel.tscn/.gd    # ui.desktop_panels 侧栏面板
        ├── marker_settings_page.tscn/.gd    # ui.module_settings 设置页
        └── marker_world_overlay.gd          # world.overlays 世界覆盖层
```

### 步骤 2：掌握 `fus.plugin.v2` 核心四件套

与纯本机模块相比，完整 `fus.plugin.v2` 模板额外演示了以下 4 项必须严格对齐的宿主契约（各接口完整字段见 [世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync)）：

1. **组件脚本命名与 `public_state(state, peer)`**：
   - 组件脚本必须以 `comp_<plugin_id>__<name>.gd` 命名，继承 `CompBase`，并在主入口通过 `comp_helper.register_component(...)` 提交完整 15 键规格；
   - 若组件含主持人暗藏字段（如 `dm_secret`），必须在 `public_state(state, peer)` 中对非 GM（`peer > 1`）且无 `CompPermission.can_command(peer)` 权限的玩家返回 `{}` 脱敏字典。
2. **属性页接入撤销栈（`EntityComponentPage`）**：
   - 继承 `EntityComponentPage`，实现 `bind_entities(entities: Array[BoardToken])` 与 `refresh()`，编辑时发射 `editing_started` 与 `edit_requested(&"field", {"targets", "components", "field", "before", "value"})`；
   - 通过 `.call()` 调用 `EditModeController` 的 `components_request` 或 `configure_components` 时，必须传入强类型 `Array[BoardToken]` 与 `Array[Dictionary]` 变量（不可传无类型字面量 `[]`）。
3. **`WorldModuleState` 三阶段持久化**：
   - 覆写 `prepare_module_state(state)`、`apply_module_state(state)` 与 `serialize_module_state()`，通过 `network_helper.prepare_three_phase_state(...)` 保障纯数据（深度 `<= 32`、无非有限浮点或对象引用、单条 `<= 16 MiB`）。
4. **`network.actions` / `network.projections` 与 `ui.mode_bar` 返回值**：
   - 注册 `network.actions`（3 方法）与 `network.projections`（`projection_changed` 信号 + 8 方法）时，`spec.id` 必须严格等于 `MODULE_ID`（`set_meta(&"module_id", MODULE_ID)`），且 `network.projections` 须声明 `replica_presentation_only: true`；
   - `ui.mode_bar` 的 `on_enter` 回调**必须显式返回 `bool` `true`**，否则客户端会判定拒绝进入该模式。

### 步骤 3：配置 `GODOT_BIN` 并打包 `.fup`

在 `.env.local` 填入 `GODOT_BIN=<path/to/Godot_v4.8-beta1_mono_win64_console.exe>`（或命令行显式传 `--godot-bin`），随后执行：

```powershell
python shared/tools/fuvtt_cli.py validate aura-marker
python shared/tools/fuvtt_cli.py build aura-marker
python shared/tools/fuvtt_cli.py verify-host aura-marker --fus-repo
```

构建完成后会在 `build/aura-marker/aura-marker.fup` 输出含 `plugin.json`、`content.pck`（`GDPC`）与 `SHA256SUMS.txt` 的完整包。在客户端**插件面板**通过 `serve` 直链（`http://127.0.0.1:8765/aura-marker.fup`）或离线 `sync` 安装后，即可在战役模块列表勾选启用。

> **上一页**：[快速上手：从零构建并导入完整 Demo](Quickstart-and-Demo) · **下一页**：[清单规范与生命周期](Manifest-and-Lifecycle)
