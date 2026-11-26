# CLI 工具指南、安装流程与排错速查表

> 本页完整说明工作区内置命令行工具 `shared/tools/fuvtt_cli.py`（纯 Python 3 标准库实现，零第三方依赖）的环境配置、全部 7 个子命令的双模参数用法、玩家侧安装启用流程，以及局外与局内高频报错排查方案。

## 1. 本地环境变量配置（`.env.local`）

在仓库根目录复制 `.env.example` 为 `.env.local` 即可按需填写本地路径（`.env.local` 已加入 `.gitignore`）。如果你仅构建并托管纯 `.zip` 插件（`fus.session-plugin.v1` 或 `fus.desktop-module.v1` + `serve`），甚至无需配置 `.env.local` 即可运行。

| 环境变量名 | 是否必填 | 默认值 / 示例 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `FUVTT_INSTALL_DIR` | 仅 `sync` / `inspect-client` 需要 | `<your-steam-library>/steamapps/common/fuvtt` | 本地 Steam Fu vtt 客户端根目录（包含 `FUS.exe`）。Windows/Linux 默认定位 `<FUVTT_INSTALL_DIR>/FUS_Data/session_plugins` |
| `GODOT_BIN` | `world-plugin` `.fup` 打包与 `verify-host` 需要 | `<your-toolchains>/Godot_v4.8-beta1_mono_win64_console.exe` | Godot 4.8-beta1 Mono 控制台版可执行文件（用于 `PCKPacker` 导出 `content.pck` 与无头验证） |
| `FUS_REPO_DIR` | 可选（`inspect-client --source git/both` 与 `verify-host --fus-repo`） | `<your-workspace>/FUS` | 官方只读源码参考仓库路径（工具仅只读执行 `git show` / `git archive`，不会写入） |
| `FUS_SOURCE_REF` | 可选 | `origin/codex/v065-unified-20261125` | 默认比对的官方只读 Git 引用 |
| `BUILD_DIR` | 可选 | `build` | `.zip` / `.fup` 产物、`build-manifest.json` 与无头证据输出目录（须位于仓库内部） |
| `CACHE_DIR` | 可选 | `.cache` | `registry.json` 备份、FUS 暂存镜像与契约基线快照目录（须位于仓库内部） |

## 2. `fuvtt_cli.py` 7 大子命令详解

所有命令均在仓库根目录通过 `python shared/tools/fuvtt_cli.py <子命令>` 执行：

### 2.1 `init` — 创建双模新插件标准脚手架

```powershell
# 局外导入插件（默认 --mode session-plugin）
python shared/tools/fuvtt_cli.py init my-map-importer --mode session-plugin --name "自定义地图导入器" --ext uvtt --ext dd2vtt --action-label "导入 UVTT 地图"

# 局内纯本机桌面表现模块（fus.desktop-module.v1，生成 mods/<id>/module.tscn + .gd）
python shared/tools/fuvtt_cli.py init crit-banner --mode desktop-module --name "暴击横幅表现"

# 局内联机世界模块（fus.plugin.v2，生成 external_modules/<id>/feature_<id>.tscn + 组件模板）
python shared/tools/fuvtt_cli.py init aura-marker --mode world-plugin --name "光环战术标记" --namespace external_modules --pack-file content.pck
```

* **核心参数**：`<mod-name>`（kebab-case，`<= 64` 字符）、`--mode {session-plugin,desktop-module,world-plugin}`、`--schema {fus.session-plugin.v1,fus.desktop-module.v1,fus.plugin.v2}`、`--namespace {mods,external_modules}`、`--pack-file <name>`（`world-plugin` 默认 `"content.pck"`，传 `""` 生成纯 `.zip` 模式）、`--name`、`--ext`（最多 8 个）、`--action-label`、`--description`、`--force`。

### 2.2 `validate` — 三协议宿主等价静态契约校验

```powershell
python shared/tools/fuvtt_cli.py validate my-map-importer
python shared/tools/fuvtt_cli.py validate --all --include-template
```

* **作用**：执行与客户端 `PluginPackageJob.cs` 及 `tools/build_world_plugin.gd` 一致的静态门禁检查（UTF-8 无 BOM、三协议 `plugin.json` 字段规则、局内 `local_only` / `network_version` / `pack_file` / `entry_scene` 约束、局内脚本禁止全局 `class_name`、所有模式禁用原生/脚本二进制扩展名、文件数 `2..1000`、解压 `<= 256 MiB`、禁止符号链接与大小写碰撞）。
* **参数**：`<mod-name>` 或 `--all`、`--include-template`（含 `_template`、`_template-desktop-module` 与 `_template-world-plugin`）。

### 2.3 `build` — 自动内嵌 SDK 与 `.zip` / `.fup` 确定性打包

```powershell
python shared/tools/fuvtt_cli.py build my-map-importer --bump-dev
python shared/tools/fuvtt_cli.py build _template-desktop-module
python shared/tools/fuvtt_cli.py build _template-world-plugin --godot-bin <GODOT_BIN>
python shared/tools/fuvtt_cli.py build --all --include-template
```

* **作用**：先执行 `validate`，随后按协议内嵌对应 SDK（`v1` 将 35 个 `fu_sdk` 脚本打入 `lib/fu_sdk/` 并输出 `.zip`；局内模式按 `runtime_manifest.json` 将 `fu_runtime` + 共享 `fu_sdk` 打入 `<ns_root>/lib/`，`fus.desktop-module.v1` 输出 `.zip`，带 `pack_file` 的 `fus.plugin.v2` 调用无头 Godot `PCKPacker` 导出 `content.pck` 并连同 `SHA256SUMS.txt` 打包为 `.fup`），在 `build/<mod>/build-manifest.json` 输出 `file_hashes`。
* **参数**：`<mod-name>`、`--all`、`--include-template`、`--bump-dev`（递增 `patch` 数字段防热更冲突）、`--no-sdk`、`--godot-bin <path>`（`.fup` 打包必填，或在 `.env.local` 配置 `GODOT_BIN`）。

### 2.4 `serve` — 本地 HTTP 免重启热更新源

```powershell
python shared/tools/fuvtt_cli.py serve --host 127.0.0.1 --port 8765
```

* **作用**：同时托管 `build/` 下所有 `.zip` 与 `.fup` 插件包（路由 `/<mod-name>.{zip,fup}` 与 `/<plugin_id>.{zip,fup}`，带 `Cache-Control: no-store`、`X-Plugin-SHA256`、`X-Plugin-Schema`），可直接粘贴进客户端插件面板安装与热更新。

### 2.5 `sync` — 离线原子部署到客户端插件目录

```powershell
python shared/tools/fuvtt_cli.py sync my-map-importer --dry-run
python shared/tools/fuvtt_cli.py sync _template-desktop-module --allow-same-version
python shared/tools/fuvtt_cli.py sync _template-world-plugin --godot-bin <GODOT_BIN> --allow-same-version
python shared/tools/fuvtt_cli.py sync --all --include-template --target-dir build/test_session_plugins
```

* **作用**：支持 `.zip` 与 `.fup`，源码变更时自动先触发 `build`，安全解压至 `session_plugins/packages/<id>/<sha256>/`，备份旧 `registry.json` 至 `.cache/registry_backups/`，自动把省略的局内 `settings` 归一为 `[]`，并防止版本降级或同版本哈希冲突。
* **参数**：`<mod-name>`、`--all`、`--include-template`、`--dry-run`、`--allow-same-version`、`--target-dir <path>`、`--godot-bin <path>`。

### 2.6 `verify-host` — 隔离无头引擎与官方只读宿主联动验证

```powershell
python shared/tools/fuvtt_cli.py verify-host _template
python shared/tools/fuvtt_cli.py verify-host _template-desktop-module --fus-repo
python shared/tools/fuvtt_cli.py verify-host _template-world-plugin --godot-bin <GODOT_BIN> --fus-repo
python shared/tools/fuvtt_cli.py verify-host my-map-importer --sample path/to/sample.uvtt --timeout 120
```

* **作用**：在隔离目录执行真实 `GODOT_BIN --headless` 探针（局外 `v1` 校验 `entry.gd`、`var_to_bytes` 往返与 `fu_sdk`；局内 `desktop-module` / `world-plugin` 校验无 `class_name`、`ExtensionBase`、`CompBase`、`public_state`、`WorldModuleState` 三阶段持久化、`HookIds` 与退出零 `ObjectDB` 泄漏）。追加 `--fus-repo` 时会以只读 `git archive` 在 `.cache/fus_host_stage/` 暂存官方宿主并执行真实 `ExtensionRuntime`、`DesktopFeatureCatalog` 与 `ModuleProjections` 联动验证。
* **参数**：`<mod-name>`、`--all`、`--include-template`、`--sample <path>`、`--godot-bin <path>`、`--fus-repo [PATH]`、`--timeout <seconds>`。

### 2.7 `inspect-client` — 双源客户端契约巡检

```powershell
python shared/tools/fuvtt_cli.py inspect-client --extract --source both
python shared/tools/fuvtt_cli.py inspect-client --source git --git-ref origin/codex/v065-unified-20261125
python shared/tools/fuvtt_cli.py inspect-client --diff --fail-on-change --json
```

* **作用**：提取客户端 Embedded PCK 至 `build/extracted_pck/`，巡检 `52` 项基线 PCK + `12` 项 `v0.0.65` 局内宿主 PCK（以及 `73` 项只读 Git 源码契约），对比 `.cache/` 基线输出变更报告。
* **参数**：`--extract`、`--diff`、`--fail-on-change`、`--source {auto,steam,git,both}`、`--git-ref <ref>`、`--fus-repo <path>`、`--exe-path <path>`、`--extracted-dir <path>`、`--json`。

> **通用退出码约定**：成功返回 `0`；参数错误返回 `2`；`validate` / `verify-host` 失败返回 `1`；`inspect-client --fail-on-change` 检测到契约变更返回 `2`。

---

## 3. 玩家侧安装与启用操作简表

| 步骤 | 游戏客户端内操作路径 | 说明与注意事项 |
| :--- | :--- | :--- |
| 1. 粘贴链接安装 | 打开游戏 -> **会话管理页** -> **插件面板** -> 粘贴 `http://` / `https://` `.zip` 或 `.fup` 直链 -> 点击 **安装** | URL 不可包含 `user:pass@` 账号凭证 |
| 2. 启用与配置 | 在插件列表开启插件开关；展开 `settings` 调整复选框或输入框后保存 | 局内模块开启后即可在战役设置中被勾选 |
| 3. 使用插件 | **局外插件 (`v1`)**：会话页点击导入按钮或拖入文件生成 `.world`<br>**局内模块 (`desktop-module` / `v2`)**：在新建/编辑战役的**模块选择**中勾选对应模块进桌 | 局外导入产物普通玩家免装插件；`fus.desktop-module.v1` 仅作用于安装者本机 |
| 4. 更新与重进提示 | 在**插件面板**点击 **检查更新** 拉取新版本 | 若更新或停用当前已在桌内挂载的 `.pck`/局内模块，客户端会标记需重进会话/重启生效 |

---

## 4. 双模常见错误码与问题排查速查表

| 错误标识或现象 | 触发原因 | 标准解决办法 |
| :--- | :--- | :--- |
| `plugin_files_changed`（客户端自动禁用） | 直接手工修改了 `FUS_Data/session_plugins/packages/` 下已解压的文件，导致与 `file_hashes` 不一致 | 始终在 `mods/<mod-name>/` 修改，用 `build --bump-dev` + `serve` 或关闭客户端后 `sync --allow-same-version` 更新 |
| `plugin_version_conflict` / 更新无反应 | 内容哈希变了但 `version` 未变，或只改了 `-beta.2` 后缀（仅比较前 3 段数字） | 打包加上 `--bump-dev` 自动递增补丁版本号 |
| `invalid_plugin_pack` / `plugin_pack_missing` | 1) 在 `fus.desktop-module.v1` 中填了 `pack_file` 或塞入 `.pck`；2) `fus.plugin.v2` 声明了 `pack_file: "content.pck"` 但缺少对应 `.pck`（或缺少 `SHA256SUMS.txt` 条目 / 魔数非 `GDPC`） | `desktop-module` 不支持携带 `pack_file`/`.pck`；`world-plugin` 配置 `GODOT_BIN` 后用 `fuvtt_cli.py build` 自动生成 `.pck` 与 `SHA256SUMS.txt` |
| `global_class_name_not_allowed` | 局内 `.gd` 脚本（注释与字符串外）声明了 `class_name Foo` | 移除 `class_name`，改用相对路径 `load(...) as Script` 引用 |
| `unsafe_plugin_binary` | 归档中携带 `.dll`、`.exe`、`.so`、`.dylib`、`.gdextension`、`.bat`、`.cmd`、`.ps1` 或 `.sh` | 删除所有可执行脚本与原生二进制（当前仅允许纯 GDScript 与资源文件） |
| `local_only_network_disabled` | 在 `local_only: true` 的 `fus.desktop-module.v1` 中注册 `network.actions`/`projections` | `fus.desktop-module.v1` 仅限本机功能；需联机同步请改用 `fus.plugin.v2`（`local_only: false`, `network_version >= 1`） |
| `module_id_mismatch` / `provider_module_id_mismatch` | 注册 `network.actions`/`projections`/`presentations` 时，`register_network_*` 传入的 `module_id` 与 `_module_id` 不一致（`module_id_mismatch`），或 `provider.get_meta(&"module_id")` 与 `spec.id` 不一致（`provider_module_id_mismatch`） | 在 `_on_register` 中调用 `set_meta(&"module_id", MODULE_ID)`，且 `configure` 与 `register_network_*` 传入完全一致的 `MODULE_ID` |
| `invalid_overlay_band` | 注册 `world.overlays` 时 `band` 拼写错误 | 仅允许 `"below_entities"`、`"above_entities"` 或 `"above_fog"` |
| `component_path_id_mismatch` / `required_component_id_forbidden` | 注册 `CompBase` 组件时 `id` 与脚本文件名 `comp_<id>.gd` 不匹配（`component_path_id_mismatch`），或试图覆写核心组件 `"visual"`/`"permission"`（`required_component_id_forbidden`） | 按 `comp_<plugin_id>__<name>.gd` 命名，且 `id` 传 `"<plugin_id>__<name>"`，避开核心组件名 |
| 点击 `ui.mode_bar` 按钮无响应 | `on_enter(desk)` 回调忘记写 `return true`（返回了 `null` 或 `false`） | `ui.mode_bar` 的 `on_enter` 回调**必须显式 `return true`** |
| `invalid_plugin_settings` | `v1` 漏写 `"settings": []`；或使用了 `"int"`/`"float"`/`"enum"` 等非 `"bool"`/`"string"` 类型 | `settings[].type` 仅限 `"bool"` 与 `"string"` |
| `invalid_plugin_extensions` | `v1` 缺失 `import_extensions`、为空数组或包含前导点号 `.` | 改为 1\~8 个纯小写字母数字后缀（如 `["roomjson"]`） |
| `verify-host` 报 `ObjectDB leaked at exit` | 1) `LogBus.subscribe` 未在所有分支 `unsubscribe`；2) 覆盖层/子面板强引用提供方形成环；3) `_on_unregister()` 未调用 Helper `unbind()` | 子节点用 `weakref(provider)` 保存提供方；`deactivate()` 与 `_on_unregister()` 断开全部信号并调用 Helper `unbind()` |
| `obstacle_shape_preparation_failed` / `manual_requires_parked` | `v1` 障碍物 `< 3` 点或大坐标精度坍塌；或传 `manual = true` 时未传 `parked = true` | 线段墙改用 `add_segment_*`；`manual` 与 `parked` 必须成对传 `true` |

> **上一页**：[日志与模块治理](API-Logging-and-Module-Registry) · **下一页**：[高级附录：双模 SDK 内部架构与 utils 安全原语](Advanced-SDK-Internals-and-Utils)
