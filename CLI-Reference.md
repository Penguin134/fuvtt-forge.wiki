# CLI 命令参考（`fuvtt_cli.py`）

> 适用环境：Python 3.10+（零第三方依赖）· 入口脚本：`shared/tools/fuvtt_cli.py`

[环境变量](#环境变量) | [init](#init) | [validate](#validate) | [build](#build) | [serve](#serve) | [sync](#sync) | [verify-host](#verify-host) | [inspect-client](#inspect-client)

## 环境变量

复制 `.env.example` 为 `.env.local`（已在 `.gitignore` 中忽略）按需填写；构建与托管纯 `.zip` 插件（`session-plugin` / `desktop-module`）无需配置即可直接运行。

| 变量名 | 用途说明 | 占位符示例 |
| :--- | :--- | :--- |
| `FUVTT_INSTALL_DIR` | Fu vtt 客户端根目录（包含 `FUS.exe`，`sync` / `inspect-client` 需要） | `<FUVTT_INSTALL_DIR>` |
| `FUVTT_MODS_SUBDIR` | 可选，覆盖客户端插件安装相对路径（默认 `FUS_Data/session_plugins`） | `FUS_Data/session_plugins` |
| `GODOT_BIN` | Godot 4.8-beta1 Mono 控制台版路径（`world-plugin` `.fup` 与 `verify-host` 需要） | `<GODOT_BIN>` |
| `FUS_REPO_DIR` | 可选，官方只读源码参考仓库路径（`verify-host --fus-repo` / `inspect-client`） | `<FUS_REPO_DIR>` |
| `FUS_SOURCE_REF` | 可选，只读源码默认比对分支 | `origin/codex/v065-unified-20261125` |
| `BUILD_DIR` / `CACHE_DIR` | 可选，构建产物与缓存目录（须位于工作区内部，默认 `build` / `.cache`） | `build` / `.cache` |

## `init`

```bash
python shared/tools/fuvtt_cli.py init my-importer --mode session-plugin --name "示例导入" --ext roomjson --action-label "导入地图"
python shared/tools/fuvtt_cli.py init my-overlay --mode desktop-module --name "示例桌面模块"
python shared/tools/fuvtt_cli.py init my-world-mod --mode world-plugin --name "示例世界模块" --namespace external_modules --pack-file content.pck
```

| 参数 | 说明 |
| :--- | :--- |
| `<mod-name>` | `kebab-case` 插件目录名（`<= 64` 字符，自动转为 `snake_case` ID） |
| `--mode` / `--schema` | 模式：`session-plugin` \| `desktop-module` \| `world-plugin`；或显式指定协议标识 |
| `--namespace` / `--pack-file` | 局内命名空间（`mods` \| `external_modules`）与 `.pck` 文件名（传 `""` 生成纯 `.zip`） |
| `--name` / `--ext` / `--action-label` / `--description` / `--force` | 展示名称、导入后缀（1–8 个）、按钮文案、简介与覆盖已有目录开关 |

## `validate`

```bash
python shared/tools/fuvtt_cli.py validate my-importer
python shared/tools/fuvtt_cli.py validate --all --include-template
```

执行编码（UTF-8 无 BOM）、清单三协议规则、禁用二进制、局内无全局 `class_name` 及归档配额校验；支持 `--all` 与 `--include-template`。

## `build`

```bash
python shared/tools/fuvtt_cli.py build my-importer --bump-dev
python shared/tools/fuvtt_cli.py build my-world-mod --godot-bin <GODOT_BIN>
```

自动校验并嵌入 SDK（`build/<mod-name>/` 下生成 `.zip` 或 `.fup` 与 `build-manifest.json`）。支持 `--all`、`--include-template`、`--bump-dev`（递增补丁号）、`--no-sdk` 与 `--godot-bin`。

## `serve`

```bash
python shared/tools/fuvtt_cli.py serve --host 127.0.0.1 --port 8765
```

启动零缓存本地 HTTP 源，同时托管 `.zip` 与 `.fup`（路由 `/<mod-name>.{zip,fup}` 与 `/<plugin_id>.{zip,fup}`，附带 `X-Plugin-Id/Version/SHA256/Schema` 头）。支持 `--host` 与 `--port`。

## `sync`

```bash
python shared/tools/fuvtt_cli.py sync my-importer --allow-same-version
python shared/tools/fuvtt_cli.py sync --all --include-template --dry-run --target-dir build/test_session_plugins
```

离线原子部署到客户端插件目录并备份 `registry.json` 至 `.cache/registry_backups/`。支持 `--all`、`--include-template`、`--dry-run`、`--allow-same-version`、`--target-dir` 与 `--godot-bin`。

## `verify-host`

```bash
python shared/tools/fuvtt_cli.py verify-host sdk-log-console --fus-repo auto
python shared/tools/fuvtt_cli.py verify-host --all --include-template --godot-bin <GODOT_BIN>
```

在隔离环境运行无头 Godot（`--headless --quit`）校验脚本编译、契约联动与退出零 `ObjectDB` 泄漏。支持 `--all`、`--include-template`、`--sample`、`--godot-bin`、`--fus-repo`（传 `auto` 或路径）与 `--timeout`（默认 `120` 秒）。

## `inspect-client`

```bash
python shared/tools/fuvtt_cli.py inspect-client --extract --source both
python shared/tools/fuvtt_cli.py inspect-client --diff --fail-on-change --json
```

提取客户端 Embedded PCK 并对比只读 Git 基线写入 `.cache/client_contract_snapshot.json`。支持 `--extract`、`--diff`、`--fail-on-change`（变更返回退出码 `2`）、`--source {auto,steam,git,both}`、`--git-ref`、`--fus-repo`、`--exe-path`、`--extracted-dir` 与 `--json`。
