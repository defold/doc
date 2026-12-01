---
title: Beschriftungskomponenten in Defold
brief: Dieses Handbuch erklärt, wie du mit Beschriftungskomponenten Text an Spielobjekten in der Spielwelt verwendest.
---

# Beschriftung {#label}

Eine *Beschriftungskomponente* (Label component) rendert ein Stück Text im Spielraum auf dem Bildschirm. Standardmäßig wird sie zusammen mit allen Sprite- und Kachelgrafiken sortiert und gezeichnet. Die Komponente verfügt über eine Reihe von Eigenschaften, die bestimmen, wie der Text gerendert wird. Die GUI von Defold unterstützt Text, doch es kann schwierig sein, GUI-Elemente in der Spielwelt zu platzieren. Beschriftungen erleichtern dies.

## Eine Beschriftung erstellen {#creating-a-label}

Um eine Beschriftungskomponente zu erstellen, klicke <kbd>mit der rechten Maustaste</kbd> auf das Spielobjekt (game object) und wähle <kbd>Add Component ▸ Label</kbd>.

![Beschriftung hinzufügen](images/label/add_label.png)

(Wenn du mehrere Beschriftungen aus derselben Vorlage instanziieren möchtest, kannst du alternativ eine neue Datei für eine Beschriftungskomponente erstellen: Klicke <kbd>mit der rechten Maustaste</kbd> auf einen Ordner im Browser *Assets* und wähle <kbd>New... ▸ Label</kbd>. Füge die Datei anschließend als Komponente zu beliebigen Spielobjekten hinzu.)

![Neue Beschriftung](images/label/label.png)

Setze die Eigenschaft *Font* auf die Schriftart, die du verwenden möchtest, und stelle sicher, dass die Eigenschaft *Material* auf ein Material gesetzt ist, das zum Schrifttyp passt:

![Schriftart und Material](images/label/font_material.png)

## Vektorschriftarten und farbige Emojis {#vector-fonts-and-color-emoji}

Folge für eine Vektorschriftart der [Einrichtung für Vektorschriftarten](/manuals/font/#vector-fonts), weise die `.font`-Ressource der Eigenschaft *Font* der Beschriftung zu und setze *Material* der Beschriftung auf `/builtins/fonts/label-vector.material`. Steuere die Anzeigegröße mit *Font Size*.

Führe für farbige Emojis zusätzlich die [Einrichtung der COLRv1-Ausweichschrift und des Bundles](/manuals/font/#color-emoji) durch. Das folgende Beispiel setzt eine Beschriftung mit der ID `label` und ein Skript am selben Spielobjekt voraus. Lasse *Text* der Beschriftung leer, damit der Gruß erst angezeigt wird, wenn seine Glyphen bereitstehen:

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

Die gewöhnlichen Buchstaben verwenden die ursprüngliche Schriftart, die Emojis die hinzugefügte Farbschriftart. Wenn andere Beschriftungen oder GUI-Textknoten diese Schriftartenressource gemeinsam verwenden, initialisiere die Ausweichschrift an einer Stelle und verwende sie wieder.

## Eigenschaften der Beschriftung {#label-properties}

Neben den Eigenschaften *Id*, *Position*, *Rotation* und *Scale* gibt es die folgenden komponentenspezifischen Eigenschaften:

*Text*
: Der Textinhalt der Beschriftung.

*Size*
: Die Größe des Begrenzungsrechtecks des Textes. Wenn *Line Break* aktiviert ist, legt die Breite fest, an welcher Stelle der Text umgebrochen werden soll.

*Color*
: Die Farbe des Textes.

*Outline*
: Die Farbe der Kontur.

*Shadow*
: Die Farbe des Schattens.

::: sidenote
Beachte, dass das Rendern von Schatten beim Standardmaterial aus Leistungsgründen deaktiviert ist.
:::

*Leading*
: Ein Skalierungsfaktor für den Zeilenabstand. Ein Wert von 0 ergibt keinen Zeilenabstand. Der Standardwert ist 1.

*Tracking*
: Ein Skalierungsfaktor für den Zeichenabstand. Der Standardwert ist 0.

*Pivot*
: Der Bezugspunkt (pivot) des Textes. Verwende ihn, um die Textausrichtung zu ändern (siehe unten).

*Blend Mode*
: Der Mischmodus, der beim Rendern der Beschriftung verwendet wird.

*Line Break*
: Wenn du diese Option aktivierst, bricht Defold den Text um, sobald er den verfügbaren Platz überschreitet. Normalerweise gilt die Breite aus der Eigenschaft *Size*. Wenn du Text auf [einem Bogen oder einer Kurve](#text-on-an-arc-or-curve) anordnest, gilt die Länge des Bogens bzw. der Kurve.

*Arc Radius* und *Arc Angle*
: Mit diesen Eigenschaften krümmst du Text entlang eines Kreisbogens. Bei einem Arc Angle von `0` verwendet Defold wieder ein gewöhnliches gerades Textfeld.

*Font*
: Die Schriftressource, die für diese Beschriftung verwendet wird.

*Material*
: Das Material zum Rendern dieser Beschriftung. Wähle ein Material, das zum Modus oder zur Quelle der Schriftart passt (Bitmap, SDF, Vector oder BMFont). Die passenden integrierten Beschriftungsmaterialien stehen unter [Schriftartenmaterialien](/manuals/font/#font-materials).

### Mischmodi {#blend-modes}
:[blend-modes](../shared/blend-modes.md)

### Bezugspunkt und Ausrichtung {#pivot-and-alignment}

Durch das Festlegen der Eigenschaft *Pivot* kannst du die Ausrichtung des Textes ändern.

*Zentriert*
: Wenn der Bezugspunkt auf `Center`, `North` oder `South` gesetzt ist, wird der Text zentriert.

*Linksbündig*
: Wenn der Bezugspunkt auf einen der `West`-Modi gesetzt ist, wird der Text linksbündig ausgerichtet.

*Rechtsbündig*
: Wenn der Bezugspunkt auf einen der `East`-Modi gesetzt ist, wird der Text rechtsbündig ausgerichtet.

![Textausrichtung](images/label/align.png)

## Text auf einem Bogen oder einer Kurve {#text-on-an-arc-or-curve}

Mit Beschriftungskomponenten und [GUI-Textknoten](/manuals/gui-text/#text-on-an-arc-or-curve) kannst du Text entlang eines Kreises oder einer per Skript definierten 3D-Bézierkurve anordnen. Defold kann dabei weiterhin Textformung, Rich-Text-Formatierung und Zeilenumbrüche anwenden.

Für einen Kreis legst du im Editor **Arc Radius** und **Arc Angle** oder zur Laufzeit die Eigenschaften `arc_radius` und `arc_angle` fest. Der Ursprung der Beschriftung liegt im Kreismittelpunkt. Der vorzeichenbehaftete Radius positioniert die erste Grundlinie in lokalen Einheiten. Der Winkel wird in Grad angegeben und reicht von `0` (gewöhnliches Layout) bis `360` (Vollkreis). Bei aktiviertem **Line Break** bestimmt die Bogenlänge den Zeilenumbruch. Der aktive Bogen hat Vorrang vor **Size**.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

Für einen eigenen Pfad übergibst du [`label.set_curve()`](/ref/label/#label.set_curve) mindestens zwei geordnete Kurvenknoten. Jeder Knoten hat eine lokale `position`. Die optionalen Vektoren `in_handle` und `out_handle` sind Versätze relativ zu diesem Knoten. Der Vektor `up` des ersten Knotens legt die Anfangsausrichtung des Textes fest. Knoten können außerdem `roll_degrees` und eine einheitliche Skalierung mit `scale` angeben.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

Eine Kurve hat Vorrang vor dem Bogen und vor **Size**. Bei aktiviertem **Line Break** bestimmt die Pfadlänge den Zeilenumbruch. Jede Zeile folgt derselben Kurve mit einem eigenen Grundlinienversatz. Text, der über ein offenes Ende hinausreicht, folgt der Endtangente. Übergib `{ closed = true }` als drittes Argument, um die Kurve zu schließen. Mit `label.set_curve("#label", nil)` kehrst du zum Bogen- oder Textfeldlayout zurück.

## Änderungen zur Laufzeit {#runtime-manipulation}

Du kannst Beschriftungen zur Laufzeit ändern, indem du den Beschriftungstext sowie die verschiedenen anderen Eigenschaften abfragst und festlegst.

`text`
: Der Textinhalt der Beschriftung (`string`). Verfügbar über `go.get()` und `go.set()`.

`color`
: Die Farbe der Beschriftung (`vector4`)

`outline`
: Die Konturfarbe der Beschriftung (`vector4`)

`shadow`
: Die Schattenfarbe der Beschriftung (`vector4`)

`scale`
: Die Skalierung der Beschriftung, entweder eine Zahl (`number`) für eine gleichmäßige Skalierung oder ein `vector3` für eine individuelle Skalierung entlang jeder Achse.

`size`
: Die Größe der Beschriftung (`vector3`)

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
`label.set_text()` und `label.get_text()` sind zugunsten der Eigenschaft `text` veraltet. Die bisherigen Funktionen bleiben aus Kompatibilitätsgründen verfügbar. Der bisherige Setter stellt eine Nachricht in die Warteschlange, während `go.set()` den Text sofort aktualisiert.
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

## Projektkonfiguration {#project-configuration}

Die Datei *game.project* enthält einige [Projekteinstellungen](/manuals/project-settings#label) für Beschriftungen.
