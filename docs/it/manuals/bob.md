---
title: Manuale dello strumento di build per progetti Defold
brief: Bob è uno strumento a riga di comando per creare build di progetti Defold. Questo manuale spiega come usarlo.
---

# Bob il costruttore {#bob-the-builder}

Bob è uno strumento a riga di comando per creare build di progetti Defold al di fuori del normale flusso di lavoro dell'editor.

Bob può creare una build dei dati (operazione che corrisponde alla selezione della voce di menu <kbd>Project ▸ Build</kbd> nell'editor), creare archivi di dati e creare bundle di applicazioni autonomi e distribuibili (operazione che corrisponde alle opzioni della voce di menu <kbd>Project ▸ Bundle ▸ ...</kbd> nell'editor)

Bob viene distribuito come archivio Java _JAR_ che contiene tutto il necessario per creare una build. Trovi la versione più recente di *bob.jar* nella [pagina delle release su GitHub](https://github.com/defold/defold/releases). Seleziona una release, quindi scarica *bob/bob.jar*. Per eseguirlo è necessario OpenJDK 25.

Mirror compatibili di OpenJDK 25:
* [OpenJDK 25 di Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 di Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Se usi Windows, scegli il programma di installazione di OpenJDK in formato `.msi`.

## Utilizzo {#usage}

Bob si esegue da una shell o dalla riga di comando, richiamando `java` (o `java.exe` su Windows) e passando l'archivio Java di Bob come argomento:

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

`--texture-compression` è un'opzione senza valore. Includila per attivare la compressione selezionata dai profili delle texture; omettila per disattivare la compressione delle texture. La vecchia forma `--texture-compression=true` è ancora accettata. La vecchia forma `--texture-compression=false` viene ignorata e genera un avviso; al suo posto, ometti l'opzione.

Comandi disponibili:

`clean`
: Elimina i file generati dalla build nella directory di build.

`distclean`
: Elimina tutti i file nella directory di build.

`build`
: Compila le risorse raggiungibili dalle radici della build selezionate e ne salva il grafo delle dipendenze in `game.graph.json` nella directory di output della build. La radice predefinita è `game.project`. Usa `--build-input` o `--build-input-file` per specificare radici alternative. Con un [manifest degli archivi](/manuals/archive-manifest/), anche le regole dei pacchetti possono selezionare risorse. Il comando `build` produce le risorse compilate che `bundle` inserirà negli archivi.

`bundle`
: Crea gli archivi a partire dalle risorse compilate e, quando è selezionato Base, genera il bundle dell'applicazione per una piattaforma specifica. Specifica la piattaforma di destinazione con `--platform`. Bob assegna all'applicazione il titolo del progetto e la colloca nella directory di output della build o in quella indicata da `--bundle-output`. La variante predefinita del motore è `release`. Usa `--variant debug` per un eseguibile di debug. Usa `--exclude-archive` per un'applicazione senza contenuti.

`resolve`
: Risolve tutte le dipendenze da librerie esterne.

Piattaforme e architetture disponibili:

`x86_64-macos`
: macOS a 64 bit

`arm64-macos`
: macOS su Apple Silicon (ARM)

`x86_64-win32`
: Windows a 64 bit

`x86_64-linux`
: Linux a 64 bit

`arm64-linux`
: Linux ARM64 per Raspberry Pi e dispositivi portatili basati su Linux.

`arm64_sim-ios`
: Simulatore iOS su Mac con Apple Silicon. I bundle per il simulatore non usano un’identità di firma né un profilo di provisioning, quindi `--identity` e `--mobileprovisioning` vengono ignorati.

`arm64-ios`
: iOS a 64 bit. Per impostazione predefinita, il valore dell'argomento `--architectures` è `arm64-ios`.

`armv7-android`
: Android con le architetture disponibili `armv7-android` a 32 bit, `arm64-android` a 64 bit e `x86_64-android` a 64 bit. Per impostazione predefinita, il valore dell'argomento `--architectures` è `armv7-android,arm64-android`. L'architettura `x86_64-android` è facoltativa (utile principalmente per emulatori Android, ChromeOS e Windows Subsystem for Android) e deve essere aggiunta esplicitamente.

`wasm-web`
: HTML5 con le architetture disponibili `wasm-web` e `wasm_pthread-web`. Per impostazione predefinita, il valore dell'argomento `--architectures` è `wasm-web`.

Per impostazione predefinita, Bob cerca un progetto nella directory corrente e genera la build delle risorse raggiungibili da `game.project` in *build/default*. Le risorse prive di riferimenti non vengono compilate. Se il codice carica file grezzi tramite il loro percorso durante l'esecuzione, includili tramite l'[impostazione del progetto Custom Resources](/manuals/project-settings/#custom-resources); le altre risorse Defold devono avere un riferimento raggiungibile da una radice di build.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Puoi eseguire più comandi insieme. Questo esempio risolve le librerie, pulisce la directory di output della build, compila le risorse e crea il bundle dell'applicazione per macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Separare le fasi di build e creazione del bundle {#separate-build-and-bundle-stages}

Conserva la directory di output della build, incluso `game.graph.json`, quando esegui i comandi in processi distinti o in fasi separate della CI. Usa lo stesso progetto, la stessa directory di output, la stessa piattaforma, le stesse architetture, la stessa variante e le stesse impostazioni del compilatore per entrambi i comandi. Durante la creazione del bundle, Bob legge il manifest degli archivi corrente e usa il grafo salvato. Esegui nuovamente build se modifichi gli asset sorgente o se le regole del manifest selezionano risorse che non sono ancora nel grafo.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Se usi `--experimental-path-minification`, passa l'opzione a entrambi i comandi e conserva `minified_paths.json` insieme ai file generati dalla build. Bob convalida la mappatura salvata e segnala quando occorre ripetere la build.

### Selezionare i pacchetti di archivio {#selecting-archive-packages}

Quando esegui `build` e `bundle` separatamente, usa la stessa selezione per entrambi. Consulta il manuale sui [manifest degli archivi](/manuals/archive-manifest/) per definire i pacchetti.

| Selezione | Risultato del comando bundle |
| --- | --- |
| Nessuna opzione di selezione | Un'applicazione autonoma il cui pacchetto Base include anche i contenuti dei pacchetti esterni. |
| `--all-packages` | L'applicazione con Base separato dai contenuti esterni e tutti i pacchetti esterni. |
| `--package base` | Solo l'applicazione con Base separato dai contenuti esterni. Le risorse necessarie all'avvio rimangono in Base. |
| `--package common --package halloween` | Solo i pacchetti esterni indicati. Aggiungi `--package base` se ti serve anche l'applicazione. |

`--all-packages` non accetta valori. Usalo da solo oppure ripeti `--package <name>` per selezionare i pacchetti singolarmente. `--package` è incompatibile con `--all-packages`, `--build-input` e `--build-input-file`. Le build selettive conservano gli altri risultati della compilazione. La creazione del bundle rigenera i pacchetti selezionati e conserva i file generati per gli altri pacchetti.

`--archive` (`-a`) è deprecato e viene ignorato. `--liveupdate yes` seleziona tutti i pacchetti e `--liveupdate no` mantiene la selezione predefinita. Entrambi i valori generano un avviso di deprecazione. La selezione esplicita dei pacchetti ha la precedenza. I progetti che usano le impostazioni precedenti di Live Update possono selezionare i contenuti esterni con `--package liveupdate`.

Usa `--bundle-report-html <file>` con `bundle` per verificare il contenuto dei pacchetti e le dimensioni dei file generati. Con `build`, le opzioni `--build-report-html` e `--build-report-json` forniscono informazioni sulle risorse compilate. Consulta i [report della build e del bundle](/manuals/profiling/#build-reports).


## Server di build {#build-server}

Bob seleziona il server di build predefinito per le estensioni native in base al canale di rilascio della propria distribuzione:

| Canale di rilascio di Bob | Server di build predefinito |
|---|---|
| `stable` | `https://build.defold.com` |
| Qualsiasi altro canale, inclusi `beta` e `alpha` | `https://build-stage.defold.com` |

Esegui `java -jar bob.jar --version` per visualizzare il canale di rilascio insieme alla versione di Bob e alle informazioni sulla build. L'opzione `--variant` controlla la variante di build del motore e non cambia questo canale di rilascio.

Passa `--build-server <url>` per selezionare esplicitamente un server, incluso un [server Extender ospitato autonomamente](/manuals/extender-local-setup/). Questa opzione sostituisce il valore predefinito per qualsiasi canale di rilascio.

## Output HLSL nelle integrazioni personalizzate del compilatore di shader {#hlsl-output-in-custom-shader-compiler-integrations}

Le integrazioni che chiamano la pipeline di compilazione degli shader di Bob possono richiedere HLSL in formato testo quando è un compilatore a valle a produrre lo shader binario finale. Si tratta di un'opzione dell'API del compilatore. L'opzione della riga di comando di Bob `--debug-output-hlsl` seleziona HLSL come output per la build, ma non permette di scegliere il sorgente in formato testo al posto dell'output binario.

Passa `ShaderCompilePipeline.Options` alla factory comune del compilatore e imposta `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Usa il compilatore restituito nella normale integrazione della build degli shader. Il valore predefinito `HLSL_OUTPUT_MODE_BINARY` mantiene la compilazione HLSL in formato binario. `HLSL_OUTPUT_MODE_SOURCE` salta questa fase e restituisce il testo HLSL da compilare a valle. Salta anche la generazione della root signature binaria nel compilatore comune, mantenendo la normalizzazione delle interfacce tra gli stadi vertex e fragment. L'opzione non modifica l'output GLSL, MSL, WGSL o SPIR-V.

Nelle integrazioni che usano le API di livello inferiore, imposta `Shaderc.ShaderCompilerOptions.hLSLOutputMode` in Java o `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` in C++. Queste API del compilatore fanno parte degli strumenti del motore e di build, separati dall'SDK per le estensioni di runtime. L'output sorgente deve ancora essere compilato a valle per sostituire il formato binario richiesto dal runtime DX12.

Per le interfacce introdotte da questa modifica, consulta le [opzioni della pipeline degli shader](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) e le [opzioni del compilatore nativo](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h).
