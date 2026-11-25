# `WorldBuilder` 世界构建器与五大核心插件 SDK

> 本页收录 `WorldBuilder` 的全部核心方法（初始化、实体查询、模块启用治理、两阶段流式预览、楼层与图层、多场景分区、实体创建、障碍物、通用/停放组件挂载与 `world.modules` 扩展持久化），以及 5 个核心模块配套 SDK（`feature_edit_mode`、`feature_floor_system`、`feature_layer_stack`、`feature_obstacle_authoring`、`feature_entity_library`）。

## 概述与 23 个插件快捷入口总表

通过 `sdk.create_world_builder(session, source_units_per_cell)` 创建。除直接调用 `WorldBuilder` 核心方法外，还可通过 `builder.get_plugin_sdk(module_id)` 或以下 **23 个无参快捷访问器**获取各功能模块专属 SDK（全部实例缓存在构建器内，并通过 `WeakRef` 防止内存循环引用）：

| 所属分类 | 快捷访问器与规范模块 ID | 详细文档位置 |
| :--- | :--- | :--- |
| **5 个核心模块** | `edit_mode()` (`feature_edit_mode`)、`floor_system()` (`feature_floor_system`)、`layer_stack()` (`feature_layer_stack`)、`obstacle_authoring()` (`feature_obstacle_authoring`)、`entity_library()` (`feature_entity_library`) | 本页第 3、5、6 节 |
| **9 个地图与视觉模块** | `scene_box()`、`portal()`、`grid_alignment()`、`simple_fog()`、`image_flip()`、`drag_movement()`、`drawing()`、`areas()`、`entity_notes()`（候选） | [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| **9 个玩法与规则模块** | `checklist()`、`resource_pool()`、`character_roster()`、`backpack()`、`follow()`、`candidate_initiative()`、`dice()`、`campaign_time()`（Playtest 阻塞）、`dnd_opportunity()`（Playtest 阻塞） | [玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins) |

## 1. 世界初始化、实体查询、模块治理与结果输出

### 1.1 初始化、坐标换算与实体查询

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `setup(session: ImportSession, source_units_per_cell: float = 150.0) -> Dictionary` | 初始化空白世界、初始楼层（`"1F"`）与默认三图层，按 `64.0 / max(0.0001, source_units_per_cell)` 计算缩放比。若已写入实体再重复调用会拒绝并返回 `{"ok": false, "reason": "world_builder_already_has_entities"}`。 | `{"ok": true}` 或 `{"ok": false, "reason": String}` |
| `is_ready() -> bool` / `get_setup_result() -> Dictionary` | 检查世界是否已就绪；未就绪时可直接 `return builder.get_setup_result()`。 | `bool` / `Dictionary` |
| `get_source_to_world_scale() -> float` / `to_world_pos(pos_src: Vector2) -> Vector2` | 读取缩放系数（如 `100.0 -> 0.64`）；将源坐标换算为世界坐标（`NaN`/`Inf` 自动归零）。 | `float` / `Vector2` |
| `get_world() -> Dictionary` | 获取底层 `fus.practice.world` (v3) 原始字典引用（仅限高级调试）。 | `Dictionary` |
| `get_entity(entity_id: String) -> Dictionary` | 基于 `O(1)` 哈希索引按 `entity_id` 查询已写入实体字典（带线性兜底；未找到返回 `{}`）。 | `Dictionary` |
| `get_entity_count() -> int` | 返回当前世界已登记的实体总数。 | `int` |
| `register_external_entity(entity: Dictionary) -> void` | 由扩展插件（如 `areas.add_area_entity`）向构建器索引登记外部构造的实体，并同步递增计数与触发流式预览回调。 | `void` |
| `get_adapter() -> RefCounted` / `get_session() -> ImportSession` | 获取当前绑定的适配器实例或导入会话对象。 | `RefCounted` / `ImportSession` |
| `build_result(source_record_count: int = 0, merged_wall_count: int = 0) -> Dictionary` | 在 `prepare_import()` 末尾汇总实体数、唯一贴图数并生成标准存档输出字典。 | `{"ok": true, "world": Dictionary, "counts": {"entities", "assets", "source_records", "merged_walls"}}` |

### 1.2 日志总线与原生模块启用治理

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `get_logger() -> RefCounted` / `get_module_registry() -> RefCounted` | 获取当前世界构建器共享的 `LogBus` 与 `ModuleRegistry` 实例（详见 [结构化日志与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry)）。 | `LogBus` / `ModuleRegistry` |
| `set_enabled_modules(ids: Array) -> void` | 显式声明本导入世界启用的可选模块列表（如 `["simple_fog", "grid_alignment"]`），避免触发 `"preserve"` 策略警告。 | `void` |
| `set_module_enabled(module_id: String, enabled: bool) -> bool` | 单独开启或关闭某个可选目录模块（不可关闭核心模块，不可强制开启候选模块）。 | `bool` |
| `is_module_enabled(module_id: String) -> bool` | 查询模块当前是否可用（综合检查是否被阻塞及前置依赖是否满足）。 | `bool` |
| `set_disabled_module_policy(policy: String) -> bool` / `get_disabled_module_policy() -> String` | 设置或读取未启用/被阻塞模块的策略：`"preserve"`（默认，保留数据并记警告）或 `"skip"`（跳过写入并返回 `module_disabled:<id>`）。 | `bool` / `String` |
| `probe_feature_manager(feature_manager: Variant) -> bool` | 探测客户端 `FeatureManager` 快照字典或对象，自动同步当前房间的启用与阻塞模块列表。 | `bool` |
| `get_plugin_sdk(module_id: String) -> RefCounted` | 按模块 ID 或别名获取并缓存对应分插件 SDK（会自动注入 `WorldBuilder`、`ModuleRegistry`、`LogBus` 与 `EntityLibraryWriter`）。 | 分插件 SDK 或 `null` |

## 2. 流式画布预览控制（两阶段预览协议）

* **`begin_bounds_preview(total_items: int, source_bounds: Rect2) -> void`**：在阶段一写入几何前调用，告知客户端预计写入条目总数与源坐标系整体矩形边界 `Rect2(x, y, width, height)`（内部自动换算为世界范围）。
* **`finish_geometry_preview() -> bool`**：在阶段一（墙体、门窗、文字等轻量几何）写入完毕、准备进入阶段二（图片归档与实体放置）前调用，刷新客户端几何预览。返回 `true` 表示继续；返回 `false` 说明用户取消或宿主中止，此时应立即返回 `session.err_cancelled()` 或 `session.err_failed(...)`。

## 3. 楼层与权限图层（含 `floor_system` 与 `layer_stack`）

每个世界最多容纳 `512` 个楼层，单楼层最多 `256` 个图层，全存档最多 `4096` 个图层；楼层与图层 ID 均为 32 位小写十六进制 UID。

### 3.1 `WorldBuilder` 楼层与图层快捷接口

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `add_floor(name: String, color: Color = Color(0.28, 0.65, 0.40), activate: bool = false) -> String` | 新增楼层并自动生成默认 `"map"`（全员）、`"entity"`（全员）与 `"obstacle"`（仅主持）三图层；`activate = true` 时立即切换为当前写入楼层。 | 32 位 `floor_uid` 或 `""` |
| `set_active_floor(floor_uid: String) -> bool` | 将指定楼层设为活动默认楼层与当前写入目标（启用多场景时同步切换活动场景）。 | `bool` |
| `rename_floor(floor_uid: String, new_name: String) -> bool` | 重命名已有楼层（最长 `96` 字符；空字符串回退 `"1F"`）。 | `bool` |
| `get_active_floor_uid() -> String` | 获取当前活动写入楼层的 32 位 `floor_uid`。 | `String` |
| `add_layer(name: String, kind: String = "entity", access: String = "all", floor_uid: String = "", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String` | 创建自定义图层。`kind` 仅限 `"map"` / `"entity"` / `"obstacle"` / `"area"`；`access` 仅限 `"all"` / `"host"` / `"players"`；当 `access == "players"` 时通过 `viewers` 传入最多 `128` 个玩家 ID（每项 `<= 160` 字符）。 | 32 位 `layer_uid` 或 `""` |
| `get_layer_uid(kind: String, floor_uid: String = "") -> String` | 查询指定楼层（留空取当前楼层）下某类别首个图层的 `layer_uid`。 | `String` |
| `get_floor_layers(floor_uid: String = "") -> Array` | 获取指定楼层全部图层字典列表副本（每项含 `layer_uid`, `name`, `kind`, `access`, `viewers`, `visible`, `locked`, `persistent`）。 | `Array[Dictionary]` |

### 3.2 `builder.floor_system()`（`feature_floor_system.gd`）

核心模块 `feature_floor_system` 专属 SDK，提供排序、调色、玩家访问记录与楼层目录校验：

* **核心常量**：`FLOOR_IDENTITY_VERSION = 1`、`MAX_FLOORS = 512`、`MAX_NAME_LENGTH = 96`、`UI_RENAME_MAX_LENGTH = 24`（重命名超过 24 字符时会额外记一条调试提醒）、`MAX_PLAYER_ID_LENGTH = 128`、`DEFAULT_FLOOR_COLOR = Color(0.28, 0.65, 0.40)`。注意 `catalog.floors[i]` 仅允许严格 4 个键 `["id", "floor_uid", "name", "color"]`（不含 `elevation`）。
* **公开方法**：
  * `is_enabled() -> bool`、`get_availability() -> Dictionary`
  * `add_floor(name, color = DEFAULT_FLOOR_COLOR, activate = false) -> String`、`set_active_floor(floor_uid) -> bool`、`rename_floor(floor_uid, new_name) -> bool`（拦截头部 BOM / 首尾控制字符与 C0+C1 控制字符）、`get_active_floor_uid() -> String`
  * `set_floor_color(floor_uid: String, color: Color) -> bool`：修改楼层标识颜色。
  * `reorder_floor(floor_uid: String, target_index: int) -> bool`：移动楼层顺序并自动重编号 `id = 0..n-1`。
  * `get_floors() -> Array` / `get_floor(floor_uid: String) -> Dictionary`：返回楼层列表或单层配置深拷贝。
  * `set_player_floor_visits(player_id: String, floor_uids: Array) -> bool` / `get_player_floor_visits(player_id: String) -> Array`：读写玩家已访问楼层 UID 列表（要求每个 `uid` 为有效 32 位 hex 且存在于世界楼层中、去重且 `<= 512`）。
  * `validate_floors(world: Dictionary = {}) -> Dictionary`：校验楼层目录结构，返回 `{"ok": bool, "errors": Array[String]}`。

### 3.3 `builder.layer_stack()`（`feature_layer_stack.gd`）

核心模块 `feature_layer_stack` 专属 SDK（`SCHEMA = "fus.floor_layers.v2"`、`LEGACY_SCHEMA = "fus.floor_layers.v1"`）：

* **核心常量**：`DEFAULT_KINDS = ["map", "entity", "obstacle"]`、`KINDS = ["map", "entity", "obstacle", "area"]`、`ACCESS_POLICIES = ["all", "host", "players"]`、`MAX_FLOORS = 512`、`MAX_LAYERS_PER_FLOOR = 256`、`MAX_TOTAL_LAYERS = 4096`、`MAX_SELECTED_VIEWERS = 128`、`MAX_NAME_LENGTH = 96`、`MAX_VIEWER_KEY_LENGTH = 160`。
* **公开方法**：
  * `is_enabled() -> bool`、`get_availability() -> Dictionary`
  * `add_layer(...) -> String`、`get_layer_uid(kind, floor_uid = "") -> String`、`get_floor_layers(floor_uid = "") -> Array`、`get_layer(layer_uid: String) -> Dictionary`（注：`add_layer` 严格校验 `(access == "players") == (not clean_viewers.is_empty())`）
  * `set_layer_visibility(layer_uid: String, visible: bool) -> bool` / `set_layer_locked(layer_uid: String, locked: bool) -> bool` / `rename_layer(layer_uid: String, new_name: String) -> bool`
  * `set_layer_access(layer_uid: String, access: String, viewers: Array = []) -> bool`：修改图层可见策略（不可把楼层 `default_layer_uid` 限制为非 `"all"`）。
  * `set_default_layer(floor_uid: String, layer_uid: String) -> bool`：设置楼层默认图层（要求 `persistent == true`、`access == "all"` 且 `kind != "area"`）。
  * `set_editor_view(floor_uid: String, layer_uid: String, all_unlocked: bool = false) -> bool`：设置编辑器当前选中楼层、图层及全解锁状态。
  * `validate_layer_catalog(world: Dictionary = {}) -> Dictionary`：校验全存档图层目录，返回 `{"ok": bool, "errors": Array[String]}`。

## 4. 多场景分区核心入口（单存档上限 `64` 个场景）

若全程不调用 `configure_entry_scene` 或 `add_scene`，`has_scenes_configured()` 保持为 `false`，客户端自动把所有楼层归入默认单场景。每个楼层互斥归属唯一场景，每个场景至少保留 1 个楼层。封面图 `cover_asset` 仅接受 `""` 或合法 `asset://<64位小写hex>.(png|jpg|jpeg|webp|bmp)`（非法路径会自动清空并记警告）。

> **提示**：多场景目录校验（`validate_scene_repository`）以及在地图上放置点击切换场景的“场景传送盒（`SceneBox`）”实体接口详见 [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) 的 `scene_box` 章节。

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `has_scenes_configured() -> bool` | 检查当前世界是否已激活多场景分区目录。 | `bool` |
| `configure_entry_scene(scene_name: String = "主场景", initial_floor_name: String = "", cover_asset: String = "") -> String` | 将初始默认楼层包装为“入口场景”（`initial_floor_name` 非空时顺带重命名初始楼层）。 | 32 位 `scene_uid` 或 `""` |
| `add_scene(scene_name: String, initial_floor_name: String = "1F", floor_color: Color = Color(0.32, 0.56, 0.44), cover_asset: String = "", make_active: bool = true) -> String` | 新建独立场景并自动创建首个楼层与默认三图层；`make_active = true` 时切换为当前写入目标。 | 32 位 `scene_uid` 或 `""` |
| `add_floor_to_scene(scene_uid: String, floor_name: String, color: Color = Color(0.28, 0.65, 0.40), make_default: bool = false, make_active: bool = false) -> String` | 向指定场景追加楼层（`make_default` 设为该场景默认楼层；`make_active` 设为当前写入楼层）。 | 32 位 `floor_uid` 或 `""` |
| `set_active_scene(scene_uid: String, floor_uid: String = "", mark_host_visited: bool = true) -> bool` | 切换主持人活动场景与写入楼层；`mark_host_visited = true` 标记主持人已访问（配合 `visited_unlock`）。 | `bool` |
| `set_entry_scene(scene_uid: String) -> bool` / `rename_scene(scene_uid: String, new_name: String) -> bool` | 设置新玩家入口场景；修改场景名称（`<= 96` 字符）。 | `bool` |
| `set_scene_cover_asset(scene_uid: String, cover_asset: String) -> bool` | 设置或清空指定场景的缩略封面图。 | `bool` |
| `set_scene_host_view(scene_uid: String, camera_pos_src: Vector2, camera_zoom: Vector2 = Vector2.ONE, active_floor_uid: String = "") -> bool` | 保存主持人在该场景下的初始摄像机中心（传入源坐标 `camera_pos_src`）、缩放倍率与停留楼层。 | `bool` |
| `set_scene_default_floor(scene_uid: String, floor_uid: String) -> bool` / `move_floor_to_scene(floor_uid: String, target_scene_uid: String, make_default: bool = false) -> bool` | 设置场景默认楼层；将楼层迁移到另一场景（原场景仅剩 1 层时拒绝迁移返回 `false`）。 | `bool` |
| `get_entry_scene_uid() -> String` / `get_active_scene_uid() -> String` / `get_scene_uids() -> Array[String]` | 查询入口场景 UID、当前活动场景 UID 及全场景 UID 列表。 | `String` / `Array[String]` |
| `get_scene_floor_uids(scene_uid: String = "") -> Array[String]` / `get_scene_default_floor_uid(scene_uid: String = "") -> String` | 查询指定场景（留空取当前活动场景）包含的楼层列表及默认楼层 UID。 | `Array[String]` / `String` |
| `get_scene_for_floor(floor_uid: String = "") -> String` / `get_scene_layer_uid(scene_uid: String, kind: String, floor_uid: String = "") -> String` | 反查楼层所属场景 UID；按“场景 -> 楼层 -> 类别”三级直查 `layer_uid`。 | `String` |

## 5. 实体创建、编辑模式（`edit_mode`）与全局素材库（`entity_library`）

本节创建实体的方法成功时均返回 **32 位小写十六进制 `entity_id`**（由 `source_id` 确定性生成，同世界请保持 `source_id` 唯一），失败返回 `""`。所有实体接口均支持传入跨楼层或跨场景的 `layer_uid_override`，构建器会自动反查其所属真实楼层。

### 5.1 底图、棋子、静态物件、文字与矢量绘图

| 方法签名 | 参数与行为说明 |
| :--- | :--- |
| `add_map_tile(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "", locked: bool = false) -> String` | 在底图层（默认 `"map"` 层）放置地图底图。`center_src` 为矩形中心源坐标；`size_src` 最小钳位 `Vector2(4.0, 4.0)`；`sprite_ref` 须为合法 `asset://...` 或 `""`；`rotation_rad` 为顺时针弧度；`scale` 支持负值镜像。 |
| `add_token(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, footprint_radius: float = 32.0, locked: bool = false, permission_state: Dictionary = {}, layer_uid_override: String = "") -> String` | 在实体层（默认 `"entity"` 层）放置可操控角色/怪物棋子（`entity_type = "unit"`）。`footprint_radius` 为世界单位碰撞半径（`[0.5, 4096.0]`）；`permission_state` 支持 `gm_can_operate` (`bool`)、`all_players_can_operate` (`bool`)、`owner_player_ids` (`PackedStringArray` / `Array`)、`owners_csv` (`String`)。 |
| `add_object_sprite(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "", locked: bool = false) -> String` | 在实体层（默认 `"entity"` 层）放置普通静态装饰物件（`entity_type = "object"`，不参与单位轮序）。 |
| `add_text_note(source_id: String, text: String, center_src: Vector2, size_src: Vector2, font_size: float = 24.0, hidden: bool = false, layer_uid_override: String = "") -> String` | 放置常驻显示的平面文字标签（`text` 上限 `65536` 字符，`font_size` 钳位 `[1.0, 4096.0]`）。 |
| `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(48.0, 60.0), hidden: bool = false, layer_uid_override: String = "") -> String` | 放置挂载 `comp_entity_note.gd` 的交互式地图图钉（`text` 上限 `32768` 字符）。注意与 `builder.entity_notes().add_text_pin(...)` 的差异：本方法默认 `size_src = Vector2(48.0, 60.0)`、`parked = false` 且直接返回 `String` (`entity_id`)；后者默认 `Vector2(40.0, 40.0)`、强制 `parked = true` 且返回状态 `Dictionary`。 |
| `add_vector_drawing(source_id: String, name: String, center_src: Vector2, size_src: Vector2, paths_local: Array, fill_color: Color = Color.TRANSPARENT, line_color: Color = Color(0.086, 0.227, 0.275), rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "") -> String` | 放置无碰撞阻挡的矢量折线或填充多边形（上限 `8192` 条路径、`800,000` 个总点）。`paths_local` 为相对于 `center_src` 的局部坐标路径数组，每点支持 `Vector2`、`[x, y]` 或 `{"x": x, "y": y}`；`fill_color.a > 0` 且点数 `>= 3` 时自动三角剖分填充。 |

### 5.2 `builder.edit_mode()`（`feature_edit_mode.gd`）

核心模块 `feature_edit_mode` 专属 SDK，提供单位标识、权限构造、占地半径与实体校验：

* **核心常量**：`COMP_UNIT_SCRIPT`、`COMP_VISUAL_SCRIPT`、`COMP_PERMISSION_SCRIPT`、`COMP_SCENE_BOX_SCRIPT`、`COMP_SCENE_BOX_CANDIDATE_SCRIPT`、`MIN_FOOTPRINT_RADIUS = 0.5`、`MAX_FOOTPRINT_RADIUS = 4096.0`、`DEFAULT_FOOTPRINT_RADIUS = 32.0`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`。
* **公开方法**：
  * `is_enabled() -> bool`、`get_availability() -> Dictionary`
  * `make_unit_state() -> Dictionary`：返回 `{"schema_version": 1}`。
  * `make_permission_state(owners_csv: String = "", owner_player_ids: Array = [], all_players_can_operate: bool = false, gm_can_operate: bool = true) -> Dictionary`：构造规范权限字典。
  * `attach_unit_marker(entity_id: String, parked: bool = false, manual: bool = false) -> Dictionary`：为实体挂载 `comp_unit.gd`；会校验并拒绝 `"manual_requires_parked"`、`"world_builder_not_ready"`、`"entity_not_found"`、`"unit_disallowed_on_map"`（禁止底图）、`"component_conflict_with_scene_box:unit"` 与 `"attach_component_failed"`。
  * `mark_as_unit(entity_id: String, parked: bool = false, manual: bool = false) -> bool`：`attach_unit_marker` 的布尔快捷别名。
  * `is_unit(entity_id: String) -> bool`：判断实体是否为有效单位宿主。
  * `set_entity_flags(entity_id: String, hidden: bool = false, locked: bool = false) -> bool` / `set_entity_permissions(entity_id: String, permission_state: Dictionary) -> bool`
  * `set_footprint_radius(entity_id: String, radius: float) -> bool`（合法范围 `[0.5, 4096.0]`）/ `set_selectable_in_select_mode(entity_id: String, selectable: bool) -> bool`（禁止 `"map"` 实体）。
  * `validate_unit_entity(entity: Dictionary) -> Dictionary`：返回 `{"ok": bool, "errors": Array[String]}`。

### 5.3 `builder.entity_library()`（`feature_entity_library.gd`）

核心模块 `feature_entity_library` 专属 SDK，包装 `EntityLibraryWriter` 并自动与 `ModuleRegistry` 联动校验预设组件可用性：

* **核心常量**：`LIBRARY_RECORD_VERSION = 1`、`MAX_CLONE_VISITS = 2097152`、`MAX_CLONE_BYTES = 16 * 1024 * 1024`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`、`KINDS = ["folder", "unit", "object", "map", "preset"]`、`TEMPLATE_DATA_KEYS = ["id", "name", "type", "category", "size", "color", "sprite", "components", "selectable_in_select_mode"]`。
* **公开方法**：
  * `configure(world_builder: RefCounted, module_registry: RefCounted = null, log_bus: RefCounted = null, writer: RefCounted = null) -> void`、`set_writer(writer: RefCounted) -> void`、`get_writer() -> RefCounted`、`can_write_library(host: RefCounted = null) -> bool`
  * `build_template_data(id: String, name: String, sprite_ref: String = "", size_world: Vector2 = Vector2(64.0, 64.0), is_unit: bool = true, color: Color = Color.WHITE, type: String = "generic", category: String = "library", extra_components: Dictionary = {}) -> Dictionary`：构造标准素材库模板字典（受 `16 MiB` DAG 深拷贝保护）。
  * `inspect_preset_components(entry_or_record: Dictionary) -> Dictionary`（别名 `validate_preset_components`）：检查预设条目依赖的可选组件（如 `vision_radius > 0` 所需的 `simple_fog`）在当前 `ModuleRegistry` 中是否启用；返回 `{"ok": bool, "reason": "" | "preset_component_unavailable", "unavailable": Array[Dictionary]}`。
  * `register_entries(namespace_id: String, entries: Array, host: RefCounted = null, session: RefCounted = null, enabled: bool = true) -> Dictionary`：批量检查并注册素材条目。当 `simple_fog` 未启用而条目包含 `vision_radius > 0` 时发出 `preset_component_unavailable` 警告；在 `"skip"` 策略下自动剥离 `vision_radius = 0.0` 或降级 `create_preset = false`；返回结果额外附带 `"warned_presets"`、`"stripped_components"`、`"skipped_presets"`。
  * `register_presets(namespace_id: String, presets: Array, host: RefCounted = null, session: RefCounted = null) -> Dictionary`（默认将每个条目设为 `create_preset = true` 并调用 `register_entries`）、`rollback_last_registration() -> void`。

## 6. 物理与视野障碍物（含 `obstacle_authoring`）

Fu vtt 支持 5 种障碍物语义角色（默认写入当前活动楼层的 `"obstacle"` 图层），宿主在落盘时自动烘焙碰撞体与遮光裁剪：

| `kind` 取值 | 快捷方法 | 物理阻挡 | 视线阻挡 | 局内可开关 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `"wall"` | `add_wall` / `add_segment_wall` | 阻挡 | 阻挡 | 否 | 石墙、砖墙、洞穴岩壁 |
| `"door"` | `add_door` / `add_segment_door` | 关闭阻挡 / 打开通行 | 关闭阻挡 / 打开透光 | 是 | 木门、铁门、暗门（`is_open` 控制初始状态） |
| `"window"` | `add_window` / `add_segment_window` | 关闭阻挡 / 打开通行 | 不阻挡（透视） | 是 | 窗户、射击孔 |
| `"glass"` | `add_glass_wall` / `add_segment_glass_wall` | 始终阻挡 | 不阻挡（透明） | 否 | 透明结界、玻璃幕墙、铁栅栏 |
| `"air"` | `add_air_cutout` | 挖空区域 | 挖空区域 | 否 | 在大块实心墙体内挖出走廊或空腔（布尔减法） |

**多边形与两点线段选型规则**：

* 源数据已是闭合多边形顶点（支持带内孔 `[{"outer": [...], "holes": [[...]]}]`）时使用 `add_polygon_obstacle` 及语义快捷方法。
* 源数据是“起点 `p0` -> 终点 `p1`”无面积线段时，**必须使用 `add_segment_*` 系列方法**（内部先平移至局部中点再按 `half_width_src` 法线挤出，避免大坐标下 `float32` 精度坍缩）。

| 方法签名 | 参数与返回值说明 |
| :--- | :--- |
| `add_polygon_obstacle(source_id: String, name: String, center_src: Vector2, polygons_src: Array, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 通用闭合多边形障碍物创建入口；语义快捷方法：`add_wall`、`add_door`、`add_window`、`add_glass_wall`、`add_air_cutout`。返回 `entity_id` 或 `""`。 |
| `add_segment_obstacle(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段障碍物创建入口（`p0_src`/`p1_src` 为源绝对坐标，`half_width_src` 最小钳位 `0.5`）；语义快捷方法：`add_segment_wall`、`add_segment_door`、`add_segment_window`、`add_segment_glass_wall`。 |
| `extrude_segment_to_quad(p0: Vector2, p1: Vector2, half_width: float = 6.0, min_length: float = 0.5) -> PackedVector2Array` | 纯几何计算：将局部线段按半宽挤出为 4 顶点矩形环，退化返回空 `PackedVector2Array()`。 |

### `builder.obstacle_authoring()`（`feature_obstacle_authoring.gd`）

核心模块 `feature_obstacle_authoring` 专属 SDK：

* **核心常量**：`COMP_OBSTACLE_SCRIPT = "res://modules/obstacle_authoring/comp_obstacle.gd"`、`ROLES = ["object", "wall", "air", "door", "window", "glass"]`、`DRAWING_KINDS = ["wall", "air", "door", "window", "glass"]`、`SHAPE_MODES = ["manual", "drawing"]`、`SHAPE_SCHEMA = 1`、`MAX_CLONE_VISITS = 2097152`、`MAX_CLONE_BYTES = 16 * 1024 * 1024`、`MAX_RADIUS = 4096.0`、`MAX_PATHS = 8192`、`MAX_PATH_POINTS = 200000`、`MAX_SEGMENTS = 400000`，以及 `DOOR_CLOSED_COLOR`、`DOOR_OPEN_COLOR`、`WINDOW_CLOSED_COLOR`、`WINDOW_OPEN_COLOR`。
* **几何委托与高级形状/状态方法**：除暴露与 `WorldBuilder` 完全同名的 12 个多边形/线段几何快捷方法外，额外提供：
  * `make_circle_shape(diameter: float = 64.0) -> Dictionary` / `make_polygon_shape(paths: Array, basis_size: Vector2 = Vector2(64.0, 64.0), segments: PackedVector2Array = PackedVector2Array()) -> Dictionary`
  * `compute_shape_digest(shape: Dictionary) -> String`：计算形状规范化后的 64 位 SHA-256 摘要。
  * `make_obstacle_state(role: String = "object", shape_mode: String = "manual", diameter: float = 64.0, shape: Dictionary = {}, cache: Dictionary = {}) -> Dictionary`
  * `attach_obstacle(entity_id: String, role: String = "object", shape_mode: String = "manual", diameter: float = 64.0, parked: bool = false, manual_parked: bool = false, shape: Dictionary = {}, cache: Dictionary = {}) -> Dictionary`（冲突于 `scene_box` 与 `image_flip`；当 `manual_parked = true` 而 `parked = false` 时拒绝并返回 `manual_requires_parked`）。
  * `set_door_open(entity_id: String, is_open: bool) -> bool` / `set_obstacle_enabled(entity_id: String, enabled: bool) -> bool`
  * `validate_obstacle_state(state: Dictionary) -> Dictionary`：返回 `{"ok": bool, "errors": Array[String]}`。

## 7. 通用组件挂载与扩展快捷方法路由

### 7.1 通用组件与单位标记挂载

| 方法签名 | 用途与约束说明 |
| :--- | :--- |
| `attach_component(entity_id: String, script_path: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> bool` | 向指定实体追加 ECS 组件（保护索引 `0` 视觉与索引 `1` 权限不被覆盖）。**约束**：传入 `manual = true` 时**必须同时传入 `parked = true`**，否则会记录 `manual_requires_parked` 警告并返回 `false`。 |
| `attach_parked_component(entity_id: String, script_path: String, state: Dictionary = {}, manual: bool = false) -> bool` | `attach_component(entity_id, script_path, state, true, manual)` 的安全停放快捷入口。 |
| `attach_unit_marker(entity_id: String) -> bool` | 为普通实体补充挂载 `comp_unit.gd`（禁止对 `entity_type == "map"` 的底图实体调用）。 |
| `suppress_entity_fallback_box(entity_id: String) -> bool` | 将无贴图锚点实体的占位色块设为透明并隐藏默认边框（`add_point_light` 内部已自动调用）。 |

### 7.2 `WorldBuilder` 保留的可选模块快捷方法路由

以下 7 个高频可选模块入口仍保留在 `WorldBuilder` 上直接调用（内部自动经过 `ModuleRegistry` 门控与 `"preserve"`/`"skip"` 策略检查，并在显式未启用该可选模块时自动以 `parked = true` 停放组件）；完整参数校验、错误码与同模块其他高阶方法请查阅对应分插件页面：

| `WorldBuilder` 快捷签名 | 对应分插件 SDK 方法（含详细规则与错误码） |
| :--- | :--- |
| `add_point_light(source_id, center_src, radius_world, view_angle_deg = 360.0, name = "Light", hidden = false, enabled = true, size_src = Vector2(32, 32), layer_uid_override = "") -> String` | `builder.simple_fog().add_point_light(...)` — [地图与视觉插件：`simple_fog`](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| `attach_simple_vision(entity_id, radius = 640.0, view_angle_deg = 360.0, requires_light = false, enabled = true) -> bool` | `builder.simple_fog().attach_vision(...)` — 同上 |
| `attach_simple_light(entity_id, radius = 640.0, view_angle_deg = 360.0, enabled = true) -> bool` | `builder.simple_fog().attach_light(...)` — 同上 |
| `attach_portal(entity_id, pair_key) -> bool` | `builder.portal().attach_portal(...)` — [地图与视觉插件：`portal`](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| `add_scene_box(source_id, name, center_src, target_scene_uid, side_cells = 1.5, cover_asset = "", preview_policy = "visited_unlock", all_players_can_enter = true, owner_player_ids = [], hidden_from_players = false, locked = false, layer_uid_override = "", parked = false, manual = false) -> String` | `builder.scene_box().add_scene_box(...)`（注：`manual = true` 必须配合 `parked = true`）— [地图与视觉插件：`scene_box`](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| `attach_scene_box(entity_id, target_scene_uid, cover_asset = "", preview_policy = "visited_unlock", all_players_can_enter = true, owner_player_ids = [], parked = false, manual = false) -> bool` | `builder.scene_box().attach_scene_box(...)`（注：与 14 类组件互斥，且 `manual = true` 必须配合 `parked = true`）— 同上 |
| `configure_grid_alignment(cell_size = 64.0, snap_enabled = true, offset = Vector2.ZERO, color = Color(0.5, 0.55, 0.65, 0.7), line_width = 1.0, snap_strength = 0.1) -> bool` | `builder.grid_alignment().configure_grid(...)` — [地图与视觉插件：`grid_alignment`](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |

## 8. 自定义模块扩展数据持久化（`world.modules`）

`world.modules` 分区实施三级配额限制：**单个模块条目 `<= 16 MiB`、全部模块总和 `<= 24 MiB`、模块条目总数 `<= 128`、整份世界存档 `<= 30 MiB`**。`module_id` 必须匹配 `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`（最长 `128` 字符）。

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `sanitize_module_data(value: Variant) -> Variant` | 递归清洗数据结构为可序列化纯数据（将 `NaN`/`Inf` 归零，超过 32 层或非纯数据对象置为 `null`）。 | 清洗后的纯数据副本 |
| `can_fit_module_state(module_id: String, version: int, state: Dictionary, max_world_bytes: int = 31457280) -> bool` | 预检写入 `state` 后是否同时满足单模块 `16 MiB`、总模块 `24 MiB` 与整份世界 `max_world_bytes`（默认 `30 MiB`）三项配额上限。 | `bool` |
| `set_module_state(module_id: String, version: int, state: Dictionary) -> bool` | 清洗数据并写入（或覆盖更新）`world.modules` 中指定模块的版本与状态字典。 | `bool` |
| `get_module_state(module_id: String) -> Dictionary` | 读取当前世界 `world.modules` 中已保存的指定模块状态字典深拷贝（不存在时返回 `{}`）。 | `Dictionary` |

> **上一页**：[结构化日志 (`LogBus`) 与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry) · **下一页**：[地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins)
