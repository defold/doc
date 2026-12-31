---
title: Manifeste d'application
brief: Ce manuel décrit comment utiliser le manifeste d'application pour exclure des fonctionnalités du moteur.
---

# Manifeste d'application {#app-manifest}

Le manifeste d'application contrôle les fonctionnalités et les backends liés au moteur. Il est recommandé d'exclure les fonctionnalités inutilisées, car cela réduit la taille du fichier binaire final de votre jeu. Le manifeste d'application contient également des options de build, telles que les versions minimales de navigateurs prises en charge pour HTML5 et les paramètres de mémoire WebAssembly.

![](images/app_manifest/create-app-manifest.png)

## Appliquer le manifeste {#applying-the-manifest}

Dans `game.project`, affectez le manifeste sous **Native Extension → App Manifest**.

## Physique 2D {#physics-2d}

Sélectionnez l'implémentation de Box2D à inclure :

* **Box2D Version 3** - Inclut Box2D 3. Cette option doit être activée explicitement et peut produire des résultats de simulation différents de ceux de l'ancienne implémentation ; les projets existants peuvent donc nécessiter un réajustement de leurs paramètres de physique.
* **Box2D (Legacy Defold version)** - Inclut l'ancienne implémentation de Box2D de Defold. Il s'agit du choix par défaut.
* **None** - Exclut la physique 2D.

Les paramètres du solveur Box2D dépendent de la version. Consultez les [paramètres de projet Box2D](/manuals/project-settings/#box2d) pour en savoir plus.

## Physique 3D {#physics-3d}

Sélectionnez le moteur physique 3D à inclure.

* **Bullet** - Inclut Bullet 3D. Il s'agit du choix par défaut.
* **Box3D** - Inclut Box3D et son module Lua `b3d`.
* **None** - Exclut la physique 3D.

Pour exécuter une simulation 3D, réglez [Physics → Type](/manuals/project-settings/#physics) sur `3D` dans `game.project`. Consultez le [guide de configuration de Box3D et de migration depuis Bullet](/manuals/physics/#box3d) pour en savoir plus.

## Squelette + modèle {#rig-model}

Contrôlez les fonctionnalités des squelettes et des modèles, ou sélectionnez None pour exclure complètement les modèles et les squelettes. (Consultez la documentation de [`Model`](https://defold.com/manuals/model/#model-component)).


## Exclure l'enregistrement {#exclude-record}

Exclut l'enregistrement MP4 natif, le [module Lua `recorder`](/ref/recorder/) et le service HTTP d'enregistrement des builds de débogage pour ordinateur. L'enregistrement est déjà omis des builds de publication, sans interface graphique, mobiles et web. Consultez le [manuel d'enregistrement](/manuals/recording) pour connaître le flux de travail.


## Profileur {#profiler}

Contrôlez quand les fonctionnalités du profileur sont liées au moteur :

* **Debug Only** - Inclut le profileur uniquement dans les builds de débogage. Il s'agit du choix par défaut.
* **None** - Exclut les fonctionnalités du profileur de toutes les variantes de build.
* **Always** - Inclut le profileur dans les builds de débogage et de publication.

Le paramètre du manifeste d'application contrôle si le code du profileur est lié à un build. Les paramètres de la section `profiler` de *game.project* contrôlent le comportement du profileur à l'exécution. Découvrez comment utiliser les outils disponibles dans le [manuel de profilage](/manuals/profiling/).


## Son {#sound}

Les paramètres du son déterminent le système audio et les décodeurs liés au moteur.

Defold utilise par défaut le décodeur Vorbis scalaire. Pour activer SIMD, modifiez la section `context` de la plateforme cible dans le manifeste de l’application. Ajoutez `decoder_ogg` à `libs` et `decoder_ogg_nosimd` à `excludeLibs`.

### Exclure le son {#exclude-sound}

Exclut toutes les capacités de lecture audio du moteur.

### Exclure le décodeur audio : WAV {#exclude-sound-decoder-wav}

Exclut la prise en charge des ressources audio WAV.

### Exclure le décodeur audio : OGG {#exclude-sound-decoder-ogg}

Exclut la prise en charge des ressources audio Ogg Vorbis.

### Inclure le décodeur audio : Opus {#include-sound-decoder-opus}

Inclut la prise en charge des ressources audio Ogg Opus. Le décodeur Opus est exclu par défaut ; cette option doit donc être activée avant de pouvoir lire les ressources `.opus`. Consultez le [manuel du son](/manuals/sound/) pour connaître les formats pris en charge.


## Exclure les entrées {#exclude-input}

Exclut toute la gestion des entrées du moteur.


## Exclude GUI {#exclude-gui}

Retire du moteur les ressources, les composants et la prise en charge Lua des interfaces graphiques. Activez cette option uniquement si le projet n'utilise pas de scènes ni de scripts GUI. Les composants Label restent disponibles. Cette option est désactivée par défaut.


## Exclude Particle FX {#exclude-particle-fx}

Retire les ressources et les composants d'effets de particules, ainsi que le module Lua `particlefx`. Cela supprime également la prise en charge des nœuds de particules dans les scènes GUI ; les scènes GUI sans nœuds de particules restent prises en charge. Supprimez les références aux effets de particules et les appels à leurs API avant d'activer cette option. Elle est désactivée par défaut.


## Exclude Tilemaps {#exclude-tilemaps}

Retire les ressources et les composants tilemap, ainsi que le module Lua `tilemap`. Activez cette option uniquement si le projet n'utilise pas de composants tilemap ni leurs API. Les sources de tuiles utilisées par d'autres composants restent disponibles. Cette option est désactivée par défaut.


## Exclure Live Update {#exclude-live-update}

Exclut la [fonctionnalité Live Update](/manuals/live-update) du moteur.


## Exclure Image {#exclude-image}

Exclut le module de script `image` ([documentation](https://defold.com/ref/image/)) du moteur.


## Exclure Types {#exclude-types}

Exclut le module de script `types` ([documentation](https://defold.com/ref/types/)) du moteur.


## Exclure le transcodeur Basis {#exclude-basis-transcoder}

Exclut la [bibliothèque de compression de textures](/manuals/texture-profiles) Basis Universal du moteur.


## Utiliser la bibliothèque Android Support {#use-android-support-lib}

Utilise la bibliothèque obsolète Android Support Library à la place d'Android X. [En savoir plus](https://defold.com/manuals/android/#using-androidx).


## Graphismes {#graphics}

Sélectionnez les backends graphiques à inclure pour chaque plateforme. Un choix combiné inclut plusieurs backends afin que le moteur dispose d'une solution de repli lorsque son backend préféré n'est pas disponible. L'ajout de backends augmente la taille du moteur.

Windows et Linux disposent de champs distincts. L'option **DX12** sélectionne DirectX 12 sous Windows.

| Champ | Plateformes | Choix | Par défaut |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

Les valeurs par défaut pour Linux et Windows indiquées dans ce tableau s’appliquent à partir de Defold 1.14.2. Dans la version 1.14.1, Linux utilise OpenGL par défaut (OpenGL ES sur ARM64) et Windows utilise OpenGL. Pour conserver un backend précis lors d’une mise à niveau, sélectionnez-le explicitement dans le manifeste d’application.

Sous Linux, la combinaison par défaut privilégie Vulkan et utilise OpenGL sur x86-64 ou OpenGL ES sur ARM64 en cas d’échec. Sur Linux ARM64, l’option **OpenGL** utilise le backend OpenGL ES. Sous Android, la combinaison par défaut privilégie également Vulkan, avec OpenGL ES en solution de repli. Sous Windows, seul DX12 est inclus par défaut. Sélectionnez une combinaison telle que **OpenGL & DX12** pour disposer d’une solution de repli.

À partir de Defold 1.14.2, si le backend préféré ne peut pas ouvrir sa fenêtre ou créer son contexte graphique, la sélection automatique essaie un autre backend inclus et pris en charge. Ce repli nécessite que le moteur contienne un autre backend. Un argument explicite du moteur, tel que `--graphics-adapter=vulkan`, impose ce seul backend et désactive le repli automatique. Il ne permet pas d’ajouter un backend exclu par le manifeste.

macOS utilise le backend Metal natif par défaut. Le choix **Vulkan** sur macOS et iOS utilise Vulkan via MoltenVK. Le simulateur iOS (`arm64_sim-ios`) utilise toujours Metal, quel que soit le choix **Graphics (iOS)** pour les appareils.

## Utiliser le système complet de mise en page du texte {#use-full-text-layout-system}

Si cette option est activée (`true`), le système complet de mise en page du texte est inclus pour la mise en forme des glyphes, y compris dans les langues s'écrivant de droite à gauche. Activez cette option pour générer à l'exécution des polices TrueType (`.ttf`) ou OpenType (`.otf`), et définissez *Glyph Generation* sur **Dynamic** dans chaque ressource de police qui en a besoin. La génération dynamique prend en charge les modes **SDF** et **Vector**. Pour en savoir plus, consultez le [manuel des polices](/manuals/font/#enabling-runtime-fonts).


## Use Rich Text {#use-rich-text}

Inclut l'analyse du balisage de texte enrichi et les effets de style pour les labels et le texte GUI. Cette option est activée par défaut. Désactivez-la pour réduire la taille du moteur si le projet n'a besoin que de texte brut. Les labels et le texte GUI restent pris en charge, mais le balisage s'affiche comme du texte brut au lieu d'appliquer une mise en forme ou des effets.


## Versions minimales des navigateurs {#minimum-browser-versions}

Les champs YAML **`minSafariVersion`**, **`minFirefoxVersion`** et **`minChromeVersion`** définissent les versions minimales des navigateurs ciblés par Emscripten. Les valeurs par défaut actuelles et les versions minimales prises en charge diffèrent entre les cibles sans threads et avec threads :

| Cible | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

Définissez les valeurs de remplacement dans le contexte de la cible concernée. La cible avec threads a également des [exigences d'hébergement](/manuals/html5/#creating-html5-bundle) supplémentaires. Consultez la référence des paramètres Emscripten pour [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version), [`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version) et [`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version).

## Mémoire initiale (HTML5) {#initial-memory-html5}
Nom du champ YAML : **`initialMemory`**
Valeur par défaut : **33554432**

La quantité initiale de mémoire allouée à l'application web, en octets. La valeur doit être un multiple de la taille d'une page WebAssembly (64 KiB). Consultez le paramètre [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory) d'Emscripten.

Cette option fournit la valeur par défaut à la compilation. La valeur [`html5.heap_size`](/manuals/html5/#heap-size) de *game.project* la remplace à l'exécution.

## Taille de la pile (HTML5) {#stack-size-html5}
Nom du champ YAML : **`stackSize`**
Valeur par défaut : **5242880**

La taille de la pile de l'application, en octets. Consultez le paramètre [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size) d'Emscripten.
