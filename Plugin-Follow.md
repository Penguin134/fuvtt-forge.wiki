# 跟随状态（`follow`）

> 所属模块标识：`follow`（Optional · 前置依赖：`drag_movement`）· 获取方式：`builder.follow()`

`follow` 为实体挂载自动跟随组件 `comp_follow.gd`，使其在桌面上跟随指定目标实体移动。插件内置环路检测，禁止自我跟随（`follow_self_forbidden`）或形成多实体循环跟随链（`follow_cycle`），且与 `scene_box` 互斥。

```gdscript
builder.set_enabled_modules(["drag_movement", "follow"])
var fl = builder.follow()
fl.set_follow_target(pet_id, hero_id, 32.0, true)
```

## 常量与组件状态

* `COMP_FOLLOW_SCRIPT = "res://modules/follow/comp_follow.gd"`
* `DEFAULT_DISTANCE = 16.0`、`MAX_CONTROLLER_ID = 128`
* 组件状态：`{"target_id": String, "controller_id": String, "engaged": bool, "follow_distance": float}`

## 公开方法

### `default_state()` / `make_follow_state(target_id = "", follow_distance = 16.0, engaged = false, controller_id = "") -> Dictionary`
生成默认或指定目标的跟随状态字典。

### `validate_state(state_var, entity: Dictionary = {}, world: Dictionary = {}) -> Dictionary`
校验字段类型、自身跟随及跨实体跟随图成环情况。

### `attach_follow(entity_id, state = {}, parked = false, manual = false) -> Dictionary` / `set_follow(...)` / `set_follow_target(entity_id, target_id, follow_distance = 16.0, engaged = true, controller_id = "", parked = false, manual = false) -> Dictionary`
为实体挂载或快速指定跟随目标。
