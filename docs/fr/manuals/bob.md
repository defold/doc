---
title: Manuel de l'outil de build de projets Defold
brief: Bob est un outil en ligne de commande qui permet de compiler des projets Defold. Ce manuel explique comment utiliser cet outil.
---

# Bob, l'outil de build {#bob-the-builder}

Bob est un outil en ligne de commande qui permet de compiler des projets Defold en dehors du flux de travail habituel de l'éditeur.

Bob permet de compiler les données (ce qui correspond à l'étape de build lancée en sélectionnant <kbd>Project ▸ Build</kbd> dans le menu de l'éditeur), de créer des archives de données et de créer des bundles d'application autonomes et distribuables (ce qui correspond aux options du menu <kbd>Project ▸ Bundle ▸ ...</kbd> de l'éditeur)

Bob est distribué sous la forme d'une archive Java _JAR_ contenant tout le nécessaire pour effectuer un build. Vous trouverez la dernière distribution de *bob.jar* sur la [page des versions de GitHub](https://github.com/defold/defold/releases). Sélectionnez une version, puis téléchargez *bob/bob.jar*. Vous aurez besoin d'OpenJDK 25 pour l'exécuter.

Miroirs compatibles d'OpenJDK 25 :
* [OpenJDK 25 de Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 du groupe de travail Adoptium](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Si vous utilisez Windows, choisissez le programme d'installation OpenJDK au format `.msi`.

## Utilisation {#usage}

Bob s'exécute depuis un shell ou en ligne de commande en appelant `java` (ou `java.exe` sous Windows) et en fournissant l'archive Java de Bob en argument :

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

`--texture-compression` est une option sans valeur. Ajoutez-la pour activer la compression sélectionnée par les profils de texture ; omettez-la pour désactiver la compression des textures. L'ancienne forme `--texture-compression=true` est toujours acceptée. L'ancienne forme `--texture-compression=false` est ignorée et produit un avertissement ; omettez plutôt l'option.

Commandes disponibles :

`clean`
: Supprime les fichiers compilés du répertoire de build.

`distclean`
: Supprime tous les fichiers du répertoire de build.

`build`
: Compile les ressources accessibles depuis les racines de build sélectionnées et enregistre leur graphe de dépendances dans le fichier `game.graph.json` du dossier de sortie du build. La racine par défaut est `game.project`. Utilisez `--build-input` ou `--build-input-file` pour indiquer d’autres racines. Avec un [manifeste d’archives](/manuals/archive-manifest/), les règles des paquets peuvent aussi sélectionner des ressources. La commande `build` produit les ressources compilées que `bundle` placera dans les archives.

`bundle`
: Crée des archives à partir des ressources compilées et, lorsque Base est sélectionné, un bundle d’application propre à la plateforme. Indiquez la cible avec `--platform`. Bob nomme l’application d’après le titre du projet et la place dans le dossier de sortie du build ou dans le dossier indiqué par `--bundle-output`. La variante du moteur est `release` par défaut. Utilisez `--variant debug` pour obtenir un exécutable de débogage et `--exclude-archive` pour une application sans contenu.

`resolve`
: Résout toutes les dépendances envers des bibliothèques externes.

Plateformes et architectures disponibles :

`x86_64-macos`
: macOS 64 bits

`arm64-macos`
: macOS sur Apple Silicon (ARM)

`x86_64-win32`
: Windows 64 bits

`x86_64-linux`
: Linux 64 bits

`arm64-linux`
: Linux ARM64 pour Raspberry Pi et les appareils portables sous Linux.

`arm64_sim-ios`
: Simulateur iOS sur les Mac Apple Silicon. Les bundles pour le simulateur n'utilisent ni identité de signature ni profil de provisionnement ; `--identity` et `--mobileprovisioning` sont donc ignorées.

`arm64-ios`
: iOS 64 bits. Par défaut, la valeur de l'argument `--architectures` est `arm64-ios`.

`armv7-android`
: Android avec les architectures disponibles `armv7-android` 32 bits, `arm64-android` 64 bits et `x86_64-android` 64 bits. Par défaut, la valeur de l'argument `--architectures` est `armv7-android,arm64-android`. L'architecture `x86_64-android` est facultative (principalement utile pour les émulateurs Android, ChromeOS et Windows Subsystem for Android) et doit être ajoutée explicitement.

`wasm-web`
: HTML5 avec les architectures disponibles `wasm-web` et `wasm_pthread-web`. Par défaut, la valeur de l'argument `--architectures` est `wasm-web`.

Par défaut, Bob recherche un projet dans le répertoire courant et compile les ressources accessibles à partir de `game.project` dans *build/default*. Les ressources non référencées ne sont pas compilées. Si le code charge des fichiers bruts à partir de leur chemin à l'exécution, incluez-les au moyen du [paramètre de projet Custom Resources](/manuals/project-settings/#custom-resources) ; les autres ressources Defold nécessitent une référence accessible à partir d'une racine de build.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Vous pouvez enchaîner plusieurs commandes. Cet exemple résout les dépendances de bibliothèques, efface les résultats du build, compile les ressources et crée le bundle de l’application pour macOS :

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Séparer les étapes de compilation et de création du bundle {#separate-build-and-bundle-stages}

Conservez le dossier de sortie du build, y compris `game.graph.json`, si vous exécutez les commandes dans des processus ou des étapes d’intégration continue distincts. Utilisez le même projet, le même dossier de sortie, la même plateforme, les mêmes architectures, la même variante et les mêmes paramètres de compilation pour les deux commandes. Lors de la création du bundle, Bob lit le manifeste d’archives courant et utilise le graphe enregistré. Relancez la compilation si les ressources sources changent ou si les règles du manifeste sélectionnent des ressources absentes du graphe.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Si vous utilisez `--experimental-path-minification`, transmettez l’option aux deux commandes et conservez `minified_paths.json` avec les résultats du build. Bob valide la correspondance enregistrée et signale quand une nouvelle compilation est nécessaire.

### Sélectionner des paquets d’archives {#selecting-archive-packages}

Utilisez la même sélection pour `build` et `bundle` si vous les exécutez séparément. Consultez le manuel des [manifestes d’archives](/manuals/archive-manifest/) pour définir les paquets.

| Sélection | Résultat de la création du bundle |
| --- | --- |
| Aucune option de sélection | Une application autonome dont le paquet Base inclut le contenu des paquets externes. |
| `--all-packages` | L’application contenant Base après séparation des paquets, ainsi que tous les paquets externes. |
| `--package base` | Uniquement l’application contenant Base après séparation des paquets. Les ressources nécessaires au démarrage restent dans Base. |
| `--package common --package halloween` | Uniquement les paquets externes nommés. Ajoutez `--package base` si vous voulez également l’application. |

`--all-packages` ne prend aucune valeur. Utilisez cette option seule ou répétez `--package <name>` pour sélectionner les paquets. `--package` est incompatible avec `--all-packages`, `--build-input` et `--build-input-file`. Une compilation sélective conserve les autres résultats de compilation. La création du bundle recrée les paquets sélectionnés et conserve les fichiers produits pour les autres paquets.

`--archive` (`-a`) est obsolète et ignoré. `--liveupdate yes` sélectionne tous les paquets et `--liveupdate no` conserve la sélection par défaut. Les deux valeurs déclenchent un avertissement d’obsolescence. Une sélection explicite de paquets est prioritaire. Les projets qui utilisent les anciens paramètres Live Update peuvent sélectionner leur contenu externe avec `--package liveupdate`.

Utilisez `--bundle-report-html <file>` avec `bundle` pour connaître le contenu et la taille des paquets produits. `--build-report-html` et `--build-report-json` fournissent des informations sur les ressources compilées lors de `build`. Consultez les [rapports de build et de bundle](/manuals/profiling/#build-reports).


## Serveur de build {#build-server}

Bob choisit le serveur de build des extensions natives par défaut en fonction du canal de publication de sa distribution :

| Canal de publication de Bob | Serveur de build par défaut |
|---|---|
| `stable` | `https://build.defold.com` |
| Tout autre canal, y compris `beta` et `alpha` | `https://build-stage.defold.com` |

Exécutez `java -jar bob.jar --version` pour afficher le canal de publication ainsi que la version de Bob et les informations de build. L'option `--variant` contrôle la variante de build du moteur et ne modifie pas ce canal de publication.

Passez `--build-server <url>` pour sélectionner explicitement un serveur, y compris un [serveur Extender auto-hébergé](/manuals/extender-local-setup/). Cette option remplace la valeur par défaut pour tous les canaux de publication.

## Sortie HLSL avec un compilateur de shaders personnalisé {#hlsl-output-in-custom-shader-compiler-integrations}

Les outils qui appellent le pipeline de compilation des shaders de Bob peuvent lui demander le code source HLSL en texte brut lorsqu’un compilateur en aval produit le binaire final du shader. Ce réglage fait partie de l’API du compilateur. L’option en ligne de commande existante `--debug-output-hlsl` sélectionne une sortie HLSL pour le build, mais ne permet pas de choisir le texte source à la place du binaire.

Transmettez `ShaderCompilePipeline.Options` à la fabrique commune de compilateurs et définissez `hLSLOutputMode` :

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Utilisez le compilateur renvoyé dans votre procédure habituelle de compilation des shaders. `HLSL_OUTPUT_MODE_BINARY` est la valeur par défaut et conserve la chaîne habituelle de compilation binaire HLSL. `HLSL_OUTPUT_MODE_SOURCE` saute cette étape binaire et renvoie le texte HLSL à compiler en aval. Ce mode saute aussi la génération de la signature racine binaire dans le compilateur commun, tout en conservant la normalisation des interfaces entre les étapes vertex et fragment. Cette option ne modifie pas les sorties GLSL, MSL, WGSL ou SPIR-V.

Pour les outils qui utilisent les API de plus bas niveau, définissez `Shaderc.ShaderCompilerOptions.hLSLOutputMode` en Java ou `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` en C++. Ces API du compilateur font partie des outils du moteur et de build, distincts du SDK d’extensions utilisées à l’exécution. Le code source doit encore être compilé en aval avant de pouvoir remplacer le binaire attendu par DX12 à l’exécution.

Consultez les [options du pipeline de shaders](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) et les [options du compilateur natif](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h) pour connaître les interfaces introduites par ce changement.
