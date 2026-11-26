# 事件钩子速查（`Hooks`）

> 适用版本：`fu_runtime v2.0.0` · 获取方式：`runtime.create_hook_helper(context, logger)`

[HookHelper 方法](#hookhelper-方法) | [实体与组件](#实体与组件) | [模式输入与帧](#模式输入与帧) | [房间与存档](#房间与存档) | [战斗棋盘与掷骰](#战斗棋盘与掷骰) | [聊天剧情与清单](#聊天剧情与清单) | [自定义事件规范](#自定义事件规范)

所有内置事件均可通过 `hook_helper.subscribe(hook_id, callback, priority)` 订阅；`HookHelper` 会在订阅前校验回调参数个数是否与 `expected_arity` 匹配，并在 `unbind()` 时自动释放全部 `ExtToken`。标注 **可拦截** 的事件在回调返回 `false` 时中止默认动作。

## `HookHelper` 方法

### `bind(context: Variant) -> bool` / `unbind() -> void`
绑定或解绑 `ExtensionContext`，`unbind()` 会自动撤回当前实例追踪的全部钩子订阅。

### `subscribe(hook_id: StringName, callback: Callable, priority: int = 0) -> Variant`
订阅内置或符合规范的自定义事件；参数个数不匹配或上下文未就绪时返回 `null`，成功返回 `ExtToken`。

### `emit(hook_id: StringName, arguments: Array = []) -> Dictionary` / `emit_custom(hook_id: StringName, payload: Dictionary = {}) -> Dictionary`
派发事件（`emit_custom` 要求目标事件符合 `ext.*` / `mod.*` 命名格式），返回 `{"ok": true, "emitted": bool}` 或 `{"ok": false, "reason": String}`。

### `is_builtin_hook(hook_id)` / `is_custom_namespaced(hook_id)` / `is_registered_hook(hook_id)` / `expected_arity(hook_id)` / `is_cancellable(hook_id)`
静态查询方法，分别检查内置事件、自定义命名空间事件、期望参数个数（自定义为 `1`，未注册为 `-1`）以及是否支持拦截。

### `build_custom_hook_id(prefix: String, plugin_id: String, event_name: String) -> StringName`
规范拼接 `<prefix>.<plugin_id>.<event_name>` 自定义事件名。

## 实体与组件

| Hook ID | 参数数 / 可拦截 | 参数列表与载荷字段 |
| :--- | :--- | :--- |
| `entity.spawned` | 1 / `false` | `entity: BoardToken` |
| `entity.removed` | 1 / `false` | `entity: BoardToken` |
| `entity.trashed` | 1 / `false` | `entity: Node` |
| `entity.restored` | 1 / `false` | `entity: Node` |
| `entity.property_changed` | 4 / `false` | `entity: BoardToken, prop: String, old: Variant, new: Variant` |
| `entity.moved` | 3 / `false` | `entity: BoardToken, from: Vector2, to: Vector2` |
| `entity.motion_committed` | 1 / `false` | `event: Dictionary` |
| `entity.selected` | 1 / `false` | `entity: BoardToken` |
| `entity.deselected` | 1 / `false` | `entity: BoardToken` |
| `comp.added` | 2 / `false` | `host: Node, comp: CompBase` |
| `comp.removed` | 2 / `false` | `host: Node, comp: CompBase` |
| `comp.state_changed` | 2 / `false` | `host: Node, comp: CompBase` |

## 模式输入与帧

| Hook ID | 参数数 / 可拦截 | 参数列表与载荷字段 |
| :--- | :--- | :--- |
| `mode.pre_change` | 2 / **`true`** | `old: String, new: String`（返回 `false` 拦截切换） |
| `mode.changed` | 2 / `false` | `old: String, new: String` |
| `selection.changed` | 1 / `false` | `selected: Array` |
| `viewpoint.changed` | 1 / `false` | `peer_id: int` |
| `input.mouse_button` | 1 / **`true`** | `event: InputEventMouseButton`（返回 `false` 拦截） |
| `input.mouse_motion` | 1 / **`true`** | `event: InputEventMouseMotion`（返回 `false` 拦截） |
| `input.key` | 1 / **`true`** | `event: InputEventKey`（返回 `false` 拦截） |
| `frame.process` | 1 / `false` | `delta: float` |
| `frame.physics` | 1 / `false` | `delta: float` |
| `camera.navigated` | 1 / `false` | `payload: Dictionary` (`kind`, `delta`, `zoom`, `world_pos`) |
| `ui.panel_opened` | 1 / `false` | `payload: Dictionary` (`panel_id`, `source`, `tab_id`) |

## 房间与存档

| Hook ID | 参数数 / 可拦截 | 参数列表与载荷字段 |
| :--- | :--- | :--- |
| `room.player_joined` | 2 / `false` | `peer_id: int, info: Dictionary` |
| `room.player_left` | 1 / `false` | `peer_id: int` |
| `room.player_connection_info_changed` | 2 / `false` | `peer_id: int, info: Dictionary` |
| `room.permission_changed` | 3 / `false` | `host: Node, peer: int, granted: bool` |
| `save.pre_capture` | 1 / `false` | `snapshot: Dictionary` |
| `save.post_capture` | 1 / `false` | `snapshot: Dictionary` |
| `save.pre_restore` | 1 / `false` | `snapshot: Dictionary` |
| `save.post_restore` | 1 / `false` | `snapshot: Dictionary` |
| `palette.armed` | 2 / `false` | `id: String, kind: String` |
| `palette.placed` | 1 / `false` | `placed_node: Node` |

## 战斗棋盘与掷骰

| Hook ID | 参数数 / 可拦截 | 参数列表与载荷字段 |
| :--- | :--- | :--- |
| `combat.round_start` / `combat.round_end` | 1 / `false` | `combat: Object` |
| `combat.turn_start` / `combat.turn_end` | 2 / `false` | `combat: Object, actor: Node` |
| `combat.started` | 1 / `false` | `payload` (`round`, `current_id`, `world_id`) |
| `combat.ended` | 1 / `false` | `payload` (`round`, `world_id`) |
| `vitals.changed` | 1 / `false` | `payload` (`entity`, `entity_id`, `name`, `hp_before`, `hp_after`, `hp_max`, `delta_hp`, `shield_before`, `shield_after`, `kind`) |
| `vitals.downed` | 1 / `false` | `payload` (`entity`, `entity_id`, `name`, `hp_max`) |
| `dice.rolled` | 1 / `false` | `payload` (`request_id`, `actor_name`, `label`, `expr`, `total`, `modifier`, `dice`, `d20_values`, `is_nat20`, `is_nat1`, `visibility`, `source`) |
| `rest.short` / `rest.long` | 1 / `false` | `actor: Node` |
| `area.enter` / `area.exit` / `area.stay_tick` | 1 / `false` | `payload: Dictionary` |
| `door.toggled` | 1 / `false` | `payload` (`door`, `door_id`, `name`, `open`, `actor`, `actor_id`) |
| `portal.teleported` | 1 / `false` | `payload` (`entity`, `from`, `to`, `position`) |
| `trap.triggered` | 1 / `false` | `payload` (`area`, `entity`, `trap_name`, `properties`) |
| `transform.changed` | 1 / `false` | `payload` (`entity`, `template_id`, `depth`, `reverted`) |
| `drawing.stroke_committed` | 1 / `false` | `payload` (`op`, `coords`, `floor`, `tool`, `stroke_id`) |
| `floor.changed` | 1 / `false` | `payload` (`floor_uid`, `floor_name`, `floor_id`) |
| `module.toggled` | 1 / `false` | `payload` (`module_id`, `enabled`) |
| `scene.switched` | 1 / `false` | `payload` (`scene_uid`, `from_scene_uid`, `to_scene_uid`, `scene_name`, `is_entry`) |
| `scene.created` | 1 / `false` | `payload` (`scene_uid`, `scene_name`, `floor_uid`) |
| `entity_box.acted` | 1 / `false` | `payload` (`box_kind`, `action`, `count`) |

## 聊天剧情与清单

| Hook ID | 参数数 / 可拦截 | 参数列表与载荷字段 |
| :--- | :--- | :--- |
| `chat.message_received` | 1 / `false` | `payload` (`number`, `player`, `actor_id`, `actor_name`, `body`, `entity`, `has_image`, `has_sticker`) |
| `avg.stage_changed` | 1 / `false` | `payload` (`scene_uid`, `active`) |
| `avg.dialogue_shown` | 1 / `false` | `payload` (`scene_uid`, `speaker`, `text`, `seq`) |
| `checklist.completed` | 1 / `false` | `payload` (`task_id`, `title`, `category`) |

## 自定义事件规范

自定义事件必须匹配正则 `^(ext|mod)\.[a-z0-9_]+(\.[a-z0-9_]+)+$`，总长度 `<= 128` 字符且至少包含 3 段，固定接收 1 个 `Dictionary` 参数（`expected_arity == 1`，不可拦截）。
