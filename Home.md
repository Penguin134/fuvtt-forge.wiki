# Fu vtt Mod 开发 SDK Wiki（`fu_sdk v1.3.0`）

> **适用版本基准**：Steam Playtest `v0.0.60` · 插件协议 `fus.session-plugin.v1`（`host_api = 1`） · 共享库 `fu_sdk v1.3.0`

欢迎查阅 **Fu vtt** 会话导入插件开发 Wiki。

Fu vtt 的 Mod 脚本使用 **GDScript**（文件后缀 `.gd`，语法风格接近带类型注解的 Python）编写；如需查阅基础语法，可参考 Godot 官方 GDScript 基础文档（[中文文档](https://docs.godotengine.org/zh-cn/4.x/tutorials/scripting/gdscript/gdscript_basics.html) | [English Docs](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)）。

整套文档提供了插件能力边界与空间概念映射、`plugin.json` 及各业务数据结构的完整字段释义、SDK 导入与初始化指引、带逐段注释的完整 Demo 构建教程，以及 `fu_sdk` 全量 API 的参数类型、用途说明与返回值参考手册。

## Wiki 页面导航

| 页面 | 核心内容说明 | 推荐阅读时机 |
| :--- | :--- | :--- |
| [首页：概念映射与 API 速查](https://github.com/Penguin134/fuvtt-forge/wiki) | 开放能力边界、世界四级空间结构、数据类型与通用语言对照、按目标查 API 索引表 | 第一次接触 Fu vtt 插件开发时必读 |
| [快速上手：构建并导入完整 Demo](https://github.com/Penguin134/fuvtt-forge/wiki/Quickstart-and-Demo) | 从配置环境、`init` 生成脚手架、定义输入 JSON、编写带注释代码到打包导入游戏的端到端闭环 | 动手跑通第一个可进游戏的 Mod 时阅读 |
| [清单规范与生命周期](https://github.com/Penguin134/fuvtt-forge/wiki/Manifest-and-Lifecycle) | `plugin.json` 全部字段与校验规则、如何动态导入 `fu_sdk`、`entry.gd` 两阶段钩子执行协议 | 编写自定义配置面板与规划导入流程时查阅 |
| [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) | `FuSdk` 工厂与类型清洗助手、`ImportSession` 配置读取/网络图片归档/预检返回字典构造器 | 处理配置项、取消状态、网络图片与预检统计时查阅 |
| [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) | 多场景、多楼层、权限图层、底图、棋子、多边形与线段墙门、视野光源、场景传送盒及模块数据持久化 | 编写核心地图与实体生成逻辑时随时查表 |
| [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) | `PackageSource`（读 ZIP/目录）、`AssetPublisher`（本地图片转码发布）、`EntityLibraryWriter`（写全局素材库）、`SnappyCodec` | 导入复杂压缩包、本地贴图或写入全局生物库时查阅 |
| [CLI 工具全解、玩家安装与排错指南](https://github.com/Penguin134/fuvtt-forge/wiki/CLI-and-Troubleshooting) | `fuvtt_cli.py` 7 大命令参数详解、DM/玩家安装流程与常见错误码速查表 | 打包、联调热更新、发布或遇到报错时查阅 |

## 1. 概览与基础概念映射（零 Godot 基础前置说明）

### 1.1 当前插件系统定位与能力边界

Fu vtt 当前处于 Steam Playtest 阶段。现役客户端对第三方开发者开放的扩展形态为**离线会话导入插件（`fus.session-plugin.v1`）**。

插件在后台工作线程中按需实例化运行：它的输入是用户在客户端中选择的外部文件（如自定义 `.json`、`.uvtt`、`.zip` 战役包等）与插件面板配置项；它的输出是一份符合 Fu vtt 规范的内存世界数据结构（由客户端自动校验、烘焙物理碰撞并落盘为可多人联机的 `.world` 存档）。

| 能力维度 | 当前版本已开放（可通过 SDK 实现） | 当前版本暂未开放 | 
| ----- | ----- | ----- | 
| 运行时机 | 在会话管理界面新建/导入战役时运行，生成标准联机存档 | 局内实时运行的玩法脚本、回合钩子或自定义网络 RPC | 
| 空间与多场景 | 构建“世界 -> 场景（最多 64 个） -> 楼层（最多 512 层） -> 图层（最多 4096 个）”四级空间结构，以及跨场景传送盒（Scene Box） | 自定义底层图层类别或修改客户端渲染管线 | 
| 地图、实体与视野 | 放置地图底图、可操控角色棋子（Token）、静态道具、文字标签、图钉笔记、矢量绘图、迷雾视野、不可见环境光源与配对传送门 | 自定义着色器特效或实时动画控制器 | 
| 物理墙体与门窗 | 提交多边形轮廓或两点线段形式的实心墙、门、窗、透明玻璃墙与空气挖空区，宿主自动生成碰撞体与遮光裁剪 | 直接操作底层物理引擎节点 | 
| 外部图片与素材库 | 自动去重下载 `http/https` 远端图片，或校验/转码本地压缩包内图片并发布为共享 `asset://` 资源；向全局角色素材库注册生物模板 | 导入期直接读写游戏沙箱外的任意系统隐私目录 | 
| 配置 UI 与扩展数据 | 在 `plugin.json` 中声明布尔开关与文本输入框；向存档写入受配额保护的自定义模块纯数据字典 | 自定义角色卡界面、侧边栏面板或骰子修饰器 UI | 

### 1.2 世界空间层级与坐标自动换算

通过 `fu_sdk` 构建一个跑团世界时，所有对象按照以下层级组织：

1. **世界（World）**：单次导入产出的顶层存档容器，由 `WorldBuilder` 负责维护，总序列化体积上限为 `30 MiB`。

2. **场景（Scene，可选启用，上限 64 个）**：彼此独立的地图空间（例如“城镇广场”、“橡木酒馆”、“地下墓穴”）。每个场景拥有至少 1 个楼层；若插件不调用任何多场景接口，客户端默认将所有楼层归入单一的默认主场景。

3. **楼层（Floor，上限 512 层）**：同一场景内的垂直分层（例如“酒馆一楼”、“酒馆二楼”）。初始化世界时会自动创建 1 个初始楼层。

4. **图层（Layer，单楼层上限 256 个，全局上限 4096 个）**：每个楼层创建时默认自动生成 3 个基础图层——底图层（`"map"`）、实体层（`"entity"`）与障碍物层（`"obstacle"`）。开发者也可调用 `add_layer()` 追加自定义图层（例如仅主持人可见的 `"host"` 暗层或区域层 `"area"`）。

5. **实体与组件（Entity & Component）**：放置在具体图层上的底图、棋子、墙体、文字、光源或场景传送盒。每个实体创建后会返回一个 32 位十六进制字符串形式的 `entity_id`，后续凭该 ID 即可为其挂载视野、光源、传送门等附加能力。

**源坐标系与世界坐标系的换算规则**：

* Fu vtt 客户端内部固定以 **`64.0` 世界单位 = 1 个标准跑团方格（Cell）**。

* 外部地图工具导出的源文件往往有不同的网格像素标准（例如每格 `100` 像素、`140` 像素或 `150` 像素）。

* 在初始化 `WorldBuilder` 时传入源文件的每格单位数 `source_units_per_cell`（默认 `150.0`），SDK 内部会自动计算缩放系数 `scale = 64.0 / source_units_per_cell`。

* 除极少数明确标注以 `_world` 结尾的参数（如纯光源照射半径 `radius_world`）外，**`WorldBuilder` 所有位置与尺寸参数（以 `_src` 结尾，如 `center_src`、`size_src`、`p0_src`）均直接传入源文件的原始坐标与宽高**，SDK 会在底层自动完成坐标缩放，无需手动换算。

### 1.3 API 数据类型与通用编程语言对照表

Fu vtt 插件脚本使用 `.gd`（GDScript，语法结构接近带类型注解的 Python）。阅读 API 签名时，只需参考下表即可将引擎特有类型直接对应到熟悉的通用编程概念，无需事先学习 Godot 引擎架构：

| API 中的类型名 | 等价的通用编程概念 | 构造写法与使用说明 | 
| ----- | ----- | ----- | 
| `bool` / `int` / `float` / `String` | 基础布尔值、64 位有符号整数、双精度浮点数、UTF-8 字符串 | 字面量写法：`true`、`false`、`42`、`3.14`、`"文本"` | 
| `Variant` | 动态任意类型（等价于 TypeScript 的 `any` 或 Python 的 `Any`） | 可接收任意类型的值；从外部 JSON 读取动态值时建议使用 SDK 的 `coerce_*` 方法做安全类型转换 | 
| `Dictionary` | 键值哈希表 / JSON 对象（等价于 Python `dict` 或 JS `Object`） | 字面量写法：`{"key": "value", "count": 1}`；安全取值：`dict.get("key", 默认值)` | 
| `Array` / `Array[String]` | 动态数组 / 字符串列表（等价于 Python `list`） | 字面量写法：`[1, 2, 3]`；获取元素个数：`arr.size()`；判断是否为空：`arr.is_empty()` | 
| `Vector2` | 二维浮点向量，用于表示 `(x, y)` 坐标或 `(宽, 高)` 尺寸 | 构造写法：`Vector2(100.0, 200.0)`；常用内置常量：`Vector2.ZERO` 即 `(0, 0)`，`Vector2.ONE` 即 `(1, 1)`（X 轴向右为正，Y 轴向下为正） | 
| `Rect2` | 二维矩形包围盒，表示 `(左上角 x, 左上角 y, 宽度, 高度)` | 构造写法：`Rect2(0.0, 0.0, 1200.0, 800.0)` 或 `Rect2(Vector2(0, 0), Vector2(1200, 800))` | 
| `Color` | RGBA 浮点颜色对象，各通道取值范围均为 `0.0 ~ 1.0`（而非 `0 ~ 255`） | 构造写法：`Color(0.28, 0.65, 0.40)`（默认不透明 `a = 1.0`）或带透明度 `Color(1.0, 0.5, 0.0, 0.8)`；全透明常量：`Color.TRANSPARENT` | 
| `PackedByteArray` | 原始二进制字节缓冲区（等价于 Python `bytes` 或 JS `Uint8Array`） | 获取长度：`bytes.size()`；按 UTF-8 转字符串：`bytes.get_string_from_utf8()` | 
| `PackedVector2Array` | 紧凑型二维坐标数组 | 在调用墙体或矢量绘图 API 时**无需手动构造此类型**，直接传入普通二维数组 `[[x1, y1], [x2, y2], ...]` 或 `[Vector2(...), ...]`，SDK 会自动转换 | 
| `RefCounted` | 带引用计数自动内存回收的普通对象基类（类似普通 `Object`） | 入口文件 `entry.gd` 第一行固定声明 `extends RefCounted` 即可；每次导入完成后由宿主自动销毁实例 | 
| `Script` | 动态加载的代码模块对象 | 仅在入口脚本的固定 SDK 加载模板函数中使用，业务代码无需操作 | 

**在插件中读取本地文件与解析 JSON 的固定写法**（若输入源是 `.zip` 压缩包或文件夹包，可直接使用 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) 中的 `PackageSource` 代替）：

```gdscript
# 1. 读取磁盘文件全部字节（path 为宿主传入的源文件路径）
var raw_bytes: PackedByteArray = FileAccess.get_file_as_bytes(path)

# 2. 将 UTF-8 字节解码为字符串，并解析为 Dictionary 或 Array
var json_parser := JSON.new()
if json_parser.parse(raw_bytes.get_string_from_utf8()) == OK:
	var data: Variant = json_parser.data # 若 JSON 顶层是对象，则 data 为 Dictionary
```

## 2. 功能需求与 API 接口速查索引

在编写导入逻辑时，可按下表直接根据“想要实现什么目标”定位应当调用的接口及详细文档页面：

| 想要实现的目标 | 应当使用的类与 API 接口 | 详细文档页面 |
| :--- | :--- | :--- |
| 初始化会话上下文与世界构建器 | `sdk.create_session(host, options)`、`sdk.create_world_builder(session, source_units_per_cell)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 安全清洗外部 JSON 中的脏数据（防止 `null` 变 `"Null"` 或数值溢出） | `sdk.coerce_bool(...)`、`sdk.coerce_string(...)`、`sdk.coerce_int(...)`、`sdk.coerce_float(...)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 读取用户在客户端插件面板中填写的配置项 | `session.get_bool_option(...)`、`session.get_string_option(...)`、`session.sanitize_options(...)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 检查用户是否中途取消导入、更新界面进度文字或记录非致命警告 | `session.is_cancelled()`、`session.report_progress(msg)`、`session.add_warning(msg)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 构造 `inspect_import` 阶段的预检结果、取消结果或失败报错结果 | `session.ok_inspect(...)`、`session.err_cancelled()`、`session.err_failed(reason)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 下载网络图片（`http://` / `https://`）并归档为合法 `asset://` 贴图路径 | `session.archive_remote_image(url, proxy)` | [核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 校验并发布本地文件夹或 `.zip` 压缩包内的图片（含 BMP/SVG 自动转 PNG） | `sdk.create_asset_publisher()` -> `publish_from_source(...)` / `publish_bytes(...)` | [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) |
| 统一打开并读取 `.zip` 压缩包或解压后的文件夹内容 | `sdk.create_package_source()` -> `open_package(...)` / `read_text(...)` / `read_bytes(...)` | [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) |
| 解压 Snappy 压缩格式数据块（如外部 VTT 的 LevelDB 数据库块） | `sdk.create_snappy_codec()` -> `decompress(src)` | [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) |
| 控制导入过程中的客户端流式画布预览（先几何轮廓、后贴图实体） | `builder.begin_bounds_preview(total, bounds)`、`builder.finish_geometry_preview()` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 在同一张地图中新增楼层、切换当前写入楼层或重命名默认一楼 | `builder.add_floor(...)`、`builder.set_active_floor(...)`、`builder.rename_floor(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 创建自定义权限图层（例如仅主持人可见的 DM 暗层） | `builder.add_layer(name, kind, "host", floor_uid)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 创建多个独立场景（如城镇、酒馆、地下城）并配置初始入口场景 | `builder.configure_entry_scene(...)`、`builder.add_scene(...)`、`builder.set_active_scene(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 铺设地图背景底图或摆放不可作为单位选中的普通装饰贴图 | `builder.add_map_tile(...)`、`builder.add_object_sprite(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 放置可交互角色/怪物棋子（Token）并指定玩家操控权限 | `builder.add_token(..., permission_state)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 放置地图文字注释、悬停展开的世界图钉笔记或自定义矢量多边形/折线 | `builder.add_text_note(...)`、`builder.add_text_pin(...)`、`builder.add_vector_drawing(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 用闭合多边形坐标（支持带内部孔洞）创建墙体、门、窗、玻璃墙或挖空区 | `builder.add_wall(...)`、`add_door(...)`、`add_window(...)`、`add_glass_wall(...)`、`add_air_cutout(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 用起点与终点两点线段创建墙体、门、窗或玻璃墙（自动按厚度挤出矩形） | `builder.add_segment_wall(...)`、`add_segment_door(...)`、`add_segment_window(...)`、`add_segment_glass_wall(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 为棋子挂载战争迷雾视野、创建无贴图纯环境点光源或创建配对传送门 | `builder.attach_simple_vision(...)`、`builder.add_point_light(...)`、`builder.attach_portal(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 在地图上放置点击可切换场景的“场景传送盒（Scene Box）” | `builder.add_scene_box(...)` 或 `builder.attach_scene_box(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 配置桌面方格网格尺寸、偏移、线条颜色与磁吸开关 | `builder.configure_grid_alignment(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 将自定义 TRPG 规则数据（如角色属性卡摘要）安全持久化到世界存档 | `builder.sanitize_module_data(...)` -> `can_fit_module_state(...)` -> `set_module_state(...)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 将导入的生物/NPC 同步注册进客户端全局角色素材库供其他战役复用 | `sdk.create_entity_library_writer()` -> `register_entries(...)` | [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) |
| 完成世界构建并生成 `prepare_import` 所需的标准返回字典 | `builder.build_result(source_record_count, merged_wall_count)` | [核心 API（二）：WorldBuilder 世界构建](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |

> **下一步阅读**：[快速上手：初始化、编写并构建一个完整 Demo](https://github.com/Penguin134/fuvtt-forge/wiki/Quickstart-and-Demo)
