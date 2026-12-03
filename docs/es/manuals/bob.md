---
title: Manual del constructor de proyectos Defold
brief: Bob es una herramienta de línea de comando para crear builds de proyectos Defold. Este manual explica cómo usar la herramienta.
---

# Bob el constructor {#bob-the-builder}

Bob es una herramienta de línea de comando para crear builds de proyectos Defold fuera del flujo de trabajo normal del editor.

Bob puede crear datos (correspondientes al paso de build al seleccionar el elemento de menú del editor <kbd>Project ▸ Build</kbd>), crear archivos de datos y crear bundles de aplicación independientes y distribuibles (correspondientes a las opciones del elemento de menú del editor <kbd>Project ▸ Bundle ▸ ...</kbd>)

Bob se distribuye como un archivo _JAR_ de Java que contiene todo lo necesario para hacer la build. Puedes encontrar la distribución más reciente de *bob.jar* en la [página de GitHub Releases](https://github.com/defold/defold/releases). Selecciona un release y luego descarga *bob/bob.jar*. Necesitarás OpenJDK 25 para ejecutarlo.

Mirrors compatibles de OpenJDK 25:
* [OpenJDK 25 by Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 by Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Si estás en Windows, necesitas el instalador de archivo `.msi` para OpenJDK.

## Uso {#usage}

Bob se ejecuta desde una shell o desde la línea de comando invocando `java` (o `java.exe` en Windows) y proporcionando el archivo Java de bob como argumento:

```text
$ java -jar bob.jar --help
usage: bob [options] [commands]
 -a,--archive                            DEPRECATED! Accepted and ignored
    --all-packages                       Build or bundle Base and all
                                         external packages
 -ar,--architectures <arg>               Comma separated list of
                                         architectures to include for the
                                         platform
    --archive-resource-padding <arg>     The alignment of the resources in
                                         the game archive. Default is 4
 -bf,--bundle-format <arg>               Which formats to create the
                                         application bundle in. Comma
                                         separated list. (Android: 'apk'
                                         and 'aab')
    --binary-output <arg>                Location where built engine
                                         binary will be placed. Default is
                                         "<build-output>/<platform>/"
 -bo,--bundle-output <arg>               Bundle output directory
 -br,--build-report <arg>                DEPRECATED! Use
                                         --build-report-json instead
 -brhtml,--build-report-html <arg>       Filepath where to save a build
                                         report as HTML
 -brjson,--build-report-json <arg>       Filepath where to save a build
                                         report as JSON
    --bundle-report-html <arg>           Filepath where to save a standalone
                                         archive package report after bundling
    --build-artifacts <arg>              If left out, will default to
                                         build the engine. Choices:
                                         'engine', 'plugins', 'library'.
                                         Comma separated list
    --build-input <arg>                  Project resource path to build
                                         instead of game.project. May be
                                         specified more than once. More
                                         than one occurrence is allowed
    --build-input-file <arg>             File containing project resource
                                         paths to build instead of
                                         game.project. May be specified
                                         more than once. More than one
                                         occurrence is allowed
    --build-server <arg>                 The build server (when using
                                         native extensions)
    --build-server-header <arg>          Additional build server header to
                                         set. More than one occurrence is
                                         allowed
 -ce,--certificate <arg>                 DEPRECATED! Use --keystore
                                         instead
 -d,--debug                              DEPRECATED! Use --variant=debug
                                         instead
    --debug-ne-upload                    Outputs the files sent to build
                                         server as upload.zip
    --debug-output-glsl <arg>            Force build GLSL shaders
    --debug-output-hlsl <arg>            Force build HLSL shaders
    --debug-output-msl <arg>             Force build Metal shaders
    --debug-output-spirv <arg>           Force build SPIR-V shaders
    --debug-output-wgsl <arg>            Force build WGSL shaders
    --defoldsdk <arg>                    What version of the defold sdk
                                         (sha1) to use
    --download-size-report <arg>         Filepath where to save the
                                         estimated Google Play download
                                         size as JSON (Android)
 -e,--email <arg>                        User email
 -ea,--exclude-archive                   Exclude resource archives from
                                         application bundle. Use this to
                                         create an empty Defold
                                         application for use as a build
                                         target
    --exclude-build-folder <arg>         DEPRECATED! Use '.defignore' file
                                         instead
    --experimental-path-minification     Minimizes resource path names in
                                         order to save bundle size.
 -h,--help                               This help message
 -i,--input <arg>                        DEPRECATED! Use --root instead
    --identity <arg>                     Sign identity (iOS)
 -kp,--key-pass <arg>                    Password of the deployment key if
                                         different from the keystore
                                         password (Android)
 -ks,--keystore <arg>                    Deployment keystore used to sign
                                         APKs (Android)
 -ksa,--keystore-alias <arg>             The alias of the signing key+cert
                                         you want to use (Android)
 -ksp,--keystore-pass <arg>              Password of the deployment
                                         keystore (Android)
 -l,--liveupdate <arg>                   DEPRECATED! Use --all-packages or
                                         --package instead
    --max-cpu-threads <arg>              Max count of threads that bob.jar
                                         can use
 -mp,--mobileprovisioning <arg>          mobileprovisioning profile (iOS)
    --ne-build-dir <arg>                 Specify a folder with includes or
                                         source, to build a specific
                                         library. More than one occurrence
                                         is allowed
    --ne-output-name <arg>               Specify a library target name
 -o,--output <arg>                       Output directory. Default is
                                         "build/default"
    --package <arg>                      Build or bundle a named package.
                                         May be repeated
 -p,--platform <arg>                     Platform (when building and
                                         bundling)
 -pk,--private-key <arg>                 DEPRECATED! Use --keystore
                                         instead
 -r,--root <arg>                         Build root directory. Default is
                                         current directory
    --resource-cache-local <arg>         Path to local resource cache
    --resource-cache-remote <arg>        URL to remote resource cache
    --resource-cache-remote-pass <arg>   Password/token to authenticate
                                         access to the remote resource
                                         cache
    --resource-cache-remote-user <arg>   Username to authenticate access
                                         to the remote resource cache
    --settings <arg>                     Path to a game project settings
                                         file. The settings files are
                                         applied left to right. More than
                                         one occurrence is allowed
    --strip-executable                   Strip the dmengine of debug
                                         symbols (when bundling iOS or
                                         Android)
 -tc,--texture-compression               Use texture compression as
                                         specified in texture profiles
 -tp,--texture-profiles <arg>            DEPRECATED! Use
                                         --texture-compression instead
 -u,--auth <arg>                         User auth token
    --use-async-build-server             DEPRECATED! Asynchronous build is
                                         now the default
    --use-lua-bytecode-delta             Use byte code delta compression
                                         when building for multiple
                                         architectures
    --use-uncompressed-lua-source        Use uncompressed and unencrypted
                                         Lua source code instead of byte
                                         code
    --use-vanilla-lua                    DEPRECATED! Use
                                         --use-uncompressed-lua-source
                                         instead
 -v,--verbose                            Verbose output
    --variant <arg>                      Specify debug, release or
                                         headless version of dmengine
                                         (when bundling)
    --version                            Prints the version number to the
                                         output
    --with-sha1                          Generate (and verify) sha1
                                         signatures from build artifacts
                                         (when bunding for web)
    --with-symbols                       Generate the symbol file (if
                                         applicable)
```

`--texture-compression` es un switch sin valor. Inclúyelo para activar la compresión seleccionada por los perfiles de textura; omítelo para desactivar la compresión de texturas. La forma antigua `--texture-compression=true` todavía se acepta. La forma antigua `--texture-compression=false` se ignora y genera una advertencia; omite el switch en su lugar.

Comandos disponibles:

`clean`
: Elimina los archivos construidos en el directorio de build.

`distclean`
: Elimina todos los archivos en el directorio de build.

`build`
: Compila los recursos accesibles desde las raíces de compilación seleccionadas y guarda su grafo de dependencias como `game.graph.json` en el directorio de salida de la compilación. La raíz predeterminada es `game.project`. Usa `--build-input` o `--build-input-file` para especificar otras raíces. Con un [manifiesto de archivo](/manuals/archive-manifest/), las reglas de los paquetes también pueden seleccionar recursos. El comando `build` genera los recursos compilados que empaqueta `bundle`.

`bundle`
: Empaqueta los recursos compilados y, si seleccionaste Base, genera el bundle de la aplicación para la plataforma que indiques con `--platform`. Bob da a la aplicación el nombre del proyecto y la coloca en el directorio de salida de la compilación o en el que indiques con `--bundle-output`. La variante predeterminada del motor es `release`. Usa `--variant debug` si necesitas un ejecutable de depuración y `--exclude-archive` para generar la aplicación sin contenido.

`resolve`
: Resuelve todas las dependencias de bibliotecas externas.

Plataformas y arquitecturas disponibles:

`x86_64-macos`
: macOS 64 bits

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows 64 bits

`x86_64-linux`
: Linux 64 bits

`arm64-linux`
: Linux ARM64 para Raspberry Pi y dispositivos portátiles basados en Linux.

`arm64_sim-ios`
: iOS Simulator en Macs con Apple Silicon. Los bundles para el simulador no usan una identidad de firmado de código ni un perfil provisional, por lo que se ignoran `--identity` y `--mobileprovisioning`.

`arm64-ios`
: iOS 64 bits. De forma predeterminada, el valor del argumento `--architectures` es `arm64-ios`.

`armv7-android`
: Android con las arquitecturas disponibles `armv7-android` de 32 bits, `arm64-android` de 64 bits y `x86_64-android` de 64 bits. De forma predeterminada, el valor del argumento `--architectures` es `armv7-android,arm64-android`. La arquitectura `x86_64-android` es opcional (principalmente útil para emuladores de Android, ChromeOS y Windows Subsystem for Android) y debe añadirse explícitamente.

`wasm-web`
: HTML5 con las arquitecturas disponibles `wasm-web` y `wasm_pthread-web`. De forma predeterminada, el valor del argumento `--architectures` es `wasm-web`.

De forma predeterminada, Bob busca un proyecto en el directorio actual y construye en *build/default* los recursos alcanzables desde `game.project`. Los recursos sin referencias no se compilan. Si el código carga archivos sin procesar por su ruta durante el runtime, inclúyelos mediante la [configuración de proyecto Custom Resources](/manuals/project-settings/#custom-resources); los demás recursos de Defold necesitan una referencia alcanzable desde una raíz de build.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Puedes ejecutar varios comandos juntos. En este ejemplo, Bob resuelve las bibliotecas, limpia el directorio de salida, compila los recursos y crea el bundle de la aplicación para macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Compilar y crear el bundle en etapas separadas {#separate-build-and-bundle-stages}

Si ejecutas los comandos en procesos o etapas de integración continua separados, conserva el directorio de salida de la compilación, incluido `game.graph.json`. Usa el mismo proyecto, directorio de salida, plataforma, arquitecturas, variante y configuración del compilador en ambos comandos. Durante el empaquetado, Bob lee el manifiesto de archivo actual y usa el grafo guardado. Vuelve a compilar si cambian los recursos fuente o si las reglas del manifiesto seleccionan recursos que aún no figuran en el grafo.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Si usas `--experimental-path-minification`, pásalo a ambos comandos y conserva `minified_paths.json` con los resultados de la compilación. Bob valida la correspondencia de rutas guardada y te avisa si debes volver a compilar.

### Seleccionar paquetes de archivo {#selecting-archive-packages}

Usa la misma selección para `build` y `bundle` si los ejecutas por separado. Consulta cómo definir paquetes en el [manual de manifiestos de archivo](/manuals/archive-manifest/).

| Selección | Resultado del empaquetado |
| --- | --- |
| Sin opciones de selección | Una aplicación autónoma cuyo paquete Base incluye el contenido de los paquetes externos. |
| `--all-packages` | La aplicación con Base y todos los paquetes externos por separado. |
| `--package base` | Solo la aplicación con Base, sin los paquetes externos. Los recursos necesarios para el arranque permanecen en Base. |
| `--package common --package halloween` | Solo los paquetes externos indicados. Agrega `--package base` si también necesitas la aplicación. |

`--all-packages` no acepta ningún valor. Usa esta opción por sí sola o repite `--package <name>` para seleccionar paquetes. `--package` es incompatible con `--all-packages`, `--build-input` y `--build-input-file`. Las compilaciones selectivas conservan los demás resultados compilados. El empaquetado vuelve a crear los paquetes seleccionados y conserva los archivos de salida de los demás.

`--archive` (`-a`) está obsoleto y se ignora. `--liveupdate yes` selecciona todos los paquetes y `--liveupdate no` mantiene la selección predeterminada. Ambos valores generan un aviso de obsolescencia. Una selección explícita de paquetes tiene prioridad. En proyectos con la configuración antigua de Live Update, puedes seleccionar el contenido externo con `--package liveupdate`.

Usa `--bundle-report-html <file>` con `bundle` para ver el contenido de los paquetes y el tamaño de los archivos generados. `--build-report-html` y `--build-report-json` informan sobre los recursos compilados durante `build`. Consulta los [informes de compilación y de empaquetado](/manuals/profiling/#build-reports).


## Servidor de build {#build-server}

Bob selecciona el servidor de build predeterminado para extensiones nativas según el canal de lanzamiento de su distribución:

| Canal de release de Bob | Servidor de build predeterminado |
|---|---|
| `stable` | `https://build.defold.com` |
| Cualquier otro canal, incluidos `beta` y `alpha` | `https://build-stage.defold.com` |

Ejecuta `java -jar bob.jar --version` para mostrar el canal de release junto con la versión de Bob y la información de build. La opción `--variant` controla la variante de build del motor y no cambia este canal de release.

Pasa `--build-server <url>` para seleccionar explícitamente un servidor, incluido un [servidor Extender alojado por ti](/manuals/extender-local-setup/). Esta opción sobrescribe el valor predeterminado para todos los canales de release.

## Salida HLSL en integraciones personalizadas del compilador de shaders {#hlsl-output-in-custom-shader-compiler-integrations}

Las integraciones que usan el proceso de compilación de shaders de Bob pueden solicitar código HLSL en texto plano para que otro compilador genere el binario final. Se trata de una opción de la API del compilador. La opción de línea de comandos de Bob `--debug-output-hlsl` selecciona HLSL como formato de salida de la compilación, pero no permite elegir entre texto y binario.

Pasa `ShaderCompilePipeline.Options` a la función de creación de compiladores común y establece `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Usa el compilador devuelto en el proceso habitual de compilación de shaders de tu integración. `HLSL_OUTPUT_MODE_BINARY` es el valor predeterminado y mantiene la compilación normal de HLSL a binario. `HLSL_OUTPUT_MODE_SOURCE` omite esa etapa binaria y devuelve texto HLSL para compilarlo posteriormente. También omite la generación de la firma raíz binaria en el compilador común, pero mantiene la normalización de las interfaces de las etapas de vértices y fragmentos. Esta opción no cambia la salida GLSL, MSL, WGSL ni SPIR-V.

Si tu integración emplea las API de más bajo nivel, establece `Shaderc.ShaderCompilerOptions.hLSLOutputMode` en Java o `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` en C++. Estas API pertenecen a las herramientas de compilación del motor y son independientes del SDK de extensiones en tiempo de ejecución. Todavía debes compilar el código fuente obtenido para generar el binario que espera DX12 en tiempo de ejecución.

Consulta las [opciones del proceso de compilación de shaders](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) y las [opciones del compilador nativo](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h) para ver las interfaces introducidas por este cambio.
