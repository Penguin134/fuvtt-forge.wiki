# 拖拽移动（`drag_movement`）

> 所属模块标识：`drag_movement`（Optional）· 获取方式：`builder.drag_movement()`

`drag_movement` 控制桌面上拖拽棋子时的默认移动速率（`world.modules.entries["drag_movement"]`，`STATE_VERSION = 2`），并支持为特定实体挂载 `comp_drag_speed.gd` 覆写个体速度（与 `scene_box` 互斥）。同时它是 [跟随状态（follow）](Plugin-Follow) 的前置依赖模块。

```gdscript
builder.set_enabled_modules(["drag_movement"])
var dm = builder.drag_movement()
dm.configure_default_speed(96.0)
dm.set_entity_speed(hero_id, 128.0)
```

## 常量与状态结构

* `MODULE_VERSION = 1`、`STATE_VERSION = 2`、`DEFAULT_SPEED = 64.0`（历史 v1 默认值为 `256.0`）
* `COMP_DRAG_SPEED_SCRIPT = "res://modules/drag_movement/comp_drag_speed.gd"`
* 世界配置状态：`{"version": 2, "speed": float}`；组件状态：`{"speed": float}`

## 公开方法

### `default_world_config() -> Dictionary` / `make_world_config(speed: float = DEFAULT_SPEED) -> Dictionary` / `validate_world_config(state: Dictionary) -> Dictionary`
生成或校验世界默认速率配置字典。

### `configure_default_speed(speed: float = DEFAULT_SPEED) -> Dictionary` / `configure_drag_movement(state_or_speed)` / `get_world_config() -> Dictionary`
写入或读取世界级拖拽速率配置。

### `make_speed_state(speed: float = DEFAULT_SPEED) -> Dictionary` / `validate_speed_state(state, entity = {}) -> Dictionary`
生成或校验实体速度组件状态。

### `set_entity_speed(entity_id, speed, parked = false, manual = false) -> Dictionary` / `attach_drag_speed(...) -> Dictionary`
为指定实体挂载并设置移动速度组件。
