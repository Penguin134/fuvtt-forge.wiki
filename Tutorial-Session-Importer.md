# 快速创建局外导入插件

本教程演示如何从零创建一个 `fus.session-plugin.v1` 局外会话导入插件，读取自定义 `.roomjson` 地图数据并构建可直接在 Fu vtt 中加载的 `.world` 存档。开发与打包只需 **Python 3.10+**，无需配置 Godot 编辑器。

## 1. 生成标准插件骨架

在仓库根目录执行 `init` 生成标准结构（模板源码亦可参考仓库内 `mods/_template/`）：

```bash
python shared/tools/fuvtt_cli.py init my-room-importer --mode session-plugin --name "房间 JSON 导入器" --ext roomjson --action-label "导入房间 JSON"
cd mods/my-room-importer
```

工具会在 `mods/my-room-importer/` 下生成 `plugin.json` 与 `entry.gd`。`plugin.json` 中 `schema` 固定为 `"fus.session-plugin.v1"`、`host_api` 为 `1`、`scope` 为 `"session"`，详见 [清单与生命周期](Manifest-and-Lifecycle)。

## 2. 实现预检入口 `inspect_import`

当用户选定待导入文件时，宿主首先调用 `entry.gd` 中的 `inspect_import(path, options, host)`。在此阶段只需初始化 `FuSdk` 与 `ImportSession` 并统计记录数与远端图片资源：

```gdscript
func inspect_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}
	var session: RefCounted = sdk.create_session(host, options)
	if session.is_cancelled():
		return session.err_cancelled()

	var raw_text: String = FileAccess.get_file_as_string(path)
	var parsed: Variant = JSON.parse_string(raw_text)
	if not (parsed is Dictionary):
		return session.err_failed("invalid_roomjson")

	var data := parsed as Dictionary
	var tokens: Array = data.get("tokens", []) as Array
	var walls: Array = data.get("walls", []) as Array
	return session.ok_inspect(path, {"records": tokens.size() + walls.size(), "characters": tokens.size(), "walls": walls.size()}, {})
```

## 3. 实现两阶段构建 `prepare_import`

用户确认导入后，宿主调用 `prepare_import(path, options, host)`。请按以下顺序调用 `WorldBuilder`：先提交轻量化几何体并调用 `finish_geometry_preview()` 响应宿主预览，再处理贴图归档、角色放置与分插件配置（坐标采用 **`source`** 源文件坐标系，由 `source_units_per_cell` 自动缩放到世界格子）：

```gdscript
func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}
	var session: RefCounted = sdk.create_session(host, options)
	var builder: RefCounted = sdk.create_world_builder(session, 100.0) # source 每格 100 像素
	if not builder.is_ready():
		return builder.get_setup_result()

	builder.set_enabled_modules(["simple_fog", "grid_alignment"])
	builder.begin_bounds_preview(2, Rect2(0, 0, 1200, 900))
	builder.add_segment_wall("w_north", "北墙", Vector2(0, 0), Vector2(1200, 0), 8.0)
	if not builder.finish_geometry_preview():
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("preview_aborted")

	var hero_id: String = builder.add_token("hero_1", "战士", Vector2(250, 250), Vector2(100, 100), "")
	var fog_res: Dictionary = builder.simple_fog().configure_fog({"dm_opacity": 0.35})
	if not bool(fog_res.get("ok", false)):
		session.add_warning("迷雾配置跳过：" + str(fog_res.get("reason", "")))
	builder.simple_fog().attach_vision(hero_id, 640.0, 360.0)
	return builder.build_result(2, 1)
```

> [!NOTE]
> 所有返回 `Dictionary` 的 SDK 方法在失败时仍返回非空字典，在 GDScript 中直接写 `if fog_res:` 恒为真，请统一使用 `bool(fog_res.get("ok", false))` 判断结果。

## 4. 校验、打包与本地热加载

在仓库根目录执行静态校验、构建 `.zip` 并启动本地 HTTP 插件源（完整参数请参阅 [CLI 命令参考](CLI-Reference)）：

```bash
python shared/tools/fuvtt_cli.py validate my-room-importer
python shared/tools/fuvtt_cli.py build my-room-importer --bump-dev
python shared/tools/fuvtt_cli.py serve --host 127.0.0.1 --port 8765
```

打开 Fu vtt 客户端 **会话管理页 -> 插件面板**，粘贴 `http://127.0.0.1:8765/my-room-importer.zip` 并点击安装，启用后即可在会话管理页导入 `.roomjson` 文件。

<details>
<summary><strong>点击展开完整可运行 entry.gd 示例源码</strong></summary>

```gdscript
extends RefCounted

const _SDK_PACKAGED_REL_PATH: String = "lib/fu_sdk/v1.gd"
const _SDK_DEV_REL_PATH: String = "../../shared/sdk/fu_sdk/v1.gd"

func _load_sdk_script() -> Script:
	var self_script := get_script() as Script
	if self_script == null or self_script.resource_path.is_empty():
		return null
	var base_dir: String = self_script.resource_path.split("::")[0].get_base_dir()
	for rel: String in [_SDK_PACKAGED_REL_PATH, _SDK_DEV_REL_PATH]:
		var candidate: String = base_dir.path_join(rel).simplify_path()
		if FileAccess.file_exists(candidate) or ResourceLoader.exists(candidate):
			return load(candidate) as Script
	return null

func _create_sdk() -> RefCounted:
	var scr: Script = _load_sdk_script()
	return scr.new() if scr != null else null

func inspect_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}
	var session: RefCounted = sdk.create_session(host, options)
	if session.is_cancelled():
		return session.err_cancelled()
	var parsed: Variant = JSON.parse_string(FileAccess.get_file_as_string(path))
	if not (parsed is Dictionary):
		return session.err_failed("invalid_roomjson")
	var data := parsed as Dictionary
	var tokens: Array = data.get("tokens", []) as Array
	var walls: Array = data.get("walls", []) as Array
	return session.ok_inspect(path, {"records": tokens.size() + walls.size(), "characters": tokens.size(), "walls": walls.size()}, {})

func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}
	var session: RefCounted = sdk.create_session(host, options)
	if session.is_cancelled():
		return session.err_cancelled()
	var builder: RefCounted = sdk.create_world_builder(session, 100.0)
	var init_res: Dictionary = builder.setup(session, 100.0)
	if not bool(init_res.get("ok", false)):
		return init_res
	builder.set_enabled_modules(["simple_fog", "grid_alignment"])
	builder.begin_bounds_preview(2, Rect2(0, 0, 1200, 900))
	builder.add_segment_wall("w_north", "北墙", Vector2(0, 0), Vector2(1200, 0), 8.0)
	if not builder.finish_geometry_preview():
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("preview_aborted")
	var hero_id: String = builder.add_token("hero_1", "战士", Vector2(250, 250), Vector2(100, 100), "")
	builder.simple_fog().configure_fog({"dm_opacity": 0.35})
	builder.simple_fog().attach_vision(hero_id, 640.0, 360.0)
	return builder.build_result(2, 1)
```
</details>
