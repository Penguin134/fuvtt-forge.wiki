# 地图、迷雾光照与视觉插件 SDK

> 本页收录 `fu_sdk v1.3.0` 中 9 个围绕地图空间、视野光照、传送门、网格、矢量绘图与图钉笔记的功能分插件 SDK：`scene_box`、`portal`、`grid_alignment`、`simple_fog`、`image_flip`、`drag_movement`、`drawing`、`areas` 与候选模块 `entity_notes`。

## 通用生命周期与组件停放（`parked` / `manual`）约定

以下全部 9 个分插件 SDK 均通过 `builder.<shortcut>()` 或 `builder.get_plugin_sdk("<id>")` 获取，并共享以下基础协议：

* **通用方法**：
  * `configure(world_builder: RefCounted, module_registry: RefCounted = null, log_bus: RefCounted = null) -> void`（内部通过 `weakref(world_builder)` 弱引用构建器，防止产生内存泄漏环）。
  * `is_enabled() -> bool`：查询该模块在当前 `ModuleRegistry` 中是否处于启用状态。
  * `get_availability() -> Dictionary`：返回 `module_id`、`status`、`enabled`、`policy` 及缺失依赖等诊断状态。
* **策略与 `parked` / `manual` 约束**：
  * 若 `disabled_module_policy == "skip"` 且未启用该可选模块，写入操作将返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<id>"}`（或返回 `""` / `false`）。
  * 任何组件挂载方法只要传入 `manual = true`，**必须同时传入 `parked = true`**，否则会直接报错并拒绝并返回 `manual_requires_parked`。

---

## 1. `scene_box`（场景传送盒与 `SceneRepository` v2）

* **获取**：`builder.scene_box()` · **模块类型**：可选（`world_module_key = "scene_box"`，`network_version = 1`）
* **前置依赖**：`feature_edit_mode`、`feature_layer_stack`、`feature_component_sync`
* **组件路径**：`COMP_SCENE_BOX_SCRIPT = "res://modules/scene_box/comp_scene_box.gd"`（候选兼容路径：`COMP_SCENE_BOX_CANDIDATE_SCRIPT = "res://scenes/candidates/scene_box/comp_scene_box.gd"`）
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`COMP_SCHEMA_VERSION = 1`、`MAX_SCENES = 64`、`MAX_VIEWERS = 128`、`MAX_VIEWER_KEY_LENGTH = 128`、`MAX_NAME_LENGTH = 96`、`PREVIEW_POLICIES = ["visited_unlock", "always_public", "cover_only"]`、`ENTER_POLICIES = ["players_allowed", "host_only"]`、`DEFAULT_SIDE_WORLD = 96.0`、`MIN_SIDE_WORLD = 72.0`、`MAX_SIDE_WORLD = 256.0`、`DEFAULT_FLOOR_COLOR = Color(0.32, 0.56, 0.44)`。
* **14 类互斥组件（`SCENE_BOX_CONFLICTS`）**：`["unit", "obstacle", "area", "image_flip", "portal", "character_roster_member", "initiative", "resource_pool", "backpack", "drag_speed", "follow", "simple_vision", "simple_light", "entity_ink"]`，且禁止挂载在 `entity_type == "map"` 或 `unit` / `selectable_in_select_mode == true` 的实体上。

### 1.1 `SceneRepository` v2 目录管理与只读查询

受 `ModuleRegistry` 门控的包装方法（被 `"skip"` 时返回 `""` 或 `false`）：

* `configure_entry_scene(scene_name: String = "主场景", initial_floor_name: String = "", cover_asset: String = "") -> String`
* `add_scene(scene_name: String, initial_floor_name: String = "1F", floor_color: Color = DEFAULT_FLOOR_COLOR, cover_asset: String = "", make_active: bool = true) -> String`
* `add_floor_to_scene(scene_uid: String, floor_name: String, color: Color = Color(0.28, 0.65, 0.40), make_default: bool = false, make_active: bool = false) -> String`
* `move_floor_to_scene(floor_uid: String, target_scene_uid: String, make_default: bool = false) -> bool`
* `set_active_scene(scene_uid: String, floor_uid: String = "", mark_host_visited: bool = true) -> bool`
* `set_entry_scene(scene_uid: String) -> bool` / `rename_scene(scene_uid: String, new_name: String) -> bool` / `set_scene_default_floor(scene_uid: String, floor_uid: String) -> bool`
* `set_scene_cover_asset(scene_uid: String, cover_asset: String) -> bool` / `set_scene_host_view(scene_uid: String, camera_pos_src: Vector2, camera_zoom: Vector2 = Vector2.ONE, active_floor_uid: String = "") -> bool`

只读查询方法：

* `has_scenes_configured() -> bool`、`get_scene_uids() -> Array[String]`、`get_entry_scene_uid() -> String`、`get_active_scene_uid() -> String`
* `get_scene_floors(scene_uid: String = "") -> Array[String]`（别名 `get_scene_floor_uids`）、`get_scene_default_floor_uid(scene_uid: String = "") -> String`、`get_scene_for_floor(floor_uid: String = "") -> String`
* `get_scene_record(scene_uid: String) -> Dictionary`、`get_world_state() -> Dictionary`

### 1.2 传送盒实体构建、挂载与状态校验

| 方法签名 | 用途与约束说明 |
| :--- | :--- |
| `make_scene_box_state(target_scene_uid: String, preview_policy: String = "visited_unlock", enter_policy: String = "players_allowed", cover_asset: String = "", seed_from_visual: bool = false) -> Dictionary` | 校验 `target_scene_uid`（32 位 hex）与封面引用，返回 `{"ok": true, "cover_asset": String, "cover_sanitized": bool, "state": Dictionary}` 或 `{"ok": false, "reason": "invalid_target_scene_uid"}`。 |
| `add_scene_box(source_id: String, name: String, center_src: Vector2, target_scene_uid: String, side_cells: float = 1.5, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = [], hidden_from_players: bool = false, locked: bool = false, layer_uid_override: String = "", parked: bool = false, manual: bool = false) -> String` | 创建正方形场景传送盒实体（`side_cells * 64.0` 钳位至 `[72.0, 256.0]`），返回 32 位 `entity_id` 或 `""`。`cover_asset` 仅限 `""` 或 `asset://<64位小写hex>.(png\|jpg\|jpeg\|webp\|bmp)`（非法会被清空并记警告）。 |
| `attach_scene_box(entity_id: String, target_scene_uid: String, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = [], parked: bool = false, manual: bool = false) -> bool` | 将已有普通物件升级为场景传送盒，自动将宽高方正化在 `[72.0, 256.0]` 并重置 `scale = Vector2.ONE`（非停放时将 `selectable_in_select_mode` 设为 `false`）。 |
| `validate_comp_scene_box_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 校验组件状态与宿主实体互斥性，返回 `{"ok": bool, "errors": Array[String]}`（错误如 `unknown_scene_box_key:<k>`、`invalid_target_scene_uid`、`scene_box_disallowed_on_map`、`component_conflict_with_scene_box:<cid>`）。 |
| `validate_scene_repository(world: Dictionary = {}) -> Dictionary` | 校验全存档 `SceneRepository v2` 数据完整性，返回 `{"ok": bool, "errors": Array[String]}`（含 `world_empty`、`missing_scene_box_entry`、`scene_floors_partition_mismatch`、`unknown_visited_scene:<id>`、`invalid_host_views` 等 30 余种细分错误检测）。 |

---

## 2. `portal`（同存档双向传送门）

* **获取**：`builder.portal()` · **模块类型**：可选（`network_version = 1`） · **前置依赖**：`areas`
* **组件路径**：`COMP_PORTAL_SCRIPT = "res://modules/portal/comp_portal.gd"`（关联 `COMP_AREA_SCRIPT`、`COMP_SCENE_BOX_SCRIPT`）
* **配对约束**：客户端运行时需要传送门实体同时拥有有效区域图形（`vector_drawing.source.kind == "area"`）与激活的 `comp_area`（仅缺少时会在挂载时记录一条 debug 提示）；禁止与 `scene_box` 共存（`component_conflict_with_scene_box:portal`）。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `is_valid_pair_key(pair_key: Variant) -> bool` | 检验是否为空串 `""` 或合法 32 位小写 hex UID。 |
| `normalize_pair_key(pair_key: String) -> String` | 剥离 NUL/BOM/首尾空白；若本身为 32 位 hex 则原样保留，否则确定性哈希为 `("fu_sdk:portal:" + clean).sha256_text().left(32)`。 |
| `make_portal_state(pair_key: String = "") -> Dictionary` | 构造 `{"pair_key": normalize_pair_key(pair_key)}`。 |
| `validate_portal_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 返回 `{"ok": bool, "errors": Array[String]}`（`unknown_portal_key:<k>`、`invalid_pair_key`、`component_conflict_with_scene_box:portal`）。 |
| `attach_portal(entity_id: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 挂载 `comp_portal.gd`，成功返回 `{"ok": true, "entity_id", "pair_key", "parked", "manual"}`，失败返回 `{"ok": false, "reason": ...}`。 |
| `link_pair(entity_a: String, entity_b: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 一键为两个不同实体挂载相同 `pair_key`（`pair_key` 为空时自动按双方 ID 确定性生成）；若 `entity_a == entity_b` 或任一为空返回 `invalid_portal_pair_entities`。 |

---

## 3. `grid_alignment`（方格网格与磁吸对齐）

* **获取**：`builder.grid_alignment()` · **模块类型**：可选（`world_module_key = "grid_alignment"`，`network_version = 1`）
* **前置依赖**：`feature_edit_mode`、`feature_layer_stack`、`feature_component_sync`
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA = "fus.grid_alignment.config"`、`VERSION = 1`、`MIN_CELL_SIZE = 8.0`、`MAX_CELL_SIZE = 4096.0`、`MAX_OFFSET = 1000000.0`、`MIN_LINE_WIDTH = 0.5`、`MAX_LINE_WIDTH = 4.0`、`EDITABLE_FIELDS = ["cell_size", "offset", "color", "line_width", "snap_enabled", "snap_strength"]`。
* **取值约束**：`cell_size ∈ [8.0, 4096.0]`；`offset` 各分量 `∈ [-1e6, 1e6]`；`color` RGBA 各通道 `∈ [0.0, 1.0]`；`line_width ∈ [0.5, 4.0]`；`snap_strength ∈ [0.0, 1.0]`。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_config() -> Dictionary` | 返回默认网格配置：`{schema: "fus.grid_alignment.config", version: 1, cell_size: 64.0, offset: [0.0, 0.0], color: [0.5, 0.55, 0.65, 0.7], line_width: 1.0, snap_enabled: true, snap_strength: 0.1}`。 |
| `make_config(cell_size: float = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> Dictionary` | 构造带钳位与标准字段的网格配置字典。 |
| `validate_config(state: Dictionary, allow_empty: bool = true) -> Dictionary` | 校验字段类型、协议与范围（使用 `ValueUtils.coerce_color_array` 做不提前钳位的严格检测），返回 `{"ok": bool, "reason": String, ("data": Dictionary)}`。 |
| `configure_grid(cell_size = 64.0, snap_enabled = true, offset = Vector2.ZERO, color = Color(0.5, 0.55, 0.65, 0.7), line_width = 1.0, snap_strength = 0.1) -> Dictionary` | 校验并写入 `world.modules["grid_alignment"]`，返回 `{"ok": true, "config": Dictionary, "enabled": bool, "policy": String}`。 |
| `configure_grid_alignment(state_or_cell_size: Variant = 64.0, ...) -> Dictionary` | 双形态入口：第一参数既可传完整配置 `Dictionary`，也可传数值型 `cell_size`。 |
| `set_config(state: Dictionary) -> Dictionary` / `patch_config(patch: Dictionary) -> Dictionary` / `get_config() -> Dictionary` | 全量写入、局部修补（修改 `schema`/`version` 会被拒绝为 `grid_config_field_not_editable`）及读取当前网格配置。 |

---

## 4. `simple_fog`（战争迷雾、视野与点光源）

* **获取**：`builder.simple_fog()` · **模块类型**：可选（`world_module_key = "simple_fog"`，`network_version = 3`）
* **前置依赖**：`feature_obstacle_authoring`、`feature_component_sync`、`feature_edit_mode`
* **组件路径**：`COMP_SIMPLE_VISION_SCRIPT = "res://modules/simple_fog/comp_simple_vision.gd"`、`COMP_SIMPLE_LIGHT_SCRIPT = "res://modules/simple_fog/comp_simple_light.gd"`
* **核心常量**：`MODULE_VERSION = 1`、`FOG_CONFIG_VERSION = 2`、`MAX_VIEWERS = 128`、`EFFECT_IDS: Array[int] = [0, 1, 2, 4, 6]`、`SHADOW_FILTERS: Array[int] = [0, 1, 2]`、`MAX_EXPLORATION_COMPRESSED_BYTES = 4 * 1024 * 1024`（`4 MiB`）、`MAX_EXPLORATION_UNCOMPRESSED_BYTES = 64 * 1024 * 1024`（`64 MiB`）。

### 4.1 迷雾全局配置与已探索遮罩二进制校验

| 方法签名 | 用途与约束说明 |
| :--- | :--- |
| `default_fog_config() -> Dictionary` | 返回 14 键默认配置：`version: 2`、`unseen_color: Color.BLACK`、`visible_tint: Color.TRANSPARENT`、`unseen_effect: 0`、`visible_effect: 0`、`history_enabled: false`、`history_color: Color(0, 0, 0, 0.55)`、`history_effect: 0`、`dm_opacity: 0.30`、`vision_threshold: 0.5`、`vision_feather: 0.04`、`shadow_filter: 0`、`shadow_smooth: 0.0`、`hide_unseen_entities: true`。 |
| `coerce_color(raw: Variant, fallback: Color = Color.BLACK) -> Dictionary` | 委托 `ValueUtils.coerce_color_value` 解析颜色，返回 `{"ok": bool, "color": Color}`。 |
| `is_valid_exploration_bytes(blob: Variant) -> bool` | 校验已探索区域压缩块：允许空 `PackedByteArray`，或长度为 `9 B .. 4 MiB`、以 `"SFH2"` (`0x53,0x46,0x48,0x32`) 开头且小端原始解压长度 `∈ [1, 64 MiB]` 的二进制块。 |
| `validate_fog_config(state: Dictionary, coerce_inputs: bool = true) -> Dictionary` | 校验全部迷雾参数。**硬性约束**：`unseen_color.a` 必须等于 `1.0`（否则报 `unseen_color_alpha_must_be_one`）；`dm_opacity ∈ [0.01, 1.0]`；`vision_threshold ∈ [0.0, 1.0]`；`vision_feather ∈ [0.0, 0.5]`；`shadow_smooth ∈ [0.0, 16.0]`；效果 ID 须属于 `[0, 1, 2, 4, 6]`；阴影过滤须属于 `[0, 1, 2]`。 |
| `make_fog_config(overrides: Dictionary = {}, exploration: PackedByteArray = PackedByteArray()) -> Dictionary` | 合并默认值与覆盖字典构造迷雾状态。 |
| `configure_fog(overrides: Dictionary = {}, exploration: PackedByteArray = PackedByteArray()) -> Dictionary` | 先通过 `BoundedCloner.clone_fog_overrides` 深拷贝 `overrides`（强制全部键为 `String`，拦截 `fog_config_too_deep` / `fog_config_too_large` / `invalid_fog_config_cycle` / `unknown_fog_config_key_type`），校验后写入 `world.modules["simple_fog"]`。 |
| `get_fog_config() -> Dictionary` | 读取当前世界已写入的迷雾配置字典。 |

### 4.2 棋子视野、光源挂载与纯环境点光源

* `make_vision_state(radius: float = 640.0, view_angle_deg: float = 360.0, requires_light: bool = false, enabled: bool = true) -> Dictionary` / `make_light_state(radius: float = 640.0, view_angle_deg: float = 360.0, enabled: bool = true) -> Dictionary`（半径为世界单位 `64.0 = 1` 格，需 `radius >= 0.0` 且 `view_angle_deg ∈ [0.0, 360.0]`）。
* `validate_vision_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` / `validate_light_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary`（检查参数范围及与 `scene_box` 的互斥性）。
* `attach_vision(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, requires_light: bool = false, enabled: bool = true, parked: bool = false, manual: bool = false) -> Dictionary`
* `attach_light(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, enabled: bool = true, parked: bool = false, manual: bool = false) -> Dictionary`
* `add_point_light(source_id: String, center_src: Vector2, radius_world: float, view_angle_deg: float = 360.0, name: String = "Light", hidden: bool = false, enabled: bool = true, size_src: Vector2 = Vector2(32.0, 32.0), layer_uid_override: String = "", parked: bool = false, manual: bool = false) -> String`：创建无贴图静态物件、隐藏占位框并挂载 `comp_simple_light.gd`，返回 `entity_id` 或 `""`。

---

## 5. `image_flip`（实体水平与垂直镜像翻转）

* **获取**：`builder.image_flip()` · **模块类型**：可选（`network_version = 1`） · **前置依赖**：`feature_edit_mode`、`feature_component_sync`
* **组件路径**：`COMP_IMAGE_FLIP_SCRIPT = "res://modules/image_flip/comp_image_flip.gd"`
* **互斥约束**：`CONFLICT_COMPONENT_IDS = ["obstacle", "area", "scene_box"]`（同时检查 `visual.vector_drawing.source.kind` 是否为墙体/门窗或区域类型）。冲突时返回 `component_conflict_with_image_flip:<cid>`。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_flip_state(horizontal: bool = false, vertical: bool = false) -> Dictionary` | 构造 `{"horizontal": horizontal, "vertical": vertical}`。 |
| `validate_flip_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 返回 `{"ok": bool, "errors": Array[String]}`。 |
| `set_flip(entity_id: String, horizontal: bool = false, vertical: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 挂载 `comp_image_flip.gd`（别名 `attach_flip`），返回 `{"ok": true, "entity_id", "horizontal", "vertical", "parked", "manual"}` 或 `{"ok": false, "reason": ...}`。 |
| `attach_image_flip(entity_id: String, horizontal_or_state: Variant = false, vertical: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 支持传入 `bool` 参数或 `{"horizontal", "vertical", "parked", "manual"}` 配置字典（别名 `set_image_flip`）。 |

---

## 6. `drag_movement`（拖拽移动与单位速度）

* **获取**：`builder.drag_movement()` · **模块类型**：可选（`world_module_key = "drag_movement"`，`network_version = 3`）
* **前置依赖**：`feature_edit_mode`、`feature_component_sync`、`feature_obstacle_authoring`
* **组件路径**：`COMP_DRAG_SPEED_SCRIPT = "res://modules/drag_movement/comp_drag_speed.gd"`
* **核心常量与约束**：`MODULE_VERSION = 1`、`STATE_VERSION = 2`、`DEFAULT_SPEED = 64.0`（世界单位/秒）、`V1_LEGACY_DEFAULT_SPEED = 256.0`（构建 v2 配置时自动将遗留默认 `256.0` 升级为 `64.0`）。`validate_speed_state` 严格要求 `speed` 为非负有限 `float`；与 `scene_box` 互斥。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_world_config() -> Dictionary` / `make_world_config(speed: float = 64.0, version: int = 2) -> Dictionary` | 返回或构造 `{"version": 2, "speed": float}`。 |
| `validate_world_config(state: Dictionary) -> Dictionary` | 校验世界级默认移动速度配置。 |
| `configure_default_speed(speed: float = 64.0, version: int = 2) -> Dictionary` / `configure_drag_movement(state_or_speed: Variant = 64.0, version: int = 2) -> Dictionary` / `get_world_config() -> Dictionary` | 写入或读取 `world.modules["drag_movement"]` 世界级移动配置。 |
| `make_speed_state(speed: float = 64.0) -> Dictionary` / `validate_speed_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 构造或校验实体级速度组件状态 `{"speed": float}`。 |
| `set_entity_speed(entity_id: String, speed: float = 64.0, parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载 `comp_drag_speed.gd`（别名 `attach_drag_speed`）。 |

---

## 7. `drawing`（世界画笔、文本墨水与实体手绘）

* **获取**：`builder.drawing()` · **模块类型**：可选（`world_module_key = "drawing"`，`floor_content_records = "strokes"`，`network_version = 10`）
* **前置依赖**：`feature_layer_stack`、`feature_edit_mode`、`feature_component_sync`
* **组件路径**：`COMP_ENTITY_INK_SCRIPT = "res://modules/drawing/comp_entity_ink.gd"`
* **核心常量与限制**：
  * `TOOLS`（25 种）：`["round", "marker", "soft", "ink", "pencil", "chalk", "spray", "dry", "line", "arrow", "box", "ellipse", "polyline", "polygon", "bezier", "freepath", "dynamic", "multi", "calligraphy", "panel", "text", "gradient", "enclose", "reference", "clone"]`（其中 `TWO_POINTS_TOOLS = ["line", "arrow", "box", "ellipse", "panel", "gradient", "reference"]`）。
  * `COORDS = ["world", "screen"]`、`LIFE_VALUES = [0, 3, 5, 10, 30]`（持久存档要求 `life == 0` 且 `order >= 1`）、`BLEND_MODES = ["multiply", "add", "subtract"]`、`TEXT_FONTS = ["sans", "zhuokai"]`（默认 `"zhuokai"`，字号 `12..256` 默认 `42`）。
  * **世界级绘图上限**：`MAX_SAMPLES = 2048`、`MAX_STAMP_SAMPLES = 384`、`MAX_STROKES = 4096`、`MAX_TEXT_ITEMS = 1024`、`MAX_TEXT_LENGTH = 1024`、`MAX_SAMPLES_TOTAL = 120000`。
  * **实体手绘（`entity_ink`）上限**：`ENTITY_INK_MAX_STROKES = 256`、`ENTITY_INK_MAX_POINTS = 1536`、`ENTITY_INK_MAX_TOTAL = 16000`、`ENTITY_INK_MAX_PATCH_TOTAL = 8 MiB`、`ENTITY_INK_MAX_PATCH_BYTES = 4 MiB + 65536`、`ENTITY_INK_MAX_MARGIN = 25`（默认 `8`）、`ENTITY_INK_MIN_WIDTH = 0.0005`、`ENTITY_INK_MAX_WIDTH = 0.16`。

| 方法签名 | 用途与约束说明 |
| :--- | :--- |
| `make_text_transform(origin_offset: Vector2 = Vector2.ZERO, rotation_rad: float = 0.0, scale_vec: Vector2 = Vector2.ONE) -> Transform2D` | 构造可安全通过 `validate_ink_row` 校验的仿射矩阵（需保证有限且 `\|det\| >= 1e-6`、基向量长度 `<= 2e7`）。 |
| `make_stroke_item(floor_uid: String, points: Variant, color: Color = Color.BLACK, width: float = 6.0, tool: String = "round", coords: String = "world", order: int = 1, owner: String = "host", opacity: float = 1.0, hardness: float = 1.0, filled: bool = false, pressure: PackedFloat32Array = PackedFloat32Array(), id_override: String = "", extras: Dictionary = {}) -> Dictionary` | 构造世界画笔笔触记录。`coords == "screen"` 要求 `floor == ""` 且点位于 `[0.0, 1.0]`；`coords == "world"` 要求合法 32 位 hex `floor_uid` 且坐标绝对值 `<= 1e7`。 |
| `make_text_item(floor_uid: String, position: Vector2, text: String, color: Color = Color.BLACK, font: String = "zhuokai", font_size: int = 42, affine: Transform2D = Transform2D.IDENTITY, coords: String = "world", order: int = 1, owner: String = "host", opacity: float = 1.0, id_override: String = "", blend: String = "", clip: Variant = null) -> Dictionary` | 构造世界文本墨水条目（支持 `Transform2D`、`blend` 与裁剪区 `clip`）。 |
| `validate_ink_row(row: Variant, require_persistent: bool = true) -> Dictionary` / `make_world_drawing_state(strokes: Array = [], visible: bool = true) -> Dictionary` / `validate_world_drawing_state(state: Dictionary) -> Dictionary` | 校验单条笔触/文本、构建并校验完整世界绘图状态字典。 |
| `configure_world_drawing(strokes: Array = [], visible: bool = true) -> Dictionary` / `configure_drawing(state_or_strokes: Variant = [], visible: bool = true) -> Dictionary` / `get_world_drawing_state() -> Dictionary` | 覆盖写入或读取 `world.modules["drawing"]`（采用 `2097152` 访问预算有界深拷贝）。 |
| `add_world_stroke(stroke: Dictionary) -> Dictionary` / `add_world_text(text_item: Dictionary) -> Dictionary` | 增量追加世界笔触或文本条目（自动分配单调递增 `order` 并去重 `id`），返回 `{"ok": true, "id": String, "order": int, "strokes_total": int}`。 |
| `make_entity_stroke(points: Variant, color: Color = Color.BLACK, width: float = 0.02, opacity: float = 1.0, erase: bool = false, margin: int = 8, pressure: PackedFloat32Array = PackedFloat32Array(), id_override: String = "") -> Dictionary` | 构造挂载于实体表面 UV 坐标（`[-margin/100, 1 + margin/100]`）的手绘笔触（`width ∈ [0.0005, 0.16]`、`opacity ∈ (0.0, 1.0]`、`pressure ∈ [0.05, 1.0]`）。 |
| `make_entity_ink_state(strokes: Array = [], revision: String = "") -> Dictionary` / `validate_entity_ink_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 构造或校验 `comp_entity_ink.gd` 组件状态（与 `scene_box` 互斥）。 |
| `attach_entity_ink(entity_id: String, strokes_or_state: Variant = [], revision: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载 `comp_entity_ink.gd`（别名 `set_entity_ink`；支持传笔触 `Array` 或完整状态 `Dictionary`）。 |

---

## 8. `areas`（空间区域触发层与 `comp_area`）

* **获取**：`builder.areas()` · **模块类型**：可选（`network_version = 3`） · **前置依赖**：`feature_layer_stack`、`feature_edit_mode`、`feature_component_sync`
* **组件路径**：`COMP_AREA_SCRIPT = "res://modules/areas/comp_area.gd"`
* **核心常量与互斥**：`AREA_LAYER_KIND = "area"`、`AREA_SCHEMA = "fus.area.v1"`、`MAX_RADIUS_IN_CELLS = 256.0`、`DEFAULT_FILL_COLOR = Color("#55cda739")`、`DEFAULT_LINE_COLOR = Color("#58cba1d8")`、`CONFLICT_COMPONENT_IDS = ["image_flip", "scene_box"]`。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_area_state(radius_in_cells: float = 1.0, removed: bool = false) -> Dictionary` | 构造 `{"removed": bool, "radius_in_cells": float}`（`<= 256.0`）。 |
| `validate_area_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 校验区域状态与宿主互斥性，返回 `{"ok": bool, "errors": Array[String]}`。 |
| `attach_area(entity_id: String, radius_in_cells: float = 1.0, removed: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 为已有实体挂载 `comp_area.gd`。 |
| `add_area_layer(name: String = "区域", floor_uid: String = "", access: String = "host", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String` | 创建 `"area"` 类型图层（非法 `access` 自动回退为 `"host"`）。 |
| `add_area_entity(source_id: String, name: String, center_src: Vector2, size_src: Vector2, paths_local: Array, radius_in_cells: float = 1.0, removed: bool = false, floor_uid: String = "", layer_uid_override: String = "", parked: bool = false, manual: bool = false, fill_color: Color = DEFAULT_FILL_COLOR, line_color: Color = DEFAULT_LINE_COLOR) -> Dictionary` | 自动定位或创建目标楼层的 `"area"` 图层（显式指定非 `"area"` 图层会拒绝并返回 `target_layer_must_be_area_kind`），校验多边形三角剖分（`3..4096` 顶点、非零面积），创建区域矢量实体并登记到 `WorldBuilder`（挂载组件失败时自动回滚），返回 `{"ok": true, "entity_id", "layer_uid", "floor_uid", "parked", "manual"}`。 |

---

## 9. `entity_notes`（交互式图钉笔记 — 未编目候选模块）

* **获取**：`builder.entity_notes()` · **模块类型**：**未编目候选模块**（`candidate = true`，`status = "uncatalogued_candidate"`）
* **组件路径**：`COMP_ENTITY_NOTE_SCRIPT = "res://scenes/candidates/entity_notes/comp_entity_note.gd"`
* **核心常量**：`SCHEMA_VERSION = 1`、`MAX_TEXT_LENGTH = 32768`、`STATE_FIELDS = ["schema_version", "text", "keep_screen_size", "is_pin"]`。

> **候选模块停放规则与两个 `add_text_pin` 的关键区别**：
> 1. 在 Steam Playtest `v0.0.60–v0.0.62` 客户端中，反序列化未编目候选组件时会自动将其停放（`parked`）；因此本 SDK 的 `attach_note` 与 `attach_entity_note` 默认参数即为 `parked = true`，而 `add_text_pin` 内部强制 `parked = true`。
> 2. **`entity_notes.add_text_pin(...)` 与 `WorldBuilder.add_text_pin(...)` 签名与默认行为不同**：前者默认 `size_src = Vector2(40.0, 40.0)`、强制 `parked = true` 并返回状态 `Dictionary`；后者默认 `size_src = Vector2(48.0, 60.0)`、`parked = false` 并直接返回 `String` (`entity_id`)。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_note_state(text: String, is_pin: bool = true, keep_screen_size: bool = true) -> Dictionary` | 构造 `{"schema_version": 1, "text": text.left(32768), "keep_screen_size": keep_screen_size, "is_pin": is_pin}`。 |
| `validate_note_state(state: Dictionary) -> Dictionary` | 校验字段类型、版本与长度上限（`<= 32768`），返回 `{"ok": bool, "errors": Array[String]}`。 |
| `attach_note(entity_id: String, text: String, is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary` | 为已有实体挂载 `comp_entity_note.gd`，返回 `{"ok": true, "entity_id", "parked", "manual", "status"}` 或失败原因。 |
| `attach_entity_note(entity_id: String, text_or_state: Variant = "", is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary` | 支持直接传文本 `String`/`StringName` 或完整配置 `Dictionary`（含可选 `"parked"`, `"manual"`）。 |
| `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(40.0, 40.0), hidden: bool = false, layer_uid_override: String = "", manual: bool = false) -> Dictionary` | 一键创建无贴图图钉实体并强制以 `parked = true` 挂载 `comp_entity_note.gd`，返回 `{"ok": true, "entity_id", "parked": true, "manual", "status"}` 或 `{"ok": false, "reason": ...}`。 |

> **上一页**：[WorldBuilder 与五大核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) · **下一页**：[玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins)
