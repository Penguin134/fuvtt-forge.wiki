# 世界组件与联机同步（`CompHelper` / `NetworkHelper`）

> 适用版本：`fu_runtime v2.0.0` · 适用协议：`fus.plugin.v2`（`local_only: false`）

`CompHelper` 负责在局内注册自定义实体组件（`CompBase`）、构建公开披露状态及生成属性撤销载荷；`NetworkHelper` 负责 `WorldModuleState` 三阶段持久化校验以及 `network.actions`、`network.projections`、`network.presentations` 通道注册。

## 1. `CompHelper` 方法与 15 项组件规格

### `make_namespaced_comp_id(plugin_id: String, comp_name: String) -> String`
拼接规范命名空间组件 ID：`"<plugin_id>__<comp_name>"`。

### `is_valid_component_script_path(path: String, expected_id: String = "") -> bool`
校验路径是否符合 `res://(external_modules|mods)/.../comp_<id>.gd` 规则。

### `register_component(id: String, path: String, scene: Variant, options: Dictionary = {}) -> Dictionary`
向宿主 `ComponentCatalog` 注册组件，成功返回 `{"ok": true, "token": ExtToken}`，失败返回 `{"ok": false, "reason": String}`（若宿主已返回失效令牌则附带 `"token": ExtToken`）。内置构造 `make_component_spec` 完整包含以下 15 个规格字段：

| 字段名 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `id` / `path` / `scene` | `String` / `String` / `PackedScene` | 组件 ID、脚本路径（`comp_<id>.gd`）与关联场景 |
| `version` | `int = 1` | 组件状态版本号 |
| `label` / `description` | `String = id` / `""` | 属性面板展示标题与说明 |
| `network_scope` | `String = "private"` | `"private"` \| `"shared"` \| `"peer"` |
| `initial_ready_peer_local` | `bool = false` | 客户端首帧是否本地先就绪 |
| `projection_ignores_entity_flags` | `bool = false` | 投影是否忽略实体隐藏/锁定标志 |
| `entity_local_membership` | `bool = false` | 是否允许实体本地成员变更 |
| `entity_local_content` | `bool = false` | 是否允许实体本地内容差异 |
| `recipient_component_rows` | `bool = false` | 是否按接收端生成独立组件行 |
| `library_visible` | `bool = true` | 是否在组件库/画刷面板展示 |
| `prepare_world` / `accepts_world_delta` | `Callable` | 世界载入预处理与增量校验回调 |

### `is_pure_data(value: Variant, depth: int = 0) -> bool`
校验组件数据不含 `Object`、`Callable`、`Signal`、`RID`、`NaN/Inf`、循环引用及深度超限（`MAX_DATA_DEPTH = 32`）。

### `build_public_state(state: Dictionary, peer: int, defaults: Dictionary = {}, permission_check: Callable = Callable(), secret_field: String = "dm_secret", sanitizer: Callable = Callable()) -> Dictionary`
在 `CompBase.public_state(state, peer)` 中调用，自动对非 Host（`peer != 1`）且无指令权限的客户端隐藏秘密状态。另有静态辅助 `can_peer_command_token`、`matches_selector`、`does_suppress`、`has_symmetric_conflict`、`collect_active_components` 与属性页撤销载荷构造 `make_field_edit_payload` / `make_numeric_edit_payload`。

## 2. `NetworkHelper` 配额、三阶段持久化与联机通道

* **配额常量**：`WORLD_MODULE_VERSION = 2`、`MAX_MODULE_ENTRIES = 128`、`MAX_MODULE_ID_LENGTH = 128`、`MAX_ENTRY_BYTES = 16 MiB`、`MAX_TOTAL_BYTES = 24 MiB`、`MAX_DATA_DEPTH = 32`。

### `configure(module_id: String, local_only: bool = false, context: Variant = null) -> bool` / `bind(context) -> bool` / `unbind() -> void`
配置模块 ID 与是否本机运行。当 `local_only == true` 时，所有 `register_network_*` 调用返回 `{"ok": false, "reason": "local_only_network_disabled"}`。

### `register_network_actions(provider: Object, module_id: String = "") -> Dictionary`
注册 `network.actions`；`provider` 必须设置 `set_meta(&"module_id", module_id)` 且实现方法：`network_action_valid`、`network_action_revoked`、`network_request`。

### `register_network_projections(provider: Object, module_id: String = "", options: Dictionary = {}) -> Dictionary`
注册 `network.projections`（`options` 支持 `replica_presentation_only`、`initial_ready_peer_local`、`projection_ignores_entity_flags`，均默认 `true`）；`provider` 须声明信号 `projection_changed` 并实现 8 个方法：`network_projection`、`network_cursor`、`network_revoked`、`validate_replica_projection`、`capture_replica_projection`、`stage_replica_projection`、`publish_replica_projection`、`restore_replica_projection`。

### `register_network_presentations(provider: Object, module_id: String = "") -> Dictionary`
注册 `network.presentations`；`provider` 须实现 `presentation_current` 与 `receive_presentation`。

### `prepare_three_phase_state(raw_state: Dictionary, expected_version: int, validator: Callable = Callable(), defaults: Dictionary = {}, module_id: String = "") -> Dictionary`
在 `ExtensionBase.prepare_module_state(state)` 中对存档数据进行有界深拷贝与版本/规则预检，成功返回 `{"ok": true, "data": Dictionary}`，失败返回 `{"ok": false, "reason": String}`；另有 `prepare_entry`、`estimate_bounded_bytes`、`clone_state_isolated` 及静态同步触发 `notify_module_content_changed(world, module_node)` 与 `publish_module_state(world)`。
