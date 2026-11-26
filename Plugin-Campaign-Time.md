# 战役时间（`campaign_time`）

> 所属模块标识：`campaign_time`（`[Playtest Blocked]`）· 获取方式：`builder.campaign_time()`

`campaign_time` 用于持久化世界战役时间（分钟计数）、纪元标识及绑定来源的持续效果。在 Playtest `v0.0.61–v0.0.65` 阶段宿主暂未激活该模块（`playtest_blocked = true`）；在默认 `"preserve"` 策略下，导入插件依然可以校验并保留完整时间数据至 `world.modules.entries["campaign_time"]`。

```gdscript
var ct = builder.campaign_time()
var st: Dictionary = ct.default_state()
var src_uid: String = "0123456789abcdef0123456789abcdef"
st["sources"][src_uid] = ct.make_source("long_rest", 480)
st["effects"][src_uid] = ct.make_effect(960, "法师护甲", "active")
ct.configure_campaign_time(st)
```

## 常量与状态结构

* `MODULE_VERSION = 1`、`MAX_MINUTE = 100000000`
* `EFFECT_STATUSES = ["active", "expired", "corrected"]`
* **世界状态**：`{"minute": int, "era": <32位十六进制>, "revision": int (>0), "sources": {<32位UID>: {"fingerprint": String, "minute": int}}, "effects": {<source_uid>: {"until": int, "name": String, "status": "active" | "expired" | "corrected"}}}`（注意：`effects` 中的键必须对应 `sources` 中已存在的 UID，孤立效果会被校验拒绝）

## 公开方法

### `default_state(era: String = "") -> Dictionary` / `make_source(fingerprint: String, minute: int) -> Dictionary` / `make_effect(until_minute: int, name: String, status: String = "active") -> Dictionary`
生成默认战役时间状态、来源记录及持续效果记录。

### `validate_state(state_var) -> Dictionary` / `configure_campaign_time(state) -> Dictionary` / `set_state(state) -> Dictionary` / `get_state() -> Dictionary`
校验并读写 `campaign_time` 世界模块状态；当策略设为 `"skip"` 时写入直接跳过并返回 `skipped: true`。
