# 贴图发布与实体库写入

> 适用版本：`fu_sdk v1.3.0` · 获取方式：`sdk.create_asset_publisher()` 与 `sdk.create_entity_library_writer()`

本页介绍如何使用 `AssetPublisher` 对本地图像字节流执行格式校验、转码（BMP/SVG 转 PNG）并原子发布到宿主共享资产池，以及如何通过 `EntityLibraryWriter` 注册单位、预设与文件夹条目。

## 1. `AssetPublisher`（`modules/asset_publisher.gd`）

硬性校验上限：单图字节 `<= 512 MiB`、SVG 源码 `<= 2 MiB`（`<use>` 节点上限 `10000` 并检查循环引用）、单边 `<= 32768px`、总像素 `<= 134217728`。支持 PNG、JPEG、WebP、BMP 与 SVG，明确拒绝 GIF。

```gdscript
var pub: RefCounted = sdk.create_asset_publisher()
var res: Dictionary = pub.publish_from_source("tokens/goblin.png", source, host, session)
if bool(res.get("ok", false)):
	builder.add_token("t1", "哥布林", Vector2(300, 300), Vector2(100, 100), str(res.get("sprite_path", "")))
```

### `publish_bytes(raw_bytes, ext_hint, host, session = null, cache_key = "") -> Dictionary`
校验图片字节（PNG IDAT zlib、JPEG DHT/DQT/SOS、WebP VP8/VP8L 等）并写入共享资产存储，返回：

| 返回键 | 类型 | 说明 |
| :--- | :--- | :--- |
| `ok` | `bool` | 是否成功 |
| `sprite_path` | `String` | 发布后的 `asset://...` 内部路径 |
| `sha256` / `ext` | `String` | 内容哈希与实际扩展名 |
| `width` / `height` | `int` | 像素宽高 |
| `converted` | `bool` | BMP 或 SVG 是否已转为 PNG |
| `status` / `unsupported` / `reason` | `String` / `bool` / `String` | 成功时返回 `"status": "local_published"`，失败时返回 `"unsupported": bool` 与失败原因 `reason` |

### `publish_from_source(rel_path, source, host, session = null) -> Dictionary`
直接从已打开的 `PackageSource` 读取 `rel_path` 并调用 `publish_bytes` 发布。

### `resolve_sprite_ref(ref_str, ref_info, source, host, session, options = {}) -> Dictionary`
统一处理混合资源引用：本地路径自动走 `publish_from_source`，远端 `http://`/`https://` 链接自动调用 `session.archive_remote_image`。

### `prevalidate_local_refs(logical_refs, assets_map, source, session) -> void`
在多核环境下使用 `WorkerThreadPool` 并发预校验源包内大量本地图像引用。

### `validate_and_prepare_image_bytes(raw_bytes, ext_hint = "") -> Dictionary` / `rollback_published_files() -> int` / `cleanup_published()`
分别用于仅校验并转码图像字节、回滚本次导入发布的文件，以及清理发布状态记录；另有 `get_published_files()`、`get_published_count()` 与测试用 `set_shared_asset_store(store, allow_mock = false)`。

## 2. `EntityLibraryWriter`（`modules/entity_library_writer.gd`）

用于将导入的单位、预设模板与目录分组持久化写入宿主全局素材库（经 `SharedAssetStore.cs` 原子写入）。日常导入建议优先通过 [实体与预设素材库](Plugin-Feature-Entity-Library) 调用，以自动联动 `ModuleRegistry` 校验。

### `can_write_library(host: RefCounted) -> bool`
检查当前宿主是否支持素材库写入。

### `register_entries(namespace_id: String, entries: Array, host: RefCounted, session: RefCounted = null, enabled: bool = true) -> Dictionary`
批量写入 `entries`（每项字典支持字段：`id`、`name`、`folder_name`（按 `/` 自动创建 `"folder"` 层级）、`sprite_ref`、`size_world`、`footprint_radius`、`scale`、`all_players_can_operate`、`create_preset`（`bool = true`：`true` 写入 `"preset"`，`false` 写入 `"unit"`）、`vision_radius`、`vision_angle`、`components`）；当 `enabled == false` 时跳过写入并提示原因。

### `rollback_last_registration() -> void`
在导入失败中止时撤回最近一次已注册的素材库记录。
