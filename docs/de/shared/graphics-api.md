| System   | Grafik-API                 | Hinweis                  |
|----------|----------------------------|--------------------------|
| macOS    | Metal, OpenGL 3.3 oder Vulkan | Metal ist Standard; Vulkan über MoltenVK |
| Windows | OpenGL 3.3, Vulkan 1.1 oder DirectX 12 | Ab 1.14.2 ist DX12 Standard. Wähle im [Anwendungsmanifest](/manuals/app-manifest/#graphics) weitere Backends als Ausweichmöglichkeit aus. |
| Linux x86-64 | OpenGL 3.3 oder Vulkan 1.1 | Ab 1.14.2 wird Vulkan bevorzugt, mit OpenGL als Ausweichmöglichkeit. |
| Linux ARM64 | OpenGL ES oder Vulkan 1.1 | Ab 1.14.2 wird Vulkan bevorzugt, mit OpenGL ES als Ausweichmöglichkeit. |
| Android  | OpenGLES 3.0 oder Vulkan 1.1 | Optionaler Rückfall auf OpenGLES 2.0 (siehe unten) |
| iOS-Geräte | OpenGLES 3.0, Metal oder Vulkan | OpenGLES ist der Standard; Vulkan über MoltenVK |
| iOS-Simulator | Metal                | Immer Metal |
| HTML5    | WebGL 2.0 oder WebGPU        | Optionaler Rückfall auf WebGL 1.0 (siehe unten) |

In Defold 1.14.1 verwenden Windows und Linux x86-64 standardmäßig OpenGL und Linux ARM64 OpenGL ES. Die [Grafikeinstellungen des Anwendungsmanifests](/manuals/app-manifest/#graphics) beschreiben die Backend-Auswahl und das Ausweichen auf andere Backends.

Seit Defold 1.14.1 sind OpenGLES-2.0- und WebGL-1.0-Shader standardmäßig ausgeschlossen. Deaktiviere zur Unterstützung dieser Grafik-APIs [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20) in *game.project* (`shader.exclude_gles_sm100 = 0`).
