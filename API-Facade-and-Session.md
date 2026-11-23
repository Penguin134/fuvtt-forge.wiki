# 核心 API（一）：`FuSdk` 门面与 `ImportSession` 会话上下文

> 本页收录 `fu_sdk/v1.gd`（`v1.3.0`）顶层门面对象 `FuSdk` 的实例工厂、类型安全转换方法，以及导入会话上下文 `ImportSession` 的全部公开接口、参数类型与返回字典字段定义。

## 1. `FuSdk` 门面类（`fu_sdk/v1.gd`）

通过动态加载 `v1.gd` 并调用 `.new()` 获得的顶层工厂与工具实例。包含公开常量 `SDK_VERSION: String = "1.3.0"`。

### 1.1 核心上下文与子模块工厂方法

#### `_init(custom_adapter_script: Script = null) -> void`

* **用途**：门面构造函数（通过 `sdk_script.new()` 自动触发）。默认自动加载同级目录下的 `adapters/host_v1_adapter.gd` 宿主适配器。

* **参数**：

  * `custom_adapter_script` (`Script`，可选，默认 `null`)：自定义宿主适配器脚本对象；仅在单元测试注入模拟适配器时传入，常规插件开发保持默认 `null` 即可。

* **返回值**：无（`void`）。

#### `create_session(host: RefCounted, options: Dictionary = {}) -> ImportSession`

* **用途**：创建单次导入操作的会话上下文实例，封装宿主桥接回调与插件配置项读取逻辑。

* **参数**：

  * `host` (`RefCounted`，必填)：入口函数 `inspect_import` 或 `prepare_import` 第三个参数传入的宿主桥接对象。

  * `options` (`Dictionary`，可选，默认 `{}`)：入口函数第二个参数传入的用户当前插件设置字典（内部自动做深拷贝隔离）。

* **返回值**：`ImportSession` 实例。

#### `create_world_builder(session: ImportSession = null, source_units_per_cell: float = 150.0) -> WorldBuilder`

* **用途**：创建世界构建器实例。若传入非空 `session`，会在内部自动调用一次 `builder.setup(session, source_units_per_cell)` 完成空白世界初始化。

* **参数**：

  * `session` (`ImportSession`，可选，默认 `null`)：由 `create_session` 创建的导入会话实例。若此处传 `null`，后续写入实体前必须手动调用 `builder.setup(...)`。

  * `source_units_per_cell` (`float`，可选，默认 `150.0`)：源文件中每 1 个标准跑团网格对应的源坐标单位长度（例如源地图每格 100 像素则传 `100.0`）。必须为大于 `0` 的有限浮点数；SDK 据此自动计算 `64.0 / source_units_per_cell` 的世界坐标缩放比。

* **返回值**：`WorldBuilder` 实例（可通过 `builder.is_ready()` 检查初始化是否成功）。

#### `create_package_source() -> RefCounted`

* **用途**：实例化 `modules/package_source.gd` 子模块，用于以完全一致的文件读取接口同时支持 `.zip` 压缩包与已解压本地目录。

* **参数**：无。

* **返回值**：`PackageSource` 实例（`RefCounted`）；若 SDK 目录文件缺失则返回 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_asset_publisher() -> RefCounted`

* **用途**：实例化 `modules/asset_publisher.gd` 子模块，用于校验本地或压缩包内的图片二进制头、将 BMP/SVG 安全转码为 PNG，并发布至客户端共享资源存储库生成合法 `asset://` 路径。

* **参数**：无。

* **返回值**：`AssetPublisher` 实例（`RefCounted`）；加载失败时返回 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_entity_library_writer() -> RefCounted`

* **用途**：实例化 `modules/entity_library_writer.gd` 子模块，用于将导入的怪物、NPC 或角色预设安全注册到客户端全局素材库（`entity-library/`）供跨战役拖拽复用。

* **参数**：无。

* **返回值**：`EntityLibraryWriter` 实例（`RefCounted`）；加载失败时返回 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_snappy_codec() -> RefCounted`

* **用途**：实例化 `modules/snappy.gd` 子模块，提供零外部依赖的 Snappy 压缩数据块解压能力（常用于解析基于 LevelDB 存储的外部跑团存档）。

* **参数**：无。

* **返回值**：`SnappyCodec` 实例（`RefCounted`）；加载失败时返回 `null`。详见 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)。

#### `create_adapter() -> RefCounted`

* **用途**：创建底层 `host_v1_adapter.gd` 实例。仅供 SDK 内部或高阶适配器扩展测试使用，常规插件无需调用。

* **参数**：无。

* **返回值**：底层适配器实例（`RefCounted`）或 `null`。

### 1.2 类型安全转换工具方法

解析外部 JSON 时，字段值可能出现 `null`、类型错位（如用字符串 `"true"` 表示布尔、用字符串 `"100"` 表示数字）或非有限浮点数（`NaN` / `Inf`）。以下 4 个方法用于在进入业务逻辑前将数据清洗为确定的目标类型：

| 方法签名 | 参数说明 | 转换规则与返回值 (`bool` / `String` / `int` / `float`) | 
| ----- | ----- | ----- | 
| `coerce_bool(value: Variant, fallback: bool = false) -> bool` | `value` (`Variant`)：待转换的任意值；`fallback` (`bool`，默认 `false`)：无法识别时的回退值。 | 原生 `bool` 原样返回；非零 `int` 或非零有限 `float` 返回 `true`（`0` 返回 `false`）；字符串忽略首尾空格与大小写后，`"true"` / `"1"` / `"yes"` / `"on"` 返回 `true`，`"false"` / `"0"` / `"no"` / `"off"` 返回 `false`；其余情况（含 `null`、`NaN`）返回 `fallback`。 | 
| `coerce_string(value: Variant, fallback: String = "") -> String` | `value` (`Variant`)：待转换的任意值；`fallback` (`String`，默认 `""`)：非字符串时的回退值。 | **仅当 `value` 本身是 `String` 类型时**才返回该字符串（并自动剥离头部 UTF-8 BOM）；若 `value` 为 `null`、数字或对象，一律返回 `fallback`，绝不会把 `null` 错误拼成字符串 `"Null"`。 | 
| `coerce_int(value: Variant, fallback: int = 0) -> int` | `value` (`Variant`)：待转换的任意值；`fallback` (`int`，默认 `0`)：非法或溢出时的回退值。 | 原生 `int` 直接返回；有限 `float` 若处于 64 位有符号整数范围内则截断为 `int`；十进制整数字符串（如 `"-42"`）若未超出 `[-9223372036854775808, 9223372036854775807]` 则解析为 `int`；其余返回 `fallback`。 | 
| `coerce_float(value: Variant, fallback: float = 0.0) -> float` | `value` (`Variant`)：待转换的任意值；`fallback` (`float`，默认 `0.0`)：非法或非有限数时的回退值。 | 原生 `int` 或有限 `float` 转为 `float` 返回；合法数值字符串解析后若不是 `NaN` 或 `Inf` 则返回对应 `float`；其余情况返回 `fallback`。 | 

## 2. `ImportSession` 会话上下文类

通过 `sdk.create_session(host, options)` 创建，负责读取插件配置、与客户端宿主通信（取消检测、进度汇报、警告记录、网络图片下载）以及构造符合宿主强校验要求的入口返回字典。

### 2.1 配置项读取与批量清洗方法

| 方法签名 | 参数说明 | 返回值与用途说明 | 
| ----- | ----- | ----- | 
| `get_bool_option(key: String, fallback: bool = false) -> bool` | `key` (`String`)：对应 `plugin.json` 中 `settings[i].id` 的键名；`fallback` (`bool`，默认 `false`)：缺省或类型非法时的默认值。 | 返回 `bool`。内部调用 `coerce_bool` 安全读取用户开关配置。 | 
| `get_string_option(key: String, fallback: String = "") -> String` | `key` (`String`)：配置项键名；`fallback` (`String`，默认 `""`)：缺省或值为 `null` 时的默认字符串。 | 返回 `String`。内部调用 `coerce_string`，确保配置值为 `null` 时安全回退为 `fallback`。 | 
| `get_int_option(key: String, fallback: int = 0) -> int` | `key` (`String`)：配置项键名（在 `plugin.json` 中以 `type: "string"` 声明的数字输入框）；`fallback` (`int`，默认 `0`)：解析失败时的默认整数。 | 返回 `int`。将用户在单行文本框填写的整数字符串安全解析为 64 位整数。 | 
| `get_float_option(key: String, fallback: float = 0.0) -> float` | `key` (`String`)：配置项键名；`fallback` (`float`，默认 `0.0`)：解析失败时的默认浮点数。 | 返回 `float`。将用户在单行文本框填写的数值字符串安全解析为有限浮点数。 | 
| `get_option(key: String, default_value: Variant = null) -> Variant` | `key` (`String`)：配置项键名；`default_value` (`Variant`，默认 `null`)：键不存在时的回退值。 | 返回 `Variant`。不做类型转换，直接读取原始配置值。 | 
| `get_options() -> Dictionary` | 无参数。 | 返回 `Dictionary`。获取当前会话持有的完整 `options` 字典副本。 | 
| `sanitize_options(defaults: Dictionary) -> Dictionary` | `defaults` (`Dictionary`，必填)：以配置项 ID 为键、期望类型的默认值为值的模板字典（如 `{"proxy": "", "include_hidden": true, "scale": 1.0}`）。 | 返回 `Dictionary`。按 `defaults` 中每个键的值类型（`bool` / `String` / `int` / `float`）自动调用对应的 `get_*_option` 一次性批量清洗所有配置项，返回类型绝对安全的新字典。 | 

### 2.2 任务状态、进度上报与非致命警告方法

#### `is_cancelled() -> bool`

* **用途**：检查用户是否在客户端导入进度界面点击了“取消”按钮。建议在耗时循环（如遍历大量实体或下载多张图片）中定期检查，一旦返回 `true` 立即清理临时状态并返回 `session.err_cancelled()`。

* **参数**：无。

* **返回值**：`bool`（`true` 表示已取消，`false` 表示仍在正常进行）。

#### `report_progress(message: String) -> void`

* **用途**：向客户端导入等待界面推送当前步骤的状态提示文本（如 `"正在解析第 2 层墙体..."`）。

* **参数**：`message` (`String`，必填) — 展示给用户的进度描述文案。

* **返回值**：无（`void`）。

#### `add_warning(message: String) -> void`

* **用途**：向客户端记录一条非致命警告日志（例如某张网络图片 404 下载失败已自动降级为色块、某个少于 3 顶点的退化墙体已被跳过），不会中断整体导入流程。

* **参数**：`message` (`String`，必填) — 警告详情文本。

* **返回值**：无（`void`）。

### 2.3 远端图片下载归档与贴图路径校验方法

#### `archive_remote_image(url: String, proxy: String = "") -> String`

* **用途**：请求宿主下载指定的 `http://` 或 `https://` 远端图片，将其按内容哈希去重归档至客户端共享资源池，并返回可直接传给 `add_map_tile` / `add_token` / `add_object_sprite` 的合法 `asset://<64位sha256>.<ext>` 引用字符串。同一会话内相同 `url` 会自动命中内存缓存，不会重复发起网络请求。

* **参数**：

  * `url` (`String`，必填)：远端图片的完整 `http://` 或 `https://` 地址。

  * `proxy` (`String`，可选，默认 `""`)：显式指定的 HTTP 代理地址（如 `"http://127.0.0.1:7890"`）。若传空字符串 `""`，方法会自动尝试读取 `options["proxy"]` 配置项。

* **返回值**：`String`。成功时返回形如 `"asset://a1b2...f9.png"` 的合法贴图引用；若 `url` 为空、网络下载失败或格式不受支持，会自动调用 `add_warning()` 记录原因并返回空字符串 `""`（将空字符串传给实体创建方法时，实体仍能正常创建并以纯色占位框显示）。

#### `validate_sprite_path(sprite_ref: String) -> String`

* **用途**：校验贴图引用字符串是否符合客户端白名单协议。

  * 允许 `""`（无贴图占位）；

  * 允许 `asset://` 路径且扩展名属于 `["png", "jpg", "jpeg", "webp", "bmp"]`；

  * 允许客户端内置资源 `res://` 路径且扩展名属于 `["png", "jpg", "jpeg", "webp", "bmp", "svg"]`；

  * 严禁传入 `user://`、本地磁盘绝对路径或 `.gif` 动图。

* **参数**：`sprite_ref` (`String`，必填) — 待校验的贴图路径字符串。

* **返回值**：`String`。合法时返回规范化后的路径；非法时自动通过 `add_warning()` 记录拦截原因并返回空字符串 `""`。

#### `get_archived_asset_count() -> int`

* **用途**：获取当前 `ImportSession` 实例通过 `archive_remote_image` 成功下载并归档的唯一远端图片数量。

* **参数**：无。

* **返回值**：`int`（大于等于 `0`）。

### 2.4 生命周期标准返回字典构造器

#### `ok_inspect(source_path: String, counts_override: Dictionary = {}, remote_assets: Dictionary = {}, decoded_bytes: int = -1, display_name: String = "") -> Dictionary`

* **用途**：在 `entry.gd` 的 `inspect_import()` 预检函数末尾调用，生成 100% 符合客户端确认面板强校验契约的成功返回字典（自动计算文件 SHA-256、物理字节数并补齐全部 12 个必选统计键）。

* **参数**：

  * `source_path` (`String`，必填)：宿主传入的源文件路径（用于自动计算文件 `sha256` 与 `source_bytes`；当传入已打开的压缩包路径时同样传该路径）。

  * `counts_override` (`Dictionary`，可选，默认 `{}`)：需要覆盖填入的各类元素统计数（未提供的键会自动补 `0`，支持的标准键见下方返回表）。

  * `remote_assets` (`Dictionary`，可选，默认 `{}`)：待下载的远端网络图片清单字典，**键（Key）必须为 `http://` 或 `https://` 图片 URL 字符串，值（Value）为预估最大像素面积 `int`（如 `1024 * 1024`）**。注意：切勿把本地相对路径放进此字典，否则客户端探测网络图片时会因非 URL 报错。

  * `decoded_bytes` (`int`，可选，默认 `-1`)：解压或解析后的逻辑数据字节数；传负数（如默认 `-1`）时自动回退使用源文件的物理字节数 `source_bytes`。

  * `display_name` (`String`，可选，默认 `""`)：可读的场景/世界标题；传空字符串时自动提取源文件名（不含扩展名）。

* **返回值**：`Dictionary`，固定包含以下 8 个顶层字段：

| 返回字典字段路径 | 类型 | 字段含义说明 | 
| ----- | ----- | ----- | 
| `ok` | `bool` | 固定为 `true`，表示预检成功。 | 
| `name` | `String` | 清洗掉控制字符与 BOM 后的世界显示名称。 | 
| `sha256` | `String` | 源文件的 64 位小写十六进制 SHA-256 摘要（客户端强校验必填项）。 | 
| `source_bytes` | `int` | 源文件在磁盘上的物理字节大小。 | 
| `decoded_bytes` | `int` | 展开后的逻辑数据字节大小（供客户端确认弹窗展示预估规模）。 | 
| `unique_images` | `int` | 唯一图片引用总数，自动取 `max(counts["images"], remote_assets.size())`。 | 
| `assets` | `Dictionary` | `remote_assets` 的副本（映射 `url -> 像素面积`）。 | 
| `counts` | `Dictionary` | 包含完整 12 个整数键的分类统计字典：`"records"`（总记录数）、`"images"`（总图片引用数）、`"selected_images"`（本次启用导入的图片数）、`"maps"`（底图数）、`"characters"`（角色棋子数）、`"objects"`（普通物件数）、`"text"`（文本与图钉数）、`"drawings"`（自由矢量绘图数）、`"walls"`（墙体数）、`"doors"`（门窗数）、`"hidden"`（隐藏元素数）、`"unsupported"`（不支持并跳过的条目数，宿主强读取项）。 | 

#### `err_cancelled() -> Dictionary`

* **用途**：当检测到 `session.is_cancelled() == true` 时，直接作为 `inspect_import` 或 `prepare_import` 的返回值返回给宿主。

* **参数**：无。

* **返回值**：`Dictionary`，固定为 `{"ok": false, "reason": "cancelled"}`。

#### `err_failed(reason: String) -> Dictionary`

* **用途**：当源文件不存在、JSON/ZIP 损坏、格式不匹配或超出不可裁剪的硬性限制时，构造标准失败字典返回给宿主（客户端会弹窗向用户展示该失败原因）。

* **参数**：`reason` (`String`，必填) — 错误原因标识或可读说明（若传空字符串，默认回退为 `"import_failed"`）。

* **返回值**：`Dictionary`，固定为 `{"ok": false, "reason": "<清洗后的错误原因>"}`。

### 2.5 宿主桥接与底层访问器方法

| 方法签名 | 参数说明 | 返回值与用途说明 | 
| ----- | ----- | ----- | 
| `inspect_source(path: String) -> Dictionary` | `path` (`String`)：源文件路径。 | 调用宿主内置原生解析器（如内置 FOBR 解析内核）执行文件预检；若当前宿主环境未提供该能力，返回 `{"ok": false, "reason": "inspect_source_unavailable"}`。 | 
| `decode_source(path: String) -> Dictionary` | `path` (`String`)：源文件路径。 | 调用宿主内置原生解析器执行文件解码；不可用时返回 `{"ok": false, "reason": "decode_source_unavailable"}`。 | 
| `get_host() -> RefCounted` | 无参数。 | 返回传入的底层 `host` 回调对象（供 `AssetPublisher` 和 `EntityLibraryWriter` 子模块做门控校验时传入）。 | 
| `get_adapter() -> RefCounted` | 无参数。 | 返回当前会话绑定的底层宿主适配器实例。 | 
| `static set_default_adapter_script(adapter_script: Script) -> void` | `adapter_script` (`Script`)：适配器脚本。 | 静态方法，由 `FuSdk` 门面初始化时自动调用以缓存默认适配器脚本，业务代码无需调用。 |

> **上一页**：[清单规范与生命周期](https://github.com/Penguin134/fuvtt-forge/wiki/Manifest-and-Lifecycle) · **下一页**：[核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder)
