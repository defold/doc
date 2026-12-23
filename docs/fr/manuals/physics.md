---
title: La physique dans Defold
brief: Defold intègre des moteurs physiques pour la 2D et la 3D. Ils vous permettent de simuler les interactions de la physique newtonienne entre différents types d'objets de collision.
---

# Physique {#physics}

Les moteurs physiques de Defold détectent les chevauchements entre les objets de collision et simulent la façon dont les objets dynamiques réagissent à la gravité, aux forces et aux collisions. Utilisez la physique 2D pour les interactions dans le plan XY et la physique 3D pour celles qui dépendent aussi de la profondeur.

Voici les moteurs pris en charge par Defold.

- **2D**
  - Box2D v2 (par défaut)
  - Box2D v3
- **3D**
  - Bullet 3D (par défaut)
  - [Box3D](#box3d)

Dans l'éditeur Defold, ouvrez `game.project` et accédez à la section **Physics**. Réglez **Type** sur **2D** ou **3D**.

Dans le manifeste d'application, utilisez les paramètres [Physics 2D](/manuals/app-manifest/#physics-2d) et [Physics 3D](/manuals/app-manifest/#physics-3d) pour sélectionner les moteurs à inclure. Sélectionnez **None** pour exclure un type de simulation.

Le module `physics` fournit des opérations courantes, comme écouter les événements de collision et lancer des rayons. Pour accéder directement aux mondes et aux corps physiques, utilisez `b2d` avec Box2D, `bullet3d` avec Bullet 3D ou `b3d` avec Box3D.

Les principaux concepts des moteurs physiques utilisés dans Defold sont les suivants :

* **Objets de collision** - Un objet de collision est un composant (component) qui vous permet de donner un comportement physique à un objet de jeu (game object). Un objet de collision possède des propriétés physiques telles que le poids, le frottement et la forme. [Découvrez comment créer un objet de collision](/manuals/physics-objects).
* **Formes de collision** - Un objet de collision peut utiliser plusieurs formes primitives ou une seule forme complexe pour définir son étendue dans l'espace. [Découvrez comment ajouter des formes à un objet de collision](/manuals/physics-shapes).
* **Groupes de collision** - Tous les objets de collision doivent appartenir à un groupe prédéfini et chaque objet de collision peut spécifier une liste d'autres groupes avec lesquels il peut entrer en collision. [Découvrez comment utiliser les groupes de collision](/manuals/physics-groups).
* **Messages de collision** - Lorsque deux objets de collision entrent en collision, le moteur physique envoie des messages aux objets de jeu auxquels appartiennent les composants. [En savoir plus sur les messages de collision](/manuals/physics-messages)

En plus des objets de collision eux-mêmes, vous pouvez définir des **contraintes** sur les objets de collision, plus couramment appelées **articulations**, pour relier deux objets de collision et limiter leur comportement dans la simulation physique, ou l'influencer d'autres manières en leur appliquant des forces. [En savoir plus sur les articulations](/manuals/physics-joints).

Vous pouvez également sonder le monde physique et en lire les informations le long d'un rayon rectiligne à l'aide d'un **lancer de rayon**. [En savoir plus sur les lancers de rayons](/manuals/physics-ray-casts).


## Box3D {#box3d}

[Box3D](https://github.com/erincatto/box3d) utilise les mêmes composants d'objet de collision, groupes et masques, messages et événements de collision, ainsi que la même API `physics.raycast()` que Bullet.

### Activer Box3D {#enable-box3d}

1. Ouvrez ou créez un [manifeste d'application](/manuals/app-manifest) et réglez **Physics 3D** sur **Box3D**.
2. Dans `game.project`, affectez le manifeste sous **Native Extension → App Manifest** et réglez **Physics → Type** sur **3D**.
3. Créez un build ou un bundle du projet pour l'exécuter avec le moteur Box3D.

Pour régler le solveur ou activer les threads de travail en arrière-plan, consultez les [paramètres Box3D du projet](/manuals/project-settings/#box3d).

### Migrer depuis Bullet {#switching-from-bullet}

Box3D prend en charge les boîtes, les sphères, les capsules, les enveloppes convexes et les maillages triangulés statiques. Pour les objets mobiles qui utilisent un maillage triangulé avec Bullet, utilisez une enveloppe convexe ou une combinaison de formes primitives. Gardez la position et la rotation locales d'une forme de maillage statique à leurs valeurs par défaut et utilisez la transformation de l'objet de jeu pour la placer. [En savoir plus sur les formes de collision 3D](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Après la migration, vérifiez les mécaniques de jeu qui dépendent du moment où les contacts se produisent, des rebonds ou des corps au repos. Vous devrez peut-être ajuster les propriétés des objets de collision ou les paramètres du solveur. Box3D utilise son propre nombre de sous-étapes. L'[API `bullet3d.constraint`](/manuals/physics-joints) est propre à Bullet.

## Unités utilisées par la simulation du moteur physique {#units-used-by-the-physics-engine-simulation}

Le moteur physique simule la physique newtonienne et est conçu pour bien fonctionner avec les unités mètres, kilogrammes et secondes (MKS). De plus, le moteur physique est réglé pour bien fonctionner avec des objets mobiles dont la taille est comprise entre 0.1 et 10 mètres (les objets statiques peuvent être plus grands) et, par défaut, il considère 1 unité (pixel) comme 1 mètre. Cette conversion entre pixels et mètres est pratique pour la simulation, mais elle n'est pas très utile du point de vue de la création d'un jeu. Avec les paramètres par défaut, une forme de collision de 200 pixels serait considérée comme mesurant 200 mètres, ce qui dépasse largement la plage recommandée, du moins pour un objet mobile.

En général, il est nécessaire de mettre la simulation physique à l'échelle pour qu'elle fonctionne bien avec la taille habituelle des objets d'un jeu. L'échelle de la simulation physique peut être modifiée dans *game.project* au moyen du [paramètre d'échelle de la physique](/manuals/project-settings/#physics). Si vous réglez cette valeur sur 0.02, par exemple, 200 pixels seront considérés comme 4 mètres. Notez que la gravité (également modifiable dans *game.project*) doit être augmentée pour tenir compte du changement d'échelle.


## Mises à jour de la physique {#physics-updates}

Il est recommandé de mettre à jour le moteur physique à intervalles réguliers pour assurer la stabilité de la simulation (plutôt qu'à des intervalles potentiellement irréguliers dépendant de la fréquence d'images). Vous pouvez utiliser une mise à jour à pas fixe pour la physique en cochant le [paramètre Use Fixed Timestep](/manuals/project-settings/#physics) de la section Physics du fichier *game.project*. La fréquence de mise à jour est contrôlée par le [paramètre Fixed Update Frequency](/manuals/project-settings/#engine) de la section Engine du fichier *game.project*. Lorsque vous utilisez un pas de temps fixe pour la physique, il est également recommandé d'utiliser la fonction de cycle de vie `fixed_update(self, dt)` pour interagir avec les objets de collision de votre jeu, par exemple pour leur appliquer des forces.


### Threads de travail de Box2D {#box2d-worker-threads}

Si vous sélectionnez **Box2D Version 3** dans l'App Manifest, le paramètre **Box2D → Worker Count** de *game.project* vous permet de répartir les calculs de physique sur plusieurs cœurs du processeur.

```ini
[box2d]
worker_count = 3
```
Avec la valeur par défaut (`0`), Defold exécute la simulation physique sur le thread appelant. Si vous choisissez une valeur entre 1 et 31, Defold crée autant de threads de travail en arrière-plan pour chaque monde physique. Le thread principal participe lui aussi aux calculs. Chaque collection de premier niveau dispose ainsi de son propre monde physique et de son propre groupe de threads. Ce paramètre reste sans effet avec l'implémentation historique de Box2D et avec Bullet.

Defold termine chaque pas de simulation avant de poursuivre l'exécution du jeu. L'exécution des scripts, la mise à jour des transformations et la distribution des événements ont toujours lieu sur le thread principal.
L'ajout de threads de travail ne change ni la fréquence des mises à jour de la physique ni le comportement des requêtes synchrones. Si une même image nécessite plusieurs pas de physique fixes, Defold transmet les événements physiques par lots dès la fin de chaque pas, avant de commencer le suivant.
Si vous enregistrez un écouteur avec [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener), les threads de travail peuvent aussi recueillir les données de contact en arrière-plan avant que Defold transmette le lot à Lua.

Les threads de travail utilisent actuellement les primitives d'ordonnancement natives dans les builds Windows, Linux, macOS, Android et iOS qui prennent en charge les threads. Sur les cibles incompatibles, le moteur consigne un avertissement et exécute la physique sur le thread appelant. Profilez votre jeu avec et sans threads de travail. S'il contient peu d'objets physiques, le temps consacré à la gestion et à l'ordonnancement de ces threads peut ralentir la simulation.


## Précautions et problèmes courants {#caveats-and-common-issues}

Proxys de collection
: Les proxys de collection (collection proxy) permettent de charger plusieurs collections de premier niveau, ou *mondes de jeu (game world)*, dans le moteur. Dans ce cas, il est important de savoir que chaque collection de premier niveau constitue un monde physique distinct. Les interactions physiques ([collisions, déclencheurs](/manuals/physics-messages) et [lancers de rayons](/manuals/physics-ray-casts)) ne se produisent qu'entre des objets appartenant au même monde. Ainsi, même si les objets de collision de deux mondes se superposent visuellement, aucune interaction physique ne peut avoir lieu entre eux.

Collisions non détectées
: Si les collisions ne sont pas traitées ou détectées correctement, consultez la section sur le [débogage de la physique dans le manuel de débogage](/manuals/debugging-game-logic/#debugging-problems-with-physics).
