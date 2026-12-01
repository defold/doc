---
title: Componentes de texto Label en Defold
brief: Este manual explica cómo usar componentes Label para mostrar texto con objetos de juego en el mundo del juego.
---

# Label

Un componente *Label* renderiza una porción de texto en pantalla, en el espacio del juego. Por defecto se ordena y dibuja junto con todos los gráficos de sprites y tiles. El componente tiene un conjunto de propiedades que controla cómo se renderiza el texto. La GUI de Defold permite usar texto, pero puede ser complicado colocar elementos GUI en el mundo del juego. Los componentes Label facilitan esto.

## Crear un label {#creating-a-label}

Para crear un componente Label, haz <kbd>click derecho</kbd> en el objeto de juego y selecciona <kbd>Add Component ▸ Label</kbd>.

![Add label](images/label/add_label.png)

(Si quieres instanciar varios labels desde la misma plantilla, también puedes crear un nuevo archivo de componente Label: haz <kbd>click derecho</kbd> en una carpeta en el navegador *Assets* y selecciona <kbd>New... ▸ Label</kbd>, luego añade el archivo como componente a cualquier objeto de juego)

![New label](images/label/label.png)

Define la propiedad *Font* con la fuente que quieres usar y asegúrate de definir la propiedad *Material* con un material que coincida con el tipo de fuente:

![Font and material](images/label/font_material.png)

## Fuentes vectoriales y emoji a color {#vector-fonts-and-color-emoji}

Para usar una fuente Vector, sigue la [configuración de fuentes vectoriales](/manuals/font/#vector-fonts), asigna el recurso `.font` a la propiedad *Font* del Label y establece su *Material* en `/builtins/fonts/label-vector.material`. Usa *Font Size* para controlar el tamaño mostrado.

Para emoji a color, completa también la [configuración de la fuente alternativa COLRv1 y su inclusión en el bundle](/manuals/font/#color-emoji). El ejemplo siguiente supone que hay un Label con id `label` y un script en el mismo objeto de juego. Deja el *Text* del Label vacío para mostrar el saludo solo cuando sus glifos estén listos:

```lua
function init(self)
    local text = "Hello 😀 🍎 🚀"
    local font_resource = go.get("#label", "font")
    -- Agrega la fuente alternativa una sola vez para este recurso de fuente compartido.
    font.add_font(font_resource, "/fonts/NotoColorEmoji-Regular.ttf")
    font.prewarm_text(font_resource, text, function(self, request_id, result, err)
        if result then
            go.set("#label", "text", text)
        else
            print("Could not prepare label text:", err)
        end
    end)
end
```

Las letras normales usan la fuente original y los emoji usan la fuente a color agregada. Si otros Label o nodos de texto GUI comparten este recurso de fuente, inicializa la alternativa en un solo lugar y reutilízala.

## Propiedades de Label {#label-properties}

Además de las propiedades *Id*, *Position*, *Rotation* y *Scale*, existen las siguientes propiedades específicas del componente:

*Text*
: El contenido de texto del label.

*Size*
: El tamaño del cuadro delimitador del texto. Si *Line Break* está activado, el ancho especifica en qué punto debe dividirse el texto.

*Color*
: El color del texto.

*Outline*
: El color del contorno.

*Shadow*
: El color de la sombra.

::: sidenote
Ten en cuenta que el material predeterminado tiene desactivado el renderizado de sombras por razones de rendimiento.
:::

*Leading*
: Un número de escala para el interlineado. Un valor de 0 no produce interlineado. El valor predeterminado es 1.

*Tracking*
: Un número de escala para el espaciado entre letras. El valor predeterminado es 0.

*Pivot*
: El pivote del texto. Úsalo para cambiar la alineación del texto (ver abajo).

*Blend Mode*
: El modo de mezcla que se usa al renderizar el label.

*Line Break*
: Si lo activas, Defold distribuye el texto en varias líneas cuando supera el espacio disponible. Por defecto, usa el ancho de la propiedad *Size* o la longitud del arco si el texto sigue [un arco o una curva](#text-on-an-arc-or-curve).

*Arc Radius* y *Arc Angle*
: Usa estas propiedades para distribuir el texto a lo largo de un arco circular. Si estableces Arc Angle en `0`, Defold coloca el texto en un cuadro recto convencional.

*Font*
: El recurso de fuente que se usa para este label.

*Material*
: El material que se usará para renderizar esta etiqueta. Selecciona un material que corresponda al modo o tipo de la fuente (Bitmap, SDF, Vector o BMFont). Consulta [Materiales de fuentes](/manuals/font/#font-materials) para conocer los materiales Label integrados correspondientes.

### Modos de mezcla {#blend-modes}
:[blend-modes](../shared/blend-modes.md)

### Pivote y alineación {#pivot-and-alignment}

Al definir la propiedad *Pivot*, puedes cambiar el modo de alineación del texto.

*Center*
: Si el pivote está definido como `Center`, `North` o `South`, el texto queda alineado al centro.

*Left*
: Si el pivote está definido como cualquiera de los modos `West`, el texto queda alineado a la izquierda.

*Right*
: Si el pivote está definido como cualquiera de los modos `East`, el texto queda alineado a la derecha.

![Text alignment](images/label/align.png)

## Texto sobre un arco o una curva {#text-on-an-arc-or-curve}

Puedes disponer texto sobre un círculo o una curva de Bézier 3D definida mediante un script con etiquetas y [nodos de texto GUI](/manuals/gui-text/#text-on-an-arc-or-curve). El texto curvo también admite la composición tipográfica, el formato de texto enriquecido y los saltos de línea.

Para usar un círculo, establece **Arc Radius** y **Arc Angle** en el editor o usa las propiedades `arc_radius` y `arc_angle` en tiempo de ejecución. El origen de la etiqueta es el centro del círculo y el radio con signo sitúa la primera línea base en unidades locales. El ángulo se expresa en grados, desde `0` (disposición normal) hasta `360` (círculo completo). Cuando **Line Break** está activado, la longitud del arco determina dónde se ajustan las líneas. El arco activo tiene prioridad sobre **Size**.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

Para usar un trazado personalizado, pasa al menos dos puntos de control ordenados a [`label.set_curve()`](/ref/label/#label.set_curve). Cada punto tiene una `position` local. Los vectores opcionales `in_handle` y `out_handle` son desplazamientos respecto a ese punto. El vector `up` del primer punto determina la orientación inicial del texto. Los puntos también pueden especificar `roll_degrees` y una escala uniforme, `scale`.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

La curva tiene prioridad sobre el arco y **Size**. Si **Line Break** está activado, la longitud del trazado determina los saltos de línea. Cada línea sigue la misma curva con su propio desplazamiento de línea base. El texto que rebasa un extremo abierto continúa por la tangente de ese extremo. Pasa `{ closed = true }` como tercer argumento para cerrar la curva. Usa `label.set_curve("#label", nil)` para volver a la disposición en arco o en un cuadro de texto.

## Manipulación en runtime {#runtime-manipulation}

Puedes manipular labels en runtime obteniendo y definiendo el texto del label, así como sus distintas propiedades.

`text`
: El contenido de texto de la etiqueta (`string`). Disponible mediante `go.get()` y `go.set()`.

`color`
: El color del label (`vector4`)

`outline`
: El color del contorno del label (`vector4`)

`shadow`
: El color de la sombra del label (`vector4`)

`scale`
: La escala del label, ya sea un `number` para escalado uniforme o un `vector3` para escalado individual a lo largo de cada eje.

`size`
: El tamaño del label (`vector3`)

```lua
function init(self)
    -- Establece el texto del componente "my_label" del mismo objeto de juego
    -- que este script.
    go.set("#my_label", "text", "New text")
    local text = go.get("#my_label", "text")
    print(text) -- New text
end
```

::: sidenote
`label.set_text()` y `label.get_text()` están obsoletas en favor de la propiedad `text`. Las funciones antiguas siguen disponibles por compatibilidad. El setter antiguo encola un mensaje, mientras que `go.set()` actualiza el texto inmediatamente.
:::

```lua
function init(self)
    -- Define el color del componente "my_label" en el mismo objeto de juego
    -- que este script. El color es un valor RGBA almacenado en un vector4.
    local grey = vmath.vector4(0.5, 0.5, 0.5, 1.0)
    go.set("#my_label", "color", grey)

    -- ...y elimina el contorno definiendo su alfa como 0...
    go.set("#my_label", "outline.w", 0)

    -- ...y escálalo x2 a lo largo del eje x.
    local scale_x = go.get("#my_label", "scale.x")
    go.set("#my_label", "scale.x", scale_x * 2)
end
```

## Configuración del proyecto {#project-configuration}

El archivo *game.project* tiene algunas [configuraciones del proyecto](/manuals/project-settings#label) relacionadas con labels.
