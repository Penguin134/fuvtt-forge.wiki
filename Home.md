# Welcome to the fuvtt-forge Developer Wiki

> 适用环境：Fu vtt Steam Playtest `v0.0.65`（基于 Godot 4.8-beta1 Mono）· 无需编译游戏引擎源码，仅需 Python 3.10+ 即可开发并打包纯 `.zip` 插件。

本工作区支持**双模**开发与**三协议**交付：进入房间前，可通过局外会话导入插件（`fus.session-plugin.v1`，基于 `fu_sdk v1.3.0`）将外部地图与战役转换为 `.world` 存档；进入房间后，可通过局内本机桌面模块（`fus.desktop-module.v1`，仅本机生效的 UI 与事件扩展）或局内联机世界插件（`fus.plugin.v2`，自定义组件与多端同步）扩展桌面，两者均基于 `fu_runtime v2.0.0`。单个插件也可设置 `scope: "hybrid"` 同时具备局外导入与局内运行能力。

* **入门与核心概念**
  * [上手导读与架构总览](Getting-Started)
  * [插件清单（plugin.json）与生命周期](Manifest-and-Lifecycle)
* **教程与场景指南**
  * [快速创建局外导入插件](Tutorial-Session-Importer)
  * [编写局内本机桌面模块](Tutorial-Desktop-Module)
  * [编写局内联机世界插件](Tutorial-World-Plugin)
  * [让插件同时在局外&局内激活（sdk-log-console）](Guide-Hybrid-Dual-Activation)
  * [挂载自定义 UI 槽位与覆盖层](Guide-Custom-UI-Slots)
  * [读取外部资源包并发布贴图与实体库](Guide-Publishing-Assets)
* **局内运行时与事件系统（`fu_runtime v2.0.0`）**
  * [运行时入口总览（FuRuntime）](Runtime-Overview)
  * [桌面交互 API（DesktopApiHelper）](Desktop-API)
  * [事件钩子速查（Hooks）](Hooks)
  * [UI 槽位与覆盖层（SlotHelper）](UI-Slots-and-Overlays)
  * [世界组件与联机同步（CompHelper / NetworkHelper）](World-Components-and-Sync)
* **局外会话导入核心（`fu_sdk v1.3.0`）**
  * [会话导入与 FuSdk 入口总览](Session-Import-Overview)
  * [WorldBuilder 核心构建](WorldBuilder-Core)
  * [外部包读取与 Snappy 解压](IO-Package-and-Snappy)
  * [贴图发布与实体库写入](IO-Asset-and-Entity-Publishing)
  * [结构化日志（LogBus）与模块注册门控](Logging-and-Module-Registry)
* **核心功能分插件（`fu_sdk` Core）**
  * [编辑模式与单位标记（edit_mode）](Plugin-Feature-Edit-Mode)
  * [楼层系统（floor_system）](Plugin-Feature-Floor-System)
  * [图层栈（layer_stack）](Plugin-Feature-Layer-Stack)
  * [障碍物与墙门绘制（obstacle_authoring）](Plugin-Feature-Obstacle-Authoring)
  * [实体与预设素材库（entity_library）](Plugin-Feature-Entity-Library)
* **地图与视觉分插件图鉴**
  * [视觉插件总览](Visual-Plugins-Overview)
  * [场景边界盒（scene_box）](Plugin-Scene-Box) · [传送门（portal）](Plugin-Portal) · [网格对齐（grid_alignment）](Plugin-Grid-Alignment)
  * [战争迷雾与光照（simple_fog）](Plugin-Simple-Fog) · [图像翻转（image_flip）](Plugin-Image-Flip) · [拖拽移动（drag_movement）](Plugin-Drag-Movement)
  * [自由绘图与墨迹（drawing）](Plugin-Drawing) · [触发区域（areas）](Plugin-Areas) · [实体图钉笔记（entity_notes）](Plugin-Entity-Notes)
* **玩法与规则分插件图鉴**
  * [玩法插件总览](Gameplay-Plugins-Overview)
  * [任务清单（checklist）](Plugin-Checklist) · [资源池（resource_pool）](Plugin-Resource-Pool) · [角色名册（character_roster）](Plugin-Character-Roster)
  * [背包槽位（backpack）](Plugin-Backpack) · [跟随状态（follow）](Plugin-Follow) · [先攻追踪（candidate_initiative）](Plugin-Initiative)
  * [掷骰系统（dice）](Plugin-Dice) · [战役时间（campaign_time）](Plugin-Campaign-Time) · [D&D 机遇卡（dnd_opportunity）](Plugin-DnD-Opportunity)
* **工具链、排错与附录**
  * [CLI 命令参考（fuvtt_cli.py）](CLI-Reference)
  * [常见报错与排错指南](Troubleshooting)
  * [进阶附录：SDK 内部架构与 utils 原语](Advanced-SDK-Internals)
