---
title: Defold의 3D 모델 애니메이션 매뉴얼
brief: 이 매뉴얼은 Defold에서 3D 모델 애니메이션을 사용하는 방법을 설명합니다.
---

# 3D 모델 애니메이션

모델 컴포넌트는 glTF 파일에서 임포트한 스켈레탈 애니메이션과 morph target 애니메이션을 재생할 수 있습니다. 스켈레탈 애니메이션은 모델의 본(bone)을 사용해 모델의 버텍스에 변형을 적용합니다. blend shape 애니메이션이라고도 하는 morph target 애니메이션은 대체 버텍스 포지션에 대한 weight를 애니메이션하여 모델의 형태를 변경합니다.

애니메이션을 위해 3D 데이터를 Model로 임포트하는 방법에 대한 자세한 내용은 [모델 문서](/manuals/model)를 참고하세요.

  ![Blender 애니메이션](images/animation/blender_animation.png)
  ![Wiggle 루프](images/animation/suzanne.gif)


## 애니메이션 재생하기

모델 애니메이션은 [`model.play_anim()`](/ref/model#model.play_anim) 함수로 재생합니다. 레이어 옵션을 생략하면 기본 레이어에서 재생됩니다.

```lua
function init(self)
    -- #model에서 "wiggle" 애니메이션을 앞뒤로 시작합니다
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold는 현재 베이크된 스켈레탈 애니메이션만 지원합니다. 스켈레탈 애니메이션에는 포지션, 회전, 스케일이 별도 키로 있는 것이 아니라, 애니메이션되는 각 본의 각 키프레임마다 매트릭스가 있어야 합니다.

애니메이션도 선형 보간됩니다. 더 고급 곡선 보간을 사용한다면 애니메이션을 익스포터에서 미리 베이크해야 합니다.
:::

### Morph targets

Morph target은 같은 메쉬의 대체 형태입니다. 각 target은 position, normal, tangent 델타를 저장하며, 각 target에는 해당 형태가 얼마나 적용되는지 제어하는 blend weight가 있습니다. weight가 `0`이면 target이 아무 효과도 주지 않으며, weight가 `1`이면 target 형태 전체가 적용됩니다. 쉐이더와 에셋이 이를 고려해 작성되어 있다면 이 범위를 벗어나는 값도 과장된 효과에 유용할 수 있습니다.

Defold는 glTF 모델 데이터에서 morph target과 초기 morph weight를 임포트합니다. morph weight를 애니메이션하는 glTF 애니메이션은 모델 애니메이션 세트로 임포트되며, 스켈레탈 애니메이션처럼 [`model.play_anim()`](/ref/model#model.play_anim)으로 재생할 수 있습니다:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

모프 타겟 데이터는 단독으로 사용하거나 골격 애니메이션과 함께 사용할 수 있습니다. 모프 가중치 애니메이션은 기본 레이어에서 재생됩니다. [추가 애니메이션 레이어](#playing-multiple-animations)는 골격에만 영향을 주고 모프 가중치 트랙을 무시하므로, 별도의 모프 타겟 클립을 추가 레이어에서 재생할 수는 없습니다. 기본 레이어에서 모프 타겟 클립을 재생하면서 추가 레이어에서 골격 클립을 재생할 수 있습니다. 모델에 애니메이션 데이터만 있고 골격이 없으면 모프 타겟 애니메이션 데이터만 사용하며 추가 레이어를 사용할 수 없습니다.

그래도 스크립트에서 `model.set_blend_weights()`로 morph target weight를 설정하는 방식처럼, 다른 소스에서 오는 morph target 변경과 스켈레탈 애니메이션 재생을 결합할 수 있습니다.

스크립트에서 morph target weight를 읽고 오버라이드할 수도 있습니다. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights)는 모델에서 morph target이 있는 첫 번째 메쉬의 현재 weight를 반환합니다. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights)는 모델 안의 모든 morphed 메쉬에 스크립트 오버라이드를 적용합니다:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

weight 테이블은 메쉬의 morph target과 같은 순서로 1부터 시작하는 Lua 인덱스를 사용합니다. 추가 값은 무시되고, 테이블에 들어 있는 값보다 morph target이 더 많은 메쉬에서는 누락된 값이 0으로 처리됩니다. 스크립트 오버라이드는 해제될 때까지 매 프레임 애니메이션 뒤에 적용됩니다:

```lua
model.set_blend_weights("#model")     -- 오버라이드를 해제합니다
model.set_blend_weights("#model", nil) -- 이 방법도 오버라이드를 해제합니다
```

### 쉐이더 지원

morph target을 렌더링하려면 모델 메터리얼의 버텍스 쉐이더가 생성된 `morph_targets` 텍스쳐를 샘플링하고, 가중치가 적용된 델타를 버텍스 데이터에 적용해야 합니다. morph target 텍스쳐는 2D array texture이며, 각 morph target은 position delta, normal delta, tangent delta라는 세 개의 array layer를 사용합니다.

엔진은 현재 morph weight를 `morph_targets_weights`라는 이름의 버텍스 쉐이더 uniform에 제공합니다. 각 `vec4`는 weight 네 개를 저장하므로, `morph_targets_weights[2]`에는 morph target 여덟 개를 위한 공간이 있습니다.

다음 예제는 인스턴싱되지 않은 모델 메터리얼에서 관련된 버텍스 쉐이더 부분을 보여줍니다:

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

`#ifndef EDITOR` 래퍼가 필요한 이유는 모델 애니메이션 미리보기가 아직 에디터에서 제공되지 않아, 생성된 morph target 텍스쳐 데이터를 런타임에만 사용할 수 있기 때문입니다. 메쉬에 morph target이 더 많다면 `morph_targets_weights` 배열 크기를 늘리고 `apply_morph_target()` 호출을 더 추가하세요.

::: important
위 쉐이더 예제는 `textureSize()`를 사용하므로 OpenGL ES 2.0에서는 동작하지 않습니다.
:::

### 본 계층구조

Model 스켈레톤의 본은 내부적으로 게임 오브젝트로 표현됩니다.

런타임에 본 게임 오브젝트의 인스턴스 id를 가져올 수 있습니다. [`model.get_go()`](/ref/model#model.get_go) 함수는 지정한 본에 대한 게임 오브젝트의 id를 반환합니다.

```lua
-- wiggler 모델의 가운데 본 게임 오브젝트를 가져옵니다
local bone_go = model.get_go("#wiggler", "Bone_002")

-- 이제 이 게임 오브젝트로 유용한 작업을 수행합니다...
```

### 커서 애니메이션

모델 애니메이션을 진행하기 위해 `model.play_anim()`을 사용하는 것 외에도, *Model* 컴포넌트는 `go.animate()`로 조작할 수 있는 `cursor` 프로퍼티를 노출합니다([프로퍼티 애니메이션](/manuals/property-animation)에 대한 자세한 내용):

```lua
-- #model에 애니메이션을 설정하지만 시작하지는 않습니다
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- 커서를 애니메이션의 시작 지점으로 설정합니다
go.set("#model", "cursor", 0)
-- 커서를 0과 1 사이에서 in-out quad easing으로 pingpong 트윈합니다.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## 여러 애니메이션 동시 재생 {#playing-multiple-animations}

애니메이션 레이어를 사용하면 모델 하나에서 여러 골격 애니메이션을 동시에 재생할 수 있습니다. 예를 들어 기본 레이어에서 캐릭터가 달리는 동안 상체 레이어에서는 손을 흔들 수 있습니다. 각 레이어는 자체 애니메이션, 커서, 재생 속도, 완료 콜백을 가집니다.

[`model.animation_layer()`](/ref/model#model.animation_layer)로 레이어를 정의한 뒤 반환된 숫자 핸들을 `model.play_anim()`의 `layer` 옵션에 전달합니다. 레이어를 정의하는 것만으로는 재생이 시작되거나 모델에 연결되지 않습니다.

다음 예제에서는 모델의 애니메이션 세트에 `run`과 `wave`가 있고 골격에는 `spine`이라는 본이 있다고 가정합니다. 각 이름을 사용하는 에셋에 맞게 바꾸세요.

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

### 레이어 정의와 본 마스크 {#layer-definitions-and-bone-masks}

레이어 이름은 문자열이나 해시를 사용할 수 있습니다. `model.animation_layer()`에 전달하는 옵션으로 레이어가 포즈에 영향을 주는 방식을 정합니다.

| 옵션 | 설명 |
|---|---|
| `order` | 양의 정수로 반드시 지정합니다. 기본 레이어를 먼저 평가하고, 추가 레이어는 값이 작은 것부터 평가합니다. |
| `weight` | 영향력을 나타내는 `0`부터 `1`까지의 값으로, 기본값은 `1`입니다. 가중치가 `0`이면 포즈는 바뀌지 않지만 재생과 완료 처리는 그대로 진행됩니다. |
| `bones` | 본 이름을 문자열 또는 해시로 담은 선택적 배열입니다. 나열한 각 본과 그 하위의 모든 본이 포함됩니다. 생략하거나 빈 배열을 지정하면 모든 본에 영향을 줍니다. |

한 모델에 연결한 레이어들은 이름과 순서 값이 각각 고유해야 합니다. 본 이름은 해당 모델의 골격에 존재해야 합니다. 같은 핸들로 새 애니메이션을 재생하면 그 레이어에서 재생 중인 애니메이션을 교체합니다. 이름 또는 순서가 겹치는 다른 정의를 만들어 같은 모델에서 재생하려 하면 오류가 발생합니다.

본 마스크는 각 본의 로컬 트랜스폼을 선택합니다. 선택한 본은 부모 본의 움직임을 상속하며, 부모가 다른 레이어에서 애니메이션되는 경우에도 마찬가지입니다. 마스크 안에서 레이어 애니메이션에 없는 채널은 골격의 기본 포즈 트랜스폼을 사용합니다.

레이어는 하위 레이어들이 계산한 결과 위에 자신의 포즈를 블렌딩합니다. 가중치가 `1`이면 선택한 본을 완전히 덮어쓰고, 더 작은 가중치를 사용하면 하위 레이어 포즈와 현재 레이어 포즈 사이를 보간합니다. 가중치는 레이어 간에 정규화되지 않으며 각 레이어의 애니메이션 오프셋을 합산하지도 않습니다. 마스크가 겹치면 나중에 평가되는 레이어가 앞선 레이어의 결과를 덮어쓸 수 있습니다.

생성한 레이어 정의는 변경할 수 없습니다. 나중에 옵션 테이블을 수정해도 레이어가 바뀌지 않습니다. 하나의 핸들을 여러 모델에 재사용할 수 있으며, 서로 다른 골격이라도 선택한 본 이름이 각 골격에 있으면 됩니다. 모델마다 재생 상태를 별도로 관리하므로 한 모델에서 재생하거나 커서를 바꾸거나 레이어를 취소해도 다른 모델에는 영향을 주지 않습니다. 핸들을 사용하는 모든 코드에서 작업을 마칠 때까지 공유 정의를 유지하세요.

### 블렌딩과 재생 완료 {#blending-and-completion}

레이어 재생을 처음 시작하면 `blend_duration` 동안 영향력이 0에서 설정된 가중치까지 점차 증가합니다. 같은 레이어에서 다른 애니메이션을 재생하면 `blend_duration` 동안 두 클립이 교차 전환됩니다. 클립을 교체해도 레이어의 최초 페이드인은 다시 시작되지 않습니다. 기본 애니메이션과 다른 레이어는 독립적으로 계속 재생됩니다.

`layer` 옵션 없이 재생하면 기본 애니메이션만 바뀌며 추가 레이어는 유지됩니다.

한 번 재생하는 모드가 끝난 레이어는 다른 애니메이션을 재생하거나 취소할 때까지 마지막 포즈를 유지합니다. 재생이 완료되어도 레이어는 자동으로 제거되지 않습니다. 위 예제는 완료 콜백에서 손을 흔드는 레이어를 취소하여 달리는 애니메이션이 다시 보이게 합니다. 완료 메세지의 필드는 [완료 콜백](#completion-callbacks)을 참고하세요.

### 레이어 재생 상태 읽기와 변경 {#reading-and-changing-layer-playback}

`go.get()`과 `go.set()`의 옵션에는 레이어의 **이름 해시**를 사용합니다.

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation`은 읽기 전용입니다. `cursor`의 범위는 `0`부터 `1`까지로 정규화되며 `playback_rate`는 속도 배율입니다. 음수 배율을 지정하면 `0`으로 제한됩니다. 이 프로퍼티들은 공유 레이어 정의가 아닌 대상 모델의 재생 상태를 나타냅니다. 교차 전환 중에는 새로 들어오는 애니메이션을 가리킵니다.

옵션을 생략하면 기본 애니메이션에 접근합니다. 프로퍼티에 접근할 때는 레이어 이름을 사용하지만 `model.play_anim()`과 `model.cancel()`은 숫자 핸들을 받습니다. 핸들을 프로퍼티 키로 사용할 수는 없습니다. 프로퍼티에 접근하기 전에 레이어를 대상 모델에 연결해야 합니다. 알 수 없는 레이어나 취소한 레이어에 접근하면 오류가 발생합니다.

### 레이어 취소와 해제 {#cancelling-and-destroying-layers}

핸들을 사용하여 레이어 하나를 취소합니다.

```lua
model.cancel("#model", { layer = self.upper_body })
```

다음 포즈 업데이트에서 해당 레이어의 영향이 사라지고 기본 레이어와 나머지 레이어가 보입니다. 완료 콜백은 호출되지 않습니다. 핸들은 여전히 유효하므로 레이어를 다시 재생할 수 있습니다. 모델에 연결하지 않은 유효한 레이어를 취소해도 아무 일도 일어나지 않습니다.

레이어를 지정하지 않고 `model.cancel("#model")`을 호출하면 해당 모델의 모든 애니메이션이 취소되고 기본 포즈가 현재 상태로 고정되며 추가 레이어가 모두 제거됩니다.

정의가 더 이상 필요하지 않으면 [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer)로 해제합니다. 다음 포즈 업데이트부터 레이어의 영향을 없애려면 핸들을 해제하기 전에 레이어를 취소하세요.

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

핸들을 해제하면 무효화되므로 이후에는 이 핸들로 재생, 취소, 해제를 호출할 수 없습니다. 이미 재생 중인 모델의 애니메이션은 중단되지 않습니다. 모델은 레이어가 연결되어 있는 동안 정의를 유지하며 재생이 끝나 마지막 포즈를 유지하는 동안도 마찬가지입니다. 레이어가 연결되어 있으면 이름으로 프로퍼티에 계속 접근할 수 있습니다. 핸들을 해제한 뒤에도 레이어 인자 없이 `model.cancel()`을 호출하거나 해당 모델을 삭제 또는 다시 로드하면 남은 레이어를 제거할 수 있습니다.

숫자 핸들을 버리거나 Lua 가비지 컬렉션을 실행하는 것만으로는 정의가 해제되지 않습니다. 첫 번째 예제의 `final()`처럼 명시적으로 해제하세요. 명시적으로 해제하지 않은 정의는 스크립트 컨텍스트를 종료할 때 해제됩니다.

<a id="completion-callbacks"></a>

## 완료 콜백

`model.play_anim()` 함수는 마지막 인자로 선택적 Lua 콜백을 받습니다. 한 번 재생하는 모드의 애니메이션이 끝날 때 호출됩니다. 반복 재생 시에는 호출되지 않으며, `model.cancel()`로 취소하거나 같은 레이어에서 다른 애니메이션으로 교체해도 이전 콜백이 호출되지 않습니다. 콜백으로 애니메이션이 끝날 때 이벤트를 발생시키거나 다음 애니메이션을 이어서 재생할 수 있습니다.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- 애니메이션 완료
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

콜백은 `animation_id`와 `playback` 필드가 있는 [`model_animation_done`](/ref/model#model_animation_done) 메세지를 받습니다. 추가 레이어에서는 `message.layer`에 레이어 이름의 해시가 들어 있으므로 여러 레이어에서 같은 클립을 재생해도 구분할 수 있습니다. 기본 애니메이션에서는 `message.layer`가 없습니다(`nil`).

콜백을 생략하면 재생을 시작한 스크립트로 메세지를 보내므로 `on_message()`에서 처리할 수 있습니다.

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

## 재생 모드

애니메이션은 한 번만 재생하거나 루프로 재생할 수 있습니다. 애니메이션이 재생되는 방식은 재생 모드에 의해 결정됩니다:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
