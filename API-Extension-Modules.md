# 扩展子模块 API：`PackageSource`、`AssetPublisher`、`EntityLibraryWriter` 与 `SnappyCodec`

> 本页收录随 `fu_sdk` 一并自动内嵌打包（`lib/fu_sdk/modules/`）的 4 个可复用 I/O 与资产子模块。所有子模块均通过 `sdk.create_*()` 工厂方法按需实例化，无需额外声明依赖。
>
> **自包含隔离规范**：`modules/*.gd` 为严格自包含实现，不依赖 `utils/*.gd` 或其他兄弟 `modules/*.gd` 脚本；若你在执行全局角色素材库批量注册时需要自动结合 `ModuleRegistry` 检查 `"simple_fog"` 视野预设可用性并按 `"preserve"` / `"skip"` 策略自动处理，推荐直接调用 [WorldBuilder 与五大核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) 中的 `builder.entity_library()`（`feature_entity_library.gd`）。

## 1. `PackageSource` 压缩包与目录读取子模块（`modules/package_source.gd`）

通过 `var pkg = sdk.create_package_source()` 创建。当你的插件需要支持导入 **`.zip` 战役压缩包**，或者同时支持**直接选择已解压目录里的清单 `.json` 文件**时，使用该模块可用一套完全相同的相对路径 API 读取文本、二进制图片与目录列表，并自动过滤 macOS `__MACOSX`/`.DS_Store` 垃圾文件、剥离 UTF-8 BOM 以及处理 Windows/Linux 大小写不敏感路径匹配。使用完毕后请调用 `pkg.close()` 释放文件句柄。

### 1.1 打开、枚举与读取方法

#### `open_package(path: String, manifest_filename: String = "world.json", required_keys: Array = []) -> Dictionary`

* **用途**：打开一个 `.zip` 归档（支持清单文件位于根目录或单层顶层文件夹内）或打开指向 `manifest_filename` 的本地目录文件，自动解析清单 JSON 并建立大小写不敏感的文件索引表。
* **参数**：
  * `path` (`String`，必填)：宿主传入的源文件路径（以 `.zip` 结尾或文件名匹配 `manifest_filename`）。
  * `manifest_filename` (`String`，可选，默认 `"world.json"`)：包内核心清单 JSON 文件名（不可含路径分隔符，如 `"manifest.json"` 或 `"module.json"`）。
  * `required_keys` (`Array`，可选，默认 `[]`)：要求清单 JSON 顶层对象必须包含的字段名字符串数组（缺失任一字段会直接返回失败）。
* **返回值**：`Dictionary`。失败时返回 `{"ok": false, "reason": "<错误原因>"}`；成功时返回包含以下 10 个字段的字典：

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

#### `open_world(path: String) -> Dictionary`

* **用途**：针对外部 Foundry VTT 世界包的专用快捷打开方法（等价于 `open_package(path, "world.json")` 并额外校验清单包含 `id`/`name` 及 `system`/`coreVersion`/`version`/`title` 特征键）。
* **参数**：`path` (`String`，必填)。
* **返回值**：`Dictionary`（结构与 `open_package` 完全相同）。

#### `read_text(rel_path: String) -> Dictionary`

* **用途**：按包内相对路径读取 UTF-8 文本文件（内部自动剥离 UTF-8 BOM 并校验合法 UTF-8 字节序列）。
* **参数**：`rel_path` (`String`，必填) — 包内相对路径（如 `"data/scenes.json"`，自动忽略正反斜杠差异与大小写差异）。
* **返回值**：`Dictionary`。成功时返回 `{"ok": true, "text": "<文件内容字符串>", "reason": ""}`；失败时返回 `{"ok": false, "text": "", "reason": "<错误原因>"}`。

#### `read_bytes(rel_path: String) -> Dictionary`

* **用途**：按包内相对路径读取原始二进制字节数组（适用于读取图片、二进制数据库块等，ZIP 模式下自动执行 DEFLATE 解压与 CRC32 完整性校验）。
* **参数**：`rel_path` (`String`，必填)。
* **返回值**：`Dictionary`。成功时返回 `{"ok": true, "data": <PackedByteArray>, "reason": ""}`；失败时返回 `{"ok": false, "data": PackedByteArray(), "reason": "<错误原因>"}`。

#### `normalize_rel_path(raw_ref: String, strip_prefixes: Array = []) -> Dictionary`

* **用途**：对外部数据中杂乱的资源引用字符串（可能含 URL 百分号编码如 `tokens/Goblin%20Scout.png`、查询参数 `?v=1`、反斜杠 `\`、待剥离的世界目录前缀，或直接是 `https://` 网络链接）进行分类、解码、防路径穿越安全检查与包内存在性探测。其返回字典可直接传给 `AssetPublisher` 处理。
* **参数**：
  * `raw_ref` (`String`，必填)：源数据中的原始路径或 URL 字符串。
  * `strip_prefixes` (`Array`，可选，默认 `[]`)：尝试自动剥离的前缀目录列表（例如 `["worlds/my-world"]`）。
* **返回值**：`Dictionary`，包含以下 7 个字段：

| 返回字典字段 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 引用语法是否合法（空路径或含 `..` / `user://` 等不安全协议时为 `false`）。 |
| `kind` | `String` | 引用类别：`"local"`（包内相对路径）、`"remote"`（`http/https` 网络地址）、`"empty"`（空引用）或 `"unsafe"`（不安全路径）。 |
| `rel_path` | `String` | 当 `kind == "local"` 时，返回规范化并匹配包内真实大小写后的相对路径。 |
| `url` | `String` | 当 `kind == "remote"` 时，返回原始 URL 字符串。 |
| `exists` | `bool` | 当 `kind == "local"` 时表示包内是否确实存在该文件；`kind == "remote"` 时固定为 `true`。 |
| `unsafe` | `bool` | 是否因包含 `..`、盘符冒号或非法协议（`user://`/`file://`/`data:`）被安全拦截。 |
| `ext` | `String` | 不含点号的小写文件扩展名（如 `"png"`、`"webp"`）。 |

### 1.2 辅助查询、编码工具与关闭方法

| 方法签名 | 参数说明 | 返回值与用途说明 |
| :--- | :--- | :--- |
| `has_file(rel_path: String) -> bool` | `rel_path` (`String`)：包内相对路径。 | `bool`。检查包内是否存在该文件（大小写不敏感）。 |
| `list_files(prefix: String = "") -> Array[String]` | `prefix` (`String`，默认 `""`)：可选子目录前缀（如 `"tokens"`）。 | `Array[String]`。返回排序后的包内所有文件相对路径列表。 |
| `list_subdirs(prefix: String = "") -> Array[String]` | `prefix` (`String`，默认 `""`)：父目录前缀。 | `Array[String]`。返回指定目录下的直接一级子目录列表。 |
| `percent_decode(raw: String) -> String` | `raw` (`String`)：含 `%XX` 的字符串。 | `String`。对 URL 百分号编码字符串执行 UTF-8 解码。 |
| `get_manifest() -> Dictionary` | 无参数。 | `Dictionary`。返回已打开包的清单字典。 |
| `get_source_kind() -> String` | 无参数。 | `String`。返回 `"zip"`、`"dir"` 或 `""`（未打开）。 |
| `get_root_name() -> String` | 无参数。 | `String`。返回包根目录名。 |
| `get_root_prefix() -> String` | 无参数。 | `String`。返回 ZIP 内部顶层前缀目录。 |
| `get_decoded_bytes_total() -> int` | 无参数。 | `int`。返回包内全部文件的未压缩总字节数。 |
| `get_warnings() -> Array[String]` | 无参数。 | `Array[String]`。返回打开包时收集的警告列表副本。 |
| `get_last_read_error() -> String` | 无参数。 | `String`。返回最近一次 `read_bytes`/`read_text` 失败的错误码。 |
| `close() -> void` | 无参数。 | `void`。关闭底层 ZIP 文件句柄并清空内存索引。 |
| `static is_valid_utf8(bytes: PackedByteArray) -> bool` | `bytes` (`PackedByteArray`)：原始字节数组。 | `bool`。静态校验字节流是否为合法 UTF-8 编码。 |
| `static strip_utf8_bom(bytes: PackedByteArray) -> PackedByteArray` | `bytes` (`PackedByteArray`)：原始字节数组。 | `PackedByteArray`。若前 3 字节为 `EF BB BF` 则剥离后返回，否则原样返回。 |

## 2. `AssetPublisher` 本地图片校验、转码与发布子模块（`modules/asset_publisher.gd`）

通过 `var publisher = sdk.create_asset_publisher()` 创建。用于处理**打包在源压缩包或本地目录中的图片文件**（而网络 URL 图片使用 `session.archive_remote_image`）。它会在解码前先检验 PNG / JPG / WebP / BMP / SVG 二进制文件头（拦截损坏流、XML 炸弹与不受支持的 `.gif`），自动将 `.bmp` 与 `.svg` 无损转码为 `.png`（因为客户端 `asset://` 协议仅接收位图格式且不支持 `asset://*.svg`），最后写入客户端全局去重资源库并返回 `asset://<64位sha256>.<ext>` 引用。自带 SHA-256 级内存缓存与失败回滚机制。

#### `publish_from_source(rel_path: String, source: RefCounted, host: RefCounted, session: RefCounted = null) -> Dictionary`

* **用途**：最常用的本地图片发布入口。直接从已打开的 `PackageSource` 实例中读取 `rel_path` 图片，完成校验、必要的 PNG 转码与共享资源库发布。
* **参数**：
  * `rel_path` (`String`，必填)：图片在 `source` 包内的相对路径（如 `"maps/castle_1f.webp"`）。
  * `source` (`RefCounted`，必填)：已打开的 `PackageSource` 实例（或任何实现了 `read_bytes(rel_path)` 的读取器）。
  * `host` (`RefCounted`，必填)：入口函数传入的 `host` 对象。
  * `session` (`RefCounted`，可选，默认 `null`)：当前 `ImportSession` 实例（传入后会联动执行 `validate_sprite_path` 白名单复核）。
* **返回值**：`Dictionary`，包含以下字段（成功时取 `res["sprite_path"]` 传给 `WorldBuilder` 即可）：

| 返回字典字段 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 发布是否成功。 |
| `sprite_path` | `String` | 成功时返回 `"asset://<64位sha256>.<ext>"`；失败时为 `""`。 |
| `sha256` | `String` | 最终落盘图片字节流的 64 位小写 SHA-256 哈希（失败为 `""`）。 |
| `ext` | `String` | 最终输出的图片扩展名（`png` / `jpg` / `jpeg` / `webp`；原图为 `bmp` 或 `svg` 时此处变为 `"png"`）。 |
| `width` / `height` | `int` | 图片像素宽度与像素高度（失败时为 `0`）。 |
| `converted` | `bool` | 是否经历了 `bmp/svg -> png` 自动转码。 |
| `status` | `String` | 成功时为 `"local_published"`。 |
| `unsupported` | `bool` | 失败时指示是否因为不受支持的图片格式（如 `.gif`）导致。 |
| `reason` | `String` | 成功时为 `""`；失败时记录具体错误原因。 |

#### `publish_bytes(raw_bytes: PackedByteArray, ext_hint: String, host: RefCounted, session: RefCounted = null, cache_key: String = "") -> Dictionary`

* **用途**：当你直接从内存字节流（例如 Base64 解码出的内嵌图片字节，如 `.uvtt` 地图文件）发布图片时调用。
* **参数**：
  * `raw_bytes` (`PackedByteArray`，必填)：图片原始二进制字节数组。
  * `ext_hint` (`String`，必填)：原始扩展名提示（如 `"png"`、`"webp"`、`"jpeg"`，可传 `""` 由魔数自动识别）。
  * `host` (`RefCounted`，必填)、`session` (`RefCounted`，可选，默认 `null`)：宿主对象与导入会话。
  * `cache_key` (`String`，可选，默认 `""`)：可选的业务缓存键，下次传入同一 `cache_key` 直接命中缓存返回。
* **返回值**：`Dictionary`（字段结构与 `publish_from_source` 完全相同）。

#### `validate_and_prepare_image_bytes(raw_bytes: PackedByteArray, ext_hint: String = "") -> Dictionary`

* **用途**：仅在内存中校验图片头部合法性、读取宽高并将 `bmp`/`svg` 转码为 `png` 字节流，不写入磁盘。
* **参数**：`raw_bytes` (`PackedByteArray`，必填)、`ext_hint` (`String`，默认 `""`)。
* **返回值**：`Dictionary`，包含 `ok` (`bool`)、`bytes` (`PackedByteArray`)、`ext` (`String`)、`width` (`int`)、`height` (`int`)、`converted` (`bool`)、`unsupported` (`bool`)、`reason` (`String`)。

#### `resolve_sprite_ref(ref_str: String, ref_info: Dictionary, source: RefCounted, host: RefCounted, session: RefCounted, options: Dictionary = {}) -> Dictionary`

* **用途**：统一路由“本地包内图片”与“远端网络 URL 图片”的高阶分发方法。根据 `ref_info["kind"]` 自动决定是调用 `publish_from_source` 还是 `session.archive_remote_image`，并按配置优雅处理缺失图片降级。
* **参数**：
  * `ref_str` (`String`，必填)：原始引用字符串。
  * `ref_info` (`Dictionary`，必填)：描述该引用的元数据字典，包含 `kind`（`"local"` / `"remote"` / `"system"` / `"empty"` / `"unsafe"`）、`resolved_path_or_url`（或 `rel_path` / `url`）、`exists` (`bool`)、`ext` (`String`)。
  * `source` (`RefCounted`)、`host` (`RefCounted`)、`session` (`RefCounted`)：包读取器、宿主对象与导入会话。
  * `options` (`Dictionary`，可选，默认 `{}`)：行为控制开关，支持 `"skip_missing_assets"` (`bool`，默认 `true`)、`"download_remote_assets"` (`bool`，默认 `true`)、`"proxy"` (`String`，默认 `""`)。
* **返回值**：`Dictionary`，包含 `ok` (`bool`)、`sprite_path` (`String`)、`status` (`"local_published"` / `"remote_archived"` / `"skipped"` / `"unsupported"`)、`reason` (`String`)。

#### `prevalidate_local_refs(logical_refs: Array, assets_map: Dictionary, source: RefCounted, session: RefCounted) -> void`

* **用途**：性能优化方法。在多核 CPU 环境下利用后台线程池并发预校验并转码一批本地图片，将结果预热进内存缓存，使后续主流程调用 `publish_from_source` / `publish_bytes` 时零耗时直接命中（支持中途响应 `session.is_cancelled()` 立即停止并发任务）。
* **参数**：`logical_refs` (`Array`)、`assets_map` (`Dictionary`)、`source` (`RefCounted`)、`session` (`RefCounted`)。
* **返回值**：无（`void`）。

#### 回滚与状态查询方法

| 方法签名 | 参数说明 | 返回值与用途说明 |
| :--- | :--- | :--- |
| `rollback_published_files() -> int` | 无参数。 | `int`。当导入中途被用户取消或因异常中止时调用，删除本次新写入客户端共享资源库的物理文件并清空缓存，返回实际清理的文件数量。 |
| `cleanup_published() -> void` | 无参数。 | `void`。`rollback_published_files()` 的无返回值别名。 |
| `get_published_files() -> Array[String]` | 无参数。 | `Array[String]`。返回本次会话新落盘的物理文件路径列表副本。 |
| `get_published_count() -> int` | 无参数。 | `int`。返回本次会话新落盘的物理文件数量。 |
| `set_shared_asset_store(store: Variant, allow_mock: bool = false) -> void` | `store` (`Variant`)、`allow_mock` (`bool`)。 | `void`。单元测试注入模拟 `SharedAssetStore` 专用，生产环境无需调用。 |

## 3. `EntityLibraryWriter` 全局角色素材库写入子模块（`modules/entity_library_writer.gd`）

通过 `var lib_writer = sdk.create_entity_library_writer()` 创建（若希望自动结合 `ModuleRegistry` 对 `"simple_fog"` 等预设组件执行 `preset_component_unavailable` 门控与 `"skip"` 剥离降级，请改用 `builder.entity_library()`，详见 [WorldBuilder 与五大核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder)）。用于将导入包内的怪物、NPC 或英雄棋子模板幂等写入客户端跨战役共享的**全局角色素材库（`entity-library/`）**，支持自动按斜杠路径创建多级目录树（如 `"怪物/亡灵/骷髅"`），并在取消或失败时支持一键原子回滚。

#### `register_entries(namespace_id: String, entries: Array, host: RefCounted, session: RefCounted = null, enabled: bool = true) -> Dictionary`

* **用途**：批量创建素材库目录并将角色/生物条目写入全局角色素材库。在无头测试环境（`MockHostBridge`）或 `enabled == false` 时会自动安全跳过而不会报错。
* **参数**：
  * `namespace_id` (`String`，必填)：用于隔离条目与目录 ID 命名空间的前缀字符串（推荐传入插件 `id` 或源世界 `id`，相同命名空间与相同条目 `id` 重复导入时会幂等更新而不会产生重复项）。
  * `entries` (`Array`，必填)：待注册的生物条目字典数组。数组中每个元素为一个 `Dictionary`，支持以下全部 11 个字段：

| `entries[i]` 条目字典字段 | 类型 | 是否必填 / 默认值 | 字段含义与取值说明 |
| :--- | :--- | :--- | :--- |
| `id` | `String` | 推荐填写（缺省按数组下标生成） | 该生物在当前命名空间内的唯一业务 ID（如 `"goblin_archer"`）。 |
| `name` | `String` | 必填（缺省回退 `"Unnamed Unit"`） | 素材库中显示的生物名称（最长 96 字符）。 |
| `folder_name` | `String` | 可选，默认 `""`（放根目录） | 素材库分类文件夹路径，支持用 `/` 分隔多级目录（如 `"地下墓穴/不死生物"`），模块会自动逐级创建无环目录树。 |
| `sprite_ref` | `String` | 可选，默认 `""` | 已归档或已发布的合法 `"asset://<64位sha256>.<ext>"` 贴图引用。 |
| `size_world` | `Vector2` | 可选，默认 `Vector2(64.0, 64.0)` | 拖出到桌面时的默认世界宽高（`64x64` 即标准 1x1 方格大小）。 |
| `create_preset` | `bool` | 可选，默认 `true` | `true` 时保存为带权限与可选视野组件的完整预设（`kind = "preset"`）；`false` 时保存为最精简的基础单位记录（`kind = "unit"`，兼容未开启可选视野模块的纯净房间）。 |
| `footprint_radius` | `float` | 可选，默认 `32.0` | 仅 `create_preset = true` 时生效：碰撞占地半径（世界单位，范围 `[0.5, 4096.0]`）。 |
| `scale` | `Vector2` | 可选，默认 `Vector2.ONE` | 仅 `create_preset = true` 时生效：贴图初始缩放比例。 |
| `all_players_can_operate` | `bool` | 可选，默认 `false` | 仅 `create_preset = true` 时生效：拖出后是否默认允许所有玩家操控。 |
| `vision_radius` | `float` | 可选，默认 `0.0` | 仅 `create_preset = true` 时生效：大于 `0.0` 时自动在预设中附带对应世界单位半径的 `comp_simple_vision` 视野组件。 |
| `vision_angle` | `float` | 可选，默认 `360.0` | 仅 `create_preset = true` 且 `vision_radius > 0` 时生效：视野扇形角度（`0.0 ~ 360.0`）。 |

* **其余参数**：
  * `host` (`RefCounted`，必填)：入口函数传入的 `host` 对象。
  * `session` (`RefCounted`，可选，默认 `null`)：当前 `ImportSession` 实例（用于检查取消状态与记录非致命警告）。
  * `enabled` (`bool`，可选，默认 `true`)：总开关，可直接传入 `session.get_bool_option("register_entity_library", true)`。
* **返回值**：`Dictionary`，固定包含以下 4 个字段：
  * `ok` (`bool`)：未因用户取消而中断时为 `true`（即使门控不满足跳过，也返回 `ok: true, skipped: true`，不阻塞主世界导入）。
  * `count` (`int`)：本次成功注册或幂等确认的生物条目数量。
  * `skipped` (`bool`)：是否因开关关闭、空数组或处于离线模拟环境而跳过写入。
  * `reason` (`String`)：跳过或取消的原因码（正常完成时为 `""`）。

#### 辅助检测与回滚方法

| 方法签名 | 参数说明 | 返回值与用途说明 |
| :--- | :--- | :--- |
| `can_write_library(host: RefCounted) -> bool` | `host` (`RefCounted`)：宿主对象。 | `bool`。预检当前运行环境是否处于真实客户端会话目录且具备全局素材库写入能力。 |
| `rollback_last_registration() -> void` | 无参数。 | `void`。若在 `register_entries` 成功后、`prepare_import` 结束前发生致命错误，调用此方法可将刚才写入的目录与生物记录链式回滚恢复原状。 |
| `set_shared_asset_store(store: Variant, allow_mock: bool = false) -> void` | `store` (`Variant`)、`allow_mock` (`bool`)。 | `void`。单元测试注入模拟存储接口专用，常规插件无需调用。 |

## 4. `SnappyCodec` 二进制解压子模块（`modules/snappy.gd`）

通过 `var snappy = sdk.create_snappy_codec()` 创建，提供纯脚本实现的标准 Snappy 块格式解压器（常用于直接解析外部 VTT 的 LevelDB `.ldb` / `.sst` 表数据块）。包含常量 `DEFAULT_MAX_OUTPUT_BYTES: int = 67108864`（默认单块最大解压输出上限 `64 MiB`，防止畸形数据撑爆内存）。

| 方法签名 | 参数类型与用途说明 | 返回值 (`Dictionary`) 字段说明 |
| :--- | :--- | :--- |
| `get_uncompressed_length(src: PackedByteArray, max_output_bytes: int = 67108864) -> Dictionary` | 仅读取 Snappy 块头部的 `varint32` 长度字段，快速获取解压后的预期字节大小而不执行实际解压。`src`：压缩字节流；`max_output_bytes`：最大允许输出字节数。 | 成功：`{"ok": true, "length": <int>}`；失败：`{"ok": false, "reason": "<错误码>"}`。 |
| `decompress(src: PackedByteArray, max_output_bytes: int = 67108864) -> Dictionary` | 将 Snappy 压缩块完整解压为原始二进制字节数组，内置重叠区间逐字节 RLE 拷贝与越界保护。 | 成功：`{"ok": true, "data": <PackedByteArray>}`；失败：`{"ok": false, "reason": "<错误码>"}`（如 `"snappy_empty_input"`、`"snappy_uncompressed_length_exceeds_limit"`、`"snappy_truncated_*"` 等）。 |

> **上一页**：[玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins) · **下一页**：[CLI 工具全解、玩家安装与排错指南](https://github.com/Penguin134/fuvtt-forge/wiki/CLI-and-Troubleshooting)
