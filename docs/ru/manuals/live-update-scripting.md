---
title: Скриптование контента Live Update
brief: Как скачать и смонтировать пакеты с помощью API Live Update перед загрузкой их содержимого.
---

# Скриптование Live Update

::: sidenote
Для создания именованных пакетов используйте [манифесты архивов](/manuals/archive-manifest/). Описанный здесь порядок скачивания и монтирования подходит и для манифестов архивов, и для устаревших настроек Live Update. Перед загрузкой ресурсов скачайте и смонтируйте все необходимые пакеты.
:::

Основной процесс монтирования использует `liveupdate.add_mount()`, `liveupdate.remove_mount()` и `liveupdate.get_mounts()`. Полный список доступных функций см. в [справочнике API `liveupdate`](/ref/liveupdate/).

Если коду необходимо определить, ожидает ли манифест сборки исключённый контент Live Update, используйте `liveupdate.is_built_with_excluded_files()`:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Функция сообщает только о метаданных манифеста сборки. Она не означает, что какой-либо архив сейчас смонтирован или что конкретный ресурс доступен. Для просмотра активных mount'ов используйте `liveupdate.get_mounts()`, а для просмотра записанных в манифесте хешей ресурсов Collection Proxy --- [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources).

Скачайте ZIP-архив целиком и смонтируйте его с помощью URI со схемой `zip:`. Если контент собран с [манифестом архивов](/manuals/archive-manifest/), отслеживайте, в каких пакетах находятся уровень и его зависимости. Смонтируйте все эти пакеты перед загрузкой уровня.

<a id="получение-mountов"></a>

## Получение mount'ов {#get-mounts}

`liveupdate.get_mounts()` возвращает mount'ы, активные в текущей сессии. Каждая запись содержит строку `uri`, числовой `priority` и хеш `name`. Список также содержит базовые mount'ы движка, приоритет которых меньше нуля и которые невозможно удалить.

Движок не восстанавливает mount'ы после перезапуска. Если приложению нужен ранее скачанный контент в следующей сессии, оно должно сохранить URI, имя и приоритет пакета в собственных данных сохранения и снова вызвать `liveupdate.add_mount()` при запуске.

Используйте хеш `mount.name` как ключ таблицы, чтобы найти файл версии каждого пакета. Укажите номер версии в файле JSON в виде числа, например `{"version": 2}`.

Вызовите `remove_old_mounts()` после монтирования пакета, прежде чем загружать его содержимое. В этом примере проверяются только пакеты из таблицы `version_resources`. Если номер версии отсутствует, некорректен или меньше минимального, функция размонтирует пакет. Если пользовательская настройка `game.minimum_lu_version` не задана, в примере используется минимальная версия `1`.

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

Используйте уникальные пути метаданных для разных пакетов. Поиск ресурсов следует приоритету mount, поэтому одинаковый путь в нескольких пакетах приведёт к чтению копии из mount с наибольшим приоритетом.

## Скриптование с исключенными collection proxy

Collection proxy, исключенный из бандла, работает как обычный collection proxy, но с одним важным отличием. Если отправить ему сообщение `load`, пока часть его ресурсов недоступна в хранилище бандла, загрузка завершится ошибкой.

В архивном сценарии вы обычно заранее определяете, какой архив или набор архивов нужен proxy, и монтируете их перед загрузкой. Чтобы просмотреть записанные в манифесте хеши ресурсов известного исключённого proxy, используйте `collectionproxy.get_resources()`.

После монтирования пакета исключённый и незагруженный прокси также можно перенаправить на другую скомпилированную коллекцию с помощью `collectionproxy.set_collection()`. Ограничения и порядок загрузки описаны в разделе [Изменение коллекции исключённого прокси](/manuals/collection-proxy/#changing-an-excluded-proxys-collection).

При использовании устаревшего механизма **Exclude** основной манифест в бандле не содержит записей о ресурсах, находящихся только во внешнем пакете. Функция `collectionproxy.get_resources()` читает из манифеста метаданные зависимостей без проверки доступности данных каждого ресурса:

* до монтирования манифеста пакета с исключёнными записями proxy вызов `collectionproxy.get_resources("#proxy")` возвращает пустую таблицу `{}`;
* после монтирования соответствующего пакета функция возвращает непустую таблицу хешей ресурсов этого proxy, например:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

В этом примере скрипт загружает один уровень через collection proxy `#level1`. В [манифесте архивов](/manuals/archive-manifest/) включите уровень и файл `/pack/version.json` только в пакет `liveupdate`. Например, запишите в файл `{"version": 2}` и задайте для `game.minimum_lu_version` значение `2`. Загрузите `liveupdate.zip` на сервер и укажите в `game.http_url` URL каталога без косой черты в конце.

Перед загрузкой уровня скрипт проверяет версию пакета. Если ZIP-архив из кеша не прошёл проверку, скрипт один раз скачивает архив заново и проверяет его версию. Пока уровень загружается или уже загружен, скрипт игнорирует повторные запросы на его загрузку. Если другой скрипт уже смонтировал этот ZIP-архив или занял имя mount'а, скрипт из примера не изменяет ни mount, ни файл.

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

Проверьте скачивание архива в бандле, собранном с флагом `--all-packages`. При запуске игры из редактора уровень уже доступен, поэтому скрипт не скачивает архив.
