---
title: Defold의 사운드 스트리밍
brief: 이 매뉴얼은 Defold 게임엔진에서 사운드를 스트리밍하는 방법을 설명합니다.
---

# 사운드 스트리밍 {#sound-streaming}

기본 동작은 사운드 데이터를 전체 로드하는 것이지만, 사용하기 전에 데이터를 청크 단위로 로드하는 것이 유용할 수도 있습니다. 이를 보통 "스트리밍"이라고 합니다.

사운드 스트리밍의 한 가지 장점은 필요한 런타임 메모리가 적다는 것입니다. 또 다른 장점은 예를 들어 HTTP URL에서 컨텐츠를 스트리밍하는 경우 언제든지 컨텐츠를 업데이트할 수 있고, 초기 다운로드도 피할 수 있다는 점입니다.

### 예제

이 설정을 보여 주는 예제 프로젝트가 있습니다: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## 스트리밍 사운드 활성화하기

### 쉬운 방법

리소스 아카이브에 있는 WAV, Ogg Vorbis 또는 Ogg Opus 파일을 스트리밍하려면 *game.project*에서 [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled)를 활성화하세요. Opus를 사용하려면 [App Manifest](/manuals/app-manifest/#sound)에서 **Include Sound Decoder: Opus**도 활성화하세요.

### 런타임 리소스

새 사운드 데이터 리소스를 생성한 다음 사운드 컴포넌트에 설정할 수도 있습니다.

방법은 다음과 같습니다:
* 헤더를 포함한 사운드 파일의 앞부분을 로드하세요.
* [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data)를 호출해 새 사운드 데이터 리소스를 생성합니다.
* [`go.set()`](/ref/go#go.set)을 사용해 새 사운드 데이터 리소스를 사운드 컴포넌트에 설정합니다

다음은 `http.request()`를 사용해 초기 사운드 파일을 가져오는 예제 프로젝트의 발췌입니다.

::: sidenote
실제 스트리밍을 하려면 웹 서버가 [HTTP range requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests)를 준수하고 상태 `206`을 반환해야 합니다. 서버가 `Range` 헤더를 무시하고 상태 `200`을 반환하면 아래 예제는 전체 응답으로 일반적인 비스트리밍 리소스를 생성합니다.
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- 컴포넌트의 리소스 데이터를 오버라이드합니다
    sound.play(self.component)            -- 사운드 재생을 시작합니다
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- HTTP 응답을 위한 콜백입니다.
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

        -- 부분 리소스는 스트리밍을 활성화합니다. filesize는 반환된 범위만이
        -- 아니라 전체 파일의 크기입니다.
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

## 리소스 프로바이더

사운드 파일의 초기 청크를 로드하는 데 다른 방법을 사용할 수도 있습니다. 기억해야 할 중요한 점은 나머지 청크가 리소스 시스템과 그 리소스 프로바이더에서 로드된다는 것입니다. 이 예제에서는 [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount)를 호출해 live update 마운트를 추가함으로써 새 (http) 파일 프로바이더를 추가합니다.

동작하는 예제는 [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)에서 볼 수 있습니다.

```lua
-- 위 예제의 http_result()를 참고하세요

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- 파일의 초기 부분을 요청합니다
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- 마운트 준비가 끝나면 첫 번째 청크를 다운로드하기 위한 요청을 시작할 수 있습니다
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## 사운드 청크 캐쉬

*game.project*의 [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size)는 스트리밍하는 모든 사운드가 공유하는 캐시의 크기를 설정합니다.

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size)는 Defold가 아카이브의 각 사운드 파일에서 처음 읽어 들이는 바이트 수를 설정합니다. 이 크기 이하의 파일은 전체를 로드합니다. 더 큰 파일의 경우 리소스가 로드된 동안 첫 번째 청크가 캐시에 남습니다.

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size)는 두 번째부터 한 번에 읽어 들이는 데이터의 크기를 설정합니다. Defold는 새 청크를 저장할 공간을 확보하기 위해 이 청크들을 캐시에서 제거할 수 있습니다.

::: important
캐시에 유지되는 모든 첫 번째 청크와 재생 중 필요한 추가 청크를 저장할 공간을 충분히 확보하세요. 캐시가 가득 차면 소리가 끊기거나 재생에 실패할 수 있습니다.
:::
