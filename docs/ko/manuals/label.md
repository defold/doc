---
title: Defold의 Label 텍스트 컴포넌트
brief: 이 매뉴얼은 게임 월드의 게임 오브젝트에서 텍스트를 사용하기 위해 Label 컴포넌트를 사용하는 방법을 설명합니다.
---

# Label

*Label* 컴포넌트는 게임 공간의 텍스트를 화면에 렌더링합니다. 기본적으로 모든 스프라이트 및 타일 그래픽과 함께 정렬되고 그려집니다. 이 컴포넌트에는 텍스트 렌더링 방식을 제어하는 여러 프로퍼티가 있습니다. Defold의 GUI도 텍스트를 지원하지만 GUI 요소를 게임 월드에 배치하는 일은 까다로울 수 있습니다. 라벨은 이 작업을 더 쉽게 해 줍니다.

## Label 만들기

Label 컴포넌트를 만들려면 게임 오브젝트를 <kbd>오른쪽 클릭</kbd>하고 <kbd>Add Component ▸ Label</kbd>을 선택합니다.

![Add label](images/label/add_label.png)

(같은 템플릿에서 여러 라벨을 인스턴스화하려면 대신 새 Label 컴포넌트 파일을 만들 수 있습니다. *Assets* 브라우저의 폴더를 <kbd>오른쪽 클릭</kbd>하고 <kbd>New... ▸ Label</kbd>을 선택한 다음, 이 파일을 원하는 게임 오브젝트에 컴포넌트로 추가합니다.)

![New label](images/label/label.png)

*Font* 프로퍼티를 사용하려는 폰트로 설정하고, *Material* 프로퍼티는 폰트 타입과 맞는 메터리얼로 설정해야 합니다.

![Font and material](images/label/font_material.png)

## 벡터 폰트와 컬러 이모지 {#vector-fonts-and-color-emoji}

Vector 폰트를 사용하려면 [벡터 폰트 설정](/manuals/font/#vector-fonts)에 따라 `.font` 리소스를 Label의 *Font* 프로퍼티에 지정하고 Label의 *Material*을 `/builtins/fonts/label-vector.material`로 설정합니다. 표시 크기는 *Font Size*로 제어합니다.

컬러 이모지는 [COLRv1 대체 폰트 및 번들 설정](/manuals/font/#color-emoji)도 완료하세요. 다음 예제는 같은 게임 오브젝트에 아이디가 `label`인 Label과 스크립트가 있다고 가정합니다. 글리프가 준비된 후에만 인사말을 표시하도록 Label의 *Text*를 비워 둡니다:

```lua
function init(self)
    local text = "Hello 😀 🍎 🚀"
    local font_resource = go.get("#label", "font")
    -- 이 공유 폰트 리소스에는 대체 폰트를 한 번만 추가합니다.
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

일반 문자는 원래 폰트를 사용하고 이모지는 추가한 컬러 폰트를 사용합니다. 다른 Label이나 GUI 텍스트 노드가 이 폰트 리소스를 공유한다면 대체 폰트를 한 곳에서 초기화하고 재사용하세요.

## Label 프로퍼티

*Id*, *Position*, *Rotation*, *Scale* 프로퍼티 외에도 다음 컴포넌트별 프로퍼티가 있습니다.

*Text*
: 라벨의 텍스트 컨텐츠입니다.

*Size*
: 텍스트 경계 상자의 크기입니다. *Line Break*가 설정되어 있으면 너비는 텍스트가 어느 지점에서 줄바꿈될지를 지정합니다.

*Color*
: 텍스트의 색상입니다.

*Outline*
: 외곽선의 색상입니다.

*Shadow*
: 그림자의 색상입니다.

::: sidenote
기본 메터리얼은 성능상의 이유로 그림자 렌더링이 비활성화되어 있습니다.
:::

*Leading*
: 줄 간격에 대한 스케일 값입니다. 값이 0이면 줄 간격이 없습니다. 기본값은 1입니다.

*Tracking*
: 글자 간격에 대한 스케일 값입니다. 기본값은 0입니다.

*Pivot*
: 텍스트의 피벗입니다. 텍스트 정렬을 변경할 때 사용합니다(아래 참고).

*Blend Mode*
: 라벨을 렌더링할 때 사용할 블렌드 모드입니다.

*Line Break*
: 이 옵션을 켜면 텍스트가 사용 가능한 공간보다 넓을 때 여러 줄로 줄바꿈합니다. 기본적으로 *Size* 프로퍼티의 너비를 사용하며, [원호나 곡선](#text-on-an-arc-or-curve)을 따라 텍스트를 배치하면 원호의 길이를 사용합니다.

*Arc Radius*와 *Arc Angle*
: 이 프로퍼티로 원호를 따라 텍스트를 배치할 수 있습니다. Arc Angle을 `0`으로 설정하면 일반적인 직사각형 텍스트 상자에 배치합니다.

*Font*
: 이 라벨에 사용할 폰트 리소스입니다.

*Material*
: 이 라벨을 렌더링할 메터리얼입니다. 폰트의 모드 또는 소스(Bitmap, SDF, Vector, BMFont)에 맞는 메터리얼을 선택하세요. 해당하는 내장 Label 메터리얼은 [폰트 메터리얼](/manuals/font/#font-materials)을 참고하세요.

### Blend modes
:[blend-modes](../shared/blend-modes.md)

### 피벗과 정렬

*Pivot* 프로퍼티를 설정하여 텍스트의 정렬 모드를 변경할 수 있습니다.

*Center*
: 피벗이 `Center`, `North`, `South`로 설정되어 있으면 텍스트가 중앙 정렬됩니다.

*Left*
: 피벗이 `West` 모드 중 하나로 설정되어 있으면 텍스트가 왼쪽 정렬됩니다.

*Right*
: 피벗이 `East` 모드 중 하나로 설정되어 있으면 텍스트가 오른쪽 정렬됩니다.

![Text alignment](images/label/align.png)

## 원호나 곡선을 따르는 텍스트 {#text-on-an-arc-or-curve}

라벨과 [GUI 텍스트 노드](/manuals/gui-text/#text-on-an-arc-or-curve)를 사용하면 원이나 스크립트로 지정한 3D 베지어 곡선을 따라 텍스트를 배치할 수 있습니다. 곡선을 따르는 텍스트에도 텍스트 셰이핑, 서식 있는 텍스트, 줄바꿈을 적용할 수 있습니다.

원을 사용하려면 에디터에서 **Arc Radius**와 **Arc Angle**을 설정하거나 런타임에 `arc_radius`와 `arc_angle` 프로퍼티를 사용합니다. 라벨의 원점은 원의 중심이며 부호가 있는 반지름 값으로 첫 번째 기준선의 위치를 로컬 단위로 정합니다. 각도는 도 단위이며 `0`은 일반 레이아웃, `360`은 원 전체입니다. **Line Break**를 켜면 원호 길이에 따라 줄바꿈합니다. 원호가 활성화되면 **Size**보다 우선합니다.

```lua
go.set("#label", "arc_radius", 160)
go.set("#label", "arc_angle", 90)
```

커스텀 경로를 사용하려면 순서대로 나열한 매듭점을 두 개 이상 [`label.set_curve()`](/ref/label/#label.set_curve)에 전달합니다. 각 매듭점의 `position`은 로컬 위치입니다. 선택적인 `in_handle`, `out_handle` 벡터는 해당 매듭점을 기준으로 한 오프셋입니다. 첫 매듭점의 `up` 벡터는 텍스트의 초기 방향을 정합니다. 매듭점마다 `roll_degrees`와 균일 배율인 `scale`도 지정할 수 있습니다.

```lua
local knots = {
    { position = { 0, 0, 0 }, out_handle = { 60, 80, 0 }, up = { 0, 1, 0 } },
    { position = { 200, 40, 0 }, in_handle = { -60, 0, 0 }, roll_degrees = 20 },
}
label.set_curve("#label", knots)
```

곡선은 원호와 **Size**보다 우선합니다. **Line Break**를 켜면 경로의 길이에 따라 줄바꿈합니다. 각 줄은 자체 기준선 오프셋으로 같은 곡선을 따릅니다. 열린 경로의 끝을 넘는 텍스트는 끝점의 접선을 따릅니다. 곡선을 닫으려면 세 번째 인자로 `{ closed = true }`를 전달합니다. 원호 또는 텍스트 상자 레이아웃으로 되돌리려면 `label.set_curve("#label", nil)`을 사용하세요.

## 런타임 조작

런타임에 라벨 텍스트를 가져오고 설정할 수 있으며, 그 밖의 여러 프로퍼티도 조작할 수 있습니다.

`text`
: 라벨의 텍스트 내용입니다(`string`). `go.get()`과 `go.set()`으로 접근할 수 있습니다.

`color`
: 라벨 색상(`vector4`)

`outline`
: 라벨 외곽선 색상(`vector4`)

`shadow`
: 라벨 그림자 색상(`vector4`)

`scale`
: 라벨 스케일입니다. 균일 스케일에는 `number`를, 각 축을 개별적으로 스케일하려면 `vector3`를 사용합니다.

`size`
: 라벨 크기(`vector3`)

```lua
function init(self)
    -- 이 스크립트와 같은 게임 오브젝트에 있는
    -- "my_label" 컴포넌트의 텍스트를 설정합니다.
    go.set("#my_label", "text", "New text")
    local text = go.get("#my_label", "text")
    print(text) -- New text
end
```

::: sidenote
`label.set_text()`와 `label.get_text()`는 더 이상 권장되지 않으며 `text` 프로퍼티로 대체되었습니다. 기존 함수는 호환성을 위해 계속 사용할 수 있습니다. 기존 setter는 메세지를 큐에 넣지만 `go.set()`은 텍스트를 즉시 갱신합니다.
:::

```lua
function init(self)
    -- 이 스크립트와 같은 게임 오브젝트에 있는 "my_label" 컴포넌트의
    -- 색상을 설정합니다. 색상은 vector4에 저장된 RGBA 값입니다.
    local grey = vmath.vector4(0.5, 0.5, 0.5, 1.0)
    go.set("#my_label", "color", grey)

    -- ...그리고 alpha를 0으로 설정하여 외곽선을 제거합니다...
    go.set("#my_label", "outline.w", 0)

    -- ...그리고 x축 방향으로 2배 스케일합니다.
    local scale_x = go.get("#my_label", "scale.x")
    go.set("#my_label", "scale.x", scale_x * 2)
end
```

## 프로젝트 설정

*game.project* 파일에는 라벨과 관련된 몇 가지 [프로젝트 설정](/manuals/project-settings#label)이 있습니다.
