---
title: Scripting Live Update content
brief: Download and mount packages with the Live update API before loading their content.
---

# Scripting Live Update

::: sidenote
Use [archive manifests](/manuals/archive-manifest/) to create named packages. The download and mount workflow described here supports both archive manifests and legacy Live update settings. Download and mount all required packages before loading their content.
:::

The core mounting workflow uses `liveupdate.add_mount()`, `liveupdate.remove_mount()`, and `liveupdate.get_mounts()`. See the complete [`liveupdate` API reference](/ref/liveupdate/) for all available functions.

Use `liveupdate.is_built_with_excluded_files()` when code needs to distinguish a bundle whose build manifest expects excluded Live Update content:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

This reports build-manifest metadata only. It does not mean that an archive is currently mounted or that a particular resource is available. Use `liveupdate.get_mounts()` to inspect active mounts and [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) to inspect manifest-recorded resource hashes for a collection proxy.

Download and mount a complete ZIP archive using a `zip:` URI. For content built with an [archive manifest](/manuals/archive-manifest/), track which packages supply a level and its dependencies, and mount all of them before loading the level.

## Get mounts

`liveupdate.get_mounts()` returns the mounts that are active in the current session. Each entry has a `uri` string, a numeric `priority`, and a `name` hash. The list also contains the engine's base mounts, whose priorities are below zero and which cannot be removed.

Mounts are not restored by the engine after restart. If the application needs previously downloaded content in a later session, it must persist the package URI, name and priority in its own save data and call `liveupdate.add_mount()` again during startup.

Use the `mount.name` hash as a table key to look up each package’s version file. Store the version as a number in the JSON file, for example `{"version": 2}`.

Call `remove_old_mounts()` after mounting a package and before loading its content. The example checks only the packages listed in `version_resources`. It removes the mount if the package version is missing, invalid or below the minimum. If you omit the custom `game.minimum_lu_version` setting, the example uses `1`.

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

Use unique metadata paths for different packages. Resource lookup follows mount priority, so using the same path in several packages would read the copy from the highest-priority mount.

## Scripting with excluded collection proxies

A collection proxy that has been excluded from bundling works as a normal collection proxy, with one important difference. Sending it a `load` message while it still has resources not available in the bundle storage will cause it to fail.

In the archive-based workflow, you generally decide which archive or archives a proxy needs ahead of time and mount them before loading. To inspect the manifest-recorded resource hashes for a known excluded proxy, use `collectionproxy.get_resources()`.

After a package is mounted, an excluded and unloaded proxy can also be redirected to a different compiled collection with `collectionproxy.set_collection()`. See [Changing an excluded proxy's collection](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) for the restrictions and loading sequence.

In the legacy **Exclude** workflow, the bundled main manifest omits entries exclusive to the external package. `collectionproxy.get_resources()` reads manifest dependency metadata; it does not verify that every referenced data blob is available:

* Before a package manifest containing the proxy's excluded entries is mounted, `collectionproxy.get_resources("#proxy")` returns an empty table `{}`.
* After the relevant package is mounted, it returns a non-empty table of resource hashes for that proxy, for example:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

This example loads a single level through the collection proxy `#level1`. In the [archive manifest](/manuals/archive-manifest/), put the level and `/pack/version.json` in the `liveupdate` package only. For example, store `{"version": 2}` in the file and set `game.minimum_lu_version` to `2`. Upload `liveupdate.zip` to the server and set `game.http_url` to the directory URL without a trailing slash.

The script checks the version before loading the level. If it rejects the cached ZIP, it downloads a replacement once and checks it too. Repeated requests for the same level are ignored while it is loading or already loaded. If another script has mounted the ZIP or taken the mount name, this script leaves the mount and file alone.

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

Test the download in a bundle built with `--all-packages`. When you run the game from the editor, the level is already available and the script skips the download.
