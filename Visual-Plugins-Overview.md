# 地图与视觉分插件总览

> 适用版本：`fu_sdk v1.3.0` · 涵盖 8 个官方可选视觉/地图模块与 1 个候选用例模块

地图与视觉分插件负责为导入的 `.world` 存档写入多场景跳转盒、传送门、方格对齐、战争迷雾与点光源、图像翻转、移动速度、自由矢量涂鸦、区域触发器以及图钉笔记。各分插件的详细字段与方法请参阅下方独立页面。

## 可用视觉分插件索引

* **[场景边界盒（scene_box）](Plugin-Scene-Box)**：管理多场景仓库与桌面场景传送盒（`comp_scene_box`）。
* **[传送门（portal）](Plugin-Portal)**：配对跨楼层或同层实体传送门（依赖 `areas`）。
* **[网格对齐（grid_alignment）](Plugin-Grid-Alignment)**：配置方格像素尺度、偏移、线宽与吸附强度。
* **[战争迷雾与光照（simple_fog）](Plugin-Simple-Fog)**：配置 `v2` 战争迷雾参数、单位视野与动态点光源。
* **[图像翻转（image_flip）](Plugin-Image-Flip)**：配置实体贴图的水平与垂直镜像翻转。
* **[拖拽移动（drag_movement）](Plugin-Drag-Movement)**：设定世界默认拖拽速度及单个实体的移动速度。
* **[自由绘图与墨迹（drawing）](Plugin-Drawing)**：写入世界图层笔触、浮动文字与附着实体墨迹。
* **[触发区域（areas）](Plugin-Areas)**：创建 `area` 图层并挂载区域半径与触发器组件。
* **[实体图钉笔记（entity_notes）](Plugin-Entity-Notes)**：候选模块，挂载文本图钉与屏幕固定大小标注。

## 共享启用门控与 `parked / manual` 约定

调用任一可选视觉分插件前，应先通过 `builder.set_enabled_modules([...])` 声明启用对应模块标识（参见 [日志与模块注册表](Logging-and-Module-Registry)）：

```gdscript
builder.set_enabled_modules(["scene_box", "simple_fog", "grid_alignment"])
var fog = builder.simple_fog()
```

* **`"preserve"` 默认策略**：若模块未被启用，写入世界状态仍会保留到 `world.modules.entries`，但组件挂载会被强制设 **`parked = true`**（停放状态，待主持人进桌启用对应模块后激活）。
* **`"skip"` 策略**：调用 `builder.set_disabled_module_policy("skip")` 后，未启用模块的写入方法将直接跳过并返回 `{"ok": false, "skipped": true, "reason": ...}`。
* **手动激活约束**：传入 `manual = true` 时必须同时传入 `parked = true`，否则所有分插件都会返回 `{"ok": false, "reason": "manual_requires_parked"}`。
* **空间坐标提醒**：除非方法明确注明 **`world`** 像素坐标，否则 `WorldBuilder` 与视觉分插件的放置点均以 **`source`** 源文件坐标输入并自动按比例缩放。
