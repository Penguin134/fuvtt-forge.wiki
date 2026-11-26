# SDK 入口与导入会话：`FuSdk` 与 `ImportSession`

> 本页收录 `fu_sdk/v1.gd`（`v1.3.0`）SDK 入口对象 `FuSdk` 的全部子模块创建与类型强转方法，以及导入会话上下文 `ImportSession` 的全部公开接口。底层的 `fu_sdk/utils/` 静态工具层已迁移至 [进阶附录：SDK 内部架构与 utils 安全克隆原语](Advanced-SDK-Internals-and-Utils)。

## 1. `FuSdk` SDK 入口类（`fu_sdk/v1.gd`）

通过动态加载 `v1.gd` 并调用 `.new()` 获得的 SDK 入口与工具实例。包含公开常量：

* `SDK_VERSION: String = "1.3.0"`

### 1.1 核心上下文、日志治理与子模块创建方法

#### `_init(custom_adapter_script: Script = null) -> void`

* **用途**：SDK 入口构造函数（通过 `sdk_script.new()` 自动触发）。自动加载默认适配器、日志总线 `logging/log_bus.gd`、模块治理注册表 `plugins/module_registry.gd` 与素材库写入器 `modules/entity_library_writer.gd`，并为 `ImportSession` 和 `WorldBuilder` 预注入默认脚本句柄。
* **参数**：
  * `custom_adapter_script` (`Script`，可选，默认 `null`)：自定义宿主适配器脚本对象；仅在单元测试注入模拟适配器时传入，常规插件开发保持默认 `null` 即可。
* **返回值**：无（`void`）。

#### `create_session(host: RefCounted, options: Dictionary = {}) -> ImportSession`

* **用途**：创建单次导入操作的会话上下文实例，封装宿主桥接回调、插件配置项深拷贝（`16 MiB` 上限）及默认 `LogBus` 日志总线。
* **参数**：
  * `host` (`RefCounted`，必填)：入口函数 `inspect_import` 或 `prepare_import` 第三个参数传入的宿主桥接对象。
  * `options` (`Dictionary`，可选，默认 `{}`)：入口函数第二个参数传入的用户当前插件设置字典。
* **返回值**：`ImportSession` 实例。

#### `create_world_builder(session: ImportSession = null, source_units_per_cell: float = 150.0) -> WorldBuilder`

* **用途**：创建世界构建器实例。若传入非空 `session`，内部自动调用 `builder.setup(session, source_units_per_cell)` 完成空白世界初始化，并共享 `session.get_logger()`。
* **参数**：
  * `session` (`ImportSession`，可选，默认 `null`)：由 `create_session` 创建的导入会话实例。若此处传 `null`，后续写入实体前必须手动调用 `builder.setup(...)`。
  * `source_units_per_cell` (`float`，可选，默认 `150.0`)：源文件中每 1 个标准跑团网格对应的源坐标单位长度（例如源地图每格 100 像素则传 `100.0`）。必须为大于 `0` 的有限浮点数；SDK 据此自动计算 `64.0 / source_units_per_cell` 的世界坐标缩放比。
* **返回值**：`WorldBuilder` 实例（可通过 `builder.is_ready()` 检查初始化是否成功）。

#### `create_logger(options: Dictionary = {}) -> RefCounted`

* **用途**：实例化独立的 `LogBus` 结构化日志总线（`logging/log_bus.gd`）。若只需要在单次导入中使用日志，推荐直接调用 `session.get_logger()` 或 `builder.get_logger()`。
* **参数**：
  * `options` (`Dictionary`，可选，默认 `{}`)：当字典非空时自动应用以下配置键：
    * `max_entries` (`int`，默认 `512`)：环形缓冲区最大日志条目数。
    * `min_level` (`int`，默认 `LEVEL_DEBUG = 10`)：最低记录级别（`10` / `20` / `30` / `40`）。
    * `emit_to_engine` (`bool`，默认 `true`)：是否将 `ERROR` 同步输出至引擎 `push_error()`。
    * `host` (`RefCounted`，可选)：若传入则自动挂载为宿主机桥接对象。
    * `forward_reports` (`bool`，默认 `false`)：是否将 `DEBUG`/`INFO` 转发至宿主 `report()`。
* **返回值**：`LogBus` 实例（`RefCounted`）；加载失败返回 `null`。详见 [结构化日志与模块治理](API-Logging-and-Module-Registry)。

#### `create_module_registry(log_bus: RefCounted = null, session: ImportSession = null) -> RefCounted`

* **用途**：实例化独立的 `ModuleRegistry` 模块治理注册表（`plugins/module_registry.gd`）。当未显式传入 `log_bus` 但传入了 `session` 时，自动回退使用 `session.get_logger()`。
* **参数**：
  * `log_bus` (`RefCounted`，可选，默认 `null`)：日志总线实例。
  * `session` (`ImportSession`，可选，默认 `null`)：导入会话实例。
* **返回值**：`ModuleRegistry` 实例（`RefCounted`）；加载失败返回 `null`。详见 [结构化日志与模块治理](API-Logging-and-Module-Registry)。

#### `create_plugin_sdk(module_id: String, world_builder: WorldBuilder = null) -> RefCounted`

* **用途**：按规范模块 ID 或别名实例化对应的功能分插件 SDK（`plugins/<canonical>.gd`）。若传入非空 `world_builder`，会直接委托给 `world_builder.get_plugin_sdk(module_id)`（推荐用法，会自动绑定构建器、注册表与日志总线并缓存实例）；若 `world_builder == null`，则仅创建无构建器绑定的独立 SDK 实例用于纯状态校验/构造（若请求 `"feature_entity_library"` 还会自动注入 `EntityLibraryWriter`）。
* **参数**：
  * `module_id` (`String`，必填)：模块 ID 或别名（如 `"simple_fog"`、`"mode_bar"`、`"checklist"`）。空串、路径穿越字符串（含 `..` / `/` / `\`）、`"module_registry"` 或不在目录中的未知 ID 会被安全拦截。
  * `world_builder` (`WorldBuilder`，可选，默认 `null`)：关联的 `WorldBuilder` 实例。
* **返回值**：分插件 SDK 实例（`RefCounted`）；无效 ID 或加载失败返回 `null`。

#### `create_package_source() -> RefCounted`

* **用途**：实例化 `modules/package_source.gd` 子模块，以一致的接口读取 `.zip` 压缩包或本地解压目录。
* **参数**：无。
* **返回值**：`PackageSource` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](API-Extension-Modules)。

#### `create_asset_publisher() -> RefCounted`

* **用途**：实例化 `modules/asset_publisher.gd` 子模块，校验图片二进制头、将 BMP/SVG 转码为 PNG 并发布为 `asset://` 引用。
* **参数**：无。
* **返回值**：`AssetPublisher` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](API-Extension-Modules)。

#### `create_entity_library_writer() -> RefCounted`

* **用途**：实例化 `modules/entity_library_writer.gd` 子模块，将生物/NPC 预设注册到全局角色素材库（`entity-library/`）。
* **参数**：无。
* **返回值**：`EntityLibraryWriter` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](API-Extension-Modules)。

#### `create_snappy_codec() -> RefCounted`

* **用途**：实例化 `modules/snappy.gd` 子模块，提供纯脚本实现的 Snappy 块解压缩器。
* **参数**：无。
* **返回值**：`SnappyCodec` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](API-Extension-Modules)。

#### `create_adapter() -> RefCounted`

* **用途**：创建底层 `adapters/host_v1_adapter.gd` 实例。仅供 SDK 内部或高阶适配器扩展测试使用，常规插件无需调用。
* **参数**：无。
* **返回值**：底层适配器实例（`RefCounted`）或 `null`。

### 1.2 类型安全转换工具方法

解析外部 JSON 时，字段值可能出现 `null`、类型错位（如字符串 `"true"` 或 `"-42"`）或非有限浮点数（`NaN` / `Inf`）。以下 4 个方法（未注入自定义适配器时直接委托 `utils/value_utils.gd`）用于在进入业务逻辑前将数据清洗为确定的目标类型：

| 方法签名 | 参数说明 | 转换规则与返回值 (`bool` / `String` / `int` / `float`) |
| :--- | :--- | :--- |
| `coerce_bool(value: Variant, fallback: bool = false) -> bool` | `value` (`Variant`)：待转换值；`fallback` (`bool`，默认 `false`)：回退值。 | 原生 `bool` 原样返回；非零 `int` 或非零有限 `float` 返回 `true`（`0` / `0.0` 返回 `false`）；`String` / `StringName` 剥离头部 BOM 与首尾空白并转小写后，`"true"` / `"1"` / `"yes"` / `"on"` 返回 `true`，`"false"` / `"0"` / `"no"` / `"off"` 返回 `false`；其余情况（含 `null`、`NaN`、`Inf`）返回 `fallback`。 |
| `coerce_string(value: Variant, fallback: String = "") -> String` | `value` (`Variant`)：待转换值；`fallback` (`String`，默认 `""`)：回退值。 | **严格检查 `typeof(value) == TYPE_STRING`**，命中时原样返回该 `String`（**不自动剥离 UTF-8 BOM**）；若为 `null`、数字、容器或 `StringName`，一律返回 `fallback`，不会把 `null` 拼成 `"Null"`。若需剥离 BOM 或前后空白，请显式调用 `ValidationUtils.strip_leading_bom()` 或 `strip_bom_and_edges()`。 |
| `coerce_int(value: Variant, fallback: int = 0) -> int` | `value` (`Variant`)：待转换值；`fallback` (`int`，默认 `0`)：回退值。 | 原生 `int` 直接返回；有限 `float` 若在 64 位有符号整数范围内截断为 `int`；字符串剥离首尾空白后支持精确十进制 64 位整数（超界溢出返回 `fallback`）以及无超界的浮点样式整数字符串；其余返回 `fallback`。 |
| `coerce_float(value: Variant, fallback: float = 0.0) -> float` | `value` (`Variant`)：待转换值；`fallback` (`float`，默认 `0.0`)：回退值。 | 原生 `int` 或有限 `float` 转为 `float` 返回；合法数值字符串解析后若有限（非 `NaN`/`Inf`）则返回对应 `float`；其余情况返回 `fallback`。 |

## 2. `ImportSession` 会话上下文类

通过 `sdk.create_session(host, options)` 创建，负责读取插件配置、绑定结构化日志总线 `LogBus`、与客户端宿主通信（取消检测、进度汇报、警告记录、网络图片下载）以及构造符合宿主强校验要求的入口返回字典。

### 2.1 配置项读取与批量清洗方法

| 方法签名 | 参数说明 | 返回值与用途说明 |
| :--- | :--- | :--- |
| `get_bool_option(key: String, fallback: bool = false) -> bool` | `key` (`String`)：`plugin.json` 中 `settings[i].id`；`fallback` (`bool`)：默认值。 | 返回 `bool`。内部调用 `coerce_bool` 安全读取用户开关配置。 |
| `get_string_option(key: String, fallback: String = "") -> String` | `key` (`String`)：配置项键名；`fallback` (`String`)：默认值。 | 返回 `String`。内部严格调用 `coerce_string`，确保配置值为 `null` 时安全回退为 `fallback`。 |
| `get_int_option(key: String, fallback: int = 0) -> int` | `key` (`String`)：配置项键名（在 `plugin.json` 中以 `type: "string"` 声明）；`fallback` (`int`)：默认值。 | 返回 `int`。将文本输入框填写的整数字符串安全解析为 64 位整数。 |
| `get_float_option(key: String, fallback: float = 0.0) -> float` | `key` (`String`)：配置项键名；`fallback` (`float`)：默认值。 | 返回 `float`。将文本输入框填写的数值字符串安全解析为有限浮点数。 |
| `get_option(key: String, default_value: Variant = null) -> Variant` | `key` (`String`)：配置项键名；`default_value` (`Variant`)：键不存在时的回退值。 | 返回 `Variant`。不做类型转换，直接读取原始配置值。 |
| `get_options() -> Dictionary` | 无参数。 | 返回 `Dictionary`。获取当前会话持有的 `options` 深拷贝字典（初始化时受 `16 MiB` 克隆上限保护）。 |
| `sanitize_options(defaults: Dictionary) -> Dictionary` | `defaults` (`Dictionary`，必填)：以配置项 ID 为键、期望类型默认值为值的模板字典。 | 返回 `Dictionary`。按 `defaults` 中每个键的值类型（`bool` / `String` / `int` / `float`）自动调用对应的 `get_*_option` 一次性批量清洗所有配置项。 |

### 2.2 日志总线、任务状态与非致命警告方法

#### `get_logger() -> RefCounted`

* **用途**：获取当前会话绑定的 `LogBus` 实例（若尚未初始化则按默认日志脚本懒创建，并自动调用 `attach_import_host(_host, false)` 挂载宿主通道）。
* **参数**：无。
* **返回值**：`LogBus` 实例（`RefCounted`）或 `null`。

#### `set_logger(logger: RefCounted) -> void`

* **用途**：为当前会话替换或注入自定义的 `LogBus` 实例；若当前会话已持有 `_host`，会自动将该宿主挂载到新日志总线上（`forward_reports = false`）。
* **参数**：`logger` (`RefCounted`) — 新的 `LogBus` 实例。
* **返回值**：无（`void`）。

#### `is_cancelled() -> bool`

* **用途**：检查用户是否在客户端导入进度界面点击了“取消”按钮。建议在耗时循环中定期检查，一旦返回 `true` 立即清理资源（如取消日志订阅）并返回 `session.err_cancelled()`。
* **参数**：无。
* **返回值**：`bool`（`true` 表示已取消，`false` 表示正常进行）。

#### `report_progress(message: String) -> void`

* **用途**：向客户端导入等待界面推送当前步骤的状态提示文本（如 `"正在解析第 2 层墙体..."`）。
* **参数**：`message` (`String`，必填) — 展示给用户的进度描述文案。
* **返回值**：无（`void`）。

#### `add_warning(message: String) -> void`

* **用途**：记录一条非致命警告日志（内部自动剥离头部 UTF-8 BOM）。当会话绑定了 `LogBus` 时，会统一委托给 `_log_bus.warn("session", clean_msg)`（由 `LogBus` 同步写入环形缓冲区并按 `100` 条 / `7000` 字符上限安全转发至宿主 `host.warn()`）；否则直接通过适配器或宿主 `warn()` 上报。
* **参数**：`message` (`String`，必填) — 警告详情文本。
* **返回值**：无（`void`）。

### 2.3 远端图片下载归档与贴图路径校验方法

#### `archive_remote_image(url: String, proxy: String = "") -> String`

* **用途**：请求宿主下载指定的 `http://` 或 `https://` 远端图片，按内容哈希去重归档至客户端共享资源池，并返回可直接传给实体创建方法的合法 `asset://<64位sha256>.<ext>` 引用字符串。同一会话内相同 `url` 会自动命中内存缓存。
* **参数**：
  * `url` (`String`，必填)：远端图片的完整 `http://` 或 `https://` 地址。
  * `proxy` (`String`，可选，默认 `""`)：显式指定的 HTTP 代理地址（如 `"http://127.0.0.1:7890"`）。传空串时自动尝试读取 `options["proxy"]`。
* **返回值**：`String`。成功时返回 `"asset://<64位sha256>.<ext>"`；若 `url` 为空、网络失败或格式不受支持，自动记录警告并返回 `""`。

#### `validate_sprite_path(sprite_ref: String) -> String`

* **用途**：校验贴图引用字符串是否符合客户端白名单协议：允许 `""`（无贴图占位）、`asset://`（扩展名 `png/jpg/jpeg/webp/bmp`）以及内置 `res://`（扩展名 `png/jpg/jpeg/webp/bmp/svg`）；注意不支持传入 `user://`、本地绝对路径或 `.gif` 动图。
* **参数**：`sprite_ref` (`String`，必填) — 待校验的贴图路径字符串。
* **返回值**：`String`。合法时返回规范化后的路径；非法时记录警告并返回 `""`。

#### `get_archived_asset_count() -> int`

* **用途**：获取当前 `ImportSession` 通过 `archive_remote_image` 成功下载并归档的唯一远端图片数量。
* **参数**：无。
* **返回值**：`int`（`>= 0`）。

### 2.4 生命周期标准返回字典构造器

#### `ok_inspect(source_path: String, counts_override: Dictionary = {}, remote_assets: Dictionary = {}, decoded_bytes: int = -1, display_name: String = "") -> Dictionary`

* **用途**：在 `inspect_import()` 末尾调用，生成符合客户端确认面板强校验契约的成功返回字典（自动计算文件 SHA-256、物理字节数并补齐全部 12 个必选统计键）。
* **参数**：
  * `source_path` (`String`，必填)：宿主传入的源文件路径（用于计算 `sha256` 与 `source_bytes`）。
  * `counts_override` (`Dictionary`，可选，默认 `{}`)：需要覆盖填入的各类元素统计数（未提供的键自动补 `0`）。
  * `remote_assets` (`Dictionary`，可选，默认 `{}`)：待下载远端网络图片清单字典，**键（Key）须为 `http://` 或 `https://` URL，值（Value）为预估像素面积 `int`**（请不要放入本地相对路径）。
  * `decoded_bytes` (`int`，可选，默认 `-1`)：解压或解析后的逻辑数据字节数；传负数时自动回退为 `source_bytes`。
  * `display_name` (`String`，可选，默认 `""`)：可读的场景/世界标题；传空时自动提取源文件名（不含扩展名）。
* **返回值**：`Dictionary`，固定包含以下 8 个顶层字段：

| 返回字典字段路径 | 类型 | 字段含义说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 固定为 `true`，表示预检成功。 |
| `name` | `String` | 清洗掉控制字符与 BOM 后的世界显示名称。 |
| `sha256` | `String` | 源文件的 64 位小写十六进制 SHA-256 摘要（客户端强校验必填项）。 |
| `source_bytes` | `int` | 源文件在磁盘上的物理字节大小。 |
| `decoded_bytes` | `int` | 展开后的逻辑数据字节大小。 |
| `unique_images` | `int` | 唯一图片引用总数，自动取 `max(counts["images"], remote_assets.size())`。 |
| `assets` | `Dictionary` | `remote_assets` 的副本（映射 `url -> 像素面积`）。 |
| `counts` | `Dictionary` | 包含完整 12 个整数键的分类统计字典：`"records"`、`"images"`、`"selected_images"`、`"maps"`、`"characters"`、`"objects"`、`"text"`、`"drawings"`、`"walls"`、`"doors"`、`"hidden"`、`"unsupported"`。 |

#### `err_cancelled() -> Dictionary` 与 `err_failed(reason: String) -> Dictionary`

* **`err_cancelled()`**：检测到取消时返回 `{"ok": false, "reason": "cancelled"}`。
* **`err_failed(reason: String)`**：遇到不可恢复错误时返回 `{"ok": false, "reason": "<清洗后的错误原因>"}`（空字符串回退为 `"import_failed"`）。

### 2.5 宿主桥接与静态脚本注入方法

| 方法签名 | 参数说明 | 返回值与用途说明 |
| :--- | :--- | :--- |
| `inspect_source(path: String) -> Dictionary` | `path` (`String`)：源文件路径。 | 调用宿主内置原生解析器执行文件预检；不可用时返回 `{"ok": false, "reason": "inspect_source_unavailable"}`。 |
| `decode_source(path: String) -> Dictionary` | `path` (`String`)：源文件路径。 | 调用宿主内置原生解析器执行文件解码；不可用时返回 `{"ok": false, "reason": "decode_source_unavailable"}`。 |
| `get_host() -> RefCounted` | 无参数。 | 返回传入的底层 `host` 回调对象（供 `AssetPublisher` 和 `EntityLibraryWriter` 传入）。 |
| `get_adapter() -> RefCounted` | 无参数。 | 返回当前会话绑定的底层宿主适配器实例。 |
| `static set_default_adapter_script(adapter_script: Script) -> void` | `adapter_script` (`Script`)。 | `FuSdk` 初始化时自动注入默认适配器脚本，业务代码无需调用。 |
| `static set_default_logger_script(logger_script: Script) -> void` | `logger_script` (`Script`)。 | `FuSdk` 初始化时自动注入默认 `LogBus` 脚本，业务代码无需调用。 |

---

## 3. 进阶底层工具：`fu_sdk/utils/`（已迁移至进阶附录）

`fu_sdk/utils/` 公共叶子工具层（`DagCloner`、`BoundedCloner`、`ValueUtils`、`ValidationUtils`）已迁移至文档末尾的进阶附录页，以便与日常业务开发主干接口分离。

如你在编写自定义子脚本时需要复用 SDK 同款的十六进制 UID/SHA-256 校验、UTF-8 BOM/NUL 清理、严格 64 位整数解析或有界深拷贝原语，请查阅 [进阶附录：SDK 内部架构与 utils 安全克隆原语](Advanced-SDK-Internals-and-Utils)（含 `load(".../utils/<name>.gd") as Script` 的完整静态调用示范）。

> **上一页**：[世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync) · **下一页**：[WorldBuilder 与五大核心插件 SDK](API-WorldBuilder)
