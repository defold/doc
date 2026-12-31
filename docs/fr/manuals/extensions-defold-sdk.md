---
title: Extensions natives - SDK Defold
brief: Ce manuel décrit comment utiliser le SDK Defold lors de la création d'extensions natives.
---

# Le SDK Defold {#the-defold-sdk}

Le SDK Defold contient les fonctionnalités nécessaires pour déclarer une extension native et communiquer avec la couche native de bas niveau de la plateforme sur laquelle l'application s'exécute, ainsi qu'avec la couche Lua de haut niveau dans laquelle la logique du jeu est créée.

## Utilisation {#usage}

Les extensions C++ peuvent inclure le fichier d'en-tête agrégé `dmsdk/sdk.h` :

```cpp
#include <dmsdk/sdk.h>
```

L'en-tête agrégé contient des déclarations C++ et ne peut pas être inclus dans un fichier source C. Les fichiers source C doivent inclure les en-têtes `.h` individuels compatibles avec C dont ils ont besoin, par exemple :

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Actuellement, seule une partie de dmSDK dispose d'une interface en C pur ; tous les sous-systèmes C++ n'ont pas d'équivalent en C. Les fonctions et les types disponibles sont documentés dans la [présentation de l'API C](/ref/overview_defoldc/) et la [présentation de l'API C++](/ref/overview_defoldcpp/). Les en-têtes du SDK Defold sont fournis dans une archive distincte `defoldsdk_headers.zip` pour chaque [version de Defold publiée sur GitHub](https://github.com/defold/defold/releases). Vous pouvez utiliser ces en-têtes pour la complétion de code dans l'éditeur de votre choix.

Sous macOS, Defold utilise AppKit pour la fenêtre du jeu. Si votre extension utilisait une fenêtre GLFW, incluez `<dmsdk/graphics/graphics_native.h>` et appelez `dmGraphics::GetNativeOSXNSView()` pour obtenir la vue de contenu (`NSView`) de la fenêtre.

## Installation de l’adaptateur graphique dans la version 1.14.2 {#graphics-adapter-installation-in-1142}

Le moteur installe normalement son adaptateur graphique avant d’initialiser les extensions. La migration suivante concerne les hôtes de moteur personnalisés et le code natif chargé de l’initialisation graphique. Les extensions ordinaires doivent utiliser le contexte graphique existant du moteur.

À partir de Defold 1.14.2, `dmGraphics::InstallAdapter()` renvoie un `dmGraphics::Result` au lieu d’un `bool`. Le résultat en cas de réussite est `dmGraphics::RESULT_OK`, qui vaut zéro. Remplacez les tests booléens par une comparaison explicite :

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Les résultats possibles sont les suivants :

| Résultat | Signification |
|---|---|
| `RESULT_OK` | Un adaptateur a été installé. |
| `RESULT_ADAPTER_UNAVAILABLE` | Aucun adaptateur correspondant n’est enregistré. En sélection automatique, aucun adaptateur n’est enregistré. |
| `RESULT_ADAPTER_UNSUPPORTED` | Un adaptateur correspondant est enregistré mais n’est pas pris en charge. En sélection automatique, aucun des adaptateurs enregistrés n’est pris en charge. |

`InstallAdapter()` sans argument sélectionne l’adaptateur enregistré et pris en charge de plus haute priorité. `InstallAdapter(family)` considère uniquement la famille demandée et ne se replie jamais sur une autre famille. `ADAPTER_FAMILY_NONE` ne demande pas la sélection automatique : utilisez la surcharge sans argument.

L’installation vérifie la prise en charge de l’adaptateur sans créer de fenêtre ni de contexte graphique. Une installation réussie ne garantit donc pas que le contexte pourra être créé par la suite. Le moteur gère le repli au démarrage séparément. Supprimez tout contexte graphique existant avant de changer d’adaptateur ou d’appeler `dmGraphics::Finalize()`. Réinstaller l’adaptateur courant renvoie un résultat de réussite sans répéter son initialisation.

Consultez les [déclarations du SDK graphique](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h) pour connaître l’API introduite par ce changement.
