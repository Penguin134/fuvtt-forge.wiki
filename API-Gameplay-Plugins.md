# 玩法、数值、角色与规则插件 SDK

> 本页收录 `fu_sdk v1.3.0` 中 9 个面向桌面玩法、数值状态、角色与规则引擎的分插件 SDK：7 个常规可选模块（`checklist`、`resource_pool`、`character_roster`、`backpack`、`follow`、`candidate_initiative`、`dice`）以及 2 个在 Steam Playtest `v0.0.61–v0.0.62` 中处于激活阻断状态的模块（`campaign_time`、`dnd_opportunity`）。

## 通用生命周期与 Playtest 阻断兼容说明

以下全部 9 个分插件 SDK 均通过 `builder.<shortcut>()` 或 `builder.get_plugin_sdk("<id>")` 获取，具备统一的 `configure(...)`、`is_enabled() -> bool` 与 `get_availability() -> Dictionary` 接口，并遵守统一的模块治理协议：

* **未启用模块的 `"preserve"` 与 `"skip"` 行为**：默认 `"preserve"` 策略允许导入器在警告后将合规状态写入 `world.modules` 或以 `parked = true` 停放实体组件；若设为 `"skip"`，调用未启用模块将返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<id>"}`。
* **`[Playtest Blocked]` 模块说明**：在 Steam Playtest `v0.0.61–v0.0.62` 客户端中，`campaign_time` 与 `dnd_opportunity` 默认标记为 `playtest_blocked = true`。在 `"preserve"` 策略下，这两个 SDK 仍会完整执行 Schema 校验并安全保存结构化数据（返回 `preserved: true` 与 `status: "playtest_blocked"`）并发出提醒；在 `"skip"` 策略下则跳过写入。

---

## 1. `checklist`（任务清单与规则自动化宏）

* **获取**：`builder.checklist()` · **模块类型**：可选（`world_module_key = "checklist"`，`network_version = 1`）
* **前置依赖**：`feature_component_sync`
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`MAX_ROWS = 128`、`MAX_ORDER = 100000`、`MAX_TITLE = 96`、`MAX_DESCRIPTION = 512`、`MAX_CATEGORY = 48`、`MAX_PLAYER_ID = 128`、`MAX_ENTITY_ID = 128`、`MAX_SOURCE = 2048`、`MAX_LAST_MOTION = 128`、`AUDIENCES = ["all", "player", "gm"]`、`REQUIRED_ROW_KEYS`（12 键：`title`, `description`, `category`, `audience`, `player_id`, `entity_id`, `source`, `manual`, `done`, `archived`, `order`, `last_motion`；可选 `more_entity_ids`）。

**全部 13 个受支持的规则宏事件（`RULE_EVENTS`）及允许引用的字段**：

| 事件名 | 宏表达式内允许引用的事件/任务字段 |
| :--- | :--- |
| `entity.motion_committed` | `event.cause`, `event.player_id`, `event.entity_id`, `task.player_id`, `task.entity_id` |
| `camera.navigated` | `event.kind` |
| `mode.changed` | `event.old`, `event.new` |
| `selection.changed` | `event.count`, `event.entity_id`, `event.entity_name`, `task.entity_id` |
| `comp.added` / `comp.removed` / `comp.state_changed` | `event.comp_id`, `event.entity_id`, `event.entity_name`, `task.entity_id` |
| `drawing.stroke_committed` | `event.op`, `event.coords`, `event.tool` |
| `ui.panel_opened` | `event.panel_id`, `event.source`, `event.tab_id` |
| `entity.spawned` | `event.entity_id`, `event.entity_name`, `event.entity_type`, `task.entity_id` |
| `floor.changed` | `event.floor_uid`, `event.floor_name` |
| `module.toggled` | `event.module_id`, `event.enabled` |
| `portal.teleported` | `event.entity_id`, `event.entity_name`, `task.entity_id` |

> **宿主宏语法兼容提示（`allow_mod_source`）**：
> 1. 宿主规则解析器仅执行 `""` 或标准 `on <event>:` 宏脚本（支持 `if <cond>:` 比较 `==`/`!=`/`>=`/`and`/`or`，每个 `on` 块必须至少包含一条 `task.complete_once()` 或带 `return`）。
> 2. 为兼容历史插件元数据，`validate_row`/`validate_state`/`configure_checklist`/`add_row` 默认 `allow_mod_source = true`，允许 `source` 以 `"mod:<id>"` 开头并记录一条 `LogBus` 兼容提醒；传入 `allow_mod_source = false` 可强制按宿主要求拒收 `"mod:"` 来源标记。
> 3. 其他硬性约束：`archived = true` 时 `done` 必须为 `true`（`archived_requires_done`）；`audience == "player"` 时 `player_id` 不可为空（`player_audience_requires_player_id`）；使用 `more_entity_ids` 时主 `entity_id` 不可为空且所有关联 ID 为互异 32 位 hex（最多 `127` 个）。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_row() -> Dictionary` / `default_state() -> Dictionary` | 返回默认任务行模板与默认根状态 `{"schema": 2, "rows": {}}`。 |
| `make_row(title: String, opts: Dictionary = {}) -> Dictionary` | 根据标题与可选覆盖字典（`description`, `category`, `audience`, `player_id`, `entity_id`, `more_entity_ids`, `source`, `manual`, `done`, `archived`, `order`, `last_motion`）构造任务行。 |
| `validate_macro(source: String) -> Dictionary` | 解析并校验 `on <event>:` 宏语法，成功返回 `{"ok": true, "ops": Array}`，失败返回 `{"ok": false, "reason": ...}`。 |
| `validate_row(row_var: Variant, allow_mod_source: bool = true) -> Dictionary` / `validate_state(state_var: Variant, allow_mod_source: bool = true) -> Dictionary` | 校验单行任务或整个清单状态（`32768` 访问预算深拷贝）。 |
| `configure_checklist(state: Dictionary, allow_mod_source: bool = true) -> Dictionary` | 校验并覆盖写入 `world.modules["checklist"]`（别名 `set_state`），返回 `{"ok": true, "config", "enabled", "policy", "preserved"}`。 |
| `add_row(row_id: String, row: Dictionary, allow_mod_source: bool = true) -> Dictionary` | 增量向当前清单追加或更新任务行（`row_id` 为空时自动生成确定性 32 位 hex ID，别名 `add_task`）。 |
| `get_state() -> Dictionary` | 读取当前世界保存的清单状态深拷贝。 |

---

## 2. `resource_pool`（数值资源条与消费凭据）

* **获取**：`builder.resource_pool()` · **模块类型**：可选（`world_module_key = "resource_pool"`，`network_version = 2`）
* **前置依赖**：`feature_edit_mode`、`feature_component_sync`
* **组件路径**：`COMP_RESOURCE_POOL_SCRIPT = "res://scenes/candidates/resource_pool/comp_resource_pool.gd"`
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 1`、`LIMIT = 256`（最多定义或挂载 256 项资源）、`MAX_VALUE = 1000000000.0`、`MAX_NAME_LENGTH = 160`、`MAX_SOURCE_LENGTH = 128`、`MAX_KEY_LENGTH = 64`、`MAX_RECEIPTS = 64`、`MAX_COST_ROUND = 999999999999`、`DISPLAY_MODES = ["bar", "number", "count"]`、`VISIBILITY_MODES = ["public", "controllers", "host"]`、`RECEIPT_STATUSES = ["paid", "cancelled", "undone"]`。
* **格式与互斥约束**：资源 ID 格式必须为 `<source>:<key>`；`color` 必须为 `#rrggbbaa`（8 位 hex）；`0.0 <= current <= maximum <= 1e9`；实体组件状态禁止持久化瞬态键 `"presentation"`（`ephemeral_presentation_not_persisted`）；与 `scene_box` 互斥。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` / `default_component_state() -> Dictionary` | 返回世界定义表 `{"schema_version": 1, "definitions": {}}` 与实体数值表 `{"schema_version": 1, "values": {}}`。 |
| `is_valid_resource_id(raw_id: Variant) -> bool` | 检验 `<source>:<key>` 格式合法性。 |
| `make_definition(key_or_id: String, name: String, maximum: float, color_hex: String = "#4d8ae6ff", display: String = "bar", visibility: String = "public") -> Dictionary` | 构造单个资源定义字典（若传入无冒号 `key` 则自动补全前缀）。 |
| `validate_definition(raw: Variant, expected_id: String = "", required_source: String = "") -> Dictionary` / `validate_definitions_state(state_var: Variant) -> Dictionary` / `validate_state(state_var: Variant) -> Dictionary` / `validate_component_state(state_var: Variant, entity: Dictionary = {}) -> Dictionary` | 校验世界定义或实体资源数值状态。 |
| `make_entity_state(values: Dictionary = {}) -> Dictionary` | 构造实体资源组件状态字典。 |
| `configure_resource_pool(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 覆盖写入或读取 `world.modules["resource_pool"]`。 |
| `define_resource(key_or_id: String, name: String, maximum: float, color_hex: String = "#4d8ae6ff", display: String = "bar", visibility: String = "public") -> Dictionary` | 增量定义一项新资源（自动合并进当前 `definitions`）。 |
| `attach_resource_pool(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载 `comp_resource_pool.gd`。 |
| `set_entity_resource(entity_id: String, resource_id: String, current: float, maximum: float = -1.0, parked: bool = false, manual: bool = false) -> Dictionary` | 便捷设置或更新单个实体上某资源的当前值与上限（`maximum == -1.0` 时自动取 `current`）。 |

---

## 3. `character_roster`（角色名册与认领归属）

* **获取**：`builder.character_roster()` · **模块类型**：可选（`world_module_key = "character_roster"`，`network_version = 1`）
* **前置依赖**：`feature_component_sync`、`feature_edit_mode`
* **组件路径**：`COMP_ROSTER_MEMBER_SCRIPT = "res://modules/character_roster/comp_character_roster_member.gd"`
* **核心常量与约束**：`MODULE_VERSION = 1`、`COMP_SCHEMA_VERSION = 1`、`MAX_KNOWN_BY_STRING = 128`。非停放挂载（`parked = false`）严格要求宿主实体满足 `ValidationUtils.is_unit_host(entity)`（否则报 `character_roster_member_requires_unit_host`）；与 `scene_box` 互斥；`known_by` 字典键值均须非空、`<= 128` 字符且不含控制字符。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` / `default_member_state() -> Dictionary` | 返回 `{"auto_join": false}` 与 `{"schema_version": 1, "known_by": {}}`。 |
| `make_member_state(known_by: Dictionary = {}) -> Dictionary` | 构造名册成员组件状态。 |
| `validate_state(state_var: Variant) -> Dictionary` / `validate_member_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验世界级配置与实体成员状态。 |
| `configure_character_roster(state: Dictionary) -> Dictionary` / `set_auto_join(auto_join: bool) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 写入或读取 `world.modules["character_roster"]`（控制新玩家加入时是否自动入册）。 |
| `attach_character_roster_member(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为棋子挂载 `comp_character_roster_member.gd`（别名 `attach_roster_member`）。 |

---

## 4. `backpack`（16 格实体背包）

* **获取**：`builder.backpack()` · **模块类型**：可选（`network_version = 3`） · **前置依赖**：`feature_edit_mode`、`feature_component_sync`
* **组件路径**：`COMP_BACKPACK_SCRIPT = "res://modules/backpack/comp_backpack.gd"`
* **核心常量与约束**：`SLOT_COUNT = 16`（槽位键为字符串 `"0".."15"`）、`MAX_STACK = 999`、`MAX_NAME_LENGTH = 48`、`MAX_NOTE_LENGTH = 160`、`MAX_RECEIPTS = 256`、`MAX_ITEM_BYTES = 8192`。非停放挂载要求 `is_unit_host(entity)`（`backpack_requires_unit_host`）；与 `scene_box` 互斥；物品 `qty ∈ [1, 999]`；额外字段须为纯数据（深度 `<= 32`、有限数值）且单物品 `var_to_bytes(item).size() <= 8192`；可选 `revision` 为 64 位十六进制（允许大写）。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` | 返回 `{"revision": "", "slots": {}}`。 |
| `make_item(name: String, qty: int = 1, note: String = "", extra_fields: Dictionary = {}) -> Dictionary` | 构造单件背包物品字典。 |
| `validate_item(item_var: Variant) -> Dictionary` / `validate_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验单件物品或完整 16 格背包状态（含体积与接收凭据检查）。 |
| `attach_backpack(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为单位挂载 `comp_backpack.gd`（别名 `set_backpack`）。 |
| `add_item(entity_id: String, item: Dictionary, slot_index: int = -1, parked: bool = false, manual: bool = false) -> Dictionary` | 向实体背包追加物品（`slot_index = -1` 时自动挑选 `0..15` 中首个空闲槽位；满包或越界返回 `backpack_full_or_invalid_slot`）。 |

---

## 5. `follow`（棋子自动跟随）

* **获取**：`builder.follow()` · **模块类型**：可选（`network_version = 1`） · **前置依赖**：`drag_movement`
* **组件路径**：`COMP_FOLLOW_SCRIPT = "res://modules/follow/comp_follow.gd"`
* **核心常量与约束**：`DEFAULT_DISTANCE = 16.0`、`MAX_CONTROLLER_ID = 128`。`follow_distance` 严格要求为非负有限 `float`；禁止跟随自身（`follow_self_forbidden`）并自动沿实体图检测多跳跟随环路（最多 `1024` 跳，成环报 `follow_cycle`）；与 `scene_box` 互斥。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` | 返回 `{"target_id": "", "controller_id": "", "engaged": false, "follow_distance": 16.0}`。 |
| `make_follow_state(target_id: String = "", follow_distance: float = 16.0, engaged: bool = false, controller_id: String = "") -> Dictionary` | 构造跟随组件状态字典。 |
| `validate_state(state_var: Variant, entity: Dictionary = {}, world: Dictionary = {}) -> Dictionary` | 校验字段类型、自跟随与多跳环路。 |
| `attach_follow(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 挂载 `comp_follow.gd`（别名 `set_follow`）。 |
| `set_follow_target(entity_id: String, target_id: String, follow_distance: float = 16.0, engaged: bool = true, controller_id: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 一步绑定跟随目标 `target_id` 并挂载组件。 |

---

## 6. `candidate_initiative`（先攻回合与战斗追踪）

* **获取**：`builder.candidate_initiative()` · **模块类型**：可选（`world_module_key = "candidate_initiative"`，服务能力 `initiative.manual`，`network_version = 2`）
* **前置依赖**：`feature_networking`、`feature_component_sync`、`feature_edit_mode`
* **组件路径**：`COMP_INITIATIVE_SCRIPT = "res://scenes/candidates/initiative/components/comp_initiative.gd"`
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`PHASES = ["idle", "preparing", "active", "ended"]`、`MAX_MEMBERS = 1000`、`MAX_INITIATIVE = 9999`、`MAX_MODIFIER = 999`、`MAX_ROUND = 1000000000`、`MAX_STARTING_ROUND = 99`、`MAX_COUNTER = 9007199254740991`、`MAX_WORLD_ID_LENGTH = 256`。

> **跨战役 `world_id` 警告与状态不变量**：
> * 宿主载入世界时 `apply_module_state` 会比对 `world_id` 与目标战役 UID：当传入的 `world_id` 不是 `"campaign:<32hex>"` 形式时，SDK 会发出一条兼容警告（建议同时在单位棋子上挂载 `comp_initiative` 以便客户端按实体重建参战列表）。
> * 阶段不变量：`idle` 要求 `members == []`、`round == 0`、`current_id == ""`；`preparing` 要求 `round == 0`、`current_id == ""`；`active` 要求 `round >= 1` 且 `current_id` 存在于 `members` 中；`ended` 要求 `round >= 1` 且 `current_id == ""`。Schema v2 禁止成员自带 `initiative` 字段（`schema2_forbids_member_initiative`），`tie_order` 须等于数组下标 `0..N-1`。
> * 实体组件 `comp_initiative` 始终与 `scene_box` 互斥；非停放挂载时要求 `is_unit_host` 且禁止挂载在 `obstacle`/`wall`/`map` 或障碍物矢量绘图实体上。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_settings() -> Dictionary` / `default_state(world_id: String = "world") -> Dictionary` / `default_component_state() -> Dictionary` | 返回先攻默认设置 `{"descending": true, "starting_round": 1, "show_bar": true}`、Schema v2 根状态及默认参战单位组件状态。 |
| `make_combatant_state(count: int = 0, modifier: int = 0, active: bool = true, defeated: bool = false, rolled: bool = false) -> Dictionary` | 构造单个参战棋子的 `comp_initiative` 状态字典。 |
| `validate_state(state_var: Variant, in_legacy: bool = false) -> Dictionary` / `validate_component_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验先攻根状态（含嵌套 `legacy` v1 检查）与单位组件状态。 |
| `configure_initiative(state: Dictionary) -> Dictionary` / `configure_encounter(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 写入或读取 `world.modules["candidate_initiative"]`。 |
| `attach_initiative(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` / `attach_combatant(entity_id: String, count: int = 0, modifier: int = 0, active: bool = true, defeated: bool = false, rolled: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 为单位棋子挂载 `comp_initiative.gd`。 |

---

## 7. `dice`（3D 骰子表达式、工作区与历史记录）

* **获取**：`builder.dice()` · **模块类型**：可选（`world_module_key = "dice"`，`network_version = 3`）
* **前置依赖**：`feature_networking`、`feature_component_sync`
* **核心常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 5`、`WORKSPACE_SCHEMA_VERSION = 4`、`HISTORY_SCHEMA = "fus.candidate.dice.history.v1"`、`RESULT_SCHEMA = "fus.candidate.dice.result.v1"`、`DICE_TYPES = {"d4": 4, "d6": 6, "d8": 8, "d10": 10, "d12": 12, "d20": 20, "d100": 100}`、`THEMES = ["royal_ember_resin", "godot_blue_cat_eye"]`、`VISIBILITIES = ["public", "private"]`、`PRESENTATIONS = ["queued", "presenting", "presented", "failed", "cancelled", "skipped"]`。
* **容量上限**：`MAX_INPUT_LENGTH = 256`、`MAX_PHYSICAL_DICE = 20`（`d100` 计 2 颗物理骰）、`MAX_MODIFIER = 9999`、`MAX_TOTAL = 999999`、`MAX_COMBOS = 32`、`MAX_HISTORY = 512`、`MAX_HISTORY_PHYSICAL_DICE = 1024`、`MAX_SEGMENTS = 256`、`MAX_PACKED_BYTES = 2 MiB`、`MAX_SEGMENT_BYTES = 512 KiB`、`MAX_TOTAL_RECORDS = 32768`。
* **表达式与工作区约束**：
  * 支持 `d4/d6/d8/d10/d12/d20/d100/d%`、`+`/`-` 组合、常数修正 `|mod| <= 9999` 以及 `burst(expr[,1..10])`；`adv(...)` / `dis(...)` 优势/劣势包装器仅在 `allow_legacy = true`（如历史记录校验）时放行，默认 `allow_legacy = false` 将拒收并返回 `dice_rule_unavailable`。
  * Workspace v4 中 `simple_result` 与 `animate` 不可同时为 `true`（`dice_presentation_invalid`）；`combo.id` 须为合法 24 位小写十六进制字符串（`is_valid_hex24`）。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_workspace(animate: bool = false, simple_result: bool = true, visibility: String = "public", theme_id: String = "royal_ember_resin", draft: String = "") -> Dictionary` | 构造工作区配置（若 `animate = true` 则自动将 `simple_result` 置为 `false`）。 |
| `default_state(world_id: String = "world") -> Dictionary` | 返回 Schema v5 默认状态（`schema_version, history, workspace, ownership, archive`）。 |
| `make_combo(name: String, expr: String, label: String = "", combo_id: String = "") -> Dictionary` | 构造常用骰子快捷组合（`combo_id` 为空时确定性生成 24 位 hex ID）。 |
| `validate_expression(raw: String, allow_legacy: bool = false) -> Dictionary` | 解析并校验骰子表达式（别名 `parse_expression`），成功返回 `{"ok": true, "expr", "groups", "modifier", "wrapper", "parameter", "physical_budget"}`，失败返回 `{"ok": false, "reason", "message"}`。 |
| `validate_workspace(ws_var: Variant, total_history_count: int = 0) -> Dictionary` / `validate_state(state_var: Variant) -> Dictionary` | 校验工作区及完整 v5 骰子状态（覆盖所有历史、归属与归档分段校验）。 |
| `configure_dice(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `add_combo(name: String, expr: String, label: String = "", combo_id: String = "") -> Dictionary` / `get_state() -> Dictionary` | 写入、增量追加快捷组合或读取 `world.modules["dice"]`。 |

---

## 8. `campaign_time`（战役时间线 — `[Playtest Blocked v0.0.61–v0.0.62]`）

* **获取**：`builder.campaign_time()` · **模块类型**：可选（`world_module_key = "campaign_time"`，`network_version = 1`；Steam Playtest `v0.0.61–v0.0.62` 下为 `playtest_blocked = true`）
* **前置依赖**：`feature_component_sync`
* **核心常量与约束**：`MODULE_VERSION = 1`、`MAX_MINUTE = 100000000`、`EFFECT_STATUSES = ["active", "expired", "corrected"]`。`minute ∈ [0, 100000000]`；`era` 须为 32 位 hex UID；`revision > 0`；`effects` 中的每一个键必须存在于 `sources` 中（否则报 `orphan_campaign_time_effect`）；字符串不可含 NUL 字节。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state(era: String = "") -> Dictionary` | 返回 `{"minute": 0, "era": <32位hex>, "revision": 1, "sources": {}, "effects": {}}`。 |
| `make_source(fingerprint: String, minute: int) -> Dictionary` / `make_effect(until_minute: int, name: String, status: String = "active") -> Dictionary` | 构造时间来源条目与持续效果条目。 |
| `validate_state(state_var: Variant) -> Dictionary` | 校验时间线字段、引用完整性与边界。 |
| `configure_campaign_time(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 在 `"preserve"` 策略下记录阻塞警告并安全保存状态（返回含 `status: "playtest_blocked", preserved: true`）；在 `"skip"` 策略下跳过写入。 |

---

## 9. `dnd_opportunity`（D&D 借机与扩展角色卡 — `[Playtest Blocked v0.0.61–v0.0.62]`）

* **获取**：`builder.dnd_opportunity()` · **模块类型**：可选（`world_module_key = "dnd_opportunity"`，`network_version = 8`；Steam Playtest `v0.0.61–v0.0.62` 下为 `playtest_blocked = true`）
* **前置依赖**：`drag_movement`、`simple_fog`
* **核心常量**：`MODULE_VERSION = 1`、`EDITIONS = [2014, 2024]`、`MAX_CARDS = 64`、`MAX_EXPLORATION = 128`、`MAX_DELIVERIES = 64`、`MAX_LIMIT = 256`、`MAX_NOTES = 32`、`MAX_CLONE_VISITS = 262144`、`MAX_CARD_CLONE_VISITS = 65536`、`MAX_SHARED_UNFOLD = 8192`、`NOTE_KINDS = ["inventory", "hp_change", "slot_spend", "cross_module"]`、`FORM_JOBS = ["fighter", "rogue", "cleric", "wizard", "ranger"]`、`FORM_SOURCES = ["manual_total", "base_plus_race", "standard_array", "point_buy"]`、`CARD_KEYS` (13 键)、`FORM_KEYS` (11 键)、`ENCOUNTER_KEYS` (7 键)。
* **版本差异与环检测说明**：
  * `opportunity_edition` 规则集开关支持 `2014` 或 `2024`，但单张角色卡内部的 `card["edition"]` 字段当前固定要求为字符串 `"2014"`。
  * 内部使用 `BoundedCloner.has_cycle` 与有界克隆（`262144` / `65536` 访问预算）防止循环结构或 DAG 指数膨胀（拦截 `cyclic_dnd_opportunity_state` 与 `dnd_opportunity_state_too_large`）。

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state(edition: int = 2014) -> Dictionary` | 返回 `{"combined": 1, "sheets": {"schema": 1, "cards": {}, ("opportunity_edition": 2024)}, "encounter": {}}`。 |
| `validate_card(card_id: Variant, card_var: Variant) -> Dictionary` | 校验单张角色卡（13 键、`birth` 64 位 hex、`steps.size() <= 5`、`offered ∈ [max(1, steps.size()), 5]`、6 项属性 `scores ∈ [3, 20]`、`notes` 键格式 `"<source>/<kind>"`）。 |
| `validate_encounter(encounter_var: Variant) -> Dictionary` | 校验遭遇交互状态（7 键、`ac ∈ [0, 100]`、`|bonus| <= 100`、`request == "wf-" + id`、`kind ∈ ["attack", "missile", "opportunity"]`、9 个 `action_stages`）。 |
| `validate_state(state_var: Variant) -> Dictionary` | 兼容并校验 5 种包络形态（`combined=2`、`combined=1`、纯 `sheets`、纯 `encounter` 或空 `{}`）。 |
| `configure_dnd_opportunity(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 在 `"preserve"` 策略下记录阻塞警告并安全保存状态；在 `"skip"` 策略下跳过。 |
| `set_edition(edition: int) -> Dictionary` | 切换 `opportunity_edition`（`2014` / `2024`），若已有状态非空则保留原有卡牌与遭遇数据。 |

> **上一页**：[地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) · **下一页**：[扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)
