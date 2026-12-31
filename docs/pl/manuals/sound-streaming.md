---
title: Strumieniowanie dźwięku w Defold
brief: Ta instrukcja wyjaśnia, jak strumieniować dźwięki do silnika Defold
---

# Strumieniowanie dźwięku {#sound-streaming}

Domyślnie dane dźwiękowe są wczytywane w całości, ale czasem korzystniejsze może być ładowanie ich partiami, jeszcze przed użyciem. Nazywa się to strumieniowaniem.

Jedną z korzyści strumieniowania dźwięku jest mniejsze zużycie pamięci w czasie działania. Inną jest to, że jeśli strumieniujesz treści np. z adresu HTTP, możesz je aktualizować w dowolnym momencie i uniknąć początkowego pobierania.

### Przykład

Istnieje przykładowy projekt demonstrujący to rozwiązanie: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Jak włączyć strumieniowanie dźwięków

### Najprostszy sposób

Aby strumieniować pliki WAV, Ogg Vorbis lub Ogg Opus z archiwum zasobów, włącz [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) w pliku *game.project*. W przypadku formatu Opus włącz też **Include Sound Decoder: Opus** w [manifeście aplikacji](/manuals/app-manifest/#sound).

### Zasoby w czasie działania

Możesz też utworzyć nowy zasób danych dźwięku i przypisać go do komponentu dźwięku.

Zrób to w ten sposób:
* Wczytaj początek pliku dźwiękowego wraz z nagłówkiem.
* Utwórz nowy zasób danych dźwięku, wywołując [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Ustaw nowy zasób danych dźwięku na komponencie dźwięku, używając [`go.set()`](/ref/go#go.set)

Poniżej znajduje się fragment przykładowego projektu, który używa `http.request()` do pobrania początkowej części pliku dźwiękowego.

::: sidenote
Rzeczywiste strumieniowanie wymaga, aby serwer WWW respektował [żądania zakresowe HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) i zwracał status `206`. Jeśli serwer zignoruje nagłówek `Range` i zwróci status `200`, poniższy przykład utworzy zwykły, niestrumieniowany zasób z pełnej odpowiedzi.
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- zastąp dane zasobu na komponencie
    sound.play(self.component)            -- rozpocznij odtwarzanie dźwięku
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- Funkcja zwrotna dla odpowiedzi HTTP.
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

        -- Zasób częściowy włącza strumieniowanie. filesize jest rozmiarem
        -- całego pliku, a nie tylko zwróconego zakresu.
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

## Dostawcy zasobów

Początkową część pliku dźwiękowego możesz wczytać także innymi sposobami. Ważne jest to, że pozostałe części są ładowane przez system zasobów i jego dostawców zasobów. W tym przykładzie dodajemy nowego dostawcę plików (http), tworząc punkt montowania live update za pomocą [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Działający przykład znajdziesz w [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

```lua
-- Zobacz http_result() z powyższego przykładu

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- Zażądaj początkowej części pliku
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- gdy punkt montowania będzie gotowy, możemy rozpocząć pobieranie pierwszej części
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## Pamięć podręczna fragmentów dźwięku

W pliku *game.project* ustawienie [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) określa rozmiar pamięci podręcznej wspólnej dla wszystkich strumieniowanych dźwięków.

Ustawienie [`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) określa, ile bajtów Defold początkowo wczytuje z każdego pliku dźwiękowego w archiwum. Pliki mieszczące się w tym limicie są wczytywane w całości. W przypadku większych plików pierwszy fragment pozostaje w pamięci podręcznej tak długo, jak długo zasób jest załadowany.

Ustawienie [`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) określa rozmiar kolejnych odczytów. Defold może usuwać te fragmenty z pamięci podręcznej, aby zrobić miejsce na nowe.

::: important
Zarezerwuj miejsce na wszystkie przechowywane pierwsze fragmenty oraz dodatkowe fragmenty potrzebne podczas odtwarzania. Jeśli pamięć podręczna się zapełni, dźwięk może się zacinać lub odtwarzanie może się nie powieść.
:::
