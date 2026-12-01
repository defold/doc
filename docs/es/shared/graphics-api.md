| Sistema | API gráfica                | Nota                      |
|---------|----------------------------|---------------------------|
| macOS    | Metal, OpenGL 3.3 o Vulkan | Metal es el predeterminado; Vulkan mediante MoltenVK |
| Windows  | OpenGL 3.3, Vulkan 1.1 o DirectX 12 | Desde 1.14.2 se usa DX12 por defecto. Selecciona backends adicionales en el [manifiesto de la aplicación](/manuals/app-manifest/#graphics) para disponer de alternativas. |
| Linux x86-64 | OpenGL 3.3 o Vulkan 1.1 | Desde 1.14.2 se da prioridad a Vulkan, con OpenGL como alternativa. |
| Linux ARM64  | OpenGL ES o Vulkan 1.1   | Desde 1.14.2 se da prioridad a Vulkan, con OpenGL ES como alternativa. |
| Android  | OpenGLES 3.0 o Vulkan 1.1 | Cambio opcional a OpenGLES 2.0 (consulta más abajo) |
| Dispositivos iOS | OpenGLES 3.0, Metal o Vulkan | OpenGLES es el predeterminado; Vulkan mediante MoltenVK |
| Simulador de iOS | Metal                | Siempre Metal |
| HTML5    | WebGL 2.0 o WebGPU        | Cambio opcional a WebGL 1.0 (consulta más abajo) |

En Defold 1.14.1, Windows y Linux x86-64 usan OpenGL por defecto, y Linux ARM64 usa OpenGL ES. Consulta los [ajustes gráficos del manifiesto de la aplicación](/manuals/app-manifest/#graphics) para ver cómo se seleccionan los backends y sus alternativas.

Desde Defold 1.14.1, los shaders OpenGLES 2.0 y WebGL 1.0 se excluyen de forma predeterminada. Para admitir estas API gráficas, desactiva [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20) en *game.project* (`shader.exclude_gles_sm100 = 0`).
