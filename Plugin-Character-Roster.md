# 角色名册（`character_roster`）

> 所属模块标识：`character_roster`（Optional · 前置：`unit` 宿主）· 获取方式：`builder.character_roster()`

`character_roster` 控制局内角色名册是否自动收录新单位（`world.modules.entries["character_roster"]`），并通过 `comp_character_roster_member.gd` 记录该角色已向哪些玩家展示或被谁认识（`known_by`）。要求宿主满足单位条件，且与 `scene_box` 互斥。

```gdscript
builder.set_enabled_modules(["character_roster"])
var cr = builder.character_roster()
cr.set_auto_join(true)
cr.attach_roster_member(hero_id, cr.make_member_state({"player_a": "巡林客阿岚"}))
```

## 常量与状态结构

* `MODULE_VERSION = 1`、`COMP_SCHEMA_VERSION = 1`、`MAX_KNOWN_BY_STRING = 128`
* `COMP_ROSTER_MEMBER_SCRIPT = "res://modules/character_roster/comp_character_roster_member.gd"`
* **世界状态**：`{"auto_join": bool}`
* **组件状态**：`{"schema_version": 1, "known_by": {<player_key>: <display_name>}}`（每段字符串 `<= 128` 字符）

## 公开方法

### `default_state()` / `default_member_state()` / `make_member_state(known_by: Dictionary = {}) -> Dictionary`
生成默认世界设置或成员组件状态字典。

### `validate_state(state_var)` / `validate_member_state(state_var, entity: Dictionary = {}, parked: bool = false) -> Dictionary`
校验名册配置与成员组件是否满足 `unit` 宿主条件。

### `configure_character_roster(state)` / `set_auto_join(auto_join: bool)` / `set_state(state)` / `get_state()`
配置或读取世界级名册自动加入开关。

### `attach_character_roster_member(entity_id, state = {}, parked = false, manual = false) -> Dictionary` / `attach_roster_member(...)`
向单位实体挂载 `comp_character_roster_member.gd` 组件。
