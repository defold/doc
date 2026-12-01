---
title: Handbuch zum Erstellen von Defold-Projekten
brief: Bob ist ein Kommandozeilenwerkzeug zum Erstellen von Builds für Defold-Projekte. Dieses Handbuch erklärt, wie du das Werkzeug verwendest.
---

# Bob, der Baumeister {#bob-the-builder}

Bob ist ein Kommandozeilenwerkzeug, mit dem du Builds von Defold-Projekten außerhalb des üblichen Arbeitsablaufs im Editor erstellen kannst.

Bob kann Builds der Daten erstellen (entspricht dem Build-Schritt beim Auswählen des Editor-Menüeintrags <kbd>Project ▸ Build</kbd>), Datenarchive erzeugen und eigenständige, verteilbare Anwendungsbundles erstellen (entspricht den Optionen unter dem Editor-Menüeintrag <kbd>Project ▸ Bundle ▸ ...</kbd>)

Bob wird als Java-_JAR_-Archiv bereitgestellt, das alles enthält, was für einen Build benötigt wird. Die neueste Version von *bob.jar* findest du auf der [GitHub-Seite mit den Releases](https://github.com/defold/defold/releases). Wähle ein Release aus und lade dann *bob/bob.jar* herunter. Zum Ausführen benötigst du OpenJDK 25.

Kompatible Bezugsquellen für OpenJDK 25:
* [OpenJDK 25 von Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 von der Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Unter Windows benötigst du das Installationsprogramm für OpenJDK als `.msi`-Datei.

## Verwendung {#usage}

Du führst Bob in einer Shell oder über die Kommandozeile aus, indem du `java` (unter Windows `java.exe`) aufrufst und das Java-Archiv von Bob als Argument übergibst:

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

`--texture-compression` ist ein Schalter ohne Wert. Gib ihn an, um die in den Texturprofilen (texture profiles) gewählte Komprimierung zu aktivieren; lasse ihn weg, um die Texturkomprimierung zu deaktivieren. Die ältere Form `--texture-compression=true` wird weiterhin akzeptiert. Die ältere Form `--texture-compression=false` wird ignoriert und erzeugt eine Warnung; lasse stattdessen den Schalter weg.

Verfügbare Befehle:

`clean`
: Löscht die beim Build erstellten Dateien im Build-Verzeichnis.

`distclean`
: Löscht alle Dateien im Build-Verzeichnis.

`build`
: Kompiliert Ressourcen, die von den ausgewählten Ausgangspunkten des Builds aus erreichbar sind, und speichert ihren Abhängigkeitsgraphen als `game.graph.json` im Build-Ausgabeverzeichnis. Der Standardausgangspunkt ist `game.project`. Andere Ausgangspunkte kannst du mit `--build-input` oder `--build-input-file` festlegen. Bei Verwendung eines [Archivmanifests](/manuals/archive-manifest/) können auch Paketregeln Ressourcen auswählen. Der Befehl `build` erzeugt kompilierte Ressourcen, aus denen `bundle` die Archive erstellt.

`bundle`
: Erstellt Archive aus kompilierten Ressourcen und erzeugt bei ausgewähltem Base-Paket ein plattformspezifisches Anwendungs-Bundle. Gib das Ziel mit `--platform` an. Bob benennt die Anwendung nach dem Projekttitel und legt sie im Build-Ausgabeverzeichnis oder in dem mit `--bundle-output` angegebenen Verzeichnis ab. Die Standardvariante der Engine ist `release`. Verwende `--variant debug` für eine ausführbare Debug-Datei oder `--exclude-archive` für eine Anwendung ohne Inhalte.

`resolve`
: Löst alle Abhängigkeiten von externen Bibliotheken auf.

Verfügbare Plattformen und Architekturen:

`x86_64-macos`
: macOS mit 64 Bit

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows mit 64 Bit

`x86_64-linux`
: Linux mit 64 Bit

`arm64-linux`
: Linux ARM64 für Raspberry Pi und Handheld-Geräte mit Linux.

`arm64_sim-ios`
: iOS Simulator auf Macs mit Apple Silicon. Simulator-Bundles verwenden weder eine Signierungsidentität noch ein Bereitstellungsprofil, daher werden `--identity` und `--mobileprovisioning` ignoriert.

`arm64-ios`
: iOS mit 64 Bit. Standardmäßig ist der Wert des Arguments `--architectures` auf `arm64-ios` gesetzt.

`armv7-android`
: Android mit den verfügbaren Architekturen `armv7-android` mit 32 Bit, `arm64-android` mit 64 Bit und `x86_64-android` mit 64 Bit. Standardmäßig ist der Wert des Arguments `--architectures` auf `armv7-android,arm64-android` gesetzt. Die Architektur `x86_64-android` ist optional (vor allem für Android-Emulatoren, ChromeOS und Windows Subsystem for Android nützlich) und muss ausdrücklich hinzugefügt werden.

`wasm-web`
: HTML5 mit den verfügbaren Architekturen `wasm-web` und `wasm_pthread-web`. Standardmäßig ist der Wert des Arguments `--architectures` auf `wasm-web` gesetzt.

Standardmäßig sucht Bob im aktuellen Verzeichnis nach einem Projekt und erstellt einen Build der von `game.project` aus erreichbaren Ressourcen (resources) in *build/default*. Nicht referenzierte Ressourcen werden nicht kompiliert. Wenn dein Code zur Laufzeit Rohdateien über ihren Pfad lädt, binde sie über die [Projekteinstellung Custom Resources](/manuals/project-settings/#custom-resources) ein; andere Defold-Ressourcen benötigen eine Referenz, die von einem Ausgangspunkt für den Build aus erreichbar ist.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Du kannst mehrere Befehle zusammen ausführen. Dieses Beispiel löst die Bibliotheksabhängigkeiten auf, leert die Build-Ausgabe, kompiliert die Ressourcen und erstellt das macOS-Anwendungs-Bundle:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Build und Bundle getrennt ausführen {#separate-build-and-bundle-stages}

Wenn du die Befehle in getrennten Prozessen oder CI-Schritten ausführst, bewahre das Build-Ausgabeverzeichnis einschließlich `game.graph.json` auf. Verwende für beide Befehle dasselbe Projekt und Build-Ausgabeverzeichnis sowie dieselbe Plattform, dieselben Architekturen, dieselbe Variante und dieselben Compilereinstellungen. Bei der Bundle-Erstellung liest Bob das aktuelle Archivmanifest und verwendet den gespeicherten Graphen. Führe den Build erneut aus, wenn sich Quelldateien ändern oder Manifestregeln Ressourcen hinzufügen, die der Graph noch nicht enthält.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Wenn du `--experimental-path-minification` verwendest, übergib die Option an beide Befehle und bewahre `minified_paths.json` zusammen mit der Build-Ausgabe auf. Bob prüft die gespeicherte Zuordnung und meldet, wenn ein neuer Build erforderlich ist.

### Archivpakete auswählen {#selecting-archive-packages}

Wenn du `build` und `bundle` getrennt ausführst, verwende für beide dieselbe Auswahl. Wie du Pakete definierst, beschreibt das Handbuch [Archivmanifeste](/manuals/archive-manifest/).

| Auswahl | Bundle-Ausgabe |
| --- | --- |
| Keine Auswahloptionen | Eine eigenständig lauffähige Anwendung, deren Base-Paket auch die Inhalte externer Pakete enthält. |
| `--all-packages` | Die Anwendung mit dem aufgeteilten Base-Paket und allen externen Paketen. |
| `--package base` | Nur die Anwendung mit dem aufgeteilten Base-Paket. Beim Start benötigte Ressourcen bleiben in Base. |
| `--package common --package halloween` | Nur die benannten externen Pakete. Füge `--package base` hinzu, wenn du auch die Anwendung benötigst. |

`--all-packages` erwartet keinen Wert. Verwende diese Option für sich oder gib `--package <name>` mehrfach an, um einzelne Pakete auszuwählen. `--package` lässt sich nicht mit `--all-packages`, `--build-input` oder `--build-input-file` kombinieren. Selektive Builds erhalten andere Kompilierungsergebnisse. Die Bundle-Erstellung erzeugt die ausgewählten Pakete neu und erhält die Ausgaben anderer Pakete.

`--archive` (`-a`) ist veraltet und wird ignoriert. `--liveupdate yes` wählt alle Pakete aus, während `--liveupdate no` die Standardauswahl beibehält. Bei beiden Werten erscheint eine Warnung, dass die Option veraltet ist. Eine explizite Paketauswahl hat Vorrang. Bei Projekten mit den bisherigen Live-Update-Einstellungen kannst du externe Inhalte mit `--package liveupdate` auswählen.

Verwende `--bundle-report-html <file>` mit `bundle`, um die Paketinhalte und Ausgabegrößen zu prüfen. `--build-report-html` und `--build-report-json` liefern beim Aufruf von `build` Informationen zu kompilierten Ressourcen. Siehe [Build- und Bundle-Berichte](/manuals/profiling/#build-reports).


## Build-Server {#build-server}

Bob wählt den standardmäßigen Build-Server für native Erweiterungen anhand des Veröffentlichungskanals seiner Distribution aus:

| Veröffentlichungskanal von Bob | Standard-Build-Server |
|---|---|
| `stable` | `https://build.defold.com` |
| Jeder andere Kanal, einschließlich `beta` und `alpha` | `https://build-stage.defold.com` |

Führe `java -jar bob.jar --version` aus, um den Veröffentlichungskanal zusammen mit der Version von Bob und den Build-Informationen anzuzeigen. Die Option `--variant` steuert die Build-Variante der Engine und ändert diesen Veröffentlichungskanal nicht.

Übergib `--build-server <url>`, um einen Server explizit auszuwählen, etwa einen [selbst gehosteten Extender-Server](/manuals/extender-local-setup/). Diese Option überschreibt den Standard für jeden Veröffentlichungskanal.

## HLSL-Ausgabe in eigenen Shader-Compiler-Integrationen {#hlsl-output-in-custom-shader-compiler-integrations}

Integrationen, die Bobs Shader-Compiler-Pipeline aufrufen, können HLSL als Klartext anfordern, wenn ein nachgeschalteter Compiler den endgültigen binären Shader erzeugt. Die Option gehört zur Compiler-API und steht in Bobs Befehlszeile nicht zur Verfügung. Die bestehende Option `--debug-output-hlsl` wählt die HLSL-Ausgabe für den Build aus. Sie schaltet die Binärausgabe nicht auf Quelltext um.

Übergib `ShaderCompilePipeline.Options` an die gemeinsame Compiler-Factory und setze `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Verwende den zurückgegebenen Compiler über die übliche Integration für den Shader-Build. `HLSL_OUTPUT_MODE_BINARY` ist der Standard und behält die normale Kompilierung von HLSL in Binärform bei. `HLSL_OUTPUT_MODE_SOURCE` überspringt diesen Binärschritt und liefert HLSL-Text zur nachgelagerten Kompilierung. Auch die Erzeugung binärer Root-Signaturen im gemeinsamen Compiler entfällt. Die Normalisierung der Schnittstelle zwischen Vertex- und Fragmentstufe bleibt erhalten. Die Option hat keine Auswirkung auf GLSL-, MSL-, WGSL- oder SPIR-V-Ausgaben.

Wenn deine Integration die tiefer liegenden APIs verwendet, setze `Shaderc.ShaderCompilerOptions.hLSLOutputMode` in Java oder `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` in C++. Diese Compiler-APIs gehören zu den Engine- und Build-Werkzeugen und sind vom SDK für Laufzeiterweiterungen getrennt. Bevor der ausgegebene Quelltext die von der DX12-Laufzeit erwarteten Binärdaten ersetzen kann, muss ihn ein nachgeschalteter Compiler übersetzen.

Die mit dieser Änderung eingeführten Schnittstellen findest du unter [Optionen der Shader-Pipeline](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) und [Optionen des nativen Compilers](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h).
