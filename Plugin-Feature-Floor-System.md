# 楼层系统（`feature_floor_system`）

> 所属模块标识：`feature_floor_system`（Core，默认启用）· 获取方式：`builder.floor_system()`

`feature_floor_system` 管理世界内的多楼层目录（最多 `512` 层），支持创建、重命名、调色、排序、切换当前活动楼层以及配置玩家已访问楼层记录。

```gdscript
var floors = builder.floor_system()
var b1_uid: String = floors.add_floor("地下一层", Color(0.25, 0.35, 0.55), true)
floors.set_floor_color(b1_uid, Color(0.30, 0.42, 0.65))
```

## 常量上限

* `FLOOR_IDENTITY_VERSION = 1`、`MAX_FLOORS = 512`、`MAX_NAME_LENGTH = 96`、`UI_RENAME_MAX_LENGTH = 24`、`MAX_PLAYER_ID_LENGTH = 128`
* `DEFAULT_FLOOR_COLOR = Color(0.28, 0.65, 0.40)`

## 公开方法

### `add_floor(name: String, color: Color = DEFAULT_FLOOR_COLOR, activate: bool = false) -> String`
追加新楼层并返回 32 位 `floor_uid`；传入 `activate = true` 时同步设为当前激活楼层。

### `set_active_floor(floor_uid: String) -> bool` / `get_active_floor_uid() -> String`
切换或查询当前用于放置实体的激活楼层 UID。

### `rename_floor(floor_uid: String, new_name: String) -> bool` / `set_floor_color(floor_uid: String, color: Color) -> bool`
修改楼层显示名称或标签颜色（`Color` 通道 `0.0–1.0`）。

### `reorder_floor(floor_uid: String, target_index: int) -> bool`
调整楼层在列表中的排序位置。

### `get_floors() -> Array` / `get_floor(floor_uid: String) -> Dictionary`
查询全部或单个楼层记录；单条楼层记录字典包含字段：`floor_uid`（32 位 UID）、`id`（整数序号）、`name`（显示名称）与 `color`（`Color`）；楼层下的图层列表需通过 `builder.layer_stack().get_floor_layers(floor_uid)` 查询。

### `set_player_floor_visits(player_id: String, floor_uids: Array) -> bool` / `get_player_floor_visits(player_id: String) -> Array`
预置或读取指定玩家已解锁访问的楼层 UID 列表（用于迷雾/视角限制）。

### `validate_floors(world: Dictionary = {}) -> Dictionary`
校验楼层目录完整性与数量配额，返回 `{"ok": bool, "errors": Array}`。
