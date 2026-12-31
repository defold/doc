---
title: Développement avec Defold pour la plateforme Linux
brief: Ce manuel explique comment compiler et exécuter des applications Defold sous Linux
---

# Développement pour Linux {#linux-development}

Defold prend en charge Ubuntu à partir de la version 24.04 LTS. L’éditeur Linux fonctionne sur x86-64. Vous pouvez créer des bundles de jeu pour x86-64 et ARM64.

## Backends graphiques {#graphics-backends}

À partir de Defold 1.14.2, les builds Linux incluent par défaut Vulkan ainsi qu’OpenGL en solution de repli. Le moteur essaie d’abord Vulkan. Si Vulkan est indisponible ou si l’initialisation graphique échoue, il essaie OpenGL sur x86-64 ou OpenGL ES sur ARM64. Dans la version 1.14.1, le backend par défaut est OpenGL sur x86-64 et OpenGL ES sur ARM64.

Utilisez **Graphics (Linux)** dans un [manifeste d’application](/manuals/app-manifest/#graphics) pour sélectionner **OpenGL & Vulkan**, **Vulkan** ou **OpenGL**. Un moteur doté d’un seul backend ne peut pas se replier sur un backend absent. Un argument explicite du moteur, tel que `--graphics-adapter=vulkan`, désactive également le repli automatique.

Dans la version 1.14.2, l’environnement d’exécution Vulkan est chargé dynamiquement. L’absence de chargeur Vulkan n’empêche pas à elle seule le démarrage du moteur combiné avec OpenGL. Pour utiliser Vulkan, le système a toujours besoin d’un chargeur Vulkan fonctionnel et d’un pilote compatible. Consultez le journal du moteur pour connaître le backend sélectionné et la cause d’un éventuel échec d’initialisation.

Ces valeurs par défaut concernent le moteur du jeu. L’éditeur a ses propres exigences graphiques. Consultez la FAQ ci-dessous pour résoudre les problèmes liés à l’éditeur.

## Questions fréquentes {#faq}
:[Linux FAQ](../shared/linux-faq.md)
