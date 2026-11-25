# Fu vtt Mod 开发 SDK Wiki（`fu_sdk v1.3.0`）

> **适用版本基准**：Steam Playtest `v0.0.57–v0.0.62`（基准 `v0.0.60`） · 插件协议 `fus.session-plugin.v1`（`host_api = 1`） · 共享库 `fu_sdk v1.3.0`（6 层 / 35 个脚本）

欢迎查阅 **Fu vtt** 会话导入插件开发 Wiki。

你**无需事先学习 Godot 引擎或 C# 底层框架**即可开始开发插件：Fu vtt 的 Mod 脚本使用 **GDScript**（文件后缀 `.gd`，语法接近带类型注解的 Python）编写，打包与本地验证工具链基于零第三方依赖的 Python 3.10+ 标准库运行。如需查阅基础 GDScript 语法，可参考 Godot 官方文档（[中文文档](https://docs.godotengine.org/zh-cn/4.x/tutorials/scripting/gdscript/gdscript_basics.html) | [English Docs](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)）。

整套文档按 SDK 功能模块拆分，涵盖插件能力边界、世界空间与类型对照、`plugin.json` 清单与生命周期、带逐段注释的完整 Demo、公共工具集、日志与模块治理、核心世界构建器、18 个桌面/玩法分插件 SDK、扩展 I/O 子模块以及 CLI 工具与排错指南。

## Wiki 页面导航

| 页面 | 核心内容说明 | 推荐阅读时机 |
| :--- | :--- | :--- |
| [首页：概念映射与 API 速查](https://github.com/Penguin134/fuvtt-forge/wiki) | 开放能力边界、6 层 SDK 架构、世界空间层级、数据类型对照、全量目标索引表 | 第一次接触 Fu vtt 插件开发时必读 |
| [快速上手：构建并导入完整 Demo](https://github.com/Penguin134/fuvtt-forge/wiki/Quickstart-and-Demo) | 从配置环境、`init` 生成脚手架、定义输入 JSON、编写带注释代码到打包进游戏的端到端闭环 | 动手跑通第一个可进游戏的 Mod 时阅读 |
| [清单规范与生命周期](https://github.com/Penguin134/fuvtt-forge/wiki/Manifest-and-Lifecycle) | `plugin.json` 全部字段与校验规则、35 脚本 6 层内嵌加载协议、`inspect_import`/`prepare_import` 两阶段钩子 | 编写自定义配置面板与规划导入流程时查阅 |
| [门面、会话与公共工具 (`utils/`)](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) | `FuSdk` 工厂与标量清洗、`ImportSession` 配置/图片归档/预检返回构造、`utils/` 4 个叶子公共工具脚本 | 处理配置项、取消状态、深拷贝预算与严格校验时查阅 |
| [结构化日志 (`LogBus`) 与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry) | `LogBus` 环形缓冲与宿主 `100 / 7000` 安全警告上限、`ModuleRegistry` 33 个模块目录、`preserve`/`skip` 策略与探针 | 排查日志、配置可选模块启用范围与兼容策略时查阅 |
| [WorldBuilder 与五大核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) | `WorldBuilder` 初始化、楼层/图层、多场景、实体/障碍物、23 个快捷入口及 5 大核心模块 SDK | 编写核心地图、楼层图层、棋子与物理墙门时随时查表 |
| [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) | `scene_box`、`portal`、`grid_alignment`、`simple_fog`、`image_flip`、`drag_movement`、`drawing`、`areas`、`entity_notes` | 构建场景传送盒、迷雾视野光源、矢量绘板与区域触发时查阅 |
| [玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins) | `checklist`、`resource_pool`、`character_roster`、`backpack`、`follow`、`candidate_initiative`、`dice` 与 Playtest 阻塞模块 | 导入任务清单、资源条、背包、先攻表与规则数据时查阅 |
| [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) | `PackageSource`（ZIP/目录读取）、`AssetPublisher`（图片校验转码发布）、`EntityLibraryWriter`（全局素材库）、`SnappyCodec` | 导入复杂压缩包、本地贴图或写入全局生物库时查阅 |
| [CLI 工具全解、玩家安装与排错指南](https://github.com/Penguin134/fuvtt-forge/wiki/CLI-and-Troubleshooting) | `fuvtt_cli.py` 7 大命令参数详解、DM/玩家安装流程与常见错误码速查表 | 打包、热更新联调、无头验证或遇到报错时查阅 |

## 1. 概览与基础概念映射（零 Godot 基础前置说明）

### 1.1 当前插件系统定位、能力边界与 SDK 6 层架构

Fu vtt 当前处于 Steam Playtest 阶段（`v0.0.57–v0.0.62`）。现役客户端对第三方开发者开放的扩展形态为**离线会话导入插件（`fus.session-plugin.v1`，`host_api = 1`）**。

插件在后台工作线程中按需实例化运行：输入是用户在客户端选择的外部文件（如 `.json`、`.uvtt`、`.zip` 战役包等）与插件面板配置；输出是一份符合 Fu vtt 规范的内存世界数据结构（`fus.practice.world` v3），由客户端自动校验、烘焙物理碰撞并落盘为可多人联机的 `.world` 存档。

| 能力维度 | 当前版本已开放（可通过 SDK 实现） | 当前版本暂未开放 |
| :--- | :--- | :--- |
| 运行时机 | 在会话管理界面新建或导入战役时运行，生成标准联机存档 | 局内实时运行的玩法脚本、回合钩子或自定义网络 RPC |
| 空间与多场景 | 构建“世界 -> 场景（`<= 64`） -> 楼层（`<= 512`） -> 图层（单层 `<= 256` / 全局 `<= 4096`）”四级结构与跨场景传送盒 | 自定义底层图层类别或修改客户端渲染管线 |
| 地图、实体与视野 | 放置底图、角色棋子、静态物件、文字标签、图钉笔记、矢量绘图、迷雾视野、纯环境光源、传送门、区域层与图像翻转 | 自定义着色器特效或实时动画控制器 |
| 物理墙体与门窗 | 提交多边形轮廓（支持孔洞）或两点线段墙、门、窗、玻璃墙与空气挖空区，宿主自动烘焙碰撞与遮光裁剪 | 直接操作底层物理引擎节点 |
| 原生玩法模块状态 | 通过 23 个分插件 SDK 写入核心模块及可选/候选模块状态（`checklist`、`resource_pool`、`backpack`、`dice`、`drawing` 等） | 自定义角色卡界面、侧边栏面板或自由 UI 控件 |
| 模块治理与阻断兼容 | 通过 `ModuleRegistry` 管理 30 个目录模块 + 3 个候选模块（含 `v0.0.61–v0.0.62` 下标记为 `playtest_blocked` 的 `campaign_time` 与 `dnd_opportunity`），支持 `"preserve"` 与 `"skip"` 策略 | 在导入期绕过客户端对未启用或被阻断模块的运行态隔离 |
| 外部图片与素材库 | 去重下载 `http/https` 图片，校验并转码发布本地/ZIP 内图片为 `asset://`；向全局角色素材库注册生物模板 | 导入期读写游戏沙箱外的系统隐私目录 |
| 诊断日志与配额保护 | 通过 `LogBus` 收集结构化日志、订阅实时事件，并受 `world.modules` 三级体积配额保护 | 无限制写入超大二进制块（单模块 `<= 16 MiB`、模块总区 `<= 24 MiB`、整份世界 `<= 30 MiB`） |

**`fu_sdk v1.3.0` 六层架构（共 35 个 `.gd` 脚本，严格无环 DAG）**：

1. **门面层（`v1.gd`）**：提供 `FuSdk`、`ImportSession`、`WorldBuilder` 统一开发入口。
2. **宿主适配器层（`adapters/host_v1_adapter.gd`）**：封装 `host_api = 1` 契约校验、世界模板生成与组件/模块配额检查。
3. **结构化日志层（`logging/log_bus.gd`）**：提供 `LogBus` 分级环形日志缓冲与宿主安全警告转发（`100` 条 / `7000` 字符防淹没上限）。
4. **分插件与模块治理层（`plugins/module_registry.gd` + 23 个 `plugins/*.gd`）**：包含模块启用治理注册表 `ModuleRegistry`，以及 5 个核心功能 SDK（`feature_*`）、9 个地图/视觉/候选插件 SDK 与 9 个玩法/规则/Playtest 阻塞插件 SDK。
5. **扩展 I/O 子模块层（`modules/*.gd`，4 个脚本）**：`package_source.gd`、`asset_publisher.gd`、`entity_library_writer.gd`、`snappy.gd`（自包含实现，不依赖 `utils/`）。
6. **公共叶子工具层（`utils/*.gd`，4 个脚本）**：`dag_cloner.gd`、`bounded_cloner.gd`、`value_utils.gd`、`validation_utils.gd`，为上层提供零外部依赖的静态深拷贝、环检测、类型强转与标识校验能力。

### 1.2 世界空间层级、模块配额与坐标自动换算

通过 `fu_sdk` 构建跑团世界时，所有对象按以下层级与配额组织：

1. **世界（World）**：单次导入产出的顶层存档容器，由 `WorldBuilder` 维护，**整份世界序列化体积上限为 `30 MiB`**。扩展状态分区 `world.modules` 实施三级约束：**单个模块条目 `<= 16 MiB`、全部模块状态总和 `<= 24 MiB`、模块条目总数 `<= 128`**。
2. **场景（Scene，可选启用，上限 `64` 个）**：彼此独立的地图空间。每个场景至少包含 1 个楼层；不调用多场景接口时，客户端默认将所有楼层归入默认主场景。
3. **楼层（Floor，上限 `512` 层）**：同一场景内的垂直分层。初始化世界时自动创建 1 个初始楼层。
4. **图层（Layer，单楼层上限 `256` 个，全局上限 `4096` 个）**：新建楼层自动生成 `"map"`、`"entity"`、`"obstacle"` 三个基础图层，也可追加自定义权限图层（`"all"` / `"host"` / `"players"`）或 `"area"` 区域图层。
5. **实体与组件（Entity & Component）**：放置在图层上的底图、棋子、墙体、文字、光源或场景传送盒，均返回 32 位小写十六进制 `entity_id`。支持通过 `parked` / `manual` 状态将未启用或候选模块组件安全停放于实体中而不触发运行时报错。

**源坐标系与世界坐标系的换算规则**：

* Fu vtt 客户端内部固定以 **`64.0` 世界单位 = 1 个标准跑团方格（Cell）**。
* 在初始化 `WorldBuilder` 时传入源文件的每格单位数 `source_units_per_cell`（默认 `150.0`），SDK 内部自动计算缩放系数 `scale = 64.0 / source_units_per_cell`。
* 除少数明确标注以 `_world` 结尾或说明为世界单位的参数（如 `radius_world`、视野 `radius`、`footprint_radius`、`side_cells`）外，**所有位置与尺寸参数（以 `_src` 结尾，如 `center_src`、`size_src`、`p0_src`）均直接传入源文件的原始坐标与宽高**，SDK 会自动完成换算。

### 1.3 API 数据类型与通用编程语言对照表

阅读本 Wiki 的 GDScript 方法签名时，可按下表将引擎类型直接对应到通用编程概念：

| API 中的类型名 | 等价的通用编程概念 | 构造写法与使用说明 |
| :--- | :--- | :--- |
| `bool` / `int` / `float` / `String` | 布尔值、64 位有符号整数、双精度浮点数、UTF-8 字符串 | 字面量：`true`、`false`、`42`、`3.14`、`"文本"` |
| `StringName` | 驻留不可变字符串键（等价于带池化的内部 `str` 键） | 字面量：`&"key"`；与 `String` 可通过 `str(val)` 互转，部分严格校验仅接收 `String` 或 `StringName` |
| `Variant` | 动态任意类型（等价于 TypeScript `any` 或 Python `Any`） | 从外部 JSON 取值时建议使用 `FuSdk.coerce_*` 或 `ValueUtils` 做安全转换 |
| `Dictionary` | 键值哈希表 / JSON 对象（等价于 Python `dict` 或 JS `Object`） | 字面量：`{"key": "value"}`；安全取值：`dict.get("key", 默认值)` |
| `Array` / `Array[String]` | 动态数组 / 强类型字符串列表（等价于 Python `list`） | 字面量：`[1, 2, 3]`；长度 `arr.size()`；判空 `arr.is_empty()` |
| `Vector2` | 二维浮点向量 `(x, y)`，用于坐标或 `(宽, 高)` 尺寸 | 构造：`Vector2(100.0, 200.0)`；常量 `Vector2.ZERO`、 `Vector2.ONE`（X 向右为正，Y 向下为正） |
| `Rect2` | 二维矩形包围盒 `(左上角 x, 左上角 y, 宽, 高)` | 构造：`Rect2(0.0, 0.0, 1200.0, 800.0)` |
| `Transform2D` | 二维仿射变换矩阵（含 X/Y 基向量与平移原点 `origin`） | 常用于 `drawing` 模块文字变换，建议通过 `dr.make_text_transform(offset, rad, scale)` 构造；单位矩阵常量 `Transform2D.IDENTITY` |
| `Color` | RGBA 浮点颜色，各通道范围通常为 `0.0 ~ 1.0`（而非 `0 ~ 255`） | 构造：`Color(0.28, 0.65, 0.40)` 或 `Color(1.0, 0.5, 0.0, 0.8)`；常用常量：`Color.BLACK`、`Color.WHITE`、`Color.TRANSPARENT` |
| `PackedByteArray` | 紧凑原始二进制字节缓冲区（等价于 Python `bytes` / JS `Uint8Array`） | 获取长度：`bytes.size()`；UTF-8 解码：`bytes.get_string_from_utf8()` |
| `PackedVector2Array` | 紧凑型二维坐标数组 | 调用墙体/矢量绘图 API 时**无需手动构造**，直接传 `[[x1, y1], [x2, y2]]` 或 `[Vector2(...)]` 即可 |
| `PackedStringArray` / `PackedInt32Array` | 紧凑型字符串数组 / 32 位整数数组 | 常用于权限玩家列表或底层颜色/索引存储；可直接与普通 `Array` 相互构造，如 `PackedStringArray(["p1"])` |
| `Callable` | 一等函数引用或 Lambda 回调（等价于 Python `Callable` / JS 函数） | `LogBus.subscribe()` 接收单参数回调，如 `func(entry: Dictionary) -> void:`（使用后务必 `unsubscribe` 防止内存泄漏） |
| `RefCounted` | 带引用计数自动回收的普通对象基类 | 入口脚本 `entry.gd` 第一行固定声明 `extends RefCounted`；切勿与 `WorldBuilder` 相互持有强引用，以免形成引用环 |
| `Script` | 动态加载的脚本类定义对象 | 仅在动态加载 `v1.gd` 或子模块脚本时使用，业务代码直接调用 `.new()` 实例化 |

**在插件中读取本地文件与解析 JSON 的固定写法**（若输入源是 `.zip` 压缩包或目录，建议使用 [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) 中的 `PackageSource`）：

```gdscript
# 1. 读取磁盘文件全部字节并安全剥离可能存在的 UTF-8 BOM 头 (EF BB BF)
var raw_bytes: PackedByteArray = FileAccess.get_file_as_bytes(path)
if raw_bytes.size() >= 3 and raw_bytes[0] == 0xEF and raw_bytes[1] == 0xBB and raw_bytes[2] == 0xBF:
	raw_bytes = raw_bytes.slice(3)

# 2. 解码为 UTF-8 字符串并解析 JSON
var json_parser := JSON.new()
if json_parser.parse(raw_bytes.get_string_from_utf8()) == OK:
	var data: Variant = json_parser.data
```

## 2. 功能需求与 API 接口速查索引

在编写导入逻辑时，可按“想要实现什么目标”直接定位需要调用的类、方法及对应详细文档页面：

| 想要实现的目标 | 应当使用的类与 API 接口 | 详细文档页面 |
| :--- | :--- | :--- |
| 初始化会话上下文与世界构建器 | `sdk.create_session(host, options)`、`sdk.create_world_builder(session, source_units_per_cell)` | [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 安全清洗外部 JSON 脏数据与提取配置 | `sdk.coerce_bool/string/int/float(...)`、`session.sanitize_options(defaults)`、`session.get_*_option(...)` | [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 构造 `inspect_import` 预检返回与取消/失败结果 | `session.ok_inspect(...)`、`session.err_cancelled()`、`session.err_failed(reason)` | [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 下载远端网络图片为 `asset://` 引用 | `session.archive_remote_image(url, proxy)`、`session.validate_sprite_path(...)` | [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 使用高安全性有界深拷贝、十六进制校验与 BOM/NUL 清理 | `DagCloner`、`BoundedCloner`、`ValueUtils`、`ValidationUtils`（`fu_sdk/utils/`） | [门面、会话与公共工具](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) |
| 记录分级诊断日志、订阅日志事件并保护宿主警告上限 | `session.get_logger()` / `builder.get_logger()`、`LogBus.debug/info/warn/error`、`subscribe`/`unsubscribe` | [结构化日志与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry) |
| 声明启用的原生模块、处理未启用/阻塞模块的降级策略 | `builder.set_enabled_modules(...)`、`set_disabled_module_policy("preserve"\|"skip")`、`probe_feature_manager(...)`、`ModuleRegistry.check_and_warn(...)` | [结构化日志与模块治理](https://github.com/Penguin134/fuvtt-forge/wiki/API-Logging-and-Module-Registry) |
| 控制流式画布预览与查询已写入实体 | `builder.begin_bounds_preview(...)`、`finish_geometry_preview()`、`get_entity(...)`、`get_entity_count()`、`build_result(...)` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 管理楼层、权限图层及玩家楼层访问记录 | `builder.add_floor(...)`、`add_layer(...)`、`builder.floor_system()`、`builder.layer_stack()` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 管理多场景分区（最多 64 个）及场景默认视角 | `builder.configure_entry_scene(...)`、`add_scene(...)`、`set_scene_host_view(...)` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 放置底图、角色棋子、静态物件、文字及单位权限 | `builder.add_map_tile(...)`、`add_token(...)`、`add_object_sprite(...)`、`add_text_note(...)`、`builder.edit_mode()` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 创建多边形与两点线段墙体、门、窗、玻璃墙与空气挖空区 | `builder.add_wall/door/window/glass_wall/air_cutout(...)`、`add_segment_*`、`builder.obstacle_authoring()` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 批量写入全局角色素材库并自动校验预设组件可用性 | `builder.entity_library().register_entries(...)` / `register_presets(...)` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 挂载通用/停放组件或读写自定义 `world.modules` 扩展数据 | `attach_component(..., manual)`、`attach_parked_component(...)`、`set_module_state(...)`、`get_module_state(...)` | [WorldBuilder 与核心插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-WorldBuilder) |
| 放置场景传送盒、双向传送门与配置方格网格对齐 | `builder.scene_box()`、`builder.portal()`、`builder.grid_alignment()` | [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| 配置战争迷雾参数、棋子视野、环境点光源、图像翻转与拖拽移动 | `builder.simple_fog()`、`builder.image_flip()`、`builder.drag_movement()` | [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| 写入世界/实体矢量绘图、区域触发层与候选图钉笔记 | `builder.drawing()`、`builder.areas()`、`builder.entity_notes()` | [地图、迷雾光照与视觉插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Map-and-Visual-Plugins) |
| 导入任务清单宏、资源条、角色名册、背包、跟随与骰子配置 | `builder.checklist()`、`resource_pool()`、`character_roster()`、`backpack()`、`follow()`、`dice()` | [玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins) |
| 导入先攻战斗状态及 Playtest 阻断模块的兼容保存 | `builder.candidate_initiative()`、`builder.campaign_time()`、`builder.dnd_opportunity()` | [玩法、数值、角色与规则插件 SDK](https://github.com/Penguin134/fuvtt-forge/wiki/API-Gameplay-Plugins) |
| 读取 `.zip`/目录包、本地图片转码发布与 Snappy 解压 | `sdk.create_package_source()`、`create_asset_publisher()`、`create_entity_library_writer()`、`create_snappy_codec()` | [扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) |

> **下一步阅读**：[快速上手：构建并导入完整 Demo](https://github.com/Penguin134/fuvtt-forge/wiki/Quickstart-and-Demo)
