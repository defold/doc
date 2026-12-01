---
title: Composants de texte Label dans Defold
brief: Ce manuel explique comment utiliser les composants Label pour afficher du texte avec des objets de jeu dans le monde de jeu.
---

# Libellé {#label}

Un composant (component) *Label* affiche une portion de texte à l'écran, dans l'espace de jeu. Par défaut, il est trié et dessiné avec tous les sprites et les éléments graphiques à base de tuiles. Le composant possède un ensemble de propriétés qui déterminent le rendu du texte. L'interface graphique de Defold prend en charge le texte, mais il peut être délicat de placer des éléments d'interface graphique dans le monde de jeu (game world). Les libellés facilitent cette tâche.

## Création d'un libellé {#creating-a-label}

Pour créer un composant Label, faites un <kbd>clic droit</kbd> sur l'objet de jeu (game object) et sélectionnez <kbd>Add Component ▸ Label</kbd>.

![Ajouter un libellé](images/label/add_label.png)

(Si vous souhaitez instancier plusieurs libellés à partir du même modèle, vous pouvez aussi créer un nouveau fichier de composant Label : faites un <kbd>clic droit</kbd> sur un dossier dans le navigateur *Assets* et sélectionnez <kbd>New... ▸ Label</kbd>, puis ajoutez le fichier en tant que composant aux objets de jeu de votre choix)

![Nouveau libellé](images/label/label.png)

Définissez la propriété *Font* sur la police que vous souhaitez utiliser et veillez à définir la propriété *Material* sur un matériau correspondant au type de police :

![Police et matériau](images/label/font_material.png)

## Polices vectorielles et émojis en couleur {#vector-fonts-and-color-emoji}

Pour utiliser une police Vector, suivez la [configuration des polices vectorielles](/manuals/font/#vector-fonts), affectez la ressource `.font` à la propriété *Font* du Label et définissez son *Material* sur `/builtins/fonts/label-vector.material`. Utilisez *Font Size* pour contrôler la taille affichée.

Pour les émojis en couleur, effectuez également la [configuration de la police de repli COLRv1 et de sa mise en bundle](/manuals/font/#color-emoji). L'exemple ci-dessous suppose un Label d'identifiant `label` et un script sur le même objet de jeu. Laissez le champ *Text* du Label vide pour n'afficher le message qu'une fois ses glyphes prêts :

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

Les lettres ordinaires utilisent la police d'origine, et les émojis utilisent la police couleur ajoutée. Si d'autres Labels ou nœuds de texte GUI partagent cette ressource de police, initialisez la police de repli à un seul endroit et réutilisez-la.


## Propriétés du libellé {#label-properties}

Outre les propriétés *Id*, *Position*, *Rotation* et *Scale*, les propriétés suivantes sont propres au composant :

*Text*
: Le contenu textuel du libellé.

*Size*
: La taille du rectangle englobant du texte. Si *Line Break* est activée, la largeur indique à quel endroit le texte doit passer à la ligne.

*Color*
: La couleur du texte.

*Outline*
: La couleur du contour.

*Shadow*
: La couleur de l'ombre.

::: sidenote
Notez que le rendu de l'ombre est désactivé dans le matériau par défaut pour des raisons de performances.
:::

*Leading*
: Un facteur d'échelle pour l'interligne. Une valeur de 0 supprime l'interligne. La valeur par défaut est 1.

*Tracking*
: Un facteur d'échelle pour l'espacement entre les lettres. La valeur par défaut est 0.

*Pivot*
: Le pivot du texte. Utilisez cette propriété pour modifier l'alignement du texte (voir ci-dessous).

*Blend Mode*
: Le mode de fusion à utiliser pour le rendu du libellé.

*Line Break*
: Lorsque cette option est activée, Defold répartit le texte sur plusieurs lignes s’il dépasse l’espace disponible. Par défaut, Defold utilise la largeur définie par la propriété *Size*, ou la longueur de l’arc si le texte suit [un arc ou une courbe](#text-on-an-arc-or-curve).

*Arc Radius* et *Arc Angle*
: Utilisez ces propriétés pour disposer le texte le long d’un arc de cercle. Si Arc Angle vaut `0`, Defold dispose le texte dans un cadre rectiligne ordinaire.

*Font*
: La ressource de police à utiliser pour ce libellé.

*Material*
: Le matériau à utiliser pour le rendu de ce libellé. Sélectionnez un matériau correspondant au mode ou à la source de la police (Bitmap, SDF, Vector ou BMFont). Consultez [Matériaux des polices](/manuals/font/#font-materials) pour les matériaux Label intégrés correspondants.

### Modes de fusion {#blend-modes}
:[blend-modes](../shared/blend-modes.md)

### Pivot et alignement {#pivot-and-alignment}

La propriété *Pivot* vous permet de modifier le mode d'alignement du texte.

*Centré*
: Si le pivot est défini sur `Center`, `North` ou `South`, le texte est centré.

*À gauche*
: Si le pivot est défini sur l'un des modes `West`, le texte est aligné à gauche.

*À droite*
: Si le pivot est défini sur l'un des modes `East`, le texte est aligné à droite.

![Alignement du texte](images/label/align.png)

## Texte sur un arc ou une courbe {#text-on-an-arc-or-curve}

Les labels et les [nœuds de texte GUI](/manuals/gui-text/#text-on-an-arc-or-curve) permettent de disposer le texte sur un cercle ou sur une courbe de Bézier 3D définie par script. Defold peut toujours appliquer la mise en forme des glyphes, le formatage du texte enrichi et les retours à la ligne au texte courbe.

Pour un cercle, définissez **Arc Radius** et **Arc Angle** dans l’éditeur ou utilisez les propriétés `arc_radius` et `arc_angle` à l’exécution. L’origine du label est le centre du cercle, et le rayon signé positionne la première ligne de base en unités locales. L’angle est exprimé en degrés, de `0` (disposition ordinaire) à `360` (cercle complet). Lorsque **Line Break** est activé, la longueur de l’arc détermine les retours à la ligne. L’arc actif a priorité sur **Size**.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

Pour définir un tracé personnalisé, transmettez au moins deux points de contrôle ordonnés à [`label.set_curve()`](/ref/label/#label.set_curve). Chaque point possède une `position` locale. Les vecteurs facultatifs `in_handle` et `out_handle` sont des décalages par rapport à ce point. Le vecteur `up` du premier point définit l’orientation initiale du texte. Chaque point peut aussi définir un angle `roll_degrees` et une échelle uniforme `scale`.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

Une courbe a priorité sur l’arc et sur **Size**. Lorsque **Line Break** est activé, la longueur du tracé détermine les retours à la ligne. Chaque ligne suit la même courbe avec son propre décalage de ligne de base. Si le texte dépasse une extrémité ouverte, il suit la tangente à cette extrémité. Passez `{ closed = true }` comme troisième argument pour fermer la courbe. Utilisez `label.set_curve("#label", nil)` pour revenir à une disposition sur un arc ou dans un cadre de texte.

## Manipulation à l'exécution {#runtime-manipulation}

Vous pouvez manipuler les libellés à l'exécution en récupérant et en définissant leur texte ainsi que leurs diverses autres propriétés.

`text`
: Le contenu textuel du label (`string`). Accessible avec `go.get()` et `go.set()`.

`color`
: La couleur du libellé (`vector4`)

`outline`
: La couleur du contour du libellé (`vector4`)

`shadow`
: La couleur de l'ombre du libellé (`vector4`)

`scale`
: L'échelle du libellé, soit un `number` pour une mise à l'échelle uniforme, soit un `vector3` pour une mise à l'échelle distincte sur chaque axe.

`size`
: La taille du libellé (`vector3`)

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
`label.set_text()` et `label.get_text()` sont obsolètes au profit de la propriété `text`. Les anciennes fonctions restent disponibles pour assurer la compatibilité. L'ancienne fonction d'écriture met un message en file d'attente, tandis que `go.set()` met le texte à jour immédiatement.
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

## Configuration du projet {#project-configuration}

Le fichier *game.project* comporte quelques [paramètres du projet](/manuals/project-settings#label) liés aux libellés.
