---
title: Podręcznik Boba do budowania projektów w Defold
brief: Bob to narzędzie wiersza poleceń do budowania projektów w Defold. Ten podręcznik wyjaśnia, jak korzystać z narzędzia.
---

# Bob, narzędzie do budowania

Bob to narzędzie wiersza poleceń służące do budowania projektów w Defold poza normalnym przepływem pracy w edytorze.

Bob potrafi budować dane projektu (co odpowiada wybraniu w edytorze pozycji <kbd>Project ▸ Build</kbd>), tworzyć archiwa danych oraz tworzyć samodzielne pakiety aplikacji gotowe do dystrybucji (co odpowiada opcjom menu edytora <kbd>Project ▸ Bundle ▸ ...</kbd>).

Bob jest dystrybuowany jako archiwum Java _JAR_ zawierające wszystko, czego potrzeba do budowania. Najnowszą wersję *bob.jar* znajdziesz na [stronie wydań GitHub Releases](https://github.com/defold/defold/releases). Wybierz wydanie, a następnie pobierz *bob/bob.jar*. Do uruchomienia potrzebujesz OpenJDK 25.

Zgodne dystrybucje OpenJDK 25:
* [OpenJDK 25 firmy Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 od Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Jeśli korzystasz z systemu Windows, wybierz instalator `.msi` OpenJDK.

## Użycie {#usage}

Bob uruchamia się z powłoki lub z wiersza poleceń, wywołując `java` (lub `java.exe` w Windows) i podając archiwum JAR Boba jako argument:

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

`--texture-compression` jest przełącznikiem bez wartości. Podaj go, aby włączyć kompresję wybraną w profilach tekstur, albo pomiń, aby wyłączyć kompresję tekstur. Starsza forma `--texture-compression=true` jest nadal akceptowana. Starsza forma `--texture-compression=false` jest ignorowana i powoduje ostrzeżenie; zamiast niej pomiń przełącznik.

Dostępne polecenia:

`clean`
: Usuwa zbudowane pliki z katalogu build.

`distclean`
: Usuwa wszystkie pliki z katalogu build.

`build`
: Kompiluje zasoby osiągalne z wybranych punktów początkowych kompilacji i zapisuje ich graf zależności jako `game.graph.json` w katalogu wynikowym. Domyślnym punktem początkowym jest `game.project`. Inne punkty początkowe możesz wskazać za pomocą `--build-input` lub `--build-input-file`. Jeśli używasz [manifestu archiwów](/manuals/archive-manifest/), zasoby mogą też wybierać reguły pakietów. Polecenie `build` kompiluje zasoby, z których `bundle` tworzy archiwa.

`bundle`
: Tworzy archiwa ze skompilowanych zasobów, a po wybraniu Base przygotowuje paczkę aplikacji dla platformy podanej w opcji `--platform`. Bob nadaje aplikacji nazwę zgodną z tytułem projektu i umieszcza ją w katalogu wynikowym budowania lub w katalogu wskazanym przez `--bundle-output`. Domyślny wariant silnika to `release`. Aby uzyskać plik wykonywalny do debugowania, użyj `--variant debug`. Użyj `--exclude-archive`, aby uzyskać aplikację bez zawartości.

`resolve`
: Rozwiązuje wszystkie zależności bibliotek zewnętrznych.

Dostępne platformy i architektury:

`x86_64-macos`
: macOS 64-bit

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows 64-bit

`x86_64-linux`
: Linux 64-bit

`arm64-linux`
: Linux ARM64 dla Raspberry Pi i urządzeń przenośnych opartych na systemie Linux.

`arm64_sim-ios`
: Symulator iOS na komputerach Mac z Apple Silicon. Pakiety dla symulatora nie używają tożsamości podpisywania kodu ani profilu provisioningowego, więc opcje `--identity` i `--mobileprovisioning` są ignorowane.

`arm64-ios`
: iOS 64-bit. Domyślnie wartość argumentu `--architectures` to `arm64-ios`.

`armv7-android`
: Android z dostępnymi 32-bitowymi architekturami `armv7-android`, 64-bitowymi `arm64-android` i 64-bitowymi `x86_64-android`. Domyślnie wartość argumentu `--architectures` to `armv7-android,arm64-android`. Architektura `x86_64-android` jest opcjonalna (przydatna głównie dla emulatorów Androida, ChromeOS i Windows Subsystem for Android) i musi zostać dodana jawnie.

`wasm-web`
: HTML5 z dostępnymi architekturami `wasm-web` i `wasm_pthread-web`. Domyślnie wartość argumentu `--architectures` to `wasm-web`.

Domyślnie Bob szuka projektu w bieżącym katalogu i buduje do *build/default* zasoby osiągalne z `game.project`. Zasoby, do których nic się nie odwołuje, nie są kompilowane. Jeśli kod w czasie działania wczytuje surowe pliki według ścieżki, dodaj je przez [ustawienie projektu Custom Resources](/manuals/project-settings/#custom-resources); pozostałe zasoby Defold muszą mieć odwołanie osiągalne z korzenia budowania.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Możesz uruchomić kilka poleceń razem. W tym przykładzie Bob pobiera zależności bibliotek, czyści katalog wynikowy, kompiluje zasoby i pakuje aplikację dla macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Oddzielne etapy budowania i pakowania {#separate-build-and-bundle-stages}

Gdy uruchamiasz polecenia w osobnych procesach lub etapach CI, zachowaj katalog wyników budowania wraz z plikiem `game.graph.json`. Dla obu poleceń użyj tego samego projektu, katalogu wynikowego, platformy, architektur, wariantu i ustawień kompilatora. Podczas pakowania Bob odczytuje aktualny manifest archiwów i używa zapisanego grafu. Zbuduj projekt ponownie po zmianie zasobów źródłowych lub dodaniu reguł manifestu wybierających zasoby, których jeszcze nie ma w grafie.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Jeśli używasz `--experimental-path-minification`, przekaż tę opcję do obu poleceń i zachowaj plik `minified_paths.json` razem z wynikami budowania. Bob sprawdza zapisane mapowanie i informuje, kiedy konieczne jest ponowne zbudowanie projektu.

### Wybieranie pakietów archiwum {#selecting-archive-packages}

Jeśli uruchamiasz `build` i `bundle` osobno, wybierz ten sam zestaw pakietów w obu poleceniach. Sposób definiowania pakietów opisuje [instrukcja manifestów archiwów](/manuals/archive-manifest/).

| Wybrane opcje | Wynik pakowania |
| --- | --- |
| Bez flag wyboru pakietów | Samodzielna aplikacja, której Base zawiera także zasoby pakietów zewnętrznych. |
| `--all-packages` | Aplikacja z wydzielonym Base oraz wszystkie pakiety zewnętrzne. |
| `--package base` | Tylko aplikacja z wydzielonym Base. Zasoby wymagane przy uruchomieniu pozostają w Base. |
| `--package common --package halloween` | Tylko wskazane pakiety zewnętrzne. Dodaj `--package base`, jeśli potrzebujesz również aplikacji. |

Flaga `--all-packages` nie przyjmuje wartości. Użyj jej samodzielnie lub powtórz opcję `--package <name>`, aby wskazać poszczególne pakiety. Opcji `--package` nie można łączyć z `--all-packages`, `--build-input` ani `--build-input-file`. Budowanie wybranych zasobów zachowuje pozostałe wyniki kompilacji. Pakowanie odtwarza wybrane pakiety i zachowuje pliki wynikowe pozostałych.

Opcja `--archive` (`-a`) jest przestarzała i ignorowana. Opcja `--liveupdate yes` wybiera wszystkie pakiety, a `--liveupdate no` pozostawia wybór domyślny. Obie wartości powodują wyświetlenie ostrzeżenia o przestarzałej opcji. Jawny wybór pakietów ma pierwszeństwo. Projekty korzystające ze starszych ustawień Live Update mogą wybrać zawartość zewnętrzną za pomocą `--package liveupdate`.

Użyj `--bundle-report-html <file>` z poleceniem `bundle`, aby sprawdzić zawartość pakietów i ich rozmiary wynikowe. Opcje `--build-report-html` i `--build-report-json` raportują dane o zasobach skompilowanych podczas `build`. Zobacz [raporty budowania i pakowania](/manuals/profiling/#build-reports).


## Serwer budowania {#build-server}

Bob wybiera domyślny serwer budowania natywnych rozszerzeń na podstawie kanału wydania swojej dystrybucji:

| Kanał wydania Boba | Domyślny serwer budowania |
|---|---|
| `stable` | `https://build.defold.com` |
| Dowolny inny kanał, w tym `beta` i `alpha` | `https://build-stage.defold.com` |

Uruchom `java -jar bob.jar --version`, aby wyświetlić kanał wydania wraz z wersją Boba i informacjami o kompilacji. Opcja `--variant` steruje wariantem budowania silnika i nie zmienia tego kanału wydania.

Przekaż `--build-server <url>`, aby jawnie wybrać serwer, w tym [własny serwer Extender](/manuals/extender-local-setup/). Ta opcja zastępuje ustawienie domyślne dla każdego kanału wydania.

## Dane wyjściowe HLSL we własnych integracjach kompilatora shaderów {#hlsl-output-in-custom-shader-compiler-integrations}

Integracje korzystające z procesu kompilacji shaderów narzędzia Bob mogą wybrać tekst źródłowy HLSL, gdy końcowy plik binarny shadera tworzy kolejny kompilator. Jest to opcja API kompilatora, a nie opcja wiersza poleceń narzędzia Bob. Istniejąca flaga `--debug-output-hlsl` wybiera wyjście HLSL dla kompilacji, lecz nie przełącza go z postaci binarnej na tekst źródłowy.

Przekaż `ShaderCompilePipeline.Options` do wspólnej funkcji tworzącej kompilator i ustaw `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Zwróconego kompilatora używaj tak jak zwykle w swojej integracji. Domyślna wartość `HLSL_OUTPUT_MODE_BINARY` zachowuje standardową kompilację HLSL do postaci binarnej. Tryb `HLSL_OUTPUT_MODE_SOURCE` pomija ten etap i zwraca tekst HLSL do dalszej kompilacji. Pomija również generowanie binarnej sygnatury głównej we wspólnym kompilatorze, zachowując normalizację interfejsu między etapem wierzchołków a etapem fragmentów. Opcja nie zmienia danych wyjściowych GLSL, MSL, WGSL ani SPIR-V.

W integracjach korzystających z API niższego poziomu ustaw `Shaderc.ShaderCompilerOptions.hLSLOutputMode` w Javie lub `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` w C++. Te API kompilatora należą do narzędzi silnika i systemu budowania, niezależnych od SDK rozszerzeń działających w grze. Wynikowy tekst źródłowy wymaga dalszej kompilacji, zanim zastąpi plik binarny oczekiwany przez DX12 w czasie działania.

Wprowadzone interfejsy opisują [opcje procesu kompilacji shaderów](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) oraz [opcje kompilatora natywnego](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h).
