---
title: Manuale dell'animazione di modelli 3D in Defold
brief: Questo manuale descrive come usare le animazioni dei modelli 3D in Defold.
---

# Animazione di modelli 3D {#3d-model-animation}

I componenti modello (Model) possono riprodurre animazioni scheletriche e animazioni con forme di destinazione (morph target) importate da file glTF. L'animazione scheletrica usa le ossa del modello per deformarne i vertici. L'animazione con forme di destinazione, nota anche come animazione con fusione di forme (blend shape), modifica la forma del modello animando i pesi associati a posizioni alternative dei vertici.

Per i dettagli su come importare dati 3D in un modello da animare, consulta la [documentazione sui modelli](/manuals/model).

  ![Animazione in Blender](images/animation/blender_animation.png)
  ![Oscillazione in ciclo](images/animation/suzanne.gif)


## Riproduzione delle animazioni {#playing-animations}

Per animare i modelli, usa la funzione [`model.play_anim()`](/ref/model#model.play_anim). Se ometti l'opzione layer, l'animazione viene riprodotta sul livello di base:

```lua
function init(self)
    -- Start the "wiggle" animation back and forth on #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold attualmente supporta solo animazioni scheletriche precalcolate. Le animazioni scheletriche devono contenere matrici per ogni osso animato a ogni fotogramma chiave, anziché chiavi separate per posizione, rotazione e scala.

Le animazioni sono inoltre interpolate linearmente. Se usi un'interpolazione delle curve più avanzata, le animazioni devono essere precalcolate dallo strumento di esportazione.
:::

### Forme di destinazione {#morph-targets}

Le forme di destinazione sono forme alternative della stessa mesh. Ogni forma memorizza le variazioni di posizione, normale e tangente e ha un peso di fusione che controlla quanto viene applicata. Un peso di `0` significa che la forma non ha alcun effetto, mentre un peso di `1` applica completamente la forma di destinazione. Anche valori al di fuori di questo intervallo possono essere utili per effetti esagerati, se lo shader e l'asset sono stati creati per supportarli.

Defold importa le forme di destinazione e i pesi iniziali dai dati dei modelli glTF. Le animazioni glTF che animano questi pesi vengono importate nell'insieme di animazioni del modello e possono essere riprodotte con [`model.play_anim()`](/ref/model#model.play_anim), proprio come le animazioni scheletriche:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Puoi usare i dati delle forme di destinazione da soli o insieme all'animazione scheletrica. Il livello di base anima i pesi delle forme di destinazione. I [livelli di animazione aggiuntivi](#playing-multiple-animations) agiscono solo sullo scheletro e ignorano le tracce dei pesi, quindi non possono riprodurre clip separate per le forme di destinazione. Puoi riprodurre una clip per le forme di destinazione sul livello di base mentre riproduci clip scheletriche sui livelli aggiuntivi. Se un modello contiene dati di animazione ma non ha uno scheletro, vengono usati solo i dati delle forme di destinazione e i livelli aggiuntivi non sono disponibili.

Puoi comunque combinare la riproduzione di un'animazione scheletrica con modifiche alle forme di destinazione provenienti da altre fonti, ad esempio impostandone i pesi da script con `model.set_blend_weights()`.

Puoi anche leggere e sovrascrivere i pesi delle forme di destinazione da script. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) restituisce i pesi correnti della prima mesh del modello che contiene forme di destinazione. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) applica una sovrascrittura da script a ogni mesh del modello deformata tramite forme di destinazione:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

La tabella dei pesi usa indici Lua a partire da uno, nello stesso ordine delle forme di destinazione nella mesh. I valori in eccesso vengono ignorati e quelli mancanti vengono considerati pari a zero per le mesh che hanno più forme di destinazione di quante ne contenga la tabella. La sovrascrittura da script viene applicata dopo l'animazione a ogni fotogramma, finché non viene rimossa:

```lua
model.set_blend_weights("#model")     -- clear the override
model.set_blend_weights("#model", nil) -- also clears the override
```

### Supporto degli shader {#shader-support}

Per eseguire il rendering delle forme di destinazione, il vertex shader del materiale del modello deve campionare la texture generata `morph_targets` e applicare le variazioni ponderate ai dati dei vertici. La texture delle forme di destinazione è una texture array 2D in cui ogni forma usa tre livelli dell'array: variazione di posizione, variazione della normale e variazione della tangente.

Il motore fornisce i pesi correnti delle forme a una variabile uniform del vertex shader chiamata `morph_targets_weights`. Ogni `vec4` memorizza quattro pesi, quindi `morph_targets_weights[2]` può contenere i pesi di otto forme di destinazione.

L'esempio seguente mostra le parti rilevanti del vertex shader per il materiale di un modello senza istanziazione:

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

Il wrapper `#ifndef EDITOR` è necessario perché l'anteprima dell'animazione dei modelli non è ancora disponibile nell'editor, quindi i dati della texture generata per le forme di destinazione sono disponibili solo durante l'esecuzione. Aumenta la dimensione dell'array `morph_targets_weights` e aggiungi altre chiamate a `apply_morph_target()` se la mesh contiene più forme di destinazione.

::: important
L'esempio di shader qui sopra usa `textureSize()` e non funziona con OpenGL ES 2.0.
:::

### La gerarchia delle ossa {#the-bone-hierarchy}

Le ossa dello scheletro del modello sono rappresentate internamente come oggetti di gioco.

Durante l'esecuzione puoi recuperare l'ID dell'istanza dell'oggetto di gioco di un osso. La funzione [`model.get_go()`](/ref/model#model.get_go) restituisce l'ID dell'oggetto di gioco dell'osso specificato.

```lua
-- Get the middle bone go of our wiggler model
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Now do something useful with the game object...
```

### Animazione del cursore {#cursor-animation}

Oltre a usare `model.play_anim()` per far avanzare l'animazione di un modello, i componenti *Model* espongono una proprietà `cursor` che può essere modificata con `go.animate()` (maggiori informazioni sulle [animazioni delle proprietà](/manuals/property-animation)):

```lua
-- Set the animation on #model but don't start it
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Set the cursor to the beginning of the animation
go.set("#model", "cursor", 0)
-- Tween the cursor between 0 and 1 pingpong with in-out quad easing.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Riprodurre più animazioni {#playing-multiple-animations}

I livelli di animazione consentono a un modello di riprodurre più animazioni scheletriche contemporaneamente. Per esempio, un personaggio può correre sul livello di base e salutare con la mano su un livello che interessa solo la parte superiore del corpo. Ogni livello ha un'animazione, un cursore, una velocità di riproduzione e una callback di completamento propri.

Crea una definizione di livello con [`model.animation_layer()`](/ref/model#model.animation_layer), poi passa il suo handle numerico nell'opzione `layer` di `model.play_anim()`. Creare la definizione non avvia la riproduzione e non associa il livello a un modello.

Nell'esempio seguente il set di animazioni del modello contiene `run` e `wave` e il suo scheletro ha un osso chiamato `spine`. Sostituisci questi nomi con quelli usati nei tuoi asset:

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

### Definizioni dei livelli e maschere delle ossa {#layer-definitions-and-bone-masks}

Il nome di un livello può essere una stringa o un hash. Le opzioni passate a `model.animation_layer()` descrivono come il livello influisce sulla posa:

| Opzione | Descrizione |
|---|---|
| `order` | Intero positivo obbligatorio. Il livello di base viene valutato per primo, seguito dai livelli aggiuntivi in ordine crescente. |
| `weight` | Influenza da `0` a `1`. Il valore predefinito è `1`. Con un peso di `0` la posa rimane invariata, ma l'animazione viene comunque riprodotta e può completarsi. |
| `bones` | Array facoltativo di nomi di ossa sotto forma di stringhe o hash. Comprende ogni osso elencato e tutti i suoi discendenti. Ometti l'opzione o usa un array vuoto per agire su tutte le ossa. |

Per i livelli associati a uno stesso modello, ogni nome e ogni valore di ordine devono essere univoci. I nomi delle ossa devono esistere nello scheletro del modello. Riprodurre un'altra animazione con lo stesso handle sostituisce quella in riproduzione sul livello. Se crei una definizione diversa con un nome o un ordine già in uso e la riproduci sullo stesso modello, viene generato un errore.

La maschera delle ossa seleziona le trasformazioni locali delle ossa. Un osso selezionato eredita comunque il movimento dei genitori, anche se sono animati da un altro livello. Per i canali compresi nella maschera ma assenti dall'animazione del livello, vengono usate le trasformazioni di riposo dello scheletro.

Ogni livello fonde la propria posa con il risultato dei livelli sottostanti. Un peso di `1` sovrascrive completamente la posa delle ossa selezionate. Un peso inferiore produce una posa intermedia tra quella sottostante e quella del livello. I pesi non vengono normalizzati tra livelli e gli scostamenti delle animazioni non vengono sommati. Dove le maschere si sovrappongono, i livelli valutati dopo possono sovrascrivere quelli precedenti.

Le definizioni sono immutabili. Modificare la tabella delle opzioni dopo la creazione lascia invariato il livello. Puoi riutilizzare uno stesso handle su più modelli, anche con scheletri diversi, purché le ossa selezionate esistano in ciascuno di essi. Ogni modello mantiene il proprio stato di riproduzione. Avviare la riproduzione, cambiare il cursore o annullare il livello su un modello non ha effetto sugli altri. Mantieni attive le definizioni condivise finché il codice che ne usa gli handle ne ha bisogno.

### Fusione e completamento {#blending-and-completion}

Quando un livello inizia la riproduzione per la prima volta, `blend_duration` ne aumenta gradualmente l'influenza da zero al peso configurato. Se riproduci un'altra animazione sullo stesso livello, `blend_duration` determina la dissolvenza incrociata tra le due clip. Sostituire una clip non riavvia la dissolvenza iniziale del livello. L'animazione di base e gli altri livelli proseguono indipendentemente.

Riprodurre un'animazione senza l'opzione `layer` modifica solo l'animazione di base. Gli eventuali livelli aggiuntivi rimangono attivi.

Quando un livello termina un'animazione a riproduzione singola, mantiene la posa finale finché non riproduci un'altra animazione su quel livello o non lo annulli. Il completamento non rimuove automaticamente il livello. Nell'esempio precedente, la callback di completamento annulla il livello del saluto, rendendo nuovamente visibile l'animazione della corsa. Per i campi del messaggio, consulta [Callback di completamento](#completion-callbacks).

### Leggere e modificare la riproduzione di un livello {#reading-and-changing-layer-playback}

Usa l'**hash del nome** del livello nelle opzioni di `go.get()` e `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` è di sola lettura. `cursor` è normalizzato tra `0` e `1` e `playback_rate` è un moltiplicatore di velocità. Un valore negativo viene portato a `0`. Queste proprietà descrivono la riproduzione sul modello di destinazione e sono indipendenti dalla definizione condivisa del livello. Durante una dissolvenza incrociata si riferiscono all'animazione in entrata.

Ometti le opzioni per accedere all'animazione di base. Per accedere alle proprietà si usa il nome del livello, mentre `model.play_anim()` e `model.cancel()` usano l'handle numerico. Un handle non è una chiave valida per le proprietà. Prima di accedere alle sue proprietà, il livello deve essere associato al modello di destinazione. Un livello sconosciuto o annullato genera un errore.

### Annullare e distruggere i livelli {#cancelling-and-destroying-layers}

Per annullare un singolo livello, usa il suo handle:

```lua
model.cancel("#model", { layer = self.upper_body })
```

Al successivo aggiornamento della posa, il contributo del livello scompare, rendendo visibili la base e i livelli rimanenti. La callback di completamento non viene chiamata. L'handle rimane valido e puoi usarlo per riprodurre di nuovo il livello. Annullare un livello valido che non è associato al modello non ha alcun effetto.

Chiama `model.cancel("#model")` senza specificare un livello per annullare tutte le animazioni del modello, bloccare la posa di base e rimuovere tutti i livelli aggiuntivi.

Quando una definizione non serve più, liberala con [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Per rimuoverne il contributo al successivo aggiornamento della posa, annulla il livello prima di distruggere l'handle:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Una volta distrutto, l'handle non è più valido, neppure per successive chiamate di riproduzione, annullamento o distruzione. La riproduzione in corso sui modelli continua. Ogni modello conserva la definizione finché il livello vi rimane associato, anche quando mantiene la posa finale. Finché il livello è associato, puoi accedere alle proprietà tramite il suo nome. Dopo aver distrutto l'handle, puoi rimuovere i livelli ancora presenti chiamando `model.cancel()` senza specificare un livello, oppure distruggendo o ricaricando il modello.

Scartare l'handle numerico o eseguire il garbage collector di Lua non libera la definizione. Distruggila esplicitamente, come nella funzione `final()` del primo esempio. Le definizioni non distrutte esplicitamente vengono liberate alla finalizzazione del contesto di script.

## Callback di completamento {#completion-callbacks}

La funzione `model.play_anim()` accetta come ultimo argomento una callback Lua facoltativa, che viene chiamata al termine di un'animazione a riproduzione singola. Le animazioni in loop non la chiamano. Annullare un'animazione con `model.cancel()` o sostituirla con un'altra sullo stesso livello non richiama la vecchia callback. Puoi usare la callback per attivare eventi al completamento di un'animazione o per concatenare più animazioni.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Done animating
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

La callback riceve un messaggio [`model_animation_done`](/ref/model#model_animation_done) con i campi `animation_id` e `playback`. Per un livello aggiuntivo, `message.layer` contiene l'hash del nome del livello, così puoi distinguere la stessa clip riprodotta su livelli diversi. Per l'animazione di base, `message.layer` è assente (`nil`).

Se ometti la callback, il messaggio viene inviato allo script che ha avviato l'animazione e può essere gestito in `on_message()`:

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

## Modalità di riproduzione {#playback-modes}

Le animazioni possono essere riprodotte una sola volta o in ciclo. Il modo in cui viene riprodotta l'animazione è determinato dalla modalità di riproduzione:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
