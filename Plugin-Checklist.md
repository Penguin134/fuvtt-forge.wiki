# 任务清单（`checklist`）

> 所属模块标识：`checklist`（Optional）· 获取方式：`builder.checklist()`

`checklist` 管理游戏内可见的战役目标与任务条目（`world.modules.entries["checklist"]`，`SCHEMA_VERSION = 2`），支持按观众（`all` / `player` / `gm`）过滤并绑定 13 类内置宏触发事件。

```gdscript
builder.set_enabled_modules(["checklist"])
var chk = builder.checklist()
var row: Dictionary = chk.make_row("检查迷雾配置", {"category": "诊断", "audience": "gm", "order": 1})
chk.add_row("", row) # 留空自动生成 32 位十六进制 UID，或传入合法 32 位小写十六进制 UID
```

## 常量、必填字段与宏事件

* `MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`AUDIENCES = ["all", "player", "gm"]`
* 配额：`MAX_ROWS = 128`、`MAX_ORDER = 100000`、`MAX_TITLE = 96`、`MAX_DESCRIPTION = 512`、`MAX_CATEGORY = 48`、`MAX_PLAYER_ID = 128`、`MAX_ENTITY_ID = 128`、`MAX_SOURCE = 2048`、`MAX_LAST_MOTION = 128`
* `REQUIRED_ROW_KEYS`（全部 12 项）：`title`, `description`, `category`, `audience`, `player_id`, `entity_id`, `source`, `manual`, `done`, `archived`, `order`, `last_motion`（另支持可选 `more_entity_ids: Array`）
* `RULE_EVENTS`（13 个内置规则触发事件）：`entity.motion_committed`, `camera.navigated`, `mode.changed`, `selection.changed`, `comp.added`, `comp.removed`, `comp.state_changed`, `drawing.stroke_committed`, `ui.panel_opened`, `entity.spawned`, `floor.changed`, `module.toggled`, `portal.teleported`

## 世界状态与公开方法

世界状态字典：`{"schema": 2, "rows": {<row_id>: row_dict}}`。

### `default_row() -> Dictionary` / `default_state() -> Dictionary` / `make_row(title: String, opts: Dictionary = {}) -> Dictionary`
生成默认任务行或按选项构建完整 12 字段任务字典。

### `validate_macro(source: String) -> Dictionary` / `validate_row(row_var, allow_mod_source = true) -> Dictionary` / `validate_state(state_var, allow_mod_source = true) -> Dictionary`
校验宏事件语法、字符配额及任务行/完整状态字典。

### `configure_checklist(state: Dictionary, allow_mod_source: bool = true) -> Dictionary` / `set_state(state) -> Dictionary` / `add_row(row_id, row, allow_mod_source = true) -> Dictionary` / `add_task(row_id, row) -> Dictionary` / `get_state() -> Dictionary`
写入整表配置、追加单条任务或读取当前清单状态（若 `source` 为 `"mod"` 来源，默认允许 `allow_mod_source = true`）。
