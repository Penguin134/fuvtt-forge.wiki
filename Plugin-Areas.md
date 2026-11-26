# 触发区域（`areas`）

> 所属模块标识：`areas`（Optional）· 获取方式：`builder.areas()`

`areas` 管理地图上的 `area` 类型图层并向实体挂载 `comp_area.gd` 区域组件，用于划定触发范围或作为 [传送门（portal）](Plugin-Portal) 的承载宿主。注意区域组件与 `image_flip`、`scene_box` 互斥。

```gdscript
builder.set_enabled_modules(["areas"])
var ar = builder.areas()
var layer_uid: String = ar.add_area_layer("陷阱区", "", "host")
var ring := [PackedVector2Array([Vector2(-64, -64), Vector2(64, -64), Vector2(64, 64), Vector2(-64, 64)])]
var res: Dictionary = ar.add_area_entity("trap_1", "落石区域", Vector2(400, 400), Vector2(128, 128), ring, 1.5, false, "", layer_uid)
```

## 常量与状态结构

* `COMP_AREA_SCRIPT = "res://modules/areas/comp_area.gd"`、`AREA_LAYER_KIND = "area"`、`AREA_SCHEMA = "fus.area.v1"`
* `MAX_RADIUS_IN_CELLS = 256.0`、`CONFLICT_COMPONENT_IDS = ["image_flip", "scene_box"]`
* 组件状态：`{"removed": bool, "radius_in_cells": float}`

## 公开方法

### `make_area_state(radius_in_cells: float = 1.0, removed: bool = false) -> Dictionary` / `validate_area_state(state, entity = {}) -> Dictionary`
生成或校验区域组件状态（半径须在 `0.0..256.0` 格内）。

### `attach_area(entity_id, radius_in_cells = 1.0, removed = false, parked = false, manual = false) -> Dictionary`
向已有实体挂载 `comp_area.gd` 组件。

### `add_area_layer(name = "区域", floor_uid = "", access = "host", viewers = [], locked = false, visible = true, persistent = true) -> String`
快速在指定楼层创建 `kind = "area"` 图层并返回 `layer_uid`。

### `add_area_entity(source_id, name, center_src, size_src, paths_local, radius_in_cells = 1.0, removed = false, floor_uid = "", layer_uid_override = "", parked = false, manual = false, fill_color = DEFAULT_FILL_COLOR, line_color = DEFAULT_LINE_COLOR) -> Dictionary`
创建带矢量多边形轮廓并自动挂载 `comp_area` 的区域实体，其中 `center_src` 与 `size_src` 采用 **`source`** 坐标，`paths_local` 为 **`center`** 局部坐标。
