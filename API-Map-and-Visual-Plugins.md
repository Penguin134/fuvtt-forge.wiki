# 地图、迷雾光照与视觉插件 SDK

> 本页收录 `fu_sdk v1.3.0` 中 9 个围绕地图空间、视野光照、传送门、网格、矢量绘图与图钉笔记的功能分插件 SDK：8 个常规可选模块（`scene_box`、`portal`、`grid_alignment`、`simple_fog`、`image_flip`、`drag_movement`、`drawing`、`areas`）与 1 个未编目候选模块（`entity_notes`）。

## 通用生命周期与组件停放（`parked` / `manual`）约定

以下全部 9 个分插件 SDK 均通过 `builder.<shortcut>()` 或 `builder.get_plugin_sdk("<id>")` 获取，并共享以下基础协议：

* **通用方法**：
  * `configure(world_builder: RefCounted, module_registry: RefCounted = null, log_bus: RefCounted = null) -> void`：绑定 `WorldBuilder`、模块注册表与日志总线。
  * `is_enabled() -> bool`：查询该模块在当前 `ModuleRegistry` 中是否处于启用状态。
  * `get_availability() -> Dictionary`：返回 `id`、`status`、`enabled`、`policy` 及缺失依赖等诊断状态。
* **策略与 `parked` / `manual` 约束**：
  * 若 `disabled_module_policy == "skip"` 且未启用该可选模块，写入操作将返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<id>"}`（或返回 `""` / `false`）。
  * 在默认值 `"preserve"` 下，若未调用 `builder.set_enabled_modules([...])` 启用对应可选模块，挂载的实体组件会被自动标记为 `parked = true`（停放未激活状态）。
  * 任何组件挂载方法只要传入 `manual = true`，**必须同时传入 `parked = true`**，否则会拒绝并返回 `manual_requires_parked`。

---

## 1. `scene_box`（场景传送盒与 `SceneRepository` v2）

> **模块定位**：管理多场景目录（`SceneRepository` v2）并在地图上放置可跳转的场景传送盒实体。
> **模块分类**：可选模块 · **获取入口**：`builder.scene_box()`（`world_module_key = "scene_box"`，`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_layer_stack`、`feature_component_sync`；与 14 类组件（`SCENE_BOX_CONFLICTS`）及 `entity_type == "map"` / `unit` 互斥。

### 1.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["scene_box"])
var sb_sdk: RefCounted = builder.scene_box()

var tavern_uid: String = sb_sdk.add_scene("酒馆大厅", "1F")
var box_state_res: Dictionary = sb_sdk.make_scene_box_state(tavern_uid, "visited_unlock", "players_allowed")
if not bool(box_state_res.get("ok", false)):
	session.add_warning("构造传送盒状态失败：" + str(box_state_res.get("reason", "unknown")))

var box_id: String = sb_sdk.add_scene_box("box_tavern", "进入酒馆", Vector2(200.0, 200.0), tavern_uid)
var check_res: Dictionary = sb_sdk.validate_scene_repository()
if not bool(check_res.get("ok", false)):
	session.add_warning("场景仓库校验失败：" + str(check_res.get("errors", [])))
```

### 1.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`COMP_SCHEMA_VERSION = 1`、`MAX_SCENES = 64`、`MAX_VIEWERS = 128`、`MAX_VIEWER_KEY_LENGTH = 128`、`MAX_NAME_LENGTH = 96`、`PREVIEW_POLICIES = ["visited_unlock", "always_public", "cover_only"]`、`ENTER_POLICIES = ["players_allowed", "host_only"]`、`DEFAULT_SIDE_WORLD = 96.0`、`MIN_SIDE_WORLD = 72.0`、`MAX_SIDE_WORLD = 256.0`、`DEFAULT_FLOOR_COLOR = Color(0.32, 0.56, 0.44)`。
* **14 类互斥组件（`SCENE_BOX_CONFLICTS`）**：`["unit", "obstacle", "area", "image_flip", "portal", "character_roster_member", "initiative", "resource_pool", "backpack", "drag_speed", "follow", "simple_vision", "simple_light", "entity_ink"]`，且禁止挂载在 `entity_type == "map"`、`entity_type == "unit"` 或 `selectable_in_select_mode == true` 的实体上。

**传送盒组件状态字段（`make_scene_box_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `schema_version` | `int` | `1` | 固定为 `COMP_SCHEMA_VERSION`（`1`）。 |
| `target_scene_uid` | `String` | `""` | 空串 `""` 或 32 位小写十六进制场景 UID。 |
| `preview_policy` | `String` | `"visited_unlock"` | 枚举：`PREVIEW_POLICIES`。 |
| `enter_policy` | `String` | `"players_allowed"` | 枚举：`ENTER_POLICIES`。 |
| `cover_asset` | `String` | `""` | 空串 `""` 或 `asset://<64hex>.(png\|jpg\|jpeg\|webp\|bmp)`；非法会被清空并置 `cover_sanitized = true`。 |
| `seed_from_visual` | `bool` | `false` | 是否从实体外观衍生封面。 |

**`SceneRepository` v2 目录管理与只读查询方法**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `configure_entry_scene(scene_name: String = "主场景", initial_floor_name: String = "", cover_asset: String = "") -> String` | 初始化入口场景与首个楼层，返回 32 位场景 UID 或 `""`。 |
| `add_scene(scene_name: String, initial_floor_name: String = "1F", floor_color: Color = DEFAULT_FLOOR_COLOR, cover_asset: String = "", make_active: bool = true) -> String` | 新增场景并创建初始楼层，返回 `scene_uid` 或 `""`。 |
| `add_floor_to_scene(scene_uid: String, floor_name: String, color: Color = Color(0.28, 0.65, 0.40), make_default: bool = false, make_active: bool = false) -> String` | 向指定场景追加楼层，返回 `floor_uid` 或 `""`。 |
| `move_floor_to_scene(floor_uid: String, target_scene_uid: String, make_default: bool = false) -> bool` | 将楼层迁移到目标场景。 |
| `set_active_scene(scene_uid: String, floor_uid: String = "", mark_host_visited: bool = true) -> bool` | 切换当前激活场景与楼层。 |
| `set_entry_scene(scene_uid: String) -> bool` / `rename_scene(scene_uid: String, new_name: String) -> bool` / `set_scene_default_floor(scene_uid: String, floor_uid: String) -> bool` | 设置入口场景、重命名场景、设置默认楼层。 |
| `set_scene_cover_asset(scene_uid: String, cover_asset: String) -> bool` / `set_scene_host_view(scene_uid: String, camera_pos_src: Vector2, camera_zoom: Vector2 = Vector2.ONE, active_floor_uid: String = "") -> bool` | 设置场景封面资源及主持人视角快照。 |
| `has_scenes_configured() -> bool` / `get_scene_uids() -> Array[String]` / `get_entry_scene_uid() -> String` / `get_active_scene_uid() -> String` | 只读查询场景配置状态与场景 UID 列表。 |
| `get_scene_floors(scene_uid: String = "") -> Array[String]` / `get_scene_floor_uids(scene_uid: String = "") -> Array[String]` / `get_scene_default_floor_uid(scene_uid: String = "") -> String` / `get_scene_for_floor(floor_uid: String = "") -> String` | 只读查询场景与楼层的归属关系。 |
| `get_scene_record(scene_uid: String) -> Dictionary` / `get_world_state() -> Dictionary` | 读取单个场景记录或完整 `SceneRepository` v2 状态字典。 |

**传送盒实体构建、挂载与状态校验方法**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_scene_box_state(target_scene_uid: String, preview_policy: String = "visited_unlock", enter_policy: String = "players_allowed", cover_asset: String = "", seed_from_visual: bool = false) -> Dictionary` | 校验 `target_scene_uid` 与封面引用，返回 `{"ok": true, "cover_asset", "cover_sanitized", "state"}` 或 `{"ok": false, "reason"}`。 |
| `add_scene_box(source_id: String, name: String, center_src: Vector2, target_scene_uid: String, side_cells: float = 1.5, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = [], hidden_from_players: bool = false, locked: bool = false, layer_uid_override: String = "", parked: bool = false, manual: bool = false) -> String` | 创建正方形场景传送盒实体（`side_cells * 64.0` 钳位至 `[72.0, 256.0]`），返回 32 位 `entity_id` 或 `""`。 |
| `attach_scene_box(entity_id: String, target_scene_uid: String, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = [], parked: bool = false, manual: bool = false) -> bool` | 将已有普通物件升级为场景传送盒，宽高方正化至 `[72.0, 256.0]` 并重置 `scale = Vector2.ONE`。 |
| `validate_comp_scene_box_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 校验传送盒组件状态与宿主实体互斥性，返回 `{"ok": bool, "errors": Array[String]}`。 |
| `validate_scene_repository(world: Dictionary = {}) -> Dictionary` | 校验全存档 `SceneRepository` v2 数据完整性，返回 `{"ok": bool, "errors": Array[String]}`。 |

---

## 2. `portal`（同存档双向传送门）

> **模块定位**：为同存档内两个区域实体绑定相同的 `pair_key`，实现双向瞬移配对端点。
> **模块分类**：可选模块 · **获取入口**：`builder.portal()`（`network_version = 1`）
> **前置依赖与互斥**：依赖 `areas`（运行时端点需拥有有效区域图形与激活的区域组件）；与 `scene_box` 互斥。

### 2.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["areas", "portal"])
var areas_sdk: RefCounted = builder.areas()
var portal_sdk: RefCounted = builder.portal()

var rect_poly: Array = [ [Vector2(-40.0, -40.0), Vector2(40.0, -40.0), Vector2(40.0, 40.0), Vector2(-40.0, 40.0)] ]
var a_res: Dictionary = areas_sdk.add_area_entity("gate_a", "传送门A", Vector2(120.0, 120.0), Vector2(80.0, 80.0), rect_poly)
var b_res: Dictionary = areas_sdk.add_area_entity("gate_b", "传送门B", Vector2(640.0, 120.0), Vector2(80.0, 80.0), rect_poly)
var link_res: Dictionary = portal_sdk.link_pair(str(a_res.get("entity_id", "")), str(b_res.get("entity_id", "")), "hall_gate")
if not bool(link_res.get("ok", false)):
	session.add_warning("绑定传送门配对失败：" + str(link_res.get("reason", "unknown")))
```

### 2.2 数据结构与公开方法

**传送门组件状态字段（`make_portal_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `pair_key` | `String` | `""` | 空串 `""`（未配对）或 32 位小写十六进制 UID；传入任意非空标识字符串时 `normalize_pair_key` 会确定性哈希为 32 位 hex。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `is_valid_pair_key(pair_key: Variant) -> bool` | 检验是否为空串 `""` 或合法 32 位小写 hex UID。 |
| `normalize_pair_key(pair_key: String) -> String` | 剥离控制字符与首尾空白；若本身为 32 位 hex 则原样保留，否则哈希为 `("fu_sdk:portal:" + clean).sha256_text().left(32)`。 |
| `make_portal_state(pair_key: String = "") -> Dictionary` | 构造 `{"pair_key": normalize_pair_key(pair_key)}`。 |
| `validate_portal_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 返回 `{"ok": bool, "errors": Array[String]}`（`unknown_portal_key:<k>`、`invalid_pair_key`、`component_conflict_with_scene_box:portal`）。 |
| `attach_portal(entity_id: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 为单个实体挂载传送门组件，成功返回 `{"ok": true, "entity_id", "pair_key", "parked", "manual"}`，失败返回 `{"ok": false, "reason"}`。 |
| `link_pair(entity_a: String, entity_b: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 一步为两个不同实体挂载相同 `pair_key`（`pair_key` 为空时自动按双方 ID 确定性生成）；若 `entity_a == entity_b` 或任一为空返回 `invalid_portal_pair_entities`。 |

---

## 3. `grid_alignment`（方格网格与磁吸对齐）

> **模块定位**：配置桌面方格网格尺寸、偏移、线条样式及棋子磁吸对齐强度。
> **模块分类**：可选模块 · **获取入口**：`builder.grid_alignment()`（`world_module_key = "grid_alignment"`，`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_layer_stack`、`feature_component_sync`；无互斥组件。

### 3.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["grid_alignment"])
var grid_sdk: RefCounted = builder.grid_alignment()

var cfg: Dictionary = grid_sdk.make_config(64.0, true, Vector2(0.0, 0.0), Color(0.5, 0.55, 0.65, 0.7), 1.0, 0.25)
var cfg_res: Dictionary = grid_sdk.configure_grid_alignment(cfg)
if not bool(cfg_res.get("ok", false)):
	session.add_warning("配置网格对齐失败：" + str(cfg_res.get("reason", "unknown")))

var patch_res: Dictionary = grid_sdk.patch_config({"snap_strength": 0.5})
if not bool(patch_res.get("ok", false)):
	session.add_warning("局部更新网格失败：" + str(patch_res.get("reason", "unknown")))
```

### 3.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`SCHEMA = "fus.grid_alignment.config"`、`VERSION = 1`、`MIN_CELL_SIZE = 8.0`、`MAX_CELL_SIZE = 4096.0`、`MAX_OFFSET = 1000000.0`、`MIN_LINE_WIDTH = 0.5`、`MAX_LINE_WIDTH = 4.0`、`EDITABLE_FIELDS = ["cell_size", "offset", "color", "line_width", "snap_enabled", "snap_strength"]`。

**网格配置字典字段（`FIELDS`，共 8 键）**：

| 字段 | GDScript 类型 | 默认值 | 取值范围与约束 |
| :--- | :--- | :--- | :--- |
| `schema` | `String` | `"fus.grid_alignment.config"` | 必填；不可通过 `patch_config` 修改。 |
| `version` | `int` | `1` | 必填；不可通过 `patch_config` 修改。 |
| `cell_size` | `float` | `64.0` | 单格世界尺寸，`[8.0, 4096.0]`。 |
| `offset` | `Array[float]` | `[0.0, 0.0]` | 2 元浮点数组 `[x, y]`，各分量 `[-1000000.0, 1000000.0]`（`set_config`/`patch_config` 支持传入 `Vector2` 自动转换）。 |
| `color` | `Array[float]` | `[0.5, 0.55, 0.65, 0.7]` | 4 元浮点数组 `[r, g, b, a]`，各通道 `[0.0, 1.0]`（`set_config`/`patch_config` 支持传入 `Color`）。 |
| `line_width` | `float` | `1.0` | 网格线宽，`[0.5, 4.0]`。 |
| `snap_enabled` | `bool` | `true` | 是否开启磁吸对齐。 |
| `snap_strength` | `float` | `0.1` | 磁吸强度，`[0.0, 1.0]`。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_config() -> Dictionary` | 返回默认 8 键网格配置字典。 |
| `make_config(cell_size: float = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> Dictionary` | 构造带钳位与标准字段的网格配置字典。 |
| `validate_config(state: Dictionary, allow_empty: bool = true) -> Dictionary` | 严格校验字段类型、协议与范围，返回 `{"ok": bool, "reason": String, ("data": Dictionary)}`。 |
| `configure_grid(cell_size: float = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> Dictionary` | 构造并写入 `world.modules["grid_alignment"]`，返回 `{"ok": true, "config", "enabled", "policy"}`。 |
| `configure_grid_alignment(state_or_cell_size: Variant = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> Dictionary` | 双形态入口：第一参数既可传完整配置 `Dictionary`，也可传数值型 `cell_size`。 |
| `set_config(state: Dictionary) -> Dictionary` / `patch_config(patch: Dictionary) -> Dictionary` / `get_config() -> Dictionary` | 全量写入、局部修补（修改 `schema`/`version` 会报 `grid_config_field_not_editable`）及读取当前配置。 |

---

## 4. `simple_fog`（战争迷雾、视野与点光源）

> **模块定位**：配置房间战争迷雾渲染与探索记忆，并为棋子挂载视野/光源或创建纯环境点光源。
> **模块分类**：可选模块 · **获取入口**：`builder.simple_fog()`（`world_module_key = "simple_fog"`，`network_version = 3`）
> **前置依赖与互斥**：依赖 `feature_obstacle_authoring`、`feature_component_sync`、`feature_edit_mode`；实体组件与 `scene_box` 互斥。

### 4.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["simple_fog"])
var fog_sdk: RefCounted = builder.simple_fog()

var fog_res: Dictionary = fog_sdk.configure_fog({"dm_opacity": 0.35, "history_enabled": true})
if not bool(fog_res.get("ok", false)):
	session.add_warning("配置战争迷雾失败：" + str(fog_res.get("reason", "unknown")))

var hero_id: String = builder.add_token("hero_01", "法师", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var vis_res: Dictionary = fog_sdk.attach_vision(hero_id, 640.0, 360.0, false)
if not bool(vis_res.get("ok", false)):
	session.add_warning("挂载棋子视野失败：" + str(vis_res.get("reason", "unknown")))
```

### 4.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`FOG_CONFIG_VERSION = 2`、`MAX_VIEWERS = 128`、`EFFECT_IDS = [0, 1, 2, 4, 6]`、`SHADOW_FILTERS = [0, 1, 2]`、`MAX_EXPLORATION_COMPRESSED_BYTES = 4 * 1024 * 1024`（`4 MiB`）、`MAX_EXPLORATION_UNCOMPRESSED_BYTES = 64 * 1024 * 1024`（`64 MiB`）。

**迷雾全局配置字段（`default_fog_config` / `world.modules["simple_fog"]`）**：

| 字段 | GDScript 类型 | 默认值 | 取值范围与约束 |
| :--- | :--- | :--- | :--- |
| `version` | `int` | `2` | 固定为 `FOG_CONFIG_VERSION`（`2`）。 |
| `unseen_color` | `Color` | `Color.BLACK` | 未探索区域颜色；**硬性约束：`unseen_color.a == 1.0`**（否则报 `unseen_color_alpha_must_be_one`）。 |
| `visible_tint` | `Color` | `Color.TRANSPARENT` | 当前可见区域着色。 |
| `unseen_effect` | `int` | `0` | 未探索滤镜 ID，须属于 `[0, 1, 2, 4, 6]`。 |
| `visible_effect` | `int` | `0` | 可见区域滤镜 ID，须属于 `[0, 1, 2, 4, 6]`。 |
| `history_enabled` | `bool` | `false` | 是否保留已探索迷雾历史。 |
| `history_color` | `Color` | `Color(0, 0, 0, 0.55)` | 已探索历史区域颜色。 |
| `history_effect` | `int` | `0` | 历史区域滤镜 ID，须属于 `[0, 1, 2, 4, 6]`。 |
| `dm_opacity` | `float` | `0.30` | 主持人视角迷雾不透明度，`[0.01, 1.0]`。 |
| `vision_threshold` | `float` | `0.5` | 视野判定阈值，`[0.0, 1.0]`。 |
| `vision_feather` | `float` | `0.04` | 视野边缘羽化，`[0.0, 0.5]`。 |
| `shadow_filter` | `int` | `0` | 阴影过滤模式，须属于 `[0, 1, 2]`。 |
| `shadow_smooth` | `float` | `0.0` | 阴影平滑半径，`[0.0, 16.0]`。 |
| `hide_unseen_entities` | `bool` | `true` | 是否对玩家隐藏未进入视野的实体。 |
| `exploration` | `PackedByteArray` | *（可选省略）* | 若非空，须为 `9 B .. 4 MiB`、以 `"SFH2"`（`0x53 0x46 0x48 0x32`）开头且小端原始解压长度在 `[1, 64 MiB]` 的二进制块。 |

**棋子视野 / 光源组件状态字段（`make_vision_state` / `make_light_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `bool` | `true` | 是否启用该视野或光源。 |
| `requires_light` | `bool` | `false` | 是否需要外部光照才可见（光源组件恒为 `false`）。 |
| `radius` | `float` | `640.0` | 世界单位半径（`64.0 = 1` 格），须为有限浮点数且 `>= 0.0`。 |
| `view_angle` | `float` | `360.0` | 扇形张角（度），`[0.0, 360.0]`。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_fog_config() -> Dictionary` / `coerce_color(raw: Variant, fallback: Color = Color.BLACK) -> Dictionary` | 返回 14 键默认配置；解析多种颜色输入为 `{"ok": bool, "color": Color}`。 |
| `is_valid_exploration_bytes(blob: Variant) -> bool` | 校验已探索区域 `"SFH2"` 压缩块格式与解压大小上限。 |
| `validate_fog_config(state: Dictionary, coerce_inputs: bool = true) -> Dictionary` | 校验全部迷雾参数，返回 `{"ok": bool, "data": Dictionary, ("reason": String)}`。 |
| `make_fog_config(overrides: Dictionary = {}, exploration: PackedByteArray = PackedByteArray()) -> Dictionary` | 合并默认值与覆盖字典构造迷雾配置。 |
| `configure_fog(overrides: Dictionary = {}, exploration: PackedByteArray = PackedByteArray()) -> Dictionary` | 校验并写入 `world.modules["simple_fog"]`（校验键类型与循环引用，拦截 `fog_config_too_deep` / `unknown_fog_config_key_type` 等）。 |
| `get_fog_config() -> Dictionary` | 读取当前世界保存的迷雾配置字典。 |
| `make_vision_state(radius: float = 640.0, view_angle_deg: float = 360.0, requires_light: bool = false, enabled: bool = true) -> Dictionary` / `make_light_state(radius: float = 640.0, view_angle_deg: float = 360.0, enabled: bool = true) -> Dictionary` | 构造视野或光源组件状态字典。 |
| `validate_vision_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` / `validate_light_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 校验视野/光源字段范围及与 `scene_box` 的互斥性。 |
| `attach_vision(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, requires_light: bool = false, enabled: bool = true, parked: bool = false, manual: bool = false) -> Dictionary` | 为棋子挂载视野组件，返回 `{"ok": true, "entity_id", "parked", "manual"}` 或失败字典。 |
| `attach_light(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, enabled: bool = true, parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载光源组件，返回 `{"ok": true, "entity_id", "parked", "manual"}` 或失败字典。 |
| `add_point_light(source_id: String, center_src: Vector2, radius_world: float, view_angle_deg: float = 360.0, name: String = "Light", hidden: bool = false, enabled: bool = true, size_src: Vector2 = Vector2(32.0, 32.0), layer_uid_override: String = "", parked: bool = false, manual: bool = false) -> String` | 创建无贴图静态物件、抑制默认占位框并挂载光源组件，返回 `entity_id` 或 `""`。 |

---

## 5. `image_flip`（实体水平与垂直镜像翻转）

> **模块定位**：为贴图实体或棋子设置水平/垂直镜像翻转状态。
> **模块分类**：可选模块 · **获取入口**：`builder.image_flip()`（`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_component_sync`；与 `["obstacle", "area", "scene_box"]` 及墙体/门窗/区域矢量实体互斥。

### 5.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["image_flip"])
var flip_sdk: RefCounted = builder.image_flip()

var statue_id: String = builder.add_object_sprite("statue_1", "石像", Vector2(300.0, 300.0), Vector2(128.0, 128.0), "")
var flip_state: Dictionary = flip_sdk.make_flip_state(true, false)
var check_res: Dictionary = flip_sdk.validate_flip_state(flip_state, builder.get_entity(statue_id))
if not bool(check_res.get("ok", false)):
	session.add_warning("镜像翻转校验失败：" + str(check_res.get("errors", [])))
var flip_res: Dictionary = flip_sdk.attach_image_flip(statue_id, flip_state)
if not bool(flip_res.get("ok", false)):
	session.add_warning("挂载镜像翻转失败：" + str(flip_res.get("reason", "unknown")))
```

### 5.2 数据结构与公开方法

* **互斥约束**：`CONFLICT_COMPONENT_IDS = ["obstacle", "area", "scene_box"]`（同时检查实体矢量图形 `visual.vector_drawing.source.kind` 是否为墙体/门窗或区域类型），冲突时返回 `component_conflict_with_image_flip:<cid>`。

**镜像组件状态字段（`make_flip_state`）**：

| 字段 | GDScript 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `horizontal` | `bool` | `false` | 是否水平镜像翻转。 |
| `vertical` | `bool` | `false` | 是否垂直镜像翻转。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_flip_state(horizontal: bool = false, vertical: bool = false) -> Dictionary` | 构造 `{"horizontal": horizontal, "vertical": vertical}`。 |
| `validate_flip_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 返回 `{"ok": bool, "errors": Array[String]}`。 |
| `set_flip(entity_id: String, horizontal: bool = false, vertical: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 挂载镜像组件（别名 `attach_flip`），返回 `{"ok": true, "entity_id", "horizontal", "vertical", "parked", "manual"}` 或 `{"ok": false, "reason"}`。 |
| `attach_image_flip(entity_id: String, horizontal_or_state: Variant = false, vertical: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 支持传入 `bool` 参数或 `{"horizontal", "vertical", "parked", "manual"}` 配置字典（别名 `set_image_flip`）。 |

---

## 6. `drag_movement`（拖拽移动与单位速度）

> **模块定位**：配置全局默认拖拽移动速度（v2），并为单个实体设置专属移动速度组件。
> **模块分类**：可选模块 · **获取入口**：`builder.drag_movement()`（`world_module_key = "drag_movement"`，`network_version = 3`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_component_sync`、`feature_obstacle_authoring`；实体速度组件与 `scene_box` 互斥。

### 6.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["drag_movement"])
var drag_sdk: RefCounted = builder.drag_movement()

var world_cfg: Dictionary = drag_sdk.make_world_config(64.0)
var cfg_res: Dictionary = drag_sdk.configure_drag_movement(world_cfg)
if not bool(cfg_res.get("ok", false)):
	session.add_warning("配置全局拖拽速度失败：" + str(cfg_res.get("reason", "unknown")))

var hero_id: String = builder.add_token("hero_01", "游侠", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var spd_res: Dictionary = drag_sdk.set_entity_speed(hero_id, 96.0)
if not bool(spd_res.get("ok", false)):
	session.add_warning("设置棋子拖拽速度失败：" + str(spd_res.get("reason", "unknown")))
```

### 6.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`STATE_VERSION = 2`、`DEFAULT_SPEED = 64.0`（世界单位/秒）、`V1_LEGACY_DEFAULT_SPEED = 256.0`（构建 v2 配置时会自动将遗留默认值 `256.0` 升级为 `64.0`）。

**数据结构字段表**：

| 所属配置 | 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| 世界配置 (`world.modules["drag_movement"]`) | `version` | `int` | `2` | 传入 `1` 且 `speed == 256.0` 时自动升级为 `version: 2, speed: 64.0`。 |
| 世界配置 (`world.modules["drag_movement"]`) | `speed` | `float` | `64.0` | 非负有限浮点数（世界单位/秒）。 |
| 实体速度组件 (`make_speed_state`) | `speed` | `float` | `64.0` | 严格要求为非负有限 `float`；与 `scene_box` 互斥。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_world_config() -> Dictionary` / `make_world_config(speed: float = DEFAULT_SPEED, version: int = STATE_VERSION) -> Dictionary` | 返回或构造 `{"version": 2, "speed": float}`。 |
| `validate_world_config(state: Dictionary) -> Dictionary` | 校验世界级默认移动速度配置，返回 `{"ok": bool, "data": Dictionary, "reason": String}`。 |
| `configure_default_speed(speed: float = DEFAULT_SPEED, version: int = STATE_VERSION) -> Dictionary` / `configure_drag_movement(state_or_speed: Variant = DEFAULT_SPEED, version: int = STATE_VERSION) -> Dictionary` / `get_world_config() -> Dictionary` | 写入或读取 `world.modules["drag_movement"]`（`configure_drag_movement` 支持传配置字典或 `speed` 数值）。 |
| `make_speed_state(speed: float = DEFAULT_SPEED) -> Dictionary` / `validate_speed_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 构造或校验实体级速度组件状态 `{"speed": float}`。 |
| `set_entity_speed(entity_id: String, speed: float = DEFAULT_SPEED, parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载拖拽速度组件（别名 `attach_drag_speed`），返回 `{"ok": true, "entity_id", "speed", "parked", "manual"}` 或失败字典。 |

---

## 7. `drawing`（世界画笔、文本墨水与实体手绘）

> **模块定位**：向桌面或屏幕空间写入矢量笔触与文本标注，或在实体表面附加 UV 局部涂鸦。
> **模块分类**：可选模块 · **获取入口**：`builder.drawing()`（`world_module_key = "drawing"`，`floor_content_records = "strokes"`，`network_version = 10`）
> **前置依赖与互斥**：依赖 `feature_layer_stack`、`feature_edit_mode`、`feature_component_sync`；实体涂鸦组件与 `scene_box` 互斥。

### 7.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["drawing"])
var drawing_sdk: RefCounted = builder.drawing()

var floor_uid: String = builder.get_active_floor_uid()
# 注意：drawing 在 coords == "world" 下要求传入已换算的世界坐标，必须先调 builder.to_world_pos(...)
var p0_world: Vector2 = builder.to_world_pos(Vector2(300.0, 300.0))
var p1_world: Vector2 = builder.to_world_pos(Vector2(750.0, 600.0))
var arrow_stroke: Dictionary = drawing_sdk.make_stroke_item(
	floor_uid, [p0_world, p1_world], Color(0.9, 0.2, 0.2, 1.0), 6.0, "arrow"
)
var stroke_res: Dictionary = drawing_sdk.add_world_stroke(arrow_stroke)
if not bool(stroke_res.get("ok", false)):
	session.add_warning("写入世界画笔失败：" + str(stroke_res.get("reason", "unknown")))
```

### 7.2 坐标体系与核心常量

> **重要坐标提醒（防止画笔偏离地图）**：
> * **与 `WorldBuilder` 的 `_src` 源坐标不同**：`drawing.make_stroke_item(..., coords="world")` 与 `drawing.make_text_item(..., coords="world")` 期望传入的是**已经换算后的世界坐标**，**注意请不要直接传入未换算的源图 `_src` 像素坐标**；如果你手头是源图坐标 `pt_src: Vector2`，**请先调用 `builder.to_world_pos(pt_src)` 进行换算**；同时 `floor` 须为合法 32 位小写十六进制 `floor_uid`，且点坐标满足 `maxf(absf(pt.x), absf(pt.y)) <= 10000000.0`。
> * **屏幕空间坐标（`coords == "screen"`）**：`floor` 会被强制置为 `""`（若非空会校验失败），且所有点坐标的 `x`、`y` 分量均须归一化在 `[0.0, 1.0]` 区间内。

* **工具与枚举常量**：
  * `TOOLS`（25 种）：`["round", "marker", "soft", "ink", "pencil", "chalk", "spray", "dry", "line", "arrow", "box", "ellipse", "polyline", "polygon", "bezier", "freepath", "dynamic", "multi", "calligraphy", "panel", "text", "gradient", "enclose", "reference", "clone"]`（其中 `TWO_POINTS_TOOLS = ["line", "arrow", "box", "ellipse", "panel", "gradient", "reference"]` 最多允许 2 个点，`bezier` 最多 4 个点，`text` 固定 1 个点）。
  * `COORDS = ["world", "screen"]`、`LIFE_VALUES = [0, 3, 5, 10, 30]`（持久存档要求 `life == 0` 且 `order >= 1`）、`BLEND_MODES = ["multiply", "add", "subtract"]`、`TEXT_FONTS = ["sans", "zhuokai"]`（默认 `"zhuokai"`，字号 `MIN_TEXT_SIZE = 12` .. `MAX_TEXT_SIZE = 256`，默认 `DEFAULT_TEXT_SIZE = 42`）。
* **世界级与实体手绘配额常量**：
  * 世界画布上限：`MAX_SAMPLES = 2048`、`MAX_STAMP_SAMPLES = 384`、`MAX_STROKES = 4096`、`MAX_TEXT_ITEMS = 1024`、`MAX_TEXT_LENGTH = 1024`、`MAX_SAMPLES_TOTAL = 120000`。
  * 实体手绘上限：`ENTITY_INK_MAX_STROKES = 256`、`ENTITY_INK_MAX_POINTS = 1536`、`ENTITY_INK_MAX_TOTAL = 16000`、`ENTITY_INK_MAX_PATCH_TOTAL = 8 * 1024 * 1024`（`8 MiB`）、`ENTITY_INK_MAX_PATCH_BYTES = 1024 * 1024 * 4 + 65536`（`4 MiB + 65536`）、`ENTITY_INK_MAX_MARGIN = 25`（默认 `ENTITY_INK_DEFAULT_MARGIN = 8`）、`ENTITY_INK_MIN_WIDTH = 0.0005`、`ENTITY_INK_MAX_WIDTH = 0.16`。

### 7.3 世界笔触 / 文本、`extras`、`clip` 与实体手绘数据结构

**世界笔触 / 文本基础字段（`make_stroke_item` / `make_text_item` 返回结构）**：

| 字段 | GDScript 类型 | 默认值 / 规则 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | 自动 SHA-256 前 32 位 | 32 位小写十六进制 UID。 |
| `floor` | `String` | `floor_uid` 或 `""` | `coords == "world"` 时须为 32 位 hex `floor_uid`；`coords == "screen"` 时强制为 `""`。 |
| `coords` | `String` | `"world"` | 枚举：`"world"`、`"screen"`。 |
| `tool` | `String` | `"round"` / `"text"` | 枚举：`TOOLS`（`make_stroke_item` 传 `"text"` 会回落为 `"round"`；文本请用 `make_text_item`）。 |
| `points` | `PackedVector2Array` | 必填 | `1..2048` 点（`text` 为 1 点，`TWO_POINTS_TOOLS` `<= 2` 点，`bezier` `<= 4` 点，`clone` `<= 384` 点）；`world` 坐标须先经 `builder.to_world_pos` 换算且 `|x|,|y| <= 1e7`，`screen` 坐标须在 `[0.0, 1.0]`。 |
| `pressure` | `PackedFloat32Array` | 全 `1.0` | 长度必须与 `points` 一致，每个值 `[0.05, 1.0]`。 |
| `color` | `Color` | `Color.BLACK` | RGBA 各通道须位于 `[0.0, 1.0]`。 |
| `width` | `float` | `6.0` | `[1.0, 128.0]`（文本条目为 `clampf(float(font_size), 1.0, 128.0)`）。 |
| `opacity` | `float` | `1.0` | `[0.02, 1.0]`。 |
| `hardness` | `float` | `1.0` | `[0.05, 1.0]`。 |
| `filled` | `bool` | `false` | 是否填充封闭图形。 |
| `life` | `int` | `0` | 枚举 `[0, 3, 5, 10, 30]`；持久化世界笔触强制要求 `life == 0`。 |
| `owner` | `String` | `"host"` | 长度 `<= 128`。 |
| `order` | `int` | `1` | 持久笔触须为 `[1, 0x7fffffff]` 整数。 |
| `text` / `font` / `font_size` | `String` / `String` / `int` | `font="zhuokai"`, `font_size=42` | 仅 `tool == "text"` 使用：`text` 去空白后非空且 `<= 1024` 字；`font` 须在 `["sans", "zhuokai"]`；`font_size ∈ [12, 256]`。 |

**`make_stroke_item(..., extras: Dictionary)` 支持的全部 11 个键（`validate_ink_row` 白名单）**：

| `extras` 键名 | GDScript 类型 | 适用工具与约束说明 |
| :--- | :--- | :--- |
| `blend` | `String` | 枚举：`["multiply", "add", "subtract"]`；**`tool == "clone"` 禁止使用**（`make_text_item` 亦可通过 `blend` 参数传入）。 |
| `affine` | `Transform2D` | 有限仿射矩阵（可用 `make_text_transform` 构造），要求 `absf(det) >= 0.000001` 且 `x`/`y`/`origin` 向量长度 `<= 20000000.0`；**`tool == "clone"` 禁止使用**。 |
| `clip` | `Rect2` | 裁剪矩形，**必须满足 `clip is Rect2 and clip.is_finite() and clip.has_area()`**（宽高均须大于 0）；**`tool == "clone"` 禁止使用**。 |
| `secondary` | `Color` | 副颜色（RGBA 各通道 `[0.0, 1.0]`）；**`tool` 为 `"gradient"` 或 `"panel"` 时必填**。 |
| `width_profile` | `bool` | 若出现则必须严格等于 `true`；**仅限 `tool` 为 `"round"` 或 `"clone"` 时允许**。 |
| `cuts` | `Array[Dictionary]` | 长度 `1..64`；每项必须包含 `"segments": PackedVector2Array`，且所有项 `segments` 点数之和 `<= 4096`。 |
| `hints` | `Array` | 长度 `<= 32`；**仅限 `tool == "reference"` 时允许**。 |
| `image` | `PackedByteArray` | 图像字节块；`tool == "reference"` 时**必填且长度须在 `33..18000` 字节**；`tool == "clone"` 且无 `stamp_ref` 时**必填**。 |
| `stamp_rect` | `Rect2` | 印章源矩形，必须有限、`has_area()` 且 `position.length() <= 30000000.0`、`size.length() <= 30000000.0`；**`tool == "clone"` 时必填**。 |
| `stamp_ref` | `Variant` | 仅用于 `tool == "clone"`，若存在则必须与 `stamp_bytes` 成对出现。 |
| `stamp_bytes` | `Variant` | 仅用于 `tool == "clone"`，与 `stamp_ref` 成对使用。 |

> **`make_text_item` 的 `clip` 参数格式**：默认值为 `null`；仅当传入 `Rect2` 时才会写入文本条目，且必须满足 `clip.is_finite()` 与 `clip.has_area()`（宽高为正有限数值），否则会触发 `drawing_stroke_invalid_clip`；同样禁止用于 `tool == "clone"`。

**实体手绘组件（`comp_entity_ink` / `make_entity_stroke`）数据结构**：

| 结构 | 字段 | GDScript 类型 | 范围与说明 |
| :--- | :--- | :--- | :--- |
| 组件状态 (`make_entity_ink_state`) | `strokes` | `Array[Dictionary]` | 最多 `256` 条笔触，总点数 `<= 16000`。 |
| 组件状态 (`make_entity_ink_state`) | `revision` | `String` | `""` 或 32 位小写十六进制 UID。 |
| 单条表面笔触 (`make_entity_stroke`) | `id` | `String` | 32 位小写十六进制 UID。 |
| 单条表面笔触 (`make_entity_stroke`) | `erase` | `bool` | 是否为擦除笔触。 |
| 单条表面笔触 (`make_entity_stroke`) | `color` | `Color` | RGBA 各通道 `[0.0, 1.0]`。 |
| 单条表面笔触 (`make_entity_stroke`) | `width` | `float` | 归一化线宽，`[0.0005, 0.16]`。 |
| 单条表面笔触 (`make_entity_stroke`) | `opacity` | `float` | `(0.0, 1.0]`。 |
| 单条表面笔触 (`make_entity_stroke`) | `points` | `PackedVector2Array` | `1..1536` 点；实体表面局部 UV 坐标，范围 `[-margin / 100.0, 1.0 + margin / 100.0]`。 |
| 单条表面笔触 (`make_entity_stroke`) | `margin` | `int` | 外扩边距百分比，`[0, 25]`（默认 `8`）。 |
| 单条表面笔触 (`make_entity_stroke`) | `pressure` | `PackedFloat32Array` | *（可选）* 长度等于 `points.size()`，各元素 `[0.05, 1.0]`。 |

### 7.4 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_text_transform(origin_offset: Vector2 = Vector2.ZERO, rotation_rad: float = 0.0, scale_vec: Vector2 = Vector2.ONE) -> Transform2D` | 构造可安全通过 `validate_ink_row` 校验的非奇异仿射矩阵。 |
| `make_stroke_item(floor_uid: String, points: Variant, color: Color = Color.BLACK, width: float = 6.0, tool: String = "round", coords: String = "world", order: int = 1, owner: String = "host", opacity: float = 1.0, hardness: float = 1.0, filled: bool = false, pressure: PackedFloat32Array = PackedFloat32Array(), id_override: String = "", extras: Dictionary = {}) -> Dictionary` | 构造世界画笔笔触记录（注意 `coords == "world"` 须传世界坐标）。 |
| `make_text_item(floor_uid: String, position: Vector2, text: String, color: Color = Color.BLACK, font: String = DEFAULT_TEXT_FONT, font_size: int = DEFAULT_TEXT_SIZE, affine: Transform2D = Transform2D.IDENTITY, coords: String = "world", order: int = 1, owner: String = "host", opacity: float = 1.0, id_override: String = "", blend: String = "", clip: Variant = null) -> Dictionary` | 构造世界文本墨水条目（支持 `Transform2D`、`blend` 与 `Rect2` 裁剪区 `clip`）。 |
| `validate_ink_row(row: Variant, require_persistent: bool = true) -> Dictionary` / `make_world_drawing_state(strokes: Array = [], visible: bool = true) -> Dictionary` / `validate_world_drawing_state(state: Dictionary) -> Dictionary` | 校验单条笔触/文本、构建并校验完整世界绘图状态字典。 |
| `configure_world_drawing(strokes: Array = [], visible: bool = true) -> Dictionary` / `configure_drawing(state_or_strokes: Variant = [], visible: bool = true) -> Dictionary` / `get_world_drawing_state() -> Dictionary` | 覆盖写入或读取 `world.modules["drawing"]`。 |
| `add_world_stroke(stroke: Dictionary) -> Dictionary` / `add_world_text(text_item: Dictionary) -> Dictionary` | 增量追加世界笔触或文本条目（自动分配递增 `order` 并去重 `id`），返回 `{"ok": true, "id", "order", "strokes_total"}` 或失败字典。 |
| `make_entity_stroke(points: Variant, color: Color = Color.BLACK, width: float = 0.02, opacity: float = 1.0, erase: bool = false, margin: int = ENTITY_INK_DEFAULT_MARGIN, pressure: PackedFloat32Array = PackedFloat32Array(), id_override: String = "") -> Dictionary` | 构造挂载于实体表面 UV 坐标的手绘笔触。 |
| `make_entity_ink_state(strokes: Array = [], revision: String = "") -> Dictionary` / `validate_entity_ink_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 构造或校验实体涂鸦组件状态。 |
| `attach_entity_ink(entity_id: String, strokes_or_state: Variant = [], revision: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载表面涂鸦组件（别名 `set_entity_ink`；支持传笔触 `Array` 或完整状态 `Dictionary`）。 |

---

## 8. `areas`（空间区域触发层与区域组件）

> **模块定位**：创建 `"area"` 专属图层与 `fus.area.v1` 多边形区域实体，或为已有实体挂载区域光环半径。
> **模块分类**：可选模块 · **获取入口**：`builder.areas()`（`network_version = 3`）
> **前置依赖与互斥**：依赖 `feature_layer_stack`、`feature_edit_mode`、`feature_component_sync`；与 `["image_flip", "scene_box"]` 互斥。

### 8.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["areas"])
var areas_sdk: RefCounted = builder.areas()

var trap_poly: Array = [ [Vector2(-80.0, -80.0), Vector2(80.0, -80.0), Vector2(80.0, 80.0), Vector2(-80.0, 80.0)] ]
var area_res: Dictionary = areas_sdk.add_area_entity(
	"trap_fire", "火焰陷阱区", Vector2(400.0, 400.0), Vector2(160.0, 160.0), trap_poly, 2.0
)
if not bool(area_res.get("ok", false)):
	session.add_warning("创建空间区域失败：" + str(area_res.get("reason", "unknown")))
```

### 8.2 核心常量、数据结构与公开方法

* **业务常量**：`AREA_LAYER_KIND = "area"`、`AREA_SCHEMA = "fus.area.v1"`、`MAX_RADIUS_IN_CELLS = 256.0`、`DEFAULT_FILL_COLOR = Color("#55cda739")`、`DEFAULT_LINE_COLOR = Color("#58cba1d8")`、`CONFLICT_COMPONENT_IDS = ["image_flip", "scene_box"]`。

**区域组件状态字段（`make_area_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `removed` | `bool` | `false` | 区域是否处于已移除/失效标记状态。 |
| `radius_in_cells` | `float` | `1.0` | 区域半径（格），要求有限浮点数且 `0.0 < radius_in_cells <= 256.0`。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_area_state(radius_in_cells: float = 1.0, removed: bool = false) -> Dictionary` | 构造 `{"removed": bool, "radius_in_cells": float}`。 |
| `validate_area_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary` | 校验区域状态与宿主互斥性，返回 `{"ok": bool, "errors": Array[String]}`。 |
| `attach_area(entity_id: String, radius_in_cells: float = 1.0, removed: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 为已有实体挂载区域组件，返回 `{"ok": true, "entity_id", "radius_in_cells", "removed", "parked", "manual"}` 或失败字典。 |
| `add_area_layer(name: String = "区域", floor_uid: String = "", access: String = "host", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String` | 创建 `"area"` 类型图层（非法 `access` 自动回退为 `"host"`），返回 `layer_uid` 或 `""`。 |
| `add_area_entity(source_id: String, name: String, center_src: Vector2, size_src: Vector2, paths_local: Array, radius_in_cells: float = 1.0, removed: bool = false, floor_uid: String = "", layer_uid_override: String = "", parked: bool = false, manual: bool = false, fill_color: Color = DEFAULT_FILL_COLOR, line_color: Color = DEFAULT_LINE_COLOR) -> Dictionary` | 自动定位或创建目标楼层的 `"area"` 图层（显式指定非 `"area"` 图层会拒绝并返回 `target_layer_must_be_area_kind`），校验多边形三角剖分（`3..4096` 顶点、非零面积），创建区域矢量实体并挂载组件，返回 `{"ok": true, "entity_id", "layer_uid", "floor_uid", "parked", "manual"}`。 |

---

## 9. `entity_notes`（交互式图钉笔记 — 未编目候选模块）

> **模块定位**：为地图实体附加文本笔记，或在地图上快速放置交互式文本图钉。
> **模块分类**：**未编目候选模块**（`status = "uncatalogued_candidate"`，现役客户端加载时自动停放） · **获取入口**：`builder.entity_notes()`
> **前置依赖与互斥**：无前置模块依赖；无硬性互斥组件，但 `add_text_pin` 强制以 `parked = true` 挂载。

### 9.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["entity_notes"])
var notes_sdk: RefCounted = builder.entity_notes()

var note_state: Dictionary = notes_sdk.make_note_state("密室开关位于壁炉左侧", true, true)
var check_res: Dictionary = notes_sdk.validate_note_state(note_state)
if not bool(check_res.get("ok", false)):
	session.add_warning("笔记状态校验失败：" + str(check_res.get("errors", [])))

var pin_res: Dictionary = notes_sdk.add_text_pin("pin_secret", str(note_state["text"]), Vector2(500.0, 350.0), "密室提示")
if not bool(pin_res.get("ok", false)):
	session.add_warning("创建图钉笔记失败：" + str(pin_res.get("reason", "unknown")))
```

### 9.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`SCHEMA_VERSION = 1`、`MAX_TEXT_LENGTH = 32768`、`STATE_FIELDS = ["schema_version", "text", "keep_screen_size", "is_pin"]`。

> **候选模块停放规则与两个 `add_text_pin` 的关键区别**：
> 1. 在 Steam Playtest 客户端中，反序列化未编目候选组件时会自动将其停放（`parked`）；因此本 SDK 的 `attach_note` 与 `attach_entity_note` 默认参数即为 `parked = true`，而 `add_text_pin` 内部强制 `parked = true`。
> 2. **`entity_notes.add_text_pin(...)` 与 `WorldBuilder.add_text_pin(...)` 签名与默认行为不同**：前者默认 `size_src = Vector2(40.0, 40.0)`、强制 `parked = true` 并返回状态 `Dictionary`；后者默认 `size_src = Vector2(48.0, 60.0)`、`parked = false` 并直接返回 `String` (`entity_id`)。

**笔记组件状态字段（`make_note_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `schema_version` | `int` | `1` | 固定为 `1`。 |
| `text` | `String` | `""` | 笔记正文；剔除 NUL 字节并截断至最多 `32768` 字符。 |
| `keep_screen_size` | `bool` | `true` | 是否在镜头缩放时保持屏幕像素大小不变。 |
| `is_pin` | `bool` | `true` | 是否以图钉形态显示。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `make_note_state(text: String, is_pin: bool = true, keep_screen_size: bool = true) -> Dictionary` | 构造 4 键标准笔记组件状态字典。 |
| `validate_note_state(state: Dictionary) -> Dictionary` | 校验字段名、类型、版本与长度上限（`<= 32768`），返回 `{"ok": bool, "errors": Array[String]}`。 |
| `attach_note(entity_id: String, text: String, is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary` | 为已有实体挂载图钉笔记组件，返回 `{"ok": true, "entity_id", "parked", "manual", "status"}` 或失败字典。 |
| `attach_entity_note(entity_id: String, text_or_state: Variant = "", is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary` | 支持直接传文本 `String`/`StringName` 或完整配置 `Dictionary`（含可选 `"parked"`, `"manual"`）。 |
| `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(40.0, 40.0), hidden: bool = false, layer_uid_override: String = "", manual: bool = false) -> Dictionary` | 创建无贴图图钉实体并强制以 `parked = true` 挂载笔记组件，返回 `{"ok": true, "entity_id", "parked": true, "manual", "status"}` 或 `{"ok": false, "reason"}`。 |

---

上一页: [扩展子模块 API](API-Extension-Modules) | 下一页: [玩法与规则插件 SDK](API-Gameplay-Plugins)
