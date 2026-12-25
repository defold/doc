---
title: Live Update脚本编写
brief: 使用 Live Update API 下载并挂载资源包，再加载其中的内容。
---

# Live Update 脚本编写

::: sidenote
使用[归档清单](/manuals/archive-manifest/)创建具名资源包。这里介绍的下载和挂载流程同时适用于归档清单和旧版 Live Update 设置。请先下载并挂载所有必需的包，再加载其内容。
:::

核心挂载工作流程使用 `liveupdate.add_mount()`、`liveupdate.remove_mount()` 和 `liveupdate.get_mounts()`。所有可用函数请参阅完整的 [`liveupdate` API 参考](/ref/liveupdate/)。

当代码需要判断某个包的构建清单是否预期存在被排除的 Live Update 内容时，请使用 `liveupdate.is_built_with_excluded_files()`：

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

该函数只报告构建清单元数据。它并不表示当前已挂载归档，也不表示某个特定资源可用。请使用 `liveupdate.get_mounts()` 检查活动挂载点，并使用 [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) 检查清单中记录的集合代理资源哈希。

使用 `zip:` URI 下载并挂载完整的 ZIP 归档。如果内容是使用[归档清单](/manuals/archive-manifest/)构建的，请记录关卡及其依赖项分别由哪些包提供，挂载所有相关的包后再加载关卡。

<a id="获取挂载点"></a>

## 获取挂载点 {#get-mounts}

`liveupdate.get_mounts()` 返回当前会话中的活动挂载点。每个条目包含字符串 `uri`、数值 `priority` 和哈希值 `name`。列表还包含引擎的基础挂载点，其优先级小于零，且无法移除。

引擎重启后不会恢复挂载点。如果应用需要在后续会话中使用之前下载的内容，必须在自己的存档数据中保存包的 URI、名称和优先级，并在启动时再次调用 `liveupdate.add_mount()`。

用 `mount.name` 的哈希值作为表的键，查找每个包的版本文件。在 JSON 文件中用数字表示版本号，例如 `{"version": 2}`。

挂载包后，在加载其内容之前调用 `remove_old_mounts()`。此示例仅检查 `version_resources` 中列出的包。如果版本号缺失、无效或低于最低版本，函数会卸载该包。如果未指定自定义设置 `game.minimum_lu_version`，此示例将使用 `1` 作为最低版本。

```lua
local function has_compatible_version(path, minimum)
	local data = sys.load_resource(path)
	if not data then
		return false
	end

	local ok, metadata = pcall(json.decode, data)
	return ok and type(metadata) == "table"
		and type(metadata.version) == "number" and metadata.version >= minimum
end

local function remove_old_mounts()
	local minimum = sys.get_config_int("game.minimum_lu_version", 1)
	local version_resources = {
		[hash("liveupdate")] = "/pack/version.json",
		[hash("level-pack")] = "/version_level_pack.json",
		[hash("season-pack")] = "/version_season_pack.json",
	}

	for _, mount in ipairs(liveupdate.get_mounts()) do
		local path = version_resources[mount.name]
		if mount.priority >= 0 and path and not has_compatible_version(path, minimum) then
			liveupdate.remove_mount(mount.name)
		end
	end
end
```

不同包应使用唯一的元数据路径。资源查找遵循挂载优先级，因此多个包使用相同路径时，会读取优先级最高的挂载点中的副本。

## 使用排除的集合代理进行脚本编写

被排除在打包之外的集合代理与普通集合代理的工作方式类似，但有一个重要区别。当它仍然有在捆绑存储中不可用的资源时，向它发送 `load` 消息将导致它失败。

在基于归档的工作流程中，通常应预先确定某个代理需要哪个或哪些归档文件，并在加载之前先挂载它们。要检查某个已知被排除代理在清单中记录的资源哈希，请使用 `collectionproxy.get_resources()`。

挂载内容包后，还可以使用 `collectionproxy.set_collection()` 将被排除且未加载的代理重定向到另一个已编译集合。有关限制和加载顺序，请参阅[更改被排除代理的集合](/manuals/collection-proxy/#changing-an-excluded-proxys-collection)。

在使用 **Exclude** 的旧流程中，随应用发布的主清单会省略外部包独有的条目。`collectionproxy.get_resources()` 读取清单的依赖元数据，并不会检查引用的每一份资源数据是否都可用：

* 在包含代理被排除条目的内容包清单挂载之前，`collectionproxy.get_resources("#proxy")` 会返回空表 `{}`。
* 挂载相关内容包后，它会返回一个非空表，其中包含该代理的资源哈希，例如：

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

此示例通过集合代理 `#level1` 加载一个关卡。在[归档清单](/manuals/archive-manifest/)中，将关卡和 `/pack/version.json` 仅放入 `liveupdate` 包中。例如，在文件中写入 `{"version": 2}`，并将 `game.minimum_lu_version` 设为 `2`。将 `liveupdate.zip` 上传到服务器，然后将 `game.http_url` 设为该文件所在目录的 URL，末尾不加斜杠。

脚本会在加载关卡前检查版本。如果缓存的 ZIP 文件未通过版本检查，脚本会重新下载一次，并检查新文件的版本。关卡正在加载或已加载时，脚本会忽略对同一关卡的重复加载请求。如果其他脚本已挂载该 ZIP 文件或占用了该挂载点名称，此脚本会保留原有挂载点和文件，不做任何改动。

```lua
local filename = "liveupdate.zip"
local path = sys.get_save_file("mygame", filename)
local uri = "zip:" .. path
local minimum = sys.get_config_int("game.minimum_lu_version", 1)

local function has_compatible_version(resource_path, minimum_version)
    local data = sys.load_resource(resource_path)
    if not data then
        return false
    end
    local ok, metadata = pcall(json.decode, data)
    return ok and type(metadata) == "table"
        and type(metadata.version) == "number" and metadata.version >= minimum_version
end

local function in_use()
    for _, mount in ipairs(liveupdate.get_mounts()) do
        if mount.name == hash("liveupdate") or mount.uri == uri then
            return true
        end
    end
    return false
end

local function fail(self, reason)
    self.loading = false
    print("Could not load level1", reason)
end

local function mount_zip(self, retry)
    local function on_mount(self, name, url, result)
        if result == liveupdate.LIVEUPDATE_OK then
            if has_compatible_version("/pack/version.json", minimum) then
                msg.post("#level1", "load")
                return
            end
            if liveupdate.remove_mount(name) ~= liveupdate.LIVEUPDATE_OK then
                return fail(self, "Could not unmount incompatible package")
            end
        end

        if result == liveupdate.LIVEUPDATE_INVAL or in_use() then
            return fail(self, "Package already in use")
        end
        if sys.exists(path) and not os.remove(path) then
            return fail(self, "Could not remove rejected ZIP")
        end
        if retry then
            retry(self)
        else
            fail(self, "Invalid or incompatible download")
        end
    end

    local result = liveupdate.add_mount("liveupdate", uri, 10, on_mount)
    if result ~= liveupdate.LIVEUPDATE_OK then
        fail(self, result)
    end
end

local function download(self)
    local base_url = sys.get_config_string("game.http_url")
    if not base_url then
        return fail(self, "Set game.http_url in game.project")
    end
    local url = base_url .. "/" .. filename
    http.request(url, "GET", function(self, id, response)
        if response.status == 200 then
            mount_zip(self)
        else
            fail(self, response.status)
        end
    end, nil, nil, { path = path, ignore_cache = true })
end

function init(self)
    msg.post("#", "load_level")
end

function on_message(self, message_id, message, sender)
    if message_id == hash("load_level") then
        if self.loading or self.loaded then
            return
        end
        self.loading = true
        if not liveupdate.is_built_with_excluded_files() then
            msg.post("#level1", "load")
        elseif in_use() then
            fail(self, "Package already in use")
        elseif sys.exists(path) then
            mount_zip(self, download)
        else
            download(self)
        end
    elseif message_id == hash("proxy_loaded") then
        self.loading = false
        self.loaded = true
        msg.post(sender, "init")
        msg.post(sender, "enable")
    end
end
```

请在使用 `--all-packages` 构建的应用包中测试下载功能。从编辑器运行游戏时，关卡已可用，因此脚本会跳过下载。
