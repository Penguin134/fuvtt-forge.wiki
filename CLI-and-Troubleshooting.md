# CLI 工具全解、玩家安装流程与问题排查速查表

> 本页完整说明工作区内置命令行工具 `shared/tools/fuvtt_cli.py`（纯 Python 3 标准库实现，零第三方依赖）的环境配置、全部 7 个子命令用法、DM/玩家侧安装启用流程，以及高频报错排查方案。

## 1. 本地环境变量配置（`.env.local`）

在仓库根目录复制 `.env.example` 为 `.env.local` 即可按需填写本地路径（`.env.local` 已加入 `.gitignore`，切勿提交至版本库或写入任何账号密码）。如果你仅使用 `init`、`validate`、`build` 和 `serve`，甚至无需填写 `.env.local` 即可直接运行。

| 环境变量名 | 是否必填 | 默认值 / 示例 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `FUVTT_INSTALL_DIR` | 仅 `sync` / `inspect-client` 需要 | `D:/SteamLibrary/steamapps/common/fuvtt` | 本地 Steam Fu vtt 客户端根目录（包含 `FUS.exe` 的目录）。Windows/Linux 下工具会自动定位 `<FUVTT_INSTALL_DIR>/FUS_Data/session_plugins`。 |
| `GODOT_BIN` | 仅 `verify-host` 需要 | `D:/Tools/Godot_v4.8-beta1_mono_win64_console.exe` | Godot 4.8-beta1 Mono 控制台版可执行文件，用于在命令行执行隔离无头编译与导入往返冒烟测试。 |
| `BUILD_DIR` | 可选 | `build` | 打包产物 `.zip`、逐文件哈希清单与无头测试日志输出目录（必须位于仓库内部）。 |
| `CACHE_DIR` | 可选 | `.cache` | 客户端 `registry.json` 自动备份与契约基线快照缓存目录（必须位于仓库内部）。 |

## 2. `fuvtt_cli.py` 7 大子命令详解

所有命令均在仓库根目录通过 `python shared/tools/fuvtt_cli.py <子命令>` 执行：

### 2.1 `init` — 创建新插件标准脚手架

```powershell
python shared/tools/fuvtt_cli.py init my-map-importer --name "自定义地图导入器" --ext uvtt --ext dd2vtt --action-label "导入 UVTT 地图"
```

* **作用**：在 `mods/<mod-name>/` 下生成编码为 UTF-8 无 BOM 的 `plugin.json`、`entry.gd`、`src/` 与 `assets/`，自动把 `kebab-case` 目录名转换为合规的 `snake_case` 插件 `id`（如 `my_map_importer`）。
* **参数**：`<mod-name>`（必填目录名）、`--name`（显示名，1..80 字符）、`--ext`（支持的文件后缀，不含点号，可多次传入，最多 8 个）、`--action-label`（导入按钮文案）、`--description`（描述，`<= 2000` 字符）、`--force`（覆盖已有目录）。

### 2.2 `validate` — 宿主等价静态契约校验

```powershell
python shared/tools/fuvtt_cli.py validate my-map-importer
python shared/tools/fuvtt_cli.py validate --all --include-template
```

* **作用**：在不启动游戏的情况下，执行与客户端安装器完全一致的门禁检查（UTF-8 无 BOM、`plugin.json` 字段正则与类型、`entry` 路径正则、必填 `settings`/`import_extensions`、文件数量 `2..1000`、解压体积 `<= 256 MiB`、禁止符号链接与大小写路径冲突，以及 `entry.gd` 生命周期函数签名检查）。
* **参数**：`<mod-name>` 或 `--all`（批量校验 `mods/` 下全部插件）、`--include-template`（配合 `--all` 时额外包含 `_template`）。

### 2.3 `build` — 自动内嵌 `fu_sdk` 与确定性 ZIP 打包

```powershell
python shared/tools/fuvtt_cli.py build my-map-importer
python shared/tools/fuvtt_cli.py build my-map-importer --bump-dev
python shared/tools/fuvtt_cli.py build --all --include-template
```

* **作用**：先执行 `validate`，随后自动将 `shared/sdk/fu_sdk/` 完整 SDK 开发包内嵌至插件压缩包的 `lib/fu_sdk/` 目录，生成 `build/<mod-name>/<mod-name>.zip` 与记录逐文件 SHA-256 的 `build-manifest.json`（SDK 内部架构与防御工具详情可参考 [高级附录：SDK 内部防御与工具库](Advanced-SDK-Internals-and-Utils)）。
* **关键参数**：
  * `--all` / `--include-template`：批量打包全部插件（含模板）。
  * `--bump-dev`：打包前自动将 `plugin.json` 中 `version` 的第三位补丁号加 1（如 `0.1.0 -> 0.1.1`），配合 `serve` 实现客户端免重启检查更新。
  * `--no-sdk`：禁用自动注入 `shared/sdk/fu_sdk/`（仅极简纯原生脚本使用）。

### 2.4 `serve` — 本地 HTTP 免重启热更新源（推荐日常开发）

```powershell
python shared/tools/fuvtt_cli.py serve --host 127.0.0.1 --port 8765
```

* **作用**：在本地启动带 `Cache-Control: no-store` 响应头的静态包服务器，自动托管 `build/` 下所有已打包插件，并在终端打印可直接粘贴进游戏客户端插件面板的 `.zip` 安装直链（格式为 `http://127.0.0.1:8765/<mod-name>.zip` 及别名 `http://127.0.0.1:8765/<plugin_id>.zip`）。
* **热更新工作流**：首次粘贴链接进客户端安装 -> 改完代码执行 `build <mod-name> --bump-dev` -> 回客户端插件面板点“检查更新”即可立即生效。

### 2.5 `sync` — 离线原子部署到客户端插件目录

```powershell
python shared/tools/fuvtt_cli.py sync my-map-importer --dry-run
python shared/tools/fuvtt_cli.py sync my-map-importer --allow-same-version
python shared/tools/fuvtt_cli.py sync --all --include-template --allow-same-version
```

* **作用**：当源码有更新时自动先触发 `build`，随后将插件解压到 `<FUVTT_INSTALL_DIR>/FUS_Data/session_plugins/packages/<plugin_id>/<sha256>/`，自动备份旧 `registry.json` 至 `.cache/registry_backups/`，写入逐文件 `file_hashes` 并无损保留用户在面板中已保存的 `settings` 值。
* **关键参数**：
  * `--all` / `--include-template`：批量同步全部插件（含模板）。
  * `--allow-same-version`：允许在版本号不变的情况下用新构建包覆盖旧包并自动清理旧目录（省去开发期频繁改版本号）。
  * `--dry-run`：仅打印目标路径与哈希，不实际写入游戏目录。
  * `--target-dir <path>`：显式覆盖目标 `session_plugins` 路径。

### 2.6 `verify-host` — 隔离无头引擎编译与导入冒烟测试

```powershell
python shared/tools/fuvtt_cli.py verify-host my-map-importer --sample path/to/sample.uvtt
python shared/tools/fuvtt_cli.py verify-host sdk-log-console
python shared/tools/fuvtt_cli.py verify-host --all --include-template
```

* **作用**：调用 `GODOT_BIN --headless` 在隔离沙箱目录中真实加载并编译包内全部 `.gd` 脚本（含内嵌的 `lib/fu_sdk/` 完整脚本与内置 SDK 探针），模拟宿主调用 `inspect_import()` 与 `prepare_import()`，验证世界结构、组件规则与 `var_to_bytes`/`bytes_to_var` 二进制序列化往返，同时检测退出时是否存在 `ObjectDB` 对象或资源泄漏（所有日志隔离在 `build/<mod-name>/verify_evidence/` 下，绝不触碰真实玩家存档）。
* **关键参数**：
  * `--all` / `--include-template`：批量验证全部插件（含模板）。
  * `--sample <path>`：显式传入样本文件给 `inspect_import()` / `prepare_import()`（省略时以空路径或内置冒烟模式运行，例如 `verify-host sdk-log-console` 可直接完成日志与模块治理全链路探针测试）。
  * `--godot-bin <path>`：覆盖 `.env.local` 中的 `GODOT_BIN`。
  * `--timeout <seconds>`：单个插件无头校验超时秒数（默认 `120`）。

### 2.7 `inspect-client` — 客户端更新契约巡检

```powershell
python shared/tools/fuvtt_cli.py inspect-client --extract --source steam
python shared/tools/fuvtt_cli.py inspect-client --diff --fail-on-change --json
```

* **作用**：当 Steam 推送 Fu vtt 客户端版本更新后，从本地已安装的 Steam 客户端 `FUS.exe` 提取内嵌资源包（至 `build/extracted_pck/`），巡检全部 `45` 个受监控的客户端宿主契约文件指纹是否随版本升级发生变化，并与 `.cache/` 中的历史基线快照对比输出变更报告（配置了 `FUS_REPO_DIR` 时也可按只读 Git 源对比）。
* **常用参数**：`--extract`（提取 PCK）、`--source <auto|steam|git|both>`（巡检数据源，默认 `auto`）、`--diff`（对比基线）、`--fail-on-change`（检测到相对上次基线有变更时返回退出码 `2`）、`--git-ref <ref>` / `--fus-repo <path>`（指定只读 Git 源）、`--exe-path <path>`（显式指定 `FUS.exe` 路径）、`--extracted-dir <path>`（指定已提取目录）、`--json`（JSON 格式输出）。

> **通用退出码约定**：所有子命令成功均返回 `0`；参数错误返回 `2`；`validate` / `verify-host` 校验失败或运行异常返回 `1`；`inspect-client --fail-on-change` 检测到契约变更时返回 `2`。

## 3. DM 与玩家侧安装、启用及导入操作简表

当你把打包好的 `<mod-name>.zip` 发布到 GitHub Releases 或直链服务器后，普通 DM / 玩家无需安装 Python 或本仓库，按以下 4 步即可在游戏内使用：

| 步骤 | 游戏客户端内操作路径 | 说明与注意事项 |
| :--- | :--- | :--- |
| 1. 粘贴链接安装 | 打开游戏 -> **会话管理页** -> **插件面板** -> 在链接输入框粘贴 `http://` 或 `https://` `.zip` 直链 -> 点击 **安装** | 客户端暂不支持直接选择本地文件夹安装；URL 中不可包含 `user:pass@` 账号凭证。 |
| 2. 启用与修改配置 | 在插件列表中打开该插件的**启用开关**；按需展开设置区勾选复选框或填写代理地址后保存 | 只有处于“已启用”且 `import_extensions` 非空的插件才会在会话页显示导入入口。 |
| 3. 执行文件导入 | 回到**会话管理页**，点击该插件对应的导入按钮选定文件（或直接将对应后缀的文件拖入窗口），在预检弹窗点击确认 | 导入完成后自动生成标准 `.world` 存档，主持可直接开启房间与玩家联机（普通玩家进房联机无需安装该导入插件）。 |
| 4. 检查更新或卸载 | 在**插件面板**点击 **检查更新** 拉取新版本，或点击卸载移除插件 | 卸载插件不会删除此前已经导入生成的世界存档与共享图片资源。 |

## 4. 常见错误码与问题排查速查表

当安装插件、运行 `validate` / `verify-host` 或在客户端执行导入遇到报错时，可按下表直接定位原因与修复方案：

| 错误标识或现象 | 触发原因 | 标准解决办法 |
| :--- | :--- | :--- |
| `plugin_files_changed`（客户端自动禁用插件） | 直接用编辑器手工修改了客户端 `FUS_Data/session_plugins/packages/` 下已解压的文件，导致文件实际 SHA-256 与 `registry.json` 中的 `file_hashes` 不一致。 | 始终在 `mods/<mod-name>/` 中修改源码，然后通过 `fuvtt_cli.py build --bump-dev` 配合 `serve` 热更新，或关闭客户端后运行 `fuvtt_cli.py sync <mod-name> --allow-same-version` 重新同步。 |
| `plugin_version_conflict` 或点击“检查更新”无反应 | 重新打包后内容哈希变了，但 `plugin.json` 的 `version` 未递增；或仅修改了 `-beta.2` 等后缀（客户端版本比较仅识别 `major.minor.patch` 三个数字段）。 | 打包时加上 `--bump-dev` 参数（`python shared/tools/fuvtt_cli.py build <mod-name> --bump-dev`），自动递增第三位补丁数字。 |
| `invalid_plugin_settings` | 1) `plugin.json` 漏写了必填的 `"settings": []` 数组；2) 在 `settings` 中写了 `"int"`、`"float"` 或 `"enum"` 等不支持的类型；3) `default` 值的类型与 `type` 不匹配。 | 确保 `settings` 字段始终存在；数值型配置一律声明 `"type": "string"` 与字符串 `"default"`，在代码中用 `session.get_int_option()` / `get_float_option()` 读取。 |
| `invalid_plugin_extensions` / 导入菜单找不到按钮 | `import_extensions` 缺失、为空数组 `[]`、包含了前导点号（如写了 `".json"` 而非 `"json"`）或包含大写字母。 | 将 `import_extensions` 改为 1\~8 个不含点号的纯小写字母数字后缀（如 `["dngjson"]`），并确认客户端插件面板中该插件开关处于已启用状态。 |
| `unsafe_zip_path` / `linked_plugin_path` | 插件目录内存在符号链接（Symlink/Junction）、Windows 大小写同名冲突文件，或文件名以空格/点号结尾。 | 移除符号链接，统一使用全小写下划线命名插件内脚本与资源文件，运行 `fuvtt_cli.py validate <mod-name>` 定位具体冲突路径。 |
| `module_disabled:<id>` | 将 `disabled_module_policy` 设为了 `"skip"`，且未在 `builder.set_enabled_modules([...])` 中声明启用目标可选模块，或调用了当前客户端版本 `playtest_blocked` 的模块（如 `campaign_time` / `dnd_opportunity`）。 | 若插件确实依赖该可选模块（如 `simple_fog` / `grid_alignment`），在创建 `WorldBuilder` 后调用 `builder.set_enabled_modules([...])` 显式声明；若希望在未启用时也保留状态数据，保持默认的 `"preserve"` 策略。 |
| `manual_requires_parked` | 调用 `attach_component`、`add_scene_box`、`attach_scene_box` 或分插件挂载接口时传入了 `manual = true`，但未同时传入 `parked = true`。 | 仅当需要手动停放组件时才设 `manual = true`，且必须成对传入 `parked = true, manual = true`（或直接调用 `builder.attach_parked_component(..., true)`）。 |
| `preset_component_unavailable` | 调用 `builder.entity_library().register_entries(...)` 注册带 `vision_radius > 0` 的生物预设时，当前构建器的 `simple_fog` 模块未启用。 | 若目标是支持视野预设，请先调用 `builder.set_enabled_modules(["simple_fog"])`；若希望兼容纯无迷雾环境，可使用 `"skip"` 策略自动剥离视野字段降级为普通单位，或在条目前设置 `create_preset = false`。 |
| `component_conflict_with_scene_box:*` 或 `component_conflict_with_image_flip:*` | 尝试把互斥组件挂载到同一实体上：场景传送盒（`scene_box`）与 `unit`、`obstacle`、`area`、`image_flip`、`portal` 等 14 类组件互斥；`image_flip` 与 `obstacle`、`area`、`scene_box` 互斥。 | 为场景传送盒、图像翻转实体、传送门与物理墙体分别创建独立实体，不要把这些组件混挂在同一 `entity_id` 上。 |
| `fog_config_*`（`unseen_color_alpha_must_be_one` / `unknown_fog_config_*`） | 调用 `simple_fog().configure_fog(overrides)` 时 `overrides` 中包含非 `String` 键、循环引用、未知字段，或 `unseen_color` 的透明度 `a` 不等于 `1.0`。 | 保证 `overrides` 仅使用合法字符串键（如 `"dm_opacity"`、`"unseen_color"`），且 `unseen_color` 保持 `a == 1.0`（例如 `Color(0, 0, 0, 1)`）。 |
| `verify-host` 报 `ObjectDB leaked at exit` / `resources still in use` | 1) 在 `prepare_import` 中调用了 `logger.subscribe(callable)` 但退出或异常提前返回时忘记调用 `logger.unsubscribe(token)`；2) 在自定义脚本里把 `WorldBuilder` 或宿主对象保存成了循环强引用。 | 确保在 `prepare_import` 的所有返回分支前调用 `logger.unsubscribe(sub_token)`；不要在自定义辅助对象与 `WorldBuilder` 之间保存双向强引用（需跨调用引用时使用 `weakref()`）。 |
| `obstacle_shape_preparation_failed` | 导入最后烘焙碰撞时存在少于 3 个顶点的退化多边形，或在大坐标（如 `10^6` 以上）下直接手写了窄多边形导致 `float32` 顶点重合面积归零。 | 线段墙门一律改用 `builder.add_segment_wall` / `add_segment_door`（SDK 内部会先平移至局部中点再挤出）；多边形墙体确保传入相对于 `center_src` 的局部坐标。 |
| 地图或棋子贴图不显示（变成纯灰色/彩色方块） | 1) 直接把包内相对路径（如 `"maps/bg.png"`）或本地路径传给了 `add_map_tile`/`add_token`；2) 把 `.svg` 或 `.gif` 直接拼成了 `asset://`。 | 远端 `http/https` 图片必须先经 `session.archive_remote_image(url)` 转换；本地/ZIP 内图片必须先经 `AssetPublisher.publish_from_source(...)` 发布（自动将 BMP/SVG 转为 PNG），拿到返回的 `asset://...` 后再传给实体创建接口。 |
| `inspect_import` 后客户端弹窗报错或闪退 | 手工拼装 `inspect_import` 返回字典时漏掉了宿主强读取的 `sha256` 或 `counts.unsupported` 字段，或把本地图片路径塞进了 `remote_assets` 字典。 | 统一使用 `session.ok_inspect(path, counts, remote_assets, decoded_bytes, title)` 构造返回字典，且保证 `remote_assets` 仅放入 `http://` 或 `https://` 开头的网络图片地址。 |

上一页: [日志与模块治理](API-Logging-and-Module-Registry) | 下一页: [高级附录：SDK 内部防御与工具库](Advanced-SDK-Internals-and-Utils)
