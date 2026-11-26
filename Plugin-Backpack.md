# 背包槽位（`backpack`）

> 所属模块标识：`backpack`（Optional · 前置：`unit` 宿主）· 获取方式：`builder.backpack()`

`backpack` 为单位实体挂载 16 格固定槽位物品背包组件（`comp_backpack.gd`），支持物品堆叠数、名称、备注、自定义扩展字段以及交易回执摘要。要求宿主满足单位条件，且与 `scene_box` 互斥。

```gdscript
builder.set_enabled_modules(["backpack"])
var bp = builder.backpack()
var potion: Dictionary = bp.make_item("治疗药水", 2, "恢复 2d4+2 生命")
bp.add_item(hero_id, potion, 0)
```

## 常量与状态结构

* `COMP_BACKPACK_SCRIPT = "res://modules/backpack/comp_backpack.gd"`
* 配额：`SLOT_COUNT = 16`（槽位键 `"0"` 到 `"15"`）、`MAX_STACK = 999`、`MAX_NAME_LENGTH = 48`、`MAX_NOTE_LENGTH = 160`、`MAX_RECEIPTS = 256`、`MAX_ITEM_BYTES = 8192`
* **组件状态**：`{"revision": String, "slots": {"0".."15": {"name": String, "note": String, "qty": int, ...extra_fields}}, ("receipts": {<uid>: <64hex>})}`

## 公开方法

### `default_state() -> Dictionary` / `make_item(name: String, qty: int = 1, note: String = "", extra_fields: Dictionary = {}) -> Dictionary`
生成空背包状态或单件物品字典（支持附加 `extra_fields`，但单件总序列化字节上限为 `8192`）。

### `validate_item(item_var)` / `validate_state(state_var, entity: Dictionary = {}, parked: bool = false) -> Dictionary`
校验物品字段配额、32 位小写十六进制修订号 `revision`（`receipts` 摘要值为 64 位十六进制且允许大写）及单位宿主资格。

### `attach_backpack(entity_id, state = {}, parked = false, manual = false) -> Dictionary` / `set_backpack(...)`
向单位实体挂载或覆写完整背包组件状态。

### `add_item(entity_id: String, item: Dictionary, slot_index: int = -1, parked: bool = false, manual = false) -> Dictionary`
向指定槽位（`slot_index = -1` 时自动寻找首个空槽位）追加物品，必要时自动初始化背包组件。
