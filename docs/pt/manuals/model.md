---
title: Modelos 3D no Defold
brief: Este manual descreve como trazer modelos 3D, esqueletos e animações para seu jogo.
---

# Componente Model

O Defold é, no seu núcleo, uma engine 3D. Mesmo quando você trabalha apenas com material 2D, toda renderização é feita em 3D, mas projetada ortograficamente na tela. O Defold permite usar conteúdo 3D completo incluindo assets 3D, ou _Models_, nas suas coleções. Você pode criar jogos estritamente 3D com apenas assets 3D, ou misturar conteúdo 3D e 2D como quiser.

## Criando um componente model

Componentes Model são criados como qualquer outro componente de objeto de jogo. Você pode fazer isso de duas formas:

- Crie um *arquivo Model* com <kbd>clique com o botão direito</kbd> em um local no navegador *Conteúdo* e selecione <kbd>Novo... ▸ Modelo</kbd>.
- Crie o componente incorporado diretamente em um objeto de jogo com <kbd>clique com o botão direito</kbd> em um objeto de jogo na visualização *Estrutura* e selecione <kbd>Adicionar Componente ▸ Modelo</kbd>.

![Modelo no objeto de jogo](images/model/model_gltf.png)

Com o modelo criado, você precisa especificar algumas propriedades:

### Propriedades de model {#model-properties}

Além das propriedades *Id*, *Position* e *Rotation*, existem as seguintes propriedades específicas do componente:

*Scene*
: O arquivo glTF *.gltf* ou *.glb* que contém a geometria do modelo. Se o arquivo contiver morph targets, eles serão importados junto com a cena. Esta propriedade se chamava *Mesh* anteriormente.

*Mesh*
: Uma malha nomeada opcional da *Scene* selecionada. Deixe este campo vazio para renderizar a cena inteira com suas transformações importadas. Selecione uma malha para renderizá-la uma vez em suas coordenadas locais, sem as transformações dos nós glTF. Posicione, rotacione e redimensione o componente Model ou seu objeto de jogo para posicionar a malha selecionada.

*Create GO Bones*
: Marque isto para criar um objeto de jogo para cada osso do modelo. Você pode usar os objetos de jogo para anexar outros objetos de jogo, como armas, a ossos das mãos e assim por diante. 

*Skeleton*
: Esta propriedade deve referenciar o arquivo glTF *.gltf* ou *.glb* que contém o esqueleto a usar para animação. Observe que o Defold exige um único osso raiz na sua hierarquia.

*Animations*
: Defina isto para o *Animation Set File* que contém as animações que você deseja usar no modelo.

*Default Animation*
: Esta é a animação (do conjunto de animações) que será reproduzida automaticamente no modelo.

Além das propriedades acima, também haverá um campo para atribuir um material a cada malha do modelo:

*Material*
: Defina esta propriedade como um material adequado ao modelo. Use um material `gltf` integrado para renderização fisicamente baseada das propriedades de material glTF, um material `model` integrado para sombreamento geral de modelos ou seu próprio material personalizado. Consulte as [variantes de materiais abaixo](#material) e o [manual de PBR](/manuals/physically-based-rendering/#built-in-pbr-materials).

Dependendo do material, haverá uma ou mais propriedades de textura:

*Texture*
: Selecione no painel *Assets* uma textura independente ou uma imagem incorporada em um arquivo glTF ou GLB. Você também pode atribuir imagens Radiance `.hdr` independentes. Consulte [Texturas de origem HDR](/manuals/texture-profiles/#hdr-source-textures) para saber como funciona a prévia e quais perfis são compatíveis.

Selecionar uma *Scene* glTF ou GLB ou alterar sua seleção de *Mesh* pode oferecer o preenchimento dos vínculos de materiais e texturas. <kbd>Auto Fill</kbd> substitui os vínculos existentes pelos da origem; <kbd>Keep Current</kbd> preserva seus vínculos ao aplicar a nova seleção de cena ou malha. Consulte o [fluxo de importação de modelos](/manuals/importing-models/#using-a-model).

O Defold prepara a geometria dos modelos durante a build. Modelos com geometria compilada idêntica podem compartilhar buffers de geometria, mantendo suas próprias transformações, associações de materiais e seleção de malhas.


## Manipulação no editor

Com o componente model no lugar, você pode editar e manipular livremente o componente e/ou o objeto de jogo que o encapsula com as ferramentas normais do *Scene Editor* para mover, rotacionar e escalar o modelo como desejar.

## Manipulação em tempo de execução

Você pode manipular modelos em tempo de execução por meio de várias funções e propriedades diferentes (consulte a [documentação da API para uso](/ref/model/)).

![Wiggler no jogo](images/model/runtime.png)

### Animação em tempo de execução

O Defold oferece suporte poderoso para controlar animação em tempo de execução. Mais no [manual de animação de modelos](/manuals/model-animation):

```lua
local play_properties = { blend_duration = 0.1 }
model.play_anim("#model", "jump", go.PLAYBACK_ONCE_FORWARD, play_properties)
```

Os modelos podem reproduzir várias animações esqueléticas ao mesmo tempo por meio de camadas de animação. Por exemplo, reproduza uma animação de corrida na camada de base e uma de aceno em uma camada com uma máscara para a parte superior do corpo. Crie uma definição com [`model.animation_layer()`](/ref/model#model.animation_layer) e passe o identificador na opção `layer` de `model.play_anim()`. Consulte [Reprodução de várias animações](/manuals/model-animation#playing-multiple-animations) para ver um exemplo completo e saber mais sobre máscaras de ossos, transições e liberação das camadas.

O cursor de reprodução da animação pode ser animado manualmente ou pelo sistema de animação de propriedades:

```lua
-- define a animação de corrida
model.play_anim("#model", "run", go.PLAYBACK_NONE)
-- anima o cursor
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_LINEAR, 10)
```

Modelos também podem usar animações glTF de morph target. Pesos de morph target são animados com `model.play_anim()` como outras animações de modelo, e podem ser lidos ou sobrescritos em tempo de execução usando [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) e [`model.set_blend_weights()`](/ref/model#model.set_blend_weights). Veja a [seção de morph targets](/manuals/model-animation#morph-targets) no manual de animação de modelos para detalhes.

### Alterando propriedades

Um modelo também tem várias propriedades diferentes que podem ser manipuladas usando `go.get()` e `go.set()`:

`animation`
: A animação atual do modelo (`hash`) (SOMENTE LEITURA). Você altera a animação usando `model.play_anim()` (veja acima).

`cursor`
: O cursor normalizado da animação (`number`).

`material`
: O material do modelo (`hash`). Você pode alterá-lo usando uma propriedade de recurso de material e `go.set()`. Consulte a [referência da API para um exemplo](/ref/model/#material).

`playback_rate`
: A taxa de reprodução da animação (`number`).

`textureN`
: As texturas do modelo, onde N é 0-15 (`hash`). Você pode ler essas propriedades com `go.get()` e alterá-las usando uma propriedade de recurso de textura e `go.set()`. O Defold oferece suporte a no máximo 16 texturas por draw, mas um shader pode usar menos em adaptadores gráficos com um limite menor de samplers de textura.

Por padrão, as propriedades `animation`, `cursor` e `playback_rate` se referem à animação de base. Para acessar uma camada adicional, use o hash do nome dela como `key`:

```lua
local cursor = go.get("#model", "cursor", { key = hash("upper_body") })
go.set("#model", "playback_rate", 0.5, { key = hash("upper_body") })
```

A camada deve estar associada a este modelo. Isso inclui as camadas iniciadas com `go.PLAYBACK_NONE`, cujas propriedades permanecem acessíveis mesmo quando a reprodução não avança automaticamente. O acesso às propriedades usa o nome da camada em vez do identificador retornado por `model.animation_layer()`. Consulte [Leitura e alteração da reprodução em uma camada](/manuals/model-animation#reading-and-changing-layer-playback).


## Material

Softwares 3D normalmente permitem definir propriedades nos vértices do seu objeto, como coloração e texturização. Essas informações vão para o arquivo glTF *.gltf* ou *.glb* que você exporta do seu software 3D. Dependendo dos requisitos do seu jogo, você terá que selecionar e/ou criar materiais apropriados e _performáticos_ para seus objetos. Um material combina _programas de shader_ com um conjunto de parâmetros para renderização do objeto.

Os seguintes materiais integrados estão disponíveis em `/builtins/materials/`:

| Tipo de modelo | Sombreamento geral de modelos | Sombreamento PBR glTF |
|---|---|---|
| Estático, sem instâncias | `model.material` | `gltf.material` |
| Estático, com instâncias | `model_instanced.material` | `gltf_instanced.material` |
| Com skinning (animado), sem instâncias | `model_skinned.material` | `gltf_skinned.material` |
| Com skinning (animado), com instâncias | `model_skinned_instanced.material` | `gltf_skinned_instanced.material` |

Os materiais `gltf` oferecem iluminação integrada baseada em metalicidade/rugosidade usando os dados de material glTF importados. Consulte o [manual de PBR](/manuals/physically-based-rendering/#built-in-pbr-materials) para conhecer vínculos de texturas, luzes e shaders personalizados.

Todos esses materiais integrados usam espaço de vértices local. Em modelos com skinning, o espaço local permite que o vertex shader faça skinning na GPU usando uma textura de matrizes dos ossos; o espaço local também é necessário para instanciamento de modelos. Portanto, um material personalizado destinado a modelos com skinning na GPU ou instanciados deve usar a configuração de espaço de vértices *Local*.

O cache de matrizes de ossos usa uma textura `RGBA32F`. Se o adaptador gráfico ativo não oferecer suporte a esse formato de textura, o Defold não poderá criar um componente Model animado que use um material de espaço local. No OpenGL ES 2.0 e WebGL 1.0, o suporte depende, portanto, da extensão de texturas de ponto flutuante do adaptador. Para ter compatibilidade com um adaptador que não ofereça esse recurso, use um material personalizado de espaço de mundo, que usa skinning na CPU e não pode usar instancing de modelos. As dimensões do cache podem ser ajustadas nas [configurações de projeto de Model](/manuals/project-settings/#model).

Se você precisar criar materiais personalizados para seus modelos, consulte a [documentação de Material](/manuals/material) para informações. O [manual de Shader](/manuals/shader) contém informações sobre como os programas de shader funcionam.


### Constantes de material {#material-constants}

{% include shared/material-constants.md component='model' variable='tint' %}

`tint`
: O tint de cor do modelo (`vector4`). O `vector4` é usado para representar o tint com x, y, z e w correspondendo ao tint vermelho, verde, azul e alfa.


## Renderização

O script de renderização padrão desenha materiais com a tag `model`, incluindo os materiais integrados de modelos e glTF. Para renderizá-los em um script de renderização personalizado, crie um predicado correspondente e desenhe-o com uma matriz de visualização e uma projeção adequadas à cena. Por exemplo:

  ```lua

  function init(self)
    self.model_pred = render.predicate({"model"})
    ...
  end

  function update()
    ...
    render.set_depth_mask(true)
    render.enable_state(graphics.STATE_DEPTH_TEST)
    render.set_projection(stretch_projection(-1000, 1000))  -- ortográfica
    render.draw(self.model_pred)
    render.set_depth_mask(false)
    ...
  end
  ```

Veja a [documentação de Render](/manuals/render) para detalhes sobre como scripts de renderização funcionam.
