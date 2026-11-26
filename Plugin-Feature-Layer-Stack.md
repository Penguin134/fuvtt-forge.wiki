# 图层栈（`feature_layer_stack`）

> 所属模块标识：`feature_layer_stack`（Core，默认启用）· 获取方式：`builder.layer_stack()`

`feature_layer_stack` 基于 `fus.floor_layers.v2` 契约管理每层楼内的有序图层栈（默认自动创建 `map`、`entity`、`obstacle` 三个基础图层，按需可追加 `area` 等自定义图层），控制图层的可见性、锁定状态及角色/主持人访问策略。

```gdscript
var layers = builder.layer_stack()
var gm_layer: String = layers.add_layer("GM 暗层", "entity", "host", "", [], false, false, true)
layers.set_layer_access(gm_layer, "players", ["player_rogue"])
```

## 常量与配额

* `SCHEMA = "fus.floor_layers.v2"`（兼容历史 `"fus.floor_layers.v1"`）
* `DEFAULT_KINDS = ["map", "entity", "obstacle"]`、`KINDS = ["map", "entity", "obstacle", "area"]`
* `ACCESS_POLICIES = ["all", "host", "players"]`
* 配额：`MAX_FLOORS = 512`、`MAX_LAYERS_PER_FLOOR = 256`、`MAX_TOTAL_LAYERS = 4096`、`MAX_SELECTED_VIEWERS = 128`、`MAX_NAME_LENGTH = 96`、`MAX_VIEWER_KEY_LENGTH = 160`

## 公开方法

### `add_layer(name, kind = "entity", access = "all", floor_uid = "", viewers = [], locked = false, visible = true, persistent = true) -> String`
向指定楼层（留空取当前激活楼层）追加图层并返回 `layer_uid`。

### `get_layer_uid(kind: String, floor_uid: String = "") -> String` / `get_floor_layers(floor_uid: String = "") -> Array`
获取指定类型的首个图层 UID 或楼层内全部图层记录。

### `get_layer(layer_uid: String) -> Dictionary`
读取单个图层完整记录，包含字段：`layer_uid`、`name`、`kind`、`visible`、`locked`、`persistent`、`access`、`viewers`。

### `set_layer_visibility(layer_uid: String, visible: bool) -> bool` / `set_layer_locked(layer_uid: String, locked: bool) -> bool` / `rename_layer(layer_uid: String, new_name: String) -> bool`
修改图层的显隐开关、编辑锁定或显示名称。

### `set_layer_access(layer_uid: String, access: String, viewers: Array = []) -> bool`
设置访问权限策略（`"all"`、`"host"` 或 `"players"`）；当为 `"players"` 时由 `viewers` 指定可见玩家标识列表。

### `set_default_layer(floor_uid: String, layer_uid: String) -> bool` / `set_editor_view(floor_uid: String, layer_uid: String, all_unlocked: bool = false) -> bool`
设置楼层默认放置图层与主持人打开地图时的初始编辑聚焦图层。

### `validate_layer_catalog(world: Dictionary = {}) -> Dictionary`
校验全部楼层图层栈是否符合 `fus.floor_layers.v2` 规范，返回 `{"ok": bool, "errors": Array}`。
