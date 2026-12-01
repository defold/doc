---
title: Defold のラベルテキストコンポーネント
brief: このマニュアルでは、ラベルコンポーネントを使って、ゲームワールド内のゲームオブジェクトでテキストを表示する方法を説明します。
---

# ラベル {#label}

*ラベル（Label）* コンポーネント（component）は、ゲーム空間内のテキストを画面に描画します。デフォルトでは、すべてのスプライト（sprite）およびタイルグラフィックスと一緒に並べ替えられ、描画されます。このコンポーネントには、テキストの描画方法を制御する一連のプロパティがあります。Defold の GUI はテキストをサポートしていますが、GUI 要素をゲームワールド（game world）に配置するのは難しい場合があります。ラベルを使うと、この配置が容易になります。

## ラベルの作成 {#creating-a-label}

ラベルコンポーネントを作成するには、ゲームオブジェクト（game object）を <kbd>右クリック</kbd> し、<kbd>Add Component ▸ Label</kbd> を選択します。

![ラベルの追加](images/label/add_label.png)

（同じテンプレートから複数のラベルのインスタンスを作成したい場合は、代わりに新しいラベルコンポーネントファイルを作成することもできます。*Assets* ブラウザーでフォルダーを <kbd>右クリック</kbd> して <kbd>New... ▸ Label</kbd> を選択し、そのファイルを任意のゲームオブジェクトにコンポーネントとして追加します）

![新しいラベル](images/label/label.png)

*Font* プロパティに使用するフォントを設定し、*Material* プロパティには、必ずフォントの種類に合ったマテリアル（material）を設定します。

![フォントとマテリアル](images/label/font_material.png)

## ベクターフォントとカラー絵文字 {#vector-fonts-and-color-emoji}

Vector フォントを使うには、[ベクターフォントの設定](/manuals/font/#vector-fonts)に従い、Label の *Font* に `.font` リソースを割り当て、*Material* を `/builtins/fonts/label-vector.material` に設定します。表示サイズは *Font Size* で制御します。

カラー絵文字では、[COLRv1 のフォールバックとバンドルの設定](/manuals/font/#color-emoji)も完了してください。以下の例では、ID が `label` の Label と、同じゲームオブジェクト上のスクリプトを想定します。グリフの準備ができてから挨拶を表示するよう、Label の *Text* は空にします。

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

通常の文字は元のフォントを、絵文字は追加したカラーフォントを使います。ほかの Label や GUI テキストノードがこのフォントリソースを共有する場合は、1か所でフォールバックを初期化し、再利用してください。

## ラベルのプロパティ {#label-properties}

*Id*、*Position*、*Rotation*、*Scale* プロパティに加えて、次のコンポーネント固有のプロパティがあります。

*Text*
: ラベルのテキスト内容です。

*Size*
: テキストのバウンディングボックスのサイズです。*Line Break* が設定されている場合、幅によってテキストを折り返す位置が指定されます。

*Color*
: テキストの色です。

*Outline*
: 輪郭の色です。

*Shadow*
: 影の色です。

::: sidenote
デフォルトのマテリアルでは、パフォーマンス上の理由から影の描画が無効になっていることに注意してください。
:::

*Leading*
: 行間の倍率を指定する数値です。値が 0 の場合、行間はなくなります。デフォルトは 1 です。

*Tracking*
: 字間の倍率を指定する数値です。デフォルトは 0 です。

*Pivot*
: テキストのピボット（pivot）です。テキストの揃え方を変更するために使います（下記参照）。

*Blend Mode*
: ラベルの描画時に使用するブレンドモード（blend mode）です。

*Line Break*
: 有効にすると、利用可能な幅より長いテキストを複数行に折り返します。既定では *Size* プロパティの幅を使い、[円弧や曲線](#text-on-an-arc-or-curve)に沿ってテキストを配置する場合はその弧長を使います。

*Arc Radius* と *Arc Angle*
: テキストを円弧に沿って配置します。Arc Angle を `0` にすると、通常の直線的なテキストボックスに配置されます。

*Font*
: このラベルに使用するフォントリソースです。

*Material*
: このラベルの描画に使うマテリアルです。フォントのモードまたはソース（Bitmap、SDF、Vector、BMFont）に合うものを選択します。対応する組み込みの Label 用マテリアルは、[フォントのマテリアル](/manuals/font/#font-materials)を参照してください。

### ブレンドモード {#blend-modes}
:[blend-modes](../shared/blend-modes.md)

### ピボットとテキストの揃え方 {#pivot-and-alignment}

*Pivot* プロパティを設定すると、テキストの揃え方を変更できます。

*中央揃え*
: ピボットが `Center`、`North`、`South` に設定されている場合、テキストは中央揃えになります。

*左揃え*
: ピボットが `West` 系のいずれかのモードに設定されている場合、テキストは左揃えになります。

*右揃え*
: ピボットが `East` 系のいずれかのモードに設定されている場合、テキストは右揃えになります。

![テキストの揃え方](images/label/align.png)

## 円弧や曲線に沿ったテキスト {#text-on-an-arc-or-curve}

ラベルと [GUI テキストノード](/manuals/gui-text/#text-on-an-arc-or-curve)では、円またはスクリプトで定義した 3D ベジェ曲線に沿ってテキストを配置できます。曲線に沿って配置する場合も、テキストシェーピング、リッチテキスト書式、改行を適用できます。

円に沿って配置するには、エディターの **Arc Radius** と **Arc Angle**、または実行時の `arc_radius` と `arc_angle` プロパティを設定します。ラベルの原点が円の中心で、符号付きの半径により、最初のベースラインの位置がローカル単位で決まります。角度は `0`（通常のレイアウト）から `360`（全円）までの度数で指定します。**Line Break** が有効なら、弧長に応じて折り返します。円弧を適用すると **Size** より優先されます。

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

独自のパスには、順序付けた 2 つ以上のノットを [`label.set_curve()`](/ref/label/#label.set_curve) に渡します。各ノットにはローカル座標の `position` があります。任意のベクトル `in_handle` と `out_handle` はそのノットからのオフセットです。最初のノットの `up` ベクトルでテキストの初期方向を設定します。ノットには `roll_degrees` と均一な `scale` も指定できます。

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

曲線は円弧と **Size** より優先されます。**Line Break** を有効にするとパスの長さで折り返し、各行はベースラインの位置をずらして同じ曲線に沿います。開いたパスの端を越えるテキストは端点の接線に沿って配置されます。曲線を閉じるには第 3 引数に `{ closed = true }` を渡します。円弧またはテキストボックスに戻すには `label.set_curve("#label", nil)` を使います。

## 実行時の操作 {#runtime-manipulation}

ラベルのテキストや、その他のさまざまなプロパティを取得、設定して、実行時にラベルを操作できます。

`text`
: ラベルのテキスト内容（`string`）です。`go.get()` と `go.set()` で操作できます。

`color`
: ラベルの色です（`vector4`）。

`outline`
: ラベルの輪郭の色です（`vector4`）。

`shadow`
: ラベルの影の色です（`vector4`）。

`scale`
: ラベルのスケールです。均等に拡大縮小する場合は `number`、各軸に沿って個別に拡大縮小する場合は `vector3` を使います。

`size`
: ラベルのサイズです（`vector3`）。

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
`label.set_text()` と `label.get_text()` は非推奨となり、代わりに `text` プロパティを使います。従来の関数は互換性のために残っています。従来の設定関数はメッセージをキューに追加しますが、`go.set()` はテキストを即座に更新します。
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

## プロジェクト設定 {#project-configuration}

*game.project* ファイルには、ラベルに関するいくつかの [プロジェクト設定](/manuals/project-settings#label) があります。
