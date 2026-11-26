# 编写局内联机世界插件

本教程基于 `mods/_template-world-plugin/` 骨架，演示如何开发 `fus.plugin.v2` 联机世界插件（`.fup` + `content.pck`），接入 `CompBase` 自定义组件、`EntityComponentPage` 撤销重做、`WorldModuleState` 三阶段持久化与 `network.*` 多端同步。构建 `.fup` 需要配置 `<GODOT_BIN>`。

## 1. 创建脚手架与清单配置

```bash
python shared/tools/fuvtt_cli.py init aura-marker --mode world-plugin --name "光环战术标记" --namespace external_modules --pack-file content.pck
```

在 `plugin.json` 中设置 `"schema": "fus.plugin.v2"`、`"pack_file": "content.pck"`，并在 `modules[0]` 中显式声明 `local_only: false`、`network_version: 1` 与核心依赖（如 `["feature_edit_mode", "feature_component_sync", "feature_component_library"]`）。

## 2. 编写 `CompBase` 组件与 `public_state` 脱敏

组件脚本必须位于 `res://external_modules/<plugin_id>/comp_<plugin_id>__<name>.gd`，且继承 `CompBase`。通过 `public_state(state, peer)` 控制联机对玩家端的字段披露（`peer == 1` 或拥有指令权限的玩家才可见秘密字段）：

```gdscript
extends CompBase

const SCHEMA_VERSION := 1
@export var schema_version: int = SCHEMA_VERSION
@export var range_cells: int = 2
@export var dm_secret: bool = false

func supports_host(host: Node) -> bool:
	return host is BoardToken and (host as BoardToken).entity_type != "map"

func public_state(state: Dictionary, peer: int) -> Dictionary:
	var secret: bool = bool(state.get("dm_secret", dm_secret))
	if secret and peer != 1:
		var token := get_parent() as BoardToken
		var perm: CompPermission = token.get_component_by_id("permission") as CompPermission if token != null else null
		if perm == null or not perm.can_command(peer):
			return {}
	return {"schema_version": SCHEMA_VERSION, "range_cells": clampi(int(state.get("range_cells", range_cells)), 1, 24), "dm_secret": secret}
```

## 3. 属性页接入撤销栈与模块入口注册

自定义属性页继承 `EntityComponentPage`，修改字段时发送 `editing_started` 与 `edit_requested(&"field", ...)` 接入 `EditModeController`：

```gdscript
editing_started.emit()
edit_requested.emit(&"field", {
	"targets": _targets.duplicate(),
	"components": comps,
	"field": "range_cells",
	"before": before,
	"value": next_val,
})
```

在主模块 `feature_<plugin_id>.gd`（`extends ExtensionBase`）的 `_on_register(context)` 中依次注册组件与联机通道：

```gdscript
_comp_helper = _runtime_sdk.call(&"create_comp_helper", context, _logger) as RefCounted
_network_helper = _runtime_sdk.call(&"create_network_helper", MODULE_ID, false, context, _logger) as RefCounted

_comp_helper.call(&"register_component", COMP_ID, COMP_PATH, comp_scene, {
	"version": 1, "label": "战术标记", "network_scope": "shared", "library_visible": true,
})
_network_helper.call(&"register_network_actions", self, MODULE_ID)
_network_helper.call(&"register_network_projections", self, MODULE_ID, {
	"replica_presentation_only": true, "initial_ready_peer_local": true,
})
```

> [!NOTE]
> `network.actions` 与 `network.projections` 要求提供方调用 `set_meta(&"module_id", MODULE_ID)`，且 `register_network_*` 传入的 `module_id` 与 `NetworkHelper` 绑定的 ID 完全一致；同时须实现 `WorldModuleState` 三方法（`prepare_module_state`、`apply_module_state`、`serialize_module_state`）与投影信号 `projection_changed`。完整方法签名请参阅 [世界组件与联机同步](World-Components-and-Sync)。

## 4. 导出 `.fup` 与无头宿主验收

```bash
python shared/tools/fuvtt_cli.py validate aura-marker
python shared/tools/fuvtt_cli.py build aura-marker
python shared/tools/fuvtt_cli.py verify-host aura-marker --fus-repo
```
