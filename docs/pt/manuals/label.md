---
title: Componentes de texto Label no Defold
brief: Este manual explica como usar componentes label para usar texto com objetos de jogo no mundo do jogo.
---

# Label

Um componente *Label* renderiza um trecho de texto na tela, no espaço do jogo. Por padrão, ele é ordenado e desenhado junto com todos os gráficos de sprite e tiles. O componente tem um conjunto de propriedades que controla como o texto é renderizado. A GUI do Defold oferece suporte a texto, mas pode ser trabalhoso posicionar elementos GUI no mundo do jogo. Labels facilitam isso.

## Criando um label

Para criar um componente Label, <kbd>clique com o botão direito</kbd> no objeto de jogo e selecione <kbd>Adicionar Componente ▸ Rótulo</kbd>.

![Add label](images/label/add_label.png)

(Se quiser instanciar vários labels a partir do mesmo template, você também pode criar um novo arquivo de componente label: <kbd>clique com o botão direito</kbd> em uma pasta no navegador *Conteúdo* e selecione <kbd>Novo... ▸ Rótulo</kbd>, depois adicione o arquivo como componente a qualquer objeto de jogo)

![New label](images/label/label.png)

Defina a propriedade *Font* para a fonte que deseja usar e certifique-se de definir a propriedade *Material* para um material que corresponda ao tipo de fonte:

![Font and material](images/label/font_material.png)

## Fontes vetoriais e emojis coloridos {#vector-fonts-and-color-emoji}

Para usar uma fonte Vector, siga a [configuração de fontes vetoriais](/manuals/font/#vector-fonts), atribua o recurso `.font` à propriedade *Font* do Label e defina o *Material* do Label como `/builtins/fonts/label-vector.material`. Use *Font Size* para controlar o tamanho exibido.

Para emojis coloridos, conclua também a [configuração do fallback COLRv1 e de inclusão no bundle](/manuals/font/#color-emoji). O exemplo abaixo pressupõe um Label com o id `label` e um script no mesmo objeto de jogo. Deixe *Text* do Label vazio para exibir a saudação somente depois que seus glifos estiverem prontos:

```lua
function init(self)
    local text = "Hello 😀 🍎 🚀"
    local font_resource = go.get("#label", "font")
    -- Adicione o fallback uma única vez para este recurso de fonte compartilhado.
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

As letras comuns usam a fonte original, e os emojis usam a fonte colorida adicionada. Se outros Labels ou nós de texto de GUI compartilham esse recurso de fonte, inicialize o fallback em um só lugar e reutilize-o.

## Propriedades de label

Além das propriedades *Id*, *Position*, *Rotation* e *Scale*, existem as seguintes propriedades específicas do componente:

*Text*
: O conteúdo de texto do label.

*Size*
: O tamanho da caixa delimitadora do texto. Se *Line Break* estiver definido, a largura especifica em que ponto o texto deve quebrar.

*Color*
: A cor do texto.

*Outline*
: A cor do contorno.

*Shadow*
: A cor da sombra.

::: sidenote
Observe que o material padrão tem a renderização de sombra desativada por motivos de desempenho.
:::

*Leading*
: Um número de escala para o espaçamento entre linhas. Um valor de 0 não dá espaçamento entre linhas. O padrão é 1.

*Tracking*
: Um número de escala para o espaçamento entre letras. O padrão é 0.

*Pivot*
: O pivô do texto. Use isto para alterar o alinhamento do texto (veja abaixo).

*Blend Mode*
: O modo de blend a usar ao renderizar o label.

*Line Break*
: Com esta opção habilitada, o Defold divide o texto em várias linhas quando ele excede o espaço disponível. Por padrão, o Defold usa a largura da propriedade *Size* ou o comprimento do arco ao dispor o texto em [um arco ou curva](#text-on-an-arc-or-curve).

*Arc Radius* e *Arc Angle*
: Use essas propriedades para dispor o texto ao longo de um arco circular. Se Arc Angle for `0`, o Defold usará uma caixa de texto reta comum.

*Font*
: O recurso de fonte a usar para este label.

*Material*
: O material usado para renderizar este label. Selecione um material que corresponda ao modo ou à origem da fonte (Bitmap, SDF, Vector ou BMFont). Consulte [Materiais de fontes](/manuals/font/#font-materials) para conhecer os materiais integrados de Label correspondentes.

### Modos de blend
:[blend-modes](../shared/blend-modes.md)

### Pivô e alinhamento

Ao definir a propriedade *Pivot*, você pode alterar o modo de alinhamento do texto.

*Center*
: Se o pivô for definido como `Center`, `North` ou `South`, o texto será centralizado.

*Left*
: Se o pivô for definido para qualquer um dos modos `West`, o texto será alinhado à esquerda.

*Right*
: Se o pivô for definido para qualquer um dos modos `East`, o texto será alinhado à direita.

![Text alignment](images/label/align.png)

## Texto em arco ou curva {#text-on-an-arc-or-curve}

Você pode dispor o texto ao longo de um círculo ou de uma curva de Bézier 3D definida por script usando labels e [nós de texto de GUI](/manuals/gui-text/#text-on-an-arc-or-curve). Para textos curvos, o Defold também pode aplicar composição tipográfica, formatação de texto rico e quebras de linha.

Para usar um círculo, defina **Arc Radius** e **Arc Angle** no editor ou as propriedades `arc_radius` e `arc_angle` em tempo de execução. A origem do label fica no centro do círculo, e o raio com sinal posiciona a primeira linha de base em unidades locais. O ângulo é dado em graus, de `0` (layout comum) a `360` (círculo completo). Com **Line Break** habilitado, o comprimento do arco controla as quebras de linha. Quando ativo, o arco tem precedência sobre **Size**.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

Para usar um caminho personalizado, passe pelo menos dois pontos de controle ordenados a [`label.set_curve()`](/ref/label/#label.set_curve). Cada ponto tem uma `position` local. Os vetores opcionais `in_handle` e `out_handle` são deslocamentos relativos a esse ponto. O vetor `up` do primeiro ponto define a orientação inicial do texto. Os pontos também podem especificar `roll_degrees` e uma escala uniforme, `scale`.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

A curva tem precedência sobre o arco e **Size**. Com **Line Break** habilitado, o comprimento do caminho controla as quebras. Cada linha segue a mesma curva com seu próprio deslocamento de linha de base. Texto que ultrapassa uma extremidade aberta segue a tangente nessa extremidade. Passe `{ closed = true }` como terceiro argumento para fechar a curva. Use `label.set_curve("#label", nil)` para voltar ao layout em arco ou caixa de texto.

## Manipulação em tempo de execução

Você pode manipular labels em tempo de execução obtendo e definindo o texto do label, bem como várias outras propriedades.

`text`
: O conteúdo textual do label (`string`). Disponível por meio de `go.get()` e `go.set()`.

`color`
: A cor do label (`vector4`)

`outline`
: A cor do contorno do label (`vector4`)

`shadow`
: A cor da sombra do label (`vector4`)

`scale`
: A escala do label, seja um `number` para escala uniforme ou um `vector3` para escala individual ao longo de cada eixo.

`size`
: O tamanho do label (`vector3`)

```lua
function init(self)
    -- Defina o texto do componente "my_label" no mesmo objeto de jogo
    -- deste script.
    go.set("#my_label", "text", "New text")
    local text = go.get("#my_label", "text")
    print(text) -- New text
end
```

::: sidenote
`label.set_text()` e `label.get_text()` estão obsoletos em favor da propriedade `text`. As funções antigas continuam disponíveis para compatibilidade. O setter antigo enfileira uma mensagem, enquanto `go.set()` atualiza o texto imediatamente.
:::

```lua
function init(self)
    -- Define a cor do componente "my_label" no mesmo objeto de jogo
    -- que este script. A cor é um valor RGBA armazenado em um vector4.
    local grey = vmath.vector4(0.5, 0.5, 0.5, 1.0)
    go.set("#my_label", "color", grey)

    -- ...e remove o contorno, definindo seu alfa como 0...
    go.set("#my_label", "outline.w", 0)

    -- ...e escala 2x ao longo do eixo x.
    local scale_x = go.get("#my_label", "scale.x")
    go.set("#my_label", "scale.x", scale_x * 2)
end
```

## Configuração do projeto

O arquivo *game.project* tem algumas [configurações do projeto](/manuals/project-settings#label) relacionadas a labels.
