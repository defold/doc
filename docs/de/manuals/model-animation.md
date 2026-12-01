---
title: Handbuch zur 3D-Modellanimation in Defold
brief: Dieses Handbuch beschreibt, wie du 3D-Modellanimationen in Defold verwendest.
---

# 3D-Modellanimation {#3d-model-animation}

Modellkomponenten (model components) können Skelettanimationen und Morph-Ziel-Animationen abspielen, die aus glTF-Dateien importiert wurden. Die Skelettanimation (skeletal animation) nutzt die Knochen des Modells, um dessen Vertices zu verformen. Die Morph-Ziel-Animation (morph target animation), auch als Blend-Shape-Animation bekannt, verändert die Form des Modells, indem sie Gewichtungen für alternative Vertex-Positionen animiert.

Einzelheiten dazu, wie du 3D-Daten für die Animation in ein Modell importierst, findest du in der [Modelldokumentation](/manuals/model).

  ![Blender-Animation](images/animation/blender_animation.png)
  ![Wackelanimation in einer Schleife](images/animation/suzanne.gif)


## Animationen abspielen {#playing-animations}

Modelle animierst du mit der Funktion [`model.play_anim()`](/ref/model#model.play_anim). Ohne die Option für eine Ebene wird die Animation auf der Basisebene abgespielt:

```lua
function init(self)
    -- Start the "wiggle" animation back and forth on #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold unterstützt derzeit nur vorab berechnete Skelettanimationen. Skelettanimationen müssen in jedem Schlüsselbild (keyframe) für jeden animierten Knochen Matrizen enthalten, anstelle separater Schlüssel für Position, Drehung und Skalierung.

Animationen werden außerdem linear interpoliert. Wenn du eine komplexere Kurveninterpolation verwendest, müssen die Animationen beim Export vorab berechnet werden.
:::

### Morph-Ziele {#morph-targets}

Morph-Ziele (morph targets) sind alternative Formen desselben Meshes. Jedes Ziel speichert Differenzen für Position, Normale und Tangente und besitzt eine Mischgewichtung, die steuert, wie stark diese Form angewendet wird. Eine Gewichtung von `0` bedeutet, dass das Ziel keine Auswirkung hat, während eine Gewichtung von `1` die vollständige Zielform anwendet. Werte außerhalb dieses Bereichs können ebenfalls für überzeichnete Effekte nützlich sein, wenn der Shader und das Asset dafür ausgelegt sind.

Defold importiert Morph-Ziele und anfängliche Morph-Gewichtungen aus glTF-Modelldaten. glTF-Animationen, die Morph-Gewichtungen animieren, werden in den Animationssatz des Modells importiert und können genau wie Skelettanimationen mit [`model.play_anim()`](/ref/model#model.play_anim) abgespielt werden:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Morph-Ziel-Daten lassen sich allein oder zusammen mit einer Skelettanimation verwenden. Die Basisebene animiert die Gewichte der Morph-Ziele. [Zusätzliche Animationsebenen](#playing-multiple-animations) wirken nur auf das Skelett und ignorieren die Spuren für diese Gewichte. Separate Morph-Ziel-Clips lassen sich daher nicht auf zusätzlichen Ebenen abspielen. Du kannst einen Morph-Ziel-Clip auf der Basisebene und zugleich Skelettanimationen auf zusätzlichen Ebenen abspielen. Hat ein Modell Animationsdaten, aber kein Skelett, werden ausschließlich Morph-Ziel-Animationsdaten verwendet. Zusätzliche Ebenen stehen dann nicht zur Verfügung.

Du kannst die Wiedergabe einer Skelettanimation dennoch mit Änderungen an Morph-Zielen aus anderen Quellen kombinieren, beispielsweise indem du die Gewichtungen der Morph-Ziele per Skript mit `model.set_blend_weights()` festlegst.

Du kannst die Gewichtungen der Morph-Ziele auch per Skript auslesen und überschreiben. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) gibt die aktuellen Gewichtungen für das erste Mesh im Modell zurück, das Morph-Ziele besitzt. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) überschreibt die Werte per Skript für jedes durch Morph-Ziele verformte Mesh im Modell:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

Die Gewichtungstabelle verwendet bei eins beginnende Lua-Indizes in derselben Reihenfolge wie die Morph-Ziele im Mesh. Zusätzliche Werte werden ignoriert. Bei Meshes mit mehr Morph-Zielen als Einträgen in der Tabelle werden fehlende Werte als null behandelt. Die Überschreibung per Skript wird in jedem Frame nach der Animation angewendet, bis sie aufgehoben wird:

```lua
model.set_blend_weights("#model")     -- clear the override
model.set_blend_weights("#model", nil) -- also clears the override
```

### Shader-Unterstützung {#shader-support}

Um Morph-Ziele zu rendern, muss der Vertex-Shader des Modellmaterials die erzeugte Textur `morph_targets` abtasten und die gewichteten Differenzen auf die Vertex-Daten anwenden. Die Morph-Ziel-Textur ist eine 2D-Array-Textur, in der jedes Morph-Ziel drei Array-Ebenen verwendet: die Differenz für die Position, die Normale und die Tangente.

Die Engine stellt die aktuellen Morph-Gewichtungen über eine Vertex-Shader-Uniform namens `morph_targets_weights` bereit. Jeder `vec4` speichert vier Gewichtungen, sodass `morph_targets_weights[2]` Platz für acht Morph-Ziele bietet.

Das folgende Beispiel zeigt die relevanten Teile des Vertex-Shaders für ein Modellmaterial ohne Instancing:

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

Die Umschließung mit `#ifndef EDITOR` ist erforderlich, da der Editor noch keine Vorschau von Modellanimationen unterstützt und die erzeugten Morph-Ziel-Texturdaten deshalb nur zur Laufzeit verfügbar sind. Vergrößere das Array `morph_targets_weights` und füge weitere Aufrufe von `apply_morph_target()` hinzu, wenn das Mesh mehr Morph-Ziele besitzt.

::: important
Das obige Shader-Beispiel verwendet `textureSize()` und funktioniert nicht mit OpenGL ES 2.0.
:::

### Die Knochenhierarchie {#the-bone-hierarchy}

Die Knochen im Skelett des Modells werden intern als Spielobjekte (game objects) dargestellt.

Du kannst den Instanzbezeichner des Knochen-Spielobjekts zur Laufzeit abrufen. Die Funktion [`model.get_go()`](/ref/model#model.get_go) gibt den Bezeichner des Spielobjekts für den angegebenen Knochen zurück.

```lua
-- Get the middle bone go of our wiggler model
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Now do something useful with the game object...
```

### Cursor-Animation

Neben der Möglichkeit, eine Modellanimation mit `model.play_anim()` voranzutreiben, stellen *Modellkomponenten* eine Eigenschaft `cursor` bereit, die du mit `go.animate()` verändern kannst (mehr über [Eigenschaftsanimationen](/manuals/property-animation)):

```lua
-- Set the animation on #model but don't start it
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Set the cursor to the beginning of the animation
go.set("#model", "cursor", 0)
-- Tween the cursor between 0 and 1 pingpong with in-out quad easing.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Mehrere Animationen abspielen {#playing-multiple-animations}

Mit Animationsebenen kann ein Modell mehrere Skelettanimationen gleichzeitig abspielen. Eine Figur kann beispielsweise auf der Basisebene laufen und auf einer auf den Oberkörper beschränkten Ebene winken. Jede Ebene hat eine eigene Animation, Wiedergabeposition, Wiedergabegeschwindigkeit und einen eigenen Abschluss-Callback.

Erstelle mit [`model.animation_layer()`](/ref/model#model.animation_layer) eine Ebenendefinition und übergib ihr numerisches Handle in der Option `layer` an `model.play_anim()`. Das Erstellen der Definition startet weder die Wiedergabe noch verbindet es die Ebene mit einem Modell.

Im folgenden Beispiel enthält der Animationssatz des Modells `run` und `wave`, und sein Skelett besitzt einen Knochen namens `spine`. Ersetze die Namen durch die aus deinen Assets:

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

### Ebenendefinitionen und Knochenmasken {#layer-definitions-and-bone-masks}

Der Name einer Ebene kann eine Zeichenfolge oder ein Hash sein. Die an `model.animation_layer()` übergebenen Optionen bestimmen, wie die Ebene die Pose beeinflusst:

| Option | Beschreibung |
|---|---|
| `order` | Erforderliche positive Ganzzahl. Zuerst wird die Basisebene ausgewertet, danach die zusätzlichen Ebenen in aufsteigender Reihenfolge. |
| `weight` | Einfluss von `0` bis `1`, standardmäßig `1`. Mit einem Gewicht von `0` bleibt die Pose unverändert. Die Animation wird trotzdem abgespielt und kann regulär enden. |
| `bones` | Optionales Array mit Knochennamen als Zeichenfolgen oder Hashes. Jeder aufgeführte Knochen und alle seine Nachfahren sind enthalten. Lasse die Option weg oder verwende ein leeres Array, um alle Knochen einzubeziehen. |

Für die Ebenen eines Modells müssen sowohl die Namen als auch die Reihenfolgenwerte jeweils eindeutig sein. Die angegebenen Knochen müssen im Skelett des Modells existieren. Spielst du eine andere Animation mit demselben Handle ab, ersetzt sie die Wiedergabe auf dieser Ebene. Erstellst du jedoch eine andere Definition mit einem bereits verwendeten Namen oder Reihenfolgenwert und spielst sie auf demselben Modell ab, wird ein Fehler ausgelöst.

Die Knochenmaske wählt lokale Knochentransformationen aus. Ein ausgewählter Knochen erbt weiterhin die Bewegung seiner übergeordneten Knochen, selbst wenn eine andere Ebene diese animiert. Fehlen in der Animation einer Ebene Kanäle innerhalb der Maske, werden dafür die Transformationen der Ruhepose des Skeletts verwendet.

Eine Ebene mischt ihre Pose mit dem Ergebnis der darunterliegenden Ebenen. Bei einem Gewicht von `1` überschreibt sie die ausgewählten Knochen vollständig. Bei einem geringeren Gewicht wird zwischen der darunterliegenden Pose und der Pose dieser Ebene interpoliert. Die Gewichte werden nicht über Ebenen hinweg normiert, und Animationsversätze werden nicht addiert. Wo sich Masken überschneiden, können spätere Ebenen frühere überschreiben.

Definitionen sind unveränderlich. Änderungen an der Optionstabelle nach dem Erstellen wirken sich nicht auf die Ebene aus. Du kannst dasselbe Handle für mehrere Modelle verwenden, auch mit unterschiedlichen Skeletten, sofern alle ausgewählten Knochennamen in jedem Skelett vorkommen. Jedes Modell verwaltet seinen eigenen Wiedergabezustand. Das Abspielen, Verschieben der Wiedergabeposition oder Abbrechen der Ebene bei einem Modell wirkt sich daher nicht auf die übrigen Modelle aus. Behalte gemeinsam genutzte Definitionen, bis kein Code ihre Handles mehr benötigt.

### Überblendung und Abschluss {#blending-and-completion}

Wird eine Ebene erstmals abgespielt, blendet `blend_duration` ihren Einfluss von null bis zum eingestellten Gewicht ein. Spielst du auf derselben Ebene eine weitere Animation ab, bestimmt `blend_duration` die Überblendung zwischen den Clips dieser Ebene. Das Ersetzen eines Clips startet das anfängliche Einblenden der Ebene nicht erneut. Die Basisanimation und die übrigen Ebenen werden unabhängig davon weiter abgespielt.

Spielst du eine Animation ohne die Option `layer` ab, ändert sich nur die Basisanimation. Zusätzliche Ebenen bleiben erhalten.

Endet eine einmalig abgespielte Animation, behält die Ebene ihre letzte Pose, bis du auf ihr eine weitere Animation abspielst oder sie abbrichst. Der Abschluss entfernt die Ebene nicht automatisch. Im Beispiel oben bricht der Abschluss-Callback die Ebene mit der Winkbewegung ab, sodass die Laufanimation wieder sichtbar wird. Die Felder der Abschlussnachricht sind unter [Callbacks beim Abschluss](#completion-callbacks) beschrieben.

### Wiedergabe einer Ebene abfragen und ändern {#reading-and-changing-layer-playback}

Verwende den **Namens-Hash** der Ebene in den Optionen für `go.get()` und `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` ist schreibgeschützt. `cursor` ist auf den Bereich `0` bis `1` normiert. `playback_rate` ist ein Geschwindigkeitsfaktor. Negative Werte werden auf `0` begrenzt. Diese Eigenschaften beschreiben die Wiedergabe auf dem Zielmodell. Die gemeinsam genutzte Ebenendefinition bleibt unverändert. Während einer Überblendung beziehen sie sich auf die neu einsetzende Animation.

Lasse die Optionen weg, um auf die Basisanimation zuzugreifen. Für den Eigenschaftszugriff verwendest du den Ebenennamen, für `model.play_anim()` und `model.cancel()` das numerische Handle. Ein Handle ist kein gültiger Eigenschaftsschlüssel. Die Ebene muss mit dem Zielmodell verbunden sein, bevor du auf ihre Eigenschaften zugreifst. Bei einer unbekannten oder abgebrochenen Ebene wird ein Fehler ausgelöst.

### Ebenen abbrechen und freigeben {#cancelling-and-destroying-layers}

Brich eine einzelne Ebene über ihr Handle ab:

```lua
model.cancel("#model", { layer = self.upper_body })
```

Bei der nächsten Aktualisierung der Pose entfällt der Beitrag dieser Ebene. Die Basisebene und die übrigen Ebenen werden wieder sichtbar. Der Abschluss-Callback wird nicht aufgerufen. Das Handle bleibt gültig. Du kannst es verwenden, um die Ebene erneut abzuspielen. Das Abbrechen einer gültigen Ebene, die nicht mit dem Modell verbunden ist, hat keine Wirkung.

Rufe `model.cancel("#model")` ohne Ebene auf, um alle Animationen dieses Modells abzubrechen, die Basispose einzufrieren und alle zusätzlichen Ebenen zu entfernen.

Gib eine nicht mehr benötigte Definition mit [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer) frei. Soll ihr Beitrag bei der nächsten Aktualisierung der Pose verschwinden, brich die Ebene vor dem Freigeben des Handles ab:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Beim Freigeben wird das Handle ungültig, auch für weitere Aufrufe zum Abspielen, Abbrechen oder Freigeben. Die laufende Wiedergabe auf den Modellen endet dadurch nicht. Solange die Ebene mit einem Modell verbunden ist, behält es die Definition bei, auch wenn die Ebene die Endpose einer abgeschlossenen Animation hält. Der Eigenschaftszugriff über den Namen bleibt so lange möglich. Nach dem Freigeben des Handles kannst du verbleibende Ebenen mit `model.cancel()` ohne Ebenenangabe entfernen oder das zugehörige Modell löschen oder neu laden.

Weder das Verwerfen des numerischen Handles noch die Garbage Collection von Lua gibt die Definition frei. Gib sie ausdrücklich frei, wie in der Funktion `final()` des ersten Beispiels. Nicht ausdrücklich freigegebene Definitionen werden bei der Finalisierung ihres Skriptkontexts freigegeben.

## Callbacks beim Abschluss {#completion-callbacks}

Die Funktion `model.play_anim()` akzeptiert als letztes Argument einen optionalen Lua-Callback. Dieser wird aufgerufen, wenn eine einmalig abgespielte Animation endet. Bei Schleifenanimationen wird er nicht aufgerufen. Auch wenn du die Animation mit `model.cancel()` abbrichst oder sie auf derselben Ebene durch eine andere ersetzt, wird der bisherige Callback nicht aufgerufen. Du kannst damit beim Abschluss einer Animation Ereignisse auslösen oder Animationen nacheinander abspielen.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Done animating
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Der Callback erhält eine Nachricht vom Typ [`model_animation_done`](/ref/model#model_animation_done) mit `animation_id` und `playback`. Bei zusätzlichen Ebenen enthält `message.layer` den Namens-Hash der Ebene. So kannst du denselben Clip auf verschiedenen Ebenen unterscheiden. Bei der Basisanimation fehlt `message.layer` (`nil`).

Wenn du den Callback weglässt, wird die Nachricht an das Skript gesendet, das die Animation gestartet hat. Du kannst sie in `on_message()` verarbeiten:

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

## Wiedergabemodi {#playback-modes}

Animationen können entweder einmalig oder in einer Schleife abgespielt werden. Der Wiedergabemodus bestimmt, wie die Animation abgespielt wird:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
