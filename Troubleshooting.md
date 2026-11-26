# 常见报错与排错指南

本页列出终端玩家安装启用插件的操作流程，以及开发、校验与真机加载期间常见错误码的定位与处理方法。

## 1. 终端用户安装与启用步骤

1. **粘贴链接安装**：打开 Fu vtt 客户端 -> 进入**会话管理页** -> 打开**插件面板** -> 粘贴 `.zip` 或 `.fup` 直链（链接中不可携带 `user:pass@` 凭证）-> 点击**安装**。
2. **启用与设置**：打开插件开关；若插件提供 `settings` 配置项，展开填写或勾选后保存。
3. **局外 vs 局内使用**：
   * `fus.session-plugin.v1`：在会话管理页点击导入按钮或拖入对应后缀文件生成 `.world` 存档（普通联机玩家进房无需安装该导入插件）。
   * `fus.desktop-module.v1` / `fus.plugin.v2`：在新建或编辑战役的**模块选择**中勾选对应模块后进桌；`desktop-module` 仅生效于安装者本机。
4. **更新提示**：在插件面板点击**检查更新**；若更新或停用了当前桌内正在运行的局内模块，客户端会提示需重进会话或重启后生效。

## 2. 常见错误码与排查对照表

| 错误码 / 现象 | 触发原因 | 解决方法 |
| :--- | :--- | :--- |
| `plugin_files_changed` | 直接手工修改了客户端 `session_plugins/packages/` 内已解压文件，哈希校验失败 | 始终在 `mods/<mod-name>/` 修改，用 `build --bump-dev` + `serve` 或退出客户端后执行 `sync --allow-same-version` |
| `plugin_version_conflict` / 更新无变化 | 仅修改内容或 `-beta.2` 后缀，未递增前 3 段数字版本号 | 构建时追加 `--bump-dev` 自动递增补丁位 |
| `invalid_plugin_pack` / `plugin_pack_missing` | 在 `fus.desktop-module.v1` 中填了 `pack_file`/带 `.pck`，或 `fus.plugin.v2` 缺失 `.pck` / `SHA256SUMS.txt` / `GDPC` 魔数 | `desktop-module` 请保持纯 `.zip` 并移除 `pack_file`；`world-plugin` 配置 `<GODOT_BIN>` 后通过 `fuvtt_cli.py build` 打包 |
| `global_class_name_not_allowed` | 局内 `.gd` 脚本在注释与字符串外声明了 `class_name` | 移除 `class_name`，改用相对路径 `load(...) as Script` |
| `unsafe_plugin_binary` | 归档包含 `.dll`、`.exe`、`.so`、`.dylib`、`.gdextension`、`.bat`、`.cmd`、`.ps1`、`.sh` 等 | 删除可执行脚本与二进制文件，仅保留 GDScript 与资源文件 |
| `local_only_network_disabled` | `local_only: true` 模块尝试调用 `register_network_*` | 纯本机模块不支持联机通道；如需多端同步请使用 `fus.plugin.v2`（`local_only: false`） |
| `module_id_mismatch` / `provider_module_id_mismatch` | `register_network_*` 传入的 `module_id` 与配置不一致，或未设置 `set_meta(&"module_id", MODULE_ID)` | 在 `_on_register` 中调用 `set_meta(&"module_id", MODULE_ID)` 并统一传入 `MODULE_ID` |
| `invalid_overlay_band` | 注册 `world.overlays` 时层级名称拼写有误 | 仅支持 `"below_entities"`、`"above_entities"`、`"above_fog"` |
| `component_path_id_mismatch` / `required_component_id_forbidden` | 组件 ID 与脚本文件名 `comp_<id>.gd` 不一致，或尝试覆盖 `"visual"` / `"permission"` | 按 `comp_<plugin_id>__<name>.gd` 命名并避开核心保留组件名 |
| 点击 `ui.mode_bar` 无响应 | `on_enter(desk)` 回调未返回 `true`（隐式返回 `null`） | 在 `on_enter` 末尾显式 `return true` |
| `invalid_plugin_settings` / `invalid_plugin_extensions` | `settings` 缺失或使用了非 `"bool"`/`"string"` 类型；或 `import_extensions` 含点号 `.` | `settings[].type` 仅支持 `"bool"` 与 `"string"`；后缀数组填 `1–8` 个小写字母数字串 |
| `ObjectDB leaked at exit` | `LogBus.subscribe` 未 `unsubscribe`；UI 子节点强引用提供方成环；`mount_floating_panel` 未卸载；`_on_unregister` 未 `unbind` | 子面板统一使用 `weakref(provider)`；退出时 `deactivate()`、`free()` 悬浮窗、取消日志订阅并调用 Helper `unbind()` |
| `obstacle_shape_preparation_failed` / `manual_requires_parked` | 多边形障碍不足 3 点；或传 `manual = true` 时未传 `parked = true` | 线段墙改用 `add_segment_*`；`manual` 与 `parked` 需同时传 `true` |
