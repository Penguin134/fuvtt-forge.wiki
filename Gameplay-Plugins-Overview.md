# 玩法与规则分插件总览

> 适用版本：`fu_sdk v1.3.0` · 涵盖 7 个活跃可选玩法模块与 2 个标注 `[Playtest Blocked]` 的保留模块

玩法与规则分插件负责向 `.world` 存档写入任务清单、资源条、角色名册、16 格背包、跟随关系、先攻追踪、掷骰组合以及战役时间与 D&D 机遇卡数据结构。

## 可用玩法分插件索引

* **[任务清单（checklist）](Plugin-Checklist)**：管理游戏内目标列表及 13 类内置宏触发事件。
* **[资源池（resource_pool）](Plugin-Resource-Pool)**：定义全局资源条类型并挂载到角色（如法术位、护盾值）。
* **[角色名册（character_roster）](Plugin-Character-Roster)**：配置单位归属名册及玩家可见映射（依赖 `unit` 宿主）。
* **[背包槽位（backpack）](Plugin-Backpack)**：为角色挂载 16 槽位物品背包组件（依赖 `unit` 宿主）。
* **[跟随状态（follow）](Plugin-Follow)**：配置实体自动跟随目标与距离（依赖 `drag_movement`）。
* **[先攻追踪（candidate_initiative）](Plugin-Initiative)**：初始化遭遇战轮次配置与参战单位先攻组件（依赖 `unit` 宿主）。
* **[掷骰系统（dice）](Plugin-Dice)**：配置掷骰历史、快捷骰子组合与桌面外观主题。
* **[战役时间（campaign_time）](Plugin-Campaign-Time)**：`[Playtest Blocked]` 写入时间源与持续效果数据，当前客户端暂不自动激活。
* **[D&D 机遇卡（dnd_opportunity）](Plugin-DnD-Opportunity)**：`[Playtest Blocked]` 写入 2014/2024 版人物卡与遭遇封包，当前客户端暂不自动激活。

## 共享启用门控与 `[Playtest Blocked]` 行为

在 `WorldBuilder` 中启用玩法分插件时，行为受 `ModuleRegistry` 策略控制（详见 [日志与模块注册表](Logging-and-Module-Registry)）：

```gdscript
builder.set_enabled_modules(["checklist", "resource_pool", "dice"])
var chk = builder.checklist()
```

* **`[Playtest Blocked]` 说明**：`campaign_time` 与 `dnd_opportunity` 在 Playtest `v0.0.61–v0.0.65` 中被宿主标记为 `playtest_blocked = true`。在默认 `"preserve"` 策略下，插件仍可正常校验并将完整数据写入 `world.modules.entries`，待后续版本解除阻塞后即可直接使用；若将策略设为 `"skip"`，调用这两个模块将返回 `{"ok": false, "skipped": true, ...}`。
* **`unit` 宿主前提**：`character_roster`、`backpack` 与 `candidate_initiative` 均要求目标实体满足单位宿主条件（`selectable_in_select_mode == true` 或已挂载非停放 `comp_unit`），且不可与 `scene_box` 冲突。
