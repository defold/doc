---
title: Manifestes d’archives
brief: Répartissez le contenu du jeu en paquets à l’aide de règles ordonnées et de préréglages de compression, puis exportez ces paquets séparément.
---

# Manifestes d’archives {#archive-manifests}

Un manifeste d’archives (`.archivemanifest`) décrit la répartition des ressources de votre jeu entre les archives. Il définit des **paquets** qui regroupent les ressources à distribuer et des **règles** qui déterminent les fichiers et les dépendances à inclure dans chaque paquet.

Utilisez un manifeste d’archives pour distribuer avec l’application le contenu nécessaire au démarrage du jeu. Les joueurs peuvent ensuite télécharger des épisodes supplémentaires ou des événements saisonniers au moment voulu. Cela permet de réduire la taille du téléchargement initial et de laisser le jeu choisir le contenu facultatif à télécharger ultérieurement.

## Paquets {#packages}

Un paquet est un ensemble nommé de ressources utilisées à l’exécution. Ses paramètres de compression déterminent comment les ressources sont stockées. Defold détermine automatiquement le contenu du paquet spécial **Base** et l’inclut dans le bundle de l’application. Vous pouvez définir le contenu des autres paquets à l’aide de règles et les exporter séparément :

| Paquet | Utilisation |
| --- | --- |
| **Base** | Defold inclut ce paquet dans le bundle de l’application. Son contenu est donc disponible dès le démarrage du jeu. Placez-y les éléments nécessaires au démarrage, par exemple la collection principale, l’écran de chargement, les menus et le code qui télécharge les autres paquets. |
| **Autres paquets** | Ils stockent du contenu séparément de l’application : lots d’épisodes, ressources communes aux épisodes téléchargeables ou événements saisonniers. Les paquets ZIP peuvent être téléchargés et montés à l’exécution. |

Lorsque vous activez la création de paquets séparés lors de la création du bundle, les ressources sélectionnées pour ces paquets sont retirées de Base. Les autres ressources accessibles à partir des racines du build restent dans Base. Les ressources nécessaires au démarrage restent toujours dans **Base**, même si une règle les ajoute également à un autre paquet.

Utilisez des [proxys de collection](/manuals/collection-proxy/) pour différer le chargement des collections jusqu’à ce que leurs paquets soient disponibles. Une ressource référencée directement par le contenu de démarrage peut devoir rester dans Base. Lorsque vous sélectionnez un manifeste d’archives, Defold attribue les ressources aux paquets d’après ses règles. L’option **Exclude** des proxys de collection n’intervient pas dans cette répartition.

Une fois que votre jeu a téléchargé et monté un paquet, Defold peut accéder à ses ressources. Le jeu doit ensuite charger la collection qui utilise ces ressources au moyen d’un proxy.

## Règles et sélection des fichiers {#rules-and-file-selection}

Chaque paquet externe possède une liste ordonnée de règles. Chaque règle possède une opération (**Operation**, qui peut valoir **Add** ou **Remove**) et une cible (**Target**, qui peut valoir **Path** ou **Package**).

- **Path** sélectionne les fichiers du projet au moyen d’une expression régulière Java qui doit correspondre au chemin source complet, y compris le `/` initial. Pour sélectionner le contenu d’un dossier, écrivez une expression qui correspond aux chemins qu’il contient.
- **Package** sélectionne le contenu final d’un autre paquet nommé. Vous pouvez ainsi réutiliser une sélection ou retirer le contenu partagé d’un autre paquet.

Par exemple :

| Expression de chemin | Sélection |
| --- | --- |
| `/episodes/00/episode[.]collection` | Un seul fichier source de collection. |
| `/episodes/00/.*` | Tous les fichiers de `/episodes/00/`, y compris dans ses sous-dossiers. |
| `/episodes/0[0-9]/.*` | Tous les fichiers des dossiers des épisodes 00 à 09. |
| `/events/halloween/.*` | Tous les fichiers du dossier de l’événement d’Halloween. |

Ces motifs utilisent la syntaxe des expressions régulières. `.*` correspond à une suite quelconque de caractères et `[.]` à un point littéral. Les chemins sélectionnent des fichiers sources. Les ressources que Defold ajoute au paquet dépendent de la façon dont il compile ces fichiers.

### Fichiers sources et fichiers produits {#source-files-and-their-outputs}

Le pipeline de build traite les fichiers sources Defold tels que `.collection`, `.go`, `.script` et `.atlas`. Lors du build, Bob analyse les fichiers sources sélectionnés, suit leurs références à d’autres ressources et les compile. La sélection du paquet regroupe **tous les fichiers utilisés à l’exécution** que produit chaque source, y compris les fichiers générés, ainsi que les fichiers compilés de ses dépendances d’exécution.

Par exemple, si vous sélectionnez une collection, Defold ajoute la collection compilée, les objets de jeu (game objects) référencés, leurs composants, les scripts et les autres ressources nécessaires. Si vous sélectionnez un atlas, Defold ajoute les données compilées de l’atlas et les textures générées. Un seul fichier source peut donc ajouter plusieurs fichiers au paquet.

Les dépendances peuvent se trouver en dehors du dossier sélectionné par la règle. Par exemple, si vous sélectionnez `/episodes/00/episode[.]collection`, Defold peut également inclure des ressources de `/common/` si la collection les référence. Vous n’avez pas besoin d’énumérer ces dépendances dans une autre règle.

### Fichiers sans compilateur {#files-without-a-compiler}

Les fichiers sans compilateur de ressources enregistré, tels que les simples fichiers `.txt` ou `.json`, sont ajoutés **tels quels**. Leur contenu et leur chemin de ressource sont conservés. Bob n’analyse pas leur contenu pour y chercher des dépendances.

Par exemple, une fois que votre jeu a monté un paquet contenant `/episodes/00/description.txt`, il peut lire le fichier à ce chemin avec `sys.load_resource()`. Il suffit de sélectionner le fichier au moyen d’une règle, sans l’ajouter à `project.custom_resources`. Defold lui applique les paramètres de compression du paquet.

## Composer des paquets avec Add et Remove {#compose-packages-with-add-and-remove}

Defold traite les règles de chaque paquet de haut en bas :

1. **Add** ajoute les fichiers produits et les dépendances sélectionnés, ou le contenu du paquet référencé.
2. **Remove** retire cette sélection du contenu actuel du paquet.
3. Une règle **Add** placée plus bas peut réintégrer des ressources retirées par une règle précédente.

Une règle **Remove** agit uniquement sur le paquet courant. Elle ne modifie ni le contenu du paquet référencé ni les fichiers du projet. Lorsqu’une règle référence un autre paquet, Defold utilise son contenu final, quelle que soit sa position dans le panneau *Outline*.

### Épisodes et événements saisonniers {#episodes-and-seasonal-events}

Supposons que votre jeu comporte de nombreux épisodes et deux événements saisonniers. Gardez le menu de démarrage et le code de téléchargement dans Base. Placez les ressources communes aux épisodes téléchargeables et aux événements dans `/common/` et attribuez à chaque épisode ou événement son propre dossier.

Vous pouvez composer les paquets comme suit :

| Paquet | Règles dans l’ordre |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, puis **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, puis **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, puis **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, puis **Remove Package** `common` |

Pour chaque paquet d’épisodes ou d’événement, Defold ajoute d’abord les ressources sélectionnées et leurs dépendances, y compris les ressources partagées. Il en retire ensuite le contenu de `common`. Les ressources partagées restent ainsi disponibles dans le paquet `common`, téléchargeable séparément.

Pour jouer à l’épisode 07, par exemple, téléchargez et montez `common` et `episodes_00_09`. Pendant Halloween, téléchargez et montez aussi `halloween` lorsque son contenu devient nécessaire. Les joueurs n’ont pas besoin de télécharger les autres lots d’épisodes.

Une ressource peut appartenir à plusieurs paquets. Defold n’attribue pas automatiquement les ressources partagées à un paquet unique. Utilisez des règles Remove pour éviter de les dupliquer entre les paquets.

Vous pouvez aussi réunir plusieurs paquets dans un téléchargement plus volumineux. Par exemple, ajoutez trois règles Add Package au paquet `holiday_bundle` et sélectionnez `common`, `episodes_00_09` et `halloween`. Defold réunit leur contenu dans `holiday_bundle` en n’y incluant chaque ressource qu’une fois. Vous pouvez ensuite proposer le paquet combiné en complément des petits paquets.

Votre jeu choisit les paquets à télécharger et à monter. Si vous retirez les ressources partagées du paquet d’un épisode, le jeu doit aussi monter le paquet partagé avant de charger cet épisode. Defold ne télécharge ni ne monte automatiquement les paquets à partir des métadonnées des dépendances externes.
Attendez que les callbacks de montage signalent sa réussite avant de charger le contenu.
Au redémarrage de l’application, ajoutez de nouveau les points de montage nécessaires.

Consultez le manuel [Utiliser Live Update dans les scripts](/manuals/live-update-scripting/) pour connaître la procédure à suivre à l’exécution.

### Validation et aperçu des règles {#rule-validation-and-preview}

Pour les règles Path, le paramètre **No matches** définit le comportement à adopter lorsqu’une expression valide ne sélectionne aucun fichier. Vous pouvez choisir **Warn** (par défaut), **Error** ou **Ignore**. Defold signale comme erreurs les références à des paquets manquants, les références circulaires et les expressions non valides.

Utilisez la vue **Packages** du manifeste pour examiner Base et les autres paquets. Sélectionnez une ressource pour afficher sa source et les règles qui ont contribué à sa sélection. Utilisez **Search resources in all packages** pour trouver les paquets qui la contiennent. L’éditeur construit l’aperçu à partir de son graphe de dépendances. Consultez le rapport du bundle pour connaître le contenu compilé exact pour votre plateforme cible.

## Compression du conteneur et des fichiers {#container-and-file-compression}

Un manifeste d’archives comporte deux groupes indépendants de préréglages nommés sous **Compression Types**. Chaque paquet externe utilise un préréglage **Container Compression** et un préréglage **File Compression**. Plusieurs paquets peuvent partager les mêmes préréglages.

### Compression du conteneur {#container-compression}

Le conteneur détermine le format de sortie du paquet externe :

- **ZIP** crée un seul fichier `<package-name>.zip`. Utilisez ce format pour les paquets que vous souhaitez héberger, télécharger et monter avec un URI `zip:`. La compression ZIP s’applique aux entrées stockées dans le conteneur.
- **Folder** crée un dossier `<package-name>/`. Utilisez ce format si vos outils de déploiement doivent traiter les fichiers individuellement ou les assembler dans un autre format de distribution. Folder n’applique aucune compression au niveau du conteneur.
- Un **fournisseur Java personnalisé** peut utiliser un autre format de conteneur avec ses propres paramètres.

Vous pouvez choisir un niveau de compression ZIP compris entre `-1` et `9`. La valeur par défaut est `1`. Utilisez `-1` pour appliquer la valeur par défaut de Java et `0` pour désactiver la compression ZIP. Les niveaux supérieurs permettent de consacrer davantage de temps à la compression lors de la création du paquet. Comparez les tailles et les temps de build obtenus avec votre contenu.

### Compression des fichiers {#file-compression}

Defold compresse les données de chaque ressource indépendamment du conteneur :

- **LZ4** stocke les données sous forme compressée. Le moteur les décompresse au chargement. Choisissez cette option pour réduire la taille des ressources dans les archives. Les niveaux vont de `1` à `12`, avec `9` par défaut.
- **None** conserve les données des ressources sans compression LZ4. Choisissez cette option si votre chaîne de création de paquets nécessite des données non compressées ou si vos mesures montrent que la compression est peu utile pour votre contenu.

Certaines ressources restent non compressées si leur compilateur l’exige ou si LZ4 ne réduit pas suffisamment leur taille.

Vous pouvez combiner les deux niveaux de compression. Par exemple, un conteneur ZIP au niveau `0` peut contenir des ressources compressées avec LZ4. Vous pouvez aussi utiliser la compression ZIP en définissant File Compression sur `None`. Pour désactiver les deux niveaux de compression, choisissez Folder et None.

La configuration par défaut est ZIP avec LZ4. Si les données des ressources sont déjà compressées, la compression ZIP supplémentaire peut apporter peu de gain. Utilisez un rapport de bundle pour comparer les tailles finales des paquets. Mesurez aussi le temps de création des paquets et leur coût de chargement sur la plateforme cible.

Base utilise le format d’archive habituel de l’application et ne nécessite donc qu’un préréglage **File Compression**. Lorsqu’un manifeste d’archives est sélectionné, ses préréglages de compression des fichiers remplacent `project.compress_archive`.

## Compiler et créer un bundle avec Bob {#build-and-bundle-with-bob}

Après avoir défini les paquets nommés dans le manifeste, choisissez les options de sortie de Bob pour déterminer si les paquets doivent être écrits séparément de l’application :

| Sélection | Résultat de la création du bundle |
| --- | --- |
| Aucune option de paquet | Une application autonome. Le contenu des paquets nommés est inclus dans Base et aucun paquet externe n’est écrit. |
| `--all-packages` | L’application contenant le paquet Base du manifeste, ainsi qu’un fichier ou dossier distinct pour chaque paquet nommé. Cette option ne prend aucune valeur. |
| `--package base` | Uniquement l’application avec le paquet Base du manifeste. Le contenu des paquets externes doit être fourni séparément à l’exécution. |
| `--package common --package episodes_00_09` | Uniquement les deux paquets sélectionnés. Aucun bundle d’application n’est créé. |

Utilisez `--all-packages` pour produire ensemble l’application et tout le contenu téléchargeable :

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Remplacez `arm64-macos` par votre [plateforme cible](/manuals/bob/). Dans la boîte de dialogue de création de bundle de l’éditeur, **Publish Live Update content** active la séparation entre Base et les paquets externes.

Répétez `--package <name>` pour produire seulement certains paquets :

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

La sélection d’un paquet ne sélectionne pas automatiquement les paquets dont il dépend. Indiquez tous les paquets à exporter, par exemple `common` si le paquet d’un épisode en dépend. Ajoutez `--package base` si vous souhaitez aussi créer le bundle de l’application. Si vous sélectionnez un paquet combiné tel que `holiday_bundle`, tout son contenu est écrit. Les petits paquets que ses règles référencent ne sont pas écrits séparément.

### Emplacement des fichiers produits {#output-locations}

Le paramètre **Output Directory** du manifeste détermine où les paquets externes sont écrits. Sa valeur par défaut, `build/packages`, est relative à la racine du projet. Les paquets ZIP produisent des fichiers tels que `build/packages/episodes_00_09.zip`. Les paquets Folder produisent des dossiers tels que `build/packages/episodes_00_09/`.

L’option `--bundle-output` définit séparément la destination du bundle de l’application. Les paquets externes ne sont pas automatiquement placés dans ce dossier. Conservez le dossier de sortie des paquets en dehors du dossier d’application recréé lors de la création du bundle.

### Compiler séparément et examiner les résultats {#building-separately-and-inspecting-output}

Vous pouvez utiliser les options de sélection de paquets avec `build` et avec `bundle`. La commande `build` compile les ressources et enregistre leur graphe dans `game.graph.json`. La commande `bundle` lit ce graphe et les ressources compilées, puis applique le manifeste courant pour créer les archives. La commande build seule ne crée aucune archive.

Si vous exécutez les commandes séparément, utilisez la même plateforme, les mêmes architectures, la même variante et les mêmes paramètres de compilation. L’étape `bundle` ne compile pas les fichiers sources modifiés ou manquants. Relancez `build` après toute modification des sources ou après avoir sélectionné des ressources absentes du graphe enregistré.

Chaque appel à bundle recrée les paquets sélectionnés et conserve les fichiers produits pour les autres paquets. Vous ne pouvez pas combiner `--all-packages` avec `--package`, ni utiliser `--package` avec `--build-input` ou `--build-input-file`.

Pour vérifier les ressources incluses dans chaque paquet, ajoutez `--bundle-report-html bundle-report.html` à la commande de création du bundle. Le rapport indique aussi les tailles des ressources compilées et les tailles finales des archives. Vous pouvez ainsi vérifier les ressources partagées et comparer les préréglages de compression. Pour obtenir des informations sur la compilation, utilisez `--build-report-html` et `--build-report-json`.

::: sidenote
Les manifestes d’archives remplacent l’ancien mécanisme de création de paquets fondé sur `liveupdate.settings`, désormais obsolète. Defold prend toujours en charge les formats de sortie ZIP et Folder de l’ancien système. La publication intégrée vers Amazon S3 a été supprimée. Utilisez vos propres outils de déploiement pour téléverser les paquets générés.
:::

## Créer un lot d’épisodes {#create-an-episode-pack}

Dans cet exemple, nous créons une archive téléchargeable pour les épisodes 00 à 19. Conservez les fichiers de chaque épisode dans son propre dossier, de `/episodes/00/` à `/episodes/19/`. Utilisez des proxys de collection pour que votre jeu puisse charger chaque collection dès que son paquet est disponible. Pour répartir les épisodes dans des paquets plus petits ou ajouter du contenu saisonnier, utilisez les règles de composition décrites plus haut.

1. Dans <kbd>File ▸ New...</kbd>, choisissez **Archive Manifest**, donnez-lui le nom `content`, puis créez-le.

    ![Création de content.archivemanifest](images/archive-manifest/episodes-create.png)

2. Dans *game.project*, affectez `/content.archivemanifest` à **Archive → Manifest**. Effacez toute sélection explicite sous **Live update → Settings**. Ces deux paramètres sont incompatibles. Dans le manifeste, conservez la valeur par défaut de **Output Directory**, soit `build/packages`.

3. Dans le panneau Outline, sélectionnez `package1` et renommez-le `episodes_00_19`. Laissez **Container Compression** sur **Zip** et **File Compression** sur `LZ4 hc9`.

4. Faites un clic droit sur le paquet et choisissez **Add Rule**. Nommez la règle `episodes_00_19`, conservez **Add** pour **Operation** et **Path** pour **Target**, puis réglez **Path** sur `/episodes/[01][0-9]/.*`.

    ![Règle Add Path sélectionnant les dossiers des épisodes 00 à 19](images/archive-manifest/episodes-rule.png)

5. Sélectionnez le paquet pour consulter ses ressources compilées et ses dépendances dans la vue **Packages**. Utilisez **Search resources in all packages** pour vérifier quels paquets contiennent une ressource. Les ressources nécessaires au démarrage restent également dans Base.

6. Choisissez <kbd>Project ▸ Bundle ▸ ...</kbd> pour votre plateforme. Activez **Publish Live Update content**, laissez **Contentless bundle** désactivé, cliquez sur **Create Bundle...**, puis choisissez un dossier de sortie pour l’application.

    ![Création d’un bundle avec l’option Publish Live Update content activée](images/archive-manifest/episodes-bundle.png)

Defold crée l’application avec Base et écrit séparément le fichier `build/packages/episodes_00_19.zip`. Téléversez le ZIP sur votre serveur. Votre jeu peut ensuite le télécharger et le monter avant de charger un épisode de ce lot.

Testez cette procédure avec l’application distribuée sous forme de bundle. Lorsque vous compilez et lancez le jeu depuis l’éditeur, Defold n’exclut pas les ressources des paquets.
