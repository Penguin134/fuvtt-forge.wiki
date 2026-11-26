# 掷骰系统（`dice`）

> 所属模块标识：`dice`（Optional）· 获取方式：`builder.dice()`

`dice` 管理世界级掷骰历史、快捷骰子组合（`combos`）、工作区偏好（主题、动画、可见性）与归档段，写入 `world.modules.entries["dice"]`（`SCHEMA_VERSION = 5`）。

```gdscript
builder.set_enabled_modules(["dice"])
var dice = builder.dice()
dice.add_combo("火球术伤害", "8d6", "火焰伤害")
var parsed: Dictionary = dice.parse_expression("2d6 + 1d20 + 5")
```

## 常量与配额

* `MODULE_VERSION = 1`、`SCHEMA_VERSION = 5`、`WORKSPACE_SCHEMA_VERSION = 4`
* `HISTORY_SCHEMA = "fus.candidate.dice.history.v1"`、`RESULT_SCHEMA = "fus.candidate.dice.result.v1"`
* `DICE_TYPES = {"d4": 4, "d6": 6, "d8": 8, "d10": 10, "d12": 12, "d20": 20, "d100": 100}`
* `THEMES = ["royal_ember_resin", "godot_blue_cat_eye"]`、`VISIBILITIES = ["public", "private"]`
* `PRESENTATIONS = ["queued", "presenting", "presented", "failed", "cancelled", "skipped"]`
* 配额：`MAX_INPUT_LENGTH = 256`、`MAX_PHYSICAL_DICE = 20`、`MAX_MODIFIER = 9999`、`MAX_TOTAL = 999999`、`MAX_COMBOS = 32`、`MAX_HISTORY = 512`、`MAX_HISTORY_PHYSICAL_DICE = 1024`

## 核心结构（`schema_version: 5`）

* **顶层键**：`schema_version`, `history`, `workspace`, `ownership`, `archive`
* **`workspace` 键**：`schema_version` (`4`), `simple_result`, `animate`, `combos` (`[{"id", "name", "expr", "label"}]`), `hidden_history_count`, `draft`, `visibility`, `theme_id`
* **`result` 键（`RESULT_KEYS`）**：`schema`, `request_id`, `epoch`, `origin`, `expr`, `dice`, `total`, `modifier`, `winner_idx`, `adv_kind`, `set_count`
* **`die` 单骰键（`DIE_KEYS`）**：`type`, `value`, `subtract`, `loser`, `set`, `burst`

## 公开方法

### `default_workspace()` / `default_state(world_id = "world")` / `make_combo(name, expr, label = "", combo_id = "")`
生成默认掷骰工作区/世界状态或快捷组合记录。

### `validate_expression(raw, allow_legacy = false)` / `parse_expression(raw, allow_legacy = false)` / `validate_workspace(ws_var, total_history_count = 0)` / `validate_state(state_var)`
解析并校验掷骰公式、工作区及完整掷骰模块状态。

### `configure_dice(state)` / `set_state(state)` / `add_combo(name, expr, label = "", combo_id = "")` / `get_state()`
写入完整配置或向工作区追加快捷骰子组合。
