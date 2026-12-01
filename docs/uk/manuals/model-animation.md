---
title: Посібник з анімації 3D-моделей у Defold
brief: Цей посібник описує, як використовувати анімації 3D-моделей у Defold.
---

# Анімація 3D-моделей {#3d-model-animation}

Компоненти (component) типу Model можуть відтворювати скелетні анімації та анімації цілей морфінгу (morph target animations), імпортовані з файлів glTF. Скелетна анімація використовує кістки моделі для деформації її вершин. Анімація цілей морфінгу, також відома як анімація змішування форм (blend shape animation), змінює форму моделі, анімуючи ваги альтернативних позицій вершин.

Докладніше про імпортування 3D-даних у Model для анімації дивіться в [документації Model](/manuals/model).

  ![Анімація в Blender](images/animation/blender_animation.png)
  ![Циклічне погойдування](images/animation/suzanne.gif)


## Відтворення анімацій {#playing-animations}

Для відтворення анімації моделі використовуйте функцію [`model.play_anim()`](/ref/model#model.play_anim). Якщо шар не вказано, анімація відтворюється на базовому шарі:

```lua
function init(self)
    -- Start the "wiggle" animation back and forth on #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Наразі Defold підтримує лише запечені (baked) скелетні анімації. Скелетні анімації мають містити матриці для кожної анімованої кістки в кожному ключовому кадрі, а не позицію, поворот і масштаб як окремі ключі.

Анімації також інтерполюються лінійно. Якщо ви використовуєте складнішу інтерполяцію кривих, анімації потрібно попередньо запекти засобом експорту.
:::

### Цілі морфінгу {#morph-targets}

Цілі морфінгу — це альтернативні форми тієї самої сітки. Кожна ціль зберігає різниці позицій, нормалей і дотичних та має вагу змішування, яка визначає, якою мірою застосовується ця форма. Вага `0` означає, що ціль не має впливу, а вага `1` застосовує її форму повністю. Значення поза цим діапазоном також можуть бути корисними для перебільшених ефектів, якщо шейдер і ресурс створено з урахуванням цього.

Defold імпортує цілі морфінгу та початкові ваги морфінгу з даних моделі glTF. Анімації glTF, які анімують ваги морфінгу, імпортуються до набору анімацій моделі, і їх можна відтворювати за допомогою [`model.play_anim()`](/ref/model#model.play_anim), як і скелетні анімації:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Дані морфінгу можна використовувати окремо або разом зі скелетною анімацією. Ваги морфінгу анімуються базовим шаром. [Додаткові шари анімації](#playing-multiple-animations) впливають лише на скелет та ігнорують доріжки ваг морфінгу, тому на них не можна окремо відтворювати кліпи морфінгу. Водночас можна відтворювати кліп морфінгу на базовому шарі, а скелетні кліпи — на додаткових шарах. Якщо модель містить анімаційні дані, але не має скелета, використовуються лише дані анімації морфінгу, а додаткові шари недоступні.

Ви все одно можете поєднувати відтворення скелетної анімації зі змінами цілей морфінгу з інших джерел, наприклад установлюючи ваги цілей морфінгу зі скрипту за допомогою `model.set_blend_weights()`.

Ви також можете зчитувати й перевизначати ваги цілей морфінгу зі скрипту. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) повертає поточні ваги для першої сітки моделі, що має цілі морфінгу. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) застосовує перевизначення зі скрипту до кожної сітки моделі з морфінгом:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

Таблиця ваг використовує індекси Lua, що починаються з одиниці, у тому самому порядку, що й цілі морфінгу в сітці. Зайві значення ігноруються, а відсутні значення вважаються нульовими для сіток, що мають більше цілей морфінгу, ніж значень у таблиці. Перевизначення зі скрипту застосовується після анімації в кожному кадрі, доки його не буде скинуто:

```lua
model.set_blend_weights("#model")     -- clear the override
model.set_blend_weights("#model", nil) -- also clears the override
```

### Підтримка в шейдерах {#shader-support}

Для рендерингу цілей морфінгу вершинний шейдер матеріалу моделі має зчитувати дані зі згенерованої текстури `morph_targets` і застосовувати зважені різниці до даних вершин. Текстура цілей морфінгу — це текстура у вигляді масиву 2D-текстур, у якій кожна ціль морфінгу використовує три шари масиву: різницю позицій, різницю нормалей і різницю дотичних.

Рушій передає поточні ваги морфінгу в uniform-змінну вершинного шейдера з назвою `morph_targets_weights`. Кожен `vec4` зберігає чотири ваги, тож `morph_targets_weights[2]` вміщує ваги для восьми цілей морфінгу.

У наступному прикладі показано відповідні частини вершинного шейдера матеріалу моделі без інстансингу:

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

Обгортка `#ifndef EDITOR` потрібна, оскільки попередній перегляд анімацій моделей у редакторі ще недоступний, тож згенеровані дані текстури цілей морфінгу доступні лише під час виконання. Збільште розмір масиву `morph_targets_weights` і додайте більше викликів `apply_morph_target()`, якщо сітка має більше цілей морфінгу.

::: important
Наведений вище приклад шейдера використовує `textureSize()` і не працює в OpenGL ES 2.0.
:::

### Ієрархія кісток {#the-bone-hierarchy}

У внутрішньому представленні кістки скелета Model є ігровими об’єктами (game object).

Під час виконання можна отримати ідентифікатор екземпляра ігрового об’єкта кістки. Функція [`model.get_go()`](/ref/model#model.get_go) повертає ідентифікатор ігрового об’єкта для вказаної кістки.

```lua
-- Get the middle bone go of our wiggler model
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Now do something useful with the game object...
```

### Анімація курсора {#cursor-animation}

Окрім використання `model.play_anim()` для просування анімації моделі, компоненти *Model* надають властивість `cursor`, якою можна керувати за допомогою `go.animate()` (докладніше про [анімації властивостей](/manuals/property-animation)):

```lua
-- Set the animation on #model but don't start it
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Set the cursor to the beginning of the animation
go.set("#model", "cursor", 0)
-- Tween the cursor between 0 and 1 pingpong with in-out quad easing.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Одночасне відтворення кількох анімацій {#playing-multiple-animations}

Шари анімації дозволяють моделі відтворювати кілька скелетних анімацій одночасно. Наприклад, персонаж може бігти на базовому шарі й махати рукою на шарі для верхньої частини тіла. Кожен шар має власні анімацію, курсор, швидкість відтворення та функцію зворотного виклику для завершення.

Створіть визначення шару за допомогою [`model.animation_layer()`](/ref/model#model.animation_layer), а потім передайте його числовий дескриптор у параметрі `layer` функції `model.play_anim()`. Створення визначення не запускає відтворення та не приєднує шар до моделі.

У наступному прикладі передбачається, що набір анімацій моделі містить `run` і `wave`, а її скелет має кістку з назвою `spine`. Замініть ці назви на ті, що використовуються у ваших ресурсах:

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

### Визначення шарів і маски кісток {#layer-definitions-and-bone-masks}

Назва шару може бути рядком або хешем. Параметри, передані до `model.animation_layer()`, описують вплив шару на позу:

| Параметр | Опис |
|---|---|
| `order` | Обов’язкове додатне ціле число. Спочатку обчислюється базовий шар, потім додаткові шари за зростанням значення цього параметра. |
| `weight` | Сила впливу від `0` до `1`, стандартне значення — `1`. За ваги `0` поза не змінюється, однак відтворення й обробка завершення відбуваються як звичайно. |
| `bones` | Необов’язковий масив назв кісток у вигляді рядків або хешів. До маски входять усі перелічені кістки та їхні нащадки. Щоб охопити всі кістки, пропустіть параметр або передайте порожній масив. |

Серед шарів, приєднаних до однієї моделі, не можуть повторюватися ані назви, ані порядкові номери. Усі названі кістки мають існувати в скелеті моделі. Відтворення іншої анімації з тим самим дескриптором замінює поточну анімацію на цьому шарі. Якщо створити інше визначення з такою самою назвою або порядковим номером і запустити його на тій самій моделі, виникне помилка.

Маска кісток вибирає локальні трансформації кісток. Вибрана кістка успадковує рух батьківських кісток, навіть якщо вони анімуються іншим шаром. Якщо в анімації шару бракує певних каналів, для відповідних кісток у межах маски використовуються трансформації скелета в стані спокою.

Поза шару змішується з результатом нижчих шарів. За ваги `1` шар повністю перевизначає позу вибраних кісток. Менша вага дає проміжний результат між позою нижчих шарів і позою цього шару. Ваги між шарами не нормалізуються, а зміщення від різних анімацій не підсумовуються. Там, де маски перетинаються, пізніший шар може перевизначити попередні.

Визначення незмінні: зміна таблиці параметрів після створення шару не змінить його. Один дескриптор можна використовувати для кількох моделей, навіть із різними скелетами, якщо в усіх є вибрані кістки з відповідними назвами. Кожна модель має незалежний стан відтворення. Запуск анімації, зміна курсора чи скасування шару на одній моделі не впливають на інші. Зберігайте спільне визначення, доки воно потрібне коду, що використовує його дескриптор.

### Змішування та завершення {#blending-and-completion}

Під час першого запуску шару його вплив плавно зростає від нуля до заданої ваги за час `blend_duration`. Під час запуску іншої анімації на тому самому шарі `blend_duration` задає тривалість плавного переходу між кліпами цього шару. Заміна кліпу не запускає початкове наростання впливу заново. Базова анімація й решта шарів продовжують відтворюватися незалежно.

Відтворення анімації без параметра `layer` змінює лише базову анімацію. Додаткові шари залишаються приєднаними.

Шар, який завершив одноразове відтворення анімації, зберігає останню позу, доки ви не запустите на ньому іншу анімацію або не скасуєте його. Автоматично після завершення шар не вилучається. У прикладі вище функція зворотного виклику після завершення скасовує шар помаху рукою, щоб знову було видно анімацію бігу. Поля повідомлення про завершення описано в розділі [Функції зворотного виклику після завершення](#completion-callbacks).

### Читання та зміна параметрів відтворення шару {#reading-and-changing-layer-playback}

У параметрах `go.get()` і `go.set()` використовуйте **хеш назви** шару:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

Властивість `animation` доступна лише для читання. Значення `cursor` нормалізовано в діапазоні від `0` до `1`. Властивість `playback_rate` задає множник швидкості. Від’ємні значення обмежуються значенням `0`. Ці властивості описують відтворення на конкретній моделі, а не спільне визначення шару. Під час плавного переходу вони стосуються нової анімації.

Щоб отримати доступ до базової анімації, опустіть таблицю параметрів. Для доступу до властивостей використовується назва шару, а `model.play_anim()` і `model.cancel()` приймають його числовий дескриптор. Дескриптор не можна використовувати як ключ властивості. Перш ніж звертатися до властивостей, приєднайте шар до цільової моделі. Звернення до невідомого або скасованого шару спричиняє помилку.

### Скасування та знищення шарів {#cancelling-and-destroying-layers}

Щоб скасувати один шар, передайте його дескриптор:

```lua
model.cancel("#model", { layer = self.upper_body })
```

Під час наступного оновлення пози вплив шару зникає, і стає видно результат базового та решти шарів. Функція зворотного виклику після завершення не викликається. Дескриптор залишається чинним, і з ним можна знову запустити шар. Скасування чинного шару, не приєднаного до моделі, не має жодного ефекту.

Викличте `model.cancel("#model")` без шару, щоб скасувати всі анімації цієї моделі, зафіксувати базову позу та вилучити всі додаткові шари.

Коли визначення більше не потрібне, звільніть його за допомогою [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Щоб прибрати його вплив під час наступного оновлення пози, скасуйте шар перед знищенням дескриптора:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Після знищення дескриптор стає недійсним і його більше не можна використовувати у викликах відтворення, скасування чи знищення. Це не зупиняє поточне відтворення на моделях: моделі зберігають визначення, поки шар приєднано, зокрема коли він утримує кінцеву позу. Весь цей час його властивості залишаються доступними за назвою. Після знищення дескриптора збережені шари можна вилучити викликом `model.cancel()` без шару або шляхом знищення чи перезавантаження їхньої моделі.

Якщо ви відкинете числовий дескриптор або запустите збирач сміття Lua, визначення не звільниться. Знищуйте його явно, як у функції `final()` першого прикладу. Визначення, які не було знищено явно, звільняються під час завершення роботи контексту скрипту.

## Зворотні виклики завершення {#completion-callbacks}

Функція `model.play_anim()` приймає необов’язкову функцію зворотного виклику Lua як останній аргумент. Вона викликається після завершення одноразового відтворення анімації. Зациклені анімації її не викликають. Якщо скасувати анімацію за допомогою `model.cancel()` або замінити її іншою анімацією на тому самому шарі, попередня функція зворотного виклику також не викликається. У ній можна запускати події після завершення анімації або пов’язувати кілька анімацій у послідовність.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Done animating
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Функція зворотного виклику отримує повідомлення [`model_animation_done`](/ref/model#model_animation_done) з полями `animation_id` і `playback`. Для додаткового шару поле `message.layer` містить хеш його назви. За цим полем можна розрізняти відтворення одного кліпу на різних шарах. Для базової анімації поле `message.layer` відсутнє (`nil`).

Якщо опустити функцію зворотного виклику, повідомлення буде надіслано скрипту, який запустив анімацію. Його можна обробити в `on_message()`:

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

## Режими відтворення {#playback-modes}

Анімації можна відтворювати один раз або циклічно. Спосіб відтворення анімації визначається режимом відтворення:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
