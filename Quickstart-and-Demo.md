# 快速上手：初始化、编写并构建局外导入 Demo（`fus.session-plugin.v1`）

> **适用版本**：`fu_sdk v1.3.0` / `fus.session-plugin.v1`（打包时 CLI 会自动将整套 SDK 内嵌至包内 `lib/fu_sdk/`，终端玩家无需任何前置依赖）。若你希望开发**局内桌面表现模块（`fus.desktop-module.v1`）**或**联机世界模块（`fus.plugin.v2`）**，请直接阅读 [局内模块快速上手与双协议模板解析](In-World-Quickstart-and-Templates)。

本节通过一个最小但功能完整的实例——**房间 JSON 导入器（`room-json-demo`）**，演示从配置环境、生成目录骨架、定义输入 JSON 字段、编写带逐行注释的代码到打包进游戏测试的完整闭环。

> **提示**：如果你主要关注“如何在导入期收集结构化诊断日志、审计原生模块启用状态，或安全重放文本/JSON 日志”，也可以直接参考仓库内置示例插件 `mods/sdk-log-console/` 的完整实现。

### 步骤 1：准备环境与 `.env.local`

工作区内置命令行工具 `shared/tools/fuvtt_cli.py` 基于 Python 3.10+ 标准库实现，无任何第三方依赖。

在工作区根目录将 `.env.example` 复制为 `.env.local`（`.env.local` 已被 `.gitignore` 忽略，不会提交到版本库）：

```ini
# 本地 Steam Fu vtt 客户端安装目录（包含 FUS.exe 的目录；仅离线 sync 和 inspect-client 命令需要）
FUVTT_INSTALL_DIR=<your-steam-library>/steamapps/common/fuvtt

# 可选：Godot 4.8-beta1 Mono 控制台版可执行文件（仅 verify-host 无头测试与 .fup 打包需要）
GODOT_BIN=<your-toolchains>/Godot_v4.8-beta1_mono_win64_console.exe

# 构建产物与临时缓存目录（保持默认在工作区内即可）
BUILD_DIR=build
CACHE_DIR=.cache
```

> **提示**：如果你使用步骤 5 中的 `serve` 本地 HTTP 方式在游戏客户端内安装和热更新插件，甚至可以完全不配置 `.env.local`，直接执行步骤 2 即可运行。

### 步骤 2：使用 CLI 初始化插件脚手架

在工作区根目录运行 `init` 子命令创建新插件：

```powershell
python shared/tools/fuvtt_cli.py init room-json-demo --name "房间 JSON 示例导入器" --ext roomjson --action-label "导入 .roomjson 房间"
```

命令会在 `mods/room-json-demo/` 下生成以下标准目录结构：

```text
mods/room-json-demo/
├── plugin.json      # 插件配置清单（已自动将目录名转换为合规 id "room_json_demo"）
├── entry.gd         # 已预置 SDK 动态加载函数的入口脚本骨架
├── src/             # 可选：存放拆分的业务辅助脚本（通过运行时相对路径 load() 引用）
└── assets/          # 可选：存放随插件分发的静态资源文件
```

将 `mods/room-json-demo/plugin.json` 保存为以下完整配置（包含网络代理 `proxy` 与导入隐藏内容 `include_hidden` 两个设置项；全部字段校验规则详见 [清单规范与生命周期](Manifest-and-Lifecycle)）：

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
  "import_action_label": "导入 .roomjson 房间",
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

### 步骤 3：定义 Demo 输入文件的 JSON 结构（`.roomjson`）

为了演示插件如何把外部数据映射为游戏内的地图、墙门、棋子与光源，我们约定待导入的 `.roomjson` 文件为一个顶层 JSON 对象，其各字段结构与含义如下：

| 字段路径 | JSON 类型 | 字段含义与对应 SDK 参数映射 |
| :--- | :--- | :--- |
| `room_name` | `string` | 房间名称。用于在预检确认面板展示标题（传入 `ok_inspect` 的 `display_name`），并重命名初始默认一楼（调用 `rename_floor`）。 |
| `units_per_cell` | `number` | 源数据中每 1 个跑团方格对应的坐标单位数（如 `100.0`），直接传给 `sdk.create_world_builder(session, units_per_cell)`。 |
| `bounds` | `number[4]` | 房间整体矩形边界 `[x, y, width, height]`，用于构造 `Rect2` 传给 `begin_bounds_preview` 设定预览画布视野。 |
| `map_image_url` | `string` | 可选的房间地板背景图网络 URL（`http://` 或 `https://`）；留空 `""` 时使用纯色占位底板。 |
| `walls` | `object[]` | 线段墙体列表。每个元素包含唯一标识 `id` (`string`)、名称 `name` (`string`)、起点 `p0` (`[x, y]`)、终点 `p1` (`[x, y]`) 与半厚度 `half_width` (`number`)，对应调用 `add_segment_wall`。 |
| `doors` | `object[]` | 线段门列表。每个元素除 `id`、`name`、`p0`、`p1`、`half_width` 外，还包含初始开关状态 `is_open` (`boolean`)，对应调用 `add_segment_door`。 |
| `tokens` | `object[]` | 角色棋子列表。每个元素包含 `id` (`string`)、`name` (`string`)、中心坐标 `pos` (`[x, y]`)、宽高尺寸 `size` (`[w, h]`)、视野半径（世界单位）`vision_radius` (`number`)、是否全体玩家可操控 `all_players` (`boolean`) 及是否隐藏 `hidden` (`boolean`)，对应调用 `add_token` 与 `attach_simple_vision`。 |
| `lights` | `object[]` | 环境点光源列表。每个元素包含 `id` (`string`)、`name` (`string`)、中心坐标 `pos` (`[x, y]`) 与光照半径（世界单位）`radius_world` (`number`)，对应调用 `add_point_light`。 |

在工作区外或测试目录（**注意不要放在 `mods/room-json-demo/` 内部**，以免测试数据被一起打进插件发布包）新建一份测试文件 `sample_room.roomjson`：

```json
{
  "room_name": "守卫哨站一楼",
  "units_per_cell": 100.0,
  "bounds": [0, 0, 600, 400],
  "map_image_url": "",
  "walls": [
    { "id": "w_north", "name": "北墙", "p0": [0, 0], "p1": [600, 0], "half_width": 8.0 },
    { "id": "w_west",  "name": "西墙", "p0": [0, 0], "p1": [0, 400], "half_width": 8.0 },
    { "id": "w_east",  "name": "东墙", "p0": [600, 0], "p1": [600, 400], "half_width": 8.0 },
    { "id": "w_south_l", "name": "南墙左段", "p0": [0, 400], "p1": [250, 400], "half_width": 8.0 },
    { "id": "w_south_r", "name": "南墙右段", "p0": [350, 400], "p1": [600, 400], "half_width": 8.0 }
  ],
  "doors": [
    { "id": "d_main", "name": "哨站木门", "p0": [250, 400], "p1": [350, 400], "half_width": 6.0, "is_open": false }
  ],
  "tokens": [
    { "id": "tok_scout", "name": "玩家斥候", "pos": [300, 300], "size": [100, 100], "vision_radius": 640.0, "all_players": true, "hidden": false },
    { "id": "tok_guard", "name": "暗处守卫", "pos": [300, 120], "size": [100, 100], "vision_radius": 448.0, "all_players": false, "hidden": true }
  ],
  "lights": [
    { "id": "lgt_brazier", "name": "中央火盆", "pos": [300, 200], "radius_world": 384.0 }
  ]
}
```

### 步骤 4：编写带完整注释的入口脚本 `entry.gd`

将 `mods/room-json-demo/entry.gd` 替换为以下完整代码。注意在初始化 `WorldBuilder` 后显式调用了 `builder.set_enabled_modules(["simple_fog", "grid_alignment"])`，声明本导入器需要启用的可选模块，从而避免模块治理系统在 `"preserve"` 策略下触发未启用警告：

```gdscript
extends RefCounted

# 打包态与开发态下的 fu_sdk 入口脚本相对路径
const _SDK_PACKAGED_REL_PATH: String = "lib/fu_sdk/v1.gd"
const _SDK_DEV_REL_PATH: String = "../../shared/sdk/fu_sdk/v1.gd"

# 定义与 plugin.json 中 settings 对应的默认配置模板，供 sanitize_options 统一做类型清洗
const _DEFAULT_OPTIONS: Dictionary = {
	"proxy": "",
	"include_hidden": true,
}


# ------------------------------------------------------------------------------
# 1. SDK 动态加载模板（固定写法，无需修改）
# ------------------------------------------------------------------------------
func _load_sdk_script() -> Script:
	var self_script := get_script() as Script
	if self_script == null or self_script.resource_path.is_empty():
		return null
	var base_dir: String = self_script.resource_path.split("::")[0].get_base_dir()
	var packaged_path: String = base_dir.path_join(_SDK_PACKAGED_REL_PATH)
	if FileAccess.file_exists(packaged_path) or ResourceLoader.exists(packaged_path):
		return load(packaged_path) as Script
	var dev_path: String = base_dir.path_join(_SDK_DEV_REL_PATH).simplify_path()
	if FileAccess.file_exists(dev_path) or ResourceLoader.exists(dev_path):
		return load(dev_path) as Script
	return null


func _create_sdk() -> RefCounted:
	var sdk_script: Script = _load_sdk_script()
	return sdk_script.new() if sdk_script != null else null


# ------------------------------------------------------------------------------
# 2. 源文件读取与二维向量转换辅助函数
# ------------------------------------------------------------------------------

## 读取并解析 .roomjson 文件，自动剥离可能存在的 UTF-8 BOM 头
func _read_room_json(path: String) -> Dictionary:
	if path.is_empty() or not FileAccess.file_exists(path):
		return {"ok": false, "reason": "文件不存在"}
	var raw_bytes: PackedByteArray = FileAccess.get_file_as_bytes(path)
	if raw_bytes.is_empty():
		return {"ok": false, "reason": "文件内容为空"}

	# 若编辑器保存时带入了 UTF-8 BOM (EF BB BF)，剥离前 3 个字节防止 JSON 解析报错
	if raw_bytes.size() >= 3 and raw_bytes[0] == 0xEF and raw_bytes[1] == 0xBB and raw_bytes[2] == 0xBF:
		raw_bytes = raw_bytes.slice(3)

	var parser := JSON.new()
	if parser.parse(raw_bytes.get_string_from_utf8()) != OK:
		return {"ok": false, "reason": "JSON 语法错误（第 %d 行）：%s" % [parser.get_error_line(), parser.get_error_message()]}
	if not (parser.data is Dictionary):
		return {"ok": false, "reason": "JSON 顶层结构必须是对象"}

	return {
		"ok": true,
		"doc": parser.data as Dictionary,
		"decoded_bytes": raw_bytes.size(),
	}


## 将 JSON 中的 [x, y] 数组安全转换为 Vector2 二维坐标
func _to_vec2(sdk: RefCounted, raw: Variant, fallback: Vector2 = Vector2.ZERO) -> Vector2:
	if raw is Array and (raw as Array).size() >= 2:
		var arr: Array = raw as Array
		return Vector2(sdk.coerce_float(arr[0], fallback.x), sdk.coerce_float(arr[1], fallback.y))
	return fallback


# ------------------------------------------------------------------------------
# 3. 生命周期一：导入前预检（生成客户端确认弹窗的统计信息）
# ------------------------------------------------------------------------------
func inspect_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}

	# 创建会话上下文并检查用户是否已取消
	var session = sdk.create_session(host, options)
	if session.is_cancelled():
		return session.err_cancelled()

	# 按默认模板清洗用户配置项
	var opts: Dictionary = session.sanitize_options(_DEFAULT_OPTIONS)
	var include_hidden: bool = bool(opts["include_hidden"])

	# 解析源文件
	var parsed: Dictionary = _read_room_json(path)
	if not bool(parsed.get("ok", false)):
		return session.err_failed(str(parsed.get("reason", "parse_failed")))

	var doc: Dictionary = parsed["doc"] as Dictionary
	var room_name: String = sdk.coerce_string(doc.get("room_name", ""), "")
	var walls: Array = doc.get("walls", []) if (doc.get("walls", null) is Array) else []
	var doors: Array = doc.get("doors", []) if (doc.get("doors", null) is Array) else []
	var raw_tokens: Array = doc.get("tokens", []) if (doc.get("tokens", null) is Array) else []
	var lights: Array = doc.get("lights", []) if (doc.get("lights", null) is Array) else []

	# 统计棋子与隐藏元素数量
	var token_count: int = 0
	var hidden_count: int = 0
	for item: Variant in raw_tokens:
		if item is Dictionary:
			var is_hid: bool = sdk.coerce_bool((item as Dictionary).get("hidden", false), false)
			if is_hid:
				hidden_count += 1
				if not include_hidden:
					continue
			token_count += 1

	# 若存在合法的 http/https 远端底图 URL，登记到 remote_assets 供客户端预估下载量
	# 键为 URL 字符串，值为预估像素面积（宽 * 高）
	var remote_assets: Dictionary = {}
	var map_url: String = sdk.coerce_string(doc.get("map_image_url", ""), "").strip_edges()
	if map_url.begins_with("http://") or map_url.begins_with("https://"):
		remote_assets[map_url] = 600 * 400

	var counts: Dictionary = {
		"maps": 1,
		"walls": walls.size(),
		"doors": doors.size(),
		"characters": token_count,
		"objects": lights.size(),
		"hidden": hidden_count,
		"images": remote_assets.size(),
		"selected_images": remote_assets.size(),
		"records": 1 + walls.size() + doors.size() + token_count + lights.size(),
		"unsupported": 0,
	}

	# 使用 ok_inspect 自动计算文件 SHA-256 并补齐全部必填统计字段
	return session.ok_inspect(path, counts, remote_assets, int(parsed["decoded_bytes"]), room_name)


# ------------------------------------------------------------------------------
# 4. 生命周期二：正式转换并构建世界存档
# ------------------------------------------------------------------------------
func prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary:
	var sdk: RefCounted = _create_sdk()
	if sdk == null:
		return {"ok": false, "reason": "fu_sdk_not_found"}

	var session = sdk.create_session(host, options)
	if session.is_cancelled():
		return session.err_cancelled()

	# 当 path 为空时（例如无样本模式下的 verify-host 基础冒烟测试），直接输出合法空白世界
	if path.is_empty():
		var empty_builder = sdk.create_world_builder(session, 100.0)
		if not empty_builder.is_ready():
			return empty_builder.get_setup_result()
		if not empty_builder.finish_geometry_preview():
			return session.err_cancelled() if session.is_cancelled() else session.err_failed("preview_aborted")
		return empty_builder.build_result(0, 0)

	var opts: Dictionary = session.sanitize_options(_DEFAULT_OPTIONS)
	var include_hidden: bool = bool(opts["include_hidden"])
	var proxy: String = str(opts["proxy"])

	var parsed: Dictionary = _read_room_json(path)
	if not bool(parsed.get("ok", false)):
		return session.err_failed(str(parsed.get("reason", "parse_failed")))

	var doc: Dictionary = parsed["doc"] as Dictionary
	var units_per_cell: float = sdk.coerce_float(doc.get("units_per_cell", 100.0), 100.0)

	# 创建 WorldBuilder，传入每格对应的源坐标单位（100.0），底层自动按 64.0 / 100.0 缩放
	var builder = sdk.create_world_builder(session, units_per_cell)
	if not builder.is_ready():
		return builder.get_setup_result()

	# 声明本导入器需要启用的可选桌面模块（simple_fog 与 grid_alignment 在 v1.3.0 默认未启用，漏调会触发警告并导致组件停放 parked）
	builder.set_enabled_modules(["simple_fog", "grid_alignment"])

	# 将默认创建的初始楼层重命名为 JSON 中的房间名
	var room_name: String = sdk.coerce_string(doc.get("room_name", ""), "默认房间")
	builder.rename_floor(builder.get_active_floor_uid(), room_name)

	# 读取房间包围盒 [x, y, w, h]
	var b_arr: Array = doc.get("bounds", [0, 0, 600, 400]) if (doc.get("bounds", null) is Array) else [0, 0, 600, 400]
	var room_rect := Rect2(
		sdk.coerce_float(b_arr[0], 0.0) if b_arr.size() > 0 else 0.0,
		sdk.coerce_float(b_arr[1], 0.0) if b_arr.size() > 1 else 0.0,
		sdk.coerce_float(b_arr[2], 600.0) if b_arr.size() > 2 else 600.0,
		sdk.coerce_float(b_arr[3], 400.0) if b_arr.size() > 3 else 400.0
	)

	var walls: Array = doc.get("walls", []) if (doc.get("walls", null) is Array) else []
	var doors: Array = doc.get("doors", []) if (doc.get("doors", null) is Array) else []
	var tokens: Array = doc.get("tokens", []) if (doc.get("tokens", null) is Array) else []
	var lights: Array = doc.get("lights", []) if (doc.get("lights", null) is Array) else []
	var imported_token_count: int = 0
	for t_var: Variant in tokens:
		if t_var is Dictionary:
			var is_hid: bool = sdk.coerce_bool((t_var as Dictionary).get("hidden", false), false)
			if is_hid and not include_hidden:
				continue
			imported_token_count += 1
	var total_records: int = 1 + walls.size() + doors.size() + imported_token_count + lights.size()

	# ==================== 阶段一：写入墙体与门几何并提交预览 ====================
	session.report_progress("正在构建房间墙体与门窗...")
	builder.begin_bounds_preview(total_records, room_rect)

	for w_var: Variant in walls:
		if not (w_var is Dictionary):
			continue
		var w: Dictionary = w_var as Dictionary
		builder.add_segment_wall(
			sdk.coerce_string(w.get("id", ""), "wall"),
			sdk.coerce_string(w.get("name", ""), "墙体"),
			_to_vec2(sdk, w.get("p0", [0, 0])),
			_to_vec2(sdk, w.get("p1", [100, 0])),
			sdk.coerce_float(w.get("half_width", 8.0), 8.0)
		)

	for d_var: Variant in doors:
		if not (d_var is Dictionary):
			continue
		var d: Dictionary = d_var as Dictionary
		builder.add_segment_door(
			sdk.coerce_string(d.get("id", ""), "door"),
			sdk.coerce_string(d.get("name", ""), "门"),
			_to_vec2(sdk, d.get("p0", [0, 0])),
			_to_vec2(sdk, d.get("p1", [100, 0])),
			sdk.coerce_float(d.get("half_width", 6.0), 6.0),
			sdk.coerce_bool(d.get("is_open", false), false)
		)

	# 通知客户端完成第一阶段几何预览；若返回 false 说明用户点击了取消或宿主中止
	if not builder.finish_geometry_preview():
		return session.err_cancelled() if session.is_cancelled() else session.err_failed("几何预览已中止")

	# ==================== 阶段二：归档图片、放置底图、棋子与光源 ====================
	session.report_progress("正在放置底图、角色棋子与环境光源...")

	# 1. 若配置了远端底图 URL，调用 archive_remote_image 下载并转换为合法的 asset:// 路径
	var map_url: String = sdk.coerce_string(doc.get("map_image_url", ""), "").strip_edges()
	var map_sprite_ref: String = ""
	if map_url.begins_with("http://") or map_url.begins_with("https://"):
		map_sprite_ref = session.archive_remote_image(map_url, proxy)

	# 放置房间地板底图（center_src 为矩形中心点，size_src 为矩形宽高）
	builder.add_map_tile(
		"room_base_map",
		room_name + "底图",
		room_rect.position + room_rect.size * 0.5,
		room_rect.size,
		map_sprite_ref
	)

	# 2. 如果需要导入隐藏元素，可在当前楼层创建一个仅主持人可见（access = "host"）的专属图层
	var dm_layer_uid: String = ""
	if include_hidden:
		dm_layer_uid = builder.add_layer("主持人暗层", "entity", "host")

	# 3. 遍历创建角色棋子，并根据返回的新实体 ID 挂载战争迷雾视野
	for t_var: Variant in tokens:
		if session.is_cancelled():
			return session.err_cancelled()
		if not (t_var is Dictionary):
			continue
		var t: Dictionary = t_var as Dictionary
		var is_hidden: bool = sdk.coerce_bool(t.get("hidden", false), false)
		if is_hidden and not include_hidden:
			continue

		var can_all_operate: bool = sdk.coerce_bool(t.get("all_players", false), false)
		var perm_dict: Dictionary = {
			"gm_can_operate": true,
			"all_players_can_operate": can_all_operate,
		}
		# 若该棋子标记为隐藏，则将其放入刚才创建的主持人专属暗层
		var target_layer: String = dm_layer_uid if (is_hidden and not dm_layer_uid.is_empty()) else ""

		var token_entity_id: String = builder.add_token(
			sdk.coerce_string(t.get("id", ""), "token"),
			sdk.coerce_string(t.get("name", ""), "角色"),
			_to_vec2(sdk, t.get("pos", [0, 0])),
			_to_vec2(sdk, t.get("size", [100, 100]), Vector2(100.0, 100.0)),
			"",          # 无贴图时传空字符串，客户端会使用色块占位渲染
			0.0,         # 旋转弧度
			Vector2.ONE, # 额外缩放倍率
			is_hidden,   # 是否对普通玩家隐藏
			32.0,        # 碰撞占地半径（世界单位）
			false,       # 是否锁定位置
			perm_dict,   # 操控权限配置字典
			target_layer # 覆盖写入的目标图层 UID（空字符串表示写入当前楼层默认 entity 层）
		)

		# 若指定了正数视野半径，为该棋子挂载 360 度全向迷雾视野（注意 radius 单位为世界单位）
		var vision_r: float = sdk.coerce_float(t.get("vision_radius", 0.0), 0.0)
		if not token_entity_id.is_empty() and vision_r > 0.0:
			builder.attach_simple_vision(token_entity_id, vision_r, 360.0)

	# 4. 遍历创建不可见纯环境点光源
	for l_var: Variant in lights:
		if not (l_var is Dictionary):
			continue
		var l: Dictionary = l_var as Dictionary
		builder.add_point_light(
			sdk.coerce_string(l.get("id", ""), "light"),
			_to_vec2(sdk, l.get("pos", [0, 0])),
			sdk.coerce_float(l.get("radius_world", 384.0), 384.0),
			360.0,
			sdk.coerce_string(l.get("name", ""), "光源")
		)

	# 5. 开启桌面 64 世界单位标准方格网格与磁吸对齐
	builder.configure_grid_alignment(64.0, true)

	# 输出最终构建结果字典交给宿主烘焙落盘
	return builder.build_result(total_records, walls.size() + doors.size())
```

### 步骤 5：校验、构建、无头验证与实机安装运行

在工作区根目录按顺序执行以下命令即可完成验证与上线：

```powershell
# 1. 静态门禁校验（检查 UTF-8 无 BOM、plugin.json 字段规则、路径合法性与入口函数签名）
python shared/tools/fuvtt_cli.py validate room-json-demo

# 2. 构建打包（自动将 shared/sdk/fu_sdk/ 内嵌至包内 lib/fu_sdk/，生成 build/room-json-demo/room-json-demo.zip）
python shared/tools/fuvtt_cli.py build room-json-demo

# 3. （可选，需在 .env.local 配置 GODOT_BIN）使用无头引擎对测试文件跑一遍真实编译与序列化往返验证
python shared/tools/fuvtt_cli.py verify-host room-json-demo --sample path/to/sample_room.roomjson
```

**将构建好的插件安装进 Fu vtt 客户端（两种方式任选其一）**：

* **方式 A：本地 HTTP 免重启热更新（推荐日常开发调试）**

  1. 在终端运行：`python shared/tools/fuvtt_cli.py serve --host 127.0.0.1 --port 8765`。
  2. 打开 Fu vtt 客户端 -> 会话管理页 -> 插件面板，粘贴终端打印的 `http://127.0.0.1:8765/room-json-demo.zip` 完成首次安装。
  3. 后续修改代码后，只需执行 **`python shared/tools/fuvtt_cli.py build room-json-demo --bump-dev`**（自动将补丁版本号从 `0.1.0` 递增为 `0.1.1`），回到游戏插件面板点击“检查更新”即可免重启生效。

* **方式 B：离线原子同步直写客户端目录（无需启动 HTTP 服务）**

  1. 确保已在 `.env.local` 中填写 `FUVTT_INSTALL_DIR`（包含 `FUS.exe` 的游戏安装目录）。
  2. 执行 `python shared/tools/fuvtt_cli.py sync room-json-demo --allow-same-version`，工具会自动将插件解压至 `<FUVTT_INSTALL_DIR>/FUS_Data/session_plugins/` 并安全更新注册表与逐文件 SHA-256 哈希。
  3. 启动游戏客户端（若游戏已处于打开状态，进入会话管理页 -> 插件面板点击“刷新”即可加载）；在会话管理页点击“导入 .roomjson 房间”并选择 `sample_room.roomjson` 即可生成跑团存档。
  4. **注意事项**：请不要手工直接修改客户端已解压目录内的 `.gd` 文件，否则客户端防篡改校验会报 `plugin_files_changed` 并自动禁用插件。

**CLI 工具全部 7 个子命令速查表**（完整参数请参阅 [CLI 工具指南与排错速查表](CLI-and-Troubleshooting)）：

| 子命令 | 用途说明 | 常用参数说明 |
| :--- | :--- | :--- |
| `init` | 从三模式模板创建合规新插件骨架 | `<mod-name>`、`--mode {session-plugin,desktop-module,world-plugin}`、`--schema`、`--namespace`、`--pack-file`、`--name`、`--ext`、`--action-label`、`--description`、`--force` |
| `validate` | 执行三协议宿主等价静态契约与安全校验 | `<mod-name>` 或 `--all`、`--include-template` |
| `build` | 自动内嵌 `fu_sdk` / `fu_runtime` 并生成 `.zip` 或 `.fup` 包 | `<mod-name>` 或 `--all`、`--include-template`、`--bump-dev`、`--no-sdk`、`--godot-bin` |
| `serve` | 启动本地 HTTP 插件更新源服务（同时托管 `.zip` 与 `.fup`） | `--host 127.0.0.1`、`--port 8765` |
| `sync` | 离线原子部署到客户端插件目录并更新注册表 | `<mod-name>` 或 `--all`、`--include-template`、`--allow-same-version`、`--dry-run`、`--target-dir`、`--godot-bin` |
| `verify-host` | 调用隔离无头引擎编译全部脚本并执行契约或 FUS 宿主联动验证 | `<mod-name>` 或 `--all`、`--include-template`、`--sample <测试文件路径>`、`--godot-bin`、`--fus-repo [PATH]`、`--timeout 120` |
| `inspect-client` | 提取客户端 Embedded PCK 并巡检 Steam/Git 双源宿主契约变动 | `--extract`、`--source {auto,steam,git,both}`、`--git-ref`、`--fus-repo`、`--diff`、`--fail-on-change`、`--exe-path`、`--extracted-dir`、`--json` |

> **上一页**：[上手导读：双模架构、对象关系与常见问题](Getting-Started) · **下一页**：[局内模块上手与模板解析](In-World-Quickstart-and-Templates)
