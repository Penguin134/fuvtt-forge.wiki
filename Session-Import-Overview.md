# 会话导入与 `FuSdk` 入口总览

> 适用版本：`fu_sdk v1.3.0` · 脚本路径：`shared/sdk/fu_sdk/v1.gd`

`FuSdk` 是所有 `fus.session-plugin.v1`（及 `scope: "hybrid"`）局外会话导入插件的统一入口，负责创建导入会话（`ImportSession`）、世界构建器（`WorldBuilder`）、结构化日志（`LogBus`）、模块注册表（`ModuleRegistry`）以及 4 个扩展 I/O 模块。

```gdscript
var sdk_script: Script = load(base_dir.path_join("lib/fu_sdk/v1.gd")) as Script
var sdk: RefCounted = sdk_script.new()
var session: RefCounted = sdk.create_session(host, options)
```

## 1. `FuSdk` 工厂与强转方法

### `create_session(host: RefCounted, options: Dictionary = {}) -> ImportSession`
创建本次导入任务的 `ImportSession` 会话控制对象。

### `create_world_builder(session: ImportSession = null, source_units_per_cell: float = 150.0) -> WorldBuilder`
创建世界构建器；若传入非空 `session` 则自动调用 `setup(session, source_units_per_cell)`。

### `create_logger(options: Dictionary = {}) -> RefCounted`
创建 `LogBus` 实例（`options` 支持 `max_entries`、`min_level`、`emit_to_engine`、`host`、`forward_reports`）。

### `create_module_registry(log_bus: RefCounted = null, session: ImportSession = null) -> RefCounted`
创建独立 `ModuleRegistry` 实例（通常可直接通过 `builder.get_module_registry()` 获取）。

### `create_plugin_sdk(module_id: String, world_builder: WorldBuilder = null) -> RefCounted`
按模块 ID 创建分插件 SDK 实例；传入 `world_builder` 时自动完成配置。

### `create_package_source()` / `create_asset_publisher()` / `create_entity_library_writer()` / `create_snappy_codec()`
分别创建 4 个扩展 I/O 模块实例（均返回 `RefCounted`），详见 [外部包读取与 Snappy 解压](IO-Package-and-Snappy) 与 [贴图发布与实体库写入](IO-Asset-and-Entity-Publishing)。

### `coerce_bool` / `coerce_string` / `coerce_int` / `coerce_float`
提供与 `ValueUtils` 一致的标量强转入口，安全处理 `Variant` 用户配置项。

## 2. `ImportSession` 会话控制与返回构造

### `get_host()` / `get_logger()` / `set_logger(logger)` / `get_options()` / `get_adapter()` / `get_archived_asset_count()`
访问底层宿主桥接对象、日志器、原始设置字典及已归档资源计数。

### `get_option(key, default_value = null)` / `get_bool_option` / `get_string_option` / `get_int_option` / `get_float_option` / `sanitize_options(defaults)`
安全读取用户在客户端插件面板填写的 `settings` 配置项。

### `is_cancelled() -> bool` / `report_progress(message: String)` / `add_warning(message: String)`
轮询用户是否取消导入、更新界面进度文本以及向导入结果摘要追加警告。

### `inspect_source(path)` / `decode_source(path)` / `validate_sprite_path(sprite_ref)` / `archive_remote_image(url: String, proxy: String = "") -> String`
调用宿主提供的只读文件检测与远端图片下载归档（返回 `asset://...` 引用，失败返回 `""`）。

### `ok_inspect(source_path: String, counts_override: Dictionary = {}, remote_assets: Dictionary = {}, decoded_bytes: int = -1, display_name: String = "") -> Dictionary`
生成 `inspect_import(...)` 的标准成功返回结构：

| 返回键 | 类型 | 说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 固定为 `true` |
| `name` / `sha256` | `String` | 显示名称与源文件 SHA-256 |
| `source_bytes` / `decoded_bytes` / `unique_images` | `int` | 源字节数、解码后字节数与去重图片数 |
| `counts` | `Dictionary` | 默认包含 12 个计数键：`records`, `images`, `selected_images`, `maps`, `characters`, `objects`, `text`, `drawings`, `walls`, `doors`, `hidden`, `unsupported` |
| `assets` | `Dictionary` | 需预估流量的远端图片 URL 到像素面积映射 |

### `err_cancelled() -> Dictionary` / `err_failed(reason: String) -> Dictionary`
分别返回 `{"ok": false, "reason": "cancelled"}` 与 `{"ok": false, "reason": reason}`。
