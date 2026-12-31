---
title: Defold-Entwicklung für die Linux-Plattform
brief: Dieses Handbuch beschreibt, wie du Builds von Defold-Anwendungen für Linux erstellst und die Anwendungen unter Linux ausführst
---

# Entwicklung für Linux {#linux-development}

Defold unterstützt Ubuntu ab Version 24.04 LTS. Der Linux-Editor läuft auf x86-64. Du kannst Spiele für x86-64 und ARM64 bündeln.

## Grafik-Backends {#graphics-backends}

Ab Defold 1.14.2 enthalten Linux-Builds standardmäßig Vulkan und ein OpenGL-Backend als Ausweichmöglichkeit. Die Engine versucht zuerst Vulkan. Ist es nicht verfügbar oder schlägt die Grafikinitialisierung fehl, versucht sie unter x86-64 OpenGL und unter ARM64 OpenGL ES. In 1.14.1 ist OpenGL auf x86-64 und OpenGL ES auf ARM64 die Standardeinstellung.

Wähle unter **Graphics (Linux)** in einem [Anwendungsmanifest](/manuals/app-manifest/#graphics) **OpenGL & Vulkan**, **Vulkan** oder **OpenGL** aus. Eine Engine mit nur einem Backend kann auf kein anderes ausweichen. Ein explizites Engine-Argument wie `--graphics-adapter=vulkan` deaktiviert das automatische Ausweichen ebenfalls.

Ab 1.14.2 wird die Vulkan-Laufzeit dynamisch geladen. Allein das Fehlen des Vulkan-Loaders hindert eine kombinierte Engine nicht daran, mit ihrem OpenGL-Backend zu starten. Für Vulkan benötigt das System weiterhin einen funktionsfähigen Vulkan-Loader und einen kompatiblen Treiber. Das Engine-Protokoll zeigt, welches Backend ausgewählt wurde und warum ein Initialisierungsversuch fehlgeschlagen ist.

Diese Standardwerte gelten für die Spiel-Engine. Für den Editor gelten eigene Grafikanforderungen. Hinweise zur Fehlerbehebung im Editor findest du in den FAQ weiter unten.

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
