# 编辑模式与单位标记（`feature_edit_mode`）

> 所属模块标识：`feature_edit_mode`（Core，默认启用）· 获取方式：`builder.edit_mode()`

`feature_edit_mode` 负责将普通实体标记为可操作单位（挂载 `comp_unit.gd`），配置实体可见性、锁定状态、占地半径、选中模式及操作权限（`comp_permission.gd`）。注意单位标记与 [场景边界盒（scene_box）](Plugin-Scene-Box) 互斥。

```gdscript
var em = builder.edit_mode()
var perm: Dictionary = em.make_permission_state("", ["player_a"], false, true)
em.set_entity_permissions(hero_id, perm)
em.set_footprint_radius(hero_id, 32.0)
em.mark_as_unit(hero_id)
```

## 常量与默认值

* `COMP_UNIT_SCRIPT = "res://scenes/entities/components/comp_unit.gd"`
* `MIN_FOOTPRINT_RADIUS = 0.5`、`MAX_FOOTPRINT_RADIUS = 4096.0`、`DEFAULT_FOOTPRINT_RADIUS = 32.0`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`

## 公开方法

### `make_unit_state() -> Dictionary`
返回标准单位组件初始状态 `{"schema_version": 1}`。

### `make_permission_state(owners_csv = "", owner_player_ids = [], all_players_can_operate = false, gm_can_operate = true) -> Dictionary`
构造权限组件字典，包含 `owners_csv`（`String`）、`gm_can_operate`（`bool`）、`all_players_can_operate`（`bool`）、`owner_peers`（`PackedInt32Array`）与 `owner_player_ids`（`PackedStringArray`）。

### `attach_unit_marker(entity_id: String, parked: bool = false, manual: bool = false) -> Dictionary`
向实体挂载 `comp_unit.gd`（返回 `{"ok": true, ...}` 或失败原因如与 `scene_box` 冲突、`manual_requires_parked`）；快捷布尔封装为 `mark_as_unit(...) -> bool`。

### `is_unit(entity_id: String) -> bool`
检查实体是否具备单位宿主资格（`selectable_in_select_mode == true` 或存在非停放 `comp_unit`）。

### `set_entity_flags(entity_id: String, hidden: bool = false, locked: bool = false) -> bool`
更新实体的 `entity_hidden` 与 `entity_locked` 标志。

### `set_entity_permissions(entity_id: String, permission_state: Dictionary) -> bool`
写入实体的 `comp_permission` 权限状态。

### `set_footprint_radius(entity_id: String, radius: float) -> bool` / `set_selectable_in_select_mode(entity_id: String, selectable: bool) -> bool`
分别设置单位碰撞占地半径（`0.5–4096.0`）与选择模式下是否可选中。

### `validate_unit_entity(entity: Dictionary) -> Dictionary`
校验实体字典结构与单位约束，返回 `{"ok": bool, "errors": Array[String]}`。
