# 场景边界盒（`scene_box`）

> 所属模块标识：`scene_box`（Optional）· 获取方式：`builder.scene_box()`

`scene_box` 用于组织多场景世界仓库（`world.modules.entries["scene_box"]`，`schema_version: 2`），并在地图上放置可点击跳转目标场景的边界盒实体（`comp_scene_box.gd`）。注意场景盒组件与 `unit`、`obstacle`、`area`、`image_flip`、`portal`、`character_roster_member`、`initiative`、`resource_pool`、`backpack`、`drag_speed`、`follow`、`simple_vision`、`simple_light`、`entity_ink` 均互斥。

```gdscript
builder.set_enabled_modules(["scene_box"])
var sb = builder.scene_box()
var tavern_uid: String = sb.add_scene("橡木酒馆", "1F", Color(0.32, 0.56, 0.44), "", true)
sb.add_scene_box("box_tavern", "进入酒馆", Vector2(400, 300), tavern_uid)
```

## 常量与数据约束

* `MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`COMP_SCHEMA_VERSION = 1`、`MAX_SCENES = 64`、`MAX_VIEWERS = 128`
* `PREVIEW_POLICIES = ["visited_unlock", "always_public", "cover_only"]`、`ENTER_POLICIES = ["players_allowed", "host_only"]`
* 边长范围（**`world`** 像素）：`DEFAULT_SIDE_WORLD = 96.0`、`MIN_SIDE_WORLD = 72.0`、`MAX_SIDE_WORLD = 256.0`

## 仓库状态（`world.modules.entries["scene_box"]`）

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `schema_version` | `int` | 固定为 `2` |
| `entry_scene_uid` / `host_active_scene_uid` | `String` | 玩家入口场景 UID 与主持人当前激活场景 UID |
| `scenes` | `Array[Dictionary]` | 每项包含 `uid`, `name`, `floor_uids`, `default_floor_uid`, `cover_asset` |
| `visited_scenes` / `host_return_stack` / `host_views` | `Dictionary` / `Array` / `Dictionary` | 玩家已访问场景（含 `host` 列表）、主持人返回栈与各场景镜头视角 |

## 公开方法

### `configure_entry_scene(scene_name = "主场景", initial_floor_name = "", cover_asset = "") -> String` / `add_scene(...) -> String`
配置入口场景或追加新场景，返回 32 位 `scene_uid`；配套提供 `add_floor_to_scene`、`move_floor_to_scene`、`set_active_scene`、`set_entry_scene`、`rename_scene`、`set_scene_default_floor`、`set_scene_cover_asset` 与 `set_scene_host_view`（视角坐标为 **`source`**）。

### `has_scenes_configured()` / `get_scene_uids()` / `get_entry_scene_uid()` / `get_active_scene_uid()` / `get_scene_floors` / `get_scene_floor_uids` / `get_scene_default_floor_uid` / `get_scene_for_floor` / `get_scene_record` / `get_world_state()`
查询场景仓库目录、楼层归属与序列化世界状态。

### `make_scene_box_state(...) -> Dictionary`
生成组件状态字典，返回 `{"ok": true, "cover_asset": String, "cover_sanitized": bool, "state": {"schema_version": 1, "target_scene_uid": String, "preview_policy": String, "enter_policy": String, "cover_asset": String, "seed_from_visual": bool}}`。

### `add_scene_box(...) -> String` / `attach_scene_box(...) -> bool` / `validate_comp_scene_box_state` / `validate_scene_repository`
放置新场景盒实体（位置为 **`source`**）、向已有实体挂载 `comp_scene_box` 或校验仓库与组件状态。
