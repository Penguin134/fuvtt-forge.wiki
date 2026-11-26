# 外部包读取与 Snappy 解压

> 适用版本：`fu_sdk v1.3.0` · 获取方式：`sdk.create_package_source()` 与 `sdk.create_snappy_codec()`

这两个无依赖扩展模块用于安全打开外部 `.zip` 或本地目录资源包，以及解压外部存档（如部分地图或规则数据库）中的 Snappy 二进制压缩块。

## 1. `PackageSource`（`modules/package_source.gd`）

`PackageSource` 内置纯 GDScript ZIP 解析（支持 Store 与 Raw Deflate、CRC32 校验与 CP437/UTF-8 文件名），并强制拦截路径穿越、符号链接及压缩炸弹。

```gdscript
var source: RefCounted = sdk.create_package_source()
var res: Dictionary = source.open_package(path, "world.json", ["id", "title"])
if not bool(res.get("ok", false)):
	return session.err_failed("无法打开包：" + str(res.get("reason", "")))
var txt: Dictionary = source.read_text("data/actors.json")
```

### `open_package(path: String, manifest_filename: String = "world.json", required_keys: Array = []) -> Dictionary`
打开 `.zip` 文件或目录，校验清单文件存在及必填键；成功返回：

| 返回键 | 类型 | 说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | `true`（失败返回 `{"ok": false, "reason": String}`） |
| `source_kind` | `String` | `"zip"` 或 `"dir"` |
| `root_name` / `root_prefix` | `String` | 包根名称与自动剥离的单层顶目录前缀 |
| `manifest` / `manifest_bytes` | `Dictionary` / `PackedByteArray` | 已解析清单字典与原始字节 |
| `source_bytes` / `decoded_bytes` / `file_count` | `int` | 源大小、解压总字节与条目数 |
| `warnings` | `Array` | 非致命路径或编码提示 |

### `open_world(path: String) -> Dictionary`
针对常见 VTT 世界包格式（含 `world.json`、`id`/`name` 及 `system`/`coreVersion`/`version`/`title` 标记）的快捷打开入口。

### `read_bytes(rel_path: String) -> Dictionary` / `read_text(rel_path: String) -> Dictionary`
读取指定相对路径文件，返回 `{"ok": bool, "data": PackedByteArray, "reason": String}` 或 `{"ok": bool, "text": String, "reason": String}`。

### `has_file(rel_path)` / `list_files(prefix = "")` / `list_subdirs(prefix = "")` / `close()`
查询文件是否存在、列举路径列表以及释放底层句柄；另有 `get_source_kind()`、`get_root_name()`、`get_root_prefix()`、`get_manifest()`、`get_decoded_bytes_total()`、`get_warnings()`、`get_last_read_error()` 与 `percent_decode(raw)`。

### `normalize_rel_path(raw_ref: String, strip_prefixes: Array = []) -> Dictionary`
清洗外部引用路径，返回 `{"ok": bool, "kind": "empty" | "remote" | "unsafe" | "local", "rel_path": String, "url": String, "exists": bool, "unsafe": bool, "ext": String}`。

## 2. `Snappy`（`modules/snappy.gd`）

默认输出上限常量为 `DEFAULT_MAX_OUTPUT_BYTES = 67108864`（`64 MiB`），防止畸形头导致内存暴涨。

### `get_uncompressed_length(src: PackedByteArray, max_output_bytes: int = DEFAULT_MAX_OUTPUT_BYTES) -> Dictionary`
解析 Snappy 流头部 varint 长度，校验是否超过 `max_output_bytes`。

### `decompress(src: PackedByteArray, max_output_bytes: int = DEFAULT_MAX_OUTPUT_BYTES) -> Dictionary`
执行有界 Snappy 解压，返回 `{"ok": true, "data": PackedByteArray}` 或 `{"ok": false, "reason": String}`。
