---
title: Manifiesto de la aplicación
brief: Este manual describe cómo se puede usar el manifiesto de la aplicación para excluir funcionalidades del motor.
---

# Manifiesto de la aplicación {#app-manifest}

El manifiesto de la aplicación controla qué funcionalidades y backends se enlazan con el motor. Se recomienda excluir las funcionalidades que no se usan porque reduce el tamaño binario final del juego. El manifiesto de la aplicación también contiene opciones de compilación, como las versiones mínimas de navegador compatibles con HTML5 y los ajustes de memoria de WebAssembly.

![](images/app_manifest/create-app-manifest.png)

## Aplicar el manifiesto {#applying-the-manifest}

En `game.project`, asigna el manifiesto en **Native Extension → App Manifest**.

## Físicas 2D (`Physics 2D`) {#physics-2d}

Selecciona qué implementación de Box2D incluir:

* **Box2D Version 3** - Incluye Box2D 3. Es opcional y puede producir resultados de simulación diferentes a los de la implementación heredada, por lo que los proyectos existentes podrían necesitar reajustar sus opciones de físicas.
* **Box2D (Legacy Defold version)** - Incluye la implementación heredada de Box2D de Defold. Es la predeterminada.
* **None** - Excluye las físicas 2D.

Los ajustes del solver de Box2D son específicos de cada versión. Consulta las [opciones de proyecto de Box2D](/manuals/project-settings/#box2d) para más detalles.

## Físicas 3D (`Physics 3D`) {#physics-3d}

Selecciona qué motor de físicas 3D incluir.

* **Bullet** - Incluye Bullet 3D. Es la opción predeterminada.
* **Box3D** - Incluye Box3D y su módulo Lua `b3d`.
* **None** - Excluye las físicas 3D.

Para ejecutar una simulación 3D, abre `game.project` y establece [Physics → Type](/manuals/project-settings/#physics) en `3D`. Consulta la [guía de configuración y migración de Box3D](/manuals/physics/#box3d) para más detalles.

## Rig + modelo (`Rig + Model`) {#rig-model}

Controla la funcionalidad de rig y modelo, o selecciona None para excluir por completo modelo y rig. (Consulta la documentación de [`Model`](https://defold.com/manuals/model/#model-component)).


## Excluir grabación (`Exclude Record`) {#exclude-record}

Excluye la grabación nativa de MP4, el [módulo Lua `recorder`](/ref/recorder/) y el servicio HTTP de grabación de las builds de depuración de escritorio. La grabación ya se omite en builds release, headless, móviles y web. Consulta el [manual de grabación](/manuals/recording) para conocer el procedimiento.


## Profiler {#profiler}

Controla cuándo se enlaza la funcionalidad del profiler con el motor:

* **Debug Only** - Incluye el profiler solo en builds debug. Es el valor predeterminado.
* **None** - Excluye la funcionalidad del profiler de todas las variantes de build.
* **Always** - Incluye el profiler tanto en builds debug como release.

El ajuste del manifiesto de la aplicación controla si el código del profiler se enlaza con una build. Los ajustes de `profiler` en *game.project* controlan su comportamiento en runtime. Aprende a usar las funciones disponibles en el [manual de profiling](/manuals/profiling/).


## Sonido {#sound}

Los controles de sonido determinan qué sistema de sonido y decodificadores se enlazan con el motor.

Defold usa de forma predeterminada el decodificador escalar de Vorbis. Para activar SIMD, edita la sección `context` de la plataforma de destino en el manifiesto de la aplicación. Añade `decoder_ogg` a `libs` y `decoder_ogg_nosimd` a `excludeLibs`.

### Excluir sonido (`Exclude Sound`) {#exclude-sound}

Excluye todas las capacidades de reproducción de sonido del motor.

### Excluir decodificador de sonido: WAV (`Exclude Sound Decoder: WAV`) {#exclude-sound-decoder-wav}

Excluye el soporte para recursos de sonido WAV.

### Excluir decodificador de sonido: OGG (`Exclude Sound Decoder: OGG`) {#exclude-sound-decoder-ogg}

Excluye el soporte para recursos de sonido Ogg Vorbis.

### Incluir decodificador de sonido: Opus (`Include Sound Decoder: Opus`) {#include-sound-decoder-opus}

Incluye soporte para recursos de sonido Ogg Opus. El decodificador Opus se excluye de forma predeterminada, por lo que esta opción debe activarse antes de poder reproducir recursos `.opus`. Consulta el [manual de sonido](/manuals/sound/) para conocer los formatos compatibles.


## Excluir input (`Exclude Input`) {#exclude-input}

Excluye todo el manejo de input del motor.


## Excluir GUI (`Exclude GUI`) {#exclude-gui}

Elimina del motor los recursos, componentes y soporte Lua de GUI. Activa esta opción solo si el proyecto no usa escenas ni scripts GUI. Los componentes Label siguen disponibles. Esta opción está desactivada de forma predeterminada.


## Excluir efectos de partículas (`Exclude Particle FX`) {#exclude-particle-fx}

Elimina los recursos y componentes de efectos de partículas y el módulo Lua `particlefx`. También elimina el soporte de nodos de partículas en escenas GUI; las escenas GUI sin nodos de partículas siguen siendo compatibles. Elimina las referencias a efectos de partículas y las llamadas a sus APIs antes de activar esta opción. Está desactivada de forma predeterminada.


## Excluir tilemaps (`Exclude Tilemaps`) {#exclude-tilemaps}

Elimina los recursos y componentes de tilemap y el módulo Lua `tilemap`. Activa esta opción solo si el proyecto no usa componentes tilemap ni sus APIs. Las tile sources usadas por otros componentes siguen disponibles. Esta opción está desactivada de forma predeterminada.


## Excluir Live Update (`Exclude Live Update`) {#exclude-live-update}

Excluye la [funcionalidad Live Update](/manuals/live-update) del motor.


## Excluir módulo `image` (`Exclude Image`) {#exclude-image}

Excluye del motor el módulo de script `image` [enlace](https://defold.com/ref/image/).


## Excluir módulo `types` (`Exclude Types`) {#exclude-types}

Excluye del motor el módulo de script `types` [enlace](https://defold.com/ref/types/).


## Excluir transcodificador Basis (`Exclude Basis Transcoder`) {#exclude-basis-transcoder}

Excluye del motor la [biblioteca de compresión de texturas](/manuals/texture-profiles) Basis Universal.


## Usar Android Support Lib (`Use Android Support Lib`) {#use-android-support-lib}

Usa la Android Support Library obsoleta en lugar de Android X. [Más información](https://defold.com/manuals/android/#using-androidx).


## Gráficos (`Graphics`) {#graphics}

Selecciona los backends gráficos que se incluirán para cada plataforma. Una opción combinada incluye varios backends para que el motor pueda usar otro si el preferido no está disponible. Incluir más backends aumenta el tamaño del motor.

Windows y Linux usan campos independientes. La opción **DX12** selecciona DirectX 12 en Windows.

| Campo | Plataformas | Opciones | Predeterminado |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

Los valores predeterminados de Linux y Windows de esta tabla se aplican desde Defold 1.14.2. En la versión 1.14.1, Linux usa OpenGL por defecto (OpenGL ES en ARM64) y Windows usa OpenGL. Para seguir usando un backend concreto al actualizar, selecciónalo explícitamente en el manifiesto de la aplicación.

En Linux, la opción combinada predeterminada da prioridad a Vulkan y usa OpenGL en x86-64 u OpenGL ES en ARM64 como alternativa. La opción **OpenGL** en Linux ARM64 usa el backend OpenGL ES. En Android, la opción combinada predeterminada también da prioridad a Vulkan y usa OpenGL ES como alternativa. Windows solo incluye DX12 por defecto. Selecciona una opción combinada como **OpenGL & DX12** para incluir una alternativa.

Desde Defold 1.14.2, si el backend preferido no puede abrir su ventana o crear su contexto gráfico, la selección automática intenta usar otro backend incluido y compatible. Para ello, el motor debe incluir otro backend. Un argumento explícito del motor como `--graphics-adapter=vulkan` solicita únicamente ese backend y desactiva la selección automática de alternativas. No incorpora un backend excluido por el manifiesto.

macOS usa el backend nativo Metal de forma predeterminada. La opción **Vulkan** en macOS e iOS usa Vulkan mediante MoltenVK. El simulador de iOS (`arm64_sim-ios`) siempre usa Metal, independientemente de la opción **Graphics (iOS)** seleccionada para los dispositivos.

## Usar el sistema completo de layout de texto (`Use full text layout system`) {#use-full-text-layout-system}

Si está activado (`true`), incluye el sistema completo de layout de texto para dar forma al texto, incluidos los idiomas que se escriben de derecha a izquierda. Activa esta opción para generar fuentes TrueType (`.ttf`) u OpenType (`.otf`) en runtime, y establece *Glyph Generation* en **Dynamic** en cada recurso de fuente que lo necesite. La generación dinámica admite los modos **SDF** y **Vector**. Consulta el [manual de fuentes](/manuals/font/#enabling-runtime-fonts).


## Usar texto enriquecido (`Use Rich Text`) {#use-rich-text}

Incluye el análisis de marcado de texto enriquecido y efectos de estilo para labels y texto GUI. Esta opción está activada de forma predeterminada. Desactívala para reducir el tamaño del motor cuando el proyecto solo necesite texto sin formato. Los labels y el texto GUI siguen siendo compatibles, pero el marcado se muestra como texto sin formato en lugar de aplicar formato o efectos.


## Versiones mínimas del navegador {#minimum-browser-versions}

Los campos YAML **`minSafariVersion`**, **`minFirefoxVersion`** y **`minChromeVersion`** especifican las versiones mínimas de navegador para las que compila Emscripten. Los valores predeterminados actuales y las versiones mínimas compatibles difieren entre los targets sin threads y con threads:

| Target | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

Especifica los valores personalizados en el contexto del target correspondiente. El target con threads también tiene [requisitos de alojamiento](/manuals/html5/#creating-html5-bundle) adicionales. Consulta la referencia de ajustes de Emscripten para [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version), [`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version) y [`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version).

## Memoria inicial (HTML5) {#initial-memory-html5}
Nombre del campo YAML: **`initialMemory`**
Valor predeterminado: **33554432**

La cantidad inicial de memoria asignada a la aplicación web, en bytes. El valor debe ser múltiplo del tamaño de página de WebAssembly (64 KiB). Consulta el ajuste [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory) de Emscripten.

Esta opción proporciona el valor predeterminado en tiempo de compilación. El valor [`html5.heap_size`](/manuals/html5/#heap-size) de *game.project* lo sobrescribe en runtime.

## Tamaño del stack (HTML5) {#stack-size-html5}
Nombre del campo YAML: **`stackSize`**
Valor predeterminado: **5242880**

El tamaño del stack de la aplicación, en bytes. Consulta el ajuste [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size) de Emscripten.
