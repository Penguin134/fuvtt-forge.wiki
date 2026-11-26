# 传送门（`portal`）

> 所属模块标识：`portal`（Optional · 前置依赖：`areas`）· 获取方式：`builder.portal()`

`portal` 在两个挂载了 `comp_area.gd` 的区域实体之间建立双向传送配对关系（`comp_portal.gd`）。宿主实体必须先拥有区域组件（参见 [触发区域（areas）](Plugin-Areas)），且不可与 `scene_box` 共存。

```gdscript
builder.set_enabled_modules(["areas", "portal"])
var ring := [PackedVector2Array([Vector2(-32, -32), Vector2(32, -32), Vector2(32, 32), Vector2(-32, 32)])]
var a_res: Dictionary = builder.areas().add_area_entity("p_a", "入口门", Vector2(100, 100), Vector2(64, 64), ring)
var b_res: Dictionary = builder.areas().add_area_entity("p_b", "出口门", Vector2(800, 100), Vector2(64, 64), ring)
builder.portal().link_pair(a_res["entity_id"], b_res["entity_id"])
```

## 常量与组件状态

* `COMP_PORTAL_SCRIPT = "res://modules/portal/comp_portal.gd"`
* 组件状态字典仅包含 `pair_key`（32 位小写十六进制字符串，同一 `pair_key` 标识一对互通传送门）。

## 公开方法

### `is_valid_pair_key(pair_key: String) -> bool` / `normalize_pair_key(pair_key: String) -> String`
校验或规范化 32 位小写十六进制 `pair_key`（内部会自动清理 BOM、NUL 字节与首尾空白）。

### `make_portal_state(pair_key: String = "") -> Dictionary` / `validate_portal_state(state: Dictionary, entity: Dictionary = {}) -> Dictionary`
生成或校验传送门组件状态（`make_portal_state("")` 留空时返回 `{"pair_key": ""}`；如需自动生成共享密钥请使用 `link_pair`）。

### `attach_portal(entity_id: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary`
向单个已挂载 `comp_area` 的实体附着传送门组件，返回 `{"ok": true, "entity_id": String, "pair_key": String, "parked": bool, "manual": bool}`。

### `link_pair(entity_a: String, entity_b: String, pair_key: String = "", parked: bool = false, manual: bool = false) -> Dictionary`
一步将两个区域实体配对为双向传送门（`pair_key` 留空时基于两实体 ID 自动生成确定性 32 位十六进制共享密钥）。
