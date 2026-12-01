---
title: Desarrollo Defold para la plataforma HTML5
brief: Este manual describe el proceso de creación de un juego HTML5, junto con problemas y limitaciones conocidos.
---

# Desarrollo HTML5 {#html5-development}

Defold permite crear builds de juegos para la plataforma HTML5 mediante el menú de bundling habitual, igual que para otras plataformas. Además, el juego resultante se incrusta en una página HTML normal que se puede estilizar mediante un sistema sencillo de plantillas.

El archivo *game.project* contiene la configuración específica de HTML5:

![Configuración del proyecto](images/html5/html5_project_settings.png)

## Tamaño del heap {#heap-size}

El soporte de Defold para HTML5 se basa en Emscripten (consulta http://en.wikipedia.org/wiki/Emscripten). En resumen, crea un sandbox de memoria para el heap en el que opera la aplicación. Por defecto, el motor asigna una cantidad generosa de memoria (256 MB). Esto debería ser más que suficiente para un juego típico. Como parte de tu proceso de optimización, puedes elegir usar un valor menor. Para hacerlo, sigue estos pasos:

1. Define *heap_size* con el valor que prefieras. Debe expresarse en megabytes.
2. Crea tu bundle HTML5 (consulta más abajo).

## Probar una build HTML5 {#testing-html5-build}

Para probarla, una build HTML5 necesita un servidor HTTP. Defold crea uno por ti si eliges <kbd>Project ▸ Build HTML5</kbd>.

![Build HTML5](images/html5/html5_build_launch.png)

Si quieres probar tu bundle, súbelo a tu servidor HTTP remoto o crea un servidor local, por ejemplo, usando python en la carpeta del bundle.
Python 2:

```sh
python -m SimpleHTTPServer
```

Python 3:

```sh
python -m http.server
```

o

```sh
python3 -m http.server
```

::: important
No puedes probar el bundle HTML5 abriendo el archivo `index.html` en un navegador. Esto requiere un servidor HTTP.
:::

::: important
Si ves un error `"wasm streaming compile failed: TypeError: Failed to execute ‘compile’ on ‘WebAssembly’: Incorrect response MIME type. Expected ‘application/wasm’."` en la consola, debes asegurarte de que tu servidor use el tipo MIME `application/wasm` para los archivos `.wasm`.
:::

## Crear un bundle HTML5 {#creating-html5-bundle}

Crear contenido HTML5 con Defold es sencillo y sigue el mismo patrón que todas las demás plataformas soportadas: selecciona <kbd>Project ▸ Bundle... ▸ HTML5 Application...</kbd> en el menú:

![Crear bundle HTML5](images/html5/html5_bundle.png)

Los bundles HTML5 admiten dos arquitecturas WebAssembly:

* `wasm-web` - el motor WebAssembly normal, sin threads.
* `wasm_pthread-web` - un motor WebAssembly que puede usar threads.

Puedes incluir cualquiera de las arquitecturas o ambas. Cuando se incluyen ambas, el loader selecciona `wasm_pthread-web` si el navegador y el entorno de alojamiento lo admiten, y recurre a `wasm-web` en caso contrario. Consulta el [manual de Bob](/manuals/bob/#usage) para conocer los nombres canónicos de los targets.

::: important
El motor con threads necesita `SharedArrayBuffer` en una página segura y [aislada entre orígenes](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated). Sirve el bundle mediante HTTPS (o localhost) y configura el servidor con encabezados de aislamiento entre orígenes compatibles, normalmente:

```txt
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Los recursos de otros orígenes que cargue la página también deben usar encabezados CORS o Cross-Origin-Resource-Policy compatibles. Un bundle que solo contenga `wasm_pthread-web` no puede ejecutarse si no se cumplen estos requisitos; incluye `wasm-web` como fallback si el juego puede alojarse en un sitio sin aislamiento entre orígenes.
:::

Los bundles HTML5 de Defold requieren un navegador moderno compatible con WebAssembly. Internet Explorer 11 no es compatible.

Cuando hagas click en el botón <kbd>Create bundle</kbd>, se te pedirá que selecciones una carpeta en la que crear tu aplicación. Cuando el proceso de exportación termine, encontrarás todos los archivos necesarios para ejecutar la aplicación.

## Versión del contexto WebGL {#webgl-context-version}

Selecciona el contexto gráfico solicitado mediante [`graphics.webgl_version_hint`](/manuals/project-settings/#webgl-version-hint). Su valor predeterminado es WebGL 2; solicita WebGL 1 para probar o usar ese contexto en navegadores que admitan ambas versiones.

Desde Defold 1.14.1, los shaders WebGL 1 se excluyen de forma predeterminada. Desactiva [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20) para incluirlos, tanto si solicitas WebGL 1 directamente como si permites usarlo cuando WebGL 2 no está disponible. Para solicitar WebGL 1 explícitamente, establece ambas opciones en *game.project*:

```ini
[graphics]
webgl_version_hint = 1

[shader]
exclude_gles_sm100 = 0
```

## Límites de la relación de píxeles {#pixel-ratio-limits}

`html5.min_pixel_ratio` y `html5.max_pixel_ratio` controlan cuántos píxeles de renderizado del canvas se usan por píxel CSS. El tamaño CSS del canvas determina el tamaño con el que aparece el juego en la página; su resolución de renderizado determina cuántos píxeles dibuja el motor.

Activa *High Dpi* en la sección *Display* de *game.project* para usar estos límites. La relación de píxeles del dispositivo que proporciona el navegador se restringe entonces a los límites activados. Ambos tienen el valor predeterminado `0`, que desactiva ese límite. Los valores deben ser finitos y no negativos; si ambos son positivos, el mínimo no debe superar al máximo.

Por ejemplo, limita la relación a `1.5` para reducir la resolución de renderizado en pantallas de alta densidad:

```ini
[display]
high_dpi = 1

[html5]
min_pixel_ratio = 0
max_pixel_ratio = 1.5
```

En un navegador que indique una relación de píxeles de dispositivo de `3`, un canvas mostrado a 800 × 600 píxeles CSS se renderizará a 1200 × 900 píxeles con esta configuración. Su tamaño mostrado no cambia. En un navegador que indique una relación de `1`, el mismo canvas sigue renderizándose a 800 × 600 píxeles porque el límite máximo no aumenta la relación.

También se admiten relaciones fraccionarias inferiores a `1`: por ejemplo, un máximo de `0.75` renderiza menos píxeles que el tamaño de visualización CSS. Un mínimo superior a la relación de píxeles del dispositivo del navegador aumenta la resolución de renderizado para hacer supersampling. Los límites se aplican a las cuatro opciones de *Scale Mode* sin alterar su layout CSS.

Con *High Dpi* desactivado, la relación permanece en `1`, independientemente de los límites. En HTML5, [`window.get_display_scale()`](/ref/window/#window.get_display_scale) devuelve la relación efectiva de renderizado después de aplicar el ajuste High DPI y los límites.

## Verificación de descargas {#download-verification}

El cargador reutiliza un archivo de datos guardado localmente solo si su SHA-1 coincide con el hash del bundle. Si el bundle no contiene un hash para ese archivo, el cargador vuelve a descargarlo.

El cargador HTML5 comprueba de forma predeterminada los tamaños de los archivos del motor y del archivo del juego descargados. Las comprobaciones fallidas hacen que se reintenten las descargas antes de que el cargador informe de un error:

* Los errores de red, los estados HTTP fallidos y los tamaños incorrectos en la descarga de JavaScript o WebAssembly del motor usan el límite de reintentos de `html5.retry_count`.
* La verificación de archivos del juego tiene su propio límite de reintentos para discrepancias de tamaño o SHA-1. Cada reintento de verificación vuelve a descargar las partes del archivo, con los reintentos normales de red disponibles para cada descarga.

La configuración `html5.retry_time` controla la espera entre reintentos en ambos casos.

Si tu servidor, proxy o CDN modifica intencionalmente los archivos servidos y cambia sus tamaños, desactiva la verificación de tamaño en *game.project*:

```ini
[html5]
verify_downloaded_file_size = 0
```

Desactivar **Verify Downloaded File Size** mantiene activada cualquier verificación SHA-1 incluida en el bundle. Consulta la [configuración del proyecto para HTML5](/manuals/project-settings/#verify-downloaded-file-size).

## Problemas conocidos y limitaciones {#known-issues-and-limitations}

* Hot Reload - Hot Reload no funciona en builds HTML5. Las aplicaciones Defold deben ejecutar su propio servidor web en miniatura para recibir actualizaciones desde el editor, lo que no es posible en una build HTML5.
* Chrome
  * Builds debug lentas - En builds debug de HTML5 verificamos todas las llamadas gráficas de WebGL para detectar errores. Lamentablemente, esto es muy lento al probar en Chrome. Es posible desactivarlo definiendo el campo *`Engine Arguments`* de *game.project* como `--verify-graphics-calls=false`.
* Soporte para gamepad - [Consulta la documentación de Gamepad](/manuals/input-gamepads/#gamepads-in-html5) para conocer consideraciones especiales y pasos que quizá debas seguir en HTML5.

## Personalizar el bundle HTML5 {#customizing-html5-bundle}

Cuando generas una versión HTML5 de tu juego, Defold proporciona una página web por defecto. Esta hace referencia a recursos de estilo y script que determinan cómo se presenta tu juego.

Cada vez que se exporta la aplicación, este contenido se crea de nuevo. Si quieres personalizar cualquiera de estos elementos, debes hacer modificaciones en la configuración de tu proyecto. Para hacerlo, abre *game.project* en el editor Defold y desplázate hasta la sección *html5*:

![Sección HTML5](images/html5/html5_section.png)

Hay más información sobre cada opción disponible en el [manual de configuración del proyecto](/manuals/project-settings/#html5).

::: important
No puedes modificar los archivos de la plantilla html/css por defecto en la carpeta `builtins`. Para aplicar tus modificaciones, copia/pega el archivo necesario desde `builtins` y define este archivo en *game.project*.
:::

::: important
El canvas no debería estilizarse con ningún borde ni padding. Si lo haces, las coordenadas de input del mouse serán incorrectas.
:::

En *game.project* es posible desactivar el botón `Fullscreen` y el enlace `Made with Defold`.
Defold proporciona un tema oscuro y uno claro para `index.html`. El tema claro está definido por defecto, pero es posible cambiarlo cambiando el archivo `Custom CSS`. También hay cuatro modos de escala predefinidos para elegir en el campo `Scale Mode`.

::: important
Con *High Dpi* activado en la sección *Display* de *game.project*, todos los modos de escala usan la relación efectiva de píxeles, incluidos los [límites de la relación de píxeles](#pixel-ratio-limits), para dimensionar el buffer de renderizado del canvas.
:::

### Downscale Fit y Fit {#downscale-fit-and-fit}

En el modo `Fit`, el tamaño del canvas se cambiará para mostrar todo el canvas del juego en la pantalla con las proporciones originales. La única diferencia en `Downscale Fit` es que cambia el tamaño solo si el tamaño interno de la página web es menor que el canvas original del juego, pero no escala hacia arriba cuando una página web es mayor que el canvas original del juego.

![Sección HTML5](images/html5/html5_fit.png)

### Stretch

En el modo `Stretch`, el tamaño del canvas se cambiará para llenar por completo el tamaño interno de la página web.

![Sección HTML5](images/html5/html5_stretch.png)

### No Scale
En modo `No Scale`, el ancho y alto CSS del canvas coinciden con los valores *Width* y *Height* de la sección *Display* de *game.project*. Su resolución de renderizado sigue usando la relación efectiva de píxeles.

![Sección HTML5](images/html5/html5_no_scale.png)

## Tokens

Usamos el [lenguaje de plantillas Mustache](https://mustache.github.io/mustache.5.html) para crear el archivo `index.html`. Cuando haces una build o un bundle, los archivos HTML y CSS pasan por un compilador que puede reemplazar ciertos tokens por valores que dependen de la configuración de tu proyecto. Estos tokens siempre están encerrados entre llaves dobles o triples (`{{TOKEN}}` o `{{{TOKEN}}}`), dependiendo de si las secuencias de caracteres deben escaparse o no. Esta funcionalidad puede ser útil si haces cambios frecuentes en la configuración de tu proyecto o si tienes intención de reutilizar el material en otros proyectos.

::: sidenote
Hay más información sobre el lenguaje de plantillas Mustache disponible en el [manual](https://mustache.github.io/mustache.5.html).
:::

Cualquier valor de *game.project* puede ser un token. Por ejemplo, si quieres usar el valor `Width` de la sección `Display`:

![Sección Display](images/html5/html5_display.png)

Abre *game.project* como texto y revisa `[section_name]` y el nombre del campo que quieres usar. Luego puedes usarlo como token: `{{section_name.field}}` o `{{{section_name.field}}}`.

![Sección Display](images/html5/html5_game_project.png)

Por ejemplo, en la plantilla HTML en JavaScript:

```javascript
function doSomething() {
    var x = {{display.width}};
    // ...
}
```

También tenemos los siguientes tokens personalizados:

DEFOLD_SPLASH_IMAGE
: Escribe el nombre de archivo de la imagen splash o `false` si `html5.splash_image` en *game.project* está vacío.


```css
{{#DEFOLD_SPLASH_IMAGE}}
		background-image: url("{{DEFOLD_SPLASH_IMAGE}}");
{{/DEFOLD_SPLASH_IMAGE}}
```

exe-name
: El nombre del proyecto sin símbolos no aceptados.

DEFOLD_ARCHIVE_LOCATION_PREFIX
: El prefijo de ruta del archivo del juego resuelto que usa el cargador, basado en `html5.archive_location_prefix`.

DEFOLD_ARCHIVE_LOCATION_SUFFIX
: El sufijo resuelto que se agrega a las URL del archivo del juego, basado en `html5.archive_location_suffix`.

DEFOLD_HAS_ARCHIVE_ORIGIN
: `true` cuando el prefijo del archivo especifica un origen HTTP o HTTPS, incluida una URL relativa al protocolo como `//cdn.example.com/archive`. Es `false` para prefijos de archivo relativos.

DEFOLD_ARCHIVE_ORIGIN
: El origen del archivo, incluidos el esquema, el host y el puerto opcional, o una cadena vacía si no se especifica un origen. Un prefijo relativo al protocolo produce un origen relativo al protocolo. Se usa para la indicación de preconexión.

DEFOLD_HAS_WASM_ENGINE
: `true` si el bundle incluye un motor WebAssembly, ya sea `wasm-web` o `wasm_pthread-web`.

DEFOLD_HAS_WASM_PTHREAD_ENGINE
: `true` si el bundle incluye `wasm_pthread-web`. Úsalo para evitar precargar una variante incorrecta del motor cuando el cargador elige la arquitectura en runtime.


DEFOLD_CUSTOM_CSS_INLINE
: Este es el lugar donde insertamos en línea el archivo CSS especificado en la configuración de *game.project*.


```html
<style>
{{{DEFOLD_CUSTOM_CSS_INLINE}}}
</style>
```

::: important
Es importante que este bloque en línea aparezca antes de que se cargue el script principal de la aplicación. Como incluye etiquetas HTML, esta macro debe aparecer entre llaves triples `{{{TOKEN}}}` para evitar que las secuencias de caracteres se escapen.
:::

DEFOLD_SCALE_MODE_IS_DOWNSCALE_FIT
: Este token es `true` si `html5.scale_mode` es `Downscale Fit`.

DEFOLD_SCALE_MODE_IS_FIT
: Este token es `true` si `html5.scale_mode` es `Fit`.

DEFOLD_SCALE_MODE_IS_NO_SCALE
: Este token es `true` si `html5.scale_mode` es `No Scale`.

DEFOLD_SCALE_MODE_IS_STRETCH
: Este token es `true` si `html5.scale_mode` es `Stretch`.

DEFOLD_HEAP_SIZE
: Tamaño del heap especificado en `html5.heap_size` de *game.project*, convertido a bytes.

DEFOLD_ENGINE_ARGUMENTS
: Argumentos del motor especificados en `html5.engine_arguments` de *game.project*, separados por el símbolo `,`.

build-timestamp
: Marca de tiempo de la build actual en segundos.


## Parámetros extra {#extra-parameters}

Si creas una plantilla personalizada, puedes cambiar los parámetros del cargador del motor asignando valores en el objeto global `CUSTOM_PARAMETERS`. La plantilla integrada proporciona un bloque `<script id="engine-setup">` vacío expresamente para estas personalizaciones.
::: important
Mantén el bloque `engine-setup` después del script que carga `dmloader.js` y antes del bloque `engine-start` que llama a `EngineLoader.load()`.
:::
Por ejemplo:

```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.disable_context_menu = false;
        CUSTOM_PARAMETERS.unsupported_webgl_callback = function() {
            console.log("Oh-oh. WebGL not supported...");
        };
    </script>
```

`CUSTOM_PARAMETERS` puede contener, entre otros, los siguientes campos:

```
'archive_location_filter':
    Filter function that will run for each archive path.

'unsupported_webgl_callback':
    Function that is called if WebGL is not supported.

'engine_arguments':
    List of arguments (strings) that will be passed to the engine.

'custom_heap_size':
    Number of bytes specifying the memory heap size.

'disable_context_menu':
    Disables the right-click context menu on the canvas element if true.

'retry_time':
    Pause in seconds before retry file loading after error.

'retry_count':
    How many attempts we do when trying to download a file.

'can_not_download_file_callback':
    Function that is called if you can't download file after 'retry_count' attempts.

'resize_window_callback':
    Function that is called when resize/orientationchanges/focus events happened

'start_success':
    Function that is called just before main is called upon successful load.

'update_progress':
    Function that is called as progress is updated. Parameter progress is updated 0-100.
```

## Operaciones de archivo en HTML5 {#file-operations-in-html5}

Las builds HTML5 soportan operaciones de archivo como `sys.save()`, `sys.load()` e `io.open()`, pero la forma en que estas operaciones se manejan internamente es diferente a la de otras plataformas. Cuando JavaScript se ejecuta en un navegador, no existe un concepto real de sistema de archivos y el acceso a archivos locales está bloqueado por motivos de seguridad. En su lugar, Emscripten (y por lo tanto Defold) usa [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB), una base de datos dentro del navegador usada para almacenar datos de forma persistente, para crear un sistema de archivos virtual en el navegador. La diferencia importante con el acceso al sistema de archivos en otras plataformas es que puede haber un pequeño retraso entre escribir en un archivo y que el cambio se almacene realmente en la base de datos. La consola de desarrollador del navegador normalmente te permite inspeccionar el contenido de IndexedDB.


## Pasar argumentos a un juego HTML5 {#passing-arguments-to-an-html5-game}

A veces es necesario proporcionar argumentos adicionales a un juego antes de que se inicie o mientras se inicia. Esto podría ser, por ejemplo, un id de usuario, un token de sesión o qué nivel cargar cuando el juego se inicia. Esto se puede lograr de varias formas distintas, algunas de las cuales se describen aquí.

### Argumentos del motor {#engine-arguments}

Es posible especificar argumentos adicionales del motor cuando este se configura y se carga. Estos argumentos extra del motor se pueden recuperar en runtime usando `sys.get_config_string()`. Asigna los argumentos directamente a `CUSTOM_PARAMETERS.engine_arguments` en el bloque `engine-setup` de `index.html`:


```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.engine_arguments = [
            "--config=example.foo1=bar1",
            "--config=example.foo2=bar2"
        ];
    </script>
```

Asignar un array nuevo sustituye cualquier argumento del motor configurado en *game.project*. Para conservar esos argumentos y agregar otro, usa `CUSTOM_PARAMETERS.engine_arguments.push("--config=example.foo3=bar3")`.

También puedes agregar `--config=example.foo1=bar1, --config=example.foo2=bar2` al campo *Engine Arguments* de la sección HTML5 de *game.project*. Los valores separados por comas se agregan a `CUSTOM_PARAMETERS.engine_arguments` en el archivo `dmloader.js` generado.

En tiempo de ejecución obtienes los valores así:

```lua
local foo1 = sys.get_config_string("example.foo1")
local foo2 = sys.get_config_string("example.foo2")
print(foo1) -- bar1
print(foo2) -- bar2
```


### Argumentos de query en la URL {#query-arguments-in-the-url}

Puedes pasar argumentos como parte de los parámetros de query en la URL de la página y leerlos en tiempo de ejecución:

```
https://www.mygame.com/index.html?foo1=bar1&foo2=bar2
```

```lua
local url = html5.run("window.location")
print(url)
```

Una función auxiliar completa para obtener todos los parámetros de query como una tabla de Lua:

```lua
local function get_query_parameters()
    local url = html5.run("window.location")
    -- obtiene la parte de query de la url (lo que va después de ?)
    local query = url:match(".*?(.*)")
    if not query then
        return {}
    end

    local params = {}
    -- itera sobre todos los pares clave-valor
    for kvp in query:gmatch("([^&]+)") do
        local key, value = kvp:match("(.+)=(.+)")
        params[key] = value
    end
    return params
end

function init(self)
    local params = get_query_parameters()
    print(params.foo1) -- bar1
end
```

## Optimizaciones {#optimizations}
Los juegos HTML5 suelen tener requisitos estrictos de tamaño de descarga inicial, tiempo de arranque y uso de memoria para asegurar que carguen rápido y funcionen bien en dispositivos de gama baja y conexiones lentas a internet. Para optimizar un juego HTML5, se recomienda centrarse en las siguientes áreas:

* [Uso de memoria](/manuals/optimization-memory)
* [Tamaño del motor](/manuals/optimization-size)
* [Tamaño del juego](/manuals/optimization-size)

## FAQ
:[HTML5 FAQ](../shared/html5-faq.md)
