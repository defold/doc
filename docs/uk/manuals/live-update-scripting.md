---
title: Робота з вмістом Live Update у скриптах
brief: Завантажуйте й монтуйте пакети за допомогою API Live Update, перш ніж завантажувати їхній вміст у гру.
---

# Робота з Live Update у скриптах {#scripting-live-update}

::: sidenote
Використовуйте [маніфести архівів](/manuals/archive-manifest/), щоб створювати іменовані пакети. Описаний тут процес завантаження й монтування підтримує як маніфести архівів, так і застарілі налаштування Live Update. Завантажте та змонтуйте всі потрібні пакети перед завантаженням їхнього вмісту у гру.
:::

Основний порядок монтування передбачає використання `liveupdate.add_mount()`, `liveupdate.remove_mount()` і `liveupdate.get_mounts()`. Опис усіх доступних функцій дивіться в повному [довіднику API `liveupdate`](/ref/liveupdate/).

Використовуйте `liveupdate.is_built_with_excluded_files()`, коли в коді потрібно визначити, чи маніфест збірки пакета передбачає наявність виключеного вмісту Live Update:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Результат відображає лише метадані маніфесту збірки. Це не означає, що архів наразі змонтовано або що певний ресурс доступний. Використовуйте `liveupdate.get_mounts()`, щоб перевірити активні монтування, і [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources), щоб перевірити записані в маніфесті хеші ресурсів для проксі колекції (collection proxy).

Завантажте повний ZIP-архів і змонтуйте його за допомогою URI `zip:`. Якщо вміст зібрано за допомогою [маніфесту архівів](/manuals/archive-manifest/), відстежуйте, які пакети містять рівень і його залежності, і змонтуйте їх усі перед завантаженням рівня.

## Отримання монтувань {#get-mounts}

`liveupdate.get_mounts()` повертає монтування, активні в поточному сеансі. Кожен запис має рядок `uri`, числовий `priority` і хеш `name`. Список також містить базові монтування рушія, пріоритети яких менші за нуль і які не можна видалити.

Рушій не відновлює монтування після перезапуску. Якщо застосунку потрібен раніше завантажений вміст у наступному сеансі, він має зберегти URI, ім’я та пріоритет пакета у власних даних збереження й знову викликати `liveupdate.add_mount()` під час запуску.

Використовуйте хеш `mount.name` як ключ таблиці, щоб знайти файл версії кожного пакета. Запишіть номер версії у файл JSON як число, наприклад `{"version": 2}`.

Викличте `remove_old_mounts()` після монтування пакета, перш ніж завантажувати його вміст. У цьому прикладі перевіряються лише пакети з таблиці `version_resources`. Якщо номер версії відсутній, некоректний або менший за мінімальний, функція розмонтує пакет. Якщо не вказати користувацьке налаштування `game.minimum_lu_version`, у прикладі мінімальною версією буде `1`.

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

Використовуйте унікальні шляхи до метаданих для різних пакетів. Пошук ресурсів відбувається відповідно до пріоритету монтування, тому, якщо кілька пакетів використовують той самий шлях, буде прочитано копію з монтування, що має найвищий пріоритет.

## Робота з виключеними проксі колекцій у скриптах {#scripting-with-excluded-collection-proxies}

Проксі колекції, виключений із пакування, працює як звичайний проксі колекції, але має одну важливу відмінність. Якщо надіслати йому повідомлення `load`, коли він усе ще має ресурси, недоступні у сховищі пакета, завантаження завершиться помилкою.

Під час роботи з архівами ви зазвичай заздалегідь визначаєте, який архів або архіви потрібні проксі, і монтуєте їх перед завантаженням. Щоб перевірити записані в маніфесті хеші ресурсів для відомого виключеного проксі, використовуйте `collectionproxy.get_resources()`.

Після монтування пакета виключений і ще не завантажений проксі також можна перенаправити на іншу скомпільовану колекцію за допомогою `collectionproxy.set_collection()`. Обмеження й послідовність завантаження описано в розділі [Змінення колекції виключеного проксі](/manuals/collection-proxy/#changing-an-excluded-proxys-collection).

За застарілої схеми з прапорцем **Exclude** до основного маніфесту в пакеті застосунку не входять записи, що стосуються лише зовнішнього пакета. Функція `collectionproxy.get_resources()` читає метадані залежностей із маніфесту. Вона не перевіряє наявність кожного блоку даних, на який є посилання:

* Поки не змонтовано маніфест пакета, що містить виключені записи проксі, `collectionproxy.get_resources("#proxy")` повертає порожню таблицю `{}`.
* Після монтування відповідного пакета функція повертає непорожню таблицю хешів ресурсів для цього проксі, наприклад:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

У цьому прикладі скрипт завантажує один рівень через проксі колекції `#level1`. У [маніфесті архівів](/manuals/archive-manifest/) додайте рівень і файл `/pack/version.json` лише до пакета `liveupdate`. Наприклад, запишіть у файл `{"version": 2}` і задайте для `game.minimum_lu_version` значення `2`. Вивантажте `liveupdate.zip` на сервер і вкажіть у `game.http_url` URL каталогу без скісної риски в кінці.

Перед завантаженням рівня скрипт перевіряє версію пакета. Якщо ZIP-архів із кешу не пройшов перевірку, скрипт один раз завантажує архів повторно й перевіряє його версію. Поки рівень завантажується або вже завантажений, скрипт ігнорує повторні запити на його завантаження. Якщо інший скрипт уже змонтував цей ZIP-архів або зайняв ім’я монтування, скрипт із прикладу не змінює ні монтування, ні файл.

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

Перевірте завантаження архіву в пакеті гри, зібраному з прапорцем `--all-packages`. Коли ви запускаєте гру з редактора, рівень уже доступний, тому скрипт не завантажує архів із сервера.
