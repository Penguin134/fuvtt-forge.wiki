# D&D 机遇卡（`dnd_opportunity`）

> 所属模块标识：`dnd_opportunity`（`[Playtest Blocked]`）· 获取方式：`builder.dnd_opportunity()`

`dnd_opportunity` 面向 2014 与 2024 版 D&D 5e 规则人物卡与遭遇封包持久化。在 Playtest `v0.0.61–v0.0.65` 阶段宿主暂未激活该模块（`playtest_blocked = true`）；在默认 `"preserve"` 策略下，结构经校验与环路检测后将保留写入 `world.modules.entries["dnd_opportunity"]`。

```gdscript
var dnd = builder.dnd_opportunity()
var st: Dictionary = dnd.default_state(2024)
dnd.configure_dnd_opportunity(st)
```

## 常量、配额与字段集合

* `MODULE_VERSION = 1`、`EDITIONS = [2014, 2024]`
* 配额：`MAX_CARDS = 64`、`MAX_EXPLORATION = 128`、`MAX_DELIVERIES = 64`、`MAX_LIMIT = 256`、`MAX_NOTES = 32`
* 枚举：`NOTE_KINDS = ["inventory", "hp_change", "slot_spend", "cross_module"]`、`FORM_JOBS = ["fighter", "rogue", "cleric", "wizard", "ranger"]`、`FORM_SOURCES = ["manual_total", "base_plus_race", "standard_array", "point_buy"]`
* **`CARD_KEYS`（全部 13 项）**：`id`, `edition`, `owner`, `access`, `revision`, `birth`, `form`, `steps`, `prepared`, `offered`, `entity`, `work`, `notes`
* **`FORM_KEYS`（全部 11 项）**：`name`, `job`, `race`, `background`, `source`, `scores`, `skills`, `replace`, `expert`, `enemy`, `terrain`
* **`ENCOUNTER_KEYS`（全部 7 项）**：`profiles`, `actions`, `effects`, `turns`, `marks`, `refills`, `combat`

## 封装形态与公开方法

支持 5 种存档信封格式：`combined: 2`（在 `v1` 上增加 `"health": {"bindings": Dictionary, "events": Dictionary}`）、`combined: 1`（`default_state` 默认格式：`{"combined": 1, "sheets": {"schema": 1, "cards": {}}, "encounter": {}}`，2024 版含 `"opportunity_edition": 2024`）、独立 `sheets`、独立 `encounter` 以及空字典。

### `default_state(edition: int = 2014) -> Dictionary` / `set_edition(edition: int)`
生成指定版本（`2014` 或 `2024`）的默认状态或切换版次。

### `validate_card(card_id, card_var)` / `validate_encounter(encounter_var)` / `validate_state(state_var)`
校验单张角色卡、遭遇表及整体封包（内部通过 `BoundedCloner.has_cycle` 拦截容器键或嵌套环路）。

### `configure_dnd_opportunity(state)` / `set_state(state)` / `get_state()`
校验并读写 `dnd_opportunity` 模块状态。
