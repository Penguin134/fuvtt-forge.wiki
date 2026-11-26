# 障碍物与墙门绘制（`feature_obstacle_authoring`）

> 所属模块标识：`feature_obstacle_authoring`（Core，默认启用）· 获取方式：`builder.obstacle_authoring()`

`feature_obstacle_authoring` 用于创建带物理/视野阻挡的墙体、门、窗、玻璃墙与空气挖空多边形，或将独立线段挤压为标准墙门四边形，并支持向现有实体挂载 `comp_obstacle.gd` 组件（注意障碍物组件与 `image_flip`、`scene_box` 互斥）。

```gdscript
var obs = builder.obstacle_authoring()
obs.add_segment_wall("w1", "外墙", Vector2(0, 0), Vector2(800, 0), 8.0)
var door_id: String = obs.add_segment_door("d1", "橡木门", Vector2(350, 0), Vector2(450, 0), 8.0, false)
obs.set_door_open(door_id, true)
```

## 常量与枚举

* `COMP_OBSTACLE_SCRIPT = "res://modules/obstacle_authoring/comp_obstacle.gd"`
* `ROLES = ["object", "wall", "air", "door", "window", "glass"]`、`DRAWING_KINDS = ["wall", "air", "door", "window", "glass"]`
* `SHAPE_MODES = ["manual", "drawing"]`、`SHAPE_SCHEMA = 1`
* 配额：`MAX_RADIUS = 4096.0`、`MAX_PATHS = 8192`、`MAX_PATH_POINTS = 200000`、`MAX_SEGMENTS = 400000`

## 几何放置与线段挤压方法

所有坐标与半宽均使用 **`source`** 源文件坐标系，并建议在阶段 1 提交后调用 `builder.finish_geometry_preview()`：

### `add_polygon_obstacle(source_id, name, center_src, polygons_src, kind = "wall", is_open_door = false, enabled = true, layer_uid_override = "") -> String`
以 **`center_src`**（**`source`** 坐标）为中心放置闭合多边形障碍（支持多个 ring 实现带孔洞几何）；快捷方法为 `add_wall`、`add_door`、`add_window`、`add_glass_wall` 与 `add_air_cutout`。

### `add_segment_obstacle(source_id, name, p0_src, p1_src, half_width_src = 6.0, kind = "wall", is_open_door = false, enabled = true, layer_uid_override = "") -> String`
将线段 `[p0_src, p1_src]`（**`source`** 坐标）自动挤压为四边形障碍；快捷方法为 `add_segment_wall`、`add_segment_door`、`add_segment_window` 与 `add_segment_glass_wall`（内部调用 `extrude_segment_to_quad`）。

## 形状构建与组件挂载方法

### `make_circle_shape(diameter: float = 64.0) -> Dictionary` / `make_polygon_shape(paths: Array, basis_size = Vector2(64, 64), segments = PackedVector2Array()) -> Dictionary`
生成标准形状字典，包含键：`schema`、`kind`（`"circle"` 或 `"polygon"`）、`radius`、`basis_size`、`paths`、`segments`、`bounds`、`uid`（可通过 `compute_shape_digest(shape)` 计算指纹）。

### `make_obstacle_state(role = "object", shape_mode = "manual", diameter = 64.0, shape = {}, cache = {}) -> Dictionary`
构造完整组件状态字典 `{"role", "shape_mode", "shape", "cache"}`。

### `attach_obstacle(entity_id, role = "object", shape_mode = "manual", diameter = 64.0, parked = false, manual_parked = false, shape = {}, cache = {}) -> Dictionary`
向已创建实体挂载障碍组件（需注意 `manual_parked = true` 时 `parked` 必须为 `true`）。

### `set_door_open(entity_id: String, is_open: bool) -> bool` / `set_obstacle_enabled(entity_id: String, enabled: bool) -> bool` / `validate_obstacle_state(state: Dictionary) -> Dictionary`
分别切换门的开关状态、调整障碍启用标志以及校验状态字典合法性。
