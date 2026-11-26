# `WorldBuilder` 核心构建

> 适用版本：`fu_sdk v1.3.0` · 获取方式：`sdk.create_world_builder(session, source_units_per_cell)`

`WorldBuilder` 负责生成标准 `fus.practice.world`（v3）数据结构，自动执行 **`source`（源文件坐标）-> `world`（画布像素坐标，64 px/格）** 换算、维护多场景/楼层/图层树、放置实体与墙门障碍，并输出最终 `.world` 结果。

## 1. 初始化、坐标系与模块门控

### `setup(session: ImportSession, source_units_per_cell: float = 150.0) -> Dictionary`
初始化世界骨架并计算缩放比例 `get_source_to_world_scale()`（`64.0 / source_units_per_cell`）。

### `is_ready() -> bool` / `get_setup_result() -> Dictionary` / `get_world() -> Dictionary` / `to_world_pos(pos_src: Vector2) -> Vector2`
查询就绪状态、底层世界字典并将 **`source`** 坐标点转为 **`world`** 像素坐标。

### `set_enabled_modules(ids: Array)` / `set_module_enabled(module_id: String, enabled: bool) -> bool` / `is_module_enabled(module_id: String) -> bool`
声明随世界存档启用的可选模块；`set_disabled_module_policy(policy)` 支持 `"preserve"`（默认，保留数据并自动停放组件）或 `"skip"`（跳过写入）。

### `get_plugin_sdk(module_id: String) -> RefCounted`
按模块 ID 获取分插件 SDK；亦可直接调用 23 个快捷访问器（如 `edit_mode()`、`floor_system()`、`layer_stack()`、`obstacle_authoring()`、`entity_library()`、`scene_box()`、`simple_fog()`、`drawing()`、`checklist()`、`dice()` 等）。

## 2. 楼层、图层与多场景管理

### `add_floor(name: String, color: Color = Color(0.28, 0.65, 0.40), activate: bool = false) -> String`
新增楼层并返回 `floor_uid`；配套提供 `get_active_floor_uid()`、`set_active_floor(floor_uid)`、`rename_floor(floor_uid, new_name)`。

### `add_layer(name: String, kind: String = "entity", access: String = "all", floor_uid: String = "", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String`
向楼层追加图层（`kind` 支持 `"map"`、`"entity"`、`"obstacle"`、`"area"`），配套提供 `get_layer_uid(kind, floor_uid)` 与 `get_floor_layers(floor_uid)`。

### `configure_entry_scene(scene_name, initial_floor_name = "", cover_asset = "")` / `add_scene(...)` / `add_floor_to_scene(...)`
配置多场景目录、切换当前编辑场景（`set_active_scene`）、指定入口场景（`set_entry_scene`）与镜头视角（`set_scene_host_view`），详情参见 [场景边界盒（scene_box）](Plugin-Scene-Box)。

## 3. 几何预览、实体与障碍物快捷方法

### `begin_bounds_preview(total_items: int, source_bounds: Rect2) -> void` / `finish_geometry_preview() -> bool`
向宿主报告总包围盒并提交阶段 1 几何预览；返回 `false` 时请检查 `session.is_cancelled()` 并中止。

### `add_map_tile(...) -> String` / `add_token(...) -> String` / `add_object_sprite(...) -> String`
向当前激活楼层放置地图瓦片、角色棋子与普通物件；所有位置与尺寸参数均使用 **`source`** 坐标系下的 **`center`** 中心坐标，返回 `entity_id`。

### `add_polygon_obstacle` / `add_segment_obstacle` / `add_wall` / `add_door` / `add_window` / `add_glass_wall` / `add_air_cutout`
放置多边形或线段挤压（`extrude_segment_to_quad`）障碍物；另有线段快捷方法 `add_segment_wall`、`add_segment_door`、`add_segment_window` 与 `add_segment_glass_wall`。

### `add_text_note` / `add_text_pin` / `add_vector_drawing`
放置地图文本注释、图钉标注与矢量涂鸦实体。

## 4. 组件挂载、模块状态与最终导出

### `attach_component(entity_id, script_path, state = {}, parked = false, manual = false) -> bool` / `attach_parked_component(...)`
向实体挂载组件；另有常用快捷挂载 `attach_unit_marker`、`attach_portal`、`attach_simple_vision`、`attach_simple_light`、`add_point_light`、`add_scene_box`、`attach_scene_box` 与 `suppress_entity_fallback_box`。

### `set_module_state(module_id: String, version: int, state: Dictionary) -> bool` / `get_module_state(module_id: String) -> Dictionary`
读写 `world.modules.entries[module_id]`；写前可用 `can_fit_module_state(...)` 检查 30 MiB 总世界预算与 `sanitize_module_data(...)` 清洗不可序列化对象。

### `build_result(source_record_count: int = 0, merged_wall_count: int = 0) -> Dictionary`
汇总并校验最终世界字典。成功返回 `{"ok": true, "world": Dictionary, "counts": {"entities": int, "assets": int, "source_records": int, "merged_walls": int}}`，未初始化返回 `{"ok": false, "reason": "world_builder_not_initialized"}`。
