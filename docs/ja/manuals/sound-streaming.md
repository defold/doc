---
title: Defold のサウンドストリーミング
brief: このマニュアルでは、Defold ゲームエンジンにサウンドをストリーミングする方法を説明します
---

# サウンドストリーミング {#sound-streaming}

既定の動作ではサウンドデータをすべて読み込みますが、使用する前にチャンク単位でデータを読み込むことが役立つ場合もあります。これは一般に「ストリーミング（streaming）」と呼ばれます。

サウンドストリーミングの利点の1つは、実行時に必要なメモリを減らせることです。また、たとえば HTTP URL からコンテンツをストリーミングする場合は、いつでもコンテンツを更新でき、最初のダウンロードも避けられます。

### サンプル {#example}

この構成を紹介するサンプルプロジェクトがあります: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## サウンドストリーミングを有効にする方法 {#how-to-enable-streaming-sounds}

### 簡単な方法 {#easy-way}

リソースアーカイブ内の WAV、Ogg Vorbis、Ogg Opus ファイルをストリーミング再生するには、*game.project* で [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) を有効にします。Opus を使う場合は、[アプリマニフェスト](/manuals/app-manifest/#sound) の **Include Sound Decoder: Opus** も有効にしてください。

### 実行時のリソース {#runtime-resources}

新しいサウンドデータリソース（sound data resource）を作成し、サウンドコンポーネント（sound component）に設定することもできます。

手順は次のとおりです:
* ヘッダーを含むサウンドファイルの先頭部分を読み込みます。
* [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data) を呼び出して、新しいサウンドデータリソースを作成します。
* [`go.set()`](/ref/go#go.set) を使って、新しいサウンドデータリソースをサウンドコンポーネントに設定します

以下はサンプルプロジェクトからの抜粋で、`http.request()` を使ってサウンドファイルの先頭部分を取得します。

::: sidenote
実際にストリーミングするには、ウェブサーバーが [HTTP 範囲リクエスト](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests)に従い、ステータス `206` を返す必要があります。サーバーが `Range` ヘッダーを無視してステータス `200` を返す場合、以下のサンプルでは、代わりにレスポンス全体からストリーミングしない通常のリソースを作成します。
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- override the resource data on the component
    sound.play(self.component)            -- start playing the sound
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- Callback for the http response.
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

        -- A partial resource enables streaming. filesize is the size of the
        -- complete file, not only the returned range.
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

## リソースプロバイダー {#resource-providers}

サウンドファイルの最初のチャンクは、ほかの方法でも読み込めます。覚えておくべき重要な点は、残りのチャンクがリソースシステムとそのリソースプロバイダー（resource provider）から読み込まれることです。このサンプルでは、[liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount) を呼び出して Live Update のマウントを追加することで、新しい HTTP ファイルプロバイダーを追加します。

動作するサンプルは [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming) にあります。

```lua
-- See http_result() from above example

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- Request the initial part of the file
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- once the mount is ready, we can start our request for downloading the first chunk
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## サウンドチャンクのキャッシュ {#sound-chunk-cache}

*game.project* の [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) で、すべてのストリーミングサウンドが共有するキャッシュのサイズを設定します。

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) は、アーカイブ内の各サウンドファイルから Defold が最初に読み込むバイト数を指定します。このサイズに収まるファイルはすべてのデータが読み込まれます。それより大きなファイルでは、リソースが読み込まれている間、最初のチャンクがキャッシュに残ります。

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) は、2 回目以降の読み込みサイズを指定します。Defold は新しいチャンクのために、これらのチャンクをキャッシュから削除できます。

::: important
キャッシュには、保持されるすべての先頭チャンクと再生中に必要な追加チャンクが収まる容量を確保してください。容量が足りないと、音が途切れたり、再生に失敗したりすることがあります。
:::
