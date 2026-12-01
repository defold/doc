---
title: Paramètres Live Update (obsolètes)
brief: Utilisez les manifestes d’archives pour créer vos paquets. Ce manuel décrit les anciens paramètres Live Update et le fonctionnement commun aux deux méthodes à l’exécution.
---

# Mise à jour en direct (Live Update) {#live-update}

::: important
**Obsolète.** La création de paquets avec `liveupdate.settings` décrite ci-dessous est obsolète. Utilisez les [manifestes d’archives](/manuals/archive-manifest/) pour les nouveaux projets. L’API Live Update reste prise en charge à l’exécution et permet de monter du contenu produit par l’une ou l’autre méthode.
:::

Lors de la création du bundle d'un jeu, Defold regroupe toutes les ressources du jeu dans le paquet propre à la plateforme cible. Dans la plupart des cas, ce comportement est préférable, car le moteur en cours d'exécution a un accès immédiat à toutes les ressources et peut les charger rapidement depuis le support de stockage. Cependant, il existe des situations où vous souhaitez reporter le chargement de certaines ressources à une étape ultérieure. Par exemple :

- Votre jeu comporte une série d'épisodes et vous souhaitez n'inclure que le premier, afin que les joueurs puissent l'essayer avant de décider s'ils veulent poursuivre le reste du jeu.
- Votre jeu cible HTML5. Dans le navigateur, charger une application depuis le stockage signifie que la totalité du paquet de l'application doit être téléchargée avant le démarrage. Sur une telle plateforme, vous pouvez souhaiter envoyer un paquet de démarrage minimal pour lancer rapidement l'application, avant de télécharger le reste des ressources du jeu.
- Votre jeu contient des ressources très volumineuses (images, vidéos, etc.) dont vous souhaitez reporter le téléchargement jusqu'au moment où elles vont apparaître dans le jeu. Cela permet de réduire la taille de l'installation.

La fonctionnalité Live Update étend le concept de proxy de collection (collection proxy) avec un mécanisme qui permet au moteur d'exécution de récupérer et de stocker dans le bundle de l'application des ressources volontairement exclues du bundle lors du build.

## Manifestes d’archives {#archive-manifests}

Consultez le [manuel des manifestes d’archives](/manuals/archive-manifest/) pour en savoir plus sur les paquets, la sélection des fichiers, les règles Add et Remove, la compression et l’exportation séparée des paquets. Un exemple illustré y détaille la création d’un lot d’épisodes. Les deux méthodes utilisent la même [API de téléchargement et de montage à l’exécution](/manuals/live-update-scripting/).

## Anciens paramètres Live Update {#legacy-live-update-settings}

Un projet peut encore utiliser un fichier `liveupdate.settings` et la propriété **Exclude** des proxys de collection. Cette méthode est obsolète. Sélectionnez le fichier de paramètres sous **Live Update → Settings** dans *game.project*. Effacez cette sélection avant de choisir un manifeste d’archives.

1. Cochez **Exclude** sur les proxys de collection dont vous souhaitez publier le contenu séparément. Les ressources également nécessaires à Base restent dans l’application.
2. Ouvrez <kbd>Project ▸ Live Update Settings...</kbd> et sélectionnez **Zip** (par défaut) ou **Folder**. Configurez le chemin d’exportation dans le fichier de paramètres.
3. Activez **Publish Live Update content** dans la boîte de dialogue de création du bundle. Cette opération exporte un paquet externe unique que Bob peut également sélectionner avec `--package liveupdate`. Dans cet ancien système, le fichier publié `liveupdate.game.dmanifest` conserve la liste des ressources nécessaires à la distribution. Le manifeste de l’application omet les entrées propres au paquet externe.

Créez le bundle de l’application et lancez-le pour tester la distribution des paquets. <kbd>Project ▸ Build</kbd> exécute le jeu avec les ressources du dossier de sortie du build de l’éditeur.

## Live Update sur Android {#live-update-on-android}

Vous pouvez utiliser Play Asset Delivery pour télécharger et monter du contenu Live Update. Pour en savoir plus, consultez [le manuel officiel](https://defold.com/extension-pad/).

## Vérification du contenu {#content-verification}

L'une des principales fonctionnalités du système Live Update est de pouvoir utiliser de nombreuses archives de contenu, provenant éventuellement de différentes versions de Defold.

Par défaut, `liveupdate.add_mount()` ajoute une vérification de la version du moteur lors de l'ajout d'un point de montage.
Cela signifie que l'archive de base du jeu et les archives Live Update doivent être créées en même temps, avec la même version du moteur, à l'aide de l'option de création de bundle. Cela invalidera toutes les archives précédemment téléchargées par le client, qui devra télécharger à nouveau le contenu.

Ce comportement peut être désactivé à l'aide d'un indicateur dans les options.
Une fois cette vérification désactivée, la responsabilité de vérifier le contenu revient entièrement au développeur, qui doit garantir que chaque archive Live Update fonctionnera avec le moteur en cours d'exécution.

Nous vous recommandons de stocker des métadonnées pour chaque point de montage, afin que l'application puisse décider si le paquet doit rester monté. Validez-le après l'ajout du point de montage, y compris lorsque l'application ajoute de nouveau les points de montage dont elle a besoin au démarrage.
Une façon de procéder consiste à ajouter un fichier supplémentaire à l'archive zip après la création du bundle du jeu. Par exemple, insérez un fichier `metadata.json` contenant les informations dont le jeu a besoin, puis récupérez-le avec `sys.load_resource("/metadata.json")` après le montage. _Utilisez un chemin de ressource unique pour les données personnalisées de chaque point de montage, sinon la recherche de ressource renverra le fichier du point de montage ayant la priorité la plus élevée._

À défaut, vous risquez de vous retrouver avec du contenu totalement incompatible avec le moteur, ce qui forcera celui-ci à quitter.

## Points de montage {#mounts}

Le système Live Update peut utiliser plusieurs archives de contenu en même temps.
Chaque archive est « montée » dans le système de ressources du moteur, avec un nom et une priorité.

Si deux archives contiennent le même fichier `sprite.texturec`, le moteur chargera celui du point de montage ayant la priorité la plus élevée.

Le moteur ne conserve aucune référence à une ressource dans un point de montage. Une fois qu'une ressource est chargée en mémoire, l'archive peut être démontée. La ressource restera en mémoire jusqu'à son déchargement.

Les points de montage sont actifs uniquement pour la session actuelle du moteur. Après un redémarrage, l'application doit rappeler `liveupdate.add_mount()` pour chaque paquet dont elle a besoin. Stockez l'emplacement du paquet, le nom du point de montage et sa priorité dans des données persistantes gérées par l'application si ces choix doivent être conservés d'une session à l'autre.

::: sidenote
Monter une archive Zip ou un dossier ne copie ni ne déplace cet élément. Le contenu monté doit rester à l'emplacement indiqué tant que le point de montage est utilisé.
:::

## Utiliser Live Update dans les scripts {#scripting-with-live-update}

Pour utiliser le contenu Live Update, vous devez télécharger les données et les monter dans votre jeu.
Pour en savoir plus, consultez [l'utilisation de Live Update dans les scripts](/manuals/live-update-scripting).

## Points à prendre en compte lors du développement {#development-caveats}

Débogage
: Lorsque vous exécutez une version de votre jeu sous forme de bundle, vous n'avez pas d'accès direct à une console. Cela pose des problèmes pour le débogage. Cependant, vous pouvez lancer l'application depuis la ligne de commande ou en double-cliquant directement sur le fichier exécutable du bundle :

  ![Exécution d'une application sous forme de bundle](images/live-update/run-bundle.png)

  Le jeu démarre alors avec une fenêtre de shell qui affiche la sortie de toutes les instructions `print()` :

  ![Sortie de la console](images/live-update/run-bundle-console.png)

Forcer un nouveau téléchargement des ressources
: Le développeur peut télécharger le contenu dans le fichier ou le dossier de son choix, mais celui-ci se trouve souvent sous le chemin de l'application. L'emplacement du dossier de données de l'application dépend du système d'exploitation. Vous pouvez le trouver avec `print(sys.get_save_file("", ""))`. Pour forcer un téléchargement, supprimez le paquet téléchargé et l'entrée correspondante dans tout état géré par l'application. Il n'existe aucune liste de points de montage gérée par le moteur à supprimer ; les points de montage ne sont pas conservés après un redémarrage.

  ![Stockage local](images/live-update/local-storage.png)
