---
title: Анимация 3D-моделей
brief: Данное руководство объясняет как использовать анимацию 3D-моделей в Defold.
---

# Анимация 3D-моделей

Компоненты Model могут воспроизводить скелетную анимацию и анимацию морф-таргетов, импортированные из файлов glTF. Скелетная анимация использует кости модели для деформации ее вершин. Анимация морф-таргетов, также известная как blend shape-анимация, изменяет форму модели, анимируя веса альтернативных положений вершин.

Подробнее о том, как импортировать трехмерные данные в модель для анимации, см. в [документации по моделям](/manuals/model).

  ![Blender animation](images/animation/blender_animation.png)
  ![Wiggle loop](images/animation/suzanne.gif){.inline}


## Воспроизведение анимации

Для воспроизведения анимации модели вызовите [`model.play_anim()`](/ref/model#model.play_anim). Если не указать слой, анимация будет воспроизводиться на базовом слое:

```lua
function init(self)
    -- Начать анимацию "wiggle" вперед и назад для #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
В данный момент Defold поддерживает лишь "запеченную" (предварительно заготовленную) скелетную анимацию. Скелетная анимация должна иметь матрицы трансформации для каждой анимированной кости в каждом кадре, а не позицию, поворот и масштаб в виде отдельных ключей анимации.

Помимо этого, анимация интерполируется линейно. Если требуются более совершенные кривые интерполяции нежели линейные, анимация должна быть предварительно запечена в экспортере.
:::

### Морф-таргеты {#morph-targets}

Морф-таргеты — это альтернативные формы одной и той же сетки. Каждый таргет хранит дельты позиции, нормали и касательной, а также имеет вес смешивания, который управляет тем, насколько сильно применяется эта форма. Вес `0` означает, что таргет не влияет на модель, а вес `1` применяет полную форму таргета. Значения вне этого диапазона также могут быть полезны для преувеличенных эффектов, если шейдер и ассет подготовлены для этого.

Defold импортирует морф-таргеты и начальные веса морфинга из данных модели glTF. glTF-анимации, которые анимируют веса морфинга, импортируются в набор анимаций модели и могут воспроизводиться с помощью [`model.play_anim()`](/ref/model#model.play_anim), так же как скелетные анимации:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Данные морф-таргетов можно использовать отдельно или вместе со скелетной анимацией. Веса морфинга анимируются на базовом слое. [Дополнительные слои анимации](#playing-multiple-animations) действуют только на скелет и игнорируют дорожки весов морфинга, поэтому на них нельзя воспроизвести отдельный клип морф-таргетов. При этом на базовом слое можно воспроизводить клип морф-таргетов, а на дополнительных — скелетные анимации. Если у модели есть данные анимации, но нет скелета, используются только данные анимации морф-таргетов, а дополнительные слои недоступны.

Тем не менее можно совмещать воспроизведение скелетной анимации с изменениями морф-таргетов из других источников, например задавая веса морф-таргетов из скрипта с помощью `model.set_blend_weights()`.

Также можно читать и переопределять веса морф-таргетов из скрипта. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) возвращает текущие веса для первой сетки модели, у которой есть морф-таргеты. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) применяет скриптовое переопределение ко всем морфируемым сеткам модели:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

Таблица весов использует индексы Lua, начинающиеся с единицы, в том же порядке, что и морф-таргеты в сетке. Лишние значения игнорируются, а отсутствующие значения считаются нулевыми для сеток, у которых морф-таргетов больше, чем значений в таблице. Скриптовое переопределение применяется после анимации каждый кадр, пока не будет очищено:

```lua
model.set_blend_weights("#model")     -- сбросить переопределение
model.set_blend_weights("#model", nil) -- также сбрасывает переопределение
```

### Поддержка шейдеров

Чтобы отрисовать морф-таргеты, вершинный шейдер материала модели должен сэмплировать сгенерированную текстуру `morph_targets` и применять взвешенные дельты к данным вершин. Текстура морф-таргетов — это 2D array texture, где каждый морф-таргет использует три слоя массива: дельту позиции, дельту нормали и дельту касательной.

Движок передает текущие веса морфинга в uniform вершинного шейдера с именем `morph_targets_weights`. Каждый `vec4` хранит четыре веса, поэтому `morph_targets_weights[2]` вмещает восемь морф-таргетов.

В следующем примере показаны соответствующие части вершинного шейдера для неинстансируемого материала модели:

```glsl
#version 140

in highp vec4 position;
in mediump vec2 texcoord0;
in mediump vec3 normal;
in mediump vec4 tangent;

out mediump vec2 var_texcoord0;
out mediump vec3 var_normal;
out mediump vec4 var_tangent;

uniform vs_uniforms
{
    mediump mat4 mtx_worldview;
    mediump mat4 mtx_proj;
    mediump mat4 mtx_normal;
    // Each vec4 stores four blend weights. Use morph_targets_weights[1]
    // for up to 4 morph targets, [2] for up to 8, [3] for up to 12, etc.
    mediump vec4 morph_targets_weights[2];
};

uniform sampler2DArray morph_targets;

vec2 get_morph_uv(int vertex_index, int width, int height)
{
    int x = vertex_index % width;
    int y = vertex_index / width;
    return vec2(
        (float(x) + 0.5) / float(width),
        (float(y) + 0.5) / float(height)
    );
}

void apply_morph_target(vec2 uv, float weight, int target,
    inout vec3 position_delta, inout vec3 normal_delta, inout vec3 tangent_delta)
{
    if (weight == 0.0) {
        return;
    }

    int position_layer = target * 3 + 0;
    int normal_layer = target * 3 + 1;
    int tangent_layer = target * 3 + 2;

    position_delta += weight * texture(morph_targets, vec3(uv, position_layer)).xyz;
    normal_delta += weight * texture(morph_targets, vec3(uv, normal_layer)).xyz;
    tangent_delta += weight * texture(morph_targets, vec3(uv, tangent_layer)).xyz;
}

void get_morph_target_data(int vertex_index,
    out vec3 position_delta, out vec3 normal_delta, out vec3 tangent_delta)
{
    position_delta = vec3(0.0);
    normal_delta = vec3(0.0);
    tangent_delta = vec3(0.0);

#ifndef EDITOR
    ivec3 texture_size = textureSize(morph_targets, 0);
    vec2 uv = get_morph_uv(vertex_index, texture_size.x, texture_size.y);

    apply_morph_target(uv, morph_targets_weights[0].x, 0, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].y, 1, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].z, 2, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].w, 3, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].x, 4, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].y, 5, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].z, 6, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].w, 7, position_delta, normal_delta, tangent_delta);
#endif
}

void main()
{
    vec3 position_delta;
    vec3 normal_delta;
    vec3 tangent_delta;
    get_morph_target_data(gl_VertexIndex, position_delta, normal_delta, tangent_delta);

    vec3 morphed_position = position.xyz + position_delta;
    vec3 morphed_normal = normalize(normal + normal_delta);
    vec3 morphed_tangent = normalize(tangent.xyz + tangent_delta);

    var_texcoord0 = texcoord0;
    var_normal = normalize((mtx_normal * vec4(morphed_normal, 0.0)).xyz);
    var_tangent = vec4(normalize((mtx_normal * vec4(morphed_tangent, 0.0)).xyz), tangent.w);

    gl_Position = mtx_proj * mtx_worldview * vec4(morphed_position, 1.0);
}
```

Обертка `#ifndef EDITOR` нужна, потому что предпросмотр модельной анимации пока недоступен в редакторе, поэтому сгенерированные данные текстуры морф-таргетов доступны только во время выполнения. Увеличьте размер массива `morph_targets_weights` и добавьте больше вызовов `apply_morph_target()`, если в сетке больше морф-таргетов.

::: important
Пример шейдера выше использует `textureSize()` и не работает в OpenGL ES 2.0.
:::

### Иерархия костей

Кости в скелете модели внутри движка представлены как игровые объекты.

Можно получить идентификатор конкретного экземпляра игрового объекта-кости во время выполнения игры. Функция [`model.get_go()`](/ref/model#model.get_go) возвращает идентификатор игрового объекта для заданной кости.

```lua
-- Получить среднюю кость игрового объекта модели wiggler
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Теперь производим некую полезную работу с игровым объектом кости...
```

### Анимация курсора

В дополнении к использованию метода `model.play_anim()` для более продвинутой анимации модели компоненты типа *Model* предоставляют свойство `cursor`, которым можно управлять с помощью вызова `go.animate()` (подробнее в [руководстве по анимации свойств](/manuals/property-animation)):

```lua
-- Выставить анимацию для #model, но не запускать ее
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Выставить курсор в начало анимации
go.set("#model", "cursor", 0)
-- Произвести твининг курсора между 0 и 1 в режиме воспроизведения Ping Pong со смягчением InOutQuad.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Одновременное воспроизведение нескольких анимаций {#playing-multiple-animations}

Слои позволяют воспроизводить на модели несколько скелетных анимаций одновременно. Например, на базовом слое персонаж может бежать, а на слое для верхней части тела — махать рукой. У каждого слоя есть собственная анимация, курсор, скорость воспроизведения и колбэк завершения.

Создайте определение слоя с помощью [`model.animation_layer()`](/ref/model#model.animation_layer) и передайте полученный числовой дескриптор в параметре `layer` функции `model.play_anim()`. Само создание определения не запускает анимацию и не присоединяет слой к модели.

В этом примере предполагается, что набор анимаций модели содержит `run` и `wave`, а в скелете есть кость `spine`. Подставьте имена из своих ресурсов:

```lua
local function wave_done(self, message_id, message, sender)
    if message.layer == hash("upper_body") then
        -- Reveal the running animation beneath the upper-body layer.
        model.cancel("#model", { layer = self.upper_body })
    end
end

function init(self)
    self.upper_body = model.animation_layer("upper_body", {
        order = 1,
        weight = 1,
        bones = { "spine" }
    })

    -- Run on the base layer.
    model.play_anim("#model", "run", go.PLAYBACK_LOOP_FORWARD)

    -- Wave with the spine and its descendants while the legs keep running.
    model.play_anim("#model", "wave", go.PLAYBACK_ONCE_FORWARD, {
        layer = self.upper_body,
        blend_duration = 0.15
    }, wave_done)
end

function final(self)
    model.destroy_animation_layer(self.upper_body)
end
```

### Определения слоёв и маски костей {#layer-definitions-and-bone-masks}

Именем слоя может быть строка или хеш. Параметры, передаваемые в `model.animation_layer()`, определяют, как слой влияет на позу:

| Параметр | Описание |
|---|---|
| `order` | Обязательное положительное целое число. Первым вычисляется базовый слой, затем — дополнительные слои в порядке возрастания этого значения. |
| `weight` | Степень влияния слоя от `0` до `1`. По умолчанию равна `1`. При весе `0` поза остаётся прежней, но анимация всё равно воспроизводится и завершается как обычно. |
| `bones` | Необязательный массив имён костей в виде строк или хешей. Включает каждую указанную кость и всех её потомков. Чтобы задействовать все кости, опустите этот параметр или передайте пустой массив. |

Имена слоёв одной модели не должны повторяться, как и значения порядка слоёв. Указанные кости должны существовать в скелете модели. Если запустить другую анимацию с тем же дескриптором, она заменит текущую анимацию слоя. Попытка воспроизвести на той же модели слой с другим определением, но совпадающим именем или порядком, вызовет ошибку.

Маска костей определяет, локальные преобразования каких костей изменяет слой. Выбранная кость продолжает наследовать движение родительских костей, даже если их анимирует другой слой. Для каналов костей в маске, отсутствующих в анимации слоя, используются преобразования исходной позы скелета.

Поза слоя смешивается с результатом нижележащих слоёв. При весе `1` слой полностью переопределяет позу выбранных костей. При меньшем весе его поза смешивается с позой нижележащих слоёв. Веса разных слоёв не нормализуются, а смещения анимаций не складываются. Если маски пересекаются, последующие слои могут переопределить результат предыдущих.

Определения неизменяемы: если после создания отредактировать таблицу параметров, слой останется прежним. Один дескриптор можно использовать для нескольких моделей, в том числе с разными скелетами, если указанные имена костей есть в каждом из них. Каждая модель хранит собственное состояние воспроизведения. Запуск анимации, перемещение курсора или отмена слоя одной модели не влияют на остальные. Сохраняйте общее определение, пока дескриптор нужен хотя бы одному участку кода.

### Смешивание и завершение {#blending-and-completion}

При первом запуске слоя его влияние нарастает от нуля до заданного веса за время `blend_duration`. При запуске другой анимации на том же слое `blend_duration` задаёт длительность плавного перехода между клипами. Замена клипа не запускает заново начальное нарастание влияния слоя. Базовая анимация и остальные слои продолжают воспроизводиться независимо.

Если запустить анимацию без параметра `layer`, изменится только базовая анимация. Дополнительные слои сохранятся.

Когда однократная анимация завершается, слой сохраняет конечную позу до запуска другой анимации на этом слое или его отмены. Завершение анимации само по себе не удаляет слой. В примере выше колбэк завершения отменяет слой, на котором персонаж машет рукой, поэтому снова становится видна анимация бега. О полях сообщения см. в разделе [Колбэки завершения](#completion-callbacks).

### Чтение и изменение параметров воспроизведения слоя {#reading-and-changing-layer-playback}

Передайте **хеш имени** слоя в параметрах `go.get()` и `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

Свойство `animation` доступно только для чтения. Курсор `cursor` нормализован от `0` до `1`. Свойство `playback_rate` задаёт множитель скорости, при отрицательном значении применяется `0`. Эти свойства относятся к воспроизведению на конкретной модели, а не к общему определению слоя. Во время плавного перехода они относятся к новой анимации.

Чтобы обратиться к базовой анимации, опустите параметры. Для доступа к свойствам используется имя слоя, а для вызовов `model.play_anim()` и `model.cancel()` — числовой дескриптор. Дескриптор нельзя использовать как ключ свойства. Перед обращением к свойствам слой должен быть присоединён к модели. Обращение к неизвестному или отменённому слою вызывает ошибку.

### Отмена и уничтожение слоёв {#cancelling-and-destroying-layers}

Чтобы отменить один слой, передайте его дескриптор:

```lua
model.cancel("#model", { layer = self.upper_body })
```

При следующем обновлении позы влияние слоя исчезнет и станут видны базовая анимация и остальные слои. Колбэк завершения отменённого слоя не вызывается. Дескриптор остаётся действительным и позволяет снова запустить анимацию на этом слое. Отмена слоя с действительным дескриптором ничего не меняет, если слой не присоединён к модели.

Вызовите `model.cancel("#model")` без указания слоя, чтобы отменить все анимации модели, зафиксировать базовую позу и удалить все дополнительные слои.

Когда определение больше не требуется, освободите его с помощью [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Если при следующем обновлении позы нужно убрать влияние слоя, отмените его до уничтожения дескриптора:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

После уничтожения дескриптора его больше нельзя использовать для запуска, отмены или повторного уничтожения слоя. Уже начатое воспроизведение при этом ни на одной модели не останавливается. Модель сохраняет определение, пока к ней присоединён слой, в том числе когда он удерживает конечную позу. Пока слой присоединён, его свойства по-прежнему доступны по имени. После уничтожения дескриптора оставшиеся слои можно удалить вызовом `model.cancel()` без указания слоя либо уничтожением или перезагрузкой соответствующей модели.

Если отбросить числовой дескриптор или запустить сборщик мусора Lua, определение не освободится. Уничтожайте его явно, как в функции `final()` первого примера. Определения, которые не были уничтожены явно, освобождаются при завершении работы их скриптового контекста.

## Завершающие функции обратного вызова {#completion-callbacks}

Функция `model.play_anim()` принимает необязательный колбэк Lua в качестве последнего аргумента. Он вызывается при завершении однократной анимации. Зацикленные анимации его не вызывают. При отмене анимации через `model.cancel()` или её замене другой анимацией на том же слое прежний колбэк также не вызывается. Используйте колбэк для обработки событий завершения или последовательного запуска анимаций.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Анимация завершилась на этом этапе
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Колбэк получает сообщение [`model_animation_done`](/ref/model#model_animation_done) с полями `animation_id` и `playback`. У дополнительного слоя поле `message.layer` содержит хеш его имени. По нему можно различать один и тот же клип на разных слоях. Для базовой анимации поле `message.layer` отсутствует (`nil`).

Если опустить колбэк, сообщение отправляется скрипту, запустившему анимацию. Его можно обработать в `on_message()`:

```lua
function on_message(self, message_id, message, sender)
    if message_id == hash("model_animation_done") then
        if message.layer == hash("upper_body") then
            -- A once-mode animation finished on the upper-body layer.
        elseif message.layer == nil then
            -- A once-mode animation finished on the base layer.
        end
    end
end
```

## Режимы воспроизведения

Анимация может быть воспроизведена либо однократно либо зациклено. Как именно это происходит, определяется режимом воспроизведения:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
