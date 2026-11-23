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
| `FUS_REPO_DIR` | 可选（仅维护 SDK 适配器需要） | 留空即可 | 官方只读参考源码仓库路径，供 `inspect-client` 比对客户端版本变更。 |
| `FUS_SOURCE_REF` | 可选 | `origin/codex/playtest-v060-20261122` | 配合 `FUS_REPO_DIR` 使用的只读 Git 分支或提交引用。 |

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
python shared/tools/fuvtt_cli.py validate --all
```

* **作用**：在不启动游戏的情况下，执行与客户端安装器 `PluginPackageJob` 完全一致的门禁检查（UTF-8 无 BOM、`plugin.json` 字段正则与类型、必填 `settings`/`import_extensions`、文件数量 `2..1000`、解压体积 `<= 256 MiB`、禁止符号链接与大小写路径冲突、以及 `entry.gd` 生命周期函数签名检查）。

### 2.3 `build` — 自动内嵌 `fu_sdk` 与确定性 ZIP 打包

```powershell
python shared/tools/fuvtt_cli.py build my-map-importer
python shared/tools/fuvtt_cli.py build my-map-importer --bump-dev
python shared/tools/fuvtt_cli.py build --all
```

* **作用**：先执行 `validate`，随后自动将 `shared/sdk/fu_sdk/` 完整注入包内的 `lib/fu_sdk/` 目录，生成 `build/<mod-name>/<mod-name>.zip` 与记录逐文件 SHA-256 的 `build-manifest.json`。
* **关键参数**：
  * `--bump-dev`：打包前自动将 `plugin.json` 中 `version` 的第三位补丁号加 1（如 `0.1.0 -> 0.1.1`），专门配合 `serve` 实现客户端免重启检查更新。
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
```

* **作用**：当源码有更新时自动先触发 `build`，随后将插件解压到 `<FUVTT_INSTALL_DIR>/FUS_Data/session_plugins/packages/<plugin_id>/<sha256>/`，自动备份旧 `registry.json` 至 `.cache/registry_backups/`，写入逐文件 `file_hashes` 并无损保留用户在面板中已保存的 `settings` 值。
* **关键参数**：
  * `--allow-same-version`：允许在版本号不变的情况下用新构建包覆盖旧包并自动清理旧目录（省去开发期频繁改版本号）。
  * `--dry-run`：仅打印目标路径与哈希，不实际写入游戏目录。
  * `--target-dir <path>`：显式覆盖目标 `session_plugins` 路径。

### 2.6 `verify-host` — 隔离无头引擎编译与导入冒烟测试

```powershell
python shared/tools/fuvtt_cli.py verify-host my-map-importer --sample path/to/sample.uvtt
```

* **作用**：调用 `GODOT_BIN --headless` 在隔离沙箱目录中真实加载包内全部 `.gd` 脚本（捕获语法与类型错误），模拟宿主调用 `inspect_import()` 与 `prepare_import()`，并验证输出的世界存档能够无损通过二进制序列化往返（所有日志隔离在 `build/<mod-name>/verify_evidence/` 下，绝不触碰真实玩家存档）。

### 2.7 `inspect-client` — 客户端更新契约巡检

```powershell
python shared/tools/fuvtt_cli.py inspect-client --extract
```

* **作用**：当 Steam 推送 Fu vtt 客户端版本更新后，用于从 `FUS.exe` 提取内嵌资源包并比对插件宿主接口指纹是否发生变化；若底层契约变动，仅需更新 `shared/sdk/fu_sdk/adapters/host_v1_adapter.gd` 并执行 `build --all` 即可让仓库内全部插件无缝适配。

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
| ----- | ----- | ----- | 
| `plugin_files_changed`（客户端自动禁用插件） | 直接用编辑器手工修改了客户端 `FUS_Data/session_plugins/packages/` 下已解压的文件，导致文件实际 SHA-256 与 `registry.json` 中的 `file_hashes` 不一致。 | 始终在开发仓库 `mods/<mod-name>/` 中修改源码，然后通过 `fuvtt_cli.py build --bump-dev` 配合 `serve` 热更新，或关闭客户端后运行 `fuvtt_cli.py sync <mod-name> --allow-same-version` 重新同步。 | 
| `plugin_version_conflict` 或点击“检查更新”无反应 | 重新打包后内容哈希变了，但 `plugin.json` 的 `version` 未递增；或仅修改了 `-beta.2` 等后缀（客户端版本比较仅识别 `major.minor.patch` 三个数字段）。 | 打包时加上 `--bump-dev` 参数（`python shared/tools/fuvtt_cli.py build <mod-name> --bump-dev`），自动递增第三位补丁数字。 | 
| `invalid_plugin_settings` | 1) `plugin.json` 漏写了必填的 `"settings": []` 数组；2) 在 `settings` 中写了 `"int"`、`"float"` 或 `"enum"` 等不支持的类型；3) `default` 值的类型与 `type` 不匹配。 | 确保 `settings` 字段始终存在；数值型配置一律声明 `"type": "string"` 与字符串 `"default"`，在代码中用 `session.get_int_option()` / `get_float_option()` 读取。 | 
| `invalid_plugin_extensions` / 导入菜单找不到按钮 | `import_extensions` 缺失、为空数组 `[]`、包含了前导点号（如写了 `".json"` 而非 `"json"`）或包含大写字母。 | 将 `import_extensions` 改为 1\~8 个不含点号的纯小写字母数字后缀（如 `["dngjson"]`），并确认客户端插件面板中该插件开关处于已启用状态。 | 
| `unsafe_zip_path` / `linked_plugin_path` | 插件目录内存在符号链接（Symlink/Junction）、Windows 大小写同名冲突文件，或文件名以空格/点号结尾。 | 移除符号链接，统一使用全小写下划线命名插件内脚本与资源文件，运行 `fuvtt_cli.py validate <mod-name>` 定位具体冲突路径。 | 
| `obstacle_shape_preparation_failed` | 导入最后烘焙碰撞时存在少于 3 个顶点的退化多边形，或在大坐标（如 `10^6` 以上）下直接手写了窄多边形导致 `float32` 顶点重合面积归零。 | 线段墙门一律改用 `builder.add_segment_wall` / `add_segment_door`（SDK 内部会先平移至局部中点再挤出）；多边形墙体确保传入相对于 `center_src` 的局部坐标。 | 
| 地图或棋子贴图不显示（变成纯灰色/彩色方块） | 1) 直接把包内相对路径（如 `"maps/bg.png"`）或本地路径（`"C:/..."`、`"user://..."`）传给了 `add_map_tile`/`add_token`；2) 把 `.svg` 或 `.gif` 直接拼成了 `asset://`。 | 远端 `http/https` 图片必须先经 `session.archive_remote_image(url)` 转换；本地/ZIP 内图片必须先经 `AssetPublisher.publish_from_source(...)` 发布（自动将 BMP/SVG 转为 PNG），拿到返回的 `asset://...` 字符串后再传给实体创建接口。 | 
| `inspect_import` 后客户端弹窗报错或闪退 | 手工拼装 `inspect_import` 返回字典时漏掉了宿主强读取的 `sha256` 或 `counts.unsupported` 字段，或把本地图片路径塞进了 `remote_assets` 字典。 | 统一使用 `session.ok_inspect(path, counts, remote_assets, decoded_bytes, title)` 构造返回字典，且保证 `remote_assets` 仅放入 `http://` 或 `https://` 开头的网络图片地址。 |

> **上一页**：[扩展子模块 API](https://github.com/Penguin134/fuvtt-forge/wiki/API-Extension-Modules) · **返回首页**：[首页：概念映射与 API 速查](https://github.com/Penguin134/fuvtt-forge/wiki)
