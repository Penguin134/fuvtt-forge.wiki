# Fu vtt Mod 开发 SDK Wiki（`fu_sdk v1.3.0` + `fu_runtime v2.0.0`）

> **适用版本基准**：Steam Playtest `v0.0.65`（向下兼容 `v0.0.57–v0.0.62`） · 支持三类插件协议：**`fus.session-plugin.v1`**（局外会话导入）、**`fus.desktop-module.v1`**（局内纯本机表现）与 **`fus.plugin.v2`**（局内联机世界扩展） · 共享库 `fu_sdk v1.3.0` & `fu_runtime v2.0.0`

欢迎查阅 **Fu vtt** 双模 Mod 开发 Wiki。

> “双模” 是指 SDK 同时涵盖**局外模块 API**（`fu_sdk`，在进入跑团世界前的会话管理页将外部地图或战役文件导入为 `.world` 存档）与**局内模块 API**（`fu_runtime`，进入跑团桌面世界后实时运行本机表现模块或联机世界扩展）。

开发纯 `.zip` 形式的局外导入插件（`fus.session-plugin.v1`）或纯本机桌面表现模块（`fus.desktop-module.v1`），你**无需事先学习 C# 宿主源码或安装重型编译环境**：Mod 脚本使用 **GDScript**（`.gd`，语法接近带类型注解的 Python）编写，打包与热更新工具链基于零第三方依赖的 Python 3.10+ 标准库运行（仅构建带 `content.pck` 的 `fus.plugin.v2` 世界插件或运行 `verify-host` 无头验证时，需要配置本机 Godot 4.8-beta1 Mono 控制台可执行文件）。如需查阅基础 GDScript 语法，可参考 Godot 官方文档（[中文文档](https://docs.godotengine.org/zh-cn/4.x/tutorials/scripting/gdscript/gdscript_basics.html) | [English Docs](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)）。

## Wiki 页面导航

| 页面 | 核心内容说明 | 推荐阅读时机 |
| :--- | :--- | :--- |
| [首页：能力边界与全局 API 索引](Home) | 协议能力对照、世界空间层级、数据类型对照、全量目标索引表 | 第一次接触 Fu vtt 插件开发 |
| [Getting-Started：架构与核心对象总览](Getting-Started) | 局外导入 vs 局内模块选型、`fu_sdk` / `fu_runtime` 对象关系图、骨架 | 写第一行代码前花 5 分钟熟悉整体框架 |
| [局外导入 Demo：`fus.session-plugin.v1`](Quickstart-and-Demo) | 从 `init` 生成mod基础模板、定义输入 JSON、编写带注释 `entry.gd` 到导入游戏的端到端闭环 | 开发地图/战役导入器（`.zip`）时阅读 |
| [局内模块上手与模板：`desktop-module` / `world-plugin`](In-World-Quickstart-and-Templates) | 基于 `_template-desktop-module` 与 `_template-world-plugin` 从零跑通 `.zip` 桌面表现与 `.fup` 世界扩展 | 开发桌面 HUD、覆盖层、组件或联机扩展时阅读 |
| [清单规范与生命周期](Manifest-and-Lifecycle) | `fus.session-plugin.v1` / `fus.desktop-module.v1` / `fus.plugin.v2` 清单字段、`.fup` 校验与局外局内模块的生命周期 | 配置 `plugin.json`、依赖、混合模式与包安全限制时查阅 |
| [局内桌面与运行时 API (`fu_runtime`)](API-Runtime-Desktop-Modules) | `v2.gd` 运行时入口、`DesktopApiHelper`（26 方法）、`HookHelper`（61 内置 + 自定义事件）、`world.overlays` 与 `mount_node` | 编写局内事件监听、生命查询或画布覆层时查阅 |
| [世界插件、自定义组件与联机同步 API (`fu_runtime`)](API-World-Plugins-and-Sync) | `CompBase` 与 `public_state`、`EntityComponentPage` 撤销、`WorldModuleState` 三阶段持久化、`network.*` 与桌面 UI 槽位 | 编写 `fus.plugin.v2` 组件、同步与面板时查阅 |
| [SDK 入口 (`FuSdk`) 与导入会话 (`ImportSession`)](API-Facade-and-Session) | `FuSdk` 入口与标量清洗、`ImportSession` 配置读取/图片归档/预检返回构造 | 编写 `fus.session-plugin.v1` 导入脚本时查阅 |
| [WorldBuilder 与五大核心插件 SDK](API-WorldBuilder) | `WorldBuilder` 初始化、楼层/图层、多场景、实体/多边形墙门与 5 大核心模块 SDK | 编写局外导入地图、棋子与物理墙门时查表 |
| [扩展子模块 API](API-Extension-Modules) | `PackageSource`（ZIP/目录读取）、`AssetPublisher`（图片校验转码发布）、`EntityLibraryWriter`、`SnappyCodec` | 导入复杂压缩包、本地贴图或写入全局生物库时查阅 |
| [地图、迷雾光照与视觉插件 SDK](API-Map-and-Visual-Plugins) | `scene_box`、`portal`、`grid_alignment`、`simple_fog`、`image_flip`、`drag_movement`、`drawing`、`areas`、`entity_notes` | 在导入器中配置传送盒、迷雾、绘板与区域时查阅 |
| [玩法、数值、角色与规则插件 SDK](API-Gameplay-Plugins) | `checklist`、`resource_pool`、`character_roster`、`backpack`、`follow`、`candidate_initiative`、`dice` 与阻塞模块 | 在导入器中写入任务清单、背包与先攻数据时查阅 |
| [结构化日志 (`LogBus`) 与模块注册表 (`ModuleRegistry`)](API-Logging-and-Module-Registry) | `LogBus` 环形缓冲与宿主 `100 / 7000` 警告上限、`ModuleRegistry` 模块目录与 `"preserve"`/`"skip"` 策略 | 在局外或局内插件中审计日志与模块状态时查阅 |
| [CLI 工具指南、安装流程与排错速查表](CLI-and-Troubleshooting) | `fuvtt_cli.py` 命令行用法（含 `--mode` / `.fup` / `--fus-repo`）、安装流程与双模错误码速查表 | 打包、热更新联调、无头验证或遇到报错时查阅 |
| [进阶附录：双模 SDK 内部架构与 utils 安全原语](Advanced-SDK-Internals-and-Utils) | `fu_sdk` 6 层架构、`fu_runtime v2.0.0` 零重复复用架构与 `utils/*.gd` 静态工具全量参考 | 需理解内部相对加载或复用同款校验/深拷贝原语时查阅 |

## 1. 概览与基础概念映射

### 1.1 三协议定位与能力边界对比（`v0.0.65`）

Fu vtt 现役客户端同时支持以下三类外部扩展协议，开发者可按目标能力自由选用（亦可在 `fus.plugin.v2` 中可选携带 `import_extensions` + `entry` 实现混合扩展）：

| 能力维度 | `fus.session-plugin.v1`（局外导入） | `fus.desktop-module.v1`（局内本机） | `fus.plugin.v2`（局内联机世界） |
| :--- | :--- | :--- | :--- |
| **运行与安装形态** | `.zip`；会话页后台线程 `RefCounted` 瞬态运行并产出 `.world` | 纯 `.zip` 直挂；进桌运行 `ExtensionBase`，需设置 `local_only: true` | `.fup`（`content.pck` + `SHA256SUMS.txt`）；进桌运行 `ExtensionBase` |
| **空间、地图与实体导入** | 通过 `WorldBuilder` 构建多场景（`<=64`）、楼层（`<=512`）、图层与自动烘焙墙门 | 不直接产出 `.world` 存档，通过 `desktop_api` 查询当前场景与棋子 | 可操作 `BoardToken` / `CompBase` 并接入 `EditModeController` 撤销栈 |
| **`desktop_api` 与 `HookBus`** | 无（运行于会话页，未进入桌面世界） | **完整开放**：26 个 `desktop_api` 方法 + 61 内置 & `ext.*`/`mod.*` 钩子 | **完整开放**：同左，并可结合信号驱动场景标记与面板刷新 |
| **画布覆盖层与桌面 UI 槽位** | 不在桌面挂载运行时 UI（调试输出至 `host.report`/`host.warn`） | 支持 `world.overlays` 与 `mount_node` 本地 HUD；不启用 `network.*` | 支持 `world.overlays`、`mount_node` 与全部 `ui.*`（侧栏/设置/模式栏/动作） |
| **组件、持久化与多人联机** | 支持静态写入 `parked` 组件与 `world.modules`；普通联机玩家免装插件 | **仅限本机隔离运行**：`network_version: 0`，不支持注册 `network.*` 槽位 | 支持 `CompBase`、`public_state` 脱敏、`WorldModuleState`（`16/24 MiB`）与 `network.actions`/`projections` |
| **当前仍受限能力** | 不支持原生二进制（`.dll`/`.exe`/`.gdextension`）与局内全局 `class_name`；不提供 `FILE_MODE_OPEN_DIR` | 同左（不支持二进制与全局 `class_name`，注册 `network.*` 返回 `local_only_network_disabled`） | 不支持原生二进制与全局 `class_name`；不开放自定义 C# / 原生渲染管线替换 |

> **Zero-Dependency 打包说明**：执行 `fuvtt_cli.py build` 时，CLI 会自动把所需 SDK（局外模式注入 `lib/fu_sdk/`；局内模式按 `runtime_manifest.json` 注入 `<ns_root>/lib/{fu_runtime,fu_sdk}/`）打入归档，终端玩家无需安装任何开发工具。

### 1.2 世界空间层级、模块配额与坐标自动换算

通过 `fu_sdk` 构建跑团世界或通过 `fu_runtime` 读取桌面信息时，所有对象按以下层级与配额组织：

1. **世界（World）**：单份 `.world` 存档容器，序列化体积安全上限 **`30 MiB`**。模块数据分区 `world.modules` 实施三级约束：**单个模块条目 `<= 16 MiB`、全部模块状态总和 `<= 24 MiB`、模块条目总数 `<= 128`**，纯数据递归深度 `<= 32`。
2. **场景（Scene，上限 `64` 个）**：彼此独立的地图空间；不调用多场景接口时，客户端默认归入默认主场景。
3. **楼层（Floor，上限 `512` 层）**：同一场景内的垂直分层。
4. **图层（Layer，单楼层上限 `256` 个，全局上限 `4096` 个）**：新建楼层自动生成 `"map"`、`"entity"`、`"obstacle"` 三基础图层，也可追加 `"all"` / `"host"` / `"players"` 权限图层或 `"area"` 区域图层。
5. **实体与组件（Entity & Component）**：放置在图层上的底图、棋子、墙体、文字、光源或场景传送盒，均带 32 位小写十六进制 ID。局内 `fus.plugin.v2` 可注册 `comp_<plugin_id>__<name>.gd` 自定义组件并实现 `public_state(state, peer)` 联机披露过滤。

**源坐标系与世界坐标系的换算规则**：
* Fu vtt 客户端内部固定以 **`64.0` 世界单位 = 1 个标准跑团方格（Cell）**（局内通过 `api.world_units_per_cell()` 读取，屏幕/世界坐标互转用 `screen_to_world()` / `world_to_screen()`）。
* 局外导入初始化 `WorldBuilder` 时传入源文件的 `source_units_per_cell`（默认 `150.0`），SDK 自动按 `64.0 / source_units_per_cell` 缩放 `_src` 参数。

### 1.3 API 数据类型与通用编程语言对照表

| API 中的类型名 | 等价的通用编程概念 | 构造写法与使用说明 |
| :--- | :--- | :--- |
| `bool` / `int` / `float` / `String` | 布尔值、64 位整数、双精度浮点、UTF-8 字符串 | 字面量：`true`、`42`、`3.14`、`"文本"` |
| `StringName` | 驻留不可变字符串键 | 字面量：`&"dice.rolled"`；与 `String` 可通过 `str()` / `StringName()` 互转 |
| `Variant` | 动态任意类型（类似 Python `Any` / TS `any`） | 外部 JSON 取值建议用 `sdk.coerce_*` 或 `runtime.coerce_*` 安全转换 |
| `Dictionary` | 键值哈希表 / JSON 对象 | 安全取值：`dict.get("key", 默认值)`。**注意：`{"ok": false}` 在 `if res:` 中为真，必须写 `if bool(res.get("ok", false)):`** |
| `Array` / `Array[BoardToken]` | 动态数组 / 强类型对象数组 | 动态 `.call()` 调用宿主 `EditModeController` 时必须显式构造强类型 `Array[BoardToken]` / `Array[Dictionary]` |
| `Vector2` / `Rect2` / `Transform2D` | 二维向量 / 包围盒 / 仿射矩阵 | `Vector2(x, y)`、`Rect2(x, y, w, h)`、`Transform2D.IDENTITY` |
| `Color` | RGBA 浮点颜色（各通道 `0.0 ~ 1.0`） | `Color(0.28, 0.65, 0.40, 1.0)`；`Color.BLACK`、`Color.WHITE` |
| `PackedByteArray` / `Packed*Array` | 紧凑原始字节/向量/字符串数组 | 墙体接口直接传普通坐标数组即可；`PackedStringArray(["unit_trait"])` 用于组件标签 |
| `Callable` | 一等函数引用或 Lambda 回调 | 用于 `LogBus.subscribe`、`HookHelper.subscribe` 与 UI 槽位回调；注意参数个数匹配及退出前清理 |
| `RefCounted` / `WeakRef` / `Script` | 自动引用计数对象 / 弱引用 / 动态加载脚本类 | `fu_sdk` 与 `fu_runtime` 所有助手实例统一注解为 `RefCounted`；反向持有提供方或宿主请使用 `weakref()` |
| `ExtensionBase` / `ExtensionContext` | 局内模块场景基类（继承 `Node2D`）/ 注册上下文 | 局内入口主场景根脚本声明 `extends ExtensionBase`，通过 `_on_register(context)` 接入宿主 |
| `CompBase` / `EntityComponentPage` | 自定义实体组件基类 / 右侧属性检查页基类 | `fus.plugin.v2` 组件继承 `CompBase`，属性页继承 `EntityComponentPage` 接入撤销栈 |
| `Node` / `Node2D` / `Control` / `CanvasLayer` / `PackedScene` | 引擎节点、2D 画布节点、UI 控件、独立图层与预制场景 | `world.overlays` 使用 `Node2D`/`CanvasItem`，`ui.desktop_panels` 根节点必须为 `Control`，`mount_node` 常挂载 `CanvasLayer` |

## 2. 功能需求与 API 接口速查索引

| 想要实现的目标 | 应当使用的类与 API 接口 | 详细文档页面 |
| :--- | :--- | :--- |
| 选择局外导入 vs 局内本机 vs 局内联机路线 | `fus.session-plugin.v1` / `fus.desktop-module.v1` / `fus.plugin.v2` | [Getting-Started：架构与核心对象总览](Getting-Started) |
| 从零搭建局内桌面表现或联机世界模块 | `mods/_template-desktop-module/`、`mods/_template-world-plugin/`、`fu_runtime/v2.gd` | [局内模块上手与模板解析](In-World-Quickstart-and-Templates) |
| 查询桌内权限、坐标转换、棋子生命（含脱敏）与 GM 存档 | `DesktopApiHelper`（`is_gm`、`read_entity_vitals`、`is_vitals_masked`、`read_saved_module_entry`） | [局内桌面表现与运行时 API](API-Runtime-Desktop-Modules) |
| 订阅 61 个内置战局事件或派发自定义 `mod.*`/`ext.*` 事件 | `HookHelper`（`subscribe`、`build_custom_hook_id`、`emit_custom`） | [局内桌面表现与运行时 API](API-Runtime-Desktop-Modules) |
| 在世界图层绘制覆盖特效或挂载本地 HUD 横幅 | `SlotHelper`（`register_world_overlay`、`mount_node`） | [局内桌面表现与运行时 API](API-Runtime-Desktop-Modules) |
| 注册自定义 `CompBase` 组件并实现 `public_state` 脱敏 | `CompHelper`（`register_component`、`build_public_state`、`is_pure_data`） | [世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync) |
| 编写可撤销属性检查页与三阶段持久化状态 | `EntityComponentPage`、`NetworkHelper`（`prepare_three_phase_state`、`clone_state_isolated`） | [世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync) |
| 注册联机动作/投影通道与侧栏、设置页、模式栏、动作轮盘 | `NetworkHelper.register_network_*`、`SlotHelper.register_desktop_panel/mode_bar/entity_action` | [世界插件、自定义组件与联机同步 API](API-World-Plugins-and-Sync) |
| 局外导入初始化、脏数据清洗与预检返回构造 | `sdk.create_session`、`sdk.create_world_builder`、`session.ok_inspect` | [SDK 入口与导入会话](API-Facade-and-Session) |
| 构建局外多场景、楼层、图层、棋子与多边形/线段墙门 | `WorldBuilder`、`add_scene`、`add_segment_wall`、`add_scene_box` | [WorldBuilder 与核心插件 SDK](API-WorldBuilder) |
| 写入局外迷雾、绘板、区域、背包、资源条与先攻数据 | `builder.simple_fog()` / `drawing()` / `checklist()` / `backpack()` 等 | [地图、迷雾与视觉插件 SDK](API-Map-and-Visual-Plugins) / [玩法插件 SDK](API-Gameplay-Plugins) |
| 读取 `.zip`/目录包、本地图片转码与全局生物库写入 | `sdk.create_package_source()` / `create_asset_publisher()` / `create_entity_library_writer()` | [扩展子模块 API](API-Extension-Modules) |
| 双模日志订阅、模块治理策略与宿主契约验证 | `LogBus`、`ModuleRegistry`、`fuvtt_cli.py validate/build/serve/sync/verify-host` | [日志与模块治理](API-Logging-and-Module-Registry) / [CLI 与排错](CLI-and-Troubleshooting) |

> **下一页**：[上手导读：双模架构、对象关系与常见问题](Getting-Started)
