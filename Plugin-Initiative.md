# 先攻追踪（`candidate_initiative`）

> 所属模块标识：`candidate_initiative`（Optional）· 获取方式：`builder.candidate_initiative()`

`candidate_initiative` 管理遭遇战先攻列表、轮次状态与排序设置（`world.modules.entries["candidate_initiative"]`，`SCHEMA_VERSION = 2`），并通过 `comp_initiative.gd` 为参战单位设置先攻值与行动标志（要求 `unit` 宿主，且与 `scene_box` 及 `obstacle` 互斥）。

```gdscript
builder.set_enabled_modules(["candidate_initiative"])
var init_sdk = builder.candidate_initiative()
var st: Dictionary = init_sdk.default_state()
st["phase"] = "preparing"
init_sdk.configure_encounter(st)
init_sdk.attach_combatant(hero_id, 18, 3, true, false, true)
```

## 常量与配额

* `MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`PHASES = ["idle", "preparing", "active", "ended"]`
* `MAX_MEMBERS = 1000`、`MAX_INITIATIVE = 9999`、`MAX_MODIFIER = 999`、`MAX_ROUND = 1000000000`、`MAX_STARTING_ROUND = 99`、`MAX_COUNTER = 9007199254740991`

## 世界状态与组件状态

* **世界状态（`schema: 2`）**：包含 `schema`、`world_id`（建议格式 `campaign:<32hex>`）、`phase`、`members`（`[{"entity_id": String, "tie_order": int}]`）、`current_id`、`round`、`generation`、`revision`、`settings`（`{"descending": bool, "starting_round": int, "show_bar": bool}`）；同时兼容旧版 `schema: 1` 及 `legacy` / `legacy_imported` 字段。
* **组件状态（`comp_initiative`）**：`{"count": int, "modifier": int, "active": bool, "defeated": bool, "rolled": bool}`。

## 公开方法

### `default_settings()` / `default_state(world_id = "world")` / `default_component_state()` / `make_combatant_state(count = 0, modifier = 0, active = true, defeated = false, rolled = false)`
生成默认先攻表与参战者状态字典。

### `validate_state(state_var, in_legacy = false)` / `validate_component_state(state_var, entity = {}, parked = false)`
校验先攻世界状态与参战组件数据约束。

### `configure_initiative(state)` / `configure_encounter(state)` / `set_state(state)` / `get_state()`
写入或读取遭遇战先攻数据。

### `attach_initiative(entity_id, state = {}, parked = false, manual = false)` / `attach_combatant(entity_id, count = 0, modifier = 0, active = true, defeated = false, rolled = false, parked = false, manual = false)`
向单位实体挂载先攻组件。
