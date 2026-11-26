# 世界插件、自定义组件与联机同步 API（`fus.plugin.v2`）

> 本页收录 `fu_runtime v2.0.0` 面向 **`fus.plugin.v2`** 世界扩展模块的完整契约与 Helper API：自定义实体组件（`CompHelper` / `CompBase`）、属性页撤销栈（`EntityComponentPage`）、`WorldModuleState` 三阶段持久化（`NetworkHelper`）、`network.*` 联机动作/投影通道，以及桌面侧栏、设置页、模式栏与动作轮盘槽位（`SlotHelper`）。

---

## 1. `CompHelper` 与 `CompBase` 自定义组件系统（`comp_helper.gd`）

### 模块速览卡片
* **一句话用途**：向宿主 `ComponentCatalog` 注册自定义实体组件、规范化 `comp_<plugin_id>__<name>.gd` 命名与 15 项目录字段，并提供 `public_state` 联机脱敏与互斥/压制辅助工具。
* **模块分类**：世界插件实体组件契约（仅 `fus.plugin.v2` 推荐用于跨端持久化组件）。
* **前置与冲突约束**：请不要占用核心组件名 `"visual"` 或 `"permission"`；开启 `entity_local_content` 时 `network_scope` 必须为 `"peer"`。

### 最小调用示例（`gdscript`）

```gdscript
# 1. 在 ExtensionBase._on_register 中注册组件（15 项目录字段）
var comps: RefCounted = runtime.create_comp_helper(context, logger)
var comp_scene := load("res://external_modules/my_mod/comp_my_mod__marker.tscn") as PackedScene
var reg_res: Dictionary = comps.register_component("my_mod__marker", "res://external_modules/my_mod/comp_my_mod__marker.gd", comp_scene, {
	"version": 1,
	"label": "战术标记",
	"network_scope": "shared",
	"library_visible": true,
	"entity_local_membership": true,
})
if not bool(reg_res.get("ok", false)):
	logger.warn("my_mod", "组件注册失败", reg_res)

# 2. 在 comp_my_mod__marker.gd (extends CompBase) 中实现联机披露过滤
func public_state(state: Dictionary, peer: int) -> Dictionary:
	return comps.build_public_state(state, peer, {"range_cells": 2, "dm_secret": false}, Callable(self, &"_can_peer_see"))
```

### `register_component(id, path, scene, options)` 15 项规格 Schema 表

| 字段名 | 类型 | 默认值 / 必填 | 约束与宿主契约说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | **必填** | 组件 ID，推荐 `make_namespaced_comp_id(plugin_id, comp_name)`（`<plugin_id>__<comp_name>`），不可为 `"visual"`/`"permission"` |
| `path` | `String` | **必填** | 脚本路径，须满足 `res://.../comp_<id>.gd`（文件名提取的组件 ID 须与 `id` 一致） |
| `scene` | `PackedScene` | **必填** | 对应组件场景（`comp_<id>.tscn`），根节点挂载上述 `.gd` 脚本 |
| `version` | `int` | `1` | 组件协议版本号（`>= 1`） |
| `label` | `String` | `id` | 组件刷与实体属性页显示名称 |
| `description` | `String` | `""` | 组件说明文案 |
| `network_scope` | `String` | `"private"` | 联机同步作用域：**`"private"`**（不联机下发）\| **`"shared"`**（随实体共享同步）\| **`"peer"`**（按玩家分别下发） |
| `initial_ready_peer_local` | `bool` | `false` | 初始就绪阶段是否仅本机就绪 |
| `projection_ignores_entity_flags` | `bool` | `false` | 投影同步时是否忽略实体常规显隐标记 |
| `entity_local_membership` | `bool` | `false` | 实体挂载归属是否受局部/模块化控制 |
| `entity_local_content` | `bool` | `false` | 若为 `true`，**强制要求 `network_scope == "peer"`** |
| `recipient_component_rows` | `bool` | `false` | 若为 `true`，**强制要求 `entity_local_content == true`** |
| `library_visible` | `bool` | `true` | 是否在组件库/组件画刷面板中向用户展示 |
| `prepare_world` | `Callable` | `Callable()` | 可选世界初始化预处理回调 |
| `accepts_world_delta` | `Callable` | `Callable()` | 可选世界增量更新校验/接收回调（非 `Callable` 或无效回调会报 `invalid_accepts_world_delta_callable`） |

### `CompHelper` 公开方法签名表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_namespaced_comp_id(plugin_id: String, comp_name: String) -> String` / `component_id_from_script(script_path: String) -> String` | 生成 `<plugin_id>__<comp_name>` 规范 ID 或从脚本名剥离 `comp_` 前缀 |
| `is_valid_component_script_path(path: String, expected_id: String = "") -> bool` | 校验路径为 `res://...comp_<id>.gd` 且不覆写核心组件 |
| `make_component_spec(id: String, path: String, scene: Variant, options: Dictionary = {}) -> Dictionary` | 校验并返回完整 15 字段规格字典（`{"ok": true, "spec": ...}`） |
| `register_component(id: String, path: String, scene: Variant, options: Dictionary = {}) -> Dictionary` | 向 `context.register_component(spec)` 提交注册，返回 `{"ok": true, "token": ...}` |
| `is_pure_data(value: Variant, depth: int = 0) -> bool` | O(n) 记忆化纯数据校验（对齐 `StateValue.is_data()`：深度 `<= 32`、有限数值/向量/颜色/矩阵、拒绝对象/回调/环路） |
| `build_public_state(state, peer, defaults = {}, permission_check = Callable(), secret_field = "dm_secret", sanitizer = Callable()) -> Dictionary` | 供 `public_state(state, peer)` 调用：当 `peer > 1` 且 `dm_secret == true` 且权限检查未通过时脱敏返回 `{}`，否则经 `is_pure_data` 与深拷贝返回干净状态 |
| `static can_peer_command_token(token: Object, peer: int) -> bool` | 检查指定 `peer` 对实体 `BoardToken`（经 `CompPermission.can_command`）是否拥有操控权 |
| `static matches_selector(comp_id, tags, selector) -> bool` / `static does_suppress(...) -> bool` / `static has_symmetric_conflict(spec_a, spec_b) -> bool` | 判断组件标签选择器、支配压制关系（`"visual"` / `"permission"` 免疫）与对称互斥 |
| `static collect_active_components(targets: Array, component_id: String) -> Array` | 从一组 `BoardToken` 采集所有处于激活态的目标组件实例 |
| `static make_field_edit_payload(...) -> Dictionary` / `static make_numeric_edit_payload(...) -> Dictionary` | 构造 `EntityComponentPage.edit_requested` 所需的 `&"field"` 或 `&"numeric"` 载荷 |

---

## 2. `EntityComponentPage` 与 `EditModeController` 撤销重做

### 模块速览卡片
* **一句话用途**：为自定义 `CompBase` 提供右侧属性检视页，所有编辑均通过 `edit_requested` 信号接入客户端全局 `EditModeController` 撤销/重做栈与多人权威提交。
* **模块分类**：组件检查器 UI（继承 `EntityComponentPage`）。
* **强类型数组注意事项**：动态 `.call(&"components_request", ...)` 或 `.call(&"configure_components", ...)` 时，**需显式声明 `Array[BoardToken]` 与 `Array[Dictionary]` 类型变量**，传无类型字面量 `[]` 会触发运行时类型错误。

### 最小调用示例（`gdscript`）

```gdscript
extends EntityComponentPage

var _targets: Array[BoardToken] = []

func bind_entities(entities: Array[BoardToken]) -> void:
	_targets = entities.duplicate()
	refresh()

func _apply_range_edit(next_cells: int) -> void:
	var comps := _collect_active_comps() # Array[CompBase]
	if comps.is_empty():
		return
	var before: Array = comps.map(func(c: CompBase) -> int: return int(c.get(&"range_cells")))
	editing_started.emit()
	edit_requested.emit(&"field", {
		"targets": _targets.duplicate(),
		"components": comps,
		"field": "range_cells",
		"before": before,
		"value": clampi(next_cells, 1, 24),
	})
```

### `edit_requested` 载荷字段表

| 信号模式 | 必填字典键 | 类型与用途说明 |
| :--- | :--- | :--- |
| **`&"field"`** | `targets`、`components`、`field`、`before`、`value`（或 `values`） | `targets` 为目标 `BoardToken` 数组，`components` 为同序 `CompBase` 数组，`before` 为修改前旧值数组，`value`（统一值）或 `values`（逐个值）为目标新值 |
| **`&"numeric"`** | `phase`、`owner`、`token`、`field`、`response`（`phase == &"begin"` 时另含 `targets`、`components`、`before`；预览阶段传 `values`） | 连续数值拖拽（如滑块），按 `phase`（`&"begin" \| &"preview" \| &"commit" \| &"cancel"`）分段提交并在收尾时合并为一条撤销记录 |

---

## 3. `WorldModuleState` 三阶段持久化（`network_helper.gd`）

### 模块速览卡片
* **一句话用途**：为 `ExtensionBase` 提供树外预检、纯数据深度/字节校验与深拷贝隔离，保证模块持久状态安全写入 `world.modules.entries[MODULE_ID]`。
* **模块分类**：世界存档持久化契约（`WorldModuleState`，`WORLD_MODULE_VERSION = 2`）。
* **硬配额**：单模块条目 `<= 16 MiB`、世界所有模块合计 `<= 24 MiB`、最多 `128` 个条目、嵌套深度 `<= 32`。

### 最小调用示例（`gdscript`）

```gdscript
var net: RefCounted = runtime.create_network_helper(MODULE_ID, false, context, logger)

func prepare_module_state(state: Dictionary) -> Dictionary:
	return net.prepare_three_phase_state(state, 1, Callable(self, &"_validate_cfg"), {"version": 1, "range": 2}, MODULE_ID)

func serialize_module_state() -> Dictionary:
	return net.clone_state_isolated({"version": 1, "range": _default_range})

func apply_module_state(state: Dictionary) -> bool:
	var prep: Dictionary = prepare_module_state(state)
	if not bool(prep.get("ok", false)):
		return false
	_default_range = int((prep["data"] as Dictionary).get("range", 2))
	return true
```

### 配额常量与返回字典 Schema 表

| 常量 / 返回键 | 值或类型 | 说明 |
| :--- | :--- | :--- |
| `WORLD_MODULE_VERSION` / `MAX_MODULE_ENTRIES` / `MAX_MODULE_ID_LENGTH` | `2` / `128` / `128` | `world.modules` 版本、最多模块数、模块 ID 最大长度 |
| `MAX_ENTRY_BYTES` / `MAX_TOTAL_BYTES` / `MAX_DATA_DEPTH` | `16 MiB` / `24 MiB` / `32` | 单模块字节上限、模块总区上限、纯数据递归最大深度 |
| `prepare_three_phase_state` 返回 | `{"ok": bool, "data"?: Dictionary, "reason"?: String}` | 成功返回深拷贝清洗后的 `"data"`；超限或含对象/环路返回 `{"ok": false, "reason": ...}` |

---

## 4. `network.actions`、`network.projections` 与 `local_only` 隔离（`network_helper.gd`）

### 模块速览卡片
* **一句话用途**：为联机世界模块注册权威动作接收器（`network.actions`）与状态投影同步器（`network.projections`），并强制校验 `local_only` 隔离与 `spec.id == MODULE_ID`。
* **模块分类**：多人联机同步槽位（**不支持用于 `fus.desktop-module.v1`**，当 `local_only == true` 时会自动拦截并报错 `local_only_network_disabled`）。
* **核心不变量**：提供方必须调用 `set_meta(&"module_id", MODULE_ID)`，且 `spec.id == MODULE_ID`、`spec.source == MODULE_ID`；`network.projections` 必须声明 `replica_presentation_only: true` 并在写操作前通过 `_sync.call(&"owns_module_projection_write", self)` 校验所有权。

### 最小调用示例（`gdscript`）

```gdscript
signal projection_changed(peer: int)

func _on_register(context: ExtensionContext) -> void:
	set_meta(&"module_id", MODULE_ID)
	var net: RefCounted = runtime.create_network_helper(MODULE_ID, false, context, logger)
	var act_res: Dictionary = net.register_network_actions(self, MODULE_ID)
	var proj_res: Dictionary = net.register_network_projections(self, MODULE_ID, {
		"replica_presentation_only": true,
		"initial_ready_peer_local": true,
		"projection_ignores_entity_flags": true,
	})
	if not bool(act_res.get("ok", false)) or not bool(proj_res.get("ok", false)):
		logger.warn(MODULE_ID, "联机槽位注册失败")
```

### 宿主强校验方法与信号清单表

| 槽位 ID | 提供方必须实现的信号与方法签名 |
| :--- | :--- |
| **`network.actions`**（3 必需方法） | `network_action_valid(payload: Variant) -> bool`<br>`network_action_revoked(peer: int, payload: Dictionary) -> String`（合法返回 `""`，拒绝返回原因串）<br>`network_request(peer: int, payload: Dictionary) -> Dictionary`（主机权威执行；另可提供可选 3 参异步覆盖 `network_request_async(peer: int, payload: Dictionary, guard: Callable) -> Dictionary`，但 `network_request` 仍为校验必填） |
| **`network.projections`**（1 信号 + 8 方法） | 信号：`signal projection_changed(peer: int)`<br>方法：`network_projection(peer, confirmed, reset) -> Dictionary`、`network_cursor(payload) -> Dictionary`、`network_revoked(peer, cursor) -> bool`、`validate_replica_projection(payload, writer) -> Dictionary`、`capture_replica_projection() -> Dictionary`、`stage_replica_projection(payload, checked, writer) -> bool`、`publish_replica_projection(writer) -> void`、`restore_replica_projection(previous, writer) -> bool` |
| **`network.presentations`**（2 方法） | `presentation_current(peer: int, data: Dictionary) -> bool`、`receive_presentation(payload: Dictionary, writer: ExtensionBase) -> bool` |

### `NetworkHelper` 公开方法签名表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `configure(module_id: String, local_only: bool = false, context: Variant = null) -> bool` / `bind(context) -> bool` / `unbind() -> void` | 配置模块 ID、`local_only` 状态与上下文绑定 |
| `is_local_only() -> bool` / `get_module_id() -> String` / `static is_valid_module_id(module_id: Variant) -> bool` | 查询模式配置或校验模块 ID 正则 `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$` |
| `static validate_action_provider(provider) -> Dictionary` / `validate_projection_provider(provider) -> Dictionary` / `validate_presentation_provider(provider) -> Dictionary` | 校验提供方是否具备对应必需方法与 `projection_changed` 信号 |
| `make_network_actions_spec(...)` / `make_network_projections_spec(...)` / `make_network_presentations_spec(...)` | 构造规格字典（`local_only == true` 调用 actions 报 `local_only_network_disabled`） |
| `register_network_actions(...)` / `register_network_projections(...)` / `register_network_presentations(...)` | 校验 `module_id` 一致性后注册至 `ExtensionContext` |
| `estimate_bounded_bytes(value, max_bytes = 16 MiB, depth = 0) -> int` / `prepare_entry(module_id, version, state) -> Dictionary` / `prepare_three_phase_state(...)` / `clone_state_isolated(state) -> Dictionary` | 估算字节成本、校验并构造标准模块条目与三阶段清洗结果 |
| `static notify_module_content_changed(world: Object, module_node: Object) -> bool` / `static publish_module_state(world: Object) -> bool` | 通知世界状态脏标记或提交持久化版本号 |

---

## 5. 桌面 UI 槽位注册（`slot_helper.gd`）

### 模块速览卡片
* **一句话用途**：向桌面宿主注册侧边栏面板、模块设置页、模式栏按钮、实体动作轮盘/快捷栏、画布动作与实体属性面板。
* **模块分类**：桌面界面扩展槽位（`ui.desktop_panels`、`ui.module_settings`、`ui.mode_bar`、`ui.entity_actions` 按 **`priority` 降序** 排列；`ui.canvas_actions` 与 `ui.entity_properties` 按注册顺序遍历）。
* **注意事项**：`ui.mode_bar` 的 `on_enter(desk)` **需显式返回 `bool` `true`**；面板场景根节点需为 `Control` 并实现 `bind_provider(provider) -> true` 与 `deactivate()`；`ui.entity_properties` 根节点需继承 **`EntityComponentPage`** 并实现 `bind_provider(provider) -> true`。

### 最小调用示例（`gdscript`）

```gdscript
var slots: RefCounted = runtime.create_slot_helper(context, logger)
slots.register_desktop_panel("my_mod.panel", "战术面板", sidebar_scene, self, {"priority": 18, "dm_only": false})
slots.register_module_settings("my_mod.settings", "战术设置", settings_scene, self, {"priority": 18})
slots.register_mode_bar("my_mod.inspect", "检视", func(_d: Node) -> bool: return true, Callable(self, &"_on_exit"), Callable(self, &"_can_enter"), {"priority": -40})
slots.register_entity_action("my_mod.toggle", "切换标记", Callable(self, &"_exec"), Callable(self, &"_pred"), {"dm_only": true, "surfaces": ["action_bar", "context_wheel"]})
```

### 六大 UI 槽位规格 Schema 表

| 槽位 ID | 关键字段与宿主强约束 |
| :--- | :--- |
| **`ui.desktop_panels`** | `id` (`String`)、`label` (`String`)、`scene` (`PackedScene`，根为 `Control` 含 `bind_provider` & `deactivate`)、`provider` (`Object`)、`priority` (`int` 降序)、`dm_only` (`bool`)、可选 `tab_scene` (`PackedScene`) |
| **`ui.module_settings`** | `id`、`label`、`scene` (`Control` + `bind_provider` + `refresh` + `deactivate`)、`provider`、`priority`（降序）、`dm_only` |
| **`ui.mode_bar`** | `id`（须含 `.` 且禁止占用 `"select"`/`"edit"`/`"build"`）、`label`、`on_enter: Callable`（**须显式返回 `true`**）、`on_exit: Callable`、`predicate: Callable`、`tooltip`、`priority`（降序）、`dm_only`、`player_visible`、`entity_editing`、`show_layer_details`、`active_module_layer`、`selection_filter`、`pick_boundary` |
| **`ui.entity_actions`** | `id`（须含 `.`）、`label`（1..80 字符）、`execute: Callable`、`predicate: Callable`、`tooltip`、`priority`（降序）、`dm_only`（默认 `true`）、`surfaces`（子集 `["action_bar", "context_wheel"]`）、`wheel_ring` & `wheel_slot`（`0..31`）、`danger`、`present_during_drag`、`shortcut_key`（`KEY_SPACE..KEY_Z`）、`presentation: Callable`、`target_matches: Callable`（上限 `256` 项） |
| **`ui.canvas_actions`** | 仅支持 8 个字段：`id`（须含 `.`）、`label`（1..80 字符）、`execute: Callable`、`predicate: Callable`、`tooltip`（默认 `""`）、`priority`（默认 `0`）、`wheel_ring`（限 `1 \| 2`，默认 `1`）、`wheel_slot`（限 `0..7`，默认 `0`）；按**注册顺序遍历（无 `priority` 排序）**、上限 `128` 项且无条件要求 `can_author_world()`（仅 GM 可用；不支持 `surfaces` / `dm_only` / `danger` / `present_during_drag` / `shortcut_key` / `presentation` / `target_matches`） |
| **`ui.entity_properties`** | `id`、`label`（可选，默认 `id`）、`scene`（`PackedScene`，根节点必须继承 **`EntityComponentPage`** 并实现 `bind_provider(provider) -> true`；宿主通过 `cancel_edit()`/`bind_entities()`/`refresh()` 管理，**不调用 `deactivate()`**）、`provider`、`priority`；按**注册顺序遍历（无 `priority` 排序）**，仅在 `quick_access` 且 `can_author_world()` 下生效 |

### UI 槽位注册方法签名表

| 方法签名 | 返回值 |
| :--- | :--- |
| `static safe_mode_enter_result(accepted: Variant) -> bool` | 仅当 `typeof(accepted) == TYPE_BOOL and accepted == true` 返回 `true` |
| `static validate_panel_node(node: Variant, require_deactivate: bool = true) -> Dictionary` | 校验节点是否为 `Control` 并实现 `bind_provider` 与 `deactivate` |
| `make_desktop_panel_spec(...)` / `register_desktop_panel(...)` | 构造或注册 `ui.desktop_panels` |
| `make_module_settings_spec(...)` / `register_module_settings(...)` | 构造或注册 `ui.module_settings` |
| `make_mode_bar_spec(...)` / `register_mode_bar(...)` | 构造或注册 `ui.mode_bar` |
| `make_entity_action_spec(...)` / `register_entity_action(...)` | 构造或注册 `ui.entity_actions` |
| `make_canvas_action_spec(...)` / `register_canvas_action(...)` | 构造或注册 `ui.canvas_actions` |
| `make_entity_properties_spec(...)` / `register_entity_properties(...)` | 构造或注册 `ui.entity_properties` |

> **上一页**：[局内桌面表现与运行时 API](API-Runtime-Desktop-Modules) · **下一页**：[SDK 入口 (FuSdk) 与导入会话 (ImportSession)](API-Facade-and-Session)
