---
title: Руководство по сборщику проектов Defold
brief: Bob - это инструмент командной строки для создания проектов Defold. В этом руководстве объясняется, как использовать инструмент.
---

# Сборщик Bob

Bob - это инструмент командной строки для сборки проектов на Defold вне обычного рабочего процесса в редакторе.

Bob может делать сборки (соответствует этапу сборки при выборе пункта меню редактора <kbd>Project ▸ Build</kbd>), создавать архивы данных и создавать автономные распространяемые бандлы (соответствует пункту меню редактора <kbd> Project ▸ Bundle ▸ ... </kbd>)

Bob распространяется в виде Java _JAR_ архива, содержащего все необходимое для сборки. Последнюю версию *bob.jar* можно найти на [странице релизов GitHub](https://github.com/defold/defold/releases). Выберите релиз, затем загрузите *bob/bob.jar*. Для запуска потребуется OpenJDK 25.

Совместимые зеркала OpenJDK 25:
* [OpenJDK 25 от Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 от Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Если вы используете Windows, выберите установочный файл `.msi` для OpenJDK.

## Применение {#usage}

Bob запускается из оболочки или из командной строки, вызовом `java` (или`java.exe` в Windows) и передачей файла java-архива утилиты bob в качестве аргумента:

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

`--texture-compression` --- переключатель без значения. Укажите его, чтобы включить сжатие, выбранное профилями текстур; не указывайте, чтобы отключить сжатие текстур. Устаревшая форма `--texture-compression=true` по-прежнему принимается. Устаревшая форма `--texture-compression=false` игнорируется и выводит предупреждение; вместо неё просто не указывайте переключатель.

Доступные команды:

`clean`
: Удалить собранные файлы в каталоге сборки.

`distclean`
: Удалить все файлы в каталоге сборки.

`build`
: Компилирует ресурсы, достижимые из выбранных корневых файлов сборки, и сохраняет граф их зависимостей в файле `game.graph.json` в выходном каталоге сборки. По умолчанию корневой файл — `game.project`. Для выбора других корней используйте `--build-input` или `--build-input-file`. При использовании [манифеста архивов](/manuals/archive-manifest/) ресурсы также можно выбрать правилами пакетов. Команда `build` компилирует ресурсы, которые затем упаковывает в архивы команда `bundle`.

`bundle`
: Создаёт архивы из скомпилированных ресурсов, а если выбран пакет Base, также создаёт бандл приложения для платформы, указанной в `--platform`. Bob использует название проекта как имя приложения и помещает его в выходной каталог сборки или в каталог, заданный через `--bundle-output`. По умолчанию используется вариант движка `release`. Для создания отладочного исполняемого файла укажите `--variant debug`. Чтобы создать приложение без контента, используйте `--exclude-archive`.

`resolve`
: Подтягивание всех зависимостей внешних библиотек.

Доступные платформы и архитектуры
Available platforms and architectures:
`x86_64-macos`
: macOS 64 бита

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows 64 бита

`x86_64-linux`
: Linux 64 бита

`arm64-linux`
: Linux ARM64 для Raspberry Pi и портативных устройств на базе Linux.

`arm64_sim-ios`
: Симулятор iOS на Mac с Apple Silicon. При сборке для симулятора не используются идентификатор подписи кода и профиль подготовки (provisioning profile), поэтому параметры `--identity` и `--mobileprovisioning` игнорируются.

`arm64-ios`
: iOS 64 бита. По умолчанию значение аргумента `--architectures` - `arm64-ios`.

`armv7-android`
: Android с доступными архитектурами: 32-битной `armv7-android`, 64-битной `arm64-android` и 64-битной `x86_64-android`. По умолчанию значение аргумента `--architectures` - `armv7-android,arm64-android`. Архитектура `x86_64-android` необязательна (в основном полезна для эмуляторов Android, ChromeOS и Windows Subsystem for Android) и должна быть добавлена явно.

`wasm-web`
: HTML5 с доступными архитектурами `wasm-web` и `wasm_pthread-web`. По умолчанию значение аргумента `--architectures` - `wasm-web`.

По умолчанию Bob ищет проект в текущем каталоге и собирает в *build/default* ресурсы, достижимые из `game.project`. Ресурсы без ссылок не компилируются. Если код во время выполнения загружает необработанные файлы по пути, включите их с помощью [настройки проекта Custom Resources](/manuals/project-settings/#custom-resources); для остальных ресурсов Defold нужна ссылка, достижимая из корня сборки.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Можно выполнить несколько команд за один вызов. В этом примере Bob разрешает зависимости библиотек, очищает результаты сборки, компилирует ресурсы и создаёт бандл приложения для macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Раздельная компиляция и создание бандла {#separate-build-and-bundle-stages}

Если вы запускаете команды в разных процессах или на отдельных этапах CI, сохраните выходной каталог сборки вместе с файлом `game.graph.json`. Для обеих команд должны совпадать проект, выходной каталог, платформа, архитектуры, вариант сборки и настройки компилятора. При создании бандла Bob читает текущий манифест архивов и использует сохранённый граф. Повторите сборку, если исходные ресурсы изменились или правила манифеста выбирают ресурсы, которых ещё нет в графе.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

При использовании `--experimental-path-minification` передайте этот параметр обеим командам и сохраните `minified_paths.json` вместе с результатами сборки. Bob проверяет сохранённые соответствия путей и сообщает, если нужна повторная сборка.

### Выбор пакетов архивов {#selecting-archive-packages}

При раздельном запуске `build` и `bundle` выбирайте одинаковые пакеты. О том, как задавать пакеты, см. в [руководстве по манифестам архивов](/manuals/archive-manifest/).

| Параметры | Результат создания бандла |
| --- | --- |
| Без флагов выбора | Самодостаточное приложение. Пакет Base включает содержимое внешних пакетов. |
| `--all-packages` | Приложение с отделённым от внешних пакетов Base и все внешние пакеты. |
| `--package base` | Только приложение с отделённым от внешних пакетов Base. Ресурсы для запуска остаются в Base. |
| `--package common --package halloween` | Только указанные внешние пакеты. Чтобы создать также приложение, добавьте `--package base`. |

`--all-packages` не принимает значения. Используйте этот параметр отдельно или укажите `--package <name>` несколько раз для выбора отдельных пакетов. Параметр `--package` несовместим с `--all-packages`, `--build-input` и `--build-input-file`. При выборочной сборке результаты компиляции остальных ресурсов сохраняются. Команда bundle пересоздаёт выбранные пакеты и сохраняет результаты для остальных пакетов.

Параметр `--archive` (`-a`) устарел и игнорируется. Параметр `--liveupdate yes` выбирает все пакеты, а `--liveupdate no` оставляет выбор по умолчанию. Оба значения вызывают предупреждение об устаревшем параметре. Явный выбор пакетов имеет приоритет. В проектах с прежними настройками Live Update для выбора внешнего контента можно использовать `--package liveupdate`.

Используйте `--bundle-report-html <file>` с командой `bundle`, чтобы узнать состав пакетов и их итоговые размеры. Параметры `--build-report-html` и `--build-report-json` выводят данные о скомпилированных ресурсах при выполнении `build`. См. [отчёты о сборке и создании бандла](/manuals/profiling/#build-reports).


## Сервер сборки {#build-server}

Bob выбирает сервер сборки нативных расширений по умолчанию в зависимости от канала выпуска своего дистрибутива:

| Канал выпуска Bob | Сервер сборки по умолчанию |
|---|---|
| `stable` | `https://build.defold.com` |
| Любой другой канал, включая `beta` и `alpha` | `https://build-stage.defold.com` |

Выполните `java -jar bob.jar --version`, чтобы увидеть канал выпуска вместе с версией Bob и сведениями о сборке. Параметр `--variant` управляет вариантом сборки движка и не изменяет этот канал выпуска.

Передайте `--build-server <url>`, чтобы явно выбрать сервер, в том числе [собственный сервер Extender](/manuals/extender-local-setup/). Этот параметр переопределяет значение по умолчанию для любого канала выпуска.

## Вывод HLSL при интеграции компилятора шейдеров {#hlsl-output-in-custom-shader-compiler-integrations}

Если вы вызываете конвейер компиляции шейдеров Bob и используете отдельный компилятор для получения конечного бинарного файла, можно запросить HLSL в текстовом виде. Этот параметр задаётся через API компилятора. В командной строке Bob уже есть флаг `--debug-output-hlsl`, но он лишь включает вывод HLSL для сборки и не переключает вывод с бинарного формата на исходный текст.

Передайте `ShaderCompilePipeline.Options` общей фабрике компиляторов и задайте `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Используйте возвращённый компилятор в обычном процессе сборки шейдеров. Значение по умолчанию `HLSL_OUTPUT_MODE_BINARY` сохраняет обычную компиляцию HLSL в бинарный формат. В режиме `HLSL_OUTPUT_MODE_SOURCE` этот этап пропускается, и для дальнейшей компиляции возвращается текст HLSL. Общий компилятор также пропускает генерацию бинарной корневой сигнатуры, сохраняя нормализацию интерфейсов вершинной и фрагментной стадий. На вывод GLSL, MSL, WGSL и SPIR-V этот параметр не влияет.

Если вы используете низкоуровневый API, задайте `Shaderc.ShaderCompilerOptions.hLSLOutputMode` в Java или `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` в C++. Эти API входят в инструментарий сборки движка и предоставляются отдельно от SDK для расширений времени выполнения. Исходный текст нужно скомпилировать, прежде чем передать его вместо бинарного шейдера, ожидаемого DX12.

Описание добавленных интерфейсов см. в [параметрах конвейера шейдеров](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) и [параметрах нативного компилятора](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h).
