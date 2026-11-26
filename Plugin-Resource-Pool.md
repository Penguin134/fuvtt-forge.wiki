# 资源池（`resource_pool`）

> 所属模块标识：`resource_pool`（Optional）· 获取方式：`builder.resource_pool()`

`resource_pool` 用于在世界层面定义可跟踪数值资源（如体力、法术位、护盾槽，`world.modules.entries["resource_pool"]`），并通过 `comp_resource_pool.gd` 向实体赋予各自当前值与上限。

```gdscript
builder.set_enabled_modules(["resource_pool"])
var rp = builder.resource_pool()
rp.define_resource("spell_slot_1", "一环法术位", 4.0, "#4d8ae6ff", "count", "public")
rp.set_entity_resource(hero_id, "resource_pool:spell_slot_1", 4.0, 4.0)
```

## 常量与字段定义

* `MODULE_VERSION = 1`、`SCHEMA_VERSION = 1`、`LIMIT = 256`、`MAX_VALUE = 1e9`
* `DISPLAY_MODES = ["bar", "number", "count"]`、`VISIBILITY_MODES = ["public", "controllers", "host"]`
* `RECEIPT_STATUSES = ["paid", "cancelled", "undone"]`

资源定义（`DEFINITION_KEYS`）包含以下全部 7 个字段：

| 字段名 | 类型与默认值 | 说明 |
| :--- | :--- | :--- |
| `id` | `String` | 唯一资源标识符 |
| `source` | `String` | 定义来源标记 |
| `name` | `String` | 界面展示名称 |
| `maximum` | `float` | 默认上限值（`<= 1e9`） |
| `color` | `String`（`"#4d8ae6ff"`） | 8 位十六进制 RGBA 颜色串 |
| `display` | `String` | `"bar"` \| `"number"` \| `"count"` |
| `visibility` | `String` | `"public"` \| `"controllers"` \| `"host"` |

* **世界状态**：`{"schema_version": 1, "definitions": {<res_id>: def_dict}}`
* **组件状态**：`{"schema_version": 1, "values": {<res_id>: {"current": float, "maximum": float}}}`

## 公开方法

### `default_state()` / `default_component_state()` / `is_valid_resource_id(id)` / `make_definition(key_or_id, name, maximum, color_hex = "#4d8ae6ff", display = "bar", visibility = "public")` / `make_entity_state(values = {})`
构造默认世界/组件状态与标准资源定义字典。

### `validate_definition` / `validate_definitions_state` / `validate_state` / `validate_component_state`
校验资源定义与实体数值字典是否满足范围与类型约束。

### `configure_resource_pool` / `set_state` / `define_resource(...)` / `attach_resource_pool(...)` / `set_entity_resource(entity_id, resource_id, current, maximum = -1.0, parked = false, manual = false)` / `get_state()`
写入全局资源定义、为实体挂载资源池组件或设置单资源初始值。
