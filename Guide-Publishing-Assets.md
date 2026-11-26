# 读取外部资源包并发布贴图与实体库

本指南介绍在 `fus.session-plugin.v1` 局外导入插件中，如何通过 `PackageSource` 安全读取外部 `.zip` 或目录，借助 `Snappy` 解压二进制区块，使用 `AssetPublisher` 校验并发布本地贴图，以及通过 `EntityLibraryWriter` 将单位与预设写入 Fu vtt 实体库。

## 1. 使用 `PackageSource` 安全打开 `.zip` 或目录

`PackageSource` 内置纯 GDScript ZIP 解析（支持 Store / Raw Deflate 与 CRC32）及路径遍历、符号链接与 Zip Bomb 防护。打开外部包后即可检查清单并读取文本或字节流：

```gdscript
var source: RefCounted = sdk.create_package_source()
var open_res: Dictionary = source.open_package(path, "world.json", ["id", "title"])
if not bool(open_res.get("ok", false)):
	return session.err_failed("解包失败：" + str(open_res.get("reason", "unknown")))

var json_res: Dictionary = source.read_text("data/scenes.json")
if bool(json_res.get("ok", false)):
	var scenes_var: Variant = JSON.parse_string(str(json_res.get("text", "")))
```

若数据内含 Snappy 压缩载荷，可使用 `sdk.create_snappy_codec()` 解压（默认输出上限 `64 MiB`）：

```gdscript
var snappy: RefCounted = sdk.create_snappy_codec()
var dec_res: Dictionary = snappy.decompress(raw_bytes)
```

## 2. 使用 `AssetPublisher` 校验并发布本地贴图

`AssetPublisher` 支持 PNG、JPEG、WebP、BMP（自动转 PNG）与 SVG（XML 与 `<use>` 环检测后转 PNG），并会拒绝 GIF 及超过 `512 MiB` / `32768px` 单边 / `134,217,728` 像素的异常图像：

```gdscript
var publisher: RefCounted = sdk.create_asset_publisher()
var pub_res: Dictionary = publisher.publish_from_source("maps/tavern.webp", source, host, session)
if not bool(pub_res.get("ok", false)):
	session.add_warning("贴图跳过：" + str(pub_res.get("reason", "")))
else:
	var sprite_path: String = str(pub_res.get("sprite_path", ""))
	builder.add_map_tile("map_1", "酒馆一层", Vector2.ZERO, Vector2(2400, 1800), sprite_path)
```

若源包同时存在大量本地引用与 `http://`/`https://` 远端资源，可先在导入前调用 `prevalidate_local_refs(...)`（多核自动启用 `WorkerThreadPool` 并发校验），再在阶段 2 使用 `resolve_sprite_ref(...)` 统一分流本地发布与远端归档。

## 3. 使用 `EntityLibraryWriter` 注册素材库条目

对于角色预设、可复用物件或目录分组，推荐优先通过 `builder.entity_library()`（内部自动封装 `EntityLibraryWriter` 并联动 `ModuleRegistry` 检查预设组件状态），或直接使用 `sdk.create_entity_library_writer()`：

```gdscript
var lib := builder.entity_library()
if lib.can_write_library(host):
	var reg_res: Dictionary = lib.register_entries("my_importer", [{
		"id": "orc_warrior",
		"name": "兽人战士",
		"sprite_ref": sprite_path,
		"size_world": Vector2(64, 64),
		"create_preset": false,
	}], host, session)
	if not bool(reg_res.get("ok", false)):
		session.add_warning("素材库写入失败：" + str(reg_res.get("reason", "")))
```

若后续阶段失败需要中止导入，可调用 `publisher.rollback_published_files()` 与 `lib.rollback_last_registration()` 回滚已发布的临时资源与库记录。

详细方法签名与字段约束请参阅 [外部包读取与 Snappy 解压](IO-Package-and-Snappy)、[贴图发布与实体库写入](IO-Asset-and-Entity-Publishing) 及 [实体与预设素材库](Plugin-Feature-Entity-Library)。
