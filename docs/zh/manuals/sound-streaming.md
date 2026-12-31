---
title: Defold 中的声音流传输
brief: 本手册介绍了如何将声音流式传输到 Defold 游戏引擎中
---

# 声音流传输 {#sound-streaming}

虽然默认行为是完整加载声音数据，但在使用前分块加载数据可能也是有益的。这通常被称为"流传输"。

声音流传输的一个好处是需要更少的运行时内存，另一个好处是如果您从例如 http url 流式传输内容，您可以随时更新内容，并避免初始下载。

### 示例

有一个展示此设置的示例项目：[https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## 如何启用声音流传输

### 简单方法

要从资源归档中流式播放 WAV、Ogg Vorbis 或 Ogg Opus 文件，请在 *game.project* 中启用 [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled)。对于 Opus，还需在 [App Manifest](/manuals/app-manifest/#sound) 中启用 **Include Sound Decoder: Opus**。

### 运行时资源

您也可以创建一个新的声音数据资源，并将其设置为声音组件。

您可以通过以下方式执行此操作：
* 加载声音文件的起始部分，包括文件头。
* 通过调用 [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data) 创建一个新的声音数据资源
* 使用 [`go.set()`](/ref/go#go.set) 将新的声音数据资源设置为声音组件

以下是示例项目中的摘录，使用 `http.request()` 获取初始声音文件。

::: sidenote
真正的流式传输要求 Web 服务器正确处理 [HTTP 范围请求](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) 并返回状态码 `206`。如果服务器忽略 `Range` 标头并返回状态码 `200`，下面的示例会改为使用完整响应创建普通的非流式资源。
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- 覆盖组件上的资源数据
    sound.play(self.component)            -- 开始播放声音
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- http 响应的回调函数
local function http_result(self, _id, response)
    if response.status ~= 200 and response.status ~= 206 then
        return
    end

    local options = {
        data = response.response,
    }

    if response.status == 206 then
        local rstart, _, filesize = parse_content_range(response.headers["content-range"])
        if rstart ~= 0 or not filesize then
            print("Invalid Content-Range response")
            return
        end

        -- 部分资源会启用流式传输。filesize 是完整文件的大小，
        -- 而不只是返回的范围。
        if #response.response < filesize then
            options.filesize = filesize
            options.partial = true
        end
    end

    local relative_path = self.filename
    print("Creating resource", relative_path)
    local resource_hash = resource.create_sound_data(relative_path, options)
    play_sound(self, resource_hash)
end

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end
```

## 资源提供者

您可以使用其他方式加载声音文件的初始块。重要的是要记住，其余的块是从资源系统及其资源提供者加载的。在此示例中，我们通过调用使用 [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount) 添加一个新的 (http) 文件提供者，通过添加实时更新挂载点。

您可以在 [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming) 中找到一个工作示例。

```lua
-- 参见上面示例中的 http_result()

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- 请求文件的初始部分
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- 一旦挂载点准备就绪，我们就可以开始请求下载第一个块
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## 声音块缓存

在 *game.project* 中，[`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) 设置所有流式播放的声音共享的缓存大小。

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) 决定 Defold 最初从归档中的每个声音文件读取多少字节。不超过此大小的文件会一次性全部加载。对于较大的文件，只要资源尚未卸载，第一个数据块就会一直保留在缓存中。

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) 设置后续每次读取的大小。Defold 可以从缓存中移除这些数据块，为新的数据块腾出空间。

::: important
请为所有保留的首个数据块和播放时所需的额外数据块留出足够的空间。缓存空间不足时，播放可能会卡顿或失败。
:::
