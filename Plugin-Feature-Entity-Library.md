# 实体与预设素材库（`feature_entity_library`）

> 所属模块标识：`feature_entity_library`（Core，默认启用）· 获取方式：`builder.entity_library()`

`feature_entity_library` 将底层 `EntityLibraryWriter` 与 `ModuleRegistry` 结合，帮助导入插件构造标准模板条目（`unit` / `object` / `map` / `preset` / `folder`），校验预设携带的组件是否启用，并在完成检查后原子写入宿主素材库。

```gdscript
var lib = builder.entity_library()
if lib.can_write_library(host):
	var res: Dictionary = lib.register_entries("my_importer", [{
		"id": "goblin_scout",
		"name": "哥布林斥候",
		"sprite_ref": sprite_path,
		"size_world": Vector2(64, 64),
		"create_preset": false,
	}], host, session)
```

## 常量与模板字段

* `LIBRARY_RECORD_VERSION = 1`、`MIN_ENTITY_SIZE = Vector2(4.0, 4.0)`
* `KINDS = ["folder", "unit", "object", "map", "preset"]`
* `TEMPLATE_DATA_KEYS`（全部 9 项字段）：`id`, `name`, `type`, `category`, `size`, `color`, `sprite`, `components`, `selectable_in_select_mode`

## 公开方法

### `set_writer(writer: RefCounted)` / `get_writer() -> RefCounted` / `can_write_library(host = null) -> bool`
绑定或查询底层 `EntityLibraryWriter`，并判断当前宿主是否支持素材库注册。

### `build_template_data(id, name, sprite_ref = "", size_world = Vector2(64, 64), is_unit = true, color = Color.WHITE, type = "generic", category = "library", extra_components = {}) -> Dictionary`
构造包含 `TEMPLATE_DATA_KEYS` 全量字段的世界模板数据字典（`size_world` 为 **`world`** 世界画布像素尺寸，供 `builder.add_template(...)` 使用，而非 `register_entries` 的输入格式）。

### `inspect_preset_components(entry_or_record: Dictionary) -> Dictionary` / `validate_preset_components(record_or_snapshot: Dictionary) -> Dictionary`
解析并校验预设条目挂载的组件是否符合当前 `ModuleRegistry` 启用状态与约束。

### `register_entries(namespace_id, entries, host = null, session = null, enabled = true) -> Dictionary` / `register_presets(namespace_id, presets, host = null, session = null) -> Dictionary`
向宿主素材库批量注册普通条目或预设（`entries` 每项使用 `id`、`name`、`folder_name`、`sprite_ref`、`size_world`、`create_preset` 等字段；遇到未启用模块组件时默认 `"preserve"` 策略仅发出警告，`"skip"` 策略下自动过滤或降级）；失败时可调用 `rollback_last_registration()` 回滚。
