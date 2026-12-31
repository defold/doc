---
title: 네이티브 익스텐션 - Defold SDK
brief: 이 매뉴얼은 네이티브 익스텐션을 만들 때 Defold SDK로 작업하는 방법을 설명합니다.
---

# Defold SDK

Defold SDK에는 네이티브 익스텐션을 선언하고, 어플리케이션이 실행되는 저수준 네이티브 플랫폼 레이어 및 게임 로직이 작성되는 고수준 Lua 레이어와 연동하는 데 필요한 기능이 포함되어 있습니다.

## 사용법

C++ 익스텐션은 통합 `dmsdk/sdk.h` 헤더 파일을 포함할 수 있습니다.

```cpp
#include <dmsdk/sdk.h>
```

통합 헤더에는 C++ 선언이 포함되어 있으므로 C 소스 파일에서는 포함할 수 없습니다. C 소스 파일은 필요한 개별 C 호환 `.h` 헤더를 포함해야 합니다. 예:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

현재 dmSDK의 일부만 순수 C 인터페이스를 제공하며, 모든 C++ 서브시스템에 대응하는 C 인터페이스가 있는 것은 아닙니다. 사용 가능한 함수와 타입은 [C API 개요](/ref/overview_defoldc/)와 [C++ API 개요](/ref/overview_defoldcpp/)에 문서화되어 있습니다. Defold SDK 헤더는 각 Defold [GitHub 릴리스](https://github.com/defold/defold/releases)마다 별도의 `defoldsdk_headers.zip` 아카이브로 포함되어 있습니다. 원하는 에디터에서 코드 완성에 이 헤더를 사용할 수 있습니다.

macOS에서 Defold는 게임 창에 AppKit을 사용합니다. 확장 기능에서 GLFW 창을 사용했다면 `<dmsdk/graphics/graphics_native.h>`를 포함하고 `dmGraphics::GetNativeOSXNSView()`를 호출하여 창의 콘텐츠 뷰(`NSView`)를 가져오세요.

## 1.14.2에서 그래픽 어댑터 설치하기 {#graphics-adapter-installation-in-1142}

일반적으로 엔진이 익스텐션을 초기화하기 전에 그래픽 어댑터를 설치합니다. 다음 변경 사항은 그래픽 초기화를 직접 관리하는 커스텀 엔진 호스트와 네이티브 코드에 적용됩니다. 일반 익스텐션에서는 엔진의 기존 그래픽 컨텍스트를 사용하세요.

Defold 1.14.2부터 `dmGraphics::InstallAdapter()`는 `bool` 대신 `dmGraphics::Result`를 반환합니다. 성공을 나타내는 `dmGraphics::RESULT_OK`의 값은 0입니다. 성공 여부를 불리언 값으로 검사하던 코드를 다음과 같이 명시적 비교로 바꾸세요.

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

반환값의 의미는 다음과 같습니다.

| 결과 | 의미 |
|---|---|
| `RESULT_OK` | 어댑터를 설치했습니다. |
| `RESULT_ADAPTER_UNAVAILABLE` | 요청에 해당하는 어댑터가 등록되어 있지 않습니다. 자동 선택 시에는 등록된 어댑터가 하나도 없습니다. |
| `RESULT_ADAPTER_UNSUPPORTED` | 해당 어댑터가 등록되어 있지만 지원되지 않습니다. 자동 선택 시에는 등록된 어댑터 중 지원되는 것이 없습니다. |

인자가 없는 `InstallAdapter()`는 등록된 어댑터 중 지원되는 최우선 어댑터를 선택합니다. `InstallAdapter(family)`는 요청한 계열만 고려하며 다른 계열로 전환하지 않습니다. `ADAPTER_FAMILY_NONE`은 자동 선택을 요청하지 않습니다. 자동 선택 시에는 인자가 없는 오버로드를 사용하세요.

설치 시에는 어댑터 지원 여부만 확인하며 윈도우 또는 그래픽 컨텍스트를 만들지 않습니다. 따라서 설치에 성공해도 이후 컨텍스트 생성에 성공한다는 보장은 없습니다. 시작 시 대체 백엔드로 전환하는 절차는 엔진이 별도로 처리합니다. 어댑터를 변경하거나 `dmGraphics::Finalize()`를 호출하기 전에 기존 그래픽 컨텍스트를 삭제하세요. 현재 어댑터를 다시 설치하면 초기화를 건너뛰고 성공을 반환합니다.

이 변경으로 추가된 API는 [그래픽 SDK 선언](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h)을 참고하세요.
