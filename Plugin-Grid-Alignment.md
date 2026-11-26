# 网格对齐（`grid_alignment`）

> 所属模块标识：`grid_alignment`（Optional）· 获取方式：`builder.grid_alignment()`

`grid_alignment` 配置世界画布的辅助网格线大小、网格原点偏移、线宽、显示颜色及棋子拖拽吸附强度，写入 `world.modules.entries["grid_alignment"]`。

```gdscript
builder.set_enabled_modules(["grid_alignment"])
var res: Dictionary = builder.grid_alignment().configure_grid_alignment({
	"cell_size": 64.0,
	"snap_enabled": true,
	"snap_strength": 0.15,
	"color": Color(0.5, 0.55, 0.65, 0.7),
})
```

## 常量与约束范围

* `MODULE_VERSION = 1`、`SCHEMA = "fus.grid_alignment.config"`、`VERSION = 1`
* `MIN_CELL_SIZE = 8.0`、`MAX_CELL_SIZE = 4096.0`、`MAX_OFFSET = 1000000.0`、`MIN_LINE_WIDTH = 0.5`、`MAX_LINE_WIDTH = 4.0`
* `FIELDS`：`["schema", "version", "cell_size", "offset", "color", "line_width", "snap_enabled", "snap_strength"]`
* `EDITABLE_FIELDS`：`["cell_size", "offset", "color", "line_width", "snap_enabled", "snap_strength"]`

## 状态字典结构

| 字段名 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `schema` / `version` | `"fus.grid_alignment.config"` / `1` | 协议标识与配置版本 |
| `cell_size` | `float = 64.0` | **world** 世界单格像素边长（`8.0–4096.0`） |
| `offset` | `[x, y]`（默认 `[0.0, 0.0]`） | **world** 网格原点偏移（绝对值 `<= 1000000.0`） |
| `color` | `[r, g, b, a]`（`0.0–1.0`） | 网格线 RGBA 浮点颜色 |
| `line_width` | `float = 1.0` | 网格线宽（`0.5–4.0`） |
| `snap_enabled` / `snap_strength` | `bool = true` / `float = 0.1` | 是否开启拖拽吸附及吸附阈值比例 |

## 公开方法

### `default_config() -> Dictionary` / `make_config(cell_size = 64.0, snap_enabled = true, offset = Vector2.ZERO, color = Color(0.5, 0.55, 0.65, 0.7), line_width = 1.0, snap_strength = 0.1) -> Dictionary`
返回默认配置字典或按参数构造标准化配置字典。

### `validate_config(state: Dictionary, allow_empty: bool = true) -> Dictionary`
校验网格配置数值范围与颜色通道合法性。

### `configure_grid(cell_size: float = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> Dictionary` / `configure_grid_alignment(state_or_cell_size = 64.0, ...) -> Dictionary` / `set_config(state)` / `patch_config(patch)` / `get_config() -> Dictionary`
写入完整配置、增量修补部分可编辑字段或读取当前已保存的网格配置。
