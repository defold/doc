---
title: Linux 플랫폼용 Defold 개발
brief: 이 매뉴얼은 Linux에서 Defold 어플리케이션을 빌드하고 실행하는 방법을 설명합니다
---

# Linux 개발

Defold는 Ubuntu 24.04 LTS 이상을 지원합니다. Linux용 에디터는 x86-64에서 실행됩니다. 게임은 x86-64와 ARM64용으로 모두 번들링할 수 있습니다.

## 그래픽 백엔드 {#graphics-backends}

Defold 1.14.2부터 Linux 빌드에는 기본적으로 Vulkan과 대체 백엔드인 OpenGL이 포함됩니다. 엔진은 먼저 Vulkan을 시도합니다. Vulkan을 사용할 수 없거나 그래픽 초기화에 실패하면 x86-64에서는 OpenGL, ARM64에서는 OpenGL ES를 시도합니다. 1.14.1의 기본값은 x86-64에서 OpenGL, ARM64에서 OpenGL ES입니다.

[어플리케이션 메니페스트](/manuals/app-manifest/#graphics)의 **Graphics (Linux)**에서 **OpenGL & Vulkan**, **Vulkan**, **OpenGL** 중 하나를 선택합니다. 단일 백엔드 엔진은 포함하지 않은 백엔드로 전환할 수 없습니다. `--graphics-adapter=vulkan`처럼 엔진 인자로 백엔드를 명시하면 자동 전환이 비활성화됩니다.

1.14.2에서는 Vulkan 런타임을 동적으로 로드합니다. 따라서 Vulkan 로더가 없어도 기본 조합을 사용한 엔진은 OpenGL로 전환해 시작할 수 있습니다. Vulkan으로 실행하려면 정상 동작하는 Vulkan 로더와 호환되는 드라이버가 필요합니다. 선택된 백엔드와 초기화 실패 이유는 엔진 로그에서 확인하세요.

위 기본값은 게임 엔진에 적용됩니다. 에디터 자체의 그래픽 요구 사항은 별개입니다. 에디터 문제 해결 방법은 아래 FAQ를 참고하세요.

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
