# 插件清单规范（`plugin.json`）与 SDK 生命周期

> 本页详细定义插件根目录 `plugin.json` 的全部 JSON 字段校验规则、压缩包安全配额、`fu_sdk v1.3.0`（6 层 / 35 个脚本）的构建期内嵌与运行时动态导入协议，以及入口脚本 `entry.gd` 的两阶段执行规范。

## 1. 插件清单规范（`plugin.json` 全字段定义）

每个 Fu vtt 插件必须在插件根目录（打包后位于 `.zip` 根目录）包含一份名为 `plugin.json` 的清单文件，且文件编码必须为 **UTF-8 无 BOM**（不含 `EF BB BF` 字节头）。

### 1.1 顶层 JSON 对象字段定义

插件元信息与入口契约用一个顶层 JSON 对象表达，包含以下 11 个字段。客户端安装器与本地 `validate` 命令会对每一项执行严格校验，不满足约束的包会被直接拒收：

| 字段名 | JSON 类型 | 是否必填 | 取值约束与客观用途说明 |
| :--- | :--- | :--- | :--- |
| `schema` | `string` | 必填 | 协议标识常量，必须固定填写 `"fus.session-plugin.v1"`，不匹配将报错 `plugin_host_api_incompatible`。 |
| `host_api` | `number` (整数) | 必填 | 宿主 API 版本号，必须固定填写整数 `1`（不可写成字符串 `"1"` 或布尔值）。 |
| `scope` | `string` | 必填 | 插件作用域常量，必须固定填写 `"session"`。 |
| `id` | `string` | 必填 | 插件全局唯一标识符。必须匹配正则 `^[a-z][a-z0-9_]{0,63}$`（以小写字母开头，仅含小写字母、数字和下划线，总长 1\~64 字符）。建议与 `mods/` 下 `kebab-case` 目录名的下划线形式一致（如目录 `room-json-demo` 对应 `"room_json_demo"`）。 |
| `version` | `string` | 必填 | 语义化版本号（如 `"0.1.0"` 或 `"1.2.3-beta.1"`），匹配 `^[0-9]+\.[0-9]+\.[0-9]+(?:[-+][a-zA-Z0-9._-]+)?$`。注意：客户端检查更新时**仅比较前半部分的 `主.次.补丁` 三个数字段**，忽略 `-beta` 等后缀。 |
| `name` | `string` | 必填 | 在客户端插件管理列表中展示的插件名称，非空，长度 `1..80` 字符。 |
| `description` | `string` 或 `null` | 可选 | 插件功能说明文案，允许省略或传 JSON `null`（等价于 `""`），长度上限 `2000` 字符。 |
| `entry` | `string` | 必填 | 入口脚本相对于插件根目录的 POSIX 路径（如 `"entry.gd"` 或 `"src/entry.gd"`），必须精确匹配正则 `^[a-zA-Z0-9_-]+(?:/[a-zA-Z0-9_-]+)*\.gd$` 且对应文件真实存在（禁止连续斜杠 `//`、点号路径 `.` / `..` 或以斜杠开头/结尾）。 |
| `import_extensions` | `string[]` | 必填 | 该插件支持导入的文件扩展名列表（**不带前导点号 `.`**）。必须为非空数组（最多 `8` 项），每项匹配 `^[a-z0-9]{1,12}$`（仅小写字母与数字，如 `["uvtt", "dd2vtt"]`）。客户端会据此在会话页生成导入入口并支持文件拖入。 |
| `import_action_label` | `string` | 可选 | 客户端导入菜单按钮上显示的文字（如 `"导入地牢 JSON 文件"`）。省略时客户端自动拼接为 `"导入 <扩展名大写> 文件"`。 |
| `settings` | `object[]` | 必填 | 插件配置项定义数组，最多 `32` 项。**即使插件没有任何用户配置项，也必须显式填写空数组 `[]`**，缺失该字段会直接报错 `invalid_plugin_settings`。 |

### 1.2 `settings` 配置项元素对象字段定义

`settings` 数组中的每一个元素用一个 JSON 对象表达，用于在客户端插件设置面板中自动生成图形化配置控件，并在导入时将用户填写的值通过 `options` 字典传给入口脚本。每个配置项对象包含以下字段：

| 字段名 | JSON 类型 | 是否必填 | 取值约束与客观用途说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 必填 | 配置项键名（即脚本中 `session.get_bool_option(id)` 读取的键）。必须匹配 `^[a-z][a-z0-9_]{0,63}$` 且在同一插件内不可重复。 |
| `type` | `string` | 必填 | 控件数据类型，**仅允许填写 `"bool"` 或 `"string"`**。`"bool"` 渲染为复选框（CheckBox），`"string"` 渲染为单行文本输入框（LineEdit）。声明 `"int"`、`"float"` 等任何其他类型会在安装期被直接拒绝；若需输入数字参数，请声明为 `"string"` 并在脚本中调用 `session.get_int_option()` 或 `get_float_option()` 解析。 |
| `label` | `string` | 必填 | 客户端界面上展示给用户的配置项说明标签，非空，长度 `1..80` 字符。 |
| `default` | `boolean` 或 `string` | 必填 | 配置项默认值。当 `type` 为 `"bool"` 时必须为原生布尔值（`true` / `false`）；当 `type` 为 `"string"` 时必须为字符串且长度不超过 `2048` 字符。 |
| `placeholder` | `string` | 可选 | 仅当 `type` 为 `"string"` 时生效，作为输入框为空时的灰色提示文字。 |

### 1.3 标准 `plugin.json` 完整示例

以下示例展示了同时包含文本型配置（网络代理 `proxy`）与布尔型配置（导入隐藏内容 `include_hidden`）的合规 `plugin.json`：

```json
{
  "schema": "fus.session-plugin.v1",
  "host_api": 1,
  "scope": "session",
  "id": "room_json_demo",
  "version": "0.1.0",
  "name": "房间 JSON 示例导入器",
  "description": "读取 .roomjson 格式的房间描述文件并生成带墙体、门、角色棋子与光源的 Fu vtt 存档。",
  "entry": "entry.gd",
  "import_extensions": ["roomjson"],
  "import_action_label": "导入 .roomjson 房间文件",
  "settings": [
    {
      "id": "proxy",
      "type": "string",
      "label": "图片下载代理",
      "placeholder": "留空使用系统网络，或填写 http://127.0.0.1:7890",
      "default": ""
    },
    {
      "id": "include_hidden",
      "type": "bool",
      "label": "导入隐藏图层与暗藏物件",
      "default": true
    }
  ]
}
```

### 1.4 插件压缩包与文件安全硬性配额

客户端安装器对插件 `.zip` 包执行以下安全校验（工作区 `fuvtt_cli.py validate` 与 `build` 会在本地提前拦截所有违规项）：

| 校验项目 | 硬性限制 | 说明 |
| :--- | :--- | :--- |
| 文本编码 | UTF-8 无 BOM | 所有 `.json`、`.gd`、`.md`、`.cfg` 文件禁止携带 `EF BB BF` 或 UTF-16 BOM 头。 |
| `plugin.json` 体积 | `<= 128 KiB` | 必须位于 ZIP 根目录。 |
| 运行时文件总数 | `2 .. 1000` 个 | 包含自动内嵌进 `lib/fu_sdk/` 的全部 **6 层 / 35 个** SDK 脚本文件；`README.md`、模板附带说明文件与隐藏文件打包时会自动排除。 |
| 单文件与整包体积 | ZIP 与单文件 `<= 64 MiB`，解压总大小 `<= 256 MiB` | 超出上限会触发 `plugin_download_limit` 或 `plugin_expanded_limit`。 |
| 路径合法性 | POSIX `/` 分隔，无符号链接，无大小写重名 | 禁止反斜杠 `\`、盘符 `:`、前导 `/`、`..`、以点号或空格结尾的目录/文件名，以及仅大小写不同的同名路径。 |

## 2. 如何导入 SDK 与插件运行生命周期

### 2.1 SDK 的构建期内嵌机制、分层隔离与标准导入写法

由于 Fu vtt 客户端将第三方插件解压在游戏主程序包外部的独立数据目录（`FUS_Data/session_plugins/packages/<插件id>/<sha256>/`），且客户端不支持跨插件公共依赖库，工作区采用**构建期自动内嵌 + 运行时相对路径动态加载**机制：

1. **打包自动注入（6 层 / 35 个脚本）**：执行 `python shared/tools/fuvtt_cli.py build <mod-name>` 时，打包工具会自动将 `shared/sdk/fu_sdk/` 完整注入压缩包的 `lib/fu_sdk/` 目录，包含：
   * 门面层：`v1.gd`（1 个）
   * 适配器层：`adapters/host_v1_adapter.gd`（1 个）
   * 日志层：`logging/log_bus.gd`（1 个）
   * 分插件与模块治理层：`plugins/module_registry.gd` + 23 个 `plugins/*.gd`（24 个）
   * 扩展 I/O 子模块层：`modules/{package_source,asset_publisher,entity_library_writer,snappy}.gd`（4 个）
   * 公共叶子工具层：`utils/{dag_cloner,bounded_cloner,value_utils,validation_utils}.gd`（4 个）
2. **运行时隔离与零内存泄漏不变量**：
   * 禁止使用静态预加载 `preload()` 与全局类名 `class_name`（以免与客户端外部沙箱路径或同名插件发生加载冲突，并在无头校验中报错）。
   * 公共工具集 `utils/*.gd` 为纯叶子脚本，仅暴露 `static func`，不反向依赖上层模块；扩展子模块 `modules/*.gd` 保持自包含，不调用 `load()` 加载 `utils/` 或兄弟模块；分插件 SDK 内部仅通过 `WeakRef` 弱引用 `WorldBuilder`，保证每次导入结束后全部 `RefCounted` 对象均可零泄漏释放（不会触发 `ObjectDB leaked at exit`）。
3. **标准导入样板函数**：在 `entry.gd`（或业务子脚本）中，优先加载打包后的 `lib/fu_sdk/v1.gd`，未找到时回退查找开发仓库的 `../../shared/sdk/fu_sdk/v1.gd`，随后调用 `.new()` 实例化门面对象：

```gdscript
extends RefCounted

# 打包发布态下，构建工具会自动将 SDK 放入插件根目录下的 lib/fu_sdk/v1.gd
const _SDK_PACKAGED_REL_PATH: String = "lib/fu_sdk/v1.gd"
# 本地源码开发态下，回退引用工作区共享目录中的 SDK
const _SDK_DEV_REL_PATH: String = "../../shared/sdk/fu_sdk/v1.gd"


## 动态定位并加载 fu_sdk 门面脚本对象（兼容打包运行态与本地开发态）
func _load_sdk_script() -> Script:
	# 获取当前 entry.gd 脚本自身的物理路径
	var self_script := get_script() as Script
	if self_script == null or self_script.resource_path.is_empty():
		return null
	# 提取当前脚本所在的文件夹路径（split("::")[0] 用于安全剥离可能存在的子资源后缀）
	var base_dir: String = self_script.resource_path.split("::")[0].get_base_dir()

	# 1. 优先尝试加载打包后内嵌在插件包内的 SDK
	var packaged_path: String = base_dir.path_join(_SDK_PACKAGED_REL_PATH)
	if FileAccess.file_exists(packaged_path) or ResourceLoader.exists(packaged_path):
		return load(packaged_path) as Script

	# 2. 若未打包，回退加载工作区 shared/sdk/ 目录下的 SDK
	var dev_path: String = base_dir.path_join(_SDK_DEV_REL_PATH).simplify_path()
	if FileAccess.file_exists(dev_path) or ResourceLoader.exists(dev_path):
		return load(dev_path) as Script

	return null


## 创建并返回 FuSdk 门面实例；加载失败时返回 null
func _create_sdk() -> RefCounted:
	var sdk_script: Script = _load_sdk_script()
	if sdk_script == null:
		return null
	return sdk_script.new()
```

拿到 `sdk` 实例后，即可通过工厂方法按需获取核心构建、日志治理与扩展能力（完整签名详见 [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session)）：

* `var session = sdk.create_session(host, options)`：创建导入会话上下文（内含默认绑定的 `LogBus`）。
* `var builder = sdk.create_world_builder(session, 150.0)`：创建世界构建器并自动初始化空白世界。
* `var logger = sdk.create_logger(options)` / `var registry = sdk.create_module_registry(logger, session)`：按需独立创建日志总线或模块治理注册表（日常插件通常直接复用 `session.get_logger()` 与 `builder.get_module_registry()`）。
* `var plugin_sdk = sdk.create_plugin_sdk(module_id, builder)`：按模块名或别名动态获取指定功能插件 SDK（推荐在已有 `builder` 时直接调用 `builder.simple_fog()` 等快捷方法）。
* `var pkg = sdk.create_package_source()` / `var pub = sdk.create_asset_publisher()` / `var lib_writer = sdk.create_entity_library_writer()` / `var snappy = sdk.create_snappy_codec()`：按需创建扩展 I/O 子模块。

### 2.2 入口脚本的两个生命周期函数（`entry.gd`）

插件入口脚本 `entry.gd` 必须声明 `extends RefCounted`，且**不要将业务数据缓存在类成员变量中跨阶段复用**（宿主在预检与正式导入时会分别在后台工作线程创建独立的实例）。入口脚本必须实现以下两个固定名称与签名的函数供客户端调用：

#### 1. 预检阶段钩子：`inspect_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary`

* **调用时机**：用户在客户端选定待导入文件后、正式开始转换前调用。客户端根据该函数返回的统计摘要弹出“导入确认面板”（展示地图数、墙体数、角色数及预计需下载的网络图片列表）。
* **输入参数**：
  * `path` (`String`)：用户选中的本地源文件的完整磁盘路径。
  * `options` (`Dictionary`)：当前用户在插件设置面板保存的配置键值对字典（对应 `plugin.json` 中的 `settings`）。
  * `host` (`RefCounted`)：宿主客户端传入的桥接回调对象，直接传给 `sdk.create_session(host, options)` 即可，无需手动直接操作。
* **职责与返回值**：快速校验源文件格式是否合法、统计各类元素数量及需要下载的 `http/https` 图片 URL，最后直接返回 `session.ok_inspect(...)`（成功）、`session.err_cancelled()`（用户取消）或 `session.err_failed(reason)`（文件损坏或格式不符）。

#### 2. 正式导入钩子：`prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary`

* **调用时机**：用户在导入确认面板点击“确认导入”后，由后台工作线程调用。
* **输入参数**：与 `inspect_import` 完全相同（`path`、`options`、`host`）。
* **推荐执行顺序**（对齐客户端流式画布预览机制与资源清理规范）：
  1. **初始化与模块治理声明**：创建 `session` 与 `builder`（检查 `builder.is_ready()`，若未就绪则返回 `builder.get_setup_result()`）。按需调用 `builder.set_enabled_modules(...)` 与 `builder.set_disabled_module_policy(...)` 声明启用模块集合。
  2. **可选：订阅日志事件**：若需通过 `logger.subscribe(func(entry): ...)` 收集实时诊断日志（参见仓库内置诊断示例 `mods/sdk-log-console/`），务必保留返回的 `sub_token`，并在函数**每一条提前返回路径与正常结束前**调用 `logger.unsubscribe(sub_token)`，防止闭包 `Callable` 捕获局部变量导致 `RefCounted` 对象在导入结束后残留泄漏。
  3. **阶段一（轻量几何与空间结构）**：按需创建场景、楼层与自定义图层，可选调用 `builder.begin_bounds_preview(total_items, bounds)` 开启预览，接着写入墙体、门窗、空气挖空、文字标签等轻量几何对象，随后调用 **`builder.finish_geometry_preview()`**。若该方法返回 `false`，说明用户已取消或宿主预览中止，清理订阅后立即返回 `session.err_cancelled()` 或 `session.err_failed(...)`。
  4. **阶段二（图片归档、实体与扩展模块）**：下载远端图片（`session.archive_remote_image`）或发布压缩包内本地图片（`AssetPublisher`），放置地图底图、角色棋子、物件贴图、视野、点光源、场景传送盒，或通过各分插件 SDK 写入规则与模块扩展数据。
  5. **收尾与输出世界结果**：取消日志订阅（若有），最后调用并返回 `builder.build_result(source_record_count, merged_wall_count)`。宿主收到返回字典后会自动校验数据结构、烘焙墙体碰撞并保存为 `.world` 存档。

> **上一页**：[快速上手：构建并导入完整 Demo](https://github.com/Penguin134/fuvtt-forge/wiki/Quickstart-and-Demo) · **下一页**：[门面、会话与公共工具 (`utils/`)](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session)
