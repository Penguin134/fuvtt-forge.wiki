# 玩法、数值、角色与规则插件 SDK

> 本页收录 `fu_sdk v1.3.0` 中 9 个面向桌面玩法、数值状态、角色与规则引擎的分插件 SDK：7 个常规可选模块（`checklist`、`resource_pool`、`character_roster`、`backpack`、`follow`、`candidate_initiative`、`dice`）以及 2 个在 Steam Playtest `v0.0.61–v0.0.62` 中处于激活阻断状态的模块（`campaign_time`、`dnd_opportunity`）。

## 通用生命周期与 Playtest 阻断兼容说明

以下全部 9 个分插件 SDK 均通过 `builder.<shortcut>()` 或 `builder.get_plugin_sdk("<id>")` 获取，具备统一的 `configure(...)`、`is_enabled() -> bool` 与 `get_availability() -> Dictionary` 接口，并遵守统一的模块治理协议：

* **未启用模块的 `"preserve"` 与 `"skip"` 行为**：默认 `"preserve"` 策略允许导入器在发出提醒后将合规状态写入 `world.modules` 或以 `parked = true` 停放实体组件；若设为 `"skip"`，调用未启用模块将返回 `{"ok": false, "skipped": true, "reason": "module_disabled:<id>"}`。
* **`[Playtest Blocked]` 模块说明**：在 Steam Playtest `v0.0.61–v0.0.62` 客户端中，`campaign_time` 与 `dnd_opportunity` 默认标记为 `playtest_blocked = true`。在 `"preserve"` 策略下，这两个 SDK 仍会完整执行 Schema 校验并安全保存结构化数据（返回 `preserved: true` 与 `status: "playtest_blocked"`）并发出提醒；在 `"skip"` 策略下则跳过写入。
* **组件挂载 `manual` 约束**：任何组件挂载方法传入 `manual = true` 时，必须同时传入 `parked = true`，否则返回 `manual_requires_parked`。

---

## 1. `checklist`（任务清单与规则自动化宏）

> **模块定位**：创建面向主持人或指定玩家的战役任务清单，并附加基于桌面事件的规则自动完成宏脚本。
> **模块分类**：可选模块 · **获取入口**：`builder.checklist()`（`world_module_key = "checklist"`，`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_component_sync`；无互斥组件。

### 1.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["checklist"])
var cl_sdk: RefCounted = builder.checklist()

var task_row: Dictionary = cl_sdk.make_row("探索地牢入口", {
	"description": "找到通往地下一层的暗门机关",
	"category": "主线",
	"audience": "all",
	"order": 1,
})
var add_res: Dictionary = cl_sdk.add_row("", task_row)
if not bool(add_res.get("ok", false)):
	session.add_warning("添加任务清单失败：" + str(add_res.get("reason", "unknown")))
```

### 1.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`MAX_ROWS = 128`、`MAX_ORDER = 100000`、`MAX_TITLE = 96`、`MAX_DESCRIPTION = 512`、`MAX_CATEGORY = 48`、`MAX_PLAYER_ID = 128`、`MAX_ENTITY_ID = 128`、`MAX_SOURCE = 2048`、`MAX_LAST_MOTION = 128`、`AUDIENCES = ["all", "player", "gm"]`。

**单行任务字段（`REQUIRED_ROW_KEYS` 共 12 键 + 可选 `more_entity_ids`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `""` | 必填，非空，长度 `<= 96`。 |
| `description` | `String` | `""` | 任务描述，长度 `<= 512`。 |
| `category` | `String` | `""` | 分类标签，长度 `<= 48`。 |
| `audience` | `String` | `"all"` | 枚举：`["all", "player", "gm"]`；为 `"player"` 时 `player_id` 不可为空。 |
| `player_id` | `String` | `""` | 玩家标识，长度 `<= 128`。 |
| `entity_id` | `String` | `""` | 主关联实体 ID（空串或 32 位 hex，长度 `<= 128`）。 |
| `source` | `String` | `""` | 宏脚本源码，长度 `<= 2048`（见下方 `allow_mod_source` 说明）。 |
| `manual` | `bool` | `false` | 是否允许手动勾选完成。 |
| `done` | `bool` | `false` | 是否已完成。 |
| `archived` | `bool` | `false` | 是否已归档；**`archived = true` 时 `done` 必须为 `true`**（否则报 `archived_requires_done`）。 |
| `order` | `int` | `0` | 排序权重，默认 `0`，允许范围 `[-100000, 100000]`（`absi(order) <= MAX_ORDER`）。 |
| `last_motion` | `String` | `""` | 最近触发动作记录，长度 `<= 128`。 |
| `more_entity_ids` | `Array` | *（可选省略）* | 额外关联实体 32 位 hex ID 列表（最多 `127` 个且互异）；存在时主 `entity_id` 不可为空。 |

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
> 2. 为兼容历史插件元数据，`validate_row`/`validate_state`/`configure_checklist`/`add_row` 默认 `allow_mod_source = true`，允许 `source` 以 `"mod:<id>"` 开头并记录一条兼容提醒；传入 `allow_mod_source = false` 可强制按宿主要求拒收 `"mod:"` 来源标记。

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_row() -> Dictionary` / `default_state() -> Dictionary` | 返回默认 12 键任务行模板与默认根状态 `{"schema": 2, "rows": {}}`。 |
| `make_row(title: String, opts: Dictionary = {}) -> Dictionary` | 根据标题与可选覆盖字典构造任务行（支持传入 `more_entity_ids`）。 |
| `validate_macro(source: String) -> Dictionary` | 解析并校验 `on <event>:` 宏语法，成功返回 `{"ok": true, "ops": Array}`，失败返回 `{"ok": false, "reason"}`。 |
| `validate_row(row_var: Variant, allow_mod_source: bool = true) -> Dictionary` / `validate_state(state_var: Variant, allow_mod_source: bool = true) -> Dictionary` | 校验单行任务或整个清单状态。 |
| `configure_checklist(state: Dictionary, allow_mod_source: bool = true) -> Dictionary` | 校验并覆盖写入 `world.modules["checklist"]`（别名 `set_state`），返回 `{"ok": true, "config", "enabled", "policy", "preserved"}`。 |
| `add_row(row_id: String, row: Dictionary, allow_mod_source: bool = true) -> Dictionary` | 增量追加或更新任务行（`row_id` 为空时自动生成 32 位 hex ID，别名 `add_task`）。 |
| `get_state() -> Dictionary` | 读取当前世界保存的清单状态。 |

---

## 2. `resource_pool`（数值资源条与消费凭据）

> **模块定位**：定义世界全局资源类型（如生命值、法术位、精力），并为棋子挂载当前值/上限资源池组件。
> **模块分类**：可选模块 · **获取入口**：`builder.resource_pool()`（`world_module_key = "resource_pool"`，`network_version = 2`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_component_sync`；实体组件与 `scene_box` 互斥。

### 2.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["resource_pool"])
var pool_sdk: RefCounted = builder.resource_pool()

# 注意：define_resource 传无前缀 key "hp"，SDK 会自动补全为 "resource_pool:hp"
var def_res: Dictionary = pool_sdk.define_resource("hp", "生命值", 45.0, "#e05252ff", "bar", "public")
if not bool(def_res.get("ok", false)):
	session.add_warning("定义资源类型失败：" + str(def_res.get("reason", "unknown")))

var hero_id: String = builder.add_token("hero_01", "战士", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var set_res: Dictionary = pool_sdk.set_entity_resource(hero_id, "resource_pool:hp", 45.0, 45.0)
if not bool(set_res.get("ok", false)):
	session.add_warning("挂载实体资源失败：" + str(set_res.get("reason", "unknown")))
```

> **防坑提示（`define_resource` 禁止自定义前缀）**：
> `define_resource(...)` 与 `validate_definitions_state(...)` 内部强制校验 `source == "resource_pool"`。如果你传入带自定义冒号前缀的 `"my_mod:hp"`，`make_definition` 会将 `source` 解析为 `"my_mod"`，随后直接被拒绝并报错 **`invalid_resource_source`**！正确做法是：**调用 `define_resource("hp", ...)` 时传入无冒号的短键 `"hp"`**（会自动补全为 `"resource_pool:hp"`），然后在调用 `set_entity_resource(hero_id, "resource_pool:hp", ...)` 时传入补全后的完整 `"resource_pool:hp"`。

### 2.2 核心常量与完整 Schema 字段表

* **业务配额与常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 1`、`LIMIT = 256`（最多定义或挂载 256 项资源）、`MAX_VALUE = 1000000000.0`、`MAX_NAME_LENGTH = 160`、`MAX_SOURCE_LENGTH = 128`、`MAX_KEY_LENGTH = 64`、`MAX_RECEIPTS = 64`、`MAX_COST_ROUND = 999999999999`、`DISPLAY_MODES = ["bar", "number", "count"]`、`VISIBILITY_MODES = ["public", "controllers", "host"]`、`RECEIPT_STATUSES = ["paid", "cancelled", "undone"]`。

**世界级配置（`world.modules["resource_pool"]`）与单个 `definition`（`DEFINITION_KEYS`，共 7 键）**：

世界级根状态结构为 `{"schema_version": 1, "definitions": Dictionary<resource_id, Definition>}`（可附带可选 `"adjustment_stamps": Dictionary<resource_id, 32hex_uid>`）。每条 `definition` 包含以下 **7 个键**：

| `definition` 键名 | GDScript 类型 | 默认值（`make_definition`） | 取值范围与校验约束 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `"resource_pool:" + key` | 格式 `"<source>:<key>"`；`source` 匹配 `[a-z][a-z0-9_]*`（可点分段，总长 `<= 128`），`key` 匹配 `[a-z0-9][a-z0-9_-]*`（总长 `<= 64`）；须与父字典键及 `source + ":"` 前缀一致。 |
| `source` | `String` | `"resource_pool"` | `<= 128` 字符；**`define_resource` / `validate_definitions_state` 强制要求等于 `"resource_pool"`**。 |
| `name` | `String` | `name.strip_edges()` | 去空白后非空，原串长度 `<= 160`，不含 ASCII 控制字符。 |
| `maximum` | `float` | `float(maximum)` | 有限浮点数，`[0.0, 1000000000.0]`。 |
| `color` | `String` | `"#4d8ae6ff"` | 8 位小写十六进制颜色 `#rrggbbaa`（`is_hex8_color`）。 |
| `display` | `String` | `"bar"` | 枚举：`["bar", "number", "count"]`。 |
| `visibility` | `String` | `"public"` | 枚举：`["public", "controllers", "host"]`。 |

**实体组件状态（`comp_resource_pool`）与 `values[resource_id]` 字段表**：

| 所属层级 | 字段 | GDScript 类型 | 默认值 / 规则 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| 组件根字典 | `schema_version` | `int` | `1` | 必填，固定等于 `1`。注意：禁止持久化瞬态键 `"presentation"`（`ephemeral_presentation_not_persisted`）。 |
| 组件根字典 | `values` | `Dictionary` | `{}` | 必填，最多 `256` 项；键必须通过 `is_valid_resource_id`（`"<source>:<key>"`）。 |
| 组件根字典 | `cost_round` | `int` | *（`0` 时省略）* | 可选；整数 `[0, 999999999999]`。 |
| 组件根字典 | `cost_receipts` | `Dictionary` | *（可选省略）* | 可选，最多 `64` 条；键格式 `"<32hex_uid>.<非负整数>.<32hex_uid>.<64hex_sha256>"`（长度 `<= 156`）；值为 2 元 `Array`：`[author: String (1..128), status: "paid"\|"cancelled"\|"undone"]`。 |
| `values[resource_id]` | `current` | `float` | `0.0` | 必填有限浮点数，满足 `0.0 <= current <= maximum`。 |
| `values[resource_id]` | `maximum` | `float` | `0.0` | 必填有限浮点数，满足 `0.0 <= maximum <= 1000000000.0`。 |

### 2.3 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` / `default_component_state() -> Dictionary` | 返回世界定义表 `{"schema_version": 1, "definitions": {}}` 与实体数值表 `{"schema_version": 1, "values": {}}`。 |
| `is_valid_resource_id(raw_id: Variant) -> bool` | 检验 `<source>:<key>` 格式合法性。 |
| `make_definition(key_or_id: String, name: String, maximum: float, color_hex: String = "#4d8ae6ff", display: String = "bar", visibility: String = "public") -> Dictionary` | 构造单个 7 键资源定义字典（传入无冒号短键时自动补全 `"resource_pool:"` 前缀）。 |
| `validate_definition(raw: Variant, expected_id: String = "", required_source: String = "") -> Dictionary` / `validate_definitions_state(state_var: Variant) -> Dictionary` / `validate_state(state_var: Variant) -> Dictionary` / `validate_component_state(state_var: Variant, entity: Dictionary = {}) -> Dictionary` | 校验单条定义、世界定义集合或实体资源池组件状态。 |
| `make_entity_state(values: Dictionary = {}) -> Dictionary` | 根据 `{resource_id: {"current": ..., "maximum": ...}}` 构造实体组件状态。 |
| `configure_resource_pool(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 覆盖写入或读取 `world.modules["resource_pool"]`。 |
| `define_resource(key_or_id: String, name: String, maximum: float, color_hex: String = "#4d8ae6ff", display: String = "bar", visibility: String = "public") -> Dictionary` | 增量定义一项新资源（须传无前缀短键如 `"hp"`，自动合并进当前 `definitions`）。 |
| `attach_resource_pool(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为实体挂载资源池组件，返回 `{"ok": true, "entity_id", "state", "parked", "manual"}` 或失败字典。 |
| `set_entity_resource(entity_id: String, resource_id: String, current: float, maximum: float = -1.0, parked: bool = false, manual: bool = false) -> Dictionary` | 便捷设置或更新实体上某资源的当前值与上限（`maximum == -1.0` 时自动取 `current`）。 |

---

## 3. `character_roster`（角色名册与认领归属）

> **模块定位**：控制新玩家进房是否自动加入名册，并记录棋子已向哪些玩家展示或认领。
> **模块分类**：可选模块 · **获取入口**：`builder.character_roster()`（`world_module_key = "character_roster"`，`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_component_sync`、`feature_edit_mode`；非停放挂载要求单位宿主；与 `scene_box` 互斥。

### 3.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["character_roster"])
var roster_sdk: RefCounted = builder.character_roster()

var cfg_res: Dictionary = roster_sdk.set_auto_join(true)
if not bool(cfg_res.get("ok", false)):
	session.add_warning("配置角色名册失败：" + str(cfg_res.get("reason", "unknown")))

var hero_id: String = builder.add_token("hero_01", "圣武士", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var member_state: Dictionary = roster_sdk.make_member_state({"player_alpha": "2026-11-25"})
var att_res: Dictionary = roster_sdk.attach_character_roster_member(hero_id, member_state)
if not bool(att_res.get("ok", false)):
	session.add_warning("挂载名册成员失败：" + str(att_res.get("reason", "unknown")))
```

### 3.2 核心常量、数据结构与公开方法

* **业务配额与约束**：`MODULE_VERSION = 1`、`COMP_SCHEMA_VERSION = 1`、`MAX_KNOWN_BY_STRING = 128`。非停放挂载（`parked = false`）要求宿主实体为单位棋子（否则报 `character_roster_member_requires_unit_host`）；与 `scene_box` 互斥。

**数据结构字段表**：

| 所属配置 | 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| 世界配置 (`world.modules["character_roster"]`) | `auto_join` | `bool` | `false` | 控制新玩家加入房间时是否自动入册。 |
| 实体成员组件 (`make_member_state`) | `schema_version` | `int` | `1` | 固定为 `1`。 |
| 实体成员组件 (`make_member_state`) | `known_by` | `Dictionary` | `{}` | 键与值均为非空 `String`，长度 `<= 128`，不含 ASCII 控制字符。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` / `default_member_state() -> Dictionary` | 返回 `{"auto_join": false}` 与 `{"schema_version": 1, "known_by": {}}`。 |
| `make_member_state(known_by: Dictionary = {}) -> Dictionary` | 构造名册成员组件状态。 |
| `validate_state(state_var: Variant) -> Dictionary` / `validate_member_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验世界级配置与实体成员状态。 |
| `configure_character_roster(state: Dictionary) -> Dictionary` / `set_auto_join(auto_join: bool) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 写入或读取 `world.modules["character_roster"]`。 |
| `attach_character_roster_member(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为棋子挂载名册成员组件（别名 `attach_roster_member`）。 |

---

## 4. `backpack`（16 格实体背包）

> **模块定位**：为单位棋子挂载 16 格物品栏组件，并支持向指定槽位或首个空位放入物品。
> **模块分类**：可选模块 · **获取入口**：`builder.backpack()`（`network_version = 3`）
> **前置依赖与互斥**：依赖 `feature_edit_mode`、`feature_component_sync`；非停放挂载要求单位宿主；与 `scene_box` 互斥。

### 4.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["backpack"])
var backpack_sdk: RefCounted = builder.backpack()

var hero_id: String = builder.add_token("hero_01", "游侠", Vector2(300.0, 300.0), Vector2(100.0, 100.0), "")
var potion_item: Dictionary = backpack_sdk.make_item("治疗药水", 3, "饮用恢复 2d4+2 生命值", {"weight": 0.5})
var check_res: Dictionary = backpack_sdk.validate_item(potion_item)
if not bool(check_res.get("ok", false)):
	session.add_warning("背包物品校验失败：" + str(check_res.get("reason", "unknown")))
var add_res: Dictionary = backpack_sdk.add_item(hero_id, potion_item, -1)
if not bool(add_res.get("ok", false)):
	session.add_warning("添加背包物品失败：" + str(add_res.get("reason", "unknown")))
```

### 4.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`SLOT_COUNT = 16`（槽位键为字符串 `"0".."15"`）、`MAX_STACK = 999`、`MAX_NAME_LENGTH = 48`、`MAX_NOTE_LENGTH = 160`、`MAX_RECEIPTS = 256`、`MAX_ITEM_BYTES = 8192`。非停放挂载要求单位宿主（`backpack_requires_unit_host`）；与 `scene_box` 互斥。

**背包组件与单件物品数据结构字段表**：

| 所属结构 | 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| 背包组件 (`default_state`) | `revision` | `String` | `""` | 空串 `""` 或 32 位小写十六进制 UID。 |
| 背包组件 (`default_state`) | `slots` | `Dictionary` | `{}` | 最多 `16` 个槽位；键须为整数字符串 `"0".."15"`，值为通过 `validate_item` 的物品字典。 |
| 背包组件 (`default_state`) | `receipts` | `Dictionary` | *（可选省略）* | 可选，最多 `256` 条；键为 32 位 hex UID，值为 64 位 hex 摘要。 |
| 单件物品 (`make_item`) | `name` | `String` | 必填 | 去空白非空，长度 `<= 48`，不含 NUL。 |
| 单件物品 (`make_item`) | `note` | `String` | `""` | 物品备注，长度 `<= 160`，不含 NUL。 |
| 单件物品 (`make_item`) | `qty` | `int` | `1` | 堆叠数量，`[1, 999]`。 |
| 单件物品 (`make_item`) | *扩展字段* | 纯数据 `Variant` | *（可选）* | 支持纯数据（有限数值/字符串/布尔/数组/字典）；含扩展字段时整件物品序列化字节数须 `<= 8192`。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` | 返回 `{"revision": "", "slots": {}}`。 |
| `make_item(name: String, qty: int = 1, note: String = "", extra_fields: Dictionary = {}) -> Dictionary` | 构造单件背包物品字典。 |
| `validate_item(item_var: Variant) -> Dictionary` / `validate_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验单件物品或完整 16 格背包状态。 |
| `attach_backpack(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 为单位挂载背包组件（别名 `set_backpack`）。 |
| `add_item(entity_id: String, item: Dictionary, slot_index: int = -1, parked: bool = false, manual: bool = false) -> Dictionary` | 向实体背包追加物品（`slot_index = -1` 自动挑选 `0..15` 首个空位；满包或越界返回 `backpack_full_or_invalid_slot`）。 |

---

## 5. `follow`（棋子自动跟随）

> **模块定位**：为棋子配置自动跟随另一实体的目标、保持距离与控制者标记。
> **模块分类**：可选模块 · **获取入口**：`builder.follow()`（`network_version = 1`）
> **前置依赖与互斥**：依赖 `drag_movement`；与 `scene_box` 互斥；禁止自跟随或形成多跳环路。

### 5.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["drag_movement", "follow"])
var follow_sdk: RefCounted = builder.follow()

var leader_id: String = builder.add_token("leader_01", "队长", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var pet_id: String = builder.add_token("pet_01", "魔宠", Vector2(120.0, 200.0), Vector2(64.0, 64.0), "")
var follow_state: Dictionary = follow_sdk.make_follow_state(leader_id, 24.0, true)
var check_res: Dictionary = follow_sdk.validate_state(follow_state, builder.get_entity(pet_id), builder.get_world())
if not bool(check_res.get("ok", false)):
	session.add_warning("跟随状态校验失败：" + str(check_res.get("reason", "unknown")))
var follow_res: Dictionary = follow_sdk.attach_follow(pet_id, follow_state)
if not bool(follow_res.get("ok", false)):
	session.add_warning("绑定自动跟随失败：" + str(follow_res.get("reason", "unknown")))
```

### 5.2 核心常量、数据结构与公开方法

* **业务常量与约束**：`DEFAULT_DISTANCE = 16.0`、`MAX_CONTROLLER_ID = 128`。禁止跟随自身（`follow_self_forbidden`），并自动沿实体图检测多跳跟随环路（最多 `1024` 跳，成环报 `follow_cycle`）；与 `scene_box` 互斥。

**跟随组件状态字段（`make_follow_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `target_id` | `String` | `""` | 空串 `""` 或 32 位小写十六进制实体 UID。 |
| `controller_id` | `String` | `""` | 控制者 ID，长度 `<= 128`，不含 NUL。 |
| `engaged` | `bool` | `false` | 是否处于激活跟随状态（`set_follow_target` 默认设为 `true`）。 |
| `follow_distance` | `float` | `16.0` | 非负有限 `float`（世界单位）。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state() -> Dictionary` | 返回 `{"target_id": "", "controller_id": "", "engaged": false, "follow_distance": 16.0}`。 |
| `make_follow_state(target_id: String = "", follow_distance: float = DEFAULT_DISTANCE, engaged: bool = false, controller_id: String = "") -> Dictionary` | 构造跟随组件状态字典。 |
| `validate_state(state_var: Variant, entity: Dictionary = {}, world: Dictionary = {}) -> Dictionary` | 校验字段类型、自跟随与多跳跟随环路。 |
| `attach_follow(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` | 挂载跟随组件（别名 `set_follow`）。 |
| `set_follow_target(entity_id: String, target_id: String, follow_distance: float = DEFAULT_DISTANCE, engaged: bool = true, controller_id: String = "", parked: bool = false, manual: bool = false) -> Dictionary` | 一步绑定跟随目标 `target_id` 并挂载组件。 |

---

## 6. `candidate_initiative`（先攻回合与战斗追踪）

> **模块定位**：配置战斗先攻队列（Schema v2）与回合阶段，并为参战单位挂载先攻数值组件。
> **模块分类**：可选模块 · **获取入口**：`builder.candidate_initiative()`（`world_module_key = "candidate_initiative"`，服务能力 `initiative.manual`，`network_version = 2`）
> **前置依赖与互斥**：依赖 `feature_networking`、`feature_component_sync`、`feature_edit_mode`；实体组件与 `scene_box` 及非停放的 `obstacle`/`wall`/`map` 互斥。

### 6.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["candidate_initiative"])
var init_sdk: RefCounted = builder.candidate_initiative()

var hero_id: String = builder.add_token("hero_01", "战士", Vector2(200.0, 200.0), Vector2(100.0, 100.0), "")
var state: Dictionary = init_sdk.default_state("world")
state["phase"] = "preparing"
# 注意：Schema v2 禁止在 members[i] 中写入 "initiative" 键，具体先攻值通过 attach_combatant 挂载
state["members"] = [{"entity_id": hero_id, "tie_order": 0}]
var cfg_res: Dictionary = init_sdk.configure_initiative(state)
if not bool(cfg_res.get("ok", false)):
	session.add_warning("配置先攻状态失败：" + str(cfg_res.get("reason", "unknown")))

var comb_res: Dictionary = init_sdk.attach_combatant(hero_id, 18, 3, true, false, true)
if not bool(comb_res.get("ok", false)):
	session.add_warning("挂载参战先攻组件失败：" + str(comb_res.get("reason", "unknown")))
```

### 6.2 核心常量与完整 Schema 字段表

* **业务配额与常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 2`、`PHASES = ["idle", "preparing", "active", "ended"]`、`MAX_MEMBERS = 1000`、`MAX_INITIATIVE = 9999`、`MAX_MODIFIER = 999`、`MAX_ROUND = 1000000000`、`MAX_STARTING_ROUND = 99`、`MAX_COUNTER = 9007199254740991`、`MAX_WORLD_ID_LENGTH = 256`。

> **跨战役 `world_id` 警告与 Schema v2 重要约束**：
> * 宿主载入世界时 `apply_module_state` 会比对 `world_id` 与目标战役 UID：当传入的 `world_id` 不是 `"campaign:<32hex>"` 形式时，SDK 会发出一条兼容警告（建议同时通过 `attach_combatant` 为参战棋子挂载实体先攻组件）。
> * **Schema v2 严禁在 `members[i]` 内自带 `"initiative"` 字段**：在 `schema == 2` 下若 `members[i]` 包含 `"initiative"`，校验会直接拒绝并返回 **`schema2_forbids_member_initiative`**！各参战单位的先攻值（`count`）与修正（`modifier`）必须通过 `attach_combatant(...)` / `make_combatant_state(...)` 挂载到实体组件上。

**根状态 `state` 字段表（`default_state` / `validate_state`）**：

| 字段 | GDScript 类型 | 默认值 | 取值范围与约束 |
| :--- | :--- | :--- | :--- |
| `schema` | `int` | `2` | 必填；`1` 或 `2`（推荐 `2`）。 |
| `world_id` | `String` | `"world"` | 必填；非空，长度 `<= 256`，不含 NUL；宿主要求 `"campaign:<32hex>"`（否则发警告）。 |
| `phase` | `String` | `"idle"` | 必填；枚举：`"idle"`、`"preparing"`、`"active"`、`"ended"`。 |
| `members` | `Array` | `[]` | 必填；`Array[Dictionary]`，数量 `<= 1000`（见下表）。 |
| `current_id` | `String` | `""` | 必填；长度 `<= 256`；受 `phase` 不变量约束。 |
| `round` | `int` | `0` | 必填；`[0, 1000000000]`；受 `phase` 不变量约束。 |
| `generation` | `int` | `1` | 可选；`[0, 9007199254740991]`。 |
| `revision` | `int` | `0` | 可选；`[0, 9007199254740991]`。 |
| `settings` | `Dictionary` | `default_settings()` | 可选；严格 3 键：`descending: bool`（`true`）、`starting_round: int`（`1..99`，默认 `1`）、`show_bar: bool`（`true`）。 |
| `legacy_imported` | `bool` | *（可选省略）* | 可选顶层标记；禁止出现在嵌套 `legacy` 内。 |
| `legacy` | `Dictionary` | *（可选省略）* | 可选顶层快照；内部 `schema` 必须为 `1`，且禁止再嵌套 `legacy` / `legacy_imported`。 |

**4 种 `phase` 阶段不变量**：

| `phase` | 强制不变量 |
| :--- | :--- |
| `"idle"` | `members.is_empty()` 且 `round == 0` 且 `current_id == ""` |
| `"preparing"` | `round == 0` 且 `current_id == ""` |
| `"active"` | `round >= 1` 且 `current_id != ""` 且 `current_id` 存在于 `members[*].entity_id` |
| `"ended"` | `round >= 1` 且 `current_id == ""` |

**`members[i]` 条目字段表**：

| 字段 | GDScript 类型 | 约束与说明 |
| :--- | :--- | :--- |
| `entity_id` | `String` | 必填；去空白非空，长度 `<= 256`，且在 `members` 中唯一。 |
| `tie_order` | `int` | 必填；同分打破次序，**必须严格等于当前数组下标 `i`**（`0 <= tie_order < 1000` 且 `tie_order == idx`）。 |
| `initiative` | `int` | **仅限 Schema v1**（`[-9999, 9999]`）；**Schema v2 禁止出现此键**（`schema2_forbids_member_initiative`）。 |

**参战实体组件 `comp_initiative` 状态字段（`make_combatant_state` 输出）**：

| 字段 | GDScript 类型 | 默认值 | 取值范围与约束 |
| :--- | :--- | :--- | :--- |
| `count` | `int` | `0` | 先攻总值，钳位/校验范围 `[-9999, 9999]`。 |
| `modifier` | `int` | `0` | 先攻调整值，钳位/校验范围 `[-999, 999]`。 |
| `active` | `bool` | `true` | 是否处于参战激活状态。 |
| `defeated` | `bool` | `false` | 是否已被击败/退场。 |
| `rolled` | `bool` | `false` | 是否已完成本场先攻投掷。 |

### 6.3 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_settings() -> Dictionary` / `default_state(world_id: String = "world") -> Dictionary` / `default_component_state() -> Dictionary` | 返回先攻默认设置、Schema v2 根状态及默认参战单位组件状态。 |
| `make_combatant_state(count: int = 0, modifier: int = 0, active: bool = true, defeated: bool = false, rolled: bool = false) -> Dictionary` | 构造单个参战棋子的 5 键组件状态字典。 |
| `validate_state(state_var: Variant, in_legacy: bool = false) -> Dictionary` / `validate_component_state(state_var: Variant, entity: Dictionary = {}, parked: bool = false) -> Dictionary` | 校验先攻根状态（含嵌套 `legacy` v1 检查）与单位组件状态。 |
| `configure_initiative(state: Dictionary) -> Dictionary` / `configure_encounter(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 写入或读取 `world.modules["candidate_initiative"]`。 |
| `attach_initiative(entity_id: String, state: Dictionary = {}, parked: bool = false, manual: bool = false) -> Dictionary` / `attach_combatant(entity_id: String, count: int = 0, modifier: int = 0, active: bool = true, defeated: bool = false, rolled: bool = false, parked: bool = false, manual: bool = false) -> Dictionary` | 为单位棋子挂载先攻组件（非停放挂载要求单位宿主且禁止挂载于障碍物实体）。 |

---

## 7. `dice`（3D 骰子表达式、工作区与历史记录）

> **模块定位**：配置 3D 骰子工作区偏好（主题、可见性、快捷组合）并校验骰子表达式与投掷历史。
> **模块分类**：可选模块 · **获取入口**：`builder.dice()`（`world_module_key = "dice"`，`network_version = 3`）
> **前置依赖与互斥**：依赖 `feature_networking`、`feature_component_sync`；无互斥组件。

### 7.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["dice"])
var dice_sdk: RefCounted = builder.dice()

var state: Dictionary = dice_sdk.default_state("world")
# 注意：animate = true 时必须设 simple_result = false（二者不可同时为 true）
state["workspace"] = dice_sdk.default_workspace(true, false, "public", "royal_ember_resin", "1d20+5")
var cfg_res: Dictionary = dice_sdk.configure_dice(state)
if not bool(cfg_res.get("ok", false)):
	session.add_warning("配置骰子模块失败：" + str(cfg_res.get("reason", "unknown")))

var combo_res: Dictionary = dice_sdk.add_combo("火球术", "8d6", "法术伤害")
if not bool(combo_res.get("ok", false)):
	session.add_warning("添加骰子快捷组合失败：" + str(combo_res.get("reason", "unknown")))
```

### 7.2 核心常量与完整 Schema 字段表

* **业务配额与枚举常量**：`MODULE_VERSION = 1`、`SCHEMA_VERSION = 5`、`WORKSPACE_SCHEMA_VERSION = 4`、`HISTORY_SCHEMA = "fus.candidate.dice.history.v1"`、`RESULT_SCHEMA = "fus.candidate.dice.result.v1"`、`DICE_TYPES = {"d4": 4, "d6": 6, "d8": 8, "d10": 10, "d12": 12, "d20": 20, "d100": 100}`、`THEMES = ["royal_ember_resin", "godot_blue_cat_eye"]`、`VISIBILITIES = ["public", "private"]`、`PRESENTATIONS = ["queued", "presenting", "presented", "failed", "cancelled", "skipped"]`、`MAX_INPUT_LENGTH = 256`、`MAX_PHYSICAL_DICE = 20`（`d100` 计 2 颗物理骰）、`MAX_MODIFIER = 9999`、`MAX_TOTAL = 999999`、`MAX_COMBOS = 32`、`MAX_HISTORY = 512`、`MAX_HISTORY_PHYSICAL_DICE = 1024`、`MAX_SEGMENTS = 256`、`MAX_PACKED_BYTES = 2 MiB`、`MAX_SEGMENT_BYTES = 512 KiB`、`MAX_TOTAL_RECORDS = 32768`。

> **两个极易踩坑的硬性校验规则**：
> 1. **`simple_result` 与 `animate` 互斥**：在 Workspace v4 中，**`simple_result = true` 与 `animate = true` 绝对互斥**，同时为 `true` 会触发 **`dice_presentation_invalid`**（调用 `default_workspace(animate, simple_result, ...)` 时若传入 `animate = true`，内部会自动将 `simple_result` 强制置为 `false`）。
> 2. **快捷组合 `combos[*].expr` 使用 `allow_legacy = false` 校验**：通用表达式支持 `d4/d6/d8/d10/d12/d20/d100/d%`、`+`/`-`（累计常数修正 `|mod| <= 9999`）以及 **`burst(expr[, 1..10])`**；而 **`adv(...)` / `dis(...)` 仅在 `allow_legacy = true`（历史回放校验）时放行**，在 `combos` 或 `add_combo` 中会被拒收并报错 **`dice_rule_unavailable`**。

**根状态 `state` v5 字段表（`default_state` / `validate_state`）**：

| 字段 | GDScript 类型 | 默认值 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `schema_version` | `int` | `5` | 支持 `1..5`（校验后统一归一化为 `5`）。 |
| `history` | `Dictionary` | `{"schema": ..., "world_id": ..., "records": []}` | 严格 3 键：`schema == "fus.candidate.dice.history.v1"`、`world_id: String`（非空 `<= 128` 字符、无控制字符）、`records: Array`（`<= 512` 条，每条 7 键 `request_id, epoch, world_id, created_at_unix, presentation, presentation_detail, result`）。 |
| `workspace` | `Dictionary` | `default_workspace()` | `schema_version >= 2` 时必填；详见下表。 |
| `ownership` | `Array` | `[]` | `schema_version >= 3` 时必填；长度必须等于 `history.records.size()`，每项 6 键（`id, owner, name, request_id, visibility, label`）。 |
| `archive` | `Dictionary` | `{}` | `schema_version >= 5` 时必填；空 `{}` 或 `{"version": 1, "scope": world_id, "segments": Array[<=256]}`。 |

**`workspace` v4 字段表（`WORKSPACE_SCHEMA_VERSION = 4`，共 8 键）**：

| 字段 | GDScript 类型 | 默认值 | 取值范围与约束 |
| :--- | :--- | :--- | :--- |
| `schema_version` | `int` | `4` | 支持 `1..4`（校验后归一化为 `4`；键数量必须严格等于 `schema_version + 4`）。 |
| `simple_result` | `bool` | `true`（`animate=false` 时） | `ws_ver >= 4` 必填；**不可与 `animate == true` 同时为 `true`**（`dice_presentation_invalid`）。 |
| `animate` | `bool` | `false` | 是否启用 3D 掷骰动画；不可与 `simple_result == true` 共存。 |
| `combos` | `Array` | `[]` | `Array[Dictionary]`，数量 `<= 32`（`MAX_COMBOS`），条目格式见下表。 |
| `hidden_history_count` | `int` | `0` | 整数，`[0, history.records.size() + archive_count]`。 |
| `draft` | `String` | `""` | 输入框草稿，长度 `<= 256`，不含 NUL。 |
| `visibility` | `String` | `"public"` | `ws_ver >= 2` 必填；枚举：`["public", "private"]`。 |
| `theme_id` | `String` | `"royal_ember_resin"` | `ws_ver >= 3` 必填；枚举：`["royal_ember_resin", "godot_blue_cat_eye"]`。 |

**`combo` 快捷组合条目字段表（`make_combo` / `validate_workspace`，v3+ 共 4 键）**：

| 字段 | GDScript 类型 | 默认值（`make_combo`） | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | 自动 SHA-256 前 24 位 | 严格 24 位小写十六进制字符串（`is_valid_hex24`），在 `combos` 内唯一。 |
| `name` | `String` | `name` | 非空，长度 `<= 64`，不含 ASCII 控制字符。 |
| `expr` | `String` | `expr` | 必须通过 `validate_expression(expr, false)`（支持 `burst(...)`，**禁止 `adv`/`dis`**，单次展示物理骰 `<= 20`）。 |
| `label` | `String` | `""` | `ws_ver >= 3` 必填；长度 `<= 64`，不含 ASCII 控制字符。 |

### 7.3 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_workspace(animate: bool = false, simple_result: bool = true, visibility: String = "public", theme_id: String = "royal_ember_resin", draft: String = "") -> Dictionary` | 构造 v4 工作区配置（若 `animate = true` 自动将 `simple_result` 置为 `false`）。 |
| `default_state(world_id: String = "world") -> Dictionary` | 返回 Schema v5 默认状态字典。 |
| `make_combo(name: String, expr: String, label: String = "", combo_id: String = "") -> Dictionary` | 构造快捷组合条目（`combo_id` 为空时确定性生成 24 位 hex ID）。 |
| `validate_expression(raw: String, allow_legacy: bool = false) -> Dictionary` | 解析并校验骰子表达式（别名 `parse_expression`），成功返回 `{"ok": true, "expr", "groups", "modifier", "wrapper", "parameter", "physical_budget"}`。 |
| `validate_workspace(ws_var: Variant, total_history_count: int = 0) -> Dictionary` / `validate_state(state_var: Variant) -> Dictionary` | 校验工作区及完整 v5 骰子状态。 |
| `configure_dice(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `add_combo(name: String, expr: String, label: String = "", combo_id: String = "") -> Dictionary` / `get_state() -> Dictionary` | 覆盖写入、增量追加快捷组合或读取 `world.modules["dice"]`。 |

---

## 8. `campaign_time`（战役时间线 — `[Playtest Blocked v0.0.61–v0.0.62]`）

> **模块定位**：记录战役绝对分钟时间轴、纪元标识以及带来源依赖的定时效果状态。
> **模块分类**：可选模块（**Steam Playtest `v0.0.61–v0.0.62` 已阻塞激活**，但在 `"preserve"` 策略下会完整校验并安全保存存档数据） · **获取入口**：`builder.campaign_time()`（`world_module_key = "campaign_time"`，`network_version = 1`）
> **前置依赖与互斥**：依赖 `feature_component_sync`；无互斥组件。

### 8.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["campaign_time"])
var time_sdk: RefCounted = builder.campaign_time()

var state: Dictionary = time_sdk.default_state()
state["minute"] = 540
var src_uid: String = "0123456789abcdef0123456789abcdef"
state["sources"][src_uid] = time_sdk.make_source("torch_01", 540)
state["effects"][src_uid] = time_sdk.make_effect(600, "火把照明", "active")

var res: Dictionary = time_sdk.configure_campaign_time(state)
if not bool(res.get("ok", false)) and not bool(res.get("skipped", false)):
	session.add_warning("保存战役时间线失败：" + str(res.get("reason", "unknown")))
```

### 8.2 核心常量、数据结构与公开方法

* **业务配额与常量**：`MODULE_VERSION = 1`、`MAX_MINUTE = 100000000`、`EFFECT_STATUSES = ["active", "expired", "corrected"]`。

**时间线状态与子条目字段表**：

| 所属结构 | 字段 | GDScript 类型 | 默认值 / 规则 | 约束与说明 |
| :--- | :--- | :--- | :--- | :--- |
| 根状态 (`default_state`) | `minute` | `int` | `0` | 当前战役分钟数，`[0, 100000000]`。 |
| 根状态 (`default_state`) | `era` | `String` | 自动 32 位 hex | 32 位小写十六进制纪元 UID。 |
| 根状态 (`default_state`) | `revision` | `int` | `1` | 正整数（`> 0`）。 |
| 根状态 (`default_state`) | `sources` | `Dictionary` | `{}` | 键为 32 位 hex UID，值为 `{"fingerprint": String (无 NUL), "minute": int}`。 |
| 根状态 (`default_state`) | `effects` | `Dictionary` | `{}` | 键为 32 位 hex UID 且**必须存在于 `sources` 中**（否则报 `orphan_campaign_time_effect`）。 |
| `effects[id]` 条目 | `until` | `int` | 必填 | 到期分钟数（整数）。 |
| `effects[id]` 条目 | `name` | `String` | 必填 | 效果名称，不含 NUL。 |
| `effects[id]` 条目 | `status` | `String` | `"active"` | 枚举：`["active", "expired", "corrected"]`。 |

**公开方法速查表**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state(era: String = "") -> Dictionary` | 返回默认 5 键时间线状态（`era` 为空或非法时自动生成默认 32 位 hex UID）。 |
| `make_source(fingerprint: String, minute: int) -> Dictionary` / `make_effect(until_minute: int, name: String, status: String = "active") -> Dictionary` | 构造时间来源条目与持续效果条目。 |
| `validate_state(state_var: Variant) -> Dictionary` | 校验时间线字段、引用完整性与边界。 |
| `configure_campaign_time(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 在 `"preserve"` 策略下记录阻塞警告并安全保存状态（返回含 `status: "playtest_blocked", preserved: true`）；在 `"skip"` 策略下跳过写入。 |

---

## 9. `dnd_opportunity`（D&D 借机与扩展角色卡 — `[Playtest Blocked v0.0.61–v0.0.62]`）

> **模块定位**：保存 D&D 2014/2024 扩展角色卡、建卡表单、遭遇反应与长短休等结构化规则数据。
> **模块分类**：可选模块（**Steam Playtest `v0.0.61–v0.0.62` 已阻塞激活**，但在 `"preserve"` 策略下会完整校验并安全保存存档数据） · **获取入口**：`builder.dnd_opportunity()`（`world_module_key = "dnd_opportunity"`，`network_version = 8`）
> **前置依赖与互斥**：依赖 `drag_movement`、`simple_fog`；无互斥组件。

### 9.1 实例化与最小调用示例

```gdscript
builder.set_enabled_modules(["drag_movement", "simple_fog", "dnd_opportunity"])
var dnd_sdk: RefCounted = builder.dnd_opportunity()

var state: Dictionary = dnd_sdk.default_state(2014)
var cid: String = "0123456789abcdef0123456789abcdef"
var form: Dictionary = {"name": "艾琳", "job": "fighter", "race": "human", "background": "soldier", "source": "standard_array", "scores": [15, 14, 13, 12, 10, 8], "skills": [], "replace": {}, "expert": [], "enemy": "", "terrain": ""}
state["sheets"]["cards"][cid] = {"id": cid, "edition": "2014", "owner": "host", "access": true, "revision": 1, "birth": "0123456789abcdef".repeat(4), "form": form, "steps": [], "prepared": [], "offered": 1, "entity": "", "work": [], "notes": {}}

var res: Dictionary = dnd_sdk.configure_dnd_opportunity(state)
if not bool(res.get("ok", false)) and not bool(res.get("skipped", false)):
	session.add_warning("保存 D&D 数据失败：" + str(res.get("reason", "unknown")))
```

### 9.2 核心常量与 5 种包络形态

* **业务配额与常量**：`MODULE_VERSION = 1`、`EDITIONS = [2014, 2024]`、`MAX_CARDS = 64`、`MAX_EXPLORATION = 128`、`MAX_DELIVERIES = 64`、`MAX_LIMIT = 256`、`MAX_NOTES = 32`、`NOTE_KINDS = ["inventory", "hp_change", "slot_spend", "cross_module"]`、`FORM_JOBS = ["fighter", "rogue", "cleric", "wizard", "ranger"]`、`FORM_SOURCES = ["manual_total", "base_plus_race", "standard_array", "point_buy"]`。
* **5 种合法顶层 `state` 包络形态（`validate_state`）**：
  1. 空字典 `{}`；
  2. `combined = 1`：`{"combined": 1, "sheets": Dictionary, "encounter": Dictionary}`（3 键）；
  3. `combined = 2`：`{"combined": 2, "sheets": Dictionary, "encounter": Dictionary, "health": {"bindings": Dictionary, "events": Dictionary}}`（4 键）；
  4. 纯 `sheets`：包含 `cards` / `exploration` / `rests` / `deliveries` / `commerce` / `opportunity_edition` 之一（若有 `cards` 区块则须带 `"schema": 1` 与 `"cards": Dictionary`）；
  5. 纯 `encounter`：空 `{}` 或下述 7 键遭遇字典。
* **版本差异**：顶层 `opportunity_edition` 开关支持整数 `2014` 或 `2024`，但单张角色卡内部的 `card["edition"]` 字段当前固定要求为字符串 **`"2014"`**。内部同时执行循环引用检测（拦截 `cyclic_dnd_opportunity_state`）。

### 9.3 完整字典 Schema 表（`card` 13 键 / `form` 11 键 / `encounter` 7 键）

**1. 单张角色卡 `card`（`CARD_KEYS`，严格 13 键，存于 `sheets["cards"][card_id]`）**：

| 键名 | GDScript 类型 | 取值范围、格式与校验约束 |
| :--- | :--- | :--- |
| `id` | `String` | 32 位小写十六进制 UID，必须严格等于父字典键 `card_id`。 |
| `edition` | `String` | 当前版本固定必须等于 `"2014"`。 |
| `owner` | `String` | `"host"` 或 32 位小写十六进制 UID。 |
| `access` | `bool` | 严格布尔类型。 |
| `revision` | `int` | 整数 `>= 1`。 |
| `birth` | `String` | 64 位小写十六进制 SHA-256 字符串。 |
| `form` | `Dictionary` | 严格 11 键建卡表单，详见下表 `form`。 |
| `steps` | `Array` | `Array[Dictionary]`，长度 `<= 5`；若步条目包含可选 `"asi"` 键须为整数。 |
| `prepared` | `Array` | `Array`（非 `null`，可为空数组 `[]`）。 |
| `offered` | `int` | 整数，范围 `[maxi(1, steps.size()), 5]`。 |
| `entity` | `String` | 空串 `""` 或关联实体的 32 位小写十六进制 UID。 |
| `work` | `Array` | `Array`（非 `null`，可为空数组 `[]`）。 |
| `notes` | `Dictionary` | 长度 `<= 32`；键必须严格等于 `"<source>/<kind>"`；值为 3 键 `Dictionary`：`{"source": String (1..64), "kind": "inventory"\|"hp_change"\|"slot_spend"\|"cross_module", "description": String (1..160)}`。 |

**2. 建卡表单 `form`（`FORM_KEYS`，严格 11 键）**：

| 键名 | GDScript 类型 | 取值范围、格式与校验约束 |
| :--- | :--- | :--- |
| `name` | `String` | 去空白后非空，原串长度 `<= 32`。 |
| `job` | `String` | 枚举（`FORM_JOBS`）：`"fighter"`、`"rogue"`、`"cleric"`、`"wizard"`、`"ranger"`。 |
| `race` | `Variant` | 必填键（校验仅检查该键存在于 `form` 中，无额外类型/范围限制，常规传 `String`）。 |
| `background` | `Variant` | 必填键（校验仅检查该键存在于 `form` 中，无额外类型/范围限制，常规传 `String`）。 |
| `source` | `String` | 枚举（`FORM_SOURCES`）：`"manual_total"`、`"base_plus_race"`、`"standard_array"`、`"point_buy"`。 |
| `scores` | `Array` (`Array[int]`) | 严格包含 **6 个整数**，每项取值均在 **`[3, 20]`** 区间内。 |
| `skills` | `Array` | `Array`（技能熟练列表）。 |
| `replace` | `Dictionary` | `Dictionary`（替换项映射）。 |
| `expert` | `Array` | `Array`（专精列表）。 |
| `enemy` | `String` | `String`（游侠宿敌字段，非游侠可传 `""`）。 |
| `terrain` | `String` | `String`（游侠自然探索地形字段，非游侠可传 `""`）。 |

**3. 遭遇交互 `encounter`（`ENCOUNTER_KEYS`，空 `{}` 或严格 7 键）**：

| 键名 | GDScript 类型 | 约束、范围与子结构说明 |
| :--- | :--- | :--- |
| `profiles` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID；值为 `Dictionary`，要求包含 `ac: int`、`bonus: int`、`shield: bool`。 |
| `actions` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID（`aid`）；值为 `Dictionary`，要求包含下表全部 11 个必需键及 `ac`/`bonus`。 |
| `effects` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID。 |
| `turns` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID；值为 `int >= 1`。 |
| `marks` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID。 |
| `refills` | `Dictionary` | 条目数 `<= 256`；键为 32 位 hex UID。 |
| `combat` | `String` | 当前战斗标识字符串。 |

**`encounter.actions[aid]` 子字段说明（11 个必需键 + `ac` / `bonus`）**：

| 子键名 | GDScript 类型 | 约束与说明 |
| :--- | :--- | :--- |
| `id` | `String` | 必须严格等于父字典键 `aid`。 |
| `caster` | `String` | 32 位小写十六进制 UID。 |
| `target` | `String` | 32 位小写十六进制 UID。 |
| `kind` | `String` | 枚举：`"attack"`、`"missile"`、`"opportunity"`。 |
| `request` | `String` | 必须严格等于 `"wf-" + aid`。 |
| `stage` | `String` | 枚举（9 阶段）：`"rolling"`、`"offer"`、`"paying"`、`"paid"`、`"done"`、`"manual"`、`"expired"`、`"declined"`、`"refused"`。 |
| `original` | `Dictionary` | 非空且 `original.get("kind", "") != "magic_missile"` 时，要求 `total: int`、`face: int [1..20]`、`base_ac: int == ac`。 |
| `outcome` | `Dictionary` | 结算结果字典。 |
| `ticket` | `Dictionary` | 消耗凭据字典（若含 `costs: Dictionary`，其值按整数解析）。 |
| `by` | `String` | 发起者标识字符串。 |
| `turn` | `String` | 回合标识字符串。 |
| `ac` / `bonus` | `int` / `int` | `ac ∈ [0, 100]`，`bonus ∈ [-100, 100]`。 |

### 9.4 公开方法速查表

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `default_state(edition: int = 2014) -> Dictionary` | 返回 `{"combined": 1, "sheets": {"schema": 1, "cards": {}, ("opportunity_edition": 2024)}, "encounter": {}}`。 |
| `validate_card(card_id: Variant, card_var: Variant) -> Dictionary` | 校验单张角色卡（13 键 `card` + 11 键 `form` + `notes`）。 |
| `validate_encounter(encounter_var: Variant) -> Dictionary` | 校验遭遇交互状态（空 `{}` 或 7 键与 `actions` 11 子键）。 |
| `validate_state(state_var: Variant) -> Dictionary` | 兼容并校验 5 种包络形态（`combined=2`、`combined=1`、纯 `sheets`、纯 `encounter` 或空 `{}`）。 |
| `configure_dnd_opportunity(state: Dictionary) -> Dictionary` / `set_state(state: Dictionary) -> Dictionary` / `get_state() -> Dictionary` | 在 `"preserve"` 策略下记录阻塞警告并安全保存状态（返回含 `status: "playtest_blocked", preserved: true`）；在 `"skip"` 策略下跳过。 |
| `set_edition(edition: int) -> Dictionary` | 切换 `opportunity_edition`（`2014` / `2024`），若已有状态非空则保留原有卡牌与遭遇数据。 |

---

上一页: [地图与视觉插件 SDK](API-Map-and-Visual-Plugins) | 下一页: [日志与模块治理](API-Logging-and-Module-Registry)
