---
title: Manual de animação de modelo 3D no Defold
brief: Este manual descreve como usar animações de modelos 3D no Defold.
---

# Animação de modelo 3D

Componentes Model podem reproduzir animações esqueléticas e animações de morph target importadas de arquivos glTF. A animação esquelética usa os ossos do modelo para aplicar deformação aos vértices do modelo. A animação de morph target, também conhecida como animação de blend shape, muda a forma do modelo animando pesos para posições alternativas dos vértices.

Para detalhes sobre como importar dados 3D para um Model para animação, consulte a [documentação de Model](/manuals/model).

  ![Blender animation](images/animation/blender_animation.png)
  ![Wiggle loop](images/animation/suzanne.gif)


## Reproduzindo animações

Para animar modelos, use a função [`model.play_anim()`](/ref/model#model.play_anim). Sem a opção de camada, a animação é reproduzida na camada de base:

```lua
function init(self)
    -- Inicia a animação "wiggle" para frente e para trás em #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Atualmente, o Defold oferece suporte apenas a animações esqueléticas baked. As animações esqueléticas precisam ter matrizes para cada osso animado em cada keyframe, e não posição, rotação e escala como chaves separadas.

As animações também são interpoladas linearmente. Se você usar interpolação de curvas mais avançada, as animações precisam ser prebaked pelo exportador.
:::

### Morph targets {#morph-targets}

Morph targets são formas alternativas para a mesma malha. Cada target armazena deltas de posição, normal e tangente, e cada target tem um peso de mistura que controla quanto daquela forma é aplicado. Um peso de `0` significa que o target não tem efeito, enquanto um peso de `1` aplica a forma completa do target. Valores fora desse intervalo também podem ser úteis para efeitos exagerados se o shader e o asset tiverem sido criados para isso.

O Defold importa morph targets e pesos iniciais de morph a partir dos dados de modelo glTF. Animações glTF que animam pesos de morph são importadas para o conjunto de animações do modelo e podem ser reproduzidas com [`model.play_anim()`](/ref/model#model.play_anim), assim como animações esqueléticas:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Os dados de morph target podem ser usados sozinhos ou em conjunto com a animação esquelética. A camada de base anima os pesos de morph. As [camadas de animação adicionais](#playing-multiple-animations) afetam apenas o esqueleto e ignoram as trilhas de pesos de morph. Por isso, não é possível reproduzir clipes separados de morph target nessas camadas. Você pode reproduzir um clipe de morph target na camada de base enquanto reproduz clipes esqueléticos nas camadas adicionais. Se um modelo tiver dados de animação, mas não tiver esqueleto, apenas os dados de animação de morph target serão usados e as camadas adicionais ficarão indisponíveis.

Você ainda pode combinar a reprodução de animação esquelética com mudanças de morph target vindas de outras fontes, por exemplo definindo pesos de morph target por script com `model.set_blend_weights()`.

Você também pode ler e sobrescrever pesos de morph target por script. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) retorna os pesos atuais para a primeira malha no modelo que tem morph targets. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights) aplica uma sobrescrita de script a todas as malhas com morph no modelo:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

A tabela de pesos usa índices Lua começando em um, na mesma ordem dos morph targets na malha. Valores extras são ignorados, e valores ausentes são tratados como zero para malhas com mais morph targets do que a tabela contém. A sobrescrita de script é aplicada depois da animação em todos os frames até ser limpa:

```lua
model.set_blend_weights("#model")     -- limpa a substituição
model.set_blend_weights("#model", nil) -- também limpa a substituição
```

### Suporte de shader

Para renderizar morph targets, o vertex shader do material do modelo precisa amostrar a textura `morph_targets` gerada e aplicar os deltas ponderados aos dados do vértice. A textura de morph target é uma textura de array 2D em que cada morph target usa três camadas do array: delta de posição, delta de normal e delta de tangente.

A engine fornece os pesos atuais de morph para um uniform do vertex shader chamado `morph_targets_weights`. Cada `vec4` armazena quatro pesos, então `morph_targets_weights[2]` tem espaço para oito morph targets.

O exemplo a seguir mostra as partes relevantes do vertex shader para um material de modelo sem instancing:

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

O wrapper `#ifndef EDITOR` é necessário porque a pré-visualização de animação de modelo ainda não está disponível no editor, então os dados da textura de morph target gerada só estão disponíveis em tempo de execução. Aumente o tamanho do array `morph_targets_weights` e adicione mais chamadas a `apply_morph_target()` se a malha tiver mais morph targets.

::: important
O exemplo de shader acima usa `textureSize()` e não funciona no OpenGL ES 2.0.
:::

### A hierarquia de ossos

Os ossos no esqueleto do Model são representados internamente como objetos de jogo.

Você pode recuperar o id de instância do objeto de jogo do osso em tempo de execução. A função [`model.get_go()`](/ref/model#model.get_go) retorna o id do objeto de jogo para o osso especificado.

```lua
-- Obtém o go do osso intermediário do nosso modelo wiggler
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Agora faça algo útil com o objeto de jogo...
```

### Animação por cursor

Além de usar `model.play_anim()` para avançar uma animação de modelo, componentes *Model* expõem uma propriedade `cursor` que pode ser manipulada com `go.animate()` (mais sobre [animações de propriedade](/manuals/property-animation)):

```lua
-- Define a animação em #model, mas não a inicia
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Define o cursor para o início da animação
go.set("#model", "cursor", 0)
-- Interpola o cursor entre 0 e 1 em pingpong com easing in-out quad.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Reprodução de várias animações {#playing-multiple-animations}

As camadas de animação permitem que um modelo reproduza várias animações esqueléticas ao mesmo tempo. Por exemplo, um personagem pode correr na camada de base enquanto acena em uma camada que afeta a parte superior do corpo. Cada camada tem sua própria animação, cursor, velocidade de reprodução e callback de conclusão.

Crie uma definição de camada com [`model.animation_layer()`](/ref/model#model.animation_layer) e passe seu identificador numérico na opção `layer` de `model.play_anim()`. Criar a definição não inicia a reprodução nem associa a camada a um modelo.

O exemplo abaixo pressupõe que o conjunto de animações do modelo inclua `run` e `wave` e que seu esqueleto tenha um osso chamado `spine`. Substitua esses nomes pelos dos seus assets:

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

### Definições de camada e máscaras de ossos {#layer-definitions-and-bone-masks}

O nome de uma camada pode ser uma string ou um hash. As opções passadas a `model.animation_layer()` descrevem como a camada afeta a pose:

| Opção | Descrição |
|---|---|
| `order` | Número inteiro positivo obrigatório. A camada de base é avaliada primeiro, seguida pelas camadas adicionais em ordem crescente. |
| `weight` | Influência de `0` a `1`, com padrão `1`. O peso `0` mantém a pose inalterada, mas a reprodução e a conclusão ocorrem normalmente. |
| `bones` | Array opcional de nomes de ossos, como strings ou hashes. Cada osso listado e todos os seus descendentes são incluídos. Omita a opção ou use um array vazio para afetar todos os ossos. |

As camadas associadas a um mesmo modelo precisam ter nomes distintos e valores de ordem distintos. Os nomes dos ossos devem existir no esqueleto desse modelo. Reproduzir outra animação com o mesmo identificador substitui a animação em reprodução nessa camada. Criar uma definição diferente com nome ou ordem conflitante e reproduzi-la no mesmo modelo gera um erro.

A máscara de ossos seleciona as transformações locais dos ossos. Um osso selecionado continua herdando o movimento de seus pais, mesmo que estes sejam animados por outra camada. Para os canais incluídos na máscara e ausentes da animação da camada, são usadas as transformações da pose de repouso do esqueleto.

Cada camada combina sua pose com o resultado das camadas inferiores. Com peso `1`, ela substitui completamente a pose dos ossos selecionados. Um peso menor interpola entre a pose subjacente e a pose da camada. Os pesos não são normalizados entre camadas e os deslocamentos das animações não são somados. Camadas avaliadas depois podem substituir as anteriores nos ossos em que as máscaras se sobrepõem.

As definições são imutáveis. Alterar a tabela de opções após a criação não muda a camada. Você pode reutilizar um identificador em vários modelos, inclusive com esqueletos diferentes, desde que os ossos selecionados existam em cada um. Cada modelo mantém seu próprio estado de reprodução. Reproduzir uma animação, alterar o cursor ou cancelar a camada em um modelo não afeta os demais. Mantenha as definições compartilhadas enquanto algum código ainda precisar de seus identificadores.

### Transições e conclusão {#blending-and-completion}

Na primeira reprodução de uma camada, `blend_duration` aumenta gradualmente sua influência de zero até o peso configurado. Ao reproduzir outra animação na mesma camada, `blend_duration` controla a transição gradual entre os clipes. Substituir um clipe não reinicia a entrada gradual da camada. A animação de base e as outras camadas continuam em reprodução independentemente.

Reproduzir uma animação sem a opção `layer` altera apenas a animação de base e preserva as camadas adicionais.

Quando uma camada termina uma animação com reprodução única, ela mantém a pose final até você reproduzir outra animação nessa camada ou cancelá-la. A conclusão não remove a camada automaticamente. O exemplo acima cancela a camada do aceno no callback de conclusão, revelando de novo a animação de corrida. Consulte [Callbacks de conclusão](#completion-callbacks) para ver os campos da mensagem de conclusão.

### Leitura e alteração da reprodução em uma camada {#reading-and-changing-layer-playback}

Use o **hash do nome** da camada nas opções de `go.get()` e `go.set()`:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` é somente leitura. `cursor` é normalizado de `0` a `1` e `playback_rate` é um multiplicador de velocidade. Um valor negativo é limitado a `0`. Essas propriedades descrevem a reprodução no modelo-alvo e são independentes da definição compartilhada da camada. Durante uma transição, elas se referem à animação que está entrando.

Omita as opções para acessar a animação de base. O acesso às propriedades usa o nome da camada, enquanto `model.play_anim()` e `model.cancel()` usam o identificador numérico. Esse identificador não é uma chave válida de propriedade. Antes de acessar as propriedades, a camada deve estar associada ao modelo-alvo. Uma camada desconhecida ou cancelada gera um erro.

### Cancelamento e destruição de camadas {#cancelling-and-destroying-layers}

Cancele uma camada usando seu identificador:

```lua
model.cancel("#model", { layer = self.upper_body })
```

A contribuição da camada desaparece na próxima atualização da pose e dá lugar à camada de base e às camadas restantes. O callback de conclusão da camada cancelada não é chamado. O identificador continua válido e pode ser usado para reproduzir novamente a camada. Cancelar uma camada válida que não esteja associada ao modelo não tem efeito.

Chame `model.cancel("#model")` sem indicar uma camada para cancelar todas as animações do modelo, congelar a pose de base e remover todas as camadas adicionais.

Quando não precisar mais de uma definição, libere-a com [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer). Para remover sua contribuição na próxima atualização da pose, cancele a camada antes de destruir o identificador:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Destruir o identificador o invalida inclusive para novas chamadas de reprodução, cancelamento ou destruição. A reprodução já iniciada nos modelos continua, pois eles mantêm a definição enquanto a camada estiver associada, inclusive quando ela mantém a pose de uma animação concluída. Também permanece possível acessar as propriedades pelo nome. Depois de destruir o identificador, você pode remover as camadas ainda associadas chamando `model.cancel()` sem indicar camada ou destruindo ou recarregando seus modelos.

Descartar o identificador numérico ou executar o coletor de lixo do Lua não libera a definição. Destrua-a explicitamente, como na função `final()` do primeiro exemplo. As definições que não foram destruídas explicitamente são liberadas quando seu contexto de script é finalizado.

## Callbacks de conclusão {#completion-callbacks}

A função `model.play_anim()` aceita um callback Lua opcional como último argumento. Ele é chamado ao terminar uma animação de reprodução única. Animações em loop não o chamam. Cancelar uma animação com `model.cancel()` ou substituí-la por outra na mesma camada também não chama o callback anterior. Você pode usar o callback para disparar eventos ao término da animação ou encadear animações.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Terminou de animar
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

O callback recebe uma mensagem [`model_animation_done`](/ref/model#model_animation_done) com `animation_id` e `playback`. Para uma camada adicional, `message.layer` contém o hash do nome da camada, o que permite distinguir o mesmo clipe reproduzido em camadas diferentes. Para a animação de base, `message.layer` está ausente (`nil`).

Se você omitir o callback, a mensagem será enviada ao script que iniciou a animação e poderá ser tratada em `on_message()`:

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

## Modos de reprodução

Animações podem ser reproduzidas uma vez ou em loop. Como a animação é reproduzida é determinado pelo modo de reprodução:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
