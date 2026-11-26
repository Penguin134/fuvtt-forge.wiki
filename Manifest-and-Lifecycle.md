# 插件清单规范（`plugin.json`）与双模生命周期

> 本页详细定义 Fu vtt 三类插件协议（**`fus.session-plugin.v1`**、**`fus.desktop-module.v1`**、**`fus.plugin.v2`**）的 `plugin.json` 字段校验规则、`.zip`/`.fup` 归档安全与禁用二进制门禁、`fu_sdk`/`fu_runtime` 构建期注入机制，以及两套入口生命周期规范。

---

## 1. 三协议清单规范（`plugin.json` 全字段定义）

每个 Fu vtt 插件必须在插件根目录（打包后位于 `.zip` 或 `.fup` 根目录）包含一份 **`plugin.json`**，编码必须为 **UTF-8 无 BOM**（不含 `EF BB BF` 字节头）。

### 1.1 通用顶层字段（三协议共用）

| 字段名 | JSON 类型 | 是否必填 | 取值约束与客观用途说明 |
| :--- | :--- | :--- | :--- |
| `schema` | `string` | **必填** | 协议标识常量：`"fus.session-plugin.v1"` \| `"fus.desktop-module.v1"` \| `"fus.plugin.v2"` |
| `host_api` | `int` | **必填** | `fus.session-plugin.v1` 必须为 `1`；`fus.desktop-module.v1` 与 `fus.plugin.v2` 允许 `1` 或 `2`（推荐 `2`，原生整型） |
| `scope` | `string` | v1 必填 / 局内可选 | `v1` 必须为 `"session"`；局内协议允许 `""`（或省略/`null`）、`"desktop"`、`"world"`、`"hybrid"` |
| `id` | `string` | **必填** | 插件唯一标识，匹配 `^[a-z][a-z0-9_]{0,63}$`（小写字母开头，1..64 字符） |
| `version` | `string` | **必填** | 语义化版本号 `^[0-9]+\.[0-9]+\.[0-9]+(?:[-+][a-zA-Z0-9._-]+)?$`（客户端更新比较仅认前 3 段数字） |
| `name` | `string` | **必填** | 插件展示名称，非空，长度 `1..80` 字符 |
| `description` | `string` 或 `null` | 可选 | 功能简述，长度上限 `2000` 字符 |
| `settings` | `object[]` | v1 必填 / 局内可选 | 配置项定义数组（`<= 32` 项）。`v1` 即使无配置项也须填 `[]`；局内模式可省略（写入 `registry.json` 时自动归一为 `[]`） |

### 1.2 协议专属字段对比

#### A. 局外导入专属字段（`fus.session-plugin.v1`，或在 `fus.plugin.v2` 混合模式下可选启用）

| 字段名 | JSON 类型 | 约束与用途 |
| :--- | :--- | :--- |
| `entry` | `string` | 局外导入入口相对路径（如 `"entry.gd"`），匹配 `^[a-zA-Z0-9_-]+(?:/[a-zA-Z0-9_-]+)*\.gd$`，须继承 `RefCounted` 并实现 `inspect_import` & `prepare_import` |
| `import_extensions` | `string[]` | 导入文件扩展名数组（不含点号），`v1` 硬必填且至少 `1` 项（上限 `8` 项，每项 `^[a-z0-9]{1,12}$`） |
| `import_action_label` | `string` | 可选；导入菜单按钮文案 |

#### B. 局内模块专属字段（`fus.desktop-module.v1` & `fus.plugin.v2`）

| 字段名 | JSON 类型 | 约束与用途 |
| :--- | :--- | :--- |
| `pack_file`（别名 `pck`） | `string` | **`fus.desktop-module.v1` 不支持设置**（设置非空值或归档含 `.pck` 会报 `invalid_plugin_pack`）；**`fus.plugin.v2`** 通常为 `"content.pck"`（匹配 `^[a-zA-Z0-9_.-]+\.pck$`，若省略或 `""` 则以纯 `.zip` 方式挂载） |
| `modules`（或单对象 `module`） | `object[]` | **局内必填**（`1..16` 项），每项描述一个可挂载的桌面/世界模块（见下表） |

**`modules[]` 单个模块对象字段表**：

| 字段名 | 类型 | 必填 | 约束与用途 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | **必填** | 匹配 `^[a-z][a-z0-9_]{0,63}(?:\.[a-z0-9_]{1,63})*$`（`<= 128` 字符），且必须属于当前插件命名空间（`plugin_id`、`plugin_id.*`、`mod.<plugin_id>` 或 `mod.<plugin_id>.*`） |
| `display_name`（别名 `name`） | `string` | **必填** | 模块选择面板显示名称（`1..80` 字符） |
| `entry_scene`（别名 `path`） | `string` | **必填** | 必须为 `res://mods/<plugin_id>/.../*.tscn` 或 `res://external_modules/<plugin_id>/.../*.tscn`（不含 `..`，且文件精确大小写存在） |
| `version` | `int` | 可选 | 模块内部版本号（默认 `1`，须 `>= 1`） |
| `local_only` | `bool` | 按模式区分 | **`fus.desktop-module.v1` 必须显式为 `true`**；`fus.plugin.v2` 为 `false` 表示参与联机握手与同步 |
| `network_version` | `int` | 按模式区分 | **`fus.desktop-module.v1` 必须为 `0`**；`fus.plugin.v2` 当 `local_only == false` 时须显式提供非负整数（推荐 `>= 1`） |
| `isolated_lifecycle` | `bool` | 可选 | 是否支持局部热启停 |
| `probe_before_network_enable` | `bool` | 可选 | 联机启用前是否先探测就绪 |
| `requires` / `conflicts` / `suppresses` | `string[]` | 可选 | 前置依赖、互斥与压制模块 ID 列表（每项上限 `32` 个） |
| `description` / `disable_effect` | `string` | 可选 | 模块说明与停用后果提示（`<= 2000` 字符） |

### 1.3 `settings` 配置项对象字段（三协议通用）

| 字段名 | JSON 类型 | 必填 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | **必填** | 匹配 `^[a-z][a-z0-9_]{0,63}$` 且插件内唯一 |
| `type` | `string` | **必填** | **仅允许 `"bool"` 或 `"string"`**（数值参数请用 `"string"` 承载并在脚本内强转解析） |
| `label` | `string` | **必填** | 界面显示标签，长度 `1..80` 字符 |
| `default` | `boolean` / `string` | **必填** | 类型必须与 `type` 匹配（`string` 默认值 `<= 2048` 字符） |
| `placeholder` | `string` | 可选 | 仅 `"string"` 类型输入框占位提示 |

### 1.4 局内双协议 `plugin.json` 示例

**`fus.desktop-module.v1` 示例（纯 ZIP 直挂，`local_only: true`）**：

```json
{
  "schema": "fus.desktop-module.v1",
  "host_api": 2,
  "scope": "desktop",
  "id": "crit_banner",
  "version": "0.1.0",
  "name": "暴击横幅表现",
  "modules": [
    {
      "id": "mod.crit_banner",
      "display_name": "暴击横幅表现",
      "entry_scene": "res://mods/crit_banner/module.tscn",
      "version": 1,
      "network_version": 0,
      "local_only": true,
      "isolated_lifecycle": true
    }
  ],
  "settings": [
    {"id": "enable_overlay", "type": "bool", "label": "启用覆盖层", "default": true}
  ]
}
```

**`fus.plugin.v2` 示例（`.fup` + `content.pck`，支持联机同步与自定义组件）**：

```json
{
  "schema": "fus.plugin.v2",
  "host_api": 2,
  "scope": "world",
  "id": "aura_marker",
  "version": "0.1.0",
  "name": "光环战术标记",
  "pack_file": "content.pck",
  "modules": [
    {
      "id": "aura_marker.core",
      "display_name": "光环战术标记",
      "entry_scene": "res://external_modules/aura_marker/feature_aura_marker.tscn",
      "version": 1,
      "network_version": 1,
      "local_only": false,
      "isolated_lifecycle": true,
      "requires": ["feature_edit_mode", "feature_component_sync", "feature_component_library"]
    }
  ]
}
```

### 1.5 归档安全、`.fup` 结构与硬性配额

| 校验项目 | 硬性限制 | 说明 |
| :--- | :--- | :--- |
| 文本编码 | UTF-8 无 BOM | 所有 `.json`、`.gd`、`.md`、`.cfg`、`.tscn`、`.tres` 禁止携带 BOM |
| `plugin.json` 与 `SHA256SUMS.txt` | 各 `<= 128 KiB` | `.fup` 中 `SHA256SUMS.txt` 必须校验覆盖 `plugin.json` 与 `pack_file`，且 `content.pck` 须以 `GDPC` 魔数开头 |
| 归档条目与体积 | 条目 `2 .. 1000` 个；单文件与归档 `<= 64 MiB`，解压 `<= 256 MiB` | 超限抛 `plugin_file_limit`、`plugin_download_limit` 或 `plugin_expanded_limit` |
| 禁用二进制文件 | 不允许 `.dll`, `.exe`, `.so`, `.dylib`, `.gdextension`, `.bat`, `.cmd`, `.ps1`, `.sh` | 触发 `unsafe_plugin_binary` 拒绝 |
| 局内全局 `class_name` | **不支持声明**（注释/字符串字面量外） | 触发 `global_class_name_not_allowed` 拒绝 |
| 路径合法性 | POSIX `/` 分隔，无符号链接，无大小写碰撞 | 拒绝 `\`、`:`、`..`、尾随 `.`/空格及 `0xA000` / NTFS ReparsePoint |

---

## 2. SDK 构建期注入与双模生命周期

### 2.1 SDK 自动内嵌与相对动态加载

* **局外 `fus.session-plugin.v1`**：`build` 自动将 `shared/sdk/fu_sdk/` 全部 35 个 `.gd` 脚本注入归档 `lib/fu_sdk/`，入口脚本 `entry.gd` 优先加载 `lib/fu_sdk/v1.gd`（开发态回退 `../../shared/sdk/fu_sdk/v1.gd`）。
* **局内 `fus.desktop-module.v1` & `fus.plugin.v2`**：`build` 按 `shared/sdk/fu_runtime/runtime_manifest.json` 自动将 6 个 `fu_runtime/*.gd` 与 6 个共享 `fu_sdk` 脚本注入 `<ns_root>/lib/{fu_runtime,fu_sdk}/`（`<ns_root>` 为 `mods/<plugin_id>` 或 `external_modules/<plugin_id>`）。入口场景优先加载 `lib/fu_runtime/v2.gd`（开发态回退 `../../../../shared/sdk/fu_runtime/v2.gd`）。

### 2.2 局外入口生命周期（`entry.gd` `extends RefCounted`）

每次导入均在后台线程 `WorkerThreadPool` 新建 `entry.gd` 实例，依次执行：
1. `inspect_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary`：快速统计并调用 `session.ok_inspect(...)`（注意 `remote_assets` 仅放 `http://`/`https://` URL）。
2. `prepare_import(path: String, options: Dictionary, host: RefCounted) -> Dictionary`：创建 `WorldBuilder`，先提交几何体调用 `finish_geometry_preview()`，再归档贴图、放置实体、注销日志订阅并返回 `builder.build_result(...)`。

### 2.3 局内入口生命周期（主场景 `extends ExtensionBase`）

1. **挂载与目录注册**：进桌前宿主通过 `ProjectSettings.load_resource_pack(...)` 挂载 `.zip` 或 `content.pck`，确认 `entry_scene` 存在后注入 `DesktopFeatureCatalog.set_external_entries()`。
2. **激活注册（`_on_register(context: ExtensionContext)`）**：设定 `set_meta(&"module_id", MODULE_ID)`，动态加载 `fu_runtime/v2.gd` 并绑定 `desktop_api`、`HookHelper`、`SlotHelper`、（`v2` 另含 `CompHelper` 与 `NetworkHelper`）。
3. **运行期与退桌回收（`_on_unregister()`）**：模块停用或退出桌面时宿主自动调用 `context.revert_all()`（自动卸载全部钩子、槽位、组件，并对 `mount_node` 挂载的节点调用 `deactivate()` 与 `queue_free()`），随后执行 `_on_unregister()`（请在其中对所有 Helper 调用 `unbind()` 并清空引用，保证零 `ObjectDB` 泄漏）。

> **上一页**：[局内模块快速上手与双协议模板解析](In-World-Quickstart-and-Templates) · **下一页**：[局内桌面表现与运行时 API](API-Runtime-Desktop-Modules)
