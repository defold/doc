---
title: Defold의 3D 모델
brief: 이 매뉴얼은 3D 모델, 스켈레톤, 애니메이션을 게임에 가져오는 방법을 설명합니다.
---

# 모델 컴포넌트

Defold는 기본적으로 3D 엔진입니다. 2D 메터리얼만으로 작업하더라도 모든 렌더링은 3D에서 수행되며, 화면에는 직교 투영으로 표시됩니다. Defold에서는 3D 에셋, 즉 _모델_을 컬렉션에 포함해 완전한 3D 컨텐츠를 사용할 수 있습니다. 3D 에셋만 사용해 순수한 3D 게임을 만들 수도 있고, 원하는 대로 3D와 2D 컨텐츠를 섞을 수도 있습니다.

## 모델 컴포넌트 생성하기

모델 컴포넌트는 다른 게임 오브젝트 컴포넌트와 같은 방식으로 생성합니다. 두 가지 방법이 있습니다:

- *Assets* 브라우저의 원하는 위치를 <kbd>마우스 오른쪽 버튼으로 누르고</kbd> <kbd>New... ▸ Model</kbd>을 선택해 *Model file*을 만듭니다.
- *Outline* 뷰에서 게임 오브젝트를 <kbd>마우스 오른쪽 버튼으로 누르고</kbd> <kbd>Add Component ▸ Model</kbd>을 선택해 컴포넌트를 게임 오브젝트에 직접 내장합니다.

![Model in game object](images/model/model_gltf.png)

모델을 만들고 나면 여러 프로퍼티를 지정해야 합니다:

### 모델 프로퍼티 {#model-properties}

*Id*, *Position*, *Rotation* 프로퍼티 외에 다음 컴포넌트별 프로퍼티가 있습니다:

*Scene*
: 모델의 지오메트리를 담은 glTF *.gltf* 또는 *.glb* 파일입니다. morph target이 포함되어 있으면 씬과 함께 임포트합니다. 이 프로퍼티의 이전 이름은 *Mesh*였습니다.

*Mesh*
: 선택한 *Scene*의 이름 있는 메쉬를 선택하는 옵션입니다. 비워 두면 임포트된 트랜스폼을 적용한 전체 씬을 렌더링합니다. 메쉬를 선택하면 glTF 노드 트랜스폼 없이 로컬 좌표로 해당 메쉬를 한 번 렌더링합니다. 모델 컴포넌트나 게임 오브젝트의 위치, 회전, 스케일로 선택한 메쉬를 배치하세요.

*Create GO Bones*
: 모델의 각 본(bone)에 대해 게임 오브젝트를 생성하려면 이 값을 체크합니다. 이 게임 오브젝트를 사용해 무기 같은 다른 게임 오브젝트를 손 본 등에 붙일 수 있습니다.

*Skeleton*
: 이 프로퍼티는 애니메이션에 사용할 스켈레톤이 들어 있는 glTF *.gltf* 또는 *.glb* 파일을 참조해야 합니다. Defold는 계층구조에 단일 루트 본이 필요하다는 점에 유의하세요.

*Animations*
: 모델에 사용할 애니메이션이 들어 있는 *Animation Set File*로 설정합니다.

*Default Animation*
: 모델에서 자동으로 재생될 애니메이션입니다(애니메이션 세트에서 가져옴).

위 프로퍼티 외에도 모델의 각 메쉬에 메터리얼을 할당하는 필드가 있습니다:

*Material*
: 모델에 적합한 메터리얼을 설정합니다. glTF 메터리얼 프로퍼티의 물리 기반 렌더링에는 내장 `gltf` 메터리얼을, 일반 모델 셰이딩에는 내장 `model` 메터리얼을 사용하거나 직접 만든 커스텀 메터리얼을 사용하세요. [아래의 메터리얼 변형](#material)과 [PBR 매뉴얼](/manuals/physically-based-rendering/#built-in-pbr-materials)을 참고하세요.

메터리얼에 따라 하나 이상의 텍스쳐 프로퍼티가 있습니다:

*Texture*
: *Assets* 창에서 독립된 텍스쳐 또는 glTF나 GLB 파일에 포함된 이미지를 선택합니다. 독립된 Radiance `.hdr` 이미지도 여기에 할당할 수 있습니다. 미리보기 동작과 호환되는 프로파일은 [HDR 소스 텍스쳐](/manuals/texture-profiles/#hdr-source-textures)를 참고하세요.

glTF 또는 GLB *Scene*을 선택하거나 *Mesh* 선택을 바꾸면 메터리얼과 텍스쳐 바인딩 채우기를 제안할 수 있습니다. <kbd>Auto Fill</kbd>은 기존 바인딩을 소스의 바인딩으로 교체하고, <kbd>Keep Current</kbd>는 새 씬이나 메쉬 선택을 적용하면서 기존 바인딩을 유지합니다. [모델 임포트 절차](/manuals/importing-models/#using-a-model)를 참고하세요.
Defold는 빌드 시 모델 지오메트리를 준비합니다. 컴파일된 지오메트리가 동일한 모델은 각자의 트랜스폼, 메터리얼 바인딩, 메시 선택을 유지하면서 지오메트리 버퍼를 공유할 수 있습니다.


## 에디터 조작

모델 컴포넌트를 배치한 뒤에는 일반 *Scene Editor* 도구로 컴포넌트 및/또는 이를 감싸는 게임 오브젝트를 자유롭게 편집하고 조작하여 원하는 대로 모델을 이동, 회전, 확대/축소할 수 있습니다.

## 런타임 조작

여러 함수와 프로퍼티를 통해 런타임에 모델을 조작할 수 있습니다(사용 방법은 [API 문서](/ref/model/)를 참조하세요).

![Wiggler ingame](images/model/runtime.png)

### 런타임 애니메이션

Defold는 런타임에 애니메이션을 제어하는 강력한 지원을 제공합니다. 자세한 내용은 [모델 애니메이션 매뉴얼](/manuals/model-animation)을 참고하세요:

```lua
local play_properties = { blend_duration = 0.1 }
model.play_anim("#model", "jump", go.PLAYBACK_ONCE_FORWARD, play_properties)
```

애니메이션 레이어를 사용하면 모델에서 여러 골격 애니메이션을 동시에 재생할 수 있습니다. 예를 들어 기본 레이어에서는 달리는 동작을, 상체에 마스크를 적용한 레이어에서는 손을 흔드는 동작을 재생할 수 있습니다. [`model.animation_layer()`](/ref/model#model.animation_layer)로 정의를 생성하고 핸들을 `model.play_anim()`의 `layer` 옵션에 전달합니다. 전체 예제, 본 마스크, 블렌딩, 레이어 정리 방법은 [여러 애니메이션 동시 재생](/manuals/model-animation#playing-multiple-animations)을 참고하세요.

애니메이션 재생 커서는 직접 조작하거나 프로퍼티 애니메이션 시스템을 통해 애니메이션할 수 있습니다:

```lua
-- run 애니메이션 설정
model.play_anim("#model", "run", go.PLAYBACK_NONE)
-- 커서 애니메이션
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_LINEAR, 10)
```

모델은 glTF morph target 애니메이션도 사용할 수 있습니다. morph target weight는 다른 모델 애니메이션처럼 `model.play_anim()`으로 애니메이션되며, 런타임에 [`model.get_blend_weights()`](/ref/model#model.get_blend_weights)와 [`model.set_blend_weights()`](/ref/model#model.set_blend_weights)를 사용해 읽거나 오버라이드할 수 있습니다. 자세한 내용은 모델 애니메이션 매뉴얼의 [morph target 섹션](/manuals/model-animation#morph-targets)을 참고하세요.

### 프로퍼티 변경

모델에는 `go.get()` 및 `go.set()`으로 조작할 수 있는 여러 프로퍼티도 있습니다:

`animation`
: 현재 모델 애니메이션입니다(`hash`). 읽기 전용입니다. 애니메이션은 `model.play_anim()`으로 변경합니다(위 참조).

`cursor`
: 정규화된 애니메이션 커서입니다(`number`).

`material`
: 모델 메터리얼입니다(`hash`). 메터리얼 리소스 프로퍼티와 `go.set()`을 사용해 변경할 수 있습니다. 예제는 [API 레퍼런스](/ref/model/#material)를 참고하세요.

`playback_rate`
: 애니메이션 재생 속도입니다(`number`).

`textureN`
: N이 0-15인 모델 텍스쳐입니다(`hash`). `go.get()`으로 이 프로퍼티를 읽고, 텍스쳐 리소스 프로퍼티와 `go.set()`을 사용해 변경할 수 있습니다. Defold는 드로우마다 최대 16개의 텍스쳐를 지원하지만, 텍스쳐 sampler 제한이 더 작은 그래픽 어댑터에서는 쉐이더가 사용할 수 있는 수가 더 적을 수 있습니다.

`animation`, `cursor`, `playback_rate` 프로퍼티는 기본적으로 기본 애니메이션을 가리킵니다. 추가 레이어에 접근하려면 이름 해시를 `key`로 사용하세요.

```lua
local cursor = go.get("#model", "cursor", { key = hash("upper_body") })
go.set("#model", "playback_rate", 0.5, { key = hash("upper_body") })
```

레이어는 이 모델에 연결되어 있어야 합니다. `go.PLAYBACK_NONE`으로 시작한 레이어도 자동으로 재생이 진행되지는 않지만 프로퍼티에 접근할 수 있습니다. 프로퍼티에는 `model.animation_layer()`가 반환한 핸들 대신 레이어 이름으로 접근합니다. [레이어 재생 상태 읽기와 변경](/manuals/model-animation#reading-and-changing-layer-playback)을 참고하세요.


## 메터리얼 {#material}

3D 소프트웨어에서는 보통 색상이나 텍스쳐 같은 프로퍼티를 오브젝트 버텍스에 설정할 수 있습니다. 이 정보는 3D 소프트웨어에서 익스포트하는 glTF *.gltf* 또는 *.glb* 파일에 들어갑니다. 게임의 요구사항에 따라 오브젝트에 적합하고 _성능이 좋은_ 메터리얼을 선택하거나 만들어야 합니다. 메터리얼은 오브젝트 렌더링을 위한 _쉐이더 프로그램_ 과 파라미터 집합을 결합합니다.

`/builtins/materials/`에서 다음 내장 메터리얼을 사용할 수 있습니다:

| 모델 타입 | 일반 모델 셰이딩 | glTF PBR 셰이딩 |
|---|---|---|
| 정적, 인스턴싱 없음 | `model.material` | `gltf.material` |
| 정적, 인스턴싱 사용 | `model_instanced.material` | `gltf_instanced.material` |
| 스킨드(애니메이션), 인스턴싱 없음 | `model_skinned.material` | `gltf_skinned.material` |
| 스킨드(애니메이션), 인스턴싱 사용 | `model_skinned_instanced.material` | `gltf_skinned_instanced.material` |

`gltf` 메터리얼은 임포트된 glTF 메터리얼 데이터를 사용해 내장 metallic/roughness 조명을 제공합니다. 텍스쳐 바인딩, 조명, 커스텀 쉐이더는 [PBR 매뉴얼](/manuals/physically-based-rendering/#built-in-pbr-materials)을 참고하세요.

이 내장 메터리얼은 모두 로컬 버텍스 공간을 사용합니다. 스킨드 모델에서는 로컬 버텍스 공간을 사용해야 버텍스 쉐이더가 본 행렬 텍스쳐를 통해 GPU에서 스키닝을 수행할 수 있으며, 모델 인스턴싱에도 로컬 버텍스 공간이 필요합니다. 따라서 GPU 스키닝이나 인스턴싱 모델용 커스텀 메터리얼은 *Local* 버텍스 공간 설정을 사용해야 합니다.

본 행렬 캐시는 `RGBA32F` 텍스쳐를 사용합니다. 활성 그래픽 어댑터가 이 텍스쳐 형식을 지원하지 않으면 Defold는 로컬 공간 메터리얼을 사용하는 애니메이션 Model 컴포넌트를 생성할 수 없습니다. 따라서 OpenGL ES 2.0과 WebGL 1.0에서는 어댑터의 부동 소수점 텍스쳐 확장 지원 여부에 따라 달라집니다. 이를 지원하지 않는 어댑터와 호환하려면 CPU 스키닝을 사용하고 모델 인스턴싱을 사용할 수 없는 커스텀 월드 공간 메터리얼을 사용하세요. 캐시 크기는 [Model 프로젝트 설정](/manuals/project-settings/#model)에서 조정할 수 있습니다.

모델용 커스텀 메터리얼을 만들어야 한다면 [메터리얼 문서](/manuals/material)를 참고하세요. [쉐이더 매뉴얼](/manuals/shader)에는 쉐이더 프로그램이 어떻게 동작하는지에 대한 정보가 있습니다.


### 메터리얼 상수 {#material-constants}

{% include shared/material-constants.md component='model' variable='tint' %}

`tint`
: 모델의 색조(tint)입니다(`vector4`). `vector4`는 x, y, z, w가 각각 빨강, 초록, 파랑, 알파 색조에 대응하는 tint를 표현하는 데 사용됩니다.


## 렌더링

기본 렌더 스크립트는 내장 model 및 glTF 메터리얼을 포함하여 `model` 태그가 있는 메터리얼을 그립니다. 커스텀 렌더 스크립트에서는 일치하는 프레디킷을 만들고 씬에 적합한 뷰와 투영으로 그립니다. 예:

  ```lua

  function init(self)
    self.model_pred = render.predicate({"model"})
    ...
  end

  function update()
    ...
    render.set_depth_mask(true)
    render.enable_state(graphics.STATE_DEPTH_TEST)
    render.set_projection(stretch_projection(-1000, 1000))  -- 직교
    render.draw(self.model_pred)
    render.set_depth_mask(false)
    ...
  end
  ```

렌더 스크립트가 어떻게 동작하는지에 대한 자세한 내용은 [렌더 문서](/manuals/render)를 참고하세요.
