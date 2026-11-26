# 进阶附录：双模 SDK 内部架构与 `utils/` 安全克隆原语

> 本页面向需要理解 `fu_sdk v1.3.0` 与 `fu_runtime v2.0.0` 底层组织方式，或在自定义子脚本中直接复用 SDK 同款静态校验、标量强转与有界深拷贝原语的高阶开发者。常规业务开发优先使用各协议入口（`FuSdk` / `FuRuntime`）与 Helper API 即可。

## 1. `fu_runtime v2.0.0` 零重复复用架构（局内双协议）

面向 `fus.desktop-module.v1` 与 `fus.plugin.v2` 的 `shared/sdk/fu_runtime/` 严格遵循**不修改 `fu_sdk/` 既有 35 脚本、不复制任何克隆/校验/日志逻辑**的原则：

1. **打包清单驱动（`runtime_manifest.json`）**：`packager.py` 据此将 `fu_runtime` 6 个脚本（`v2.gd`、`desktop_api_helper.gd`、`hook_helper.gd`、`slot_helper.gd`、`comp_helper.gd`、`network_helper.gd`）打包至 `<ns_root>/lib/fu_runtime/`，并将 `shared_fu_sdk_scripts` 列出的 6 个 `fu_sdk` 共享脚本（4 个 `utils/*.gd`、`logging/log_bus.gd`、`plugins/module_registry.gd`）打包至 `<ns_root>/lib/fu_sdk/`。
2. **三段式相对路径解析（`_load_relative_script`）**：`v2.gd` 与各 Helper 通过 `(get_script() as Script).resource_path.split("::")[0].get_base_dir()`（附 `get_stack()` 与仓库开发路径回退）解析同级脚本及 `../fu_sdk/<rel>`，同时检测 `ResourceLoader.exists(p) or FileAccess.file_exists(p)`，使同一套代码在未打包开发目录、纯 `.zip`（`fus.desktop-module.v1`）与 `.pck`（`fus.plugin.v2`）中表现一致。
3. **`WeakRef` 单向依赖与无泄漏设计**：各 Helper 反向持有 `FuRuntime`、`ExtensionContext` 或 `LogBus` 时统一采用 `WeakRef`；仅在实例级 `_sub_script_cache` 中缓存 `Script` 资源句柄，退出 `_on_unregister()` 调用 `unbind()` 即可确保 `ObjectDB` 增量严格为 `0`。

---

## 2. `fu_sdk v1.3.0` 六层内部架构概览（35 个脚本无环 DAG）

打包时 CLI 会将 `shared/sdk/fu_sdk/` 全部 6 层共 35 个 `.gd` 脚本内嵌至插件包的 `lib/fu_sdk/` 目录，依赖方向严格自上而下、无任何循环引用：

1. **入口层（`v1.gd`，1 个脚本）**：提供 `FuSdk`、`ImportSession`、`WorldBuilder` 统一入口。
2. **宿主适配器层（`adapters/host_v1_adapter.gd`，1 个脚本）**：封装 `host_api = 1` 契约校验、`fus.practice.world` v3 模板生成、组件白名单与 `world.modules` 三级体积配额检查。
3. **结构化日志层（`logging/log_bus.gd`，1 个脚本）**：提供 `LogBus` 分级环形日志缓冲与宿主安全警告转发（`100` 条 / `7000` 字符防淹没上限）。
4. **扩展 I/O 子模块层（`modules/*.gd`，4 个脚本）**：`package_source.gd`、`asset_publisher.gd`、`entity_library_writer.gd`、`snappy.gd`。各模块保持自包含，不 `load()` `utils/` 或兄弟 `modules/*.gd`。
5. **分插件与模块治理层（`plugins/module_registry.gd` + 23 个 `plugins/*.gd`）**：包含模块启用治理注册表 `ModuleRegistry`，以及 5 个核心功能 SDK（`feature_*`）、9 个地图/视觉/候选插件 SDK 与 9 个玩法/规则/Playtest 阻塞插件 SDK。分插件内部仅通过 `WeakRef` 弱引用 `WorldBuilder`，保证导入结束后零引用环泄漏。
6. **公共叶子工具层（`utils/*.gd`，4 个脚本）**：`dag_cloner.gd`、`bounded_cloner.gd`、`value_utils.gd`、`validation_utils.gd`，为上层提供零外部依赖的静态深拷贝、环检测、类型强转与标识校验能力。

> **架构隔离与缓存规则**：4 个 `utils/*.gd` 脚本均以 `extends RefCounted` 开头，不声明 `class_name`、不调用 `preload()`，也不 `load()` 其他脚本；上层脚本通过实例级字典 `_util_scripts: Dictionary = {}` 按相对路径 `load()` 并缓存这些 `Script` 对象，不在工具脚本中反向保存任何调用方引用。

---

## 3. `fu_sdk/utils/` 静态加载与调用示例

### 模块速览卡片

* **一句话用途**：提供与 `fu_sdk` 内部完全一致的十六进制 UID/SHA-256 校验、UTF-8 BOM/NUL 清理、严格 64 位整数解析、颜色规整及有界深拷贝/环检测静态方法。
* **模块分类**：SDK 叶子工具脚本（`utils/*.gd`，4 个脚本，共 5 个内部类、26 个常量、60 个公开 `static func`）。
* **前置依赖与约束**：无外部依赖；脚本未声明 `class_name`，必须先用 `load(...) as Script` 加载到 `Script` 变量后再调用静态方法。

### 加载与静态方法调用示例（`gdscript`）

```gdscript
# 在自定义辅助脚本或 entry.gd 中动态加载 fu_sdk/utils/ 下的无 class_name 静态工具脚本：
var base_dir: String = (get_script() as Script).resource_path.split("::")[0].get_base_dir()
var val_utils: Script = load(base_dir.path_join("lib/fu_sdk/utils/validation_utils.gd")) as Script
var value_utils: Script = load(base_dir.path_join("lib/fu_sdk/utils/value_utils.gd")) as Script

if val_utils != null and value_utils != null:
	var clean_title: String = val_utils.strip_bom_and_edges(raw_title)
	var is_valid_id: bool = val_utils.is_valid_uid(candidate_uid)
	var parsed_id: Variant = value_utils.parse_int64_str("9007199254740991")
	var color_res: Dictionary = value_utils.coerce_color_value("#4d8ae6ff")
	if bool(color_res.get("ok", false)):
		var parsed_color: Color = color_res["color"]
```

> **开发态回退提示**：若脚本在未打包（`build` 前）的本地仓库直接运行，可参照 [清单规范与生命周期](Manifest-and-Lifecycle) 中的 `_load_sdk_script()` 模式，当 `lib/fu_sdk/utils/...` 不存在时回退拼接 `../../shared/sdk/fu_sdk/utils/...`。

---

## 4. 四个静态工具脚本完整方法参考

### 4.1 `utils/dag_cloner.gd`（`DagCloner`）— 有界 DAG 深拷贝与防抖记忆化

用于高安全性场景（`host_v1_adapter.gd`、`log_bus.gd`、`module_registry.gd`、`feature_entity_library.gd`、`feature_obstacle_authoring.gd` 与 `v1.gd`）对外部不可信或深度嵌套的数据结构执行有界深拷贝，内置**双层防抖记忆化（`heavy` / `ring` / `ghost` / `ghost_prob`）**、共享子树展开限流、循环引用截断及逐帧字节估算。

* **内置内部类（3 个）**：`DagMemoEntry`（记忆化缓存条目）、`DagMemoBucket`（按容器长度分桶的防抖记忆化桶）、`DagTravCtx`（单次遍历上下文，支持 `mode = "" | "validate" | "sanitize" | "estimate"` 与 `limit_exceeded` 溢出标志）。
* **核心常量（17 个）**：`MAX_CLONE_VISITS = 2097152`、`MAX_ESTIMATE_VISITS = 2097152`、`DEFAULT_MAX_CLONE_BYTES = 16 * 1024 * 1024`（`16 MiB`）、`LOG_BUS_MAX_CLONE_BYTES = 4 * 1024 * 1024`（`4 MiB`）、`DEFAULT_MAX_DEPTH = 32`、`MAX_DAG_MEMO_ENTRIES = 32`、`MAX_DAG_MEMO_HEAVY = 20`、`DAG_MEMO_RING_CAP = 12`、`DAG_MEMO_GHOST_CAP = 128`、`DAG_MEMO_GHOST_PROB_CAP = 128`、`DAG_MEMO_AGE_STEP = 256`、`DAG_MEMO_AGE_SHIFT = 8`、`DAG_MEMO_MIN_LOGICAL_NODES = 16`、`DAG_MEMO_MIN_HEIGHT = 1`、`MAX_DAG_LOGICAL_NODES_CLAMP = 1073741824`、`MAX_CLONE_SHARED_SUBTREE = 4096`、`MAX_CLONE_SHARED_UNFOLD = 8192`。

> **字节预算差异说明**：`LogBus` 日志上下文快照严格限制为 **`4 MiB`（`LOG_BUS_MAX_CLONE_BYTES`）** 以防单条日志内存膨胀；其余 4 个重型调用方及 `ImportSession` 默认上限为 **`16 MiB`（`DEFAULT_MAX_CLONE_BYTES`）**。

* **全部公开静态方法（18 个）**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `safe_clone_variant(value: Variant, depth: int = 0, active_stack: Array = [], visit_budget: Array = [], max_bytes: int = DEFAULT_MAX_CLONE_BYTES, max_depth: int = DEFAULT_MAX_DEPTH) -> Variant` | 对任意 `Variant` 执行有界 DAG 深拷贝（超深、成环或超字节/节点预算时安全裁剪）。 |
| `safe_clone_node(value: Variant, depth: int, active_stack: Array, tctx: DagTravCtx) -> Variant` | 基于外部传入的 `DagTravCtx` 执行单步遍历，供 `host_v1_adapter.gd` 等需要感知 `tctx.limit_exceeded` / `depth_clipped` / `cycle_clipped` 或 `estimate`/`validate`/`sanitize` 模式的调用方使用。 |
| `safe_clone_dict(raw: Dictionary, max_bytes: int = DEFAULT_MAX_CLONE_BYTES, max_depth: int = DEFAULT_MAX_DEPTH) -> Dictionary` | 便捷克隆顶层 `Dictionary`，非字典或失败时安全返回 `{}`。 |
| `safe_clone_validated_dict(raw: Dictionary, max_bytes: int = DEFAULT_MAX_CLONE_BYTES, initial_depth: int = 0, max_depth: int = DEFAULT_MAX_DEPTH) -> Dictionary` | 克隆并校验字典未发生深度/环/预算截断；成功返回 `{"ok": true, "dict": ...}`，发生截断或超限返回 `{"ok": false}`（供 `ModuleRegistry` 与 `feature_entity_library` 拒收畸形超大输入）。 |
| `is_in_active_stack(target: Variant, active_stack: Array) -> bool` | 通过 `is_same()` 判断容器是否位于当前递归栈中，拦截直接或间接循环引用。 |
| `packed_array_byte_cost(value: Variant, max_allowed: int = -1) -> int` | 估算 `PackedByteArray` / `PackedVector2Array` 等紧凑数组的内存字节成本。 |
| `memo_age_entry` / `memo_remove_ghost_at` / `memo_remove_ghost_prob_at` / `memo_push_ghost_prob` / `memo_find` / `memo_promote_ring_entry` / `memo_replace_ghost_at` / `memo_push_ghost` / `memo_pop_matching_ghost` / `memo_find_in_buckets` / `memo_store` / `memo_store_in_buckets` | 防抖记忆化桶维护与读写原语（12 个静态方法），供自定义重型遍历扩展复用。 |

### 4.2 `utils/bounded_cloner.gd`（`BoundedCloner`）— 4 类轻量有界克隆与环检测

为各分插件提供贴合不同校验语义的 4 类轻量级克隆与环检测实现，严格保留各模块既有预算与边界行为：

* **内置内部类（2 个）**：`FallbackCloneCtx`（64 槽环形逻辑节点记忆化）、`DndTravCtx`（支持字典非标量键递归的遍历与环检测上下文）。
* **核心常量（7 个）**：`MAX_DEPTH = 32`、`DEFAULT_SIMPLE_BUDGET = 4096`、`DEFAULT_FALLBACK_BUDGET = 16384`、`DRAWING_FALLBACK_BUDGET = 2097152`、`DEFAULT_DND_VISITS = 262144`、`DEFAULT_SHARED_UNFOLD = 8192`、`MEMO_BUCKET_CAP = 64`。
* **全部公开静态方法（14 个）**：

| 分组与方法签名 | 行为与边界说明 |
| :--- | :--- |
| **FallbackClone 模式**：`safe_clone_via_adapter(value, adapter = null, default_budget = DEFAULT_FALLBACK_BUDGET)`、`bounded_fallback_clone(value, depth = 0, active_stack = [], budget = [], default_budget = DEFAULT_FALLBACK_BUDGET, max_shared_unfold = DEFAULT_SHARED_UNFOLD)`、`bounded_fallback_clone_node(...)` | 优先通过适配器 `_safe_clone_variant` 克隆；适配器缺失时回退至 64 槽环形记忆化克隆，跳过容器/对象类字典键并复制 `Packed*Array`（`drawing.gd` 传入 `2097152` 预算，其余插件默认 `16384`）。 |
| **Simple Clone 无记忆化模式**：`simple_clone_dict(d, depth = 0, stack = [], budget = [], duplicate_packed = false)`、`simple_clone_array(...)`、`simple_clone_var(...)` | 保留 `[4096, false]` / `[32768, false]` 固定访问预算；预算耗尽时将 `budget[1]` 置为 `true` 并在数组/字典递归终止时**零 `null` 合成**（不会额外塞入 `null` 占位元素），且在 `depth >= 32` 时安全停止展开。 |
| **DnD 环检测与容器键克隆**：`has_cycle(v, depth = 0, stack = [], budget = [], max_visits = DEFAULT_DND_VISITS) -> bool`、`cycle_check_height(...) -> int`、`dnd_clone_dict(...)`、`dnd_clone_var(...)`、`dnd_clone_node(...)` | 供 `dnd_opportunity.gd` 使用：递归检测字典键与值中的环路，并在克隆时安全保留或裁剪超限 DAG。 |
| **迷雾配置专用克隆**：`clone_fog_overrides(value, depth = 0, stack = [], budget = []) -> Dictionary` | 供 `simple_fog.gd` 使用（默认 4096 预算）：强制所有字典键必须为 `String`，返回 `{"ok": true, "value": ...}` 或精确错误码 `"fog_config_too_deep"` / `"fog_config_too_large"` / `"invalid_fog_config_cycle"` / `"unknown_fog_config_key_type"`。 |
| **环形记忆化桶原语**：`memo_get_int(buckets: Dictionary, key: int, target: Variant) -> int`、`memo_put_int(buckets: Dictionary, key: int, target: Variant, val: int, bucket_cap: int = MEMO_BUCKET_CAP) -> void` | 固定容量（`64` 槽）按引用身份 `is_same()` 索引的整型指标缓存。 |

### 4.3 `utils/value_utils.gd`（`ValueUtils`）— 严格整数解析、标量强转与颜色规整

* **常量（2 个）**：`MAX_SAFE_FLOAT_INT: float = 9007199254740991.0`、`MIN_SAFE_FLOAT_INT: float = -9007199254740991.0`（IEEE-754 双精度安全整数边界）。
* **全部公开静态方法（14 个）**：

| 方法签名 | 用途与返回值说明 |
| :--- | :--- |
| `parse_int_val(v: Variant) -> Dictionary` | 严格整型解析：仅接受原生 `int` 或处于 JS 安全整数范围内的有限整数值 `float`，拒绝 `String` 与 `bool`；返回 `{"ok": bool, "value": int}`。 |
| `parse_int64_str(s: String) -> Variant` | 精确解析 64 位有符号十进制整数字符串（规避 Godot `String.to_int()` 溢出静默钳制）；合法返回 `int`，非法或超出 `int64` 范围返回 `null`。 |
| `coerce_bool(value: Variant, fallback: bool = false, strip_bom: bool = true) -> bool` | 安全布尔转换，可通过 `strip_bom` 控制是否循环剥离字符串头部 UTF-8 BOM。 |
| `coerce_int(value: Variant, fallback: int = 0, strict_int64: bool = true) -> int` | 安全 64 位整数转换，`strict_int64 = true` 时拒绝 `int64` 溢出值。 |
| `coerce_float(value: Variant, fallback: float = 0.0, require_finite: bool = true) -> float` | 安全浮点转换，`require_finite = true` 时拦截 `NaN` / `Inf` 返回 `fallback`。 |
| `coerce_string(value: Variant, fallback: String = "") -> String` | 严格 `TYPE_STRING` 校验（不剥离 BOM），非字符串类型返回 `fallback`。 |
| `as_str(value: Variant, fallback: String = "") -> String` | 仅接受 `String` 或 `StringName` 并转为 `String`，其余返回 `fallback`。 |
| `coerce_str_scalar(value: Variant, fallback: String = "") -> String` | 安全标量字符串化：接受 `String`、`StringName`、`NodePath`、`bool`、`int`、`float`，不会将 `Dictionary`/`Array`/`Object` 转为文本。 |
| `is_finite_color(c: Color) -> bool` / `is_unit_color(c: Color) -> bool` | 分别检查颜色四通道是否为有限浮点数，以及是否全部位于 `[0.0, 1.0]` 标准区间内。 |
| `clamp_color(c: Color, fallback: Color = Color.BLACK) -> Color` | 先替换非有限通道，再将 RGBA 钳位至 `[0.0, 1.0]`。 |
| `is_hex8_color(color_str: String) -> bool` | 严格校验 8 位十六进制颜色串 `#RRGGBBAA` 格式。 |
| `coerce_color_value(raw: Variant, fallback: Color = Color.BLACK) -> Dictionary` | 解析 `Color`、`[r,g,b(,a)]` 数组、`{r,g,b(,a)}` 字典或 HTML 颜色字符串并强制 `[0.0, 1.0]` 区间，返回 `{"ok": bool, "color": Color}`。 |
| `coerce_color_array(raw: Variant) -> Variant` | 将颜色输入解析为保留原始浮点数值（不提前钳位）的 4 元 `[r, g, b, a]` 数组；不匹配时原样返回 `raw`，供 `grid_alignment` 做范围校验。 |

### 4.4 `utils/validation_utils.gd`（`ValidationUtils`）— 十六进制标识、BOM/控制字符清理与宿主判定

无常量，提供 **14 个公开静态方法**：

| 方法签名 | 用途与规则说明 |
| :--- | :--- |
| `is_valid_hex(val: String, expected_len: int, allow_uppercase: bool = false) -> bool` | 校验定长十六进制字符串。 |
| `is_valid_uid(uid: String) -> bool` | 校验标准 32 位小写十六进制 UID（用于 `floor_uid`、`layer_uid`、`entity_id`、`scene_uid` 等）。 |
| `is_valid_hex24(val: String) -> bool` | 校验 24 位小写十六进制 ID（如 `dice` 组合与记录 ID）。 |
| `is_valid_hex64(val: String, allow_uppercase: bool = false) -> bool` | 校验 64 位十六进制 SHA-256 或修订号（`backpack` 传入 `allow_uppercase = true`，其余模块传 `false`）。 |
| `strip_leading_bom(text: String) -> String` | 循环剥离字符串头部连续 UTF-8 BOM（`0xFEFF`）。 |
| `strip_bom_and_edges(text: String) -> String` | 循环剥离头部 BOM 与首尾空白直至不动点，防止“空白 + BOM”绕过单次 `strip_edges()`。 |
| `has_nul(text: String) -> bool` / `strip_nul(text: String) -> String` | 检测或移除字符串中的 NUL 字节（`0x00`）；无 NUL 时走零拷贝快速路径。 |
| `strip_control_and_edges(text: String) -> String` | 剥离 NUL、头部 BOM 及首尾空白（用于 `portal` 配对键等严格标识清洗）。 |
| `sanitize_line_text(text: String) -> String` | 清理单行日志文本中的 `\r` 与 NUL 字节。 |
| `has_control_chars(text: String, include_c1: bool = false) -> bool` | 检测 ASCII 控制字符（`< 32` 或 `== 127`）；`include_c1 = true` 时同步拦截 C1 控制字符（`127..159`）。 |
| `has_control_except_tab(text: String) -> bool` | 检测控制字符但允许水平制表符 `\t`（ASCII 9）。 |
| `component_id_from_script(script_path: String) -> String` | 从组件脚本路径提取规范组件 ID（取文件名并剥离 `"comp_"` 前缀，如 `comp_scene_box.gd -> "scene_box"`）。 |
| `is_unit_host(entity: Dictionary) -> bool` | 判断实体是否具备单位宿主资格：排除 `entity_type == "map"`，当 `selectable_in_select_mode == true` 或挂载了非停放 `comp_unit.gd` 时返回 `true`。 |

> **上一页**：[CLI 工具指南、安装流程与排错速查表](CLI-and-Troubleshooting) · **返回**：[首页：能力边界与全局 API 索引](Home)
