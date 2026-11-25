# 门面、会话与公共工具：`FuSdk`、`ImportSession` 与 `fu_sdk/utils/`

> 本页收录 `fu_sdk/v1.gd`（`v1.3.0`，6 层 / 35 个脚本）顶层门面对象 `FuSdk` 的全部实例工厂与类型强转方法、导入会话上下文 `ImportSession` 的全部公开接口，以及 `fu_sdk/utils/` 公共叶子工具层的 4 个共享静态工具模块（`DagCloner`、`BoundedCloner`、`ValueUtils`、`ValidationUtils`）。

## 1. `FuSdk` 门面类（`fu_sdk/v1.gd`）

通过动态加载 `v1.gd` 并调用 `.new()` 获得的顶层工厂与工具实例。包含公开常量：

* `SDK_VERSION: String = "1.3.0"`
* 内部相对路径常量：`ADAPTER_REL_PATH`、`LOG_BUS_REL_PATH`、`MODULE_REGISTRY_REL_PATH`、`ENTITY_LIBRARY_WRITER_REL_PATH`、`DAG_CLONER_REL_PATH`、`VALUE_UTILS_REL_PATH`、`VALIDATION_UTILS_REL_PATH`。

### 1.1 核心上下文、日志治理与子模块工厂方法

#### `_init(custom_adapter_script: Script = null) -> void`

* **用途**：门面构造函数（通过 `sdk_script.new()` 自动触发）。自动加载默认适配器、日志总线 `logging/log_bus.gd`、模块治理注册表 `plugins/module_registry.gd` 与素材库写入器 `modules/entity_library_writer.gd`，并为 `ImportSession` 和 `WorldBuilder` 预注入默认脚本句柄。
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
* **返回值**：`LogBus` 实例（`RefCounted`）；加载失败返回 `null`。详见 [结构化日志与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry)。

#### `create_module_registry(log_bus: RefCounted = null, session: ImportSession = null) -> RefCounted`

* **用途**：实例化独立的 `ModuleRegistry` 模块治理注册表（`plugins/module_registry.gd`）。当未显式传入 `log_bus` 但传入了 `session` 时，自动回退使用 `session.get_logger()`。
* **参数**：
  * `log_bus` (`RefCounted`，可选，默认 `null`)：日志总线实例。
  * `session` (`ImportSession`，可选，默认 `null`)：导入会话实例。
* **返回值**：`ModuleRegistry` 实例（`RefCounted`）；加载失败返回 `null`。详见 [结构化日志与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry)。

#### `create_plugin_sdk(module_id: String, world_builder: WorldBuilder = null) -> RefCounted`

* **用途**：按规范模块 ID 或别名实例化对应的功能分插件 SDK（`plugins/<canonical>.gd`）。若传入非空 `world_builder`，会直接委托给 `world_builder.get_plugin_sdk(module_id)`（推荐用法，会自动绑定构建器、注册表与日志总线并缓存实例）；若 `world_builder == null`，则仅创建无构建器绑定的独立 SDK 实例用于纯状态校验/构造（若请求 `"feature_entity_library"` 还会自动注入 `EntityLibraryWriter`）。
* **参数**：
  * `module_id` (`String`，必填)：模块 ID 或别名（如 `"simple_fog"`、`"mode_bar"`、`"checklist"`）。空串、路径穿越字符串（含 `..` / `/` / `\`）、`"module_registry"` 或不在目录中的未知 ID 会被安全拦截。
  * `world_builder` (`WorldBuilder`，可选，默认 `null`)：关联的 `WorldBuilder` 实例。
* **返回值**：分插件 SDK 实例（`RefCounted`）；无效 ID 或加载失败返回 `null`。

#### `create_package_source() -> RefCounted`

* **用途**：实例化 `modules/package_source.gd` 子模块，以一致的接口读取 `.zip` 压缩包或本地解压目录。
* **参数**：无。
* **返回值**：`PackageSource` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_asset_publisher() -> RefCounted`

* **用途**：实例化 `modules/asset_publisher.gd` 子模块，校验图片二进制头、将 BMP/SVG 转码为 PNG 并发布为 `asset://` 引用。
* **参数**：无。
* **返回值**：`AssetPublisher` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_entity_library_writer() -> RefCounted`

* **用途**：实例化 `modules/entity_library_writer.gd` 子模块，将生物/NPC 预设注册到全局角色素材库（`entity-library/`）。
* **参数**：无。
* **返回值**：`EntityLibraryWriter` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_snappy_codec() -> RefCounted`

* **用途**：实例化 `modules/snappy.gd` 子模块，提供纯脚本实现的 Snappy 块解压缩器。
* **参数**：无。
* **返回值**：`SnappyCodec` 实例（`RefCounted`）或 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_adapter() -> RefCounted`

* **用途**：创建底层 `adapters/host_v1_adapter.gd` 实例。仅供 SDK 内部或高阶适配器扩展测试使用，常规插件无需调用。
* **参数**：无。
* **返回值**：底层适配器实例（`RefCounted`）或 `null`。

### 1.2 类型安全转换工具方法

解析外部 JSON 时，字段值可能出现 `null`、类型错位（如字符串 `"true"` 或 `"-42"`）或非有限浮点数（`NaN` / `Inf`）。以下 4 个方法（未注入自定义适配器时直接委托 `utils/value_utils.gd`）用于在进入业务逻辑前将数据清洗为确定的目标类型：

| 方法签名 | 参数说明 | 转换规则与返回值 (`bool` / `String` / `int` / `float`) |
| :--- | :--- | :--- |
| `coerce_bool(value: Variant, fallback: bool = false) -> bool` | `value` (`Variant`)：待转换值；`fallback` (`bool`，默认 `false`)：回退值。 | 原生 `bool` 原样返回；非零 `int` 或非零有限 `float` 返回 `true`（`0` / `0.0` 返回 `false`）；`String` / `StringName` 剥离头部 BOM 与首尾空白并转小写后，`"true"` / `"1"` / `"yes"` / `"on"` 返回 `true`，`"false"` / `"0"` / `"no"` / `"off"` 返回 `false`；其余情况（含 `null`、`NaN`、`Inf`）返回 `fallback`。 |
| `coerce_string(value: Variant, fallback: String = "") -> String` | `value` (`Variant`)：待转换值；`fallback` (`String`，默认 `""`)：回退值。 | **严格检查 `typeof(value) == TYPE_STRING`**，命中时原样返回该 `String`（**不自动剥离 UTF-8 BOM**）；若为 `null`、数字、容器或 `StringName`，一律返回 `fallback`，绝不会把 `null` 拼成 `"Null"`。若需剥离 BOM 或前后空白，请显式调用 `ValidationUtils.strip_leading_bom()` 或 `strip_bom_and_edges()`。 |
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

* **用途**：校验贴图引用字符串是否符合客户端白名单协议：允许 `""`（无贴图占位）、`asset://`（扩展名 `png/jpg/jpeg/webp/bmp`）以及内置 `res://`（扩展名 `png/jpg/jpeg/webp/bmp/svg`）；严禁传入 `user://`、本地绝对路径或 `.gif` 动图。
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
  * `remote_assets` (`Dictionary`，可选，默认 `{}`)：待下载远端网络图片清单字典，**键（Key）必须为 `http://` 或 `https://` URL，值（Value）为预估像素面积 `int`**（切勿放入本地相对路径）。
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

## 3. `fu_sdk/utils/` 公共叶子工具层（4 个脚本）

`fu_sdk/utils/` 是 `v1.3.0` 新增的第 6 层基础设施，将原本分散在适配器、日志总线与 20 余个插件中的重型 DAG 深拷贝、有界轻量克隆、标量强转与十六进制/文本校验逻辑收敛为 **4 个纯叶子级静态工具脚本**（共 5 个内部类、26 个常量、60 个公开 `static func`）。

> **架构隔离与缓存规则**：
> * **叶子零依赖**：4 个 `utils/*.gd` 脚本均以 `extends RefCounted` 开头，不声明 `class_name`、不调用 `preload()`，也**不调用任何 `load()` 引用其他 `fu_sdk` 脚本**。
> * **上层安全加载**：`v1.gd`、`adapters/`、`logging/` 与 `plugins/` 通过实例级字典 `_util_scripts: Dictionary = {}` 按相对路径 `load()` 并缓存这些 `Script` 对象，绝不在工具脚本中反向保存任何调用方引用。
> * **扩展子模块隔离**：`modules/*.gd` 保持完全自包含，不 `load()` `utils/*.gd` 或兄弟 `modules/*.gd`。
>
> 常规插件开发优先调用 `FuSdk` 与 `WorldBuilder` 对外接口；仅当你需要编写自定义子脚本、高级校验器或复用与 SDK 完全一致的边界语义时，可通过 `load(".../utils/<name>.gd")` 直接调用其静态方法。

### 3.1 `utils/dag_cloner.gd` — 有界 DAG 深拷贝与防抖记忆化

用于高安全性场景（`host_v1_adapter.gd`、`log_bus.gd`、`module_registry.gd`、`feature_entity_library.gd`、`feature_obstacle_authoring.gd` 与 `v1.gd`）对外部不可信或深度嵌套的数据结构执行有界深拷贝，内置**双层防抖记忆化（`heavy` / `ring` / `ghost` / `ghost_prob`）**、共享子树展开限流、循环引用截断及逐帧字节估算。

* **内置内部类（3 个）**：`DagMemoEntry`（记忆化缓存条目）、`DagMemoBucket`（按容器长度分桶的防抖记忆化桶）、`DagTravCtx`（单次遍历上下文，支持 `mode = "" | "validate" | "sanitize" | "estimate"` 与 `limit_exceeded` 溢出标志）。
* **核心常量（17 个）**：`MAX_CLONE_VISITS = 2097152`、`MAX_ESTIMATE_VISITS = 2097152`、`DEFAULT_MAX_CLONE_BYTES = 16 * 1024 * 1024`（`16 MiB`）、`LOG_BUS_MAX_CLONE_BYTES = 4 * 1024 * 1024`（`4 MiB`）、`DEFAULT_MAX_DEPTH = 32`、`MAX_DAG_MEMO_ENTRIES = 32`、`MAX_DAG_MEMO_HEAVY = 20`、`DAG_MEMO_RING_CAP = 12`、`DAG_MEMO_GHOST_CAP = 128`、`DAG_MEMO_GHOST_PROB_CAP = 128`、`DAG_MEMO_AGE_STEP = 256`、`DAG_MEMO_AGE_SHIFT = 8`、`DAG_MEMO_MIN_LOGICAL_NODES = 16`、`DAG_MEMO_MIN_HEIGHT = 1`、`MAX_DAG_LOGICAL_NODES_CLAMP = 1073741824`、`MAX_CLONE_SHARED_SUBTREE = 4096`、`MAX_CLONE_SHARED_UNFOLD = 8192`。

> **字节预算差异说明**：`LogBus` 日志上下文快照严格限制为 **`4 MiB`（`LOG_BUS_MAX_CLONE_BYTES`）** 以防单条日志内存膨胀；其余 4 个重型调用方及 `ImportSession` 默认上限为 **`16 MiB`（`DEFAULT_MAX_CLONE_BYTES`）**。

* **核心公开静态方法（18 个）**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `safe_clone_variant(value: Variant, depth: int = 0, active_stack: Array = [], visit_budget: Array = [], max_bytes: int = DEFAULT_MAX_CLONE_BYTES, max_depth: int = DEFAULT_MAX_DEPTH) -> Variant` | 对任意 `Variant` 执行有界 DAG 深拷贝（超深、成环或超字节/节点预算时安全裁剪）。 |
| `safe_clone_node(value: Variant, depth: int, active_stack: Array, tctx: DagTravCtx) -> Variant` | 基于外部传入的 `DagTravCtx` 执行单步遍历，供 `host_v1_adapter.gd` 等需要感知 `tctx.limit_exceeded` / `depth_clipped` / `cycle_clipped` 或 `estimate`/`validate`/`sanitize` 模式的调用方使用。 |
| `safe_clone_dict(raw: Dictionary, max_bytes: int = DEFAULT_MAX_CLONE_BYTES, max_depth: int = DEFAULT_MAX_DEPTH) -> Dictionary` | 便捷克隆顶层 `Dictionary`，非字典或失败时安全返回 `{}`。 |
| `safe_clone_validated_dict(raw: Dictionary, max_bytes: int = DEFAULT_MAX_CLONE_BYTES, initial_depth: int = 0, max_depth: int = DEFAULT_MAX_DEPTH) -> Dictionary` | 克隆并校验字典未发生深度/环/预算截断；成功返回 `{"ok": true, "dict": ...}`，发生截断或超限返回 `{"ok": false}`（供 `ModuleRegistry` 与 `feature_entity_library` 拒收畸形超大输入）。 |
| `is_in_active_stack(target: Variant, active_stack: Array) -> bool` | 通过 `is_same()` 判断容器是否位于当前递归栈中，拦截直接或间接循环引用。 |
| `packed_array_byte_cost(value: Variant, max_allowed: int = -1) -> int` | 估算 `PackedByteArray` / `PackedVector2Array` 等紧凑数组的内存字节成本。 |
| `memo_age_entry` / `memo_remove_ghost_at` / `memo_remove_ghost_prob_at` / `memo_push_ghost_prob` / `memo_find` / `memo_promote_ring_entry` / `memo_replace_ghost_at` / `memo_push_ghost` / `memo_pop_matching_ghost` / `memo_find_in_buckets` / `memo_store` / `memo_store_in_buckets` | 防抖记忆化桶维护与读写原语，供自定义重型遍历扩展复用。 |

### 3.2 `utils/bounded_cloner.gd` — 4 类轻量有界克隆与环检测

为各分插件提供贴合不同校验语义的 4 类轻量级克隆与环检测实现，严格保留各模块既有预算与边界行为：

* **内置内部类（2 个）**：`FallbackCloneCtx`（64 槽环形逻辑节点记忆化）、`DndTravCtx`（支持字典非标量键递归的遍历与环检测上下文）。
* **核心常量（7 个）**：`MAX_DEPTH = 32`、`DEFAULT_SIMPLE_BUDGET = 4096`、`DEFAULT_FALLBACK_BUDGET = 16384`、`DRAWING_FALLBACK_BUDGET = 2097152`、`DEFAULT_DND_VISITS = 262144`、`DEFAULT_SHARED_UNFOLD = 8192`、`MEMO_BUCKET_CAP = 64`。
* **核心公开静态方法（14 个）**：

| 分组与方法签名 | 行为与边界说明 |
| :--- | :--- |
| **FallbackClone 模式**：`safe_clone_via_adapter(value, adapter = null, default_budget = 16384)`、`bounded_fallback_clone(value, depth = 0, active_stack = [], budget = [], default_budget = 16384, max_shared_unfold = 8192)`、`bounded_fallback_clone_node(...)` | 优先通过适配器 `_safe_clone_variant` 克隆；适配器缺失时回退至 64 槽环形记忆化克隆，跳过容器/对象类字典键并复制 `Packed*Array`（`drawing.gd` 传入 `2097152` 预算，其余插件默认 `16384`）。 |
| **Simple Clone 无记忆化模式**：`simple_clone_dict(d, depth = 0, stack = [], budget = [], duplicate_packed = false)`、`simple_clone_array(...)`、`simple_clone_var(...)` | 保留 `[4096, false]` / `[32768, false]` 固定访问预算；预算耗尽时将 `budget[1]` 置为 `true` 并在数组/字典递归终止时**零 `null` 合成**（不会额外塞入 `null` 占位元素），且在 `depth >= 32` 时安全停止展开。 |
| **DnD 环检测与容器键克隆**：`has_cycle(v, depth = 0, stack = [], budget = [], max_visits = 262144) -> bool`、`cycle_check_height(...) -> int`、`dnd_clone_dict(...)`、`dnd_clone_var(...)`、`dnd_clone_node(...)` | 供 `dnd_opportunity.gd` 使用：递归检测字典键与值中的环路，并在克隆时安全保留或裁剪超限 DAG。 |
| **迷雾配置专用克隆**：`clone_fog_overrides(value, depth = 0, stack = [], budget = []) -> Dictionary` | 供 `simple_fog.gd` 使用（默认 4096 预算）：强制所有字典键必须为 `String`，返回 `{"ok": true, "value": ...}` 或精确错误码 `"fog_config_too_deep"` / `"fog_config_too_large"` / `"invalid_fog_config_cycle"` / `"unknown_fog_config_key_type"`。 |
| **环形记忆化桶原语**：`memo_get_int(...) -> int`、`memo_put_int(...) -> void` | 固定容量（`64` 槽）按引用身份 `is_same()` 索引的整型指标缓存。 |

### 3.3 `utils/value_utils.gd` — 严格整数解析、标量强转与颜色规整

* **常量（2 个）**：`MAX_SAFE_FLOAT_INT: float = 9007199254740991.0`、`MIN_SAFE_FLOAT_INT: float = -9007199254740991.0`（IEEE-754 双精度安全整数边界）。
* **公开静态方法（14 个）**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `parse_int_val(v: Variant) -> Dictionary` | 严格整型解析：仅接受原生 `int` 或处于 JS 安全整数范围内的有限整数值 `float`，拒绝 `String` 与 `bool`；返回 `{"ok": bool, "value": int}`。 |
| `parse_int64_str(s: String) -> Variant` | 精确解析 64 位有符号十进制整数字符串（规避 Godot `String.to_int()` 溢出静默钳制）；合法返回 `int`，非法或超出 `int64` 范围返回 `null`。 |
| `coerce_bool(value: Variant, fallback: bool = false, strip_bom: bool = true) -> bool` | 安全布尔转换，可通过 `strip_bom` 控制是否循环剥离字符串头部 UTF-8 BOM。 |
| `coerce_int(value: Variant, fallback: int = 0, strict_int64: bool = true) -> int` | 安全 64 位整数转换，`strict_int64 = true` 时拒绝 `int64` 溢出值。 |
| `coerce_float(value: Variant, fallback: float = 0.0, require_finite: bool = true) -> float` | 安全浮点转换，`require_finite = true` 时拦截 `NaN` / `Inf` 返回 `fallback`。 |
| `coerce_string(value: Variant, fallback: String = "") -> String` | 严格 `TYPE_STRING` 校验（不剥离 BOM），非字符串类型返回 `fallback`。 |
| `as_str(value: Variant, fallback: String = "") -> String` | 仅接受 `String` 或 `StringName` 并转为 `String`，其余返回 `fallback`。 |
| `coerce_str_scalar(value: Variant, fallback: String = "") -> String` | 安全标量字符串化：接受 `String`、`StringName`、`NodePath`、`bool`、`int`、`float`，绝不将 `Dictionary`/`Array`/`Object` 转为文本。 |
| `is_finite_color(c: Color) -> bool` / `is_unit_color(c: Color) -> bool` | 分别检查颜色四通道是否为有限浮点数，以及是否全部位于 `[0.0, 1.0]` 标准区间内。 |
| `clamp_color(c: Color, fallback: Color = Color.BLACK) -> Color` | 先替换非有限通道，再将 RGBA 钳位至 `[0.0, 1.0]`。 |
| `is_hex8_color(color_str: String) -> bool` | 严格校验 8 位十六进制颜色串 `#RRGGBBAA` 格式。 |
| `coerce_color_value(raw: Variant, fallback: Color = Color.BLACK) -> Dictionary` | 解析 `Color`、`[r,g,b(,a)]` 数组、`{r,g,b(,a)}` 字典或 HTML 颜色字符串并强制 `[0.0, 1.0]` 区间，返回 `{"ok": bool, "color": Color}`。 |
| `coerce_color_array(raw: Variant) -> Variant` | 将颜色输入解析为保留原始浮点数值（不提前钳位）的 4 元 `[r, g, b, a]` 数组；不匹配时原样返回 `raw`，供 `grid_alignment` 做范围校验。 |

### 3.4 `utils/validation_utils.gd` — 十六进制标识、BOM/控制字符清理与宿主判定

无常量，提供 **14 个公开静态方法**：

| 方法签名 | 用途与规则说明 |
| :--- | :--- |
| `is_valid_hex(val: String, expected_len: int, allow_uppercase: bool = false) -> bool` | 校验定长十六进制字符串。 |
| `is_valid_uid(uid: String) -> bool` | 校验标准 32 位小写十六进制 UID（用于 `floor_uid`、`layer_uid`、`entity_id`、`scene_uid` 等）。 |
| `is_valid_hex24(val: String) -> bool` | 校验 24 位小写十六进制 ID（如 `dice` 组合与记录 ID）。 |
| `is_valid_hex64(val: String, allow_uppercase: bool = false) -> bool` | 校验 64 位十六进制 SHA-256 或修订号（`backpack` 传入 `allow_uppercase = true`，其余模块传 `false`）。 |
| `strip_leading_bom(text: String) -> String` | 循环剥离字符串头部连续 UTF-8 BOM（`0xFEFF`）。 |
| `strip_bom_and_edges(text: String) -> String` | 循环剥离头部 BOM 与首尾空白直至不动点，防止“空白 + BOM”绕过单次 `strip_edges()`。 |
| `has_nul(text: String) -> bool` / `strip_nul(text: String) -> String` | 检测或移除字符串中的 NUL 字节（`0x00`）；无 NUL 时走零拷贝快速路径。 |
| `strip_control_and_edges(text: String) -> String` | 剥离 NUL、头部 BOM 及首尾空白（用于 `portal` 配对键等严格标识清洗）。 |
| `sanitize_line_text(text: String) -> String` | 清理单行日志文本中的 `\r` 与 NUL 字节。 |
| `has_control_chars(text: String, include_c1: bool = false) -> bool` | 检测 ASCII 控制字符（`< 32` 或 `== 127`）；`include_c1 = true` 时同步拦截 C1 控制字符（`127..159`）。 |
| `has_control_except_tab(text: String) -> bool` | 检测控制字符但允许水平制表符 `\t`（ASCII 9）。 |
| `component_id_from_script(script_path: String) -> String` | 从组件脚本路径提取规范组件 ID（取文件名并剥离 `"comp_"` 前缀，如 `comp_scene_box.gd -> "scene_box"`）。 |
| `is_unit_host(entity: Dictionary) -> bool` | 判断实体是否具备单位宿主资格：排除 `entity_type == "map"`，当 `selectable_in_select_mode == true` 或挂载了非停放 `comp_unit.gd` 时返回 `true`。 |

> **上一页**：[清单规范与生命周期](https://github.com/Penguin134/fuvtt-forge/wiki/Manifest-and-Lifecycle) · **下一页**：[结构化日志 (`LogBus`) 与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry)
