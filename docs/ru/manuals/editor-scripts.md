---
title: Скрипты редактора
brief: Это руководство объясняет, как расширить редактор с помощью Lua
---

# Скрипты редактора

Файлы Lua с расширением `.editor_script` позволяют добавлять пользовательские пункты меню, панели (panes) и хуки жизненного цикла редактора. С их помощью можно настроить редактор под свой рабочий процесс.

## Время выполнения скрипта редактора

Сценарии редактора выполняются внутри редактора, в Lua VM, эмулированной Java VM. Все скрипты работают в одном едином окружении, а это означает, что они могут взаимодействовать друг с другом. Вы можете подключать через `require` модули Lua, также как и файлы `.script`, но версия Lua, работающая внутри редактора, отличается, поэтому убедитесь, что ваш общий код совместим. Редактор использует Lua версии 5.2.x, а точнее [luaj](https://github.com/luaj/luaj) — в настоящее время это единственное жизнеспособное решение для запуска Lua на JVM. Кроме того, есть некоторые ограничения:
- отсутствует пакет `debug`;
- отсутствует `os.execute`, однако предоставляется аналог — `editor.execute()`;
- отсутствуют `os.tmpname` и `io.tmpfile` — в настоящее время скрипты редактора могут обращаться к файлам только внутри каталога проекта;
- отсутствует `os.rename`, хотя мы планируем его добавить;
- отсутствуют `os.exit` и `os.setlocale`;
- нельзя использовать некоторые функции, выполнение которых занимает длительное время, в контекстах, где редактор ожидает немедленного ответа от скрипта. См. раздел [Режимы выполнения](#execution-modes) для подробностей.

Все расширения редактора, определённые в скриптах редактора, загружаются при открытии проекта. При извлечении библиотек расширения перезагружаются, так как в библиотеках, от которых вы зависите, могут появиться новые скрипты редактора. Во время этой перезагрузки изменения в ваших собственных скриптах редактора не учитываются, поскольку вы можете находиться в процессе их изменения. Чтобы перезагрузить и их, нужно выполнить команду **Project → Reload Editor Scripts**.

## Анатомия `.editor_script`

Каждый скрипт редактора должен возвращать модуль, подобный этому:
```lua
local M = {}

function M.get_commands()
  -- TODO - определить команды редактора
end

function M.get_panes()
  -- TODO - определить панели редактора
end

function M.get_language_servers()
  -- TODO - определить языковые серверы
end

function M.get_prefs_schema()
  -- TODO - определить настройки
end

return M
```
Затем редактор собирает все скрипты редактора, определённые в проекте и библиотеках, загружает их в единую виртуальную машину Lua и вызывает их при необходимости. Подробнее см. в разделах [Команды](#commands), [Панели](#panes) и [Хуки жизненного цикла](#lifecycle-hooks).

## API редактора

Вы можете взаимодействовать с редактором, используя пакет `editor`, который определяет этот API:
- `editor.platform` — строка: `"x86_64-win32"` для Windows, `"x86_64-macos"` для macOS или `"x86_64-linux"` для Linux.
- `editor.version` — строка, версия Defold, например `"1.4.8"`.
- `editor.engine_sha1` — строка, SHA1 движка Defold.
- `editor.editor_sha1` — строка, SHA1 редактора Defold.
- `editor.get(node_id, property)` — получить значение узла в редакторе. Узлы в редакторе — это различные сущности, такие как скриптовые или коллекционные файлы, игровые объекты в коллекциях, json-файлы, загруженные как ресурсы и т.д. `node_id` — это userdata, переданная редактором скрипту. Вместо `node_id` можно также передать путь к ресурсу, например `"/main/game.script"`. `property` — строка. Поддерживаются следующие свойства:
  - `"path"` — путь к файлу из каталога проекта для *ресурсов* — сущностей, существующих как файлы или директории. Пример: `"/main/game.script"`
  - `"children"` — список путей к дочерним ресурсам для директорий. Для обхода ресурсов внутри файлов см. [Обход ресурсов проекта](#traversing-project-resources).
  - `"parent"` — родительский узел редактора для узла Outline, у которого есть родитель
  - `"text"` — текстовое содержимое ресурса, редактируемое как текст (например, скрипты или json). Пример: `"function init(self)\nend"`. Это не то же самое, что чтение через `io.open()`, так как можно редактировать файл без сохранения, и такие изменения доступны только при обращении к свойству `"text"`.
  - для атласов: `images` (список узлов изображений в атласе) и `animations` (список узлов анимаций)
  - для анимаций атласа: `images` (то же, что и `images` в атласе)
  - для тайлмапов: `layers` (список узлов слоёв в тайлмапе)
  - для слоёв тайлмапа: `tiles` (неограниченная двумерная сетка тайлов), см. `tilemap.tiles.*` для подробностей
  - для particlefx: `emitters` (список узлов-эмиттеров в редакторе) и `modifiers` (список узлов-модификаторов)
  - для эмиттеров particlefx: `modifiers` (список узлов-модификаторов)
  - для collision object: `shapes` (список узлов форм столкновений)
  - для GUI-файлов: списки узлов, включая `layers`, `fonts`, `materials`, `textures`, `particlefxs`, `nodes` и `layouts`
  - свойства, отображаемые в панели Properties при выделении объекта в Outline. Поддерживаются следующие типы:
    - `strings`
    - `booleans`
    - `numbers`
    - `vec2`/`vec3`/`vec4`
    - `resources`
    - `curves`

  Обратите внимание, что некоторые из этих свойств могут быть доступны только для чтения или недоступны в определённых контекстах, поэтому перед чтением используйте `editor.can_get`, а перед установкой — `editor.can_set`. Наведите курсор на имя свойства в панели Properties, чтобы увидеть подсказку с именем свойства для скриптов редактора. Чтобы задать свойству значение `nil`, передайте пустую строку `""`.
- `editor.properties(node_id)` — возвращает отсортированный, зависящий от контекста список имён свойств, которые можно прочитать из узла, например `pprint(editor.properties("/game.project"))`. Чтобы определить, можно ли также изменить, сбросить, дополнить или переупорядочить указанное свойство, используйте функции `editor.can_*`.
- `editor.can_get(node_id, property)` — проверить, можно ли безопасно получить это свойство с помощью `editor.get()`, не вызвав ошибку.
- `editor.can_set(node_id, property)` — проверить, приведёт ли попытка установки свойства с помощью `editor.tx.set()` к ошибке.
- `editor.resource_children(path)` — перечислить пути ресурсов непосредственно внутри папки или файла, включая ресурсы внутри glTF/GLB. См. [Обход ресурсов проекта](#traversing-project-resources).
- `editor.create_directory(resource_path)` — создать директорию (и все отсутствующие родительские директории), если она не существует.
- `editor.create_resources(resources)` — создать один или несколько ресурсов, либо из шаблонов, либо с пользовательским содержимым.
- `editor.delete_directory(resource_path)` — удалить директорию, если она существует, включая все вложенные директории и файлы.
- `editor.execute(cmd, [...args], [options])` — выполнить shell-команду, при необходимости получив её вывод.
- `editor.save()` — сохранить все несохранённые изменения на диск.
- `editor.transact(txs)` — изменить внутреннее состояние редактора с помощью одной или нескольких транзакций, созданных функциями `editor.tx.*`.
- `editor.pane(options)` — определить [панель](#panes), которую скрипт может добавить в редактор.
- `editor.ui.*` — различные функции, связанные с пользовательским интерфейсом. См. [UI manual](/manuals/editor-scripts-ui).
- `editor.prefs.*` — функции для работы с настройками редактора. См. раздел [preferences](#preferences).

Полную документацию по API редактора можно найти [здесь](/ref/editor/).

## Команды {#commands}

Если несколько скриптов редактора добавляют команды в одно меню, редактор упорядочивает их по путям к файлам скриптов.

Если модуль скрипта редактора определяет `get_commands()`, эта функция вызывается при перезагрузке расширений. Возвращённые команды могут появляться в меню и в контекстных меню Assets, Outline, Scene и Code в зависимости от поля `locations`. Например:
```lua
local M = {}

function M.get_commands()
  return {
    {
      label = "Remove Comments",
      locations = {"Edit", "Assets"},
      query = {
        selection = {type = "resource", cardinality = "one"}
      },
      active = function(opts)
        local path = editor.get(opts.selection, "path")
        return path:match("%.lua$") or path:match("%.script$")
      end,
      run = function(opts)
        local text = editor.get(opts.selection, "text")
        editor.transact({
          editor.tx.set(opts.selection, "text", strip_comments(text))
        })
      end
    },
    {
      label = "Minify JSON",
      locations = {"Assets"},
      query = {
        selection = {type = "resource", cardinality = "one"}
      },
      active = function(opts)
        local path = editor.get(opts.selection, "path")
        return path:match("%.json$")
      end,
      run = function(opts)
        local path = editor.get(opts.selection, "path")
        editor.execute("./scripts/minify-json.sh", path:sub(2))
      end
    }
  }
end

return M
```
Редактор ожидает, что `get_commands()` вернёт массив таблиц, каждая из которых описывает отдельную команду. Описание команды состоит из следующих полей:

- `label` (обязательный) — текст пункта меню, который будет отображён пользователю.
- `locations` (обязательный) — массив, определяющий, где должна быть доступна команда. Поддерживаются значения `"Edit"`, `"View"`, `"Project"`, `"Debug"` и `"Help"` для соответствующих меню; `"Bundle"` для подменю **Project → Bundle**; а также `"Assets"`, `"Outline"`, `"Scene"` и `"Code"` для соответствующих контекстных меню.
- `query` — способ для команды запросить у редактора необходимую информацию и определить, с какими данными она работает. Для каждого ключа в таблице `query` будет соответствующий ключ в таблице `opts`, который обратные вызовы `active` и `run` получают в качестве аргумента. Поддерживаемые ключи:
  - `selection` — команда работает, когда есть выбранные элементы, и действует на них.
    - `type` — тип интересующих команду узлов. Поддерживаемые значения:
      - `"resource"` — в Assets и Outline: выбранный ресурс с файлом; в меню — открытый файл;
      - `"outline"` — элемент в панели Outline; в меню — открытый файл;
      - `"scene"` — элемент, который может быть отрисован в Scene;
    - `cardinality` — количество выбранных элементов. Значение `"one"` означает, что в `opts.selection` передаётся один id узла. Значение `"many"` — массив из одного или нескольких id узлов.
  - `active_view` — команда доступна, когда активное представление редактора соответствует запрошенному типу. Активное представление передаётся в обработчик команды как `opts.active_view`.
    - `type` — тип активного представления, с которым работает команда: `"code"`, `"scene"`, `"html"` или `"form"`.
    - Активное представление поддерживает свойства `"type"`, `"resource"` и `"dirty"`. Используйте `editor.get(view, "resource")`, чтобы получить ресурс, открытый в представлении, и `editor.get(view, "dirty")`, чтобы проверить наличие несохранённых изменений.
  - `argument` — аргумент команды. В настоящее время используется только в командах, расположенных в `"Bundle"`. Значение `true` означает, что пользователь явно выбрал команду упаковки, а `false` — что она вызвана повторно.
- `id` — строковый идентификатор команды, например, используется для запоминания последней использованной команды упаковки в `prefs`.
- `active` — callback для проверки доступности команды; должен возвращать логическое значение. Если `locations` включает `"Assets"`, `"Scene"` или `"Outline"`, `active` вызывается при показе контекстного меню. Если locations включает `"Edit"` или `"View"`, `active` вызывается при каждом взаимодействии пользователя, например нажатии клавиши или клике мыши, поэтому должен выполняться достаточно быстро.
- `run` — функция, вызываемая при выборе команды пользователем.

### Обход ресурсов проекта {#traversing-project-resources}

`editor.resource_children(path)` возвращает массив путей ресурсов непосредственно внутри папки или файла. Как входной путь, так и возвращаемые пути начинаются с `/` и отсчитываются от корня проекта. Используйте `/`, чтобы начать с корня проекта. Файл *.gltf* или *.glb* может предоставлять сетки, материалы и встроенные изображения как дочерние ресурсы, так же как в панели *Assets*.

Если скрипт обходит директории через `editor.get(path, "children")`, перейдите на `editor.resource_children(path)` и посещайте каждый возвращённый путь. Файлы тоже могут содержать ресурсы, поэтому ограничение рекурсии путями, для которых `editor.resource_attributes(path).is_directory` равно `true`, пропустит их содержимое.

Функция возвращает пустую таблицу (`{}`) для папки или файла без дочерних ресурсов. Несуществующий путь вызывает ошибку; если путь может отсутствовать, проверяйте `editor.resource_attributes(path).exists` перед запросом дочерних ресурсов. Дочерние ресурсы следуют иерархии *Assets*. Игровые объекты внутри коллекции доступны через `editor.get(collection_path, "children")`.

Например, сохраните это как `list_resources.editor_script` и выберите **Project → Reload Editor Scripts**. Щёлкните правой кнопкой по папке либо файлу *.gltf* или *.glb* в *Assets*, затем выберите **List Resource Contents**, чтобы вывести его дерево ресурсов в консоль:

```lua
local M = {}

local function walk(path)
  print(path)
  for _, child in ipairs(editor.resource_children(path)) do
    walk(child)
  end
end

function M.get_commands()
  return {
    {
      label = "List Resource Contents",
      locations = {"Assets"},
      query = {selection = {type = "resource", cardinality = "one"}},
      run = function(opts)
        walk(editor.get(opts.selection, "path"))
      end
    }
  }
end

return M
```

### Использование команд для изменения состояния редактора в памяти

Внутри обработчика `run` вы можете запрашивать и изменять состояние редактора в памяти. Запросы выполняются с помощью функции `editor.get()`, с помощью которой можно получить текущее состояние файлов и выделений (если используется `query = {selection = ...}`). Вы можете получить свойство `"text"` у ресурсов, редактируемых как текст, а также некоторые свойства, отображаемые в панели Properties — наведите курсор на имя свойства, чтобы увидеть подсказку с информацией о том, как это свойство называется в скриптах редактора. Изменение состояния редактора выполняется с помощью `editor.transact()`, где вы объединяете одну или несколько модификаций в один шаг, который можно отменить. Например, если вы хотите сбросить трансформацию игрового объекта, можно написать такую команду:
```lua
{
  label = "Reset transform",
  locations = {"Outline"},
  query = {selection = {type = "outline", cardinality = "one"}},
  active = function(opts)
    local node = opts.selection
    return editor.can_set(node, "position")
       and editor.can_set(node, "rotation")
       and editor.can_set(node, "scale")
  end,
  run = function(opts)
    local node = opts.selection
    editor.transact({
      editor.tx.set(node, "position", {0, 0, 0}),
      editor.tx.set(node, "rotation", {0, 0, 0}),
      editor.tx.set(node, "scale", {1, 1, 1})
    })
  end
}
```

### Использование команд с активным представлением редактора

Команды в пунктах меню, например `"View"`, могут запрашивать текущее активное представление редактора. Это полезно, когда команда должна работать с файлом или сценой, которые пользователь сейчас просматривает:

```lua
editor.command({
  label = "Print Active View",
  locations = {"View"},
  query = {active_view = {type = "code"}},
  run = function(opts)
    local view = opts.active_view
    local resource = editor.get(view, "resource")
    print(editor.get(view, "type"))
    print(editor.get(resource, "path"))
    print(editor.get(view, "dirty"))
  end
})
```

#### Редактирование атласов

Помимо чтения и записи свойств атласа, вы можете читать и изменять изображения и анимации в атласе. Атлас определяет свойства-списки узлов `images` и `animations`, а анимации определяют собственное свойство-список узлов `images`. Вы можете использовать шаги транзакций `editor.tx.add`, `editor.tx.remove` и `editor.tx.clear` с этими свойствами.

Например, чтобы добавить изображение в атлас, выполните следующий код в обработчике `run` команды:
```lua
editor.transact({
    editor.tx.add("/main.atlas", "images", {image="/assets/hero.png"})
})
```
Чтобы найти множество всех изображений в атласе, выполните следующий код:
```lua
local all_images = {} ---@type table<string, true>
-- сначала собрать все отдельные изображения
local image_nodes = editor.get("/main.atlas", "images")
for i = 1, #image_nodes do
    all_images[editor.get(image_nodes[i], "image")] = true
end
-- затем собрать все изображения, используемые в анимациях
local animation_nodes = editor.get("/main.atlas", "animations")
for i = 1, #animation_nodes do
    local animation_image_nodes = editor.get(animation_nodes[i], "images")
    for j = 1, #animation_image_nodes do
        all_images[editor.get(animation_image_nodes[j], "image")] = true
    end
end
pprint(all_images)
-- {
--     ["/assets/hero.png"] = true,
--     ["/assets/enemy.png"] = true,
-- }}
```
Чтобы заменить все анимации в атласе, используйте следующий код:
```lua
editor.transact({
    editor.tx.clear("/main.atlas", "animations"),
    editor.tx.add("/main.atlas", "animations", {
        id = "hero_run",
        images = {
            {image = "/assets/hero_run_1.png"},
            {image = "/assets/hero_run_2.png"},
            {image = "/assets/hero_run_3.png"},
            {image = "/assets/hero_run_4.png"}
        }
    })
})
```

#### Редактирование tilesource {#editing-tilesources}

Помимо свойств, отображаемых в Outline, tilesource определяет следующие дополнительные свойства:
- `animations` — список узлов анимаций tilesource
- `collision_groups` — список узлов групп столкновений tilesource
- `tile_collision_groups` — таблица назначений групп столкновений для конкретных тайлов в tilesource

Например, вот как можно настроить tilesource:
```lua
local tilesource = "/game/world.tilesource"
editor.transact({
    editor.tx.add(tilesource, "animations", {id = "idle", frames = {1}, playback = "playback-loop-forward"}),
    editor.tx.add(tilesource, "animations", {id = "walk", frames = {2, 3, 4, 5, 6}, fps = 10}),
    editor.tx.add(tilesource, "collision_groups", {id = "player"}),
    editor.tx.add(tilesource, "collision_groups", {id = "obstacle"}),
    editor.tx.set(tilesource, "tile_collision_groups", {
        [1] = "player",
        [7] = "obstacle",
        [8] = "obstacle"
    })
})
```

Ноды анимации предоставляют свойство `frames`, содержащее массив Lua с номерами тайлов в порядке анимации, начиная с единицы. В отличие от текстового поля *Frames* в редакторе, скрипты редактора принимают массив целых чисел, а не строку вида `"2-6"`. Разворачивайте диапазоны в отдельные номера тайлов массива. Тайлы могут следовать в любом порядке и повторяться.

Чтобы прочитать и изменить анимацию `walk` из примера выше:

```lua
local animations = editor.get("/game/world.tilesource", "animations")
for _, animation in ipairs(animations) do
    if editor.get(animation, "id") == "walk" then
        local frames = editor.get(animation, "frames")
        table.insert(frames, 2)
        editor.transact({editor.tx.set(animation, "frames", frames)})
        -- Теперь анимация использует {2, 3, 4, 5, 6, 2}.
        break
    end
end
```

Изменение возвращённого массива не обновляет анимацию, пока вы не передадите его в `editor.tx.set()` и не примените транзакцию. Нумерация тайлов и параметры воспроизведения описаны в [руководстве по тайловым источникам](/manuals/tilesource/#tile-source-flip-book-animations).

#### Редактирование tilemap

Tilemap определяет свойство `layers` — список узлов слоёв tilemap. Каждый слой также имеет свойство `tiles`, представляющее собой неограниченную двумерную сетку тайлов на этом слое. Это отличается от движка: тайлы не имеют жёстких границ и могут быть размещены в любых координатах, включая отрицательные. Для редактирования тайлов API скриптов редактора предоставляет модуль `tilemap.tiles` со следующими функциями:
- `tilemap.tiles.new()` — создаёт новую структуру данных для неограниченной двумерной сетки тайлов (в редакторе, в отличие от движка, tilemap не имеет границ, и координаты могут быть отрицательными);
- `tilemap.tiles.get_tile(tiles, x, y)` — возвращает индекс тайла в заданной координате;
- `tilemap.tiles.get_info(tiles, x, y)` — возвращает полную информацию о тайле по координатам (структура данных совпадает с `tilemap.get_tile_info` из движка);
- `tilemap.tiles.iterator(tiles)` — создаёт итератор по всем тайлам в tilemap;
- `tilemap.tiles.clear(tiles)` — удаляет все тайлы из tilemap;
- `tilemap.tiles.set(tiles, x, y, tile_or_info)` — задаёт тайл в определённой координате;
- `tilemap.tiles.remove(tiles, x, y)` — удаляет тайл из определённой координаты.

Пример: как напечатать содержимое всей tilemap:
```lua
local layers = editor.get("/level.tilemap", "layers")
for i = 1, #layers do
    local layer = layers[i]
    local id = editor.get(layer, "id")
    local tiles = editor.get(layer, "tiles")
    print("layer " .. id .. ": {")
    for x, y, tile in tilemap.tiles.iterator(tiles) do
        print("  [" .. x .. ", " .. y .. "] = " .. tile)
    end
    print("}")
end
```

Вот пример, который показывает, как добавить слой с тайлами в tilemap:
```lua
local tiles = tilemap.tiles.new()
tilemap.tiles.set(tiles, 1, 1, 2)
editor.transact({
    editor.tx.add("/level.tilemap", "layers", {
        id = "new_layer",
        tiles = tiles
    })
})
```

#### Редактирование particlefx

Вы можете редактировать particlefx через свойства `modifiers` и `emitters`. Например, вот как добавить круговой эмиттер с модификатором ускорения:
```lua
editor.transact({
    editor.tx.add("/fire.particlefx", "emitters", {
        type = "emitter-type-circle",
        modifiers = {
          {type = "modifier-type-acceleration"}
        }
    })
})
```

Многие свойства particlefx представляют собой кривые или curve spread (то есть кривую плюс значение случайного разброса). Кривые задаются таблицей с непустым списком `points`, где каждая точка является таблицей со следующими свойствами:
- `x` — x-координата точки; должна начинаться с 0 и заканчиваться 1;
- `y` — значение точки;
- `tx` (от 0 до 1) и `ty` (от -1 до 1) — тангенсы точки. Например, для угла 80 градусов `tx` должен быть `math.cos(math.rad(80))`, а `ty` — `math.sin(math.rad(80))`.

У curve spread также есть числовое свойство `spread`.

Например, установка кривой альфа-канала времени жизни частиц для уже существующего эмиттера может выглядеть так:
```lua
local emitter = editor.get("/fire.particlefx", "emitters")[1]
editor.transact({
    editor.tx.set(emitter, "particle_key_alpha", { points = {
        {x = 0,   y = 0, tx = 0.1, ty = 1}, -- начать с 0, быстро увеличиваться
        {x = 0.2, y = 1, tx = 1,   ty = 0}, -- достичь 1 на 20% времени жизни
        {x = 1,   y = 0, tx = 1,   ty = 0}  -- медленно опуститься до 0
    }})
})
```

Разумеется, при создании эмиттера можно сразу задать ключ `particle_key_alpha` в таблице. Кроме того, вместо кривой можно использовать одно число, представляющее "статическую" кривую.

#### Редактирование collision object

Помимо стандартных свойств из Outline, collision object определяет свойство-список узлов `shapes`. Добавление новых форм столкновений выглядит так:
```lua
editor.transact({
    editor.tx.add("/hero.collisionobject", "shapes", {
        type = "shape-type-box" -- или "shape-type-sphere", "shape-type-capsule"
    })
})
```

Свойство `type` обязательно при создании формы и не может быть изменено после добавления. Поддерживаются 3 типа форм:
- `shape-type-box` — прямоугольная форма со свойством `dimensions`;
- `shape-type-sphere` — сферическая форма со свойством `diameter`;
- `shape-type-capsule` — капсула со свойствами `diameter` и `height`.

#### Редактирование GUI-файлов

Помимо свойств из Outline, GUI-файлы определяют несколько свойств со списками узлов:
- `layers` — список узлов слоёв редактора (с поддержкой переупорядочивания);
- `fonts` — список узлов шрифтов;
- `materials` — список узлов материалов;
- `textures` — список узлов текстур;
- `particlefxs` — список узлов Particle FX;
- `nodes` — список узлов GUI;
- `layouts` — список узлов layout GUI.

Редактировать слои GUI можно через свойство `layers`, например:
```lua
editor.transact({
    editor.tx.add("/main.gui", "layers", {name = "foreground"}),
    editor.tx.add("/main.gui", "layers", {name = "background"})
})
```

Также можно менять порядок слоёв:
```lua
local fg, bg = table.unpack(editor.get("/main.gui", "layers"))
editor.transact({
    editor.tx.reorder("/main.gui", "layers", {bg, fg})
})
```

Аналогично шрифты, материалы, текстуры и particlefx редактируются через свойства `fonts`, `materials`, `textures` и `particlefxs`:
```lua
editor.transact({
    editor.tx.add("/main.gui", "fonts", {font = "/main.font"}),
    editor.tx.add("/main.gui", "materials", {name = "shine", material = "/shine.material"}),
    editor.tx.add("/main.gui", "particlefxs", {particlefx = "/confetti.particlefx"}),
    editor.tx.add("/main.gui", "textures", {texture = "/ui.atlas"})
})
```

Эти свойства не поддерживают переупорядочивание.

Наконец, вы можете редактировать GUI-узлы через список `nodes`, например:
```lua
editor.transact({
    editor.tx.add("/main.gui", "nodes", {
        type = "gui-node-type-box",
        position = {20, 20, 20}
    }),
    editor.tx.add("/main.gui", "nodes", {
        type = "gui-node-type-template",
        template = "/button.gui"
    }),
})
```

Встроенные типы узлов:
- `gui-node-type-box`
- `gui-node-type-particlefx`
- `gui-node-type-pie`
- `gui-node-type-template`
- `gui-node-type-text`

Если вы используете расширение Spine, доступен также тип `gui-node-type-spine`.

Если GUI-файл определяет layouts, вы можете получать и задавать значения из конкретных layout через синтаксис `layout:property`, например:
```lua
local node = editor.get("/main.gui", "nodes")[1]

-- GET:
local position = editor.get(node, "position")
pprint(position) -- {20, 20, 20}
local landscape_position = editor.get(node, "Landscape:position")
pprint(landscape_position) -- {20, 20, 20}

-- SET:
editor.transact({
    editor.tx.set(node, "Landscape:position", {30, 30, 30})
})
pprint(editor.get(node, "Landscape:position")) -- {30, 30, 30}
```

Значения свойств layout, которые были переопределены, можно сбросить к значениям по умолчанию через `editor.tx.reset`:
```lua
print(editor.can_reset(node, "Landscape:position")) -- true
editor.transact({
    editor.tx.reset(node, "Landscape:position")
})
```

Деревья узлов шаблонов можно читать, но нельзя редактировать: разрешено только задавать свойства узлов внутри дерева шаблона:
```lua
local template = editor.get("/main.gui", "nodes")[2]
print(editor.can_add(template, "nodes")) -- false
local node_in_template = editor.get(template, "nodes")[1]
editor.transact({
    editor.tx.set(node_in_template, "text", "Button text")
})
print(editor.can_reset(node_in_template, "text")) -- true (переопределяет значение в шаблоне)
```

#### Редактирование game object

Скрипты редактора позволяют редактировать компоненты в файле game object. Компоненты бывают двух типов: referenced и embedded. Referenced-компоненты используют тип `component-reference` и выступают как ссылки на другие ресурсы, позволяя переопределять только go-свойства, определённые в скриптах. Embedded-компоненты используют типы вроде `sprite`, `label` и т.д. и позволяют редактировать все свойства, определённые в типе компонента, а также добавлять вложенные подкомпоненты, такие как формы collision object. Например, так можно настроить game object:
```lua
editor.transact({
    editor.tx.add("/npc.go", "components", {
        type = "sprite",
        id = "view"
    }),
    editor.tx.add("/npc.go", "components", {
        type = "collisionobject",
        id = "collision",
        shapes = {
            {
                type = "shape-type-box",
                dimensions = {32, 32, 32}
            }
        }
    }),
    editor.tx.add("/npc.go", "components", {
        type = "component-reference",
        path = "/npc.script",
        id = "controller",
        __hp = 100 -- задать свойство игрового объекта, определённое в скрипте
    })
})
```

#### Редактирование коллекций

Скрипты редактора позволяют редактировать и коллекции. Можно добавлять game object (embedded или referenced) и коллекции (referenced). Например:
```lua
local coll = "/char.collection"
editor.transact({
    editor.tx.add(coll, "children", {
        -- встроенный игровой объект
        type = "go",
        id = "root",
        children = {
            {
                -- игровой объект по ссылке
                type = "go-reference",
                path = "/char-view.go",
                id = "view"
            },
            {
                -- коллекция по ссылке
                type = "collection-reference",
                path = "/body-attachments.collection",
                id = "attachments"
            }
        },
        -- у встроенных игровых объектов тоже могут быть компоненты
        components = {
            {
                type = "collisionobject",
                id = "collision",
                shapes = {
                    {type = "shape-type-box", dimensions = {2.5, 2.5, 2.5}}
                }
            },
            {
                type = "component-reference",
                id = "controller",
                path = "/char.script",
                __hp = 100 -- задать свойство игрового объекта, определённое в скрипте
            }
        }
    })
})
```

Как и в редакторе, referenced-коллекции можно добавлять только в корень редактируемой коллекции, а game object можно добавлять только в embedded- или referenced-game object, но не внутрь referenced-коллекций или game object внутри таких referenced-коллекций.

### Использование shell-команд

Внутри обработчика `run` вы можете записывать данные в файлы (используя модуль `io`) и выполнять shell-команды (с помощью функции `editor.execute()`). При выполнении shell-команды можно захватить её вывод как строку и использовать далее в коде. Например, если вы хотите создать команду для форматирования JSON, которая вызывает глобально установленный [`jq`](https://jqlang.github.io/jq/), можно написать следующую команду:
```lua
{
  label = "Format JSON",
  locations = {"Assets"},
  query = {selection = {type = "resource", cardinality = "one"}},
  action = function(opts)
    local path = editor.get(opts.selection, "path")
    return path:match(".json$") ~= nil
  end,
  run = function(opts)
    local text = editor.get(opts.selection, "text")
    local new_text = editor.execute("jq", "-n", "--argjson", "data", text, "$data", {
      reload_resources = false, -- не перезагружать ресурсы, поскольку jq не обращается к диску
      out = "capture" -- вернуть текстовый вывод вместо отсутствующего результата
    })
    editor.transact({ editor.tx.set(opts.selection, "text", new_text) })
  end
}
```
Поскольку эта команда вызывает shell-программу в режиме только для чтения (и уведомляет редактор об этом с помощью `reload_resources = false`), вы получаете преимущество: действие можно отменить.

::: sidenote
Если вы хотите распространять свой скрипт редактора как библиотеку, возможно, стоит включить бинарную программу для платформ редактора в состав зависимости. Подробнее см. в разделе [Скрипты редактора в библиотеках](#editor-scripts-in-libraries).
:::

## Панели {#panes}

::: sidenote
Панели, добавляемые скриптами редактора, доступны начиная с Defold 1.14.3.
:::

Чтобы добавить вкладки рядом со встроенными панелями редактора, определите функцию `get_panes()` в модуле скрипта редактора. Редактор вызывает эту функцию при загрузке или перезагрузке скриптов редактора. Функция должна возвращать массив описаний панелей, созданных с помощью `editor.pane()`.

Сохраните пример как `selected_asset.editor_script`, выполните **Project → Reload Editor Scripts** и выберите один файл в панели **Assets**. В нижней левой группе панелей появится вкладка **Selected Asset** с путём к выбранному файлу внутри проекта.

```lua
local M = {}

function M.get_panes()
  return {
    editor.pane({
      id = "example.selected-asset",
      title = "Selected Asset",
      location = "left-bottom",
      query = {
        selection = {type = "resource", cardinality = "one"}
      },
      render = function(opts)
        local path = editor.get(opts.selection, "path")
        return editor.ui.vertical({
          padding = editor.ui.PADDING.SMALL,
          children = {editor.ui.label({text = path})}
        })
      end
    })
  }
end

return M
```

- `id` (обязательный) — постоянный строковый идентификатор, уникальный среди встроенных панелей и панелей всех скриптов редактора. Используйте префикс своего проекта или библиотеки. Редактор сообщает в консоли о конфликтах идентификаторов и загружает остальные панели.
- `title` (обязательный) — заголовок вкладки в виде строки или сообщения редактора, которое можно перевести.
- `location` (обязательный) — одно из значений `"left-top"`, `"left-bottom"`, `"right-top"`, `"right-bottom"` или `"bottom"`.
- `query` (необязательный) — использует условия `selection` и `active_view`, описанные в разделе [Команды](#commands). Значения, соответствующие условиям, передаются в `render` как `opts.selection` и `opts.active_view`. Выбранный ресурс может быть представлен идентификатором узла или путём в проекте. Панели слева используют контекст всего проекта, в том числе выбранные элементы в Assets. Панели справа и внизу сначала проверяют контекст рабочей области, а затем контекст всего проекта. Вкладка исчезает, когда текущий контекст перестаёт соответствовать запросу. Если запрос не задан, `render` получает пустую таблицу.
- `render` (обязательный) — возвращает [UI-компонент редактора](/manuals/editor-scripts-ui#components) или `nil`, чтобы скрыть вкладку и удалить её содержимое и состояние UI. Функция должна выполняться быстро, поскольку она работает в [немедленном режиме](#execution-modes). Чтобы использовать хуки, например `editor.ui.use_state()`, верните компонент, созданный с помощью `editor.ui.component()`. Если этот компонент вернёт `nil`, вкладка исчезнет. Компонент сохраняет состояние хуков, пока остаётся смонтированным.

Пользователи могут показывать и скрывать отдельные вкладки через **View → Panes**.

## Хуки жизненного цикла {#lifecycle-hooks}

Существует специально обработанный файл скрипта редактора: `hooks.editor_script`, расположенный в корне вашего проекта, в том же каталоге, что и *game.project*. Этот и только этот скрипт редактора будет получать события жизненного цикла от редактора. Пример такого файла:
```lua
local M = {}

function M.on_build_started(opts)
  local file = io.open("assets/build.json", "w")
  file:write('{"build_time": "' .. os.date() .. '"}')
  file:close()
end

return M
```
Мы решили ограничить хуки жизненного цикла одним файлом скрипта редактора, потому что порядок, в котором выполняются хуки сборки, важнее, чем простота добавления очередного шага. Команды независимы друг от друга, поэтому порядок их отображения в меню не играет большой роли — в конечном итоге пользователь сам выбирает нужную команду. А вот с хуками порядок критичен: например, вы, вероятно, захотите создать контрольную сумму контента после того, как он был сжат... Наличие одного файла, который явно вызывает каждый шаг сборки в нужном порядке, позволяет решить эту проблему.

Существующие хуки жизненного цикла, которые может определять `/hooks.editor_script`:
- `on_build_started(opts)` — вызывается, когда игра собирается для запуска локально или на удалённой платформе через Project Build или Debug Start. Изменения, произведённые в этом хуке, попадут в собранную игру. Ошибка, выброшенная из этого хука, прервёт сборку. `opts` — таблица со следующими ключами:
  - `platform` — строка в формате `%arch%-%os%`, описывающая платформу сборки. Обычно совпадает со значением `editor.platform`.
- `on_build_finished(opts)` — вызывается после завершения сборки, независимо от её успешности. `opts` содержит:
  - `platform` — как в `on_build_started`
  - `success` — флаг, указывающий на успех сборки: `true` или `false`
- `on_bundle_started(opts)` — вызывается при создании билда или HTML5-версии игры. Аналогично `on_build_started`, изменения из этого хука попадут в билд, а ошибки его прервут. `opts` содержит:
  - `output_directory` — путь к каталогу с результатами сборки. Команда **Project ▸ Build HTML5** использует отдельное дерево артефактов, например `"/path/to/project/build/default_html5/__htmlLaunchDir"`, не совпадающее с обычным каталогом результатов Build в `build/default`.
  - `platform` — платформа, для которой создаётся сборка. Список возможных значений см. в [руководстве по Bob](/manuals/bob).
  - `variant` — тип сборки: `"debug"`, `"release"` или `"headless"`
- `on_bundle_finished(opts)` — вызывается по завершении сборки, вне зависимости от результата. `opts` содержит те же поля, что и `on_bundle_started`, плюс ключ `success`.
- `on_target_launched(opts)` — вызывается, когда пользователь запускает игру, и она успешно стартует. `opts` содержит ключ `url`, указывающий на адрес запущенного движка, например `"http://127.0.0.1:35405"`
- `on_target_terminated(opts)` — вызывается, когда запущенная игра закрывается. Использует те же `opts`, что и `on_target_launched`

Обратите внимание: хуки жизненного цикла работают только в редакторе и не выполняются при сборке через Bob из командной строки.

## Языковые серверы

Редактор поддерживает подмножество [Language Server Protocol](https://microsoft.github.io/language-server-protocol/): диагностику (предупреждения линтера), автодополнение, информацию при наведении, символы документа на вкладке *Symbols*, переход к определению, поиск ссылок, переименование символов и форматирование документа или диапазона. Наведите курсор на символ, чтобы увидеть информацию от языкового сервера. Установив курсор на символ, нажмите <kbd>F2</kbd>, чтобы переименовать его, <kbd>F12</kbd>, чтобы перейти к определению, или <kbd>Shift+F12</kbd>, чтобы найти ссылки. Эти действия также доступны в меню <kbd>Edit</kbd>. О команде форматирования и настройке форматирования при сохранении см. в разделе [Форматирование кода](/manuals/writing-code/#formatting-code).

Встроенный языковой сервер Lua содержит аннотации типов Defold для API среды выполнения и скриптов редактора. В файлах `.editor_script` автодополнение и диагностика распознают функции `editor.*`, а также типы их аргументов и возвращаемых значений. См. раздел [Автодополнение кода](/manuals/writing-code/#code-completion).

Чтобы зарегистрировать дополнительный языковой сервер, определите функцию `get_language_servers` в вашем скрипте редактора следующим образом:

```lua
function M.get_language_servers()
  local command = 'build/plugins/my-ext/plugins/bin/' .. editor.platform .. '/lua-lsp'
  if editor.platform == 'x86_64-win32' then
    command = command .. '.exe'
  end
  return {
    {
      languages = {'lua'},
      watched_files = {
        { pattern = '**/.luacheckrc' }
      },
      command = {command, '--stdio'}
    }
  }
end
```
Редактор запустит языковой сервер, используя указанный `command`, через стандартный ввод и вывод процесса сервера для взаимодействия.

Таблица определения языкового сервера может содержать следующие поля:
- `languages` (обязательно) — список языков, поддерживаемых сервером, как указано [здесь](https://code.visualstudio.com/docs/languages/identifiers#_known-language-identifiers) (также поддерживаются расширения файлов);
- `command` (обязательно) — массив, содержащий команду и её аргументы;
- `watched_files` — массив таблиц с ключом `pattern` (глоб-шаблон), которые вызовут уведомление сервера о [изменении отслеживаемых файлов](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#workspace_didChangeWatchedFiles).

## HTTP-сервер {#http-server}

Каждый запущенный экземпляр редактора включает в себя HTTP-сервер. Этот сервер можно расширить с помощью скриптов редактора. Чтобы расширить HTTP-сервер редактора, необходимо добавить функцию `get_http_server_routes` в ваш скрипт редактора — она должна возвращать дополнительные маршруты:
```lua
print("My route: " .. http.server.url .. "/my-extension")

function M.get_http_server_routes()
  return {
    http.server.route("/my-extension", "GET", function(request)
      return http.server.response(200, "Hello world!")
    end)
  }
end
```
После перезагрузки скриптов редактора вы увидите следующий вывод в консоли: `My route: http://0.0.0.0:12345/my-extension`. Если вы откроете эту ссылку в браузере, вы увидите сообщение `"Hello world!"`.

Аргумент `request` на входе — это простая таблица Lua с информацией о запросе. Она содержит следующие ключи: `path` (URL-путь, начинающийся с `/`), `method` (HTTP-метод запроса, например `"GET"`), `headers` (таблица с именами заголовков в нижнем регистре), и, опционально, `query` (строка запроса) и `body` (если маршрут указывает, как интерпретировать тело запроса). Например, если вы хотите создать маршрут, который принимает тело в формате JSON, определите его с параметром-конвертером `"json"`:
```lua
http.server.route("/my-extension/echo-request", "POST", "json", function(request)
  return http.server.json_response(request)
end)
```
Вы можете протестировать этот эндпоинт в командной строке с помощью `curl` и `jq`:
```sh
curl 'http://0.0.0.0:12345/my-extension/echo-request?q=1' -X POST --data '{"input": "json"}' | jq
{
  "path": "/my-extension/echo-request",
  "method": "POST",
  "query": "q=1",
  "headers": {
    "host": "0.0.0.0:12345",
    "content-type": "application/x-www-form-urlencoded",
    "accept": "*/*",
    "user-agent": "curl/8.7.1",
    "content-length": "17"
  },
  "body": {
    "input": "json"
  }
}
```
Путь маршрута поддерживает шаблоны, которые могут быть извлечены из пути запроса и переданы в функцию-обработчик как часть запроса, например:
```lua
http.server.route("/my-extension/setting/{category}.{key}", function(request)
  return http.server.response(200, tostring(editor.get("/game.project", request.category .. "." .. request.key)))
end)
```
Теперь, если вы откроете, например, `http://0.0.0.0:12345/my-extension/setting/project.title`, вы увидите название вашей игры, взятое из файла `/game.project`.

Помимо шаблона с одним сегментом пути, вы также можете сопоставить оставшуюся часть URL-пути, используя синтаксис `{*name}`. Например, вот простой эндпоинт файлового сервера, который обслуживает файлы из корня проекта:
```lua
http.server.route("/my-extension/files/{*file}", function(request)
  local attrs = editor.external_file_attributes(request.file)
  if attrs.is_file then
    return http.server.external_file_response(request.file)
  else
    return 404
  end
end)
```
Теперь, если открыть, например, `http://0.0.0.0:12345/my-extension/files/main/main.collection` в браузере, отобразится содержимое файла `main/main.collection`.

## Скрипты редактора в библиотеках {#editor-scripts-in-libraries}

Вы можете публиковать библиотеки с командами для использования другими пользователями, и редактор автоматически их подхватит. Хуки, с другой стороны, не могут быть подхвачены автоматически, так как они должны быть определены в файле, расположенном в корневой папке проекта, в то время как библиотеки предоставляют только подкаталоги. Это сделано для того, чтобы предоставить больше контроля над процессом сборки: вы всё ещё можете создавать хуки жизненного цикла как обычные функции в `.lua`-файлах, чтобы пользователи вашей библиотеки могли подключать их в своём `/hooks.editor_script`.

Также обратите внимание, что хотя зависимости отображаются в окне Assets, они не существуют как обычные файлы (это записи внутри zip-архива). Однако можно заставить редактор извлекать определённые файлы из зависимостей в папку `build/plugins/`. Чтобы это сделать, необходимо создать файл `ext.manifest` в вашей библиотеке и затем создать папку `plugins/bin/${platform}` в той же директории, где находится `ext.manifest`. Файлы в этой папке будут автоматически извлечены в `/build/plugins/${extension-path}/plugins/bin/${platform}`, чтобы ваши скрипты редактора могли ссылаться на них.

## Предпочтения {#preferences}

Скрипты редактора могут определять и использовать предпочтения — постоянные, не зафиксированные в системе управления версиями данные, хранящиеся на компьютере пользователя. Эти предпочтения обладают тремя основными характеристиками:
- типизированные: каждое предпочтение имеет определение схемы, которое включает тип данных и дополнительные метаданные, такие как значение по умолчанию;
- с областью действия: предпочтения могут иметь область действия на уровне проекта или на уровне пользователя;
- вложенные: каждый ключ предпочтения представляет собой строку с точечной нотацией, где первый сегмент определяет скрипт редактора, а остальные — группы и отдельные предпочтения внутри него.

Все предпочтения должны быть зарегистрированы путём определения их схемы:
```lua
function M.get_prefs_schema()
  return {
    ["my_json_formatter.jq_path"] = editor.prefs.schema.string(),
    ["my_json_formatter.indent.size"] = editor.prefs.schema.integer({default = 2, scope = editor.prefs.SCOPE.PROJECT}),
    ["my_json_formatter.indent.type"] = editor.prefs.schema.enum({values = {"spaces", "tabs"}, scope = editor.prefs.SCOPE.PROJECT}),
  }
end
```
После перезагрузки такого скрипта редактора редактор зарегистрирует эту схему. Затем скрипт может получать и задавать предпочтения, например:
```lua
-- Получить конкретную настройку
editor.prefs.get("my_json_formatter.indent.type")
-- Возвращает: "spaces"

-- Получить целую группу настроек
editor.prefs.get("my_json_formatter")
-- Возвращает:
-- {
--   jq_path = "",
--   indent = {
--     size = 2,
--     type = "spaces"
--   }
-- }

-- Задать сразу несколько вложенных настроек
editor.prefs.set("my_json_formatter.indent", {
    type = "tabs",
    size = 1
})
```

## Режимы выполнения {#execution-modes}

Среда выполнения скриптов редактора использует 2 режима выполнения, которые в основном прозрачны для скриптов: **немедленный (immediate)** и **долгосрочный (long-running)**.

**Немедленный** режим используется, когда редактору необходимо получить ответ от скрипта как можно быстрее. Например, обратные вызовы `active` у команд меню выполняются в немедленном режиме, поскольку эти проверки выполняются в UI-потоке редактора в ответ на действия пользователя и должны обновить интерфейс в пределах одного кадра.

**Долгосрочный** режим используется, когда редактору не требуется мгновенный ответ от скрипта. Например, обратные вызовы `run` у команд меню выполняются в **долгосрочном** режиме, позволяя скрипту выполнять работу дольше.

Некоторые функции, используемые в скриптах редактора, могут выполняться достаточно долго. Например, `editor.execute("git", "status", {reload_resources=false, out="capture"})` может занять до секунды на достаточно крупных проектах. Чтобы сохранить отзывчивость редактора и производительность, функции, которые могут выполняться долго, запрещены в контекстах, где от скрипта ожидается немедленный ответ. Попытка использовать такую функцию в немедленном контексте приведёт к ошибке: `Cannot use long-running editor function in immediate context`. Чтобы избежать этой ошибки, избегайте вызова таких функций в немедленных контекстах.

Следующие функции считаются долгосрочными и не могут использоваться в немедленном режиме:
- `editor.create_directory()`, `editor.create_resources()`, `editor.delete_directory()`, `editor.save()`, `os.remove()` и `file:write()`: эти функции изменяют файлы на диске, вызывая необходимость синхронизации состояния ресурсов в памяти с данными на диске, что может занять несколько секунд в больших проектах.
- `editor.execute()`: выполнение команд оболочки может занимать непредсказуемое количество времени.
- `editor.transact()`: крупные транзакции с широко используемыми узлами могут занимать сотни миллисекунд, что слишком долго для обновления UI.

Следующие контексты выполнения кода используют немедленный режим:
- Обратные вызовы `active` у команд меню: редактору нужен ответ от скрипта в пределах одного UI-кадра.
- Функции панелей `get_panes()` и `render`: редактору нужно сразу получить описания панелей или содержимое UI.
- Верхний уровень скриптов редактора: предполагается, что перезагрузка скриптов не должна иметь побочных эффектов.

## Действия

::: sidenote
Ранее редактор взаимодействовал с Lua VM в блокирующем режиме, поэтому была строгая необходимость в том, чтобы скрипты редактора не блокировали выполнение, поскольку некоторые взаимодействия должны выполняться из UI-потока редактора. По этой причине, например, отсутствовали функции `editor.execute()` и `editor.transact()`. Выполнение скриптов и изменение состояния редактора осуществлялось путём возврата массива "действий" из хуков и обработчиков `run` команд.

Теперь редактор взаимодействует с Lua VM в неблокирующем режиме, поэтому в этих действиях больше нет необходимости: использование функций, таких как `editor.execute()`, более удобно, лаконично и мощно. Эти действия теперь считаются **УСТАРЕВШИМИ**, хотя мы не планируем их удаление.
:::

Скрипты редактора могут возвращать массив действий из функции `run` команды или из функций хуков в файле `/hooks.editor_script`. Эти действия затем будут выполнены редактором.

Действие — это таблица, описывающая, что редактор должен сделать. Каждое действие содержит ключ `action`. Существуют два типа действий: отменяемые и неотменяемые.

### Отменяемые действия

::: sidenote
Предпочтительно использовать `editor.transact()`.
:::

Отменяемое действие может быть отменено после его выполнения. Если команда возвращает несколько отменяемых действий, они выполняются вместе и отменяются также вместе. Следует использовать отменяемые действия, когда это возможно. Их недостаток заключается в том, что они более ограничены по возможностям.

Существующие отменяемые действия:
- `"set"` — установка свойства узла в редакторе на некоторое значение. Пример:
  ```lua
  {
    action = "set",
    node_id = opts.selection,
    property = "text",
    value = "current time is " .. os.date()
  }
  ```
  `"set"` действие требует наличия этих ключей:
  - `node_id` — идентификатора узла данных пользователя. Также вы можете использовать путь к ресурсу, вместо идентификатора узла, полученного от редактора, например `"/main/game.script"`;
  - `property` — свойство узла для установки, в настоящее время поддерживается только `"text"`;
  - `value` — новое значение для свойства. Для свойства `"text"` это должна быть строка.

### Неотменяемые действия

::: sidenote
Предпочтительно использовать `editor.execute()`.
:::

Неотменяемые действие, очищает историю отмены, поэтому, если вы хотите отменить такое действие, вам придется использовать другие средства, например, контроль версий.

Существующие неотменяемые действия:
- `"shell"` — выполняет сценарий оболочки. Пример:
  ```lua
  {
    action = "shell",
    command = {
      "./scripts/minify-json.sh",
      editor.get(opts.selection, "path"):sub(2) -- убрать начальный "/"
    }
  }
  ```
  Действие `"shell"` требует ключ `command`, который представляет собой массив с командой и её аргументами.

### Смешивание действий и побочных эффектов

Вы можете комбинировать отменяемые и неотменяемые действия. Действия выполняются последовательно, поэтому в зависимости от порядка выполнения вы можете потерять возможность отменить часть команды.

Вместо возврата действий из функций, которые этого ожидают, вы можете напрямую читать и записывать файлы с помощью `io.open()`. Это вызовет перезагрузку ресурса и очистит историю отмен.
