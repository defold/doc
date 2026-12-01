---
title: Manuel de l’animation de modèles 3D dans Defold
brief: Ce manuel décrit comment utiliser les animations de modèles 3D dans Defold.
---

# Animation de modèles 3D {#3d-model-animation}

Les composants (component) Model peuvent lire des animations squelettiques et des animations par cibles de morphing importées de fichiers glTF. L’animation squelettique utilise les os du modèle pour déformer ses sommets. L’animation par cibles de morphing, également appelée animation par formes de mélange, modifie la forme du modèle en animant les poids de positions alternatives des sommets.

Pour savoir comment importer des données 3D dans un composant Model afin de l’animer, consultez la [documentation des modèles](/manuals/model).

  ![Animation dans Blender](images/animation/blender_animation.png)
  ![Ondulation en boucle](images/animation/suzanne.gif)


## Lecture des animations {#playing-animations}

Animez les modèles avec la fonction [`model.play_anim()`](/ref/model#model.play_anim). Sans option de couche, l’animation se joue sur la couche de base :

```lua
function init(self)
    -- Start the "wiggle" animation back and forth on #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold ne prend actuellement en charge que les animations squelettiques précalculées. Les animations squelettiques doivent disposer de matrices pour chaque os animé à chaque image clé, et non de clés distinctes de position, de rotation et d’échelle.

Les animations sont également interpolées linéairement. Si vous utilisez une interpolation de courbes plus avancée, les animations doivent être précalculées par l’outil d’exportation.
:::

### Cibles de morphing {#morph-targets}

Les cibles de morphing sont des formes alternatives d’un même maillage. Chaque cible stocke des écarts de position, de normale et de tangente, et possède un poids de mélange qui détermine dans quelle proportion cette forme est appliquée. Un poids de `0` signifie que la cible n’a aucun effet, tandis qu’un poids de `1` applique la totalité de la forme cible. Des valeurs hors de cet intervalle peuvent également être utiles pour obtenir des effets exagérés si le shader et la ressource sont conçus à cet effet.

Defold importe les cibles de morphing et leurs poids initiaux à partir des données de modèles glTF. Les animations glTF qui animent les poids de morphing sont importées dans l’ensemble d’animations du modèle et peuvent être lues avec [`model.play_anim()`](/ref/model#model.play_anim), comme les animations squelettiques :

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Les données de cibles de morphing peuvent être utilisées seules ou avec l’animation squelettique. La couche de base anime les poids de morphing. Les [couches d’animation supplémentaires](#playing-multiple-animations) n’agissent que sur le squelette et ignorent les pistes de poids de morphing. Vous ne pouvez donc pas jouer de clips de morphing indépendants sur ces couches. Vous pouvez toutefois jouer un clip de morphing sur la couche de base pendant que des clips squelettiques se jouent sur les couches supplémentaires. Si le modèle contient des données d’animation mais aucun squelette, seules les données de morphing sont utilisées et les couches supplémentaires sont indisponibles.

Vous pouvez toutefois combiner la lecture d’une animation squelettique avec des modifications de cibles de morphing provenant d’autres sources, par exemple en définissant les poids des cibles de morphing depuis un script avec `model.set_blend_weights()`.

Vous pouvez également lire et remplacer les poids des cibles de morphing depuis un script. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) renvoie les poids actuels du premier maillage du modèle qui possède des cibles de morphing. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) applique un remplacement par script à chaque maillage du modèle soumis au morphing :

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

La table des poids utilise des indices Lua commençant à un, dans le même ordre que les cibles de morphing du maillage. Les valeurs supplémentaires sont ignorées, et les valeurs manquantes sont considérées comme égales à zéro pour les maillages qui possèdent plus de cibles de morphing que la table ne contient de valeurs. Le remplacement par script est appliqué après l’animation à chaque image, jusqu’à ce qu’il soit supprimé :

```lua
model.set_blend_weights("#model")     -- clear the override
model.set_blend_weights("#model", nil) -- also clears the override
```

### Prise en charge par les shaders {#shader-support}

Pour effectuer le rendu des cibles de morphing, le shader de sommets du matériau du modèle doit échantillonner la texture `morph_targets` générée et appliquer les écarts pondérés aux données des sommets. La texture des cibles de morphing est un tableau de textures 2D dans lequel chaque cible de morphing utilise trois couches : écart de position, écart de normale et écart de tangente.

Le moteur fournit les poids de morphing actuels à une variable uniforme du shader de sommets nommée `morph_targets_weights`. Chaque `vec4` stocke quatre poids ; `morph_targets_weights[2]` peut donc contenir les poids de huit cibles de morphing.

L’exemple suivant présente les parties concernées du shader de sommets pour un matériau de modèle sans instanciation :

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

L’encapsulation par `#ifndef EDITOR` est nécessaire, car l’aperçu des animations de modèles n’est pas encore disponible dans l’éditeur : les données générées de la texture des cibles de morphing ne sont donc disponibles qu’à l’exécution. Augmentez la taille du tableau `morph_targets_weights` et ajoutez des appels à `apply_morph_target()` si le maillage possède davantage de cibles de morphing.

::: important
L’exemple de shader ci-dessus utilise `textureSize()` et ne fonctionne pas avec OpenGL ES 2.0.
:::

### Hiérarchie des os {#the-bone-hierarchy}

Les os du squelette du composant Model sont représentés en interne par des objets de jeu (game object).

Vous pouvez récupérer l’identifiant d’instance de l’objet de jeu d’un os à l’exécution. La fonction [`model.get_go()`](/ref/model#model.get_go) renvoie l’identifiant de l’objet de jeu correspondant à l’os spécifié.

```lua
-- Get the middle bone go of our wiggler model
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Now do something useful with the game object...
```

### Animation du curseur {#cursor-animation}

Outre l’utilisation de `model.play_anim()` pour faire avancer une animation de modèle, les composants *Model* exposent une propriété `cursor` que vous pouvez manipuler avec `go.animate()` (pour en savoir plus, consultez les [animations de propriétés](/manuals/property-animation)) :

```lua
-- Set the animation on #model but don't start it
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Set the cursor to the beginning of the animation
go.set("#model", "cursor", 0)
-- Tween the cursor between 0 and 1 pingpong with in-out quad easing.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Jouer plusieurs animations {#playing-multiple-animations}

Les couches d’animation permettent à un modèle de jouer plusieurs animations squelettiques simultanément. Un personnage peut par exemple courir sur la couche de base et saluer de la main sur une couche réservée au haut du corps. Chaque couche possède sa propre animation, son curseur, sa vitesse de lecture et son callback de fin.

Créez une définition de couche avec [`model.animation_layer()`](/ref/model#model.animation_layer), puis transmettez son identifiant numérique (handle) à l’option `layer` de `model.play_anim()`. La création de la définition ne lance pas la lecture et ne rattache la couche à aucun modèle.

L’exemple suivant suppose que le jeu d’animations du modèle contient `run` et `wave` et que son squelette comprend un os nommé `spine`. Remplacez ces noms par ceux de vos ressources :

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

### Définitions de couches et masques d’os {#layer-definitions-and-bone-masks}

Un nom de couche peut être une chaîne de caractères ou un hachage. Les options passées à `model.animation_layer()` décrivent comment la couche agit sur la pose :

| Option | Description |
|---|---|
| `order` | Entier strictement positif obligatoire. La couche de base est évaluée en premier, suivie des couches supplémentaires par ordre croissant. |
| `weight` | Influence comprise entre `0` et `1`, avec `1` par défaut. Un poids de `0` laisse la pose inchangée, mais la lecture se poursuit et peut atteindre sa fin. |
| `bones` | Tableau facultatif de noms d’os, sous forme de chaînes ou de hachages. Chaque os de la liste et tous ses descendants sont inclus. Omettez l’option ou utilisez un tableau vide pour agir sur tous les os. |

Chaque couche rattachée à un modèle donné doit avoir un nom et un ordre uniques. Les os nommés doivent exister dans le squelette du modèle. Jouer une autre animation avec le même identifiant remplace la lecture sur cette couche. Créer une autre définition avec un nom ou un ordre déjà utilisé, puis la jouer sur le même modèle, provoque une erreur.

Le masque d’os sélectionne les transformations locales des os. Un os sélectionné hérite toujours du mouvement de ses parents, même si ces derniers sont animés par une autre couche. Dans le masque, les canaux absents de l’animation de la couche utilisent les transformations de repos du squelette.

La pose de chaque couche se combine avec le résultat des couches inférieures. Avec un poids de `1`, elle remplace entièrement leur pose sur les os sélectionnés. Une valeur inférieure produit un mélange entre la pose sous-jacente et celle de la couche. Les poids ne sont pas normalisés entre les couches et les décalages d’animation ne s’additionnent pas. Les couches suivantes peuvent remplacer les précédentes là où leurs masques se recouvrent.

Une définition est immuable : modifier la table d’options après sa création ne modifie pas la couche. Vous pouvez réutiliser un identifiant sur plusieurs modèles, même avec des squelettes différents si les os sélectionnés existent sur chacun. Chaque modèle conserve son propre état de lecture. Jouer la couche, modifier son curseur ou l’annuler sur un modèle n’affecte pas les autres. Conservez les définitions partagées tant que du code utilise encore leurs identifiants.

### Fondu et fin de lecture {#blending-and-completion}

Au premier lancement d’une couche, `blend_duration` fait progressivement passer son influence de zéro au poids défini. Si vous jouez une autre animation sur la même couche, `blend_duration` règle la durée du fondu enchaîné entre ses clips. Remplacer un clip ne relance pas le fondu d’entrée initial de la couche. L’animation de base et les autres couches poursuivent leur lecture indépendamment.

Jouer une animation sans l’option `layer` modifie uniquement l’animation de base. Les couches supplémentaires restent en place.

Lorsqu’une animation à lecture unique se termine, la couche conserve sa pose finale jusqu’à ce que vous y jouiez une autre animation ou que vous l’annuliez. La fin de lecture ne supprime pas automatiquement la couche. Dans l’exemple ci-dessus, le callback de fin annule la couche du salut de la main pour laisser à nouveau apparaître l’animation de course. Consultez les [callbacks de fin](#completion-callbacks) pour connaître les champs du message de fin.

### Lire et modifier l’état de lecture d’une couche {#reading-and-changing-layer-playback}

Utilisez le **hachage du nom** de la couche dans les options de `go.get()` et de `go.set()` :

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` est en lecture seule. `cursor` est normalisé entre `0` et `1`, et `playback_rate` est un multiplicateur de vitesse. Une valeur négative est ramenée à `0`. Ces propriétés décrivent la lecture sur le modèle cible, indépendamment de la définition partagée de la couche. Pendant un fondu enchaîné, elles s’appliquent à l’animation entrante.

Omettez les options pour accéder à l’animation de base. L’accès aux propriétés utilise le nom de la couche, tandis que `model.play_anim()` et `model.cancel()` utilisent son identifiant numérique. Cet identifiant ne constitue pas une clé de propriété valide. La couche doit être rattachée au modèle cible avant que vous accédiez à ses propriétés. Une couche inconnue ou annulée provoque une erreur.

### Annuler et détruire des couches {#cancelling-and-destroying-layers}

Pour annuler une seule couche, utilisez son identifiant :

```lua
model.cancel("#model", { layer = self.upper_body })
```

La contribution de la couche disparaît à la mise à jour suivante de la pose, laissant apparaître la base et les couches restantes. Son callback de fin n’est pas appelé. L’identifiant reste valide et permet de rejouer la couche. Annuler une couche valide qui n’est pas rattachée au modèle n’a aucun effet.

Appelez `model.cancel("#model")` sans préciser de couche pour annuler toutes les animations de ce modèle, figer la pose de base et supprimer toutes les couches supplémentaires.

Lorsque vous n’avez plus besoin d’une définition, libérez-la avec [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Pour supprimer sa contribution à la mise à jour suivante de la pose, annulez la couche avant de détruire son identifiant :

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Une fois détruit, l’identifiant est invalide pour tout nouvel appel de lecture, d’annulation ou de destruction. Les lectures en cours sur les modèles continuent : chaque modèle conserve la définition tant que la couche lui est rattachée, même lorsqu’elle maintient une pose finale. Les propriétés restent accessibles par le nom tant que la couche est rattachée. Après la destruction de l’identifiant, utilisez `model.cancel()` sans préciser de couche pour supprimer les couches conservées, ou détruisez ou rechargez leur modèle.

Abandonner l’identifiant numérique ou exécuter le ramasse-miettes de Lua ne libère pas la définition. Détruisez-la explicitement, comme dans la fonction `final()` du premier exemple. Les définitions qui n’ont pas été détruites explicitement sont libérées à la finalisation de leur contexte de script.

## Callbacks de fin d’animation {#completion-callbacks}

La fonction `model.play_anim()` accepte en dernier argument un callback Lua facultatif. Il est appelé à la fin d’une animation à lecture unique. Les animations en boucle ne l’appellent pas. Annuler une animation avec `model.cancel()` ou la remplacer par une autre sur la même couche n’appelle pas non plus son ancien callback. Vous pouvez utiliser ce callback pour déclencher un événement en fin de lecture ou pour enchaîner des animations.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Done animating
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Le callback reçoit un message [`model_animation_done`](/ref/model#model_animation_done) contenant `animation_id` et `playback`. Pour une couche supplémentaire, `message.layer` contient le hachage du nom de la couche. Vous pouvez ainsi distinguer le même clip joué sur plusieurs couches. Pour l’animation de base, `message.layer` est absent (`nil`).

Si vous omettez le callback, le message est envoyé au script qui a lancé l’animation. Vous pouvez le traiter dans `on_message()` :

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

## Modes de lecture {#playback-modes}

Les animations peuvent être lues une seule fois ou en boucle. Le mode de lecture détermine comment l’animation est lue :

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
