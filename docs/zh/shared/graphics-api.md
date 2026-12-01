| System   | Graphics API               | Note                     |
|----------|----------------------------|--------------------------|
| macOS    | Metal、OpenGL 3.3 或 Vulkan | 默认使用 Metal；Vulkan 通过 MoltenVK 提供 |
| Windows | OpenGL 3.3、Vulkan 1.1 或 DirectX 12 | 从 1.14.2 起默认使用 DX12；要支持回退，请在[应用清单](/manuals/app-manifest/#graphics)中选择其他后端 |
| Linux x86-64 | OpenGL 3.3 或 Vulkan 1.1 | 从 1.14.2 起优先使用 Vulkan，后备为 OpenGL |
| Linux ARM64 | OpenGL ES 或 Vulkan 1.1 | 从 1.14.2 起优先使用 Vulkan，后备为 OpenGL ES |
| Android  | OpenGLES 3.0 或 Vulkan 1.1 | 可选回退到 OpenGLES 2.0（见下文） |
| iOS 设备 | OpenGLES 3.0、Metal 或 Vulkan | 默认使用 OpenGLES；通过 MoltenVK 使用 Vulkan |
| iOS 模拟器 | Metal                | 始终使用 Metal |
| HTML5    | WebGL 2.0 或 WebGPU        | 可选回退到 WebGL 1.0（见下文） |

在 Defold 1.14.1 中，Windows 和 Linux x86-64 默认使用 OpenGL，Linux ARM64 默认使用 OpenGL ES。有关后端选择和回退行为，请参阅[应用清单中的图形设置](/manuals/app-manifest/#graphics)。

从 Defold 1.14.1 起，默认排除 OpenGLES 2.0 和 WebGL 1.0 着色器。要支持这些图形 API，请在 *game.project* 中禁用 [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20)（`shader.exclude_gles_sm100 = 0`）。
