# `WorldBuilder` 世界构建器与五大核心插件 SDK

> 本页收录 `WorldBuilder` 的全部核心方法（初始化、实体查询、模块启用治理、两阶段流式预览、楼层与图层、多场景分区、实体创建、障碍物、通用/停放组件挂载与 `world.modules` 扩展持久化），以及 5 个核心模块配套 SDK（`feature_edit_mode`、`feature_floor_system`、`feature_layer_stack`、`feature_entity_library`、`feature_obstacle_authoring`）。

## 概述与 23 个插件快捷入口总表

通过 `sdk.create_world_builder(session, source_units_per_cell)` 创建。除直接调用 `WorldBuilder` 核心方法外，还可通过 `builder.get_plugin_sdk(module_id)` 或以下 **23 个无参快捷访问器**获取各功能模块专属 SDK（全部实例由构建器按需加载并自动缓存）：

| 所属分类 | 快捷访问器与规范模块 ID | 详细文档位置 |
| :--- | :--- | :--- |
| **5 个核心模块** | `edit_mode()` (`feature_edit_mode`)、`floor_system()` (`feature_floor_system`)、`layer_stack()` (`feature_layer_stack`)、`entity_library()` (`feature_entity_library`)、`obstacle_authoring()` (`feature_obstacle_authoring`) | 本页第 3、5、6 节 |
| **9 个地图与视觉模块** | `scene_box()`、`portal()`、`grid_alignment()`、`simple_fog()`、`image_flip()`、`drag_movement()`、`drawing()`、`areas()`、`entity_notes()`（候选） | [地图与视觉插件 SDK](API-Map-and-Visual-Plugins) |
| **9 个玩法与规则模块** | `checklist()`、`resource_pool()`、`character_roster()`、`backpack()`、`follow()`、`candidate_initiative()`、`dice()`、`campaign_time()`（Playtest 阻塞）、`dnd_opportunity()`（Playtest 阻塞） | [玩法与规则插件 SDK](API-Gameplay-Plugins) |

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
| `get_logger() -> RefCounted` / `get_module_registry() -> RefCounted` | 获取当前世界构建器共享的 `LogBus` 与 `ModuleRegistry` 实例（详见 [结构化日志与模块治理](API-Logging-and-Module-Registry)）。 | `LogBus` / `ModuleRegistry` |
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

### 3.2 `builder.floor_system()`（`feature_floor_system`）

> **模块速览**：`MODULE_ID = "feature_floor_system"` | **分类**：核心模块（默认始终启用）
> **用途**：提供楼层增删改色、顺序重排、玩家已访问楼层记录及全存档楼层目录结构校验。
> **前提与约束**：`catalog.floors[i]` 仅允许严格 4 个键（注意：请不要添加 `elevation` 字段）；`builder.is_ready()` 须为 `true`。

#### 实例化与最小调用示例

```gdscript
var floor_sdk: RefCounted = builder.floor_system()
var b2_uid: String = floor_sdk.add_floor("地下二层", Color(0.25, 0.45, 0.55), false)
if b2_uid.is_empty():
	session.add_warning("创建楼层失败")
else:
	floor_sdk.reorder_floor(b2_uid, 0)
	floor_sdk.set_player_floor_visits("player_01", [b2_uid])
var check_res: Dictionary = floor_sdk.validate_floors()
if not bool(check_res.get("ok", false)):
	session.add_warning("楼层目录校验失败：" + str(check_res.get("errors", [])))
```

#### 业务配额常量与楼层条目字段表

* **业务常量**：`FLOOR_IDENTITY_VERSION = 1`、`MAX_FLOORS = 512`、`MAX_NAME_LENGTH = 96`、`UI_RENAME_MAX_LENGTH = 24`（超过 24 字符仅记一条调试提醒，仍允许写入至 96 字符）、`MAX_PLAYER_ID_LENGTH = 128`、`DEFAULT_FLOOR_COLOR = Color(0.28, 0.65, 0.40)`。

| `catalog.floors[i]` 严格字段 | GDScript 类型 | 约束与行为说明 |
| :--- | :--- | :--- |
| `id` | `int` | 严格等于数组下标 `0..n-1`，调用 `reorder_floor` 后自动重编号。 |
| `floor_uid` | `String` | 32 位小写十六进制 UID，同一存档内唯一。 |
| `name` | `String` | 非空、无首尾空白、无控制字符、长度 `<= 96`。 |
| `color` | `Color` | 有限值颜色对象，默认 `Color(0.28, 0.65, 0.40)`。 |

#### 公开方法速查表

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `is_enabled() -> bool` / `get_availability() -> Dictionary` | 查询核心模块可用状态与注册表条目。 | `bool` / `Dictionary` |
| `add_floor(name: String, color: Color = DEFAULT_FLOOR_COLOR, activate: bool = false) -> String` | 新增楼层并自动生成默认三图层；非有限颜色回退 `DEFAULT_FLOOR_COLOR`。 | 32 位 `floor_uid` 或 `""` |
| `set_active_floor(floor_uid: String) -> bool` / `get_active_floor_uid() -> String` | 切换或查询当前活动写入楼层 UID。 | `bool` / `String` |
| `rename_floor(floor_uid: String, new_name: String) -> bool` | 重命名楼层（剥离前导 BOM，拦截首尾空白及 C0/C1 控制字符）。 | `bool` |
| `set_floor_color(floor_uid: String, color: Color) -> bool` | 修改指定楼层的标识颜色（需有限颜色值）。 | `bool` |
| `reorder_floor(floor_uid: String, target_index: int) -> bool` | 将楼层移至目标下标（自动钳位到 `0..n-1`）并重编号 `id`。 | `bool` |
| `get_floors() -> Array` / `get_floor(floor_uid: String) -> Dictionary` | 返回全部楼层或单层配置的深拷贝（未找到返回 `[]` / `{}`）。 | `Array` / `Dictionary` |
| `set_player_floor_visits(player_id: String, floor_uids: Array) -> bool` | 写入玩家已访问楼层列表（每个 UID 须存在且去重，数量 `<= 512`）。 | `bool` |
| `get_player_floor_visits(player_id: String) -> Array` | 读取指定玩家已访问的楼层 UID 列表深拷贝。 | `Array` |
| `validate_floors(world: Dictionary = {}) -> Dictionary` | 校验 `catalog.floors` 与 `floor_visits` 结构（留空校验当前构建器世界）。 | `{"ok": bool, "errors": Array[String]}` |

### 3.3 `builder.layer_stack()`（`feature_layer_stack`）

> **模块速览**：`MODULE_ID = "feature_layer_stack"` | **分类**：核心模块（默认始终启用）
> **用途**：管理楼层下的多权限图层（`fus.floor_layers.v2`）、可见/锁定状态、默认图层、编辑器视图与图层目录校验。
> **前提与约束**：`access == "players"` 时 `viewers` 必须非空；默认图层必须满足 `persistent == true`、`access == "all"` 且 `kind != "area"`。

#### 实例化与最小调用示例

```gdscript
var layer_sdk: RefCounted = builder.layer_stack()
var active_floor: String = builder.get_active_floor_uid()
var secret_layer: String = layer_sdk.add_layer(
	"主机密层", "entity", "players", active_floor, ["gm_ally_01"], false, true, true
)
if secret_layer.is_empty():
	session.add_warning("创建权限图层失败")
else:
	layer_sdk.set_editor_view(active_floor, secret_layer, false)
var layer_check: Dictionary = layer_sdk.validate_layer_catalog()
if not bool(layer_check.get("ok", false)):
	session.add_warning("图层目录校验失败：" + str(layer_check.get("errors", [])))
```

#### 业务配额常量与图层条目字段表

* **业务常量**：`SCHEMA = "fus.floor_layers.v2"`、`LEGACY_SCHEMA = "fus.floor_layers.v1"`、`DEFAULT_KINDS = ["map", "entity", "obstacle"]`、`KINDS = ["map", "entity", "obstacle", "area"]`、`ACCESS_POLICIES = ["all", "host", "players"]`、`MAX_FLOORS = 512`、`MAX_LAYERS_PER_FLOOR = 256`、`MAX_TOTAL_LAYERS = 4096`、`MAX_SELECTED_VIEWERS = 128`、`MAX_NAME_LENGTH = 96`、`MAX_VIEWER_KEY_LENGTH = 160`。

| 图层条目字段（8 键） | GDScript 类型 | 约束与行为说明 |
| :--- | :--- | :--- |
| `layer_uid` | `String` | 32 位小写十六进制 UID，全存档唯一。 |
| `name` | `String` | 非空、无首尾空白与控制字符，长度 `<= 96`。 |
| `kind` | `String` | 枚举：`"map"`、`"entity"`、`"obstacle"`、`"area"`。 |
| `visible` | `bool` | 初始可见性，默认 `true`。 |
| `locked` | `bool` | 初始锁定状态，默认 `false`。 |
| `persistent` | `bool` | 是否持久化，默认 `true`（楼层默认图层须为 `true`）。 |
| `access` | `String` | 枚举：`"all"`、`"host"`、`"players"`。 |
| `viewers` | `Array` | `access == "players"` 时非空（最多 `128` 项，每项 `<= 160` 字符）；否则必须为空 `[]`。 |

#### 公开方法速查表

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `is_enabled() -> bool` / `get_availability() -> Dictionary` | 查询核心模块可用状态与注册表条目。 | `bool` / `Dictionary` |
| `add_layer(name: String, kind: String = "entity", access: String = "all", floor_uid: String = "", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String` | 创建自定义图层；严格校验 `(access == "players") == (not clean_viewers.is_empty())`。 | 32 位 `layer_uid` 或 `""` |
| `get_layer_uid(kind: String, floor_uid: String = "") -> String` | 查询指定楼层（留空取当前楼层）某类别首个图层的 `layer_uid`。 | `String` |
| `get_floor_layers(floor_uid: String = "") -> Array` / `get_layer(layer_uid: String) -> Dictionary` | 获取指定楼层全部图层列表或单个图层深拷贝。 | `Array` / `Dictionary` |
| `set_layer_visibility(layer_uid: String, visible: bool) -> bool` / `set_layer_locked(layer_uid: String, locked: bool) -> bool` | 修改图层可见性或锁定状态。 | `bool` |
| `rename_layer(layer_uid: String, new_name: String) -> bool` | 重命名图层（`<= 96` 字符，无控制字符）。 | `bool` |
| `set_layer_access(layer_uid: String, access: String, viewers: Array = []) -> bool` | 修改访问策略（不可把楼层 `default_layer_uid` 设为非 `"all"`）。 | `bool` |
| `set_default_layer(floor_uid: String, layer_uid: String) -> bool` | 设置楼层默认图层（须满足 `persistent == true`、`access == "all"` 且 `kind != "area"`）。 | `bool` |
| `set_editor_view(floor_uid: String, layer_uid: String, all_unlocked: bool = false) -> bool` | 设置编辑器在指定楼层选中的图层与全解锁开关。 | `bool` |
| `validate_layer_catalog(world: Dictionary = {}) -> Dictionary` | 校验全存档 `catalog.layers` 与 `editor_view` 一致性。 | `{"ok": bool, "errors": Array[String]}` |

## 4. 多场景分区核心入口（单存档上限 `64` 个场景）

若全程不调用 `configure_entry_scene` 或 `add_scene`，`has_scenes_configured()` 保持为 `false`，客户端自动把所有楼层归入默认单场景。每个楼层互斥归属唯一场景，每个场景至少保留 1 个楼层。封面图 `cover_asset` 仅接受 `""` 或合法 `asset://<64位小写hex>.(png|jpg|jpeg|webp|bmp)`（非法路径会自动清空并记警告）。

> **提示**：多场景目录校验（`validate_scene_repository`）以及在地图上放置点击切换场景的“场景传送盒（`SceneBox`）”实体接口详见 [地图与视觉插件 SDK](API-Map-and-Visual-Plugins) 的 `scene_box` 章节。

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
| `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(48.0, 60.0), hidden: bool = false, layer_uid_override: String = "") -> String` | 放置交互式地图图钉（`text` 上限 `32768` 字符）。本方法默认 `size_src = Vector2(48.0, 60.0)`、`parked = false` 且直接返回 `String` (`entity_id`)；若需与 `builder.entity_notes().add_text_pin(...)` 对比请见第 7.2 节。 |
| `add_vector_drawing(source_id: String, name: String, center_src: Vector2, size_src: Vector2, paths_local: Array, fill_color: Color = Color.TRANSPARENT, line_color: Color = Color(0.086, 0.227, 0.275), rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "") -> String` | 放置无碰撞阻挡的矢量折线或填充多边形（上限 `8192` 条路径、`800,000` 个总点）。`paths_local` 为相对于 `center_src` 的局部坐标路径数组，每点支持 `Vector2`、`[x, y]` 或 `{"x": x, "y": y}`；`fill_color.a > 0` 且点数 `>= 3` 时自动三角剖分填充。 |

### 5.2 `builder.edit_mode()`（`feature_edit_mode`）

> **模块速览**：`MODULE_ID = "feature_edit_mode"` | **分类**：核心模块（默认始终启用）
> **用途**：为单位或物件实体补充/修改单位标记、操作权限、隐藏锁定标志、占地碰撞半径与可选状态校验。
> **前提与约束**：禁止对 `"map"` 底图实体挂载单位标记或设为可选；与 `scene_box` 互斥；`manual = true` 必须配合 `parked = true`。

#### 实例化与最小调用示例

```gdscript
var edit_sdk: RefCounted = builder.edit_mode()
var prop_id: String = builder.add_object_sprite("crate_1", "补给箱", Vector2(128, 128), Vector2(64, 64), "")
if prop_id.is_empty():
	session.add_warning("创建物件实体失败")
else:
	var unit_res: Dictionary = edit_sdk.attach_unit_marker(prop_id, false, false)
	if not bool(unit_res.get("ok", false)):
		session.add_warning("挂载单位标记失败：" + str(unit_res.get("reason", "unknown")))
	else:
		var perm: Dictionary = edit_sdk.make_permission_state("", ["player_01"], false, true)
		edit_sdk.set_entity_permissions(prop_id, perm)
		edit_sdk.set_footprint_radius(prop_id, 28.0)
	var valid_res: Dictionary = edit_sdk.validate_unit_entity(builder.get_entity(prop_id))
	if not bool(valid_res.get("ok", false)):
		session.add_warning("单位实体校验失败：" + str(valid_res.get("errors", [])))
```

#### 业务常量与 `permission_state` 字典字段表

* **业务常量**：`MIN_FOOTPRINT_RADIUS = 0.5`、`MAX_FOOTPRINT_RADIUS = 4096.0`、`DEFAULT_FOOTPRINT_RADIUS = 32.0`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`。

| `permission_state` 字段（5 键） | GDScript 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `owners_csv` | `String` | `""` | 逗号分隔的所有者标识文本（自动剥离 BOM 与 NUL）。 |
| `owner_player_ids` | `PackedStringArray` | `PackedStringArray()` | 允许操控该实体的玩家 ID 列表（`make_permission_state` 自动去重）。 |
| `all_players_can_operate` | `bool` | `false` | 是否允许房间内所有玩家自由移动/操作该实体。 |
| `gm_can_operate` | `bool` | `true` | 是否允许主持人（GM）操作该实体。 |
| `owner_peers` | `PackedInt32Array` | `PackedInt32Array()` | 运行时联机 Peer ID 列表（导入期通常保持空数组）。 |

#### 公开方法速查表

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `is_enabled() -> bool` / `get_availability() -> Dictionary` | 查询核心模块可用状态与注册表条目。 | `bool` / `Dictionary` |
| `make_unit_state() -> Dictionary` | 生成标准单位组件状态字典 `{"schema_version": 1}`。 | `Dictionary` |
| `make_permission_state(owners_csv: String = "", owner_player_ids: Array = [], all_players_can_operate: bool = false, gm_can_operate: bool = true) -> Dictionary` | 构造规范 5 键权限字典。 | `Dictionary` |
| `attach_unit_marker(entity_id: String, parked: bool = false, manual: bool = false) -> Dictionary` | 挂载单位标记并在未停放时开启 `selectable_in_select_mode`；拒绝 `"map"` 实体与 `scene_box` 冲突。 | `{"ok": true, ...}` 或 `{"ok": false, "reason": String}` |
| `mark_as_unit(entity_id: String, parked: bool = false, manual: bool = false) -> bool` | `attach_unit_marker` 的布尔快捷别名。 | `bool` |
| `is_unit(entity_id: String) -> bool` | 判断实体是否具备有效单位资格（`selectable_in_select_mode` 或未停放单位组件）。 | `bool` |
| `set_entity_flags(entity_id: String, hidden: bool = false, locked: bool = false) -> bool` | 写入实体的 `flags.entity_hidden` 与 `flags.entity_locked`。 | `bool` |
| `set_entity_permissions(entity_id: String, permission_state: Dictionary) -> bool` | 规范化并覆写实体索引 `1` 处的权限组件状态（停放时拒绝）。 | `bool` |
| `set_footprint_radius(entity_id: String, radius: float) -> bool` | 设置占地半径（须在 `[0.5, 4096.0]` 有限范围内）。 | `bool` |
| `set_selectable_in_select_mode(entity_id: String, selectable: bool) -> bool` | 设置选择模式下是否可选（禁止对 `"map"` 实体设为 `true`）。 | `bool` |
| `validate_unit_entity(entity: Dictionary) -> Dictionary` | 校验实体尺寸、占地半径、视觉/权限前缀组件、单位标记与互斥规则。 | `{"ok": bool, "errors": Array[String]}` |

### 5.3 `builder.entity_library()`（`feature_entity_library`）

> **模块速览**：`MODULE_ID = "feature_entity_library"` | **分类**：核心模块（默认始终启用）
> **用途**：将生物/道具模板写入客户端跨战役共享的全局角色素材库，并自动联动 `ModuleRegistry` 校验预设组件可用性。
> **前提与约束**：若条目包含 `vision_radius > 0` 却未启用 `simple_fog`，会触发 `preset_component_unavailable` 警告（在 `"skip"` 策略下自动剥离视野或降级 `create_preset = false`）。

#### 实例化与最小调用示例

```gdscript
var lib_sdk: RefCounted = builder.entity_library()
var entries: Array = [
	{
		"id": "goblin_scout",
		"name": "地精斥候",
		"folder_name": "怪物/地精",
		"size_world": Vector2(64.0, 64.0),
		"vision_radius": 320.0,
	}
]
var reg_res: Dictionary = lib_sdk.register_entries("my_mod", entries, host, session, true)
if not bool(reg_res.get("ok", false)):
	session.add_warning("素材库注册中止：" + str(reg_res.get("reason", "unknown")))
```

#### 业务常量与预设模板字段表

* **业务常量**：`LIBRARY_RECORD_VERSION = 1`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`、`KINDS = ["folder", "unit", "object", "map", "preset"]`、`TEMPLATE_DATA_KEYS = ["id", "name", "type", "category", "size", "color", "sprite", "components", "selectable_in_select_mode"]`。

| `entries[i]` / 模板常见字段 | GDScript 类型 | 默认值 / 说明 |
| :--- | :--- | :--- |
| `id` / `name` | `String` | 条目在命名空间内唯一 ID（缺省按下标生成）与显示名称（最长 256 字符）。 |
| `folder_name` | `String` | 仅 `register_entries` 使用：支持 `/` 分隔的多级目录路径（如 `"怪物/地精"`）。 |
| `sprite_ref` | `String` | 已发布的合法 `"asset://<64位sha256>.<ext>"` 贴图引用。 |
| `size_world` | `Vector2` | 默认 `Vector2(64.0, 64.0)`，最小 `Vector2(4.0, 4.0)`。 |
| `create_preset` | `bool` | 默认 `true`（生成含权限/可选视野的 `"preset"`）；`false` 时退化为基础 `"unit"`。 |
| `vision_radius` / `vision_angle` | `float` | 大于 `0.0` 时要求 `simple_fog` 已启用；`vision_angle` 范围 `[0.0, 360.0]`。 |

#### 公开方法速查表

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `configure(world_builder: RefCounted, module_registry: RefCounted = null, log_bus: RefCounted = null, writer: RefCounted = null) -> void` | 绑定世界构建器、注册表、日志总线与底层写入器（`builder.entity_library()` 已自动完成）。 | `void` |
| `set_writer(writer: RefCounted) -> void` / `get_writer() -> RefCounted` | 注入或获取底层 `EntityLibraryWriter` 实例。 | `void` / `RefCounted` |
| `is_enabled() -> bool` / `get_availability() -> Dictionary` | 查询核心模块可用状态与注册表条目。 | `bool` / `Dictionary` |
| `can_write_library(host: RefCounted = null) -> bool` | 预检当前宿主会话是否具备全局素材库写入权限。 | `bool` |
| `build_template_data(id: String, name: String, sprite_ref: String = "", size_world: Vector2 = Vector2(64.0, 64.0), is_unit: bool = true, color: Color = Color.WHITE, type: String = "generic", category: String = "library", extra_components: Dictionary = {}) -> Dictionary` | 构造标准 9 键素材库模板数据字典（`size_world < Vector2(4, 4)` 时返回 `{}`）。 | `Dictionary` |
| `inspect_preset_components(entry_or_record: Dictionary) -> Dictionary` | 校验预设条目或快照中各组件所属模块是否已启用（别名 `validate_preset_components`）。 | `{"ok": bool, "reason": String, "unavailable": Array[Dictionary]}` |
| `register_entries(namespace_id: String, entries: Array, host: RefCounted = null, session: RefCounted = null, enabled: bool = true) -> Dictionary` | 先按 `ModuleRegistry` 策略检查并降级不兼容组件，再委托写入器落盘。 | `{"ok": bool, "count": int, "skipped": bool, "reason": String, "warned_presets": Array, "stripped_components": Array, "skipped_presets": Array}` |
| `register_presets(namespace_id: String, presets: Array, host: RefCounted = null, session: RefCounted = null) -> Dictionary` | 为未显式指定 `create_preset` 的条目补全 `create_preset = true` 后调用 `register_entries`。 | 同上 `Dictionary` |
| `rollback_last_registration() -> void` | 回滚最近一次 `register_entries` / `register_presets` 写入的目录与条目。 | `void` |

## 6. 物理与视野障碍物（含 `obstacle_authoring`）

Fu vtt 支持 5 种障碍物语义角色（默认写入当前活动楼层的 `"obstacle"` 图层），宿主在落盘时自动烘焙碰撞体与遮光裁剪：

| `kind` 取值 | 快捷方法 | 物理阻挡 | 视线阻挡 | 局内可开关 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `"wall"` | `add_wall` / `add_segment_wall` | 阻挡 | 阻挡 | 否 | 石墙、砖墙、洞穴岩壁 |
| `"door"` | `add_door` / `add_segment_door` | 关闭阻挡 / 打开通行 | 关闭阻挡 / 打开透光 | 是 | 木门、铁门、暗门（`is_open` 控制初始状态） |
| `"window"` | `add_window` / `add_segment_window` | 关闭阻挡 / 打开通行 | 不阻挡（透视） | 是 | 窗户、射击孔 |
| `"glass"` | `add_glass_wall` / `add_segment_glass_wall` | 始终阻挡 | 不阻挡（透明） | 否 | 透明结界、玻璃幕墙、铁栅栏 |
| `"air"` | `add_air_cutout` | 挖空区域 | 挖空区域 | 否 | 在大块实心墙体内挖出走廊或空腔（布尔减法） |

### 6.1 `WorldBuilder` 障碍物入口与 `polygons_src` 坐标系/数据结构规范

**多边形与两点线段选型规则**：

* 源数据已是闭合多边形顶点时使用 `add_polygon_obstacle` 及语义快捷方法（`add_wall`、`add_door`、`add_window`、`add_glass_wall`、`add_air_cutout`）。
* 源数据是“起点 `p0_src` -> 终点 `p1_src`”无面积线段时，**必须使用 `add_segment_*` 系列方法**（内部先平移至局部中点再按 `half_width_src` 法线挤出，避免大坐标下 `float32` 精度坍缩）。

> **坐标系注意事项**：**`polygons_src` 中的所有顶点均需使用“以 `center_src` 为原点的局部源坐标（Local Source Coordinates relative to `center_src`）”，请不要直接传入地图全局绝对坐标。**
> 例如：墙体中心在源地图 `(500, 300)`、宽 `200` 高 `32`，则 `center_src = Vector2(500, 300)`，而 `polygons_src` 内的顶点应写为 `[-100, -16]` 到 `[100, 16]`（构建器会按所有局部顶点最大绝对值计算实体包围盒尺寸）。

`polygons_src: Array` 中的**每个元素**支持以下两种结构之一：

1. **普通无孔闭合环（嵌套点数组 / `PackedVector2Array`）**：元素本身就是一个顶点数 `>= 3` 的闭合环，使 `polygons_src` 成为二维环数组（或三维坐标嵌套数组 `[[[x, y], ...]]`）。
2. **带内部挖空孔洞的字典面（`{"outer": <环>, "holes": [<孔环>, ...]}`）**：
   * `"outer"`（必填）：外边界顶点环（格式同普通环；若外环无效则跳过整块面）。
   * `"holes"`（可选，默认 `[]`）：孔洞环数组；单个无效孔洞会被跳过而不影响外环，有效孔洞会在三角剖分前自动从外环中扣除。

**单环内顶点格式支持**：`PackedVector2Array` 或包含任意混排 `Vector2`、`Vector2i`、二元数组 `[x, y]`、字典 `{"x": num, "y": num}` 的 `Array`（非有限 `NaN`/`Inf` 点会被过滤）。每个有效环必须满足：**`>= 3` 个有限顶点、无连续重复点、面积 `> 1e-6`、可通过三角剖分、且在 `<= 256` 顶点时无自相交**。整份向量绘制配额上限为 `8192` 条环、`800,000` 个总点与 `600,000` 个三角剖分顶点。

```gdscript
# 格式一：普通无孔闭合矩形墙（相对于 center_src = Vector2(500, 300) 的局部源坐标）
var simple_wall_polys: Array = [
	[[-100, -16], [100, -16], [100, 16], [-100, 16]]
]
var wall_id: String = builder.add_wall("wall_north", "北侧石墙", Vector2(500, 300), simple_wall_polys)

# 格式二：带内部挖空天井的字典面（相对于 center_src = Vector2(800, 600) 的局部源坐标）
var courtyard_polys: Array = [
	{
		"outer": [Vector2(-120, -120), Vector2(120, -120), Vector2(120, 120), Vector2(-120, 120)],
		"holes": [
			[Vector2(-40, -40), Vector2(40, -40), Vector2(40, 40), Vector2(-40, 40)]
		]
	}
]
var ring_id: String = builder.add_wall("wall_courtyard", "中空围墙", Vector2(800, 600), courtyard_polys)
if wall_id.is_empty() or ring_id.is_empty():
	session.add_warning("创建多边形墙体失败")
```

| `WorldBuilder` 障碍物方法签名 | 参数与返回值说明 |
| :--- | :--- |
| `add_polygon_obstacle(source_id: String, name: String, center_src: Vector2, polygons_src: Array, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 通用闭合多边形障碍物创建入口；语义快捷方法：`add_wall`、`add_door`、`add_window`、`add_glass_wall`、`add_air_cutout`。返回 `entity_id` 或 `""`。 |
| `add_segment_obstacle(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段障碍物创建入口（`p0_src`/`p1_src` 为源绝对坐标，`half_width_src` 最小钳位 `0.5`）；语义快捷方法：`add_segment_wall`、`add_segment_door`、`add_segment_window`、`add_segment_glass_wall`。 |
| `extrude_segment_to_quad(p0: Vector2, p1: Vector2, half_width: float = 6.0, min_length: float = 0.5) -> PackedVector2Array` | 纯几何计算：将局部线段按半宽挤出为 4 顶点矩形环，退化返回空 `PackedVector2Array()`。 |

### 6.2 `builder.obstacle_authoring()`（`feature_obstacle_authoring`）

> **模块速览**：`MODULE_ID = "feature_obstacle_authoring"` | **分类**：核心模块（默认始终启用）
> **用途**：创建多边形/线段墙门窗障碍物、构造圆形或多边形形状摘要（`shape`）、向实体挂载障碍物组件并切换门窗开关状态。
> **前提与约束**：挂载障碍物组件与 `scene_box`、`image_flip` 互斥；`manual_parked = true` 时必须配合 `parked = true`。

#### 实例化与最小调用示例

```gdscript
var obs_sdk: RefCounted = builder.obstacle_authoring()
var pillar_polys: Array = [ [Vector2(-24, -24), Vector2(24, -24), Vector2(24, 24), Vector2(-24, 24)] ]
var wall_id: String = obs_sdk.add_wall("pillar_1", "石柱", Vector2(256, 256), pillar_polys)
if wall_id.is_empty():
	session.add_warning("创建多边形障碍物失败")
var crate_id: String = builder.add_object_sprite("barrel_1", "木桶", Vector2(320, 256), Vector2(48, 48), "")
if crate_id.is_empty():
	session.add_warning("创建木桶物件失败")
else:
	var shape: Dictionary = obs_sdk.make_circle_shape(48.0)
	var obs_res: Dictionary = obs_sdk.attach_obstacle(crate_id, "object", "manual", 48.0, false, false, shape)
	if not bool(obs_res.get("ok", false)):
		session.add_warning("挂载障碍物组件失败：" + str(obs_res.get("reason", "unknown")))
```

#### 业务配额常量与形状/状态字段表

* **业务常量**：`ROLES = ["object", "wall", "air", "door", "window", "glass"]`、`DRAWING_KINDS = ["wall", "air", "door", "window", "glass"]`、`SHAPE_MODES = ["manual", "drawing"]`、`SHAPE_SCHEMA = 1`、`MAX_RADIUS = 4096.0`、`MAX_PATHS = 8192`、`MAX_PATH_POINTS = 200000`、`MAX_SEGMENTS = 400000`，以及预览色常量 `DOOR_CLOSED_COLOR`、`DOOR_OPEN_COLOR`、`WINDOW_CLOSED_COLOR`、`WINDOW_OPEN_COLOR`。

| 障碍物组件 `state` / `shape` 字段 | GDScript 类型 | 约束与说明 |
| :--- | :--- | :--- |
| `role` | `String` | 枚举：`ROLES`（`"object"`, `"wall"`, `"air"`, `"door"`, `"window"`, `"glass"`）。 |
| `shape_mode` | `String` | 枚举：`"manual"`（使用 `shape` 圆形或多边形）或 `"drawing"`（跟随实体矢量绘图）。 |
| `shape` | `Dictionary` | 由 `make_circle_shape` 或 `make_polygon_shape` 构造，含 `schema` (`1`)、`kind` (`"circle"`\|`"polygon"`)、`radius`、`basis_size`、`paths`、`segments`、`bounds`、`uid`（64 位小写 SHA-256）。 |
| `cache` | `Dictionary` | 烘焙缓存字典（空 `{}` 或含 `key`, `paths`, `segments`, `digest_version` in `[1, 2]`）。 |

#### 公开方法速查表

| 方法签名 | 参数与行为说明 | 返回值说明 |
| :--- | :--- | :--- |
| `is_enabled() -> bool` / `get_availability() -> Dictionary` | 查询核心模块可用状态与注册表条目。 | `bool` / `Dictionary` |
| `add_polygon_obstacle(...)` / `add_wall` / `add_door` / `add_window` / `add_glass_wall` / `add_air_cutout` | 与 `WorldBuilder` 同名多边形几何快捷方法完全一致，经门控后委托构建器写入。 | 32 位 `entity_id` 或 `""` |
| `add_segment_obstacle(...)` / `add_segment_wall` / `add_segment_door` / `add_segment_window` / `add_segment_glass_wall` / `extrude_segment_to_quad` | 与 `WorldBuilder` 同名线段几何快捷方法完全一致。 | `String` / `PackedVector2Array` |
| `make_circle_shape(diameter: float = 64.0) -> Dictionary` | 生成直径为 `diameter`（半径钳位 `[0.5, 4096.0]`）且带 SHA-256 `uid` 的圆形形状字典。 | `Dictionary` |
| `make_polygon_shape(paths: Array, basis_size: Vector2 = Vector2(64.0, 64.0), segments: PackedVector2Array = PackedVector2Array()) -> Dictionary` | 校验多边形环与边段并生成带 SHA-256 `uid` 的多边形形状字典。 | `Dictionary` |
| `compute_shape_digest(shape: Dictionary) -> String` | 计算形状规范化载荷的 64 位小写 SHA-256 摘要。 | 64 位 hex 或 `""` |
| `make_obstacle_state(role: String = "object", shape_mode: String = "manual", diameter: float = 64.0, shape: Dictionary = {}, cache: Dictionary = {}) -> Dictionary` | 构造规范障碍物组件状态字典（`manual` 且空 `shape` 时自动补圆形）。 | `Dictionary` |
| `attach_obstacle(entity_id: String, role: String = "object", shape_mode: String = "manual", diameter: float = 64.0, parked: bool = false, manual_parked: bool = false, shape: Dictionary = {}, cache: Dictionary = {}) -> Dictionary` | 校验互斥与形状合法性并向实体挂载障碍物组件。 | `{"ok": true, ...}` 或 `{"ok": false, "reason": String}` |
| `set_door_open(entity_id: String, is_open: bool) -> bool` | 切换门/窗的初始开关状态并同步更新对应预览颜色。 | `bool` |
| `set_obstacle_enabled(entity_id: String, enabled: bool) -> bool` | 设置障碍物或矢量绘图障碍源的启用状态。 | `bool` |
| `validate_obstacle_state(state: Dictionary) -> Dictionary` | 全面校验 `role`、`shape_mode`、`shape` 摘要与 `cache`。 | `{"ok": bool, "errors": Array[String]}` |

## 7. 通用组件挂载与双轨快捷方法选型

### 7.1 通用组件与单位标记挂载

| 方法签名 | 用途与约束说明 |
| :--- | :--- |
| `attach_component(entity_id: String, script_path: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> bool` | 向指定实体追加 ECS 组件（保护索引 `0` 视觉与索引 `1` 权限不被覆盖）。**约束**：传入 `manual = true` 时**必须同时传入 `parked = true`**，否则会记录 `manual_requires_parked` 警告并返回 `false`。 |
| `attach_parked_component(entity_id: String, script_path: String, state: Dictionary = {}, manual: bool = false) -> bool` | `attach_component(entity_id, script_path, state, true, manual)` 的安全停放快捷入口。 |
| `attach_unit_marker(entity_id: String) -> bool` | 为普通实体补充挂载 `comp_unit.gd`（禁止对 `entity_type == "map"` 的底图实体调用）。 |
| `suppress_entity_fallback_box(entity_id: String) -> bool` | 将无贴图锚点实体的占位色块设为透明并隐藏默认边框（`add_point_light` 内部已自动调用）。 |

### 7.2 `WorldBuilder` 双轨 API 选型、返回值类型差异与注意事项

部分高频可选能力同时存在于 **`WorldBuilder` 快捷方法**（入口 A）与**分插件 / 扩展模块方法**（入口 B）两条轨道上，两者的**返回值类型**与**模块门控 / 停放行为**存在重要差异：

> **GDScript 返回值判断提示**：**在 GDScript 中，任何非空 `Dictionary`（哪怕内容是 `{"ok": false, "reason": "error"}`）在 `if res:` 条件判断中都为真（truthy）。**
> 所有返回状态 `Dictionary` 的分插件与扩展模块 API，请不要直接写成 `if fog.attach_vision(...):`，**请统一使用 `if bool(res.get("ok", false)):` 判断调用是否成功。**

| 业务需求 | 入口 A：`WorldBuilder` / 核心构建器方法 | 入口 B：分插件 / 独立模块方法 | 关键差异与选型建议 |
| :--- | :--- | :--- | :--- |
| **挂载视野 / 光源 / 点光源** | `builder.attach_simple_vision(...)` -> `bool`<br>`builder.attach_simple_light(...)` -> `bool`<br>`builder.add_point_light(...)` -> `String` (`entity_id`) | `builder.simple_fog().attach_vision(...)` -> `Dictionary`<br>`builder.simple_fog().attach_light(...)` -> `Dictionary`<br>`builder.simple_fog().add_point_light(...)` -> `String` | 简单挂载用入口 A 即可；若需显式指定 `parked`/`manual` 或捕获详细错误码 `reason`，用入口 B（注意检查 `bool(res.get("ok", false))`）。此外，仅当调用过模块配置接口且模块未启用时入口 A 才会自动 `parked = true`，而入口 B 始终按 `parked or (not gate.enabled)` 自动停放。 |
| **放置地图图钉笔记** | `builder.add_text_pin(...)` -> `String` (`entity_id`)，默认 `size_src = Vector2(48, 60)`、`parked = false` | `builder.entity_notes().add_text_pin(...)` -> `Dictionary`，默认 `size_src = Vector2(40, 40)`、强制 `parked = true` | `entity_notes` 为未编目候选模块，入口 B 会强制停放组件并返回状态字典；仅需快速获取 `entity_id` 时可用入口 A，注意两者返回值类型与默认尺寸不同。 |
| **注册全局角色素材库** | `builder.entity_library().register_entries(...)` -> `Dictionary` | `sdk.create_entity_library_writer().register_entries(...)` -> `Dictionary` | **推荐统一用入口 A**：入口 A 会自动联动 `ModuleRegistry` 检查预设中的 `"simple_fog"` 视野组件是否启用并按 `"preserve"`/`"skip"` 策略降级；入口 B 为底层纯写入器，不检查模块门控。 |
| **多场景目录管理** | `builder.add_scene(...)` / `builder.configure_entry_scene(...)` -> `String` | `builder.scene_box().add_scene(...)` / `configure_entry_scene(...)` -> `String` | 入口 A 为无条件核心能力；入口 B 受 `ModuleRegistry` 对 `"scene_box"` 的门控（在 `"skip"` 策略下未启用会直接返回 `""`）。若多场景是地图主结构，用入口 A；使用传送盒实体时需启用 `"scene_box"`。 |
| **桌面方格网格配置** | `builder.configure_grid_alignment(...)` -> `bool` | `builder.grid_alignment().configure_grid(...)` / `configure_grid_alignment(...)` -> `Dictionary` | 仅用默认参数快速写入可用入口 A（返回 `bool`）；需要校验/局部补丁 `patch_config` 或获取结构化错误原因时用入口 B（返回 `Dictionary`）。 |

**其余保留在 `WorldBuilder` 上的快捷方法路由索引**（完整参数校验与错误码详见对应分插件页面）：

| `WorldBuilder` 快捷签名 | 对应分插件 SDK 方法（含详细规则与错误码） |
| :--- | :--- |
| `add_point_light(...) -> String` / `attach_simple_vision(...) -> bool` / `attach_simple_light(...) -> bool` | `builder.simple_fog()` — [地图与视觉插件：`simple_fog`](API-Map-and-Visual-Plugins) |
| `attach_portal(entity_id, pair_key) -> bool` | `builder.portal().attach_portal(...)` — [地图与视觉插件：`portal`](API-Map-and-Visual-Plugins) |
| `add_scene_box(...) -> String` / `attach_scene_box(...) -> bool` | `builder.scene_box()`（注：`manual = true` 必须配合 `parked = true`）— [地图与视觉插件：`scene_box`](API-Map-and-Visual-Plugins) |
| `configure_grid_alignment(...) -> bool` | `builder.grid_alignment().configure_grid(...)` — [地图与视觉插件：`grid_alignment`](API-Map-and-Visual-Plugins) |

## 8. 自定义模块扩展数据持久化（`world.modules`）

`world.modules` 分区实施三级配额限制：**单个模块条目 `<= 16 MiB`、全部模块总和 `<= 24 MiB`、模块条目总数 `<= 128`、整份世界存档 `<= 30 MiB`**。`module_id` 必须匹配 `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`（最长 `128` 字符）。

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `sanitize_module_data(value: Variant) -> Variant` | 递归清洗数据结构为可序列化纯数据（将 `NaN`/`Inf` 归零，超过 32 层或非纯数据对象置为 `null`）。 | 清洗后的纯数据副本 |
| `can_fit_module_state(module_id: String, version: int, state: Dictionary, max_world_bytes: int = 31457280) -> bool` | 预检写入 `state` 后是否同时满足单模块 `16 MiB`、总模块 `24 MiB` 与整份世界 `max_world_bytes`（默认 `30 MiB`）三项配额上限。 | `bool` |
| `set_module_state(module_id: String, version: int, state: Dictionary) -> bool` | 清洗数据并写入（或覆盖更新）`world.modules` 中指定模块的版本与状态字典。 | `bool` |
| `get_module_state(module_id: String) -> Dictionary` | 读取当前世界 `world.modules` 中已保存的指定模块状态字典深拷贝（不存在时返回 `{}`）。 | `Dictionary` |

---
上一页: [SDK 入口与导入会话](API-Facade-and-Session) | 下一页: [扩展子模块 API](API-Extension-Modules)
