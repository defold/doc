---
title: Manual de animación de modelos 3D en Defold
brief: Este manual describe cómo usar animaciones de modelos 3D en Defold.
---

# Animación de modelos 3D

Los componentes Model pueden reproducir animaciones esqueléticas y animaciones de morph targets importadas desde archivos glTF. La animación esquelética usa los huesos del modelo para aplicar deformación a los vértices del modelo. La animación de morph targets, también conocida como animación blend shape, cambia la forma del modelo animando pesos para posiciones alternativas de vértices.

Para obtener detalles sobre cómo importar datos 3D en un Model para animación, consulta la [documentación de Model](/manuals/model).

  ![Animación de Blender](images/animation/blender_animation.png)
  ![Bucle wiggle](images/animation/suzanne.gif)


## Reproducir animaciones

Los modelos se animan con la función [`model.play_anim()`](/ref/model#model.play_anim). Si omites la opción de capa, la animación se reproduce en la capa base:

```lua
function init(self)
    -- Inicia la animación "wiggle" de ida y vuelta en #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Actualmente Defold solo admite animaciones esqueléticas horneadas. Las animaciones esqueléticas deben tener matrices para cada hueso animado en cada keyframe, y no posición, rotación y escala como claves separadas.

Las animaciones también se interpolan linealmente. Si usas una interpolación de curvas más avanzada, las animaciones deben prehornearse desde el exportador.
:::

### Morph targets

Los morph targets son formas alternativas para la misma malla. Cada uno almacena deltas de posición, normal y tangente, y cada uno tiene un peso de mezcla que controla cuánto se aplica de esa forma. Un peso de `0` significa que el morph target no tiene efecto, mientras que un peso de `1` aplica la forma completa del morph target. Los valores fuera de ese rango también pueden ser útiles para efectos exagerados si el shader y el asset están preparados para ello.

Defold importa morph targets y pesos de morph iniciales desde los datos de modelo glTF. Las animaciones glTF que animan pesos de morph se importan en el Animation Set del modelo y pueden reproducirse con [`model.play_anim()`](/ref/model#model.play_anim), igual que las animaciones esqueléticas:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Puedes usar los datos de morph targets por sí solos o junto con la animación esquelética. La capa base anima los pesos de los morph targets. Las [capas de animación adicionales](#playing-multiple-animations) solo afectan al esqueleto e ignoran las pistas de pesos de morph targets, por lo que no se pueden reproducir clips de morph targets independientes en esas capas. Puedes reproducir un clip de morph targets en la capa base mientras se reproducen clips esqueléticos en las capas adicionales. Si un modelo tiene datos de animación pero carece de esqueleto, solo se usan los datos de animación de morph targets y las capas adicionales no están disponibles.

Aun así, puedes combinar la reproducción de animaciones esqueléticas con cambios de morph targets que vengan de otras fuentes, por ejemplo, definiendo pesos de morph targets desde script con `model.set_blend_weights()`.

También puedes leer y sobrescribir pesos de morph targets desde script. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) devuelve los pesos actuales de la primera malla del modelo que tenga morph targets. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) aplica una sobrescritura desde script a cada malla con morph targets del modelo:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

La tabla de pesos usa índices Lua basados en uno, en el mismo orden que los morph targets de la malla. Los valores extra se ignoran, y los valores que falten se tratan como cero en mallas con más morph targets de los que contiene la tabla. La sobrescritura desde script se aplica después de la animación en cada frame hasta que se borra:

```lua
model.set_blend_weights("#model")     -- borra la sobrescritura
model.set_blend_weights("#model", nil) -- también borra la sobrescritura
```

### Soporte de shader

Para renderizar morph targets, el vertex shader del material del modelo necesita muestrear la textura generada `morph_targets` y aplicar los deltas ponderados a los datos de vértice. La textura de morph targets es una textura array 2D donde cada morph target usa tres capas del array: delta de posición, delta de normal y delta de tangente.

El motor proporciona los pesos de morph actuales al vertex shader mediante un uniform llamado `morph_targets_weights`. Cada `vec4` almacena cuatro pesos, por lo que `morph_targets_weights[2]` tiene espacio para ocho morph targets.

El siguiente ejemplo muestra las partes relevantes del vertex shader para un material de modelo no instanciado:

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

El bloque `#ifndef EDITOR` es necesario porque la previsualización de animación de modelos aún no está disponible en el editor, por lo que los datos de textura de morph targets generados solo están disponibles en runtime. Aumenta el tamaño del array `morph_targets_weights` y agrega más llamadas a `apply_morph_target()` si la malla tiene más morph targets.

::: important
El ejemplo de shader anterior usa `textureSize()` y no funciona en OpenGL ES 2.0.
:::

### La jerarquía de huesos

Los huesos del esqueleto del Model se representan internamente como objetos de juego.

Puedes recuperar en runtime el id de instancia del objeto de juego del hueso. La función [`model.get_go()`](/ref/model#model.get_go) devuelve el id del objeto de juego para el hueso especificado.

```lua
-- Obtiene el objeto de juego del hueso central de nuestro modelo wiggler
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Ahora haz algo útil con el objeto de juego...
```

### Animación con cursor

Además de usar `model.play_anim()` para avanzar una animación de modelo, los componentes *Model* exponen una propiedad `cursor` que se puede manipular con `go.animate()` (más sobre [animaciones de propiedades](/manuals/property-animation)):

```lua
-- Define la animación en #model pero no la inicia
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Define el cursor al inicio de la animación
go.set("#model", "cursor", 0)
-- Interpola el cursor entre 0 y 1 en ping-pong con easing quad de entrada-salida.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Reproducir varias animaciones {#playing-multiple-animations}

Las capas de animación permiten reproducir varias animaciones esqueléticas a la vez en un modelo. Por ejemplo, un personaje puede correr en la capa base mientras saluda en una capa que afecta al torso. Cada capa tiene su propia animación, cursor, velocidad de reproducción y callback de finalización.

Crea una definición de capa con [`model.animation_layer()`](/ref/model#model.animation_layer) y pasa su identificador numérico en la opción `layer` de `model.play_anim()`. Crear la definición no inicia la reproducción ni asocia la capa a un modelo.

Este ejemplo supone que el conjunto de animaciones del modelo contiene `run` y `wave`, y que su esqueleto tiene un hueso llamado `spine`. Sustituye estos nombres por los de tus recursos:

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

### Definiciones de capa y máscaras de huesos {#layer-definitions-and-bone-masks}

El nombre de la capa puede ser una cadena o un hash. Las opciones que pasas a `model.animation_layer()` describen cómo afecta la capa a la pose:

| Opción | Descripción |
|---|---|
| `order` | Entero positivo obligatorio. Primero se evalúa la capa base y después las capas adicionales en orden ascendente. |
| `weight` | Influencia de `0` a `1`. El valor predeterminado es `1`. Con un peso de `0` la pose no cambia, pero la reproducción continúa y la animación puede finalizar. |
| `bones` | Array opcional de nombres de huesos, como cadenas o hashes. Incluye cada hueso de la lista y todos sus descendientes. Omite la opción o usa un array vacío para afectar a todos los huesos. |

Entre las capas asociadas al mismo modelo, no se puede repetir el nombre ni el orden. Los nombres de los huesos deben existir en el esqueleto del modelo. Reproducir otra animación con el mismo identificador sustituye la reproducción en esa capa. Si creas otra definición con un nombre u orden que ya se usa e intentas reproducirla en el mismo modelo, se produce un error.

La máscara de huesos selecciona las transformaciones locales de los huesos. Un hueso seleccionado sigue heredando el movimiento de sus antecesores aunque estos se animen en otra capa. Dentro de la máscara, los canales que faltan en la animación de la capa usan las transformaciones de reposo del esqueleto.

Cada capa mezcla su pose con el resultado de las capas inferiores. Con un peso de `1`, reemplaza por completo la pose de los huesos seleccionados. Un peso menor mezcla la pose subyacente con la pose de la capa. Los pesos no se normalizan entre capas y los desplazamientos de animación de distintas capas no se suman. Las capas posteriores pueden sustituir el resultado de las anteriores allí donde se solapen sus máscaras.

Las definiciones son inmutables: modificar la tabla de opciones tras crearla no afecta a la capa. Puedes reutilizar un identificador en varios modelos, incluso si tienen esqueletos distintos, siempre que los nombres de los huesos seleccionados existan en todos. Cada modelo conserva su propio estado de reproducción. Reproducir la capa, cambiar su cursor o cancelarla en un modelo no afecta a los demás. Conserva las definiciones compartidas mientras quede código que use sus identificadores.

### Mezcla y finalización {#blending-and-completion}

Al empezar a reproducir una capa, `blend_duration` hace que su influencia pase gradualmente de cero al peso configurado. Cuando reproduces otra animación en la misma capa, `blend_duration` controla la transición entre los clips. Reemplazar un clip no reinicia la entrada gradual inicial de la capa. La animación base y las demás capas siguen reproduciéndose de forma independiente.

Reproducir una animación sin la opción `layer` solo cambia la animación base. Las capas adicionales permanecen activas.

Cuando una animación que se reproduce una sola vez termina, la capa conserva su pose final hasta que la canceles o reproduzcas otra animación en ella. La finalización por sí sola no elimina la capa. En el ejemplo anterior, el callback cancela la capa del saludo para que el movimiento de carrera vuelva a ser visible. Consulta los campos del mensaje en [Callbacks de finalización](#completion-callbacks).

### Consultar y modificar la reproducción de una capa {#reading-and-changing-layer-playback}

Usa el **hash del nombre** de la capa en las opciones de `go.get()` y `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` es de solo lectura. El `cursor` está normalizado de `0` a `1` y `playback_rate` es un multiplicador de velocidad. Si estableces una velocidad negativa, se ajusta a `0`. Estas propiedades describen la reproducción en el modelo concreto, independientemente de la definición compartida. Durante una transición, se refieren a la animación entrante.

Omite las opciones para acceder a la animación base. Para consultar propiedades se usa el nombre de la capa, mientras que `model.play_anim()` y `model.cancel()` usan el identificador numérico. Este identificador no es una clave de propiedad válida. Antes de acceder a sus propiedades, la capa debe estar asociada al modelo. Una capa desconocida o cancelada produce un error.

### Cancelar y destruir capas {#cancelling-and-destroying-layers}

Para cancelar una sola capa, usa su identificador:

```lua
model.cancel("#model", { layer = self.upper_body })
```

La contribución de la capa desaparece en la siguiente actualización de la pose y quedan visibles la base y las capas restantes. No se invoca su callback de finalización. El identificador sigue siendo válido para volver a reproducirla. Cancelar una capa válida que no está asociada al modelo no tiene efecto.

Llama a `model.cancel("#model")` sin especificar una capa para cancelar todas las animaciones del modelo, congelar la pose base y eliminar todas las capas adicionales.

Cuando ya no necesites una definición, libérala con [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Para retirar su contribución en la siguiente actualización de la pose, cancela la capa antes de destruir el identificador:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Al destruir un identificador, queda invalidado también para las siguientes llamadas de reproducción, cancelación o destrucción. La reproducción que ya se encuentre en curso continúa: los modelos conservan la definición mientras tengan la capa asociada, incluso cuando esta mantiene una pose final. Las propiedades siguen siendo accesibles por nombre mientras la capa esté asociada. Después de destruir el identificador, puedes eliminar las capas que quedan con `model.cancel()` sin especificar una capa, o destruyendo o volviendo a cargar el modelo.

Descartar el identificador numérico o ejecutar el recolector de basura de Lua no libera la definición. Destrúyela explícitamente, como en la función `final()` del primer ejemplo. Las definiciones que queden se liberan cuando finaliza el contexto del script.

## Callbacks de finalización {#completion-callbacks}

La función `model.play_anim()` admite como último argumento un callback de Lua opcional. Se invoca al terminar una animación de una sola reproducción. Las animaciones en bucle no lo invocan. Si cancelas una animación con `model.cancel()` o la sustituyes por otra en la misma capa, el callback anterior tampoco se invoca. Usa el callback para desencadenar eventos cuando termine una animación o para encadenar varias animaciones.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Animación finalizada
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

El callback recibe un mensaje [`model_animation_done`](/ref/model#model_animation_done) con `animation_id` y `playback`. En una capa adicional, `message.layer` contiene el hash del nombre de la capa, por lo que puedes distinguir el mismo clip si se reproduce en capas distintas. En la animación base, `message.layer` está ausente (`nil`).

Si omites el callback, el mensaje se envía al script que inició la animación, donde puedes procesarlo en `on_message()`:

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

## Modos de reproducción

Las animaciones se pueden reproducir una vez o en bucle. La forma en que se reproduce la animación la determina el modo de reproducción:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
