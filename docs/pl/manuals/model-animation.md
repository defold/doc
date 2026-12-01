---
title: Animacja modeli 3D w instrukcji Defold
brief: Ta instrukcja opisuje, jak używać animacji modeli 3D w Defold.
---

# Animacja modelu 3D

Komponenty Model mogą odtwarzać animacje szkieletowe i animacje celów morfingu importowane z plików glTF. Animacja szkieletowa wykorzystuje kości modelu do deformowania wierzchołków w siatce modelu. Animacja celów morfingu, znana też jako animacja blend shape, zmienia kształt modelu przez animowanie wag alternatywnych pozycji wierzchołków.

Szczegóły dotyczące importowania danych 3D do komponentu Model na potrzeby animacji znajdziesz w [dokumentacji Model](/manuals/model).

![Blender animation](images/animation/blender_animation.png)
![Wiggle loop](images/animation/suzanne.gif)

## Odtwarzanie animacji

Do animowania modeli służy funkcja [`model.play_anim()`](/ref/model#model.play_anim). Bez opcji warstwy animacja jest odtwarzana na warstwie bazowej:

```lua
function init(self)
    -- Uruchom animację "wiggle" w tę i z powrotem na komponencie #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold obecnie obsługuje tylko wypieczone animacje szkieletowe (baked skeletal animations). Animacje szkieletowe muszą zawierać macierze dla każdej animowanej kości na każdej klatce kluczowej, a nie osobne klucze pozycji, rotacji i skali.

Animacje są też interpolowane liniowo. Jeśli potrzebujesz bardziej zaawansowanej interpolacji krzywych, musisz wypiec animację wcześniej, w eksporcie.
:::

### Cele morfingu {#morph-targets}

Cele morfingu to alternatywne kształty tej samej siatki. Każdy cel przechowuje delty pozycji, normalnej i tangenta, a także ma wagę mieszania, która kontroluje, w jakim stopniu dany kształt zostanie zastosowany. Waga `0` oznacza, że cel nie ma wpływu, a waga `1` stosuje pełny kształt celu. Wartości spoza tego zakresu również mogą być przydatne do przesadzonych efektów, jeśli shader i zasób zostały do tego przygotowane.

Defold importuje cele morfingu i początkowe wagi morfingu z danych modelu glTF. Animacje glTF, które animują wagi morfingu, są importowane do zestawu animacji modelu i można je odtwarzać funkcją [`model.play_anim()`](/ref/model#model.play_anim), tak samo jak animacje szkieletowe:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Dane celów morfingu mogą działać samodzielnie lub razem z animacją szkieletową. Wagi morfingu animuje warstwa bazowa. [Dodatkowe warstwy animacji](#playing-multiple-animations) wpływają tylko na szkielet i pomijają ścieżki wag morfingu, więc nie można odtwarzać na nich osobnych klipów morfingu. Możesz odtwarzać taki klip na warstwie bazowej, a klipy szkieletowe na dodatkowych warstwach. Gdy model zawiera dane animacji, ale nie ma szkieletu, używane są tylko dane animacji celów morfingu, a dodatkowe warstwy są niedostępne.

Nadal możesz łączyć odtwarzanie animacji szkieletowej ze zmianami celów morfingu pochodzącymi z innych źródeł, na przykład ustawiając wagi celów morfingu ze skryptu za pomocą `model.set_blend_weights()`.

Możesz też odczytywać i nadpisywać wagi celów morfingu ze skryptu. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) zwraca bieżące wagi dla pierwszej siatki w modelu, która ma cele morfingu. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) stosuje nadpisanie ze skryptu do każdej morfowanej siatki w modelu:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

Tabela wag używa indeksów Lua zaczynających się od jedynki, w tej samej kolejności co cele morfingu w siatce. Nadmiarowe wartości są ignorowane, a brakujące wartości są traktowane jako zero dla siatek, które mają więcej celów morfingu niż wartości w tabeli. Nadpisanie ze skryptu jest stosowane po animacji w każdej klatce, dopóki nie zostanie wyczyszczone:

```lua
model.set_blend_weights("#model")     -- usuń nadpisanie
model.set_blend_weights("#model", nil) -- również usuwa nadpisanie
```

### Obsługa shaderów

Aby renderować cele morfingu, vertex shader materiału modelu musi próbkować wygenerowaną teksturę `morph_targets` i zastosować ważone delty do danych wierzchołka. Tekstura celów morfingu to tekstura tablicowa 2D, w której każdy cel morfingu używa trzech warstw tablicy: delty pozycji, delty normalnej i delty tangenta.

Silnik przekazuje bieżące wagi morfingu do uniformu vertex shadera o nazwie `morph_targets_weights`. Każdy `vec4` przechowuje cztery wagi, więc `morph_targets_weights[2]` ma miejsce na osiem celów morfingu.

Poniższy przykład pokazuje istotne części vertex shadera dla materiału modelu bez instancingu:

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

Opakowanie `#ifndef EDITOR` jest potrzebne, ponieważ podgląd animacji modelu nie jest jeszcze dostępny w edytorze, więc wygenerowane dane tekstury celów morfingu są dostępne tylko w czasie działania. Zwiększ rozmiar tablicy `morph_targets_weights` i dodaj więcej wywołań `apply_morph_target()`, jeśli siatka ma więcej celów morfingu.

::: important
Powyższy przykład shadera używa `textureSize()` i nie działa w OpenGL ES 2.0.
:::

### Hierarchia kości

Kości w szkielecie modelu są wewnętrznie reprezentowane jako obiekty gry (game objects).

W czasie działania gry możesz pobrać identyfikator obiektu gry odpowiadającego danej kości za pomocą funkcji [`model.get_go()`](/ref/model#model.get_go).

```lua
-- Pobierz obiekt gry dla środkowej kości modelu wiggler
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Potem wykonaj na nim potrzebną operację...
```

### Animacja kursora

Oprócz używania `model.play_anim()` do sterowania animacją komponenty *Model* udostępniają właściwość `cursor`, którą można animować za pomocą `go.animate()` (więcej w sekcji [animacje właściwości](/manuals/property-animation)).

```lua
-- Ustaw animację na komponencie #model, ale jej nie uruchamiaj
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Ustaw kursor na początku animacji
go.set("#model", "cursor", 0)
-- Animuj kursor między 0 a 1 w trybie pingpong z easingiem in-out quad
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Odtwarzanie wielu animacji {#playing-multiple-animations}

Warstwy animacji pozwalają modelowi odtwarzać kilka animacji szkieletowych jednocześnie. Postać może na przykład biec na warstwie bazowej i machać ręką na warstwie obejmującej górną część ciała. Każda warstwa ma własną animację, kursor, prędkość odtwarzania i funkcję zwrotną zakończenia.

Utwórz definicję warstwy za pomocą [`model.animation_layer()`](/ref/model#model.animation_layer), a następnie przekaż jej liczbowy uchwyt w opcji `layer` funkcji `model.play_anim()`. Utworzenie definicji nie rozpoczyna odtwarzania ani nie dołącza warstwy do modelu.

W poniższym przykładzie zakładamy, że zestaw animacji modelu zawiera `run` i `wave`, a jego szkielet ma kość o nazwie `spine`. Zastąp te nazwy nazwami ze swoich zasobów:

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

### Definicje warstw i maski kości {#layer-definitions-and-bone-masks}

Nazwa warstwy może być ciągiem znaków lub skrótem. Opcje przekazywane do `model.animation_layer()` określają wpływ warstwy na pozę:

| Opcja | Opis |
|---|---|
| `order` | Wymagana dodatnia liczba całkowita. Najpierw obliczana jest warstwa bazowa, a następnie kolejne warstwy w kolejności rosnącej. |
| `weight` | Siła wpływu od `0` do `1`, domyślnie `1`. Przy wadze `0` poza pozostaje bez zmian, ale animacja nadal jest odtwarzana i może się zakończyć. |
| `bones` | Opcjonalna tablica nazw kości w postaci ciągów znaków lub skrótów. Każda wymieniona kość jest uwzględniana wraz ze wszystkimi potomkami. Pomiń tę opcję lub użyj pustej tablicy, aby uwzględnić wszystkie kości. |

Każda warstwa dołączona do danego modelu musi mieć unikatową nazwę i unikatową wartość kolejności. Wskazane kości muszą istnieć w szkielecie modelu. Odtworzenie kolejnej animacji z tym samym uchwytem zastępuje animację na tej warstwie. Próba odtworzenia na tym samym modelu warstwy o innej definicji, lecz kolidującej nazwie lub kolejności, powoduje błąd.

Maska kości wybiera lokalne transformacje kości. Wybrana kość nadal dziedziczy ruch swoich rodziców, nawet gdy animuje ich inna warstwa. W obrębie maski kanały nieobecne w animacji warstwy korzystają z transformacji spoczynkowych szkieletu.

Warstwa miesza swoją pozę z wynikiem warstw znajdujących się pod nią. Przy wadze `1` całkowicie zastępuje pozę wybranych kości. Mniejsza waga daje pośredni wynik między pozą z warstw niższych a pozą danej warstwy. Wagi nie są normalizowane między warstwami, a przesunięcia animacji z różnych warstw nie są sumowane. W miejscach nakładania się masek późniejsze warstwy mogą nadpisać pozę wcześniejszych.

Definicje są niezmienne. Zmiana tabeli opcji po utworzeniu warstwy jej nie zmienia. Jednego uchwytu możesz użyć na wielu modelach, nawet z różnymi szkieletami, jeśli wybrane nazwy kości istnieją w każdym z nich. Każdy model zachowuje własny stan odtwarzania. Uruchomienie warstwy, zmiana kursora lub anulowanie na jednym modelu nie wpływa na pozostałe. Zachowaj wspólne definicje, dopóki kod korzystający z ich uchwytów nie zakończy pracy.

### Mieszanie i zakończenie animacji {#blending-and-completion}

Gdy warstwa po raz pierwszy rozpoczyna odtwarzanie, `blend_duration` określa czas płynnego zwiększania jej wpływu od zera do ustawionej wagi. Przy odtwarzaniu kolejnej animacji na tej samej warstwie `blend_duration` określa czas płynnego przejścia między klipami. Zastąpienie klipu nie rozpoczyna od nowa początkowego zwiększania wpływu warstwy. Animacja bazowa i pozostałe warstwy są odtwarzane niezależnie.

Odtworzenie animacji bez opcji `layer` zmienia tylko animację bazową i pozostawia dodatkowe warstwy.

Po zakończeniu jednorazowej animacji warstwa zachowuje końcową pozę, dopóki nie odtworzysz na niej innej animacji lub jej nie anulujesz. Zakończenie nie usuwa automatycznie warstwy. W powyższym przykładzie funkcja zwrotna po zakończeniu animacji machania anuluje jej warstwę, aby znów było widać animację biegu. Pola wiadomości opisuje sekcja o [funkcjach zwrotnych zakończenia](#completion-callbacks).

### Odczytywanie i zmiana stanu odtwarzania warstwy {#reading-and-changing-layer-playback}

Podaj **skrót nazwy** warstwy w opcjach przekazanych do `go.get()` i `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

Właściwość `animation` jest tylko do odczytu. Kursor `cursor` jest znormalizowany do zakresu od `0` do `1`, a `playback_rate` jest mnożnikiem prędkości. Wartość ujemna zostaje ograniczona do `0`. Te właściwości dotyczą odtwarzania na wskazanym modelu i nie zmieniają wspólnej definicji warstwy. Podczas płynnego przejścia odnoszą się do rozpoczynającej się animacji.

Pomiń opcje, aby odwołać się do animacji bazowej. Dostęp do właściwości wymaga nazwy warstwy, podczas gdy `model.play_anim()` i `model.cancel()` używają liczbowego uchwytu. Uchwyt nie jest poprawnym kluczem właściwości. Przed odczytaniem właściwości warstwa musi być dołączona do wybranego modelu. Nieznana lub anulowana warstwa powoduje błąd.

### Anulowanie i usuwanie warstw {#cancelling-and-destroying-layers}

Aby anulować jedną warstwę, użyj jej uchwytu:

```lua
model.cancel("#model", { layer = self.upper_body })
```

Wpływ warstwy znika przy następnej aktualizacji pozy, odsłaniając warstwę bazową i pozostałe warstwy. Funkcja zwrotna zakończenia nie zostaje wywołana. Uchwyt pozostaje ważny i umożliwia ponowne odtworzenie warstwy. Anulowanie poprawnej warstwy, która nie jest dołączona do modelu, nie ma skutku.

Wywołaj `model.cancel("#model")` bez podawania warstwy, aby anulować wszystkie animacje modelu, zamrozić pozę bazową i usunąć wszystkie dodatkowe warstwy.

Gdy definicja przestanie być potrzebna, zwolnij ją za pomocą [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Aby usunąć jej wpływ przy następnej aktualizacji pozy, anuluj warstwę przed usunięciem uchwytu:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Usunięty uchwyt przestaje być ważny, także w kolejnych wywołaniach odtwarzania, anulowania lub usuwania. Nie zatrzymuje to odtwarzania na żadnym modelu. Każdy model przechowuje definicję, dopóki warstwa jest dołączona, również gdy utrzymuje końcową pozę. W tym czasie nadal można odczytywać właściwości za pomocą nazwy. Po usunięciu uchwytu możesz usunąć zachowane warstwy, wywołując `model.cancel()` bez podawania warstwy albo usuwając lub przeładowując ich model.

Porzucenie liczbowego uchwytu ani uruchomienie mechanizmu odśmiecania pamięci Lua nie zwalnia definicji. Usuń ją jawnie, jak w funkcji `final()` w pierwszym przykładzie. Definicje, których jawnie nie usunięto, są zwalniane przy finalizacji kontekstu skryptu.

## Wywołania zwrotne po zakończeniu {#completion-callbacks}

Funkcja `model.play_anim()` przyjmuje opcjonalną funkcję zwrotną Lua jako ostatni argument. Wywołuje ją po zakończeniu animacji odtwarzanej jednokrotnie. Animacje zapętlone jej nie wywołują. Anulowanie animacji za pomocą `model.cancel()` lub zastąpienie jej inną animacją na tej samej warstwie również nie wywołuje poprzedniej funkcji zwrotnej. Funkcja ta pozwala wyzwolić zdarzenie po zakończeniu animacji lub odtworzyć po niej następną.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Zakończono animację
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Funkcja zwrotna otrzymuje wiadomość [`model_animation_done`](/ref/model#model_animation_done) z polami `animation_id` i `playback`. Dla dodatkowej warstwy `message.layer` zawiera skrót jej nazwy, co pozwala odróżnić ten sam klip odtwarzany na różnych warstwach. Dla animacji bazowej pole `message.layer` jest nieobecne (`nil`).

Jeśli pominiesz funkcję zwrotną, wiadomość trafia do skryptu, który rozpoczął animację. Możesz ją obsłużyć w `on_message()`:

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

## Tryby odtwarzania

Animacje można odtwarzać raz albo w pętli. Sposób ich odtwarzania zależy od wybranego trybu:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
