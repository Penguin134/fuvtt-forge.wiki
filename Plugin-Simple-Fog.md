# 战争迷雾与光照（`simple_fog`）

> 所属模块标识：`simple_fog`（Optional）· 获取方式：`builder.simple_fog()`

`simple_fog` 管理世界全局战争迷雾参数（`FOG_CONFIG_VERSION = 2`，含 `SFH2` 已探索压缩掩码）以及实体的视野组件（`comp_simple_vision.gd`）和动态点光源组件（`comp_simple_light.gd`）。

```gdscript
builder.set_enabled_modules(["simple_fog"])
var fog = builder.simple_fog()
fog.configure_fog({"dm_opacity": 0.3, "history_enabled": true, "hide_unseen_entities": true})
fog.attach_vision(hero_id, 640.0, 360.0, false)
fog.add_point_light("torch_1", Vector2(300, 300), 480.0, 360.0, "火把")
```

## 常量与配额

* `MODULE_VERSION = 1`、`FOG_CONFIG_VERSION = 2`、`MAX_VIEWERS = 128`
* `EFFECT_IDS = [0, 1, 2, 4, 6]`、`SHADOW_FILTERS = [0, 1, 2]`
* `MAX_EXPLORATION_COMPRESSED_BYTES = 4 MiB`、`MAX_EXPLORATION_UNCOMPRESSED_BYTES = 64 MiB`

## 全局迷雾配置（`default_fog_config()` 全量字段）

| 字段名 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `version` | `int = 2` | 迷雾配置版本 |
| `unseen_color` / `visible_tint` | `Color.BLACK` / `Color.TRANSPARENT` | 未探索与当前可见区域色调（`0.0–1.0`） |
| `unseen_effect` / `visible_effect` / `history_effect` | `int = 0` | 效果编号，须属于 `EFFECT_IDS` |
| `history_enabled` / `history_color` | `bool = false` / `Color(0, 0, 0, 0.55)` | 是否启用探索记忆迷雾及对应色调 |
| `dm_opacity` | `float = 0.30` | 主持人视图下的迷雾不透明度 |
| `vision_threshold` / `vision_feather` | `float = 0.5` / `0.04` | 视野遮罩阈值与边缘羽化宽度 |
| `shadow_filter` / `shadow_smooth` | `int = 0` / `0.0` | 阴影过滤档位（`0, 1, 2`）与平滑参数 |
| `hide_unseen_entities` | `bool = true` | 是否自动隐藏迷雾外实体 |
| `exploration`（可选） | `PackedByteArray` | 以 `SFH2` 魔数开头的压缩探索历史掩码 |

## 公开方法

### `default_fog_config()` / `make_fog_config(overrides)` / `validate_fog_config(cfg)` / `configure_fog(cfg)` / `get_fog_config()`
构造、校验并写入全局迷雾配置；另外提供 `coerce_color` 与 `is_valid_exploration_bytes` 辅助方法。

### `make_vision_state(...)` / `make_light_state(...)` / `validate_vision_state(...)` / `validate_light_state(...)`
生成或校验组件状态字典：`{"enabled": bool, "requires_light": bool, "radius": float, "view_angle": float}`（光源固定 `requires_light: false`）。

### `attach_vision(entity_id, radius = 640.0, view_angle_deg = 360.0, requires_light = false, enabled = true, parked = false, manual = false) -> Dictionary`
为实体挂载视野组件（半径单位为 **`world`** 像素，视角 `0.0–360.0`）。

### `attach_light(entity_id, radius = 640.0, view_angle_deg = 360.0, enabled = true, parked = false, manual = false) -> Dictionary` / `add_point_light(source_id, center_src, radius_world, view_angle_deg = 360.0, name = "Light", ...) -> String`
为已有实体挂载光源组件，或直接以 **`source`** 坐标创建一个带点光源组件的新实体并返回实体 ID（`String`）。
