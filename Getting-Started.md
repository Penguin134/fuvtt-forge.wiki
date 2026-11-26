# 上手导读：双模架构、对象关系与常见问题

> 花 5 分钟理清三类插件协议如何选型、`fu_sdk`（局外导入）与 `fu_runtime`（局内模块）各自的对象调用链路，以及开发 GDScript 插件时常见的 6 项注意事项。

## 1. 三类插件选型速览

| 你的目标是什么？ | 推荐协议与脚手架 `--mode` | 使用的 SDK 层 | 输出与端内运行方式 |
| :--- | :--- | :--- | :--- |
| 把外部地图/战役文件转换成 `.world` 存档（普通玩家进房无需安装） | `fus.session-plugin.v1`<br>`--mode session-plugin` | `fu_sdk/v1.gd` | `.zip`；会话页后台线程瞬态执行 `entry.gd` |
| 在桌内做本机特效、HUD 播报、生命/骰点监控（无需联机同步） | `fus.desktop-module.v1`<br>`--mode desktop-module` | `fu_runtime/v2.gd` | 纯 `.zip`（免 `GODOT_BIN`）；进桌挂载 `ExtensionBase`，固定 `local_only` |
| 在桌内加自定义棋子组件、侧栏面板、模式栏、持久配置并支持多人联机 | `fus.plugin.v2`<br>`--mode world-plugin` | `fu_runtime/v2.gd` | `.fup`（`content.pck` + `SHA256SUMS.txt`）；进桌挂载 `ExtensionBase` |

---

## 2. 双模对象调用链路图

### 2.1 局外会话导入轨（`fu_sdk v1.3.0` / `entry.gd`）

当用户选择文件导入时，宿主在 `WorkerThreadPool` 创建 `entry.gd`（`extends RefCounted`），依次调用 `inspect_import` 与 `prepare_import`：

```text
[游戏宿主客户端 (ImportBridge)]
   │  调用 entry.gd 的 inspect_import(path, options, host) 或 prepare_import(path, options, host)
   ▼
1. sdk (FuSdk SDK 入口)  ◄── 动态加载 lib/fu_sdk/v1.gd
   ├──► 2. session (ImportSession)  ◄── sdk.create_session(host, options)
   │       └── 内建共享 ──► 3. logger (LogBus)  ◄── session.get_logger()
   ├──► 4. builder (WorldBuilder)  ◄── sdk.create_world_builder(session, units_per_cell)
   │       ├── 共享 logger & 内建 ──► 5. module_registry (ModuleRegistry)
   │       └── 懒加载缓存 ──► 6. plugin_sdk (23 个分插件 SDK)  ◄── builder.<模块名>()
   └──► 7. I/O 扩展模块 (modules/*)  ◄── sdk.create_package_source() / create_asset_publisher() 等
```

### 2.2 局内运行时轨（`fu_runtime v2.0.0` / `ExtensionBase`）

进入桌面时，宿主通过 `ExtensionRuntime` 实例化入口主场景（`module.tscn` 或 `feature_<id>.tscn`，根脚本 `extends ExtensionBase`）并传入 `ExtensionContext`：

```text
[游戏桌面宿主 (ExtensionRuntime / DesktopScreen)]
   │  进桌调用 _on_register(context: ExtensionContext)；退桌/停用调用 _on_unregister()
   ▼
1. runtime (FuRuntime 运行时入口)  ◄── 动态加载 lib/fu_runtime/v2.gd（自动复用 ../fu_sdk/utils/* & LogBus）
   ├──► 2. logger (LogBus)              ◄── runtime.create_logger(...)
   ├──► 3. api_helper (DesktopApiHelper) ◄── 包装 desktop_api（身份、坐标、生命脱敏、GM 存档）
   ├──► 4. hook_helper (HookHelper)     ◄── 订阅 61 内置 HookIds 与 ext.*/mod.* 自定义事件
   ├──► 5. slot_helper (SlotHelper)     ◄── 注册 world.overlays、mount_node 与 ui.* 桌面槽位
   ├──► 6. comp_helper (CompHelper)     ◄── [v2] 注册 CompBase 组件、public_state 脱敏与互斥校验
   └──► 7. network_helper (NetworkHelper) ◄── [v2] WorldModuleState 三阶段持久化与 network.* 联机通道
```

---

## 3. 核心关键词全景对照表（`fu_sdk` + `fu_runtime`）

| 关键词 | 所属 SDK 与脚本 | 核心职责 | 关键注意事项 |
| :--- | :--- | :--- | :--- |
| **`sdk` / `runtime`** | `fu_sdk/v1.gd` / `fu_runtime/v2.gd` | SDK 入口 / 运行时入口 + 共享标量清洗原语 | 变量类型统一注解为 `RefCounted`（不使用全局 `class_name`） |
| **`session`** | `ImportSession` (`v1.gd`) | 导入任务请求上下文、设置读取与 `ok_inspect` | `inspect_import` 通常只需 `sdk` + `session` |
| **`builder`** | `WorldBuilder` (`v1.gd`) | 构建多场景/楼层/图层/棋子/墙门并输出 `.world` | 仅在 `prepare_import` 创建 1 个 |
| **`logger`** | `LogBus` (`logging/log_bus.gd`) | 分级日志与防淹没宿主警告转发（`100 条 / 7000 字`） | **局外与局内共用同一份 `LogBus` 实现**；订阅后请记得调用 `unsubscribe` |
| **`module_registry`** | `ModuleRegistry` (`plugins/module_registry.gd`) | 原生模块启用声明、`playtest_blocked` 识别与 `"preserve"`/`"skip"` | 局外默认用 `builder.get_module_registry()` |
| **`api_helper`** | `DesktopApiHelper` (`fu_runtime`) | 26 个 `desktop_api` 方法封装与未授权生命脱敏判定 | `read_saved_module_entry` 仅 GM 可读；退桌调用 `unbind()` |
| **`hook_helper`** | `HookHelper` (`fu_runtime`) | 订阅 61 内置钩子与 `ext.*`/`mod.*`（arity 1 Dict） | 回调参数个数必须与 `expected_arity` 严格相等 |
| **`slot_helper`** | `SlotHelper` (`fu_runtime`) | 注册 `world.overlays`、`mount_node` 及全部 `ui.*` 槽位 | `ui.mode_bar` 的 `on_enter` **必须返回 `bool` `true`** |
| **`comp_helper`** | `CompHelper` (`fu_runtime`) | 注册 15 键组件规格、`public_state` 脱敏与纯数据深度校验 | 组件脚本名须为 `comp_<plugin_id>__<name>.gd` |
| **`network_helper`** | `NetworkHelper` (`fu_runtime`) | `WorldModuleState` 三阶段持久化与 `network.*` 注册 | `local_only: true` 模块不支持注册 `network.*` |

> **GDScript 类型注解小贴士**：为避免客户端资源包冲突，`fu_sdk` 与 `fu_runtime` 均**不使用全局 `class_name` 与 `preload()`**。动态加载的辅助对象变量请统一注解为 `RefCounted`（如 `var api: RefCounted = ...`），请不要直接写未声明的全局类名。

---

## 4. 局外导入标准骨架与双轨选型差异

```gdscript
func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	# 1. 实例化 SDK 入口
	var sdk: RefCounted = _create_sdk()
	var session: RefCounted = sdk.create_session(host, options)

	# 2. 创建世界构建器
	var builder: RefCounted = sdk.create_world_builder(session, 100.0) # 源文件每格 100 像素
	if not builder.is_ready():
		return builder.get_setup_result()

	# 3. 显式声明本存档需要开启的游戏可选模块
	builder.set_enabled_modules(["simple_fog", "grid_alignment"])

	# 4. 使用 builder 基础方法铺设墙门与角色棋子
	builder.add_segment_wall("w1", "北墙", Vector2(0, 0), Vector2(600, 0), 8.0)
	if not builder.finish_geometry_preview():
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("preview_aborted")
	var hero_id: String = builder.add_token("tok_1", "战士", Vector2(200, 200), Vector2(100, 100), "")

	# 5. 通过 builder.<模块名>() 获取分插件 SDK
	var fog_res: Dictionary = builder.simple_fog().configure_fog({"dm_opacity": 0.35})
	if not bool(fog_res.get("ok", false)):
		session.add_warning("迷雾配置失败：" + str(fog_res.get("reason", "unknown")))
	builder.simple_fog().attach_vision(hero_id, 640.0, 360.0)

	# 6. 汇总输出最终 .world 结果字典
	return builder.build_result(2, 1)
```

| 功能需求 | 入口 A：`WorldBuilder` 快捷方法 | 入口 B：分插件 / 独立模块方法 | 关键差异与选型建议 |
| :--- | :--- | :--- | :--- |
| **挂载视野 / 光源** | `builder.attach_simple_vision(...)` -> `bool`<br>`builder.add_point_light(...)` -> `String` | `builder.simple_fog().attach_vision(...)` -> `Dictionary` | 简单挂载用入口 A；需控制 `parked`/`manual` 或捕获原因码用入口 B |
| **放置地图图钉笔记** | `builder.add_text_pin(...)` -> `String`（`parked=false`） | `builder.entity_notes().add_text_pin(...)` -> `Dictionary`（`parked=true`） | 注意两者返回值类型与默认尺寸不同 |
| **注册全局素材库** | `builder.entity_library().register_entries(...)` -> `Dictionary` | `sdk.create_entity_library_writer().register_entries(...)` -> `Dictionary` | 推荐入口 A，自动联动 `ModuleRegistry` 检查预设组件可用性 |
| **多场景目录管理** | `builder.add_scene(...)` -> `String` | `builder.scene_box().add_scene(...)` -> `String` | 入口 B 受 `ModuleRegistry` 门控 |
| **配置方格网格对齐** | `builder.configure_grid_alignment(...)` -> `bool` | `builder.grid_alignment().configure_grid(...)` -> `Dictionary` | 仅快速开关用入口 A；需取回规范化字典用入口 B |

---

## 5. 六项常见注意事项（请参阅）

1. **非空 `Dictionary` 在 `if res:` 下永远为真**：`{"ok": false, "reason": "..."}` 在 GDScript 中为 truthy，**请写成 `if bool(res.get("ok", false)):`**。
2. **注意：局内脚本请不要声明全局 `class_name` 或调用 `preload()`**：存在全局 `class_name` 会在 `validate` / `build` 阶段触发 `global_class_name_not_allowed` 校验失败。
3. **`ui.mode_bar` 的 `on_enter` 需返回 `bool` `true`**：忘记写 `return true`（隐式返回 `null`）会导致点击模式栏按钮时宿主判定进入失败。
4. **注意：`local_only: true` 模块不支持注册 `network.*`**：`fus.desktop-module.v1` 注册 `network.actions`/`projections` 会被拦截并返回 `local_only_network_disabled`。
5. **敏感状态请实现 `public_state(state, peer)` 并配合 `read_entity_vitals` 脱敏判断**：未实现 `public_state` 的共享组件会把私有字段下发给玩家；读取他方生命时请检查 `api.is_vitals_masked(vitals)`。
6. **退出时请记得解除引用与信号**：`LogBus.subscribe()` 退出前需调用 `unsubscribe(token)`；`world.overlays` 与子面板请用 `WeakRef` 持有提供方并在 `_on_unregister()` / `deactivate()` 中解绑全部 Helper，确保 `ObjectDB` 零泄漏。

> **上一页**：[首页：双模能力边界与全局 API 索引](Home) · **下一页**：[局外导入 Demo (`fus.session-plugin.v1`)](Quickstart-and-Demo)
