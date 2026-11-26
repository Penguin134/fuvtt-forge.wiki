# 插件清单（`plugin.json`）与生命周期

> 适用环境：Fu vtt Playtest `v0.0.65` · 本页说明三类协议的 `plugin.json` 完整字段约束、归档安全与配额限制、SDK 自动注入路径及入口生命周期。

每个插件包必须在根目录（打包后位于 `.zip` 或 `.fup` 顶层）放置 `plugin.json`，编码必须为 **UTF-8 无 BOM**（行尾推荐使用 LF）。

## 1. 通用顶层字段（三协议共用）

| 字段名 | 类型 | 必填 | 取值约束与说明 |
| :--- | :--- | :--- | :--- |
| `schema` | `string` | 必填 | `"fus.session-plugin.v1"` \| `"fus.desktop-module.v1"` \| `"fus.plugin.v2"` |
| `host_api` | `int` | 必填 | `v1` 必须为 `1`；`desktop-module` 与 `plugin.v2` 允许 `1` 或 `2`（推荐 `2`） |
| `scope` | `string` | `v1` 必填 / 局内可选 | `v1` 固定为 `"session"`；局内允许 `""`、`"desktop"`、`"world"` 或 `"hybrid"` |
| `id` | `string` | 必填 | 匹配 `^[a-z][a-z0-9_]{0,63}$`（1–64 字符，小写字母开头） |
| `version` | `string` | 必填 | 语义化版本 `X.Y.Z`（可带预发布后缀，客户端更新比较仅认前 3 段数字） |
| `name` | `string` | 必填 | 展示名称，长度 `1–80` 字符 |
| `description` | `string` \| `null` | 可选 | 插件简介，长度上限 `2000` 字符 |
| `settings` | `object[]` | `v1` 必填 / 局内可选 | 配置项数组（上限 `32` 项）；`v1` 无配置也需传 `[]`，局内省略时安装器自动归一为 `[]` |

## 2. 协议专属字段与 `modules[]` 规格

### 局外导入字段（`fus.session-plugin.v1` 及 `scope: "hybrid"`）

| 字段名 | 类型 | 取值约束与说明 |
| :--- | :--- | :--- |
| `entry` | `string` | 入口相对路径（如 `"entry.gd"`），需匹配 `^[a-zA-Z0-9_-]+(?:/[a-zA-Z0-9_-]+)*\.gd$`，脚本继承 `RefCounted` 并实现 `inspect_import` 与 `prepare_import` |
| `import_extensions` | `string[]` | `1–8` 个无前导点号后缀，每项匹配 `^[a-z0-9]{1,12}$`（如 `["json", "log"]`） |
| `import_action_label` | `string` | 会话管理页导入按钮文案（建议配置，当声明 `import_extensions` 时随插件展示） |

### 局内模块字段（`fus.desktop-module.v1` 与 `fus.plugin.v2`）

| 字段名 | 类型 | 取值约束与说明 |
| :--- | :--- | :--- |
| `pack_file`（别名 `pck`） | `string` | **`fus.desktop-module.v1` 不支持设置**（设置后校验返回 `invalid_plugin_pack`）；`fus.plugin.v2` 默认填 `"content.pck"`（匹配 `^[a-zA-Z0-9_.-]+\.pck$`，省略或 `""` 则回退纯 `.zip` 挂载） |
| `modules`（或单对象 `module`） | `object[]` | 必填，`1–16` 个模块定义对象（字段见下表） |

#### `modules[]` 单项完整字段

| 字段名 | 类型 | 必填 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 必填 | 匹配 `^[a-z][a-z0-9_]{0,63}(?:\.[a-z0-9_]{1,63})*$`（`<= 128` 字符），且必须属于当前插件命名空间（`id`、`id.*`、`mod.<id>` 或 `mod.<id>.*`） |
| `display_name`（别名 `name`） | `string` | 必填 | 模块选择界面展示名，`1–80` 字符 |
| `entry_scene`（别名 `path`） | `string` | 必填 | 须为 `res://mods/<id>/.../*.tscn` 或 `res://external_modules/<id>/.../*.tscn`，不可含 `..` 且文件名大小写精确存在 |
| `version` | `int` | 可选 | 模块内部版本号（默认 `1`，须 `>= 1`） |
| `local_only` | `bool` | 按协议区分 | `fus.desktop-module.v1` 必须为 `true`；`fus.plugin.v2` 设为 `false` 参与联机 |
| `network_version` | `int` | 按协议区分 | `fus.desktop-module.v1` 必须为 `0`；`local_only == false` 时须为非负整数（推荐 `>= 1`） |
| `isolated_lifecycle` | `bool` | 可选 | 是否支持隔离启停生命周期 |
| `probe_before_network_enable` | `bool` | 可选 | 联机启用前是否先探测就绪 |
| `requires` / `conflicts` / `suppresses` | `string[]` | 可选 | 模块依赖、互斥与压制列表，每项上限 `32` 条且不可自引用或重复 |
| `description` / `disable_effect` | `string` | 可选 | 模块描述与停用后果提示，长度上限 `2000` 字符 |

## 3. `settings[]` 配置项字段

| 字段名 | 类型 | 必填 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 必填 | 匹配 `^[a-z][a-z0-9_]{0,63}$`，插件内不可重复 |
| `type` | `string` | 必填 | 仅支持 `"bool"` 与 `"string"`（数值请在脚本中从 `"string"` 解析） |
| `label` | `string` | 必填 | 设置面板展示标题，`1–80` 字符 |
| `default` | `bool` \| `string` | 必填 | 类型须与 `type` 一致；`"string"` 默认值上限 `2048` 字符 |
| `placeholder` | `string` | 可选 | 仅 `"string"` 类型支持的输入提示文案 |

## 4. 归档配额与静态安全门禁

| 校验项目 | 限制条件 | 触发错误码 |
| :--- | :--- | :--- |
| 文本编码 | 所有 `.json`、`.gd`、`.md`、`.cfg`、`.tscn`、`.tres` 须为 UTF-8 无 BOM | `invalid_plugin_manifest` 等校验报错 |
| 归档体积与条目 | 条目数 `2–1000`；单文件与归档 `<= 64 MiB`，解压总计 `<= 256 MiB` | `plugin_file_limit` / `plugin_download_limit` / `plugin_expanded_limit` |
| 清单与校验和 | `plugin.json` 与 `SHA256SUMS.txt` 各 `<= 128 KiB`；`.pck` 魔数须为 `GDPC` | `plugin_manifest_limit` / `invalid_plugin_pack` |
| 禁用文件扩展 | 不支持 `.dll`、`.exe`、`.so`、`.dylib`、`.gdextension`、`.bat`、`.cmd`、`.ps1`、`.sh` 等 | `unsafe_plugin_binary` |
| 局内 `class_name` | 局内 `.gd` 脚本（注释与字符串字面量外）不支持声明全局 `class_name` | `global_class_name_not_allowed` |
| 路径安全 | POSIX `/` 路径、无符号链接/ReparsePoint、无大小写碰撞、无 `..` | `unsafe_zip_path` / `zip_link_rejected` |

## 5. SDK 注入机制与入口生命周期

* **构建期注入**：执行 `fuvtt_cli.py build` 时，工具会按协议自动嵌入 SDK：
  * `fus.session-plugin.v1` 将 35 个 `fu_sdk` 脚本打入包根 `lib/fu_sdk/`。
  * `fus.desktop-module.v1` 与 `fus.plugin.v2` 按 `runtime_manifest.json` 将 6 个 `fu_runtime` 脚本与 6 个共享 `fu_sdk` 脚本打入 `<ns_root>/lib/{fu_runtime,fu_sdk}/`（其中 `<ns_root>` 为 `mods/<id>` 或 `external_modules/<id>`）。
  * 当 `scope: "hybrid"` 且声明了 `entry` 时，同时向包根嵌入 `lib/fu_sdk/` 供局外导入使用。
* **局外入口（`entry.gd` `extends RefCounted`）**：宿主在后台线程实例化 `entry.gd`，先调用 `inspect_import(path, options, host)` 返回统计预检结果，用户确认后调用 `prepare_import(path, options, host)` 构建 `.world` 字典。
* **局内入口（主场景 `extends ExtensionBase`）**：进桌时宿主挂载资源包并实例化 `entry_scene`，调用 `_on_register(context: ExtensionContext)`；停用或退桌时，宿主先执行 `_on_unregister()`（清理期间仍可访问桌面服务），随后调用 `context.revert_all()` 按 LIFO 逆序撤回槽位、钩子、组件、自定义 `add_revert` 及 `mount_node` 挂载节点。
