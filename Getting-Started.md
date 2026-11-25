# 上手前必读：核心对象关系与调用总览

> 花 5 分钟理清 `sdk`、`session`、`builder`、`logger`、`module_registry`、`plugin_sdk` 与 I/O 扩展模块各自扮演什么角色、谁创建谁、按什么顺序串联调用，以及 GDScript 开发的两个高频防坑规则。

## 1. 数据流

当玩家或主持人（DM）在 Fu vtt 客户端选择文件导入时，宿主会实例化插件 `entry.gd`，按顺序调用 `inspect_import(path, options, host)`（预检）与 `prepare_import(path, options, host)`（正式构建世界）。下图展示了单次导入期间全部核心对象的创建链路与共享关系：

```text
[游戏宿主客户端 (ImportBridge)]
   │  调用 entry.gd 的 inspect_import(path, options, host) 或 prepare_import(path, options, host)
   ▼
1. sdk (FuSdk 顶层门面工厂)  ◄── 通过 _create_sdk() 动态加载 lib/fu_sdk/v1.gd 实例化
   │
   ├──► 2. session (ImportSession 本次导入会话上下文)  ◄── sdk.create_session(host, options)
   │       ├── 职责：安全读取用户配置 (options)、检查取消状态、下载远端网络图片、构造 ok_inspect / err_* 返回值
   │       └── 自动内建并持有 ──► 3. logger (LogBus 结构化日志总线)  ◄── session.get_logger()
   │                                └── 职责：分级记录 debug/info/warn/error，防淹没转发警告至客户端弹窗
   │
   ├──► 4. builder (WorldBuilder 世界存档总装器)      ◄── sdk.create_world_builder(session, units_per_cell)
   │       ├── 自动共享同一个 logger (builder.get_logger() == session.get_logger())
   │       ├── 自动内建并持有 ──► 5. module_registry (ModuleRegistry 模块治理注册表)  ◄── builder.get_module_registry()
   │       │                        └── 职责：声明本存档启用哪些可选模块 (set_enabled_modules)，控制未启用模块是保留("preserve")还是跳过("skip")
   │       ├── 直接提供基础空间与实体操作：场景 / 楼层 / 图层 / 底图 / 棋子 / 墙门 / 最终 build_result()
   │       └── 按需懒加载并缓存 ──► 6. plugin_sdk (23 个领域分插件 SDK)  ◄── builder.<模块名>()，如 builder.simple_fog()
   │                                  └── 职责：操作特定桌面模块的精细配置与专属组件（迷雾、网格、资源条、背包、骰子、绘板等）
   │
   └──► 7. 独立 I/O 扩展子模块 (modules/*)             ◄── sdk.create_package_source() / create_asset_publisher() 等
           └── 职责：读取外部 .zip 或文件夹包、校验/转码本地图片并发布为 asset:// 路径、解压 Snappy 数据块
```

## 2. 七大核心关键词全景对照表

| 核心关键词（文档常见变量名） | 对应 SDK 类型 / 脚本 | class用途 | 实例化方式 | 核心职责边界 | 什么时候需要手动创建或直接操作？ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`sdk`** | `FuSdk` (`v1.gd`) | **总工厂 + 脏数据清洗器** | `var sdk: RefCounted = _create_sdk()` | 创建 `session`、`builder` 和 I/O 工具；提供 `coerce_bool/int/float/string` 清洗外部 JSON 动态值。 | 每个插件的入口函数（`inspect_import` / `prepare_import`）都需要进行实例化。 |
| **`session`** | `ImportSession` (`v1.gd`) | **本次导入任务的请求上下文** | `var session: RefCounted = sdk.create_session(host, options)` | 读取用户面板设置、检测用户点击取消、汇报进度文字、下载 `http/https` 图片、生成 `ok_inspect` 预检结果。 | 每次导入资源时需要进行实例化，来读取UI上的配置信息；在 `inspect_import` 阶段通常**只需用到 `sdk` 和 `session`**，无需创建 `builder`。 |
| **`builder`** | `WorldBuilder` (`v1.gd`) | **目标 `.world` 存档的API** | `var builder: RefCounted = sdk.create_world_builder(session, 100.0)` | 自动换算源坐标到世界坐标；管理场景/楼层/图层；放置底图、棋子、墙门；汇总输出 `build_result()`。 | 仅在 `prepare_import`（正式生成世界阶段）创建 1 个。 |
| **`logger`** | `LogBus` (`logging/log_bus.gd`) | **分级日志打印** | `var logger: RefCounted = session.get_logger()` | 记录 `debug/info/warn/error` 结构化日志，自动将警告转发给客户端界面（限制最多 `100` 条 / `7000` 字防弹窗卡死），支持 `subscribe` 实时监听。 | 普通插件直接调 `session.add_warning(...)` 即可（底层已自动走 `logger`）；仅当你需要分级调试日志或实时订阅日志流时才显式调用 `session.get_logger()`。**切勿通过 `sdk.create_logger()`实例化，否则会与 `session`/`builder` 内置日志脱节。** |
| **`module_registry`** | `ModuleRegistry` (`plugins/module_registry.gd`) | **游戏原生功能模块的开关总闸** | 日常直接调 `builder.set_enabled_modules([...])`；高级查询用 `var reg: RefCounted = builder.get_module_registry()` | 维护 Fu vtt 33 个内置模块的启用、依赖与内测阻塞状态；决定写入未启用模块时是保留数据（`"preserve"`）还是直接跳过（`"skip"`）。 | 只要你的存档用到了可选模块（如迷雾 `simple_fog`、网格 `grid_alignment`、资源条 `resource_pool`），在创建 `builder` 后调一行 `builder.set_enabled_modules([...])` 即可；仅在做跨模块可用性探针审计时才需拿 `reg` 对象。 |
| **`plugin_sdk`** | 23 个 `plugins/*.gd` 分插件实例 | **特定模块的操控接口** | **以fog为例**：`var fog: RefCounted = builder.simple_fog()` | 读写特定功能模块的世界级配置与实体专属组件（如迷雾参数、16 格背包、资源池、先攻表、世界画笔、区域触发层等）。 | 当 `WorldBuilder` 自带的基础方法不够用（例如需要调迷雾颜色、加背包物品、定资源条、做数据预校验）时，直接从 `builder.<模块名>()` 获取（内部自动绑定构建器并缓存单例）。仅在无 `builder` 的纯离线单元测试中才用 `sdk.create_plugin_sdk(id, null)`。 |
| **I/O 扩展模块** | `modules/*.gd`（4 个独立脚本） | **外部压缩包与本地图片导入** | `var pkg: RefCounted = sdk.create_package_source()`<br>`var pub: RefCounted = sdk.create_asset_publisher()` | `PackageSource` 统一读取 `.zip` 或文件夹；`AssetPublisher` 将包内 PNG/WEBP/BMP/SVG 校验转码并发布进客户端共享库拿到 `asset://` 路径；`EntityLibraryWriter` 写全局生物库；`SnappyCodec` 解压二进制块。 | 当待导入的源文件是 `.zip` 包、文件夹或内嵌本地图片（而非纯 JSON + 网络图片 URL）时按需创建。 |

> **GDScript 类型注解小贴士**：由于 `fu_sdk` 为兼容客户端沙箱而禁用了 `class_name` 与 `preload()`，[门面与会话 API](API-Facade-and-Session) 中提到的 `FuSdk`、`ImportSession` 与 `WorldBuilder` 均为 `v1.gd` 的内部类名，而非可在 `entry.gd` 中直接引用的全局类名。因此，**所有**动态加载或创建的 `fu_sdk` 实例（包括 `sdk`、`session`、`builder`、`logger`、`reg`、`plugin_sdk` 与 I/O 扩展模块）请统一使用 `RefCounted` 作为类型注解（如 `var session: RefCounted = ...`、`var fog_sdk: RefCounted = builder.simple_fog()`），或直接省略类型注解写成 `var session = ...`、`var builder = ...`；**切勿写成 `var session: ImportSession` 或 `var builder: WorldBuilder`**，否则会因找不到全局类型而直接编译报错。

## 3. 样例代码

下面这段代码把上述对象按执行次序完整地进行了实例化：

```gdscript
func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	# 1. 实例化 SDK 总工厂与导入会话 (自动内建共享 logger)
	var sdk: RefCounted = _create_sdk()
	var session: RefCounted = sdk.create_session(host, options)
	var logger: RefCounted = session.get_logger()
	logger.info("my_mod", "开始解析战役文件", {"path": path})

	# 2. 创建世界构建器 (自动共享 logger 并内建 module_registry)
	var builder: RefCounted = sdk.create_world_builder(session, 100.0) # 源文件每格 100 像素
	if not builder.is_ready():
		return builder.get_setup_result()

	# 3. 显式声明本存档需要开启的游戏可选模块 (通过内置 module_registry 生效)
	builder.set_enabled_modules(["simple_fog", "grid_alignment", "resource_pool"])

	# 4. (可选) 若源文件为 .zip 或含本地图片，从 sdk 创建 I/O 扩展模块读取并发布贴图
	var pkg: RefCounted = sdk.create_package_source()
	var pub: RefCounted = sdk.create_asset_publisher()
	# ... 使用 pkg.open_package(...) 读取文件、pub.publish_from_source(...) 获取 "asset://..." 后调用 pkg.close() ...

	# 5. 使用 builder 基础方法铺设墙门与角色棋子 (遵守两阶段几何预览)
	builder.add_segment_wall("w1", "北墙", Vector2(0, 0), Vector2(600, 0), 8.0)
	if not builder.finish_geometry_preview():
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("preview_aborted")
	var hero_id: String = builder.add_token("tok_1", "战士", Vector2(200, 200), Vector2(100, 100), "")

	# 6. 通过 builder.<模块名>() 获取分插件 SDK，挂载进阶视觉或玩法数据并检查 ok 字段
	var fog_sdk: RefCounted = builder.simple_fog()
	var fog_res: Dictionary = fog_sdk.configure_fog({"dm_opacity": 0.35, "history_enabled": true})
	if not bool(fog_res.get("ok", false)):
		session.add_warning("迷雾配置失败：" + str(fog_res.get("reason", "unknown")))
	fog_sdk.attach_vision(hero_id, 640.0, 360.0)

	var pool_sdk: RefCounted = builder.resource_pool()
	var def_res: Dictionary = pool_sdk.define_resource("hp", "生命值", 45.0, "#e05252ff", "bar", "public")
	if bool(def_res.get("ok", false)):
		pool_sdk.set_entity_resource(hero_id, "resource_pool:hp", 45.0, 45.0)

	# 7. 汇总输出最终 .world 结果字典
	return builder.build_result(2, 1)
```

> **提示**：`resource_pool.define_resource("hp", ...)` 传入短键 `"hp"` 时会自动补全为 `"resource_pool:hp"`（其 `source` 固定校验为 `"resource_pool"`），之后调用 `set_entity_resource` 时传入完整资源 ID `"resource_pool:hp"` 即可。

## 4. API 选则与返回值差异警示

部分常用功能同时在 `WorldBuilder` 上提供了快捷方法（入口 A），也在对应分插件或独立模块上提供了同名/近名接口（入口 B）。两者在**返回值类型**、**默认尺寸/停放状态**以及**是否受 `ModuleRegistry` 门控**上存在关键差异，开发时务必对照下表选型：

| 功能需求 | 入口 A：`WorldBuilder` 快捷方法 | 入口 B：分插件 / 独立模块方法 | 关键差异与选型建议 |
| :--- | :--- | :--- | :--- |
| **挂载视野 / 光源** | `builder.attach_simple_vision(...)` -> 返回 **`bool`**<br>`builder.attach_simple_light(...)` -> 返回 **`bool`**<br>`builder.add_point_light(...)` -> 返回 **`String`** | `builder.simple_fog().attach_vision(...)` -> 返回 **`Dictionary`** (`{"ok": bool, ...}`)<br>`builder.simple_fog().attach_light(...)` -> 返回 **`Dictionary`**<br>`builder.simple_fog().add_point_light(...)` -> 返回 **`String`** | 简单挂载用入口 A 即可；需要显式控制 `parked`/`manual` 或捕获详细错误码时用入口 B。**切勿把入口 B 返回的字典直接写进 `if res:`**。 |
| **放置地图图钉笔记** | `builder.add_text_pin(...)` -> 返回 **`String`** (`entity_id`)，默认 `size_src=(48,60)`、`parked=false` | `builder.entity_notes().add_text_pin(...)` -> 返回 **`Dictionary`** (`{"ok": bool, "entity_id": ...}`)，默认 `size_src=(40,40)`、固定 `parked=true` | `entity_notes` 属于未入目录候选模块；需读取 `parked`/`status` 等详细结果时用入口 B，仅需快速创建并获取 `entity_id` 时用入口 A，注意两者返回值类型不同。 |
| **注册全局角色素材库** | `builder.entity_library().register_entries(...)` -> 返回 **`Dictionary`** | `sdk.create_entity_library_writer().register_entries(...)` -> 返回 **`Dictionary`** | **推荐统一用入口 A**：入口 A 会自动联动 `ModuleRegistry` 检查预设中的视野组件是否启用并按策略降级；入口 B 为底层无模块感知的纯写入器。 |
| **多场景目录管理** | `builder.add_scene(...)` / `configure_entry_scene(...)` -> 返回 **`String`** | `builder.scene_box().add_scene(...)` / `configure_entry_scene(...)` -> 返回 **`String`** | 入口 B 受 `ModuleRegistry` 门控（若未启用 `"scene_box"` 且策略为 `"skip"` 会直接跳过并返回 `""`）；若多场景是你的核心地图结构，直接用入口 A；启用传送盒时同步声明启用 `"scene_box"`。 |
| **配置方格网格对齐** | `builder.configure_grid_alignment(...)` -> 返回 **`bool`** | `builder.grid_alignment().configure_grid(...)` / `configure_grid_alignment(...)` -> 返回 **`Dictionary`** | 仅需快速设置返回成败用入口 A；需要从返回字典获取规范化后的 `config` 与模块启用状态时用入口 B。 |

> **注意`if`条件：在 GDScript 中，任何非空 `Dictionary`（哪怕内容是 `{"ok": false, "reason": "error"}`）在 `if res:` 条件判断中都为真（truthy）！**
>
> 所有返回状态 `Dictionary` 的分插件 API 与 I/O 模块方法，**禁止写成 `if res:` 或 `if not res:`**，必须统一使用 `if bool(res.get("ok", false)):`（或 `if not bool(res.get("ok", false)):`）判断操作是否成功。

> **上一页**：[首页：能力边界与全局 API 索引](Home) · **下一页**：[快速上手：从零构建并导入完整 Demo](Quickstart-and-Demo)
