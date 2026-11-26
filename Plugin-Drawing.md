# 自由绘图与墨迹（`drawing`）

> 所属模块标识：`drawing`（Optional）· 获取方式：`builder.drawing()`

`drawing` 支持写入世界画布自由绘图笔触与文字对象（`world.modules.entries["drawing"]`），也支持为实体挂载附着涂鸦组件 `comp_entity_ink.gd`（与 `scene_box` 互斥）。

```gdscript
builder.set_enabled_modules(["drawing"])
var dr = builder.drawing()
var item: Dictionary = dr.make_text_item(floor_uid, Vector2(64, 64), "诊断摘要", Color(0.2, 0.8, 0.4), "sans", 18)
dr.add_world_text(item)
```

## 常量与配额

* `TOOLS`（25 种工具）：`round`, `marker`, `soft`, `ink`, `pencil`, `chalk`, `spray`, `dry`, `line`, `arrow`, `box`, `ellipse`, `polyline`, `polygon`, `bezier`, `freepath`, `dynamic`, `multi`, `calligraphy`, `panel`, `text`, `gradient`, `enclose`, `reference`, `clone`
* `COORDS = ["world", "screen"]`、`LIFE_VALUES = [0, 3, 5, 10, 30]`、`BLEND_MODES = ["multiply", "add", "subtract"]`、`TEXT_FONTS = ["sans", "zhuokai"]`
* 世界绘图配额：`MAX_SAMPLES = 2048`、`MAX_STROKES = 4096`、`MAX_TEXT_ITEMS = 1024`、`MAX_TEXT_LENGTH = 1024`、`MAX_SAMPLES_TOTAL = 120000`
* 实体墨迹配额：`ENTITY_INK_MAX_STROKES = 256`、`ENTITY_INK_MAX_POINTS = 1536`、`ENTITY_INK_MAX_TOTAL = 16000`、`ENTITY_INK_MAX_PATCH_TOTAL = 8 MiB`、`ENTITY_INK_MAX_PATCH_BYTES = 4 MiB + 64 KiB`、`ENTITY_INK_MAX_MARGIN = 25`、`ENTITY_INK_MIN_WIDTH = 0.0005`、`ENTITY_INK_MAX_WIDTH = 0.16`

## 笔触与文字条目字段

世界绘板状态结构为 `{"version": 1, "strokes": Array}`（可选附带 `"visible": bool`，默认为 `true`，仅在 `false` 时显式写入）：
* **普通笔触（`make_stroke_item`）**：包含基础字段 `id`, `floor`, `coords`, `tool`, `points` (`PackedVector2Array`), `pressure` (`PackedFloat32Array`), `color`, `width`, `opacity`, `hardness`, `filled`, `life`, `owner`, `order`；并可选附带以下扩展字段：`blend`, `affine`, `clip`, `secondary`, `width_profile`, `cuts`, `hints`, `image`, `stamp_rect`, `stamp_ref`, `stamp_bytes`。
* **文字条目（`make_text_item`）**：在基础笔触结构（`tool = "text"`）上增加 `text`, `font`, `font_size`，并可选附带 `affine`, `blend`, `clip`。
* **实体墨迹（`make_entity_ink_state`）**：`{"strokes": [{"id", "erase", "color", "width", "opacity", "points", "margin", ("pressure")}], "revision": String}`。

## 公开方法

### `make_stroke_item(...)` / `make_text_item(...)` / `make_text_transform(...)` / `validate_ink_row(...)`
构造或校验世界绘图条目（坐标依据 `coords` 字段取 **`world`** 或屏幕参考系）。

### `make_world_drawing_state` / `validate_world_drawing_state` / `configure_world_drawing` / `configure_drawing` / `add_world_stroke` / `add_world_text` / `get_world_drawing_state`
配置或追加世界画板笔触与文字记录。

### `make_entity_stroke` / `make_entity_ink_state` / `validate_entity_ink_state` / `attach_entity_ink` / `set_entity_ink`
构造、校验并向指定实体挂载 `comp_entity_ink.gd`。
