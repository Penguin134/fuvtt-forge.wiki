# 实体图钉笔记（`entity_notes`）

> 所属模块标识：`entity_notes`（Candidate 候选模块）· 获取方式：`builder.entity_notes()`

`entity_notes` 属于目录外的候选模块（`status: "uncatalogued_candidate"`），用于在实体或地图点位挂载文本笔记组件 `comp_entity_note.gd`。由于尚处于候选阶段，分插件的 `attach_note`、`attach_entity_note` 与 `add_text_pin` **默认传入 `parked = true`**（自动停放保留数据）。

```gdscript
var notes = builder.entity_notes()
var pin_res: Dictionary = notes.add_text_pin("pin_1", "暗门机关提示", Vector2(500, 300), "机关提示", true)
```

## 常量与组件状态

* `COMP_ENTITY_NOTE_SCRIPT = "res://scenes/candidates/entity_notes/comp_entity_note.gd"`
* `SCHEMA_VERSION = 1`、`MAX_TEXT_LENGTH = 32768`
* `STATE_FIELDS`：`["schema_version", "text", "keep_screen_size", "is_pin"]`
* 组件状态：`{"schema_version": 1, "text": String, "keep_screen_size": bool, "is_pin": bool}`

## 公开方法

### `make_note_state(text: String, is_pin: bool = true, keep_screen_size: bool = true) -> Dictionary` / `validate_note_state(state: Dictionary) -> Dictionary`
构造或校验笔记组件状态字典。

### `attach_note(entity_id: String, text: String, is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary` / `attach_entity_note(entity_id: String, text_or_state: Variant = "", is_pin: bool = true, keep_screen_size: bool = true, parked: bool = true, manual: bool = false) -> Dictionary`
向已有实体挂载 `comp_entity_note.gd`。

### `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(40, 40), hidden: bool = false, layer_uid_override: String = "", manual: bool = false) -> Dictionary`
在 **`source`** 坐标 `center_src` 处直接创建图钉实体并附着笔记组件（注意与 `builder.add_text_pin(...)` 快捷方法区别：后者默认 `parked = false` 且直接返回 `String` 实体 ID）。
