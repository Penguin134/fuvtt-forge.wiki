# 桌面交互 API（`DesktopApiHelper`）

> 适用版本：`fu_runtime v2.0.0` · 获取方式：`runtime.create_desktop_api_helper(context, logger)`

`DesktopApiHelper` 封装了宿主 `desktop_api` 能力，覆盖房间角色与权限查询、场景/楼层/镜头控制、实体与生命值脱敏读取、掷骰调用及 GM 专有模块存档回溯。

```gdscript
var api: RefCounted = _runtime.call(&"create_desktop_api_helper", context, _logger) as RefCounted
if bool(api.call(&"is_available")) and bool(api.call(&"is_gm")):
	var saved: Dictionary = api.call(&"read_saved_module_entry", "sdk_log_console") as Dictionary
```

## 1. 生命周期与上下文绑定

### `bind(context_or_api: Variant) -> bool`
绑定 `ExtensionContext` 或原生 `desktop_api` 对象；绑定成功返回 `true`。

### `unbind() -> void`
释放弱引用与缓存，建议在 `_on_unregister()` 中显式调用。

### `get_api() -> Object` / `is_available() -> bool` / `get_desktop() -> Node`
返回底层 API 服务对象、服务是否可用以及当前 `DesktopScreen` 节点引用。

## 2. 权限、联机角色与房间玩家

### `is_gm() -> bool`
判断当前本机用户是否为主持人（GM）。

### `network_role() -> String`
返回当前联机角色，宿主常见值包括 `"solo"`、`"host"`、`"client"`（不可用时回退 `"solo"`）。

### `local_peer_id() -> int` / `local_player_id() -> String`
分别返回当前客户端 `peer_id`（默认 `1`）与稳定玩家标识（Host/Solo 下默认为 `"host"`）。

### `joined_players() -> Array[Dictionary]`
返回当前房间已加入玩家列表，每项为经有界深拷贝的玩家信息字典并附带 `"peer_id": int`。

### `can_command_entity(entity_or_id: Variant, peer: int = 0) -> bool`
校验指定 `peer`（`0` 表示本机）是否拥有指令控制该实体的权限。

## 3. 场景、楼层、坐标系与模式

### `active_scene_uid() -> String` / `active_scene_name() -> String`
返回当前激活场景的 32 位 UID 与显示名称。

### `active_floor_uid() -> String` / `active_floor_id() -> int`
返回当前激活楼层的 UID 与数字序号（不可用时返回 `-1`）。

### `world_units_per_cell() -> float`
读取当前启用 `grid_alignment` 的 `cell_size`（`>= 8.0`），否则返回 `DEFAULT_CELL_SIZE`（`64.0`）。

### `screen_to_world(screen_pos: Vector2) -> Vector2` / `world_to_screen(world_pos: Vector2) -> Vector2`
在屏幕视口坐标与 **`world`（世界画布像素坐标）** 之间双向换算。

### `camera_position() -> Vector2` / `camera_zoom() -> Vector2`
获取当前相机中心（**`world`** 坐标）与缩放向量。

### `focus_camera(world_pos: Vector2) -> bool` / `focus_entity(entity_id: String) -> bool`
将相机平移聚焦至指定 **`world`** 坐标或实体位置。

### `current_mode() -> String` / `set_mode(mode_id: String) -> bool`
读取或切换桌面顶栏交互模式（内置模式为 `"select"`、`"edit"`、`"build"`）。

## 4. 实体、生命脱敏、掷骰与存档读取

### `find_entity(entity_id: String) -> Object` / `get_entities(active_floor_only: bool = true) -> Array` / `selected_entities() -> Array`
按 ID 查找棋子、列出当前楼层或全图实体，以及获取当前选中实体数组。

### `read_entity_vitals(entity_or_id: Variant) -> Dictionary`
读取实体生命值与护甲信息（来自 `stat_bubble` 或 `VitalsBridge`），自动处理非 GM/权限锁定时的脱敏遮蔽：

| 状态 | 返回字典结构与字段 |
| :--- | :--- |
| 失败 | `{"ok": false, "reason": "desktop_api_unavailable" \| "entity_unavailable" \| "no_vitals_provider" \| "invalid_vitals_response"}` |
| 非 GM 脱敏 | `{"ok": true, "masked": true, "entity_id": String, "name": String, "source_kind": String}` |
| 完整可读 | `{"ok": true, "masked": false, "entity_id": String, "name": String, "source_kind": String, "hp_cur": int, "hp_max": int, "shield": int, "ac": int, "hp_locked": bool, ...}` |

### `is_vitals_masked(vitals: Dictionary) -> bool`
静态判定方法：仅检查 `bool(vitals.get("masked", false))`；当 `vitals` 调用失败（`ok == false` 且无 `masked` 字段）时返回 `false`，调用方需先检查 `bool(vitals.get("ok", false))`。

### `request_roll(expression: String, label: String = "") -> Dictionary`
发起一次掷骰请求；失败返回 `{"ok": false, "reason": "empty_expression" | "desktop_api_unavailable" | "runtime_unavailable" | "dice_module_inactive" | "dice_call_failed" | "invalid_roll_response"}`。

### `read_saved_module_entry(module_id: String) -> Dictionary`
**仅 GM 可读**：返回 `world.modules.entries[module_id]` 的深拷贝（如 `{"version": int, "state": Dictionary}`）；非 GM 客户端或 `module_id` 为空时安全返回 `{}`。
