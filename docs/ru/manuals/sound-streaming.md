---
title: Потоковая загрузка звука в Defold
brief: В этом руководстве объясняется, как организовать потоковую загрузку звука в игровой движок Defold
---

# Потоковая загрузка звука {#sound-streaming}

Хотя по умолчанию звуковые данные загружаются целиком, в некоторых случаях может быть полезно загружать их частями перед использованием. Это обычно называют "потоковой загрузкой" (streaming).

Одно из преимуществ потоковой загрузки звука состоит в том, что во время выполнения требуется меньше памяти. Другое преимущество в том, что если вы загружаете контент, например, по HTTP URL, то можете обновлять его в любое время, а также избежать первоначальной полной загрузки.

### Пример

Есть пример проекта, демонстрирующий такую настройку: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Как включить потоковую загрузку звука

### Простой способ

Для потоковой загрузки файлов WAV, Ogg Vorbis или Ogg Opus из архива ресурсов включите [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) в *game.project*. Для Opus также включите **Include Sound Decoder: Opus** в [манифесте приложения](/manuals/app-manifest/#sound).

### Ресурсы времени выполнения

Также можно создать новый ресурс звуковых данных и назначить его звуковому компоненту.

Для этого нужно:
* Загрузите начало звукового файла вместе с заголовком.
* Создать новый ресурс звуковых данных, вызвав [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Назначить новый ресурс звуковых данных звуковому компоненту с помощью [`go.set()`](/ref/go#go.set)

Ниже приведен фрагмент из примерного проекта, использующий `http.request()` для получения начального звукового файла.

::: sidenote
Для настоящего потокового воспроизведения веб-сервер должен обрабатывать [диапазонные HTTP-запросы](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) и возвращать статус `206`. Если сервер игнорирует заголовок `Range` и возвращает статус `200`, приведённый ниже пример вместо потокового ресурса создаёт обычный ресурс из полного ответа.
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

## Провайдеры ресурсов

Можно использовать и другие способы загрузки начального фрагмента звукового файла. Важно помнить, что остальные фрагменты загружаются через систему ресурсов и ее провайдеров ресурсов. В этом примере мы добавляем нового (HTTP) файлового провайдера, добавляя mount live update с помощью вызова [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Рабочий пример можно найти здесь: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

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

## Кэш звуковых фрагментов

В *game.project* параметр [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) задаёт размер общего кэша для всех звуков, загружаемых в потоковом режиме.

Параметр [`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) определяет, сколько байтов Defold изначально считывает из каждого звукового файла в архиве. Файлы, которые укладываются в этот размер, загружаются целиком. У более крупных файлов первый фрагмент остаётся в кэше, пока ресурс загружен.

Параметр [`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) задаёт размер последующих фрагментов. Defold может вытеснять эти фрагменты из кэша, чтобы освободить место для новых.

::: important
Предусмотрите место для всех сохраняемых первых фрагментов и дополнительных фрагментов, необходимых во время воспроизведения. Если кэш заполнится, звук может прерываться или вовсе не воспроизводиться.
:::
