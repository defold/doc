---
title: Потокове завантаження звуку в Defold
brief: Цей посібник пояснює, як потоково завантажувати звуки в ігровий рушій Defold
---

# Потокове завантаження звуку {#sound-streaming}

За замовчуванням звукові дані завантажуються повністю, але іноді корисно завантажувати їх фрагментами перед використанням. Це часто називають «потоковим завантаженням» (streaming).

Одна з переваг потокового завантаження звуку — менше споживання пам’яті під час виконання. Інша перевага полягає в тому, що, завантажуючи вміст потоково, наприклад, з HTTP URL, ви можете оновлювати його будь-коли, а також уникнути початкового завантаження.

### Приклад {#example}

Існує проєкт-приклад, що демонструє таке налаштування: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Як увімкнути потокове завантаження звуків {#how-to-enable-streaming-sounds}

### Простий спосіб {#easy-way}

Щоб завантажувати файли WAV, Ogg Vorbis або Ogg Opus з архіву ресурсів у потоковому режимі, увімкніть [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) у *game.project*. Для Opus також увімкніть **Include Sound Decoder: Opus** у [маніфесті застосунку](/manuals/app-manifest/#sound).

### Ресурси під час виконання {#runtime-resources}

Також можна створити новий ресурс звукових даних і призначити його звуковому компоненту (sound component).

Для цього:
* Завантажте початок звукового файлу разом із заголовком.
* Створіть новий ресурс звукових даних, викликавши [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Призначте новий ресурс звукових даних звуковому компоненту за допомогою [`go.set()`](/ref/go#go.set)

Нижче наведено фрагмент із проєкту-прикладу, у якому `http.request()` використовується для початкового отримання звукового файлу.

::: sidenote
Для потокового завантаження вебсервер має обробляти [HTTP-запити діапазонів](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) і повертати код статусу `206`. Якщо сервер ігнорує заголовок `Range` і повертає код статусу `200`, наведений нижче приклад натомість створює звичайний ресурс без потокового завантаження з повної відповіді.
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

## Постачальники ресурсів {#resource-providers}

Для завантаження початкового фрагмента звукового файлу можна використовувати й інші способи. Важливо пам’ятати, що решта фрагментів завантажується через систему ресурсів та її постачальників ресурсів. У цьому прикладі ми додаємо нового постачальника файлів (HTTP), додаючи точку монтування Live Update за допомогою виклику [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Робочий приклад можна знайти тут: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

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

## Кеш звукових фрагментів {#sound-chunk-cache}

У *game.project* параметр [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) задає розмір спільного кешу для всіх звуків, які завантажуються в потоковому режимі.

Параметр [`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) визначає, скільки байтів Defold спочатку зчитує з кожного звукового файлу в архіві. Файли, розмір яких не перевищує це значення, завантажуються повністю. Для більших файлів перший фрагмент залишається в кеші, доки ресурс завантажено.

Параметр [`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) задає розмір наступних фрагментів. Defold може вилучати ці фрагменти з кешу, щоб звільнити місце для нових.

::: important
Залиште достатньо місця для всіх збережених перших фрагментів і додаткових фрагментів, потрібних під час відтворення. Якщо кеш заповниться, звук може перериватися або взагалі не відтворюватися.
:::
