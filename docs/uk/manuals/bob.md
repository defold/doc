---
title: Посібник із засобу збирання проєктів Defold
brief: Bob — це засіб командного рядка для збирання проєктів Defold. У цьому посібнику пояснено, як ним користуватися.
---

# Збирач Bob {#bob-the-builder}

Bob — це засіб командного рядка для збирання проєктів Defold поза звичайним робочим процесом редактора.

Bob може збирати дані (це відповідає кроку збирання після вибору пункту меню редактора <kbd>Project ▸ Build</kbd>), створювати архіви даних і автономні пакети застосунків для розповсюдження (це відповідає параметрам пункту меню редактора <kbd>Project ▸ Bundle ▸ ...</kbd>)

Bob розповсюджується як архів Java _JAR_, що містить усе необхідне для збирання. Найновішу версію *bob.jar* можна знайти на [сторінці випусків GitHub](https://github.com/defold/defold/releases). Виберіть випуск, а потім завантажте *bob/bob.jar*. Для запуску вам знадобиться OpenJDK 25.

Дзеркала сумісних версій OpenJDK 25:
* [OpenJDK 25 від Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 від робочої групи Adoptium](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Якщо ви користуєтеся Windows, завантажте інсталятор OpenJDK у форматі `.msi`.

## Використання {#usage}

Bob запускають з оболонки або командного рядка, викликаючи `java` (або `java.exe` у Windows) і передаючи архів Java для Bob як аргумент:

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

`--texture-compression` — це перемикач без значення. Додайте його, щоб увімкнути стиснення, вибране в профілях текстур; не вказуйте його, щоб вимкнути стиснення текстур. Застарілий запис `--texture-compression=true` досі підтримується. Застарілий запис `--texture-compression=false` ігнорується й спричиняє попередження; натомість не вказуйте перемикач.

Доступні команди:

`clean`
: Видаляє зібрані файли з каталогу збирання.

`distclean`
: Видаляє всі файли з каталогу збирання.

`build`
: Компілює ресурси, до яких можна дістатися від вибраних кореневих ресурсів збірки, і зберігає граф їхніх залежностей як `game.graph.json` у каталозі результатів збирання. Стандартний кореневий файл — `game.project`. Інші кореневі ресурси можна вказати за допомогою `--build-input` або `--build-input-file`. Якщо ви використовуєте [маніфест архівів](/manuals/archive-manifest/), ресурси також можуть вибиратися за правилами пакетів. Команда `build` створює скомпільовані ресурси, з яких команда `bundle` формує архіви.

`bundle`
: Створює архіви зі скомпільованих ресурсів і формує пакет застосунку для вибраної платформи, якщо вибрано Base. Задайте цільову платформу за допомогою `--platform`. Bob називає застосунок за назвою проєкту й розміщує його в каталозі результатів збирання або в каталозі, заданому за допомогою `--bundle-output`. Стандартний варіант рушія — `release`. Використовуйте `--variant debug`, щоб отримати налагоджувальний виконуваний файл, або `--exclude-archive`, щоб створити застосунок без вмісту.

`resolve`
: Розв’язує всі залежності від зовнішніх бібліотек.

Доступні платформи й архітектури:

`x86_64-macos`
: 64-бітна macOS

`arm64-macos`
: macOS на Apple Silicon (ARM)

`x86_64-win32`
: 64-бітна Windows

`x86_64-linux`
: 64-бітний Linux

`arm64-linux`
: Linux ARM64 для Raspberry Pi та портативних пристроїв на базі Linux.

`arm64_sim-ios`
: Симулятор iOS на Mac з Apple Silicon. Пакети для симулятора не використовують ідентифікатор підписування коду або профіль підготовки, тому параметри `--identity` і `--mobileprovisioning` ігноруються.

`arm64-ios`
: 64-бітна iOS. За замовчуванням значення аргументу `--architectures` — `arm64-ios`.

`armv7-android`
: Android із доступними 32-бітною архітектурою `armv7-android`, 64-бітною `arm64-android` і 64-бітною `x86_64-android`. За замовчуванням значення аргументу `--architectures` — `armv7-android,arm64-android`. Архітектура `x86_64-android` вмикається за бажанням (переважно корисна для емуляторів Android, ChromeOS і Windows Subsystem for Android), і її потрібно додати явно.

`wasm-web`
: HTML5 із доступними архітектурами `wasm-web` і `wasm_pthread-web`. За замовчуванням значення аргументу `--architectures` — `wasm-web`.

За замовчуванням Bob шукає проєкт у поточному каталозі та збирає ресурси, досяжні з `game.project`, у *build/default*. Ресурси, на які немає посилань, не компілюються. Якщо код під час виконання завантажує необроблені файли за шляхом, додайте їх через [налаштування проєкту Custom Resources](/manuals/project-settings/#custom-resources); для інших ресурсів Defold потрібне посилання, досяжне з кореня збирання.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Можна виконати кілька команд разом. У цьому прикладі Bob отримує бібліотеки, очищає каталог збирання, компілює ресурси та пакує застосунок для macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Окремі етапи збирання та пакування {#separate-build-and-bundle-stages}

Якщо ви запускаєте команди в окремих процесах або на різних етапах CI, збережіть каталог результатів збирання разом із `game.graph.json`. В обох командах використовуйте однакові проєкт, каталог результатів, платформу, архітектури, варіант збірки й налаштування компілятора. Під час пакування Bob читає поточний маніфест архівів і використовує збережений граф. Повторіть збирання, якщо змінилися вихідні ресурси або правила маніфесту вибирають ресурси, яких ще немає в графі.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Якщо ви використовуєте `--experimental-path-minification`, передайте цей параметр обом командам і збережіть `minified_paths.json` разом із результатами збирання. Bob перевіряє збережене зіставлення шляхів і повідомляє, коли потрібне повторне збирання.

### Вибір пакетів архіву {#selecting-archive-packages}

Якщо запускаєте `build` і `bundle` окремо, вибирайте однакові пакети в обох командах. Створення пакетів описано в посібнику [Маніфести архівів](/manuals/archive-manifest/).

| Вибір | Результат пакування |
| --- | --- |
| Без прапорців вибору | Самодостатній застосунок, у якому Base містить також вміст зовнішніх пакетів. |
| `--all-packages` | Застосунок з окремим пакетом Base і всі зовнішні пакети. |
| `--package base` | Лише застосунок з окремим пакетом Base. Ресурси, необхідні для запуску, залишаються в Base. |
| `--package common --package halloween` | Лише вказані зовнішні пакети. Якщо потрібен також застосунок, додайте `--package base`. |

Прапорець `--all-packages` не приймає значення. Використовуйте його окремо або повторюйте `--package <name>`, щоб вибрати окремі пакети. Параметр `--package` несумісний із `--all-packages`, `--build-input` і `--build-input-file`. Під час вибіркового збирання решта скомпільованих ресурсів зберігається. Пакування заново створює вибрані пакети та зберігає результати для інших.

Параметр `--archive` (`-a`) застарів та ігнорується. Параметр `--liveupdate yes` вибирає всі пакети, а `--liveupdate no` зберігає стандартний вибір. Обидва значення спричиняють попередження про застарілий параметр. Явно заданий вибір пакетів має пріоритет. У проєктах із застарілими налаштуваннями Live Update зовнішній вміст можна вибрати за допомогою `--package liveupdate`.

Щоб побачити вміст і кінцеві розміри пакетів, додайте `--bundle-report-html <file>` до команди `bundle`. Параметри `--build-report-html` і `--build-report-json` створюють звіти про ресурси, скомпільовані під час `build`. Див. [звіти про збирання та пакування](/manuals/profiling/#build-reports).


## Сервер збирання {#build-server}

Bob вибирає стандартний сервер збирання нативних розширень відповідно до каналу випуску свого дистрибутива:

| Канал випуску Bob | Стандартний сервер збирання |
|---|---|
| `stable` | `https://build.defold.com` |
| Будь-який інший канал, зокрема `beta` та `alpha` | `https://build-stage.defold.com` |

Виконайте `java -jar bob.jar --version`, щоб відобразити канал випуску разом із версією Bob та інформацією про збірку. Параметр `--variant` визначає варіант збірки рушія й не змінює цей канал випуску.

Передайте `--build-server <url>`, щоб явно вибрати сервер, зокрема [власний сервер Extender](/manuals/extender-local-setup/). Цей параметр перевизначає стандартний сервер для всіх каналів випуску.

## Виведення HLSL у власних інтеграціях компілятора шейдерів {#hlsl-output-in-custom-shader-compiler-integrations}

Інтеграції, які викликають конвеєр компіляції шейдерів Bob, можуть отримувати HLSL у текстовому вигляді, якщо кінцевий двійковий шейдер створює інший компілятор на наступному етапі. Це параметр API компілятора. У командному рядку Bob наявний прапорець `--debug-output-hlsl` вибирає виведення HLSL для збірки, але не перемикає його із двійкового формату на вихідний текст.

Передайте `ShaderCompilePipeline.Options` до спільної фабрики компіляторів і задайте `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Використовуйте отриманий компілятор у звичному процесі збирання шейдерів. Стандартне значення `HLSL_OUTPUT_MODE_BINARY` зберігає звичайну компіляцію HLSL у двійковий формат. Значення `HLSL_OUTPUT_MODE_SOURCE` пропускає цей етап і повертає текст HLSL для подальшої компіляції. Спільний компілятор при цьому також пропускає створення двійкової кореневої сигнатури, але зберігає нормалізацію інтерфейсів вершинного й фрагментного етапів. Цей параметр не впливає на виведення GLSL, MSL, WGSL або SPIR-V.

В інтеграціях із низькорівневими API задайте `Shaderc.ShaderCompilerOptions.hLSLOutputMode` у Java або `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` у C++. Ці API компілятора належать до інструментарію рушія та збирання і відокремлені від SDK для розширень середовища виконання. Щоб середовище виконання DX12 могло використати отриманий вихідний текст замість двійкового шейдера, його потрібно скомпілювати на наступному етапі.

Інтерфейси, додані з цією зміною, описано в [параметрах конвеєра шейдерів](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) і [параметрах нативного компілятора](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h).
