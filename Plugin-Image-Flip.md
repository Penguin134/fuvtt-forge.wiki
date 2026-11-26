# 图像翻转（`image_flip`）

> 所属模块标识：`image_flip`（Optional）· 获取方式：`builder.image_flip()`

`image_flip` 为地图瓦片、物件或棋子实体挂载 `comp_image_flip.gd` 组件，用于控制贴图的水平与垂直镜像翻转。该组件与 `obstacle`、`area` 及 `scene_box` 互斥。

```gdscript
builder.set_enabled_modules(["image_flip"])
var res: Dictionary = builder.image_flip().attach_flip(tile_id, true, false)
```

## 常量与组件状态

* `COMP_IMAGE_FLIP_SCRIPT = "res://modules/image_flip/comp_image_flip.gd"`
* `CONFLICT_COMPONENT_IDS = ["obstacle", "area", "scene_box"]`
* 组件状态结构：`{"horizontal": bool, "vertical": bool}`

## 公开方法

### `make_flip_state(horizontal: bool = false, vertical: bool = false) -> Dictionary`
生成镜像翻转状态字典。

### `validate_flip_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary`
校验状态字段类型及目标实体是否存在互斥组件，返回 `{"ok": bool, "errors": Array[String]}`。

### `attach_flip(entity_id, horizontal = false, vertical = false, parked = false, manual = false) -> Dictionary`
向实体挂载翻转组件；另有等价方法 `set_flip`、`attach_image_flip` 与 `set_image_flip`。
