# 核心 API（二）：`WorldBuilder` 世界构建器全方法手册

> 本页收录 `WorldBuilder` 的全部公开接口，涵盖空白世界初始化、两阶段流式预览、多楼层与 4 类权限图层、多场景分区（最多 64 场景）、底图与角色棋子、5 类多边形与两点线段障碍物、视野光源、场景传送盒（Scene Box）以及网格与模块数据持久化。

## `WorldBuilder` 概述

通过 `sdk.create_world_builder(session, source_units_per_cell)` 创建，提供构建多场景、多楼层、权限图层、地图贴图、角色棋子、物理障碍物、光源视野、场景传送盒以及扩展模块状态的高阶语义接口。

## 1. 世界初始化、坐标换算与构建结果输出

### `setup(session: ImportSession, source_units_per_cell: float = 150.0) -> Dictionary`

* **用途**：初始化（或重置）空白世界字典、初始默认楼层（`"1F"`）及其默认三图层（`"map"` / `"entity"` / `"obstacle"`），并计算坐标缩放比例。注意：若在 `sdk.create_world_builder(session, units)` 时已经传入了非空 `session` 且尚未写入任何实体，再次以相同参数调用 `setup()` 会直接复用已有空白世界而不会重复初始化。

* **参数**：

  * `session` (`ImportSession`，必填)：当前导入会话实例。

  * `source_units_per_cell` (`float`，可选，默认 `150.0`)：源文件每 1 格对应的源坐标长度（内部自动钳位 `>= 0.0001`）。

* **返回值**：`Dictionary`。成功时返回 `{"ok": true}`；失败时返回 `{"ok": false, "reason": "<错误码>"}`（例如 `"missing_import_session"`、`"host_adapter_unavailable"` 或宿主 `empty_world` 异常原因）。

### `is_ready() -> bool`

* **用途**：检查构建器是否已成功完成世界初始化并处于可写入状态。

* **参数**：无。

* **返回值**：`bool`（`true` 为就绪，`false` 为未初始化或初始化失败）。

### `get_setup_result() -> Dictionary`

* **用途**：获取最近一次 `setup()` 的返回结果字典。典型写法：若 `not builder.is_ready()`，直接 `return builder.get_setup_result()`。

* **参数**：无。

* **返回值**：`Dictionary`（`{"ok": true}` 或 `{"ok": false, "reason": "..."}`）。

### `get_source_to_world_scale() -> float`

* **用途**：读取当前构建器将源坐标换算为 Fu vtt 世界坐标的乘法系数（即 `64.0 / source_units_per_cell`）。例如当 `source_units_per_cell = 100.0` 时，返回 `0.64`。适用于需要将源数据中的视野半径或光照半径手动折算为世界单位的场景（`radius_world = radius_src * builder.get_source_to_world_scale()`）。

* **参数**：无。

* **返回值**：`float`。

### `to_world_pos(pos_src: Vector2) -> Vector2`

* **用途**：将源坐标系下的二维坐标点换算为 Fu vtt 世界坐标系下的坐标点（若输入含 `NaN`/`Inf` 会先安全归零再乘以缩放比）。

* **参数**：`pos_src` (`Vector2`，必填) — 源坐标系位置。

* **返回值**：`Vector2` — 换算后的世界坐标位置。

### `get_world() -> Dictionary`

* **用途**：获取底层正在构建的原始世界字典引用（一般仅用于高级调试断言，常规插件请勿直接手工修改内部结构，最后统一调用 `build_result()` 输出）。

* **参数**：无。

* **返回值**：`Dictionary`。

### `build_result(source_record_count: int = 0, merged_wall_count: int = 0) -> Dictionary`

* **用途**：在 `prepare_import()` 结束时调用，汇总已写入的实体总数与唯一贴图资源数，生成并返回符合客户端落盘要求的最终结果字典。

* **参数**：

  * `source_record_count` (`int`，可选，默认 `0`)：本次处理的总源记录条数（用于填充返回统计信息，负数会自动归零）。

  * `merged_wall_count` (`int`，可选，默认 `0`)：本次生成的墙体/障碍物合并统计数（负数会自动归零）。

* **返回值**：`Dictionary`。若构建器未就绪则返回错误字典 `{"ok": false, "reason": "..."}`；成功时返回结构如下：

| 返回字典字段路径 | 类型 | 字段含义说明 | 
| ----- | ----- | ----- | 
| `ok` | `bool` | 固定为 `true`。 | 
| `world` | `Dictionary` | 完整的 Fu vtt `fus.practice.world` (v3) 世界存档字典。 | 
| `counts.entities` | `int` | 世界中实际写入的实体总数量（底图 + 棋子 + 物件 + 墙门 + 文本 + 光源 + 传送盒）。 | 
| `counts.assets` | `int` | 本次导入引用的唯一有效贴图资源数量。 | 
| `counts.source_records` | `int` | 传入的 `source_record_count` 统计值。 | 
| `counts.merged_walls` | `int` | 传入的 `merged_wall_count` 统计值。 | 

## 2. 流式画布预览控制（两阶段预览协议）

### `begin_bounds_preview(total_items: int, source_bounds: Rect2) -> void`

* **用途**：在 `prepare_import()` 开始写入几何实体前调用，告知客户端本次预计导入的条目总数与地图整体边界矩形（源坐标系），使客户端预览窗口能自动对焦并按比例渲染流式加载动画。

* **参数**：

  * `total_items` (`int`，必填)：预计写入的几何与贴图实体总数。

  * `source_bounds` (`Rect2`，必填)：源坐标系下的地图矩形范围 `Rect2(x, y, width, height)`（内部会自动按缩放系数转为世界范围）。

* **返回值**：无（`void`）。

### `finish_geometry_preview() -> bool`

* **用途**：在第一阶段（墙体、门窗、文字等轻量几何体）写入完毕、准备进入第二阶段（下载重型贴图与写入角色/底图）之前调用，通知客户端刷新几何预览画面。

* **参数**：无。

* **返回值**：`bool`。返回 `true` 表示预览正常推进，可继续执行阶段二；返回 `false` 表示用户已取消导入或宿主预览管线中止，此时应立即停止后续操作并返回 `session.err_cancelled()`（若 `session.is_cancelled()` 为真）或 `session.err_failed(...)`。

## 3. 楼层（Floor）与权限图层（Layer）管理

每个世界最多容纳 `512` 个楼层，单楼层最多 `256` 个图层，全存档最多 `4096` 个图层。楼层和图层的唯一标识均为 32 位小写十六进制字符串（`floor_uid` / `layer_uid`）。

### `add_floor(name: String, color: Color = Color(0.28, 0.65, 0.40), activate: bool = false) -> String`

* **用途**：新增一个楼层，并自动为该楼层创建默认的 `"map"`（全员可见）、`"entity"`（全员可见）和 `"obstacle"`（仅主持可见）三个标准图层。若当前世界已启用多场景（调用过 `configure_entry_scene` 或 `add_scene`），新楼层会自动归入当前活动场景。

* **参数**：

  * `name` (`String`，必填)：楼层显示名称（如 `"酒馆二楼"`，最长 96 字符，超出自动截断）。

  * `color` (`Color`，可选，默认 `Color(0.28, 0.65, 0.40)`)：楼层在客户端楼层切换栏中的标识颜色。

  * `activate` (`bool`，可选，默认 `false`)：若设为 `true`，创建后立即将该楼层切换为构建器当前的活动写入楼层（后续不传 `layer_uid_override` 的 `add_map_tile` / `add_token` / `add_wall` 等调用都将默认写入该楼层）。

* **返回值**：`String`。成功时返回 32 位 `floor_uid`；若超出 512 层上限或未初始化，记录警告并返回空字符串 `""`。

### `set_active_floor(floor_uid: String) -> bool`

* **用途**：将指定楼层设为世界默认打开的活动楼层，同时将构建器后续添加实体的默认目标楼层切换到该楼层（若已启用多场景，还会自动同步切换所属的活动场景）。

* **参数**：`floor_uid` (`String`，必填) — 目标楼层的 32 位 UID。

* **返回值**：`bool`（成功返回 `true`；`floor_uid` 不存在时记录警告并返回 `false`）。

### `rename_floor(floor_uid: String, new_name: String) -> bool`

* **用途**：修改已有楼层的显示名称。最常见的用途是将 `create_world_builder` 自动创建的初始默认楼层（原名 `"1F"`）重命名为源文件中的首张地图名：`builder.rename_floor(builder.get_active_floor_uid(), "地下一层")`。

* **参数**：

  * `floor_uid` (`String`，必填)：目标楼层的 32 位 UID。

  * `new_name` (`String`，必填)：新的楼层名称（最长 96 字符，若为空则回退为 `"1F"`）。

* **返回值**：`bool`（成功返回 `true`，失败返回 `false`）。

### `get_active_floor_uid() -> String`

* **用途**：获取构建器当前活动写入楼层的 32 位 `floor_uid`。

* **参数**：无。

* **返回值**：`String`（未初始化时返回 `""`）。

### `add_layer(name: String, kind: String = "entity", access: String = "all", floor_uid: String = "", viewers: Array = [], locked: bool = false, visible: bool = true, persistent: bool = true) -> String`

* **用途**：在指定楼层（默认当前活动楼层）中创建一个自定义图层，常用于创建“仅主持人可见的陷阱/暗门提示层”或“特定玩家可见的区域层”。拿到返回的 `layer_uid` 后，将其传入各实体创建方法的 `layer_uid_override` 参数即可把实体精确放入该图层。

* **参数**：

  * `name` (`String`，必填)：图层名称（如 `"DM 暗门与陷阱"`，最长 96 字符）。

  * `kind` (`String`，可选，默认 `"entity"`)：图层职能类别，仅允许以下 4 个枚举值（非法值自动回退为 `"entity"`）：

    * `"map"`：地图背景底图层；

    * `"entity"`：角色棋子、道具、文字、图钉、光源与场景传送盒层；

    * `"obstacle"`：物理墙体、门窗与遮光障碍物层；

    * `"area"`：空间触发/区域标记层。

  * `access` (`String`，可选，默认 `"all"`)：图层可见权限策略，仅允许以下 3 个枚举值：

    * `"all"`：主持人与全体玩家均可见；

    * `"host"`：仅主持人（GM/DM）可见，普通玩家客户端完全不可见；

    * `"players"`：主持人与 `viewers` 列表指定的特定玩家可见。

  * `floor_uid` (`String`，可选，默认 `""`)：所属楼层的 32 位 UID；留空 `""` 时添加到当前活动楼层。

  * `viewers` (`Array`，可选，默认 `[]`)：当 `access == "players"` 时允许查看该图层的玩家标识字符串数组（最多 `128` 项，每项最长 `160` 字符）。

  * `locked` (`bool`，可选，默认 `false`)：是否在桌面编辑器中默认锁定该图层防止误拖动。

  * `visible` (`bool`，可选，默认 `true`)：图层初始眼睛开关是否为显示状态。

  * `persistent` (`bool`，可选，默认 `true`)：图层是否随存档持久化保存。

* **返回值**：`String`。成功时返回新图层的 32 位 `layer_uid`；超出单层 256 / 全局 4096 上限或楼层不存在时记录警告并返回 `""`。

### `get_layer_uid(kind: String, floor_uid: String = "") -> String`

* **用途**：查询指定楼层（留空则为当前活动楼层）下某种类别（`"map"` / `"entity"` / `"obstacle"` / `"area"`）首个图层的 32 位 `layer_uid`。

* **参数**：

  * `kind` (`String`，必填)：图层类别字符串。

  * `floor_uid` (`String`，可选，默认 `""`)：目标楼层 UID；留空表示当前活动楼层。

* **返回值**：`String`（找到返回 32 位 `layer_uid`，不存在返回 `""`）。

### `get_floor_layers(floor_uid: String = "") -> Array`

* **用途**：获取指定楼层（留空则为当前活动楼层）下全部图层的完整配置字典列表副本。

* **参数**：`floor_uid` (`String`，可选，默认 `""`) — 目标楼层 UID。

* **返回值**：`Array`，数组每个元素为一个图层 `Dictionary`，包含以下字段：

| 图层字典字段 | 类型 | 说明 | 
| ----- | ----- | ----- | 
| `layer_uid` | `String` | 32 位十六进制图层唯一 ID | 
| `name` | `String` | 图层显示名称 | 
| `kind` | `String` | `"map"` / `"entity"` / `"obstacle"` / `"area"` | 
| `access` | `String` | `"all"` / `"host"` / `"players"` | 
| `viewers` | `Array` | 指定可见玩家 ID 数组 | 
| `visible` | `bool` | 是否可见 | 
| `locked` | `bool` | 是否锁定 | 
| `persistent` | `bool` | 是否持久化 | 

## 4. 多场景分区管理（Scene，单存档上限 64 个场景）

当源战役包含多张彼此独立的地图（例如“小镇街道”、“酒馆室内”、“森林营地”）时，可使用本组 API 启用多场景模式。每个楼层互斥归属于唯一一个场景，且每个场景至少保留 1 个楼层。

> **兼容规则说明**：若导入全程不调用本节的 `configure_entry_scene` 或 `add_scene`，`has_scenes_configured()` 保持为 `false`，客户端载入存档时会自动把所有楼层归入默认单场景。一旦调用了 `configure_entry_scene` 或 `add_scene`，多场景目录即被激活。注意场景封面图参数 `cover_asset` 仅接受空字符串 `""` 或已归档的 64 位小写十六进制 `asset://<sha256>.(png|jpg|jpeg|webp|bmp)` 引用（非法路径会自动清空并记录警告，不会导致创建失败）。

| 方法签名 | 参数类型与用途说明 | 返回值说明 | 
| ----- | ----- | ----- | 
| `has_scenes_configured() -> bool` | 无参数。检查当前世界是否已激活多场景分区目录。 | `bool`（已激活返回 `true`，单场景模式返回 `false`）。 | 
| `configure_entry_scene(scene_name: String = "主场景", initial_floor_name: String = "", cover_asset: String = "") -> String` | 将世界初始化自带的首个默认楼层包装为“入口场景”（新玩家进入房间时默认加载的场景）。`scene_name`：入口场景名称；`initial_floor_name`：非空时顺带重命名该初始楼层；`cover_asset`：可选 `asset://` 封面图。 | `String`。成功返回入口场景的 32 位 `scene_uid`；失败返回 `""`。 | 
| `add_scene(scene_name: String, initial_floor_name: String = "1F", floor_color: Color = Color(0.32, 0.56, 0.44), cover_asset: String = "", make_active: bool = true) -> String` | 新建一个独立场景，并自动为其创建首个专属楼层及默认 `map`/`entity`/`obstacle` 三图层（若此前尚未调用 `configure_entry_scene`，内部会先自动保护性初始化入口场景）。`make_active = true` 时自动将构建器当前写入目标切换到该新场景的首层。 | `String`。成功返回新场景的 32 位 `scene_uid`；若场景总数超过 `64` 上限或楼层超过 `512` 上限，记录警告并返回 `""`。 | 
| `add_floor_to_scene(scene_uid: String, floor_name: String, color: Color = Color(0.28, 0.65, 0.40), make_default: bool = false, make_active: bool = false) -> String` | 向指定的已有场景追加一个新楼层（例如为“酒馆”场景追加“二楼”）。`make_default`：是否设为玩家切入该场景时默认显示的楼层；`make_active`：是否同时切换为构建器当前写入楼层。 | `String`。成功返回新楼层的 32 位 `floor_uid`；失败返回 `""`。 | 
| `set_active_scene(scene_uid: String, floor_uid: String = "", mark_host_visited: bool = true) -> bool` | 切换主持人当前所在的活动场景与构建器当前写入楼层。`floor_uid` 留空时自动选中该场景的默认楼层；`mark_host_visited = true` 时将该场景标记为主持人已访问（配合场景盒 `"visited_unlock"` 预览策略）。 | `bool`（成功返回 `true`，失败返回 `false`）。 | 
| `set_entry_scene(scene_uid: String) -> bool` | 将指定的已有场景设为新玩家加入战役时的默认入口场景。 | `bool`。 | 
| `rename_scene(scene_uid: String, new_name: String) -> bool` | 修改指定场景的名称（最长 96 字符）。 | `bool`。 | 
| `set_scene_cover_asset(scene_uid: String, cover_asset: String) -> bool` | 设置或清空指定场景的缩略封面图（仅限 `""` 或合法 `asset://<64位sha256>.<ext>`）。 | `bool`。 | 
| `set_scene_host_view(scene_uid: String, camera_pos_src: Vector2, camera_zoom: Vector2 = Vector2.ONE, active_floor_uid: String = "") -> bool` | 保存主持人在该场景下的初始摄像机中心点（传入源坐标 `camera_pos_src`，内部自动换算为世界坐标）、缩放倍率 `camera_zoom` 与停留楼层 `active_floor_uid`。 | `bool`。 | 
| `set_scene_default_floor(scene_uid: String, floor_uid: String) -> bool` | 指定某个已属于 `scene_uid` 的楼层作为进入该场景时的默认显示楼层。 | `bool`。 | 
| `move_floor_to_scene(floor_uid: String, target_scene_uid: String, make_default: bool = false) -> bool` | 将一个已有楼层迁移到另一个目标场景下。注意：若原所属场景仅剩 1 个楼层，为防止产生空场景会拒绝迁移并返回 `false`。 | `bool`。 | 
| `get_entry_scene_uid() -> String` | 无参数。查询当前入口场景的 32 位 `scene_uid`。 | `String`（未配置多场景时返回 `""`）。 | 
| `get_active_scene_uid() -> String` | 无参数。查询当前活动场景的 32 位 `scene_uid`。 | `String`。 | 
| `get_scene_uids() -> Array[String]` | 无参数。按顺序返回当前世界所有场景的 32 位 `scene_uid` 字符串列表。 | `Array[String]`。 | 
| `get_scene_floor_uids(scene_uid: String = "") -> Array[String]` | 查询指定场景（留空则为当前活动场景）包含的所有楼层 `floor_uid` 列表。 | `Array[String]`。 | 
| `get_scene_default_floor_uid(scene_uid: String = "") -> String` | 查询指定场景（留空则为当前活动场景）的默认楼层 `floor_uid`。 | `String`。 | 
| `get_scene_for_floor(floor_uid: String = "") -> String` | 反查指定楼层（留空则为当前活动楼层）所属的场景 `scene_uid`。 | `String`。 | 
| `get_scene_layer_uid(scene_uid: String, kind: String, floor_uid: String = "") -> String` | 直接按“场景 -> 楼层（留空取场景默认楼层） -> 图层类别（`map`/`entity`/`obstacle`/`area`）”三级定位目标图层的 `layer_uid`。 | `String`（未命中返回 `""`）。 | 

## 5. 地图底图、角色棋子、静态物件、文本与矢量绘图

本节所有创建实体的方法在成功时均返回 **32 位小写十六进制 `entity_id` 字符串**（由 `source_id` 确定性哈希生成），失败时返回空字符串 `""`。

* 所有方法均提供 `layer_uid_override: String = ""` 可选参数：留空时自动写入当前活动楼层的对应默认层（`add_map_tile` 写入 `"map"` 层，其余写入 `"entity"` 层）；若传入跨楼层或跨场景的任意合法 `layer_uid`，构建器会自动反查该图层所属的真实 `floor_uid` 并正确绑定成员关系，无需先切换活动楼层。

### `add_map_tile(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "", locked: bool = false) -> String`

* **用途**：在地图底图层（默认 `"map"` 层）放置一张背景地图贴图。

* **参数**：

  * `source_id` (`String`，必填)：源数据中的唯一标识字符串（如 `"map_tavern_1f"`，同一世界内请保持各实体 `source_id` 唯一，否则生成的 `entity_id` 会重复）。

  * `name` (`String`，必填)：底图显示名称（为空时默认回退 `"未命名物品"`）。

  * `center_src` (`Vector2`，必填)：底图**矩形中心点**在源坐标系下的坐标（注意：若源数据给出的是左上角 `top_left` 与宽高 `size`，中心点计算公式为 `top_left + size * 0.5`）。

  * `size_src` (`Vector2`，必填)：底图在源坐标系下的原始宽高（最小钳位为 `Vector2(4.0, 4.0)`）。

  * `sprite_ref` (`String`，必填)：由 `session.archive_remote_image` 或 `AssetPublisher` 返回的 `asset://...` 贴图路径，或传 `""` 使用默认灰色底板。

  * `rotation_rad` (`float`，可选，默认 `0.0`)：顺时针旋转角度（**单位为弧度**；若源数据为角度制 `deg`，请传入 `deg_to_rad(deg)` 或 `deg * PI / 180.0`）。

  * `scale` (`Vector2`，可选，默认 `Vector2.ONE`)：在网格自动换算基础上的额外缩放倍率（非零有限值，支持负值镜像翻转，如水平翻转传 `Vector2(-1.0, 1.0)`）。

  * `hidden` (`bool`，可选，默认 `false`)：是否对玩家隐藏该实体。

  * `layer_uid_override` (`String`，可选，默认 `""`)：显式指定写入的目标图层 UID。

  * `locked` (`bool`，可选，默认 `false`)：是否锁定该底图防止在桌面中被误选中拖动（地图底图通常建议传 `true` 或按需设置）。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `add_token(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, footprint_radius: float = 32.0, locked: bool = false, permission_state: Dictionary = {}, layer_uid_override: String = "") -> String`

* **用途**：在实体层（默认 `"entity"` 层）创建一个可作为单位交互的角色/怪物棋子（内部自动设置 `entity_type = "unit"` 并挂载单位标识）。后续可将返回的 `entity_id` 传给 `attach_simple_vision()` 为其赋予迷雾视野。

* **参数**：

  * `source_id`、`name`、`center_src`、`size_src`、`sprite_ref`、`rotation_rad`、`scale`、`hidden`、`locked`、`layer_uid_override`：含义与 `add_map_tile` 完全相同（默认目标层为 `"entity"`）。

  * `footprint_radius` (`float`，可选，默认 `32.0`)：棋子的物理碰撞与门洞通行判定半径（**单位为 Fu vtt 世界单位**，合法范围 `[0.5, 4096.0]`；标准 1 格体型单位的半径恰为半格 `32.0`）。

  * `permission_state` (`Dictionary`，可选，默认 `{}`)：控制哪些玩家可以拖动和操作该棋子的权限字典。支持以下字段：

| `permission_state` 字段名 | 类型 | 默认行为与用途说明 | 
| ----- | ----- | ----- | 
| `gm_can_operate` | `bool` | 主持人是否可操作，一般固定设为 `true`。 | 
| `all_players_can_operate` | `bool` | 是否允许房间内所有玩家操控该棋子（玩家公共角色设为 `true`，怪物/NPC 设为 `false`）。 | 
| `owner_player_ids` | `PackedStringArray` 或 `Array` | 拥有专属操控权的指定玩家账号 ID 列表（无指定时可省略或传 `PackedStringArray()`）。 | 
| `owners_csv` | `String` | 可选的逗号分隔拥有者标识文本，通常传 `""` 即可。 | 

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `add_object_sprite(source_id: String, name: String, center_src: Vector2, size_src: Vector2, sprite_ref: String, rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "", locked: bool = false) -> String`

* **用途**：在实体层（默认 `"entity"` 层）放置一个普通的静态场景装饰道具贴图（如桌椅、宝箱、篝火贴图，内部 `entity_type = "object"`，不作为角色单位参与单位轮序）。

* **参数**：与 `add_map_tile` 完全一致（默认写入 `"entity"` 图层）。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `add_text_note(source_id: String, text: String, center_src: Vector2, size_src: Vector2, font_size: float = 24.0, hidden: bool = false, layer_uid_override: String = "") -> String`

* **用途**：在地图上直接渲染一段常驻显示的平面文字标签（如房间区域名称标注 `"炼金实验室"`）。

* **参数**：

  * `source_id` (`String`，必填)：源记录唯一 ID。

  * `text` (`String`，必填)：要显示的文本内容（上限 `65536` 字符，超出自动截断）。

  * `center_src` (`Vector2`，必填)：文本框中心源坐标。

  * `size_src` (`Vector2`，必填)：文本框源宽高。

  * `font_size` (`float`，可选，默认 `24.0`)：字号大小（自动钳位在 `[1.0, 4096.0]` 之间）。

  * `hidden` (`bool`，可选，默认 `false`)：是否对玩家隐藏。

  * `layer_uid_override` (`String`，可选，默认 `""`)：覆盖目标图层 UID。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `add_text_pin(source_id: String, text: String, center_src: Vector2, name: String = "", keep_screen_size: bool = true, size_src: Vector2 = Vector2(48.0, 60.0), hidden: bool = false, layer_uid_override: String = "") -> String`

* **用途**：在地图上放置一个挂载了笔记组件（`comp_entity_note.gd`）的交互式“地图图钉”（适合承载长篇房间描述、DM 剧情旁白或外部 VTT 的地图日记图钉）。

* **参数**：

  * `source_id` (`String`，必填)：源记录唯一 ID。

  * `text` (`String`，必填)：图钉内包含的正文笔记内容（上限 `32768` 字符，超出自动截断）。

  * `center_src` (`Vector2`，必填)：图钉放置位置的源坐标。

  * `name` (`String`，可选，默认 `""`)：图钉标题标签；传空时自动截取 `text` 前 32 个字符作为标题。

  * `keep_screen_size` (`bool`，可选，默认 `true`)：缩放地图画布视野时，图钉图标是否保持恒定的屏幕视觉大小。

  * `size_src` (`Vector2`，可选，默认 `Vector2(48.0, 60.0)`)：图钉实体在源坐标系下的基础尺寸。

  * `hidden` (`bool`，可选，默认 `false`)：是否对玩家隐藏。

  * `layer_uid_override` (`String`，可选，默认 `""`)：覆盖目标图层 UID。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `add_vector_drawing(source_id: String, name: String, center_src: Vector2, size_src: Vector2, paths_local: Array, fill_color: Color = Color.TRANSPARENT, line_color: Color = Color(0.086, 0.227, 0.275), rotation_rad: float = 0.0, scale: Vector2 = Vector2.ONE, hidden: bool = false, layer_uid_override: String = "") -> String`

* **用途**：在地图上添加自由手绘折线或带颜色填充的矢量多边形装饰图案（无物理碰撞阻挡；若需要阻挡移动或视线的墙体，请使用本页第 6 节障碍物 API）。

* **参数**：

  * `source_id` (`String`，必填)、`name` (`String`，必填)、`center_src` (`Vector2`，必填)、`size_src` (`Vector2`，必填)：实体标识、名称、中心点与包围盒尺寸（源坐标）。

  * `paths_local` (`Array`，必填)：由一条或多条路径组成的数组（上限 `8192` 条路径，总点数上限 `800,000`）。每条路径为**相对于 `center_src` 的局部坐标点列表**，每个点既可以传 `Vector2(x, y)`，也可以直接传 JSON 解析出的二元数组 `[x, y]` 或对象 `{"x": x, "y": y}`（例如一条三角形路径：`[[0, -50], [50, 50], [-50, 50]]`）。

  * `fill_color` (`Color`，可选，默认 `Color.TRANSPARENT`)：多边形内部填充色；当透明度 `a > 0.0` 且路径点数 `>= 3` 时，内部会自动执行三角剖分生成填充面。

  * `line_color` (`Color`，可选，默认深蓝灰 `Color(0.086, 0.227, 0.275)`)：路径描边颜色。

  * `rotation_rad` (`float`，默认 `0.0`)、`scale` (`Vector2`，默认 `Vector2.ONE`)、`hidden` (`bool`，默认 `false`)、`layer_uid_override` (`String`，默认 `""`)：旋转弧度、缩放、隐藏状态与目标图层覆盖。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

## 6. 物理与视野障碍物：多边形轮廓与两点线段自动挤出

Fu vtt 支持 5 种语义角色的障碍物（默认写入当前活动楼层的 `"obstacle"` 图层）。插件只需提交障碍物的几何形状，客户端宿主在导入落盘阶段会自动执行布尔运算并烘焙物理碰撞与迷雾遮光组件。

**5 种障碍物角色（`kind`）行为对照表**：

| `kind` 取值 | 对应快捷方法 | 物理移动阻挡 | 战争迷雾视线阻挡 | 局内可交互开关 | 适用跑团场景 | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| `"wall"` | `add_wall` / `add_segment_wall` | 阻挡移动 | 阻挡视线 | 否 | 普通实心石墙、砖墙、洞穴岩壁 | 
| `"door"` | `add_door` / `add_segment_door` | 关闭时阻挡，打开时通行 | 关闭时阻挡，打开时透光 | 是 | 木门、铁门、暗门（由 `is_open` 控制初始开关状态） | 
| `"window"` | `add_window` / `add_segment_window` | 关闭时阻挡，打开时通行 | 不阻挡视线（可透视） | 是 | 窗户、射击孔 | 
| `"glass"` | `add_glass_wall` / `add_segment_glass_wall` | 始终阻挡移动 | 不阻挡视线（透明） | 否 | 透明结界、玻璃幕墙、铁栅栏、悬崖栏杆 | 
| `"air"` | `add_air_cutout` | 挖空区域（解除阻挡） | 挖空区域（解除遮挡） | 否 | 在大块实心墙体内部挖出走廊或房间空腔（布尔减法） | 

**何时用“多边形方法” vs 何时用“两点线段方法”**：

* 若源数据中的墙体已经是**具有面积的闭合多边形顶点序列**（例如贴合洞穴边缘的不规则石柱或厚墙块），使用 `add_polygon_obstacle` 或 `add_wall` / `add_door` / `add_window` / `add_glass_wall` / `add_air_cutout`。

* 若源数据中的墙体是**没有面积的“起点 `p0` -> 终点 `p1`”单条线段**（例如 Universal VTT `.uvtt` 或 Foundry VTT 的线段墙体），**必须使用 `add_segment_*` 系列方法**——SDK 会先将两端点平移到局部中点附近，再按指定半厚度 `half_width_src` 沿法线挤出为合法的 4 顶点闭合矩形，可彻底避免大坐标下的浮点数精度坍缩。

**多边形参数 `polygons_src` 的数据格式说明**：
`polygons_src` 是一个 `Array`，用于表达一个或多个相对于 `center_src` 的局部闭合多边形面（每个环至少包含 `3` 个顶点，不足 3 个点的退化环会自动跳过并记警告）。数组元素支持以下两种写法：

1. **无内孔的普通闭合环**：直接传入点列表，如 `[ [[x1, y1], [x2, y2], [x3, y3], [x4, y4]] ]`（每个点可为 `[x, y]`、`{"x": x, "y": y}` 或 `Vector2(x, y)`）。

2. **带内部镂空孔洞的多边形面**：传入包含 `"outer"`（外轮廓环）与 `"holes"`（内孔环列表）的 `Dictionary`，SDK 会自动执行多边形布尔扣洞裁剪后再三角剖分：

   ```gdscript
   var hollow_wall_faces: Array = [
       {
           "outer": [[-200, -200], [200, -200], [200, 200], [-200, 200]],
           "holes": [
               [[-100, -100], [100, -100], [100, 100], [-100, 100]]
           ]
       }
   ]
   ```

**多边形与两点线段障碍物全方法表**：

| 方法签名 | 参数类型与用途说明 | 返回值说明 | 
| ----- | ----- | ----- | 
| `add_polygon_obstacle(source_id: String, name: String, center_src: Vector2, polygons_src: Array, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 通用闭合多边形障碍物创建入口。`center_src`：障碍物锚点源坐标；`polygons_src`：相对 `center_src` 的局部多边形面数组；`kind`：上述 5 种角色之一；`is_open_door`：仅 `door`/`window` 时生效，表示初始是否处于敞开状态；`enabled`：是否启用物理阻挡。 | `String`。成功返回 32 位 `entity_id`；若无任何有效闭合面则返回 `""`。 | 
| `add_wall(source_id: String, name: String, center_src: Vector2, polygons_src: Array, enabled: bool = true, layer_uid_override: String = "") -> String` | `add_polygon_obstacle(..., "wall")` 的语义快捷方法，创建多边形实心墙。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_door(source_id: String, name: String, center_src: Vector2, polygons_src: Array, is_open: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | `add_polygon_obstacle(..., "door", is_open)` 的语义快捷方法，创建多边形门。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_window(source_id: String, name: String, center_src: Vector2, polygons_src: Array, is_open: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | `add_polygon_obstacle(..., "window", is_open)` 的语义快捷方法，创建多边形窗户。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_glass_wall(source_id: String, name: String, center_src: Vector2, polygons_src: Array, enabled: bool = true, layer_uid_override: String = "") -> String` | `add_polygon_obstacle(..., "glass")` 的语义快捷方法，创建透明阻挡墙。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_air_cutout(source_id: String, name: String, center_src: Vector2, polygons_src: Array, enabled: bool = true, layer_uid_override: String = "") -> String` | `add_polygon_obstacle(..., "air")` 的语义快捷方法，创建墙体内部的空气挖空区域。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_segment_obstacle(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, kind: String = "wall", is_open_door: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 通用两点线段障碍物创建入口。`p0_src`、`p1_src`：线段起点与终点的源绝对坐标（非局部坐标）；`half_width_src`：向两侧法线挤出的半厚度（源单位，即墙体总厚度的一半，内部最小钳位 `0.5`）。 | `String`。成功返回 32 位 `entity_id`；若线段退化（长度过短或非有限数）则记警告并返回 `""`。 | 
| `add_segment_wall(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段实心墙快捷方法。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_segment_door(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, is_open: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段门快捷方法，`is_open` 控制初始是否打开。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_segment_window(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, is_open: bool = false, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段窗户快捷方法。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `add_segment_glass_wall(source_id: String, name: String, p0_src: Vector2, p1_src: Vector2, half_width_src: float = 6.0, enabled: bool = true, layer_uid_override: String = "") -> String` | 两点线段透明玻璃墙快捷方法。 | `String`（32 位 `entity_id` 或 `""`）。 | 
| `extrude_segment_to_quad(p0: Vector2, p1: Vector2, half_width: float = 6.0, min_length: float = 0.5) -> PackedVector2Array` | 纯几何计算辅助方法：将局部坐标线段 `p0 -> p1` 按半宽 `half_width` 挤出为 4 个顶点的矩形环。若线段长度小于 `min_length` 或面积退化，返回空的 `PackedVector2Array()`。 | `PackedVector2Array`（含 4 个顶点或为空）。 | 

## 7. 光源、视野、传送门、场景传送盒与通用组件挂载

### `add_point_light(source_id: String, center_src: Vector2, radius_world: float, view_angle_deg: float = 360.0, name: String = "Light", hidden: bool = false, enabled: bool = true, size_src: Vector2 = Vector2(32.0, 32.0), layer_uid_override: String = "") -> String`

* **用途**：一步创建一个在桌面上隐藏灰色占位框、仅提供照明效果的纯环境光源锚点实体（如壁炉火光、魔法灯柱）。

* **参数**：

  * `source_id` (`String`，必填)：源记录唯一 ID。

  * `center_src` (`Vector2`，必填)：光源在源坐标系下的中心位置。

  * `radius_world` (`float`，必填)：光照照射半径，**注意单位为 Fu vtt 世界单位（`64.0` = 1 格）**。若源数据的半径是以源像素为单位，请先乘以 `builder.get_source_to_world_scale()`。

  * `view_angle_deg` (`float`，可选，默认 `360.0`)：扇形照射张角（角度制 `0.0 ~ 360.0`，`360.0` 为全向圆周光源）。

  * `name` (`String`，可选，默认 `"Light"`)：光源实体名称。

  * `hidden` (`bool`，默认 `false`)、`enabled` (`bool`，默认 `true`)、`size_src` (`Vector2`，默认 `Vector2(32.0, 32.0)`)、`layer_uid_override` (`String`，默认 `""`)：隐藏状态、光源初始开关、锚点尺寸与目标图层覆盖。

* **返回值**：`String` — 32 位 `entity_id`（失败返回 `""`）。

### `attach_simple_vision(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, requires_light: bool = false, enabled: bool = true) -> bool`

* **用途**：为已创建的角色棋子（`add_token` 返回的 `entity_id`）挂载战争迷雾视野组件（`comp_simple_vision.gd`）。

* **参数**：

  * `entity_id` (`String`，必填)：目标实体的 32 位 ID。

  * `radius` (`float`，可选，默认 `640.0`)：最大可视半径，**单位为 Fu vtt 世界单位**（默认 `640.0` 相当于 10 格距离）。

  * `view_angle_deg` (`float`，可选，默认 `360.0`)：视野扇形角度（`0.0 ~ 360.0`）。

  * `requires_light` (`bool`，可选，默认 `false`)：是否需要环境存在光源才能看清（`false` 相当于自带黑暗视觉，黑暗中也能在半径内看清；`true` 表示普通视力，无光处不可见）。

  * `enabled` (`bool`，可选，默认 `true`)：是否初始启用该视野。

* **返回值**：`bool`（挂载成功返回 `true`；实体不存在或与场景盒互斥时返回 `false`）。

### `attach_simple_light(entity_id: String, radius: float = 640.0, view_angle_deg: float = 360.0, enabled: bool = true) -> bool`

* **用途**：为已存在的有贴图实体（例如玩家手持火把棋子或篝火道具贴图）附加发光照明组件（`comp_simple_light.gd`）。

* **参数**：

  * `entity_id` (`String`，必填)：目标实体的 32 位 ID。

  * `radius` (`float`，可选，默认 `640.0`)：发光半径（**Fu vtt 世界单位**）。

  * `view_angle_deg` (`float`，可选，默认 `360.0`)：发光角度（`0.0 ~ 360.0`）。

  * `enabled` (`bool`，可选，默认 `true`)：是否初始点亮。

* **返回值**：`bool`。

### `attach_portal(entity_id: String, pair_key: String) -> bool`

* **用途**：为已创建的实体挂载同存档配对传送门组件（`comp_portal.gd`）。两个挂载了相同 `pair_key` 的实体会自动组成双向传送门（常用于连接一楼与二楼的楼梯口）。

* **参数**：

  * `entity_id` (`String`，必填)：目标实体的 32 位 ID。

  * `pair_key` (`String`，必填)：配对键字符串（如 `"tavern_stairs_1f_2f"`；SDK 内部会自动把非 32 位十六进制的普通业务名称确定性哈希为合规的 32 位小写 hex 配对码，只需保证配对双方传入相同的字符串即可）。

* **返回值**：`bool`。

### `attach_unit_marker(entity_id: String) -> bool`

* **用途**：为普通实体补充挂载单位标记组件 `comp_unit.gd`（注：`add_token` 内部已默认将 `entity_type` 设为 `"unit"`，一般仅在需要将普通物件升级为单位标记时调用）。

* **参数**：`entity_id` (`String`，必填)。

* **返回值**：`bool`。

### `suppress_entity_fallback_box(entity_id: String) -> bool`

* **用途**：当某个锚点实体故意不设置贴图（`sprite_ref == ""`）时，调用此方法可将其占位色块设为完全透明并关闭默认灰色边框显示（`add_point_light` 内部已自动调用）。

* **参数**：`entity_id` (`String`，必填)。

* **返回值**：`bool`。

### `add_scene_box(source_id: String, name: String, center_src: Vector2, target_scene_uid: String, side_cells: float = 1.5, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = [], hidden_from_players: bool = false, locked: bool = false, layer_uid_override: String = "") -> String`

* **用途**：在当前场景地图上放置一个标准的正方形“场景传送盒（Scene Box）”物件，供主持人或玩家点击跳转到 `target_scene_uid` 指向的另一个场景（例如在酒馆一楼角落放置通往“地下墓穴”场景的入口盒）。

* **参数**：

  * `source_id` (`String`，必填)、`name` (`String`，必填)、`center_src` (`Vector2`，必填)：唯一标识、盒子显示标题与源坐标中心点。

  * `target_scene_uid` (`String`，必填)：由 `configure_entry_scene` 或 `add_scene` 返回的目标场景 32 位 `scene_uid`（必须存在于当前世界的场景目录中）。

  * `side_cells` (`float`，可选，默认 `1.5`)：正方形传送盒的边长格数（`1.5` 格即 `96.0` 世界单位；内部自动钳位在 `[72.0, 256.0]` 世界单位区间内）。

  * `cover_asset` (`String`，可选，默认 `""`)：盒子表面缩略图，仅接受 `""` 或合法 `asset://<64位sha256>.(png|jpg|jpeg|webp|bmp)`。

  * `preview_policy` (`String`，可选，默认 `"visited_unlock"`)：玩家对目标场景封面的可见预览策略，支持以下 3 个枚举值：

    * `"visited_unlock"`：主持人或玩家访问过目标场景后解锁预览缩略图；

    * `"always_public"`：始终对玩家公开展示目标场景预览；

    * `"cover_only"`：仅展示静态封面图，不暴露场景实时状态。

  * `all_players_can_enter` (`bool`，可选，默认 `true`)：是否允许全体玩家自行点击进入目标场景；若设为 `false` 且 `owner_player_ids` 为空，则自动设为仅主持人可触发（`"host_only"`）。

  * `owner_player_ids` (`Array`，可选，默认 `[]`)：特定允许触发进入的玩家 ID 列表。

  * `hidden_from_players` (`bool`，默认 `false`)、`locked` (`bool`，默认 `false`)、`layer_uid_override` (`String`，默认 `""`)：对玩家隐藏该盒子、锁定位置与目标图层覆盖。

* **返回值**：`String` — 32 位 `entity_id`（若 `target_scene_uid` 非法或未找到，记警告并返回 `""`）。

### `attach_scene_box(entity_id: String, target_scene_uid: String, cover_asset: String = "", preview_policy: String = "visited_unlock", all_players_can_enter: bool = true, owner_player_ids: Array = []) -> bool`

* **用途**：将一个已存在的普通静态物件实体（如 `add_object_sprite` 创建的实体）升级为场景传送盒（内部会自动将其尺寸方正化并重置缩放为单位比例）。

  * **互斥约束**：不能挂载在底图（`"map"` 层）实体上，也不能与角色单位（`unit`）、障碍物（`obstacle`）、传送门（`portal`）、迷雾视野/光源（`simple_vision` / `simple_light`）等 14 类功能组件共存于同一实体。

* **参数**：含义与 `add_scene_box` 对应同名参数一致。

* **返回值**：`bool`（成功返回 `true`，冲突或目标不存在返回 `false`）。

### `attach_component(entity_id: String, script_path: String, state: Dictionary = {}, parked: bool = false) -> bool`

* **用途**：底层通用组件追加方法，按组件脚本路径向指定实体追加可选 ECS 组件（自动保护索引 `0` 视觉组件与索引 `1` 权限组件不被覆盖，并基于 `O(1)` 哈希表快速定位实体）。优先推荐使用上方的强类型语义方法（`attach_simple_vision`、`attach_portal` 等）。

* **参数**：

  * `entity_id` (`String`，必填)：目标实体 32 位 ID。

  * `script_path` (`String`，必填)：宿主内置组件 `res://...` 脚本路径。

  * `state` (`Dictionary`，可选，默认 `{}`)：组件状态纯数据字典。

  * `parked` (`bool`，可选，默认 `false`)：是否以停放（暂不激活）状态写入。

* **返回值**：`bool`。

## 8. 桌面网格对齐与自定义模块扩展数据持久化

Fu vtt 世界存档提供一个 `world.modules` 纯数据扩展分区，允许插件写入桌面网格参数，或以插件自身 `id` 为键保存结构化跑团业务数据（如导入的角色属性表、法术位摘要等）。宿主对该分区实施三级体积配额限制：**单个模块条目 `<= 16 MiB`、全部模块总和 `<= 24 MiB`、整份世界存档 `<= 30 MiB`**。

### `configure_grid_alignment(cell_size: float = 64.0, snap_enabled: bool = true, offset: Vector2 = Vector2.ZERO, color: Color = Color(0.5, 0.55, 0.65, 0.7), line_width: float = 1.0, snap_strength: float = 0.1) -> bool`

* **用途**：配置世界存档的桌面方格网格参数（自动写入内置 `"grid_alignment"` 模块状态）。

* **参数**：

  * `cell_size` (`float`，可选，默认 `64.0`)：单格边长（世界单位，通常保持标准值 `64.0`）。

  * `snap_enabled` (`bool`，可选，默认 `true`)：拖动棋子时是否开启网格磁吸对齐。

  * `offset` (`Vector2`，可选，默认 `Vector2.ZERO`)：网格原点平移偏移量（世界单位）。

  * `color` (`Color`，可选，默认半透明蓝灰 `Color(0.5, 0.55, 0.65, 0.7)`)：网格线颜色与透明度。

  * `line_width` (`float`，可选，默认 `1.0`)：网格线像素粗细。

  * `snap_strength` (`float`，可选，默认 `0.1`)：磁吸吸附强度。

* **返回值**：`bool`（写入成功返回 `true`）。

### `sanitize_module_data(value: Variant) -> Variant`

* **用途**：递归清洗准备写入扩展模块的数据结构，确保其 100% 为可序列化的纯数据（将 `NaN`/`Inf` 浮点数归零为 `0.0`，将超过 32 层嵌套深度或非纯数据对象置为 `null`）。

* **参数**：`value` (`Variant`，必填) — 待清洗的字典、数组或标量值。

* **返回值**：`Variant` — 清洗后的安全纯数据副本。

### `can_fit_module_state(module_id: String, version: int, state: Dictionary, max_world_bytes: int = 31457280) -> bool`

* **用途**：在正式调用 `set_module_state` 前进行体积预检，测试将该 `state` 写入后是否同时满足“单模块 `<= 16 MiB`、模块总区 `<= 24 MiB`、整份世界 `<= max_world_bytes`（默认 `30 MiB`）”三项上限。当导入大型战役包时，可利用此方法实现渐进裁剪（例如体积超限时先省略次要日志文本再重试预检）。

* **参数**：

  * `module_id` (`String`，必填)：模块唯一标识，须匹配 `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$`（最长 `128` 字符，通常直接使用插件自身的 `id`）。

  * `version` (`int`，必填)：插件自定义的数据结构版本号（正整数，如 `1`）。

  * `state` (`Dictionary`，必填)：待写入的状态字典。

  * `max_world_bytes` (`int`，可选，默认 `31457280` 即 `30 MiB`)：整份世界存档最大允许字节数。

* **返回值**：`bool`（完全装得下返回 `true`，任一配额超限或 `module_id` 格式非法返回 `false`）。

### `set_module_state(module_id: String, version: int, state: Dictionary) -> bool`

* **用途**：向 `world.modules` 正式写入（或覆盖更新）指定模块的扩展纯数据字典（内部会自动执行纯数据清洗与 `16 MiB / 24 MiB` 配额核验，存档最多允许 `128` 个模块条目）。

* **参数**：`module_id` (`String`，必填)、`version` (`int`，必填)、`state` (`Dictionary`，必填) — 含义同 `can_fit_module_state`。

* **返回值**：`bool`（写入成功返回 `true`；ID 非法或超出体积配额时记录警告并返回 `false`）。

> **上一页**：[核心 API（一）：FuSdk 与 ImportSession](https://github.com/Penguin134/fuvtt-forge/wiki/API-Facade-and-Session) · **下一页**：[扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules)
