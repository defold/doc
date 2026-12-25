---
title: 어플리케이션 메니페스트
brief: 이 매뉴얼은 어플리케이션 메니페스트를 사용해 엔진에서 기능을 제외하는 방법을 설명합니다.
---

# 어플리케이션 메니페스트

어플리케이션 메니페스트는 엔진에 링크할 기능과 백엔드를 제어합니다. 사용하지 않는 기능을 제외하면 게임의 최종 바이너리 크기가 줄어들기 때문에 권장됩니다. 또한 지원되는 최소 HTML5 브라우저 버전과 WebAssembly 메모리 설정 같은 빌드 타임 옵션도 포함합니다.

![](images/app_manifest/create-app-manifest.png)

## 메니페스트 적용 {#applying-the-manifest}

`game.project`의 **Native Extension → App Manifest**에서 메니페스트를 지정합니다.

## Physics 2D

포함할 Box2D 구현을 선택합니다.

* **Box2D Version 3** - Box2D 3을 포함합니다. 이 버전은 선택적으로 활성화하며 레거시 구현과 다른 시뮬레이션 결과를 만들 수 있으므로 기존 프로젝트의 물리 설정을 다시 조정해야 할 수 있습니다.
* **Box2D (Legacy Defold version)** - 레거시 Defold Box2D 구현을 포함합니다. 기본값입니다.
* **None** - 2D 물리를 제외합니다.

Box2D solver 설정은 버전마다 다릅니다. 자세한 내용은 [Box2D 프로젝트 설정](/manuals/project-settings/#box2d)을 참고하세요.

## Physics 3D

포함할 3D 물리 엔진을 선택합니다.

* **Bullet** - Bullet 3D를 포함합니다. 기본값입니다.
* **Box3D** - Box3D와 `b3d` Lua 모듈을 포함합니다.
* **None** - 3D 물리를 제외합니다.

3D 시뮬레이션을 실행하려면 `game.project`의 [Physics → Type](/manuals/project-settings/#physics)을 `3D`로 설정합니다. 자세한 내용은 [Box3D 설정 및 마이그레이션 가이드](/manuals/physics/#box3d)를 참고하세요.

## Rig + Model

리그와 모델 기능을 제어하거나 None을 선택해 모델과 리그를 완전히 제외합니다. ([`Model`](https://defold.com/manuals/model/#model-component) 문서를 참고하세요).


## Exclude Record

데스크톱 디버그 빌드에서 네이티브 MP4 녹화, [`recorder` Lua 모듈](/ref/recorder/), 녹화 HTTP 서비스를 제외합니다. 릴리스, 헤드리스, 모바일, 웹 빌드에서는 원래 녹화를 포함하지 않습니다. 사용 절차는 [녹화 매뉴얼](/manuals/recording)을 참고하세요.

## Profiler

프로파일러 기능을 엔진에 링크할 시점을 제어합니다.

* **Debug Only** - 디버그 빌드에만 프로파일러를 포함합니다. 기본값입니다.
* **None** - 모든 빌드 variant에서 프로파일러 기능을 제외합니다.
* **Always** - 디버그 빌드와 릴리스 빌드 모두에 프로파일러를 포함합니다.

app manifest 설정은 프로파일러 코드를 빌드에 링크할지 제어합니다. *game.project*의 `profiler` 설정은 런타임 프로파일러 동작을 제어합니다. 사용할 수 있는 기능은 [프로파일링 매뉴얼](/manuals/profiling/)을 참고하세요.


## Sound

사운드 설정은 엔진에 링크할 사운드 시스템과 decoder를 제어합니다.

Defold는 기본적으로 스칼라 방식의 Vorbis 디코더를 사용합니다. SIMD를 활성화하려면 App Manifest에서 대상 플랫폼의 `context`를 편집하세요. `libs`에 `decoder_ogg`를, `excludeLibs`에 `decoder_ogg_nosimd`를 추가하세요.

### Exclude Sound

엔진에서 모든 사운드 재생 기능을 제외합니다.

### Exclude Sound Decoder: WAV

WAV 사운드 리소스 지원을 제외합니다.

### Exclude Sound Decoder: OGG

Ogg Vorbis 사운드 리소스 지원을 제외합니다.

### Include Sound Decoder: Opus

Ogg Opus 사운드 리소스 지원을 포함합니다. Opus decoder는 기본적으로 제외되므로 `.opus` 리소스를 재생하려면 이 옵션을 활성화해야 합니다. 지원되는 형식은 [사운드 매뉴얼](/manuals/sound/)을 참고하세요.


## Exclude Input

엔진에서 모든 입력 처리를 제외합니다.


## Exclude GUI

엔진에서 GUI 리소스, 컴포넌트, Lua 지원을 제거합니다. 프로젝트에서 GUI 씬이나 GUI 스크립트를 사용하지 않을 때만 활성화하세요. Label 컴포넌트는 계속 사용할 수 있습니다. 이 옵션은 기본적으로 비활성화되어 있습니다.


## Exclude Particle FX

파티클 이펙트 리소스, 컴포넌트, `particlefx` Lua 모듈을 제거합니다. GUI 씬의 파티클 노드 지원도 제거되지만 파티클 노드가 없는 GUI 씬은 계속 지원됩니다. 이 옵션을 활성화하기 전에 파티클 이펙트 참조와 해당 API 호출을 제거하세요. 기본적으로 비활성화되어 있습니다.


## Exclude Tilemaps

타일맵 리소스, 컴포넌트, `tilemap` Lua 모듈을 제거합니다. 프로젝트에서 타일맵 컴포넌트나 해당 API를 사용하지 않을 때만 활성화하세요. 다른 컴포넌트에서 사용하는 타일 소스는 계속 사용할 수 있습니다. 이 옵션은 기본적으로 비활성화되어 있습니다.


## Exclude Live Update

엔진에서 [Live Update 기능](/manuals/live-update)을 제외합니다.


## Exclude Image

엔진에서 `image` 스크립트 모듈 [link](https://defold.com/ref/image/)를 제외합니다.


## Exclude Types

엔진에서 `types` 스크립트 모듈 [link](https://defold.com/ref/types/)를 제외합니다.


## Exclude Basis Transcoder

엔진에서 Basis Universal [텍스쳐 압축 라이브러리](/manuals/texture-profiles)를 제외합니다.


## Use Android Support Lib

Android X 대신 더 이상 사용되지 않는 Android Support Library를 사용합니다. [자세한 정보](https://defold.com/manuals/android/#using-androidx).


## Graphics

각 플랫폼에 포함할 그래픽 백엔드를 선택합니다. 여러 백엔드를 조합하면 엔진이 우선하는 백엔드를 사용할 수 없을 때 다른 백엔드로 대체할 수 있습니다. 더 많은 백엔드를 포함할수록 엔진 크기가 커집니다.

Windows와 Linux는 별도의 필드를 사용합니다. **DX12** 옵션은 Windows에서 DirectX 12를 선택합니다.

| 필드 | 플랫폼 | 선택 | 기본값 |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

표의 Linux 및 Windows 기본값은 Defold 1.14.2부터 적용됩니다. 1.14.1에서 Linux의 기본값은 OpenGL(ARM64에서는 OpenGL ES)이며 Windows의 기본값은 OpenGL입니다. 업그레이드 후에도 특정 백엔드를 계속 사용하려면 어플리케이션 메니페스트에서 직접 선택하세요.

Linux의 기본 조합에서는 Vulkan을 먼저 시도하고, 사용할 수 없으면 x86-64에서는 OpenGL, ARM64에서는 OpenGL ES로 전환합니다. Linux ARM64에서 **OpenGL**을 선택하면 OpenGL ES 백엔드를 사용합니다. Android의 기본 조합도 Vulkan을 우선하고 OpenGL ES로 전환합니다. Windows는 기본적으로 DX12만 포함하므로 대체 백엔드가 필요하면 **OpenGL & DX12** 같은 조합을 선택하세요.

Defold 1.14.2부터 자동 선택 시 우선순위가 높은 백엔드가 윈도우를 열거나 그래픽 컨텍스트를 생성하지 못하면 엔진에 포함된 다른 지원 백엔드를 시도합니다. 대체 백엔드가 엔진에 포함되어 있어야 전환할 수 있습니다. `--graphics-adapter=vulkan`처럼 엔진 인자로 백엔드를 지정하면 해당 백엔드만 요청하며 자동 전환이 비활성화됩니다. 이 인자로 메니페스트에서 제외한 백엔드를 추가할 수는 없습니다.

macOS는 기본적으로 네이티브 Metal 백엔드를 사용합니다. macOS와 iOS의 **Vulkan** 옵션은 MoltenVK를 통해 Vulkan을 사용합니다. iOS 시뮬레이터(`arm64_sim-ios`)는 기기용 **Graphics (iOS)** 설정에 관계없이 항상 Metal을 사용합니다.

## Use full text layout system

활성화하면(`true`) 오른쪽에서 왼쪽으로 쓰는 언어를 포함하여 텍스트 셰이핑을 위한 전체 텍스트 레이아웃 시스템을 포함합니다. TrueType(`.ttf`) 또는 OpenType(`.otf`) 폰트를 런타임에 생성하려면 이 옵션을 활성화하고, 필요한 각 폰트 리소스의 *Glyph Generation*을 **Dynamic**으로 설정하세요. 동적 생성은 **SDF**와 **Vector** 모드를 모두 지원합니다. 자세한 내용은 [폰트 매뉴얼](/manuals/font/#enabling-runtime-fonts)을 참고하세요.

## Use Rich Text

라벨과 GUI 텍스트를 위한 리치 텍스트 파싱과 스타일 효과를 포함합니다. 이 옵션은 기본적으로 활성화되어 있습니다. 프로젝트에 일반 텍스트만 필요하다면 비활성화하여 엔진 크기를 줄일 수 있습니다. 라벨과 GUI 텍스트는 계속 지원되지만 마크업에 서식이나 효과가 적용되지 않고 일반 텍스트로 렌더링됩니다.


## 최소 브라우저 버전

YAML 필드 **`minSafariVersion`**, **`minFirefoxVersion`**, **`minChromeVersion`**은 Emscripten이 대상으로 하는 최소 브라우저 버전을 지정합니다. 현재 기본값과 지원되는 최소 버전은 non-threaded 타겟과 threaded 타겟에서 서로 다릅니다.

| 타겟 | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

관련 타겟의 context에서 override를 지정하세요. threaded 타겟에는 추가 [호스팅 요구 사항](/manuals/html5/#creating-html5-bundle)도 있습니다. Emscripten 설정 레퍼런스의 [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version), [`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version), [`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version)을 참고하세요.

## Initial memory (HTML5)
YAML 필드 이름: **`initialMemory`**
기본값: **33554432**

웹 어플리케이션에 처음 할당되는 메모리의 바이트 수입니다. 값은 WebAssembly 페이지 크기(64 KiB)의 배수여야 합니다. Emscripten의 [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory) 설정을 참고하세요.

이 옵션은 컴파일 타임 기본값을 제공합니다. *game.project*의 [`html5.heap_size`](/manuals/html5/#heap-size) 값이 런타임에 이 값을 덮어씁니다.

## Stack size (HTML5)
YAML 필드 이름: **`stackSize`**
기본값: **5242880**

어플리케이션 스택의 바이트 크기입니다. Emscripten의 [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size) 설정을 참고하세요.
