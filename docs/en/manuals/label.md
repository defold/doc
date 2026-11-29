---
title: Label text components in Defold
brief: This manual explains how to use label components to use text with game objects in the game world.
---

# Label

A *Label* component renders a piece of text on screen, in game space. By default it is sorted and drawn with all sprite and tile graphics. The component has a set of properties that governs how the text is rendered. Defold's GUI supports text but it can be tricky to place GUI elements in the game world. Labels make this easier.

## Creating a label

To create a Label component, <kbd>right click</kbd> the game object and selecting <kbd>Add Component ▸ Label</kbd>.

![Add label](images/label/add_label.png)

(If you want to instantiate several labels from the same template you can alternatively make a new label component file: <kbd>right click</kbd> a folder in the *Assets* browser and select <kbd>New... ▸ Label</kbd>, then add the file as component to any game objects)

![New label](images/label/label.png)

Set the *Font* property to the font you want to use and make sure to set the *Material* property to a material that matches the font type:

![Font and material](images/label/font_material.png)

## Vector fonts and color emoji

To use a Vector font, follow the [Vector font setup](/manuals/font/#vector-fonts), assign the `.font` resource to the Label's *Font* property, and set the Label's *Material* to `/builtins/fonts/label-vector.material`. Use *Font Size* to control the displayed size.

For color emoji, also complete the [COLRv1 fallback and bundling setup](/manuals/font/#color-emoji). The example below assumes a Label with the id `label` and a script on the same game object. Leave the Label's *Text* empty to display the greeting only after its glyphs are ready:

```lua
function init(self)
    local text = "Hello 😀 🍎 🚀"
    local font_resource = go.get("#label", "font")
    -- Add the fallback once for this shared font resource.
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

The ordinary letters use the original font, and the emoji use the added color font. If other Labels or GUI text nodes share this font resource, initialize the fallback in one place and reuse it.

## Label properties

Apart from the properties *Id*, *Position*, *Rotation* and *Scale* the following component specific properties exist:

*Text*
: The text content of the label.

*Size*
: The size of the text bounding box. If *Line Break* is set the width specifies at what point the text should break.

*Color*
: The color of the text.

*Outline*
: The color of the outline.

*Shadow*
: The color of the shadow.

::: sidenote
Note that the default material has shadow rendering disabled for performance reasons.
:::

*Leading*
: A scaling number for the line spacing. A value of 0 gives no line spacing. Defaults to 1.

*Tracking*
: A scaling number for the letter spacing. Defaults to 0.

*Pivot*
: The pivot of the text. Use this to change text alignment (see below).

*Blend Mode*
: The blend mode to use when rendering the label.

*Line Break*
: When you enable this, Defold wraps your text onto multiple lines if it is wider than the available space. By default, Defold uses the width from the *Size* property, or the length of the arc if you are laying out text on [an arc or curve](#text-on-an-arc-or-curve)

*Arc Radius* and *Arc Angle*
: Use these properties to curve your text along a circular arc. If you set Arc Angle to `0`, Defold lays out the text in a standard straight text box instead.

*Font*
: The font resource to use for this label.

*Material*
: The material to use for rendering this label. Select a material that matches the font's mode or source (Bitmap, SDF, Vector or BMFont). See [Font materials](/manuals/font/#font-materials) for the matching built-in Label materials.

### Blend modes
:[blend-modes](../shared/blend-modes.md)

### Pivot and alignment

By setting the *Pivot* property you can change the alignment mode for the text.

*Center*
: If the pivot is set to `Center`, `North` or `South`, the text is center-aligned.

*Left*
: If the pivot is set to any of the `West` modes, the text is left-aligned.

*Right*
: If the pivot is set to any of the `East` modes, the text is right-aligned.

![Text alignment](images/label/align.png)

## Text on an arc or curve

You can curve text along a circle or a scripted 3D Bézier curve using labels and [GUI text nodes](/manuals/gui-text/#text-on-an-arc-or-curve). For curved text, Defold can still apply text shaping, rich text formatting, and line breaks.

For a circle, set **Arc Radius** and **Arc Angle** in the editor or use the `arc_radius` and `arc_angle` properties at runtime. The label origin is the center of the circle, and the signed radius positions the first baseline in local units. The angle is in degrees from `0` (ordinary layout) to `360` (full circle). With **Line Break** enabled, the arc length controls wrapping. The active arc takes precedence over **Size**.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

For a custom path, pass at least two ordered knots to [`label.set_curve()`](/ref/label/#label.set_curve). Each knot has a local `position`. The optional `in_handle` and `out_handle` vectors are offsets from that knot. The first knot's `up` vector sets the initial text orientation. Knots can also specify `roll_degrees` and uniform `scale`.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

A curve takes precedence over the arc and **Size**. With **Line Break** enabled, the path length controls wrapping. Each line follows the same curve with its own baseline offset. Text extending past an open end follows the end tangent. Pass `{ closed = true }` as the third argument to close the curve. Use `label.set_curve("#label", nil)` to return to arc or text box layout.

## Runtime manipulation

You can manipulate labels in runtime by getting and setting the label text as well as the various other properties.

`text`
: The text content of the label (`string`). Available through `go.get()` and `go.set()`.

`color`
: The label color (`vector4`)

`outline`
: The label outline color (`vector4`)

`shadow`
: The label shadow color (`vector4`)

`scale`
: The label scale, either a `number` for uniform scaling or a `vector3` for individual scaling along each axis.

`size`
: The label size (`vector3`)

```lua
function init(self)
    -- Set the text of the "my_label" component in the same game object
    -- as this script.
    go.set("#my_label", "text", "New text")
    local text = go.get("#my_label", "text")
    print(text) -- New text
end
```

::: sidenote
`label.set_text()` and `label.get_text()` are deprecated in favor of the `text` property. The old functions remain available for compatibility. The old setter queues a message, while `go.set()` updates the text immediately.
:::

```lua
function init(self)
    -- Set the color of the "my_label" component in the same game object
    -- as this script. Color is a RGBA value stored in a vector4.
    local grey = vmath.vector4(0.5, 0.5, 0.5, 1.0)
    go.set("#my_label", "color", grey)

    -- ...and remove the outline, by setting its alpha to 0...
    go.set("#my_label", "outline.w", 0)

    -- ...and scale it x2 along x axis.
    local scale_x = go.get("#my_label", "scale.x")
    go.set("#my_label", "scale.x", scale_x * 2)
end
```

## Project configuration

The *game.project* file has a few [project settings](/manuals/project-settings#label) related to labels.
