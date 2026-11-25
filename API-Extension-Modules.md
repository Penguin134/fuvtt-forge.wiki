# 扩展子模块 API：`PackageSource`、`AssetPublisher`、`EntityLibraryWriter` 与 `SnappyCodec`

> 本页收录随 `fu_sdk` 一并打包的 4 个独立 I/O 与资产扩展子模块。所有子模块均通过 `sdk.create_*()` 工厂方法按需实例化，适合在读取 `.zip` / 文件夹战役包、发布本地图片、写入全局角色素材库或解压 Snappy 二进制块时使用。
>
> **素材库选型提示**：若你在执行全局角色素材库批量注册时需要自动结合 `ModuleRegistry` 检查 `"simple_fog"` 视野预设可用性并按 `"preserve"` / `"skip"` 策略自动降级，推荐直接调用 [WorldBuilder 与五大核心插件 SDK](API-WorldBuilder) 中的 `builder.entity_library()`，而非底层的 `sdk.create_entity_library_writer()`。

## 1. `PackageSource` 压缩包与目录读取子模块（`modules/package_source.gd`）

> **模块速览**：`sdk.create_package_source()` | **分类**：独立扩展 I/O 模块（无需 `set_enabled_modules`）
> **用途**：用同一套相对路径 API 读取 `.zip` 归档或本地已解压目录，自动过滤 macOS 垃圾文件、剥离 UTF-8 BOM 并兼容大小写路径查找。
> **前提与约束**：传入目录模式下需指向清单文件名（如 `manifest.json`）；读取完毕务必调用 `pkg.close()` 释放文件句柄。

### 1.1 实例化与最小调用示例

```gdscript
var pkg: RefCounted = sdk.create_package_source()
var open_res: Dictionary = pkg.open_package(path, "manifest.json", ["scenes"])
if not bool(open_res.get("ok", false)):
	return session.err_failed("打开源包失败：" + str(open_res.get("reason", "open_failed")))
var text_res: Dictionary = pkg.read_text("data/scenes.json")
if not bool(text_res.get("ok", false)):
	pkg.close()
	return session.err_failed("读取场景文件失败：" + str(text_res.get("reason", "read_failed")))
var ref_info: Dictionary = pkg.normalize_rel_path("maps/tavern_1f.webp")
if bool(ref_info.get("ok", false)) and bool(ref_info.get("exists", false)):
	session.report_progress("找到贴图：" + str(ref_info.get("rel_path", "")))
pkg.close()
```

### 1.2 返回字典字段表与公开方法速查表

#### `open_package` / `open_world` 成功返回字典字段（10 键）

失败时返回 `{"ok": false, "reason": "<错误原因>"}`；成功时返回以下 10 个字段：

| 返回字典字段 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 固定为 `true`。 |
| `source_kind` | `String` | `"zip"`（ZIP 压缩包）或 `"dir"`（本地解压目录）。 |
| `root_name` | `String` | 包根目录名称。 |
| `root_prefix` | `String` | ZIP 内清单所在的前缀子目录（根目录时为 `""`）。 |
| `manifest` | `Dictionary` | 已解析为 `Dictionary` 的清单 JSON 对象。 |
| `manifest_bytes` | `PackedByteArray` | 清单文件的原始字节流。 |
| `source_bytes` | `int` | 物理入口文件字节大小。 |
| `decoded_bytes` | `int` | 包内所有有效文件的未压缩总字节数（可直接传给 `session.ok_inspect` 的 `decoded_bytes` 参数）。 |
| `file_count` | `int` | 包内索引到的有效文件总数。 |
| `warnings` | `Array[String]` | 打开与扫描期间产生的非致命警告列表。 |

#### `normalize_rel_path` 返回字典字段（7 键）

| 返回字典字段 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 引用语法是否合法（空路径或含 `..` / `user://` 等不安全协议时为 `false`）。 |
| `kind` | `String` | 引用类别：`"local"`（包内相对路径）、`"remote"`（`http/https` 网络地址）、`"empty"`（空引用）或 `"unsafe"`（不安全路径）。 |
| `rel_path` | `String` | 当 `kind == "local"` 时，返回规范化并匹配包内真实大小写后的相对路径。 |
| `url` | `String` | 当 `kind == "remote"` 时，返回原始 URL 字符串。 |
| `exists` | `bool` | 当 `kind == "local"` 时表示包内是否确实存在该文件；`kind == "remote"` 时固定为 `true`。 |
| `unsafe` | `bool` | 是否因包含 `..`、盘符冒号或非法协议（`user://` / `file://` / `res://` / `data:`）被安全拦截。 |
| `ext` | `String` | 不含点号的小写文件扩展名（如 `"png"`、`"webp"`）。 |

#### 公开方法速查表

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `open_package(path: String, manifest_filename: String = "world.json", required_keys: Array = []) -> Dictionary` | 打开 `.zip` 归档（支持根目录或单层顶层目录）或指向 `manifest_filename` 的本地目录，校验 `required_keys` 并建立大小写不敏感索引。 | 10 键 `Dictionary` 或 `{"ok": false, "reason": String}` |
| `open_world(path: String) -> Dictionary` | Foundry VTT 世界包专用快捷打开方法（校验 `world.json` 含 `id`/`name` 及 `system`/`coreVersion`/`version`/`title`）。 | 同 `open_package` |
| `read_text(rel_path: String) -> Dictionary` | 按包内相对路径读取 UTF-8 文本（自动剥离 UTF-8 BOM 并校验 UTF-8 合法性）。 | `{"ok": true, "text": String, "reason": ""}` 或失败字典 |
| `read_bytes(rel_path: String) -> Dictionary` | 按包内相对路径读取原始二进制字节（ZIP 模式下自动执行 DEFLATE 解压与 CRC32 校验）。 | `{"ok": true, "data": PackedByteArray, "reason": ""}` 或失败字典 |
| `normalize_rel_path(raw_ref: String, strip_prefixes: Array = []) -> Dictionary` | 对 URL 百分号编码、查询参数、反斜杠、前缀目录（`strip_prefixes`）及网络链接分类并执行防穿越检查。 | 7 键 `Dictionary` |
| `has_file(rel_path: String) -> bool` | 检查包内是否存在该相对路径文件（大小写不敏感）。 | `bool` |
| `list_files(prefix: String = "") -> Array[String]` | 返回排序后的包内所有文件相对路径列表（可按子目录 `prefix` 过滤）。 | `Array[String]` |
| `list_subdirs(prefix: String = "") -> Array[String]` | 返回指定目录下的直接一级子目录列表。 | `Array[String]` |
| `percent_decode(raw: String) -> String` | 对 URL 百分号编码字符串执行 UTF-8 解码（含 NUL 或非法 UTF-8 返回 `""`）。 | `String` |
| `get_manifest() -> Dictionary` / `get_source_kind() -> String` | 获取已解析清单字典 / 来源类型（`"zip"`、`"dir"` 或 `""`）。 | `Dictionary` / `String` |
| `get_root_name() -> String` / `get_root_prefix() -> String` | 获取包根目录名 / ZIP 顶层前缀目录。 | `String` |
| `get_decoded_bytes_total() -> int` / `get_warnings() -> Array[String]` / `get_last_read_error() -> String` | 获取未压缩总字节数、打开期间警告列表副本及最近一次读取失败原因码。 | `int` / `Array[String]` / `String` |
| `close() -> void` | 关闭底层 ZIP 文件句柄并清空内存索引。 | `void` |
| `static is_valid_utf8(bytes: PackedByteArray) -> bool` / `static strip_utf8_bom(bytes: PackedByteArray) -> PackedByteArray` | 静态方法：校验合法 UTF-8 字节序列 / 剥离前 3 字节 `EF BB BF` UTF-8 BOM。 | `bool` / `PackedByteArray` |

## 2. `AssetPublisher` 本地图片校验、转码与发布子模块（`modules/asset_publisher.gd`）

> **模块速览**：`sdk.create_asset_publisher()` | **分类**：独立扩展 I/O 模块（无需 `set_enabled_modules`）
> **用途**：校验 PNG/JPG/WebP/BMP/SVG 二进制头，将 BMP/SVG 自动无损转码为 PNG，并发布为客户端共享 `asset://<64位sha256>.<ext>` 引用。
> **前提与约束**：远端 `http/https` 图片应交由 `session.archive_remote_image`（或使用 `resolve_sprite_ref` 统一路由）；导入中止时应调用 `rollback_published_files()`。

### 2.1 实例化与最小调用示例

```gdscript
var pkg: RefCounted = sdk.create_package_source()
var publisher: RefCounted = sdk.create_asset_publisher()
var open_res: Dictionary = pkg.open_package(path, "manifest.json", ["scenes"])
if not bool(open_res.get("ok", false)):
	return session.err_failed("无法打开战役包：" + str(open_res.get("reason", "open_failed")))
var ref_info: Dictionary = pkg.normalize_rel_path("maps/tavern_floor1.webp")
var map_sprite_ref: String = ""
if bool(ref_info.get("ok", false)) and str(ref_info.get("kind", "")) == "local" and bool(ref_info.get("exists", false)):
	var pub_res: Dictionary = publisher.publish_from_source(str(ref_info["rel_path"]), pkg, host, session)
	if not bool(pub_res.get("ok", false)):
		session.add_warning("贴图发布失败：" + str(pub_res.get("reason", "unknown")))
	else:
		map_sprite_ref = str(pub_res["sprite_path"]) # 形如 "asset://<64位sha256>.webp"
pkg.close()
```

### 2.2 返回字典字段表与公开方法速查表

#### `publish_from_source` / `publish_bytes` 返回字典字段（9 键）

| 返回字典字段 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 发布是否成功。 |
| `sprite_path` | `String` | 成功时返回 `"asset://<64位sha256>.<ext>"`；失败时为 `""`。 |
| `sha256` | `String` | 最终落盘图片字节流的 64 位小写 SHA-256 哈希（失败为 `""`）。 |
| `ext` | `String` | 最终输出扩展名（`png` / `jpg` / `jpeg` / `webp`；原图为 `bmp` 或 `svg` 时自动变为 `"png"`）。 |
| `width` / `height` | `int` | 图片像素宽度与像素高度（失败时为 `0`）。 |
| `converted` | `bool` | 是否经历了 `bmp/svg -> png` 自动转码。 |
| `status` | `String` | 仅成功时包含，固定为 `"local_published"`。 |
| `unsupported` | `bool` | 仅失败时包含，指示是否因不受支持的图片格式（如 `.gif`）导致。 |
| `reason` | `String` | 成功时为 `""`；失败时记录具体错误原因。 |

#### `resolve_sprite_ref` 的 `options` 与返回值字段

* **输入 `options`（可选）**：`"skip_missing_assets"` (`bool`，默认 `true`)、`"download_remote_assets"` (`bool`，默认 `true`)、`"proxy"` (`String`，默认 `""`)。
* **返回值（4 键）**：`ok` (`bool`)、`sprite_path` (`String`)、`status`（`"local_published"` / `"remote_archived"` / `"skipped"` / `"unsupported"`，失败分支可省略）、`reason` (`String`)。

#### 公开方法速查表

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `publish_from_source(rel_path: String, source: RefCounted, host: RefCounted, session: RefCounted = null) -> Dictionary` | 从已打开 `PackageSource` 读取 `rel_path` 图片并完成校验、转码、缓存与共享库发布。 | 9 键发布结果 `Dictionary` |
| `publish_bytes(raw_bytes: PackedByteArray, ext_hint: String, host: RefCounted, session: RefCounted = null, cache_key: String = "") -> Dictionary` | 从内存字节流（如 Base64 解码数据）校验、转码并发布；`cache_key` 用于业务键去重缓存。 | 9 键发布结果 `Dictionary` |
| `validate_and_prepare_image_bytes(raw_bytes: PackedByteArray, ext_hint: String = "") -> Dictionary` | 仅在内存中校验图片头部（拦截损坏流、XML 炸弹与 `.gif`）、读取宽高并把 `bmp`/`svg` 转码为 `png`。 | `{"ok": bool, "bytes": PackedByteArray, "ext": String, "width": int, "height": int, "converted": bool, "unsupported": bool, "reason": String}` |
| `resolve_sprite_ref(ref_str: String, ref_info: Dictionary, source: RefCounted, host: RefCounted, session: RefCounted, options: Dictionary = {}) -> Dictionary` | 统一路由包内 `"local"` 图片与 `"remote"` 网络 URL 图片，按 `options` 控制缺失降级。 | `{"ok": bool, "sprite_path": String, "status"?: String, "reason": String}` |
| `prevalidate_local_refs(logical_refs: Array, assets_map: Dictionary, source: RefCounted, session: RefCounted) -> void` | 利用线程池并发预校验与转码本地图片并预热内存缓存（响应 `session.is_cancelled()` 中断）。 | `void` |
| `rollback_published_files() -> int` / `cleanup_published() -> void` | 取消或中止时删除本次新写入的共享库物理文件并清空缓存，返回清理文件数。 | `int` / `void` |
| `get_published_files() -> Array[String]` / `get_published_count() -> int` | 查询本次会话新落盘的物理文件路径列表副本与数量。 | `Array[String]` / `int` |
| `set_shared_asset_store(store: Variant, allow_mock: bool = false) -> void` | 单元测试注入模拟存储接口专用，生产插件无需调用。 | `void` |

## 3. `EntityLibraryWriter` 全局角色素材库写入子模块（`modules/entity_library_writer.gd`）

> **模块速览**：`sdk.create_entity_library_writer()` | **分类**：独立扩展 I/O 模块（底层纯写入器）
> **用途**：将生物/道具条目幂等写入客户端跨战役共享的全局角色素材库（`<root>/entity-library/`），支持多级目录树与原子回滚。
> **前提与约束**：本写入器**不检查** `ModuleRegistry` 门控；若预设条目包含 `vision_radius > 0` 等可选组件，请改用 `builder.entity_library()`（见 [WorldBuilder](API-WorldBuilder)）。

### 3.1 实例化与最小调用示例

```gdscript
var lib_writer: RefCounted = sdk.create_entity_library_writer()
var entries: Array = [
	{
		"id": "goblin_archer",
		"name": "地精弓箭手",
		"folder_name": "怪物/地精",
		"sprite_ref": "", # 可填入上节 AssetPublisher 发布的 "asset://..."
		"size_world": Vector2(64.0, 64.0),
		"create_preset": false,
	}
]
var lib_res: Dictionary = lib_writer.register_entries("my_mod", entries, host, session, true)
if not bool(lib_res.get("ok", false)):
	session.add_warning("素材库写入中止：" + str(lib_res.get("reason", "unknown")))
```

### 3.2 `entries[i]` 条目字段表与公开方法速查表

#### `entries[i]` 消费字段表（11 键）

| `entries[i]` 条目字典字段 | 类型 | 是否必填 / 默认值 | 字段含义与取值说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | 推荐填写（缺省按数组下标生成） | 该生物在当前 `namespace_id` 内的唯一业务 ID（如 `"goblin_archer"`）。 |
| `name` | `String` | 必填（缺省回退 `"Unnamed Unit"`） | 素材库中显示的生物名称（最长 256 字符净化）。 |
| `folder_name` | `String` | 可选，默认 `""`（放根目录） | 素材库分类文件夹路径，支持用 `/` 分隔多级目录（如 `"地下墓穴/不死生物"`）。 |
| `sprite_ref` | `String` | 可选，默认 `""` | 已发布的合法 `"asset://<64位sha256>.(png|jpg|jpeg|webp|bmp)"` 贴图引用。 |
| `size_world` | `Vector2` | 可选，默认 `Vector2(64.0, 64.0)` | 拖出到桌面时的默认世界宽高（最小钳位 `Vector2(4.0, 4.0)`）。 |
| `create_preset` | `bool` | 可选，默认 `true` | `true` 保存为带权限与可选视野组件的预设（`"preset"`）；`false` 保存为基础单位记录（`"unit"`）。 |
| `footprint_radius` | `float` | 可选，默认 `32.0` | 仅 `create_preset = true` 时生效：碰撞占地半径（钳位 `[0.5, 4096.0]`）。 |
| `scale` | `Vector2` | 可选，默认 `Vector2.ONE` | 仅 `create_preset = true` 时生效：贴图初始缩放比例（`0` 分量回退 `1.0`）。 |
| `all_players_can_operate` | `bool` | 可选，默认 `false` | 仅 `create_preset = true` 时生效：拖出后是否默认允许所有玩家操控。 |
| `vision_radius` | `float` | 可选，默认 `0.0` | 仅 `create_preset = true` 时生效：大于 `0.0` 时在预设中附带对应世界单位半径的视野组件。 |
| `vision_angle` | `float` | 可选，默认 `360.0` | 仅 `create_preset = true` 且 `vision_radius > 0` 时生效：视野扇形角度（钳位 `[0.0, 360.0]`）。 |

#### 公开方法速查表

| 方法签名 | 参数与用途说明 | 返回值说明 |
| :--- | :--- | :--- |
| `register_entries(namespace_id: String, entries: Array, host: RefCounted, session: RefCounted = null, enabled: bool = true) -> Dictionary` | 批量按 `/` 建目录并幂等写入素材库条目；在 `enabled == false` 或离线测试环境下安全跳过（`skipped = true`）。 | `{"ok": bool, "count": int, "skipped": bool, "reason": String}` |
| `can_write_library(host: RefCounted) -> bool` | 预检当前运行环境是否处于真实客户端会话目录且具备全局素材库写入能力。 | `bool` |
| `rollback_last_registration() -> void` | 若在 `register_entries` 成功后、`prepare_import` 结束前出错，链式回滚上次写入的目录与记录。 | `void` |
| `set_shared_asset_store(store: Variant, allow_mock: bool = false) -> void` | 单元测试注入模拟存储接口专用，常规插件无需调用。 | `void` |

## 4. `SnappyCodec` 二进制解压子模块（`modules/snappy.gd`）

> **模块速览**：`sdk.create_snappy_codec()` | **分类**：独立扩展 I/O 模块（无需 `set_enabled_modules`）
> **用途**：纯 GDScript 实现的标准 Snappy 块格式解压器，常用于解析外部 VTT 的 LevelDB `.ldb` / `.sst` 数据块。
> **前提与约束**：内置 `DEFAULT_MAX_OUTPUT_BYTES = 67108864`（`64 MiB`）输出上限，防止畸形变长整数导致内存溢出。

### 4.1 实例化与最小调用示例

```gdscript
var snappy: RefCounted = sdk.create_snappy_codec()
var len_res: Dictionary = snappy.get_uncompressed_length(compressed_bytes, 67108864)
if not bool(len_res.get("ok", false)):
	session.add_warning("无效 Snappy 头：" + str(len_res.get("reason", "unknown")))
else:
	var dec_res: Dictionary = snappy.decompress(compressed_bytes, 67108864)
	if not bool(dec_res.get("ok", false)):
		session.add_warning("Snappy 解压失败：" + str(dec_res.get("reason", "unknown")))
	else:
		var raw_data: PackedByteArray = dec_res["data"]
		session.report_progress("解压完成，字节数：%d" % raw_data.size())
```

### 4.2 常量与公开方法速查表

* **业务配额常量**：`DEFAULT_MAX_OUTPUT_BYTES: int = 67108864`（`64 MiB`）。

| 方法签名 | 参数与用途说明 | 返回值（`Dictionary`）说明 |
| :--- | :--- | :--- |
| `get_uncompressed_length(src: PackedByteArray, max_output_bytes: int = DEFAULT_MAX_OUTPUT_BYTES) -> Dictionary` | 仅读取 Snappy 块头部的 `varint32` 长度字段，快速预检解压后预期字节数而不执行解压。 | 成功：`{"ok": true, "length": int}`；失败：`{"ok": false, "reason": String}` |
| `decompress(src: PackedByteArray, max_output_bytes: int = DEFAULT_MAX_OUTPUT_BYTES) -> Dictionary` | 将 Snappy 压缩块完整解压为原始二进制字节数组，内置重叠区间 RLE 拷贝与越界保护。 | 成功：`{"ok": true, "data": PackedByteArray}`；失败：`{"ok": false, "reason": String}`（如 `"snappy_empty_input"`、`"snappy_uncompressed_length_exceeds_limit"`、`"snappy_truncated_*"` 等） |

---
上一页: [WorldBuilder 核心构建器](API-WorldBuilder) | 下一页: [地图与视觉插件 SDK](API-Map-and-Visual-Plugins)
