| 시스템   | 그래픽 API                 | 참고                       |
|----------|----------------------------|--------------------------|
| macOS    | Metal, OpenGL 3.3 또는 Vulkan | 기본값은 Metal, Vulkan은 MoltenVK 사용 |
| Windows | OpenGL 3.3, Vulkan 1.1 또는 DirectX 12 | 1.14.2부터 DX12가 기본값입니다. 대체 백엔드는 [어플리케이션 메니페스트](/manuals/app-manifest/#graphics)에서 추가하세요. |
| Linux x86-64 | OpenGL 3.3 또는 Vulkan 1.1 | 1.14.2부터 Vulkan을 우선하고 OpenGL로 전환할 수 있습니다. |
| Linux ARM64 | OpenGL ES 또는 Vulkan 1.1 | 1.14.2부터 Vulkan을 우선하고 OpenGL ES로 전환할 수 있습니다. |
| Android  | OpenGLES 3.0 또는 Vulkan 1.1 | 선택적으로 OpenGLES 2.0으로 대체 가능(아래 참고) |
| iOS 기기 | OpenGLES 3.0, Metal or Vulkan | 기본값은 OpenGLES; MoltenVK를 통한 Vulkan |
| iOS 시뮬레이터 | Metal                | 항상 Metal |
| HTML5    | WebGL 2.0 또는 WebGPU        | 선택적으로 WebGL 1.0으로 대체 가능(아래 참고) |

Defold 1.14.1에서는 Windows와 Linux x86-64의 기본값이 OpenGL이며 Linux ARM64의 기본값은 OpenGL ES입니다. 백엔드 선택과 자동 전환 동작은 [어플리케이션 메니페스트의 그래픽 설정](/manuals/app-manifest/#graphics)을 참고하세요.

Defold 1.14.1 버전부터 OpenGLES 2.0과 WebGL 1.0 쉐이더는 기본적으로 제외됩니다. 이 그래픽 API를 지원하려면 *game.project*에서 [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20)을 비활성화하세요(`shader.exclude_gles_sm100 = 0`).
