# 上手导读与架构总览

> 适用环境：Fu vtt Steam Playtest `v0.0.65`（基于 Godot 4.8-beta1 Mono）· 本页介绍三类插件协议的选型差异、双模核心对象协作链路、跨语言 GDScript 类型对照，以及最小生命周期骨架。

开发纯 `.zip` 插件仅需安装 **Python 3.10+**，无需编译 Godot 源码或配置 C# 环境；仅当开发需要导出 `content.pck` 的 `fus.plugin.v2` 世界插件或运行 `verify-host` 无头验证时，才需要指定本地 `<GODOT_BIN>`（Godot 4.8-beta1 Mono 控制台版）。

## 1. 三类插件协议选型对照

| 目标场景 | 协议与 `--mode` 参数 | 使用 SDK | 产物与运行方式 |
| :--- | :--- | :--- | :--- |
| 导入外部地图/战役为 `.world` 存档（普通玩家进房免装） | `fus.session-plugin.v1`<br>`--mode session-plugin` | `fu_sdk/v1.gd` | `.zip`；会话管理页后台线程瞬态执行 `entry.gd` |
| 桌内本机 UI 面板、覆盖层、事件监听与诊断调试 | `fus.desktop-module.v1`<br>`--mode desktop-module` | `fu_runtime/v2.gd` | 纯 `.zip`（免 `GODOT_BIN`）；`local_only: true`，仅本机生效 |
| 桌内自定义实体组件、世界持久化与多人联机同步 | `fus.plugin.v2`<br>`--mode world-plugin` | `fu_runtime/v2.gd` | `.fup`（含 `content.pck` + `SHA256SUMS.txt`）；`local_only: false` |

> [!NOTE]
> `fus.desktop-module.v1` 与 `fus.plugin.v2` 均可将 `scope` 设为 `"hybrid"` 并补充 `entry`、`import_extensions` 与 `import_action_label`，让单个插件包同时提供局外导入与局内运行能力（参见 [双激活混合插件实战](Guide-Hybrid-Dual-Activation)）。

## 2. 双模核心对象协作链路

### 局外会话导入轨（`entry.gd` / `fu_sdk v1.3.0`）

```text
宿主客户端 (ImportBridge)
 └─ 调用 entry.gd: inspect_import / prepare_import
     └─ FuSdk SDK 入口 (lib/fu_sdk/v1.gd)
         ├─ ImportSession ──► LogBus（环形日志 + 宿主警告转发）
         ├─ WorldBuilder  ──► ModuleRegistry + 23 个分插件 SDK
         └─ I/O 扩展模块  ──► PackageSource / AssetPublisher / EntityLibraryWriter / Snappy
```

### 局内运行时轨（`ExtensionBase` / `fu_runtime v2.0.0`）

```text
桌面宿主 (ExtensionRuntime)
 └─ 进桌调用 _on_register(context)；退桌调用 _on_unregister()
     └─ FuRuntime 运行时入口 (lib/fu_runtime/v2.gd)
         ├─ LogBus（与局外共用实现）
         ├─ DesktopApiHelper（权限、坐标、生命脱敏、GM 存档读取）
         ├─ HookHelper（61 个内置 HookIds + ext.*/mod.* 自定义事件）
         ├─ SlotHelper（world.overlays / mount_node / 6 类 ui.* 槽位）
         ├─ CompHelper（[v2] CompBase 注册、public_state 脱敏与纯数据校验）
         └─ NetworkHelper（[v2] WorldModuleState 持久化与 network.* 联机同步）
```

## 3. 跨语言开发者的 GDScript 类型对照

| 宿主 / GDScript 类型 | 等价概念（Python / JS / C#） | 开发注意事项 |
| :--- | :--- | :--- |
| `Variant` | 动态类型 `Any` / `object` | 读取不可信字典字段时先做类型判断（`if val is Dictionary:`）或调用 `FuRuntime.coerce_*` |
| `Vector2(x, y)` | 二维坐标 / 尺寸向量 | 注意区分 **`source`**（源数据坐标）、**`world`**（画布像素坐标）与 **`center`**（局部中心坐标） |
| `Rect2(x, y, w, h)` | 轴对齐矩形区域 | `position` 为左上角，`size` 为宽高 |
| `Color(r, g, b, a)` | RGBA 浮点颜色 | **各通道范围为 `0.0–1.0`**（不是 `0–255`）；支持 `Color.html("#4d8ae6ff")` |
| `Dictionary`（状态返回） | JSON 对象 / `dict` | 失败字典 `{"ok": false, "reason": "..."}` 非空，在 `if res:` 中为 `true`；需写成 `if not bool(res.get("ok", false)):` |
| 无 `class_name` 脚本 | 模块命名空间 | `fu_sdk` 与 `fu_runtime` 不声明全局 `class_name`；通过 `var SdkScript := load(...) as Script` 加载并将实例注解为 `RefCounted` |

## 4. `WorldBuilder` 快捷方法 vs 分插件 SDK

| 需求场景 | `WorldBuilder` 快捷方法 | 分插件 SDK（`builder.<模块名>()`） | 选型建议 |
| :--- | :--- | :--- | :--- |
| 视野与点光源 | `attach_simple_vision` / `add_point_light` | `builder.simple_fog().attach_vision` / `add_point_light` | 仅需快速挂载用前者；需读取失败原因码或控制 `parked` / `manual` 用后者 |
| 地图图钉笔记 | `add_text_pin`（默认 `parked=false`） | `builder.entity_notes().add_text_pin`（默认 `parked=true`） | 候选模块建议用分插件接口以遵循停放约定 |
| 网格对齐 | `configure_grid_alignment(...) -> bool` | `builder.grid_alignment().configure_grid(...) -> Dictionary` | 需获取标准化后的完整配置字典时使用后者 |
| 多场景管理 | `add_scene(...) -> String` | `builder.scene_box().add_scene(...) -> String` | 后者受 `ModuleRegistry` 门控并可读写仓库状态 |

## 5. 最小生命周期骨架（局内 `ExtensionBase` 示例）

```gdscript
extends ExtensionBase

const MODULE_ID := "mod.demo_overlay"
var _runtime: RefCounted = null
var _hooks: RefCounted = null

func _load_runtime() -> RefCounted:
	var base := (get_script() as Script).resource_path.split("::")[0].get_base_dir()
	for rel: String in ["lib/fu_runtime/v2.gd", "../../../../shared/sdk/fu_runtime/v2.gd"]:
		var p: String = base.path_join(rel).simplify_path()
		if ResourceLoader.exists(p) or FileAccess.file_exists(p):
			return (load(p) as Script).new()
	return null

func _on_register(context: ExtensionContext) -> void:
	set_meta(&"module_id", MODULE_ID)
	_runtime = _load_runtime()
	if _runtime == null:
		return
	_hooks = _runtime.call(&"create_hook_helper", context) as RefCounted
	_hooks.call(&"subscribe", &"dice.rolled", Callable(self, &"_on_dice_rolled"))

func _on_dice_rolled(payload: Dictionary) -> void:
	print("Dice total: ", payload.get("total", 0))

func _on_unregister() -> void:
	if _hooks != null:
		_hooks.call(&"unbind")
	_hooks = null
	_runtime = null
```

下一步可参阅 [插件清单（plugin.json）与生命周期](Manifest-and-Lifecycle) 或直接按照 [快速创建局外导入插件](Tutorial-Session-Importer) / [编写局内本机桌面模块](Tutorial-Desktop-Module) 动手搭建。
