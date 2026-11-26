# 进阶附录：SDK 内部架构与 `utils/` 原语

> 适用版本：`fu_sdk v1.3.0` & `fu_runtime v2.0.0` · 本页说明底层脚本组织方式与 4 个静态叶子工具脚本接口；常规业务开发优先使用 [FuSdk](Session-Import-Overview) 与 [FuRuntime](Runtime-Overview) 入口即可。

## 1. `fu_runtime` 无重复复用与 `fu_sdk` 六层 DAG

1. **清单驱动打包复用**：`shared/sdk/fu_runtime/runtime_manifest.json` 声明 `fu_runtime` 6 个运行期脚本及 6 个共享 `fu_sdk` 脚本（4 个 `utils/*.gd`、`LogBus` 与 `ModuleRegistry`），构建时自动注入 `<ns_root>/lib/`。
2. **三段相对路径解析**：`v2.gd` 与 Helper 基于 `get_script().resource_path` 解析同级与 `../fu_sdk/` 相对路径并检查 `ResourceLoader.exists` / `FileAccess.file_exists`，保证开发目录、`.zip` 与 `.pck` 运行行为一致。
3. **`fu_sdk` 六层无环依赖**：入口层（`v1.gd`）-> 宿主适配器（`host_v1_adapter.gd`，强约束实体 `components[0]` 为 `comp_visual`、`components[1]` 为 `comp_permission`）-> 日志层（`log_bus.gd`）-> 扩展 I/O 层（`modules/*.gd`）-> 分插件与注册表层（`plugins/*.gd`）-> 静态叶子工具层（`utils/*.gd`）。

## 2. `utils/` 静态加载方式

4 个工具脚本均继承 `RefCounted`、不声明 `class_name`、不调用 `load`/`preload`，上层按相对路径动态加载并缓存 `Script`：

```gdscript
var base_dir: String = (get_script() as Script).resource_path.split("::")[0].get_base_dir()
var val_utils: Script = load(base_dir.path_join("lib/fu_sdk/utils/validation_utils.gd")) as Script
var ok_uid: bool = val_utils.is_valid_uid(candidate_uid)
```

## 3. `utils/dag_cloner.gd`（`DagCloner`）

为重型校验与日志快照提供有界 DAG 深拷贝、4 档防抖记忆化（`heavy: 20`、`ring: 12`、`ghost: 128`、`ghost_prob: 128`）与字节/访问上限控制（`MAX_CLONE_VISITS = 2097152`、`DEFAULT_MAX_CLONE_BYTES = 16 MiB`、`LOG_BUS_MAX_CLONE_BYTES = 4 MiB`、`DEFAULT_MAX_DEPTH = 32`）：

### `safe_clone_variant(value, depth = 0, active_stack = [], visit_budget = [], max_bytes = 16 MiB, max_depth = 32) -> Variant`
对任意 `Variant` 执行有界深拷贝，超深、成环或超预算时安全裁剪。

### `safe_clone_node(value, depth, active_stack, tctx: DagTravCtx) -> Variant`
基于外部 `DagTravCtx` 遍历，支持查询 `limit_exceeded` / `depth_clipped` / `cycle_clipped`。

### `safe_clone_dict(raw, max_bytes = 16 MiB, max_depth = 32) -> Dictionary` / `safe_clone_validated_dict(...) -> Dictionary`
克隆顶层字典；后者额外返回 `{"ok": bool, "dict": Dictionary}` 以拒绝畸形超大输入。另有 `is_in_active_stack`、`packed_array_byte_cost` 及 12 个 `memo_*` 桶原语。

## 4. `utils/bounded_cloner.gd`（`BoundedCloner`）

提供 `FallbackCloneCtx`（64 槽环形记忆化）、`DndTravCtx` 与 4 类有界克隆/环检（`MAX_DEPTH = 32`、`DEFAULT_SIMPLE_BUDGET = 4096`、`DEFAULT_FALLBACK_BUDGET = 16384`、`DRAWING_FALLBACK_BUDGET = 2097152`）：

### `safe_clone_via_adapter` / `bounded_fallback_clone` / `bounded_fallback_clone_node`
优先走适配器深拷贝，缺失时回退至 64 槽有界克隆。

### `simple_clone_dict` / `simple_clone_array` / `simple_clone_var`
固定访问预算无记忆化克隆，预算耗尽时零 `null` 占位合成。

### `has_cycle` / `cycle_check_height` / `dnd_clone_dict` / `dnd_clone_var` / `dnd_clone_node`
支持对字典非标量键递归做环路检测与克隆。

### `clone_fog_overrides(value, depth = 0, stack = [], budget = []) -> Dictionary`
专为 `simple_fog` 设计，强制键为 `String` 并返回精确错误码（如 `fog_config_too_deep`、`invalid_fog_config_cycle`）；另有 `memo_get_int` / `memo_put_int`。

## 5. `utils/value_utils.gd` 与 `utils/validation_utils.gd`

* **`ValueUtils`（14 个静态方法）**：`parse_int_val`（拒绝 `String`/`bool`）、`parse_int64_str`（精确 64 位整数解析防静默溢出）、`coerce_bool`、`coerce_int`、`coerce_float`、`coerce_string`、`as_str`、`coerce_str_scalar`、`is_finite_color`、`is_unit_color`、`clamp_color`、`is_hex8_color`、`coerce_color_value`、`coerce_color_array`。
* **`ValidationUtils`（14 个静态方法）**：`is_valid_hex`、`is_valid_uid`（32 hex）、`is_valid_hex24`、`is_valid_hex64`、`strip_leading_bom`、`strip_bom_and_edges`、`has_nul`、`strip_nul`、`strip_control_and_edges`、`sanitize_line_text`、`has_control_chars`、`has_control_except_tab`、`component_id_from_script`、`is_unit_host`（排除 `entity_type == "map"`，检查可选中标志或非停放 `comp_unit`）。
