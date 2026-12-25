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

W tym przykładzie skrypt wczytuje jeden poziom za pomocą pełnomocnika kolekcji `#level1`. W [manifeście archiwów](/manuals/archive-manifest/) umieść poziom i plik `/pack/version.json` wyłącznie w pakiecie `liveupdate`. Na przykład zapisz w pliku `{"version": 2}` i ustaw `game.minimum_lu_version` na `2`. Prześlij `liveupdate.zip` na serwer i w polu `game.http_url` podaj adres URL katalogu bez ukośnika na końcu.

Przed wczytaniem poziomu skrypt sprawdza wersję pakietu. Jeśli archiwum ZIP z pamięci podręcznej nie przejdzie weryfikacji, skrypt pobiera archiwum ponownie tylko raz i sprawdza jego wersję. Gdy poziom jest w trakcie wczytywania lub został już wczytany, skrypt ignoruje kolejne żądania wczytania tego samego poziomu. Jeśli inny skrypt zamontował już to archiwum ZIP lub zajął nazwę mounta, skrypt z przykładu nie zmienia ani mounta, ani pliku.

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

Przetestuj pobieranie archiwum w bundlu utworzonym z flagą `--all-packages`. Gdy uruchamiasz grę z edytora, poziom jest już dostępny, więc skrypt pomija pobieranie archiwum.
