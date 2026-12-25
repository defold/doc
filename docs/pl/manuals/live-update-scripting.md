---
title: Skryptowanie zawartości Live update
brief: Pobieraj i montuj pakiety za pomocą API Live Update przed wczytaniem ich zawartości.
---

# Skryptowanie Live update

::: sidenote
Użyj [manifestów archiwów](/manuals/archive-manifest/), aby utworzyć nazwane pakiety. Opisane tu pobieranie i montowanie działa zarówno z manifestami archiwów, jak i ze starszymi ustawieniami Live Update. Pobierz i zamontuj wszystkie wymagane pakiety przed wczytaniem ich zawartości.
:::

Podstawowy przepływ montowania używa funkcji `liveupdate.add_mount()`, `liveupdate.remove_mount()` i `liveupdate.get_mounts()`. Pełną listę dostępnych funkcji znajdziesz w [dokumentacji API `liveupdate`](/ref/liveupdate/).

Użyj `liveupdate.is_built_with_excluded_files()`, gdy kod musi rozróżnić bundle, którego manifest budowania oczekuje wykluczonej zawartości Live Update:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Funkcja informuje wyłącznie o metadanych manifestu budowania. Nie oznacza to, że archiwum jest obecnie zamontowane ani że konkretny zasób jest dostępny. Aktywne mounty sprawdzaj za pomocą `liveupdate.get_mounts()`, a hashe zasobów zapisane w manifeście pełnomocnika kolekcji za pomocą [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources).

Pobierz i zamontuj całe archiwum ZIP za pomocą identyfikatora URI ze schematem `zip:`. Jeśli zawartość powstała z użyciem [manifestu archiwów](/manuals/archive-manifest/), śledź, które pakiety dostarczają poziom i jego zależności. Zamontuj je wszystkie przed wczytaniem poziomu.

<a id="pobieranie-mountów"></a>

## Pobieranie mountów {#get-mounts}

`liveupdate.get_mounts()` zwraca mounty aktywne w bieżącej sesji. Każdy wpis zawiera łańcuch znaków `uri`, liczbowy priorytet `priority` oraz hash `name`. Lista zawiera również podstawowe mounty silnika, których priorytety są ujemne i których nie można usunąć.

Silnik nie przywraca mountów po ponownym uruchomieniu. Jeśli aplikacja potrzebuje wcześniej pobranej zawartości w kolejnej sesji, musi zapisać URI pakietu, nazwę i priorytet we własnych danych zapisu, a podczas uruchamiania ponownie wywołać `liveupdate.add_mount()`.

Użyj wartości skrótu `mount.name` jako klucza tabeli, aby znaleźć plik z wersją każdego pakietu. Zapisz numer wersji w pliku JSON, na przykład `{"version": 2}`.

Wywołaj `remove_old_mounts()` po zamontowaniu pakietu, zanim wczytasz jego zawartość. Przykład sprawdza tylko pakiety wymienione w `version_resources`. Odmontowuje pakiet, jeśli brakuje numeru wersji, jest on nieprawidłowy lub niższy od wymaganego minimum. Jeśli pominiesz własne ustawienie `game.minimum_lu_version`, przykład przyjmie `1` jako minimalną wersję.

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

Używaj unikalnych ścieżek metadanych dla różnych pakietów. Wyszukiwanie zasobów uwzględnia priorytet mounta, więc użycie tej samej ścieżki w kilku pakietach spowoduje odczytanie kopii z mounta o najwyższym priorytecie.

## Skryptowanie z wykluczonymi pełnomocnikami kolekcji

Pełnomocnik kolekcji, który został wykluczony z bundlowania, działa jak zwykły pełnomocnik kolekcji, z jedną ważną różnicą. Wysłanie do niego wiadomości `load`, kiedy nadal ma zasoby niedostępne w magazynie bundla, spowoduje błąd.

W przepływie opartym na archiwach zwykle z góry decydujesz, którego archiwum lub archiwów potrzebuje proxy, i montujesz je przed wczytaniem. Aby sprawdzić zapisane w manifeście hashe zasobów znanego wykluczonego proxy, użyj `collectionproxy.get_resources()`.

Po zamontowaniu pakietu wykluczony i niewczytany pełnomocnik można również przekierować do innej skompilowanej kolekcji za pomocą `collectionproxy.set_collection()`. Ograniczenia i kolejność wczytywania opisano w sekcji [Zmienianie kolekcji wykluczonego pełnomocnika](/manuals/collection-proxy/#changing-an-excluded-proxys-collection).

W starszym trybie opartym na **Exclude** główny manifest dołączony do aplikacji pomija wpisy należące wyłącznie do pakietu zewnętrznego. Funkcja `collectionproxy.get_resources()` odczytuje metadane zależności z manifestu, ale nie sprawdza dostępności danych wszystkich wskazanych zasobów:

* Przed zamontowaniem manifestu pakietu zawierającego wykluczone wpisy proxy funkcja `collectionproxy.get_resources("#proxy")` zwraca pustą tabelę `{}`.
* Po zamontowaniu odpowiedniego pakietu zwraca niepustą tabelę hashy zasobów dla danego proxy, na przykład:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Poniższy przykład zakłada, że zasoby są dostępne pod adresem URL podanym w ustawieniu `game.http_url`.

```lua

-- Musisz śledzić, które archiwum zawiera jaką zawartość
-- W tym przykładzie używamy tylko jednego archiwum liveupdate, które zawiera wszystkie brakujące zasoby.
-- Jeśli używasz wielu archiwów, musisz odpowiednio zorganizować pobieranie
local lu_infos = {
    liveupdate = {
        name = "liveupdate",
        priority = 10,
    }
}

local function get_lu_info_for_level(level_name)
    if level_name == "level1" then
        return lu_infos['liveupdate']
    end
end

local function mount_zip(self, name, priority, path, callback)
    liveupdate.add_mount(name, "zip:" .. path, priority, function(_self, _name, _uri, _result) -- <1>
        callback(_name, _uri, _result)
    end)
end

local function has_mount(name)
    local name_hash = hash(name)
    for _, mount in ipairs(liveupdate.get_mounts()) do
        if mount.name == name_hash then
            return true
        end
    end
    return false
end

function init(self)
    self.http_url = sys.get_config_string("game.http_url", nil) -- <2>

    local level_name = "level1"

    local info = get_lu_info_for_level(level_name) -- <3>

    msg.post("#", "load_level", {level = "level1", info = info }) -- <4>
end

function on_message(self, message_id, message, sender)
    if message_id == hash("load_level") then
        local proxy_resources = collectionproxy.get_resources("#" .. message.level) -- <5>

        -- Build publikujący zawartość Live Update pomija wykluczone wpisy w manifeście
        -- bundla, więc ta tabela jest pusta, dopóki nie zostanie zamontowany manifest
        -- odpowiedniego pakietu. Po zamontowaniu zawiera hashe zasobów proxy.
        if message.info and #proxy_resources == 0 and not has_mount(message.info.name) then
            msg.post("#", "download_archive", message) -- <6>
        else
            msg.post("#" .. message.level, "load")
        end

    elseif message_id == hash("download_archive") then
        local zip_filename = message.info.name .. ".zip"
        local download_path = sys.get_save_file("mygame", zip_filename)
        local url = self.http_url .. "/" .. zip_filename

        -- Sprawdź, czy archiwum już istnieje. Jeśli tak, spróbuj je zamontować!
        if sys.exists(download_path) then
            mount_zip(self, message.info.name, message.info.priority, download_path, function(name, uri, result) -- <8>
                if result == liveupdate.LIVEUPDATE_OK then
                    msg.post("#", "load_level", message) -- spróbuj ponownie wczytać poziom
                else
                    os.remove(download_path)             -- usuń je i spróbuj
                    msg.post("#", "load_level", message) -- ponownie je pobrać
                end
            end)
        else
            -- Wykonaj żądanie. Możesz użyć poświadczeń.
            http.request(url, "GET", function(self, id, response) -- <7>
                if response.status == 200 or response.status == 304 then
                    mount_zip(self, message.info.name, message.info.priority, download_path, function(name, uri, result) -- <8>
                        if result == liveupdate.LIVEUPDATE_OK then
                            msg.post("#", "load_level", message) -- spróbuj ponownie wczytać poziom
                        else
                            print("Failed to mount archive", download_path, ":", result)
                        end
                    end)
                else
                    print("Failed to download archive", download_path, "from", url, ":", response.status)
                end
            end, nil, nil, {path=download_path})
        end

    elseif message_id == hash("proxy_loaded") then -- Poziom jest wczytany, więc możemy go włączyć.
        msg.post(sender, "init")
        msg.post(sender, "enable")
    end
end
```

1. `liveupdate.add_mount()` montuje jedno archiwum, używając podanej nazwy, priorytetu i pliku zip. Dane stają się wtedy natychmiast dostępne do wczytania, bez potrzeby restartowania silnika. Mount jest aktywny tylko w bieżącej sesji. Zapisz ścieżkę pobranego pakietu i wymagane ustawienia mounta we własnych trwałych danych, a po każdym restarcie ponownie wywołaj `liveupdate.add_mount()`.
2. Trzeba przechowywać archiwum online, na przykład w S3, skąd będzie można je pobrać.
3. Mając nazwę pełnomocnika kolekcji, trzeba ustalić, które archiwum lub archiwa pobrać i jak je zamontować.
4. Przy starcie próbujemy wczytać poziom.
5. W tym przepływie publikowania archiwum użyj `collectionproxy.get_resources()`, aby sprawdzić metadane wykluczonej zawartości proxy. Funkcja zwraca `{}`, dopóki manifest odpowiedniego pakietu nie zostanie zamontowany, a po zamontowaniu zwraca niepustą tabelę hashy zasobów. Hashe opisują zależności; sam wynik nie potwierdza dostępności każdego bloba danych.
6. Jeśli proxy używa zawartości Live Update, a pasujące archiwum nie jest jeszcze zamontowane, pobieramy je i montujemy przed wczytaniem proxy.
7. Wykonaj żądanie HTTP i pobierz archiwum do `download_path`.
8. Dane zostały pobrane i czas je zamontować w uruchomionym silniku.


Gdy kod wczytywania jest już gotowy, możemy przetestować aplikację. Jednak uruchamianie jej z poziomu edytora nie pobierze żadnych zasobów. Dzieje się tak dlatego, że Live update jest funkcją bundla. Gdy uruchamiasz w środowisku edytora, żadne zasoby nigdy nie są wykluczane. Aby upewnić się, że wszystko działa poprawnie, musimy utworzyć bundle.
