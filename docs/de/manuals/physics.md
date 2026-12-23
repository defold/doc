---
title: Physik in Defold
brief: Defold enthält Physik-Engines für 2D und 3D. Damit kannst du Wechselwirkungen nach den Gesetzen der Newtonschen Physik zwischen verschiedenen Arten von Kollisionsobjekten simulieren.
---

# Physik {#physics}

Die Physik-Engines von Defold erkennen Überlappungen zwischen Kollisionsobjekten (collision objects) und simulieren, wie dynamische Objekte auf Schwerkraft, Kräfte und Kollisionen reagieren. Verwende 2D-Physik für Wechselwirkungen in der XY-Ebene und 3D-Physik für Wechselwirkungen, bei denen auch die Tiefe eine Rolle spielt.

Defold unterstützt derzeit folgende Engines.

- **2D**
  - Box2D v2 (Standard)
  - Box2D v3
- **3D**
  - Bullet 3D (Standard)
  - [Box3D](#box3d)

Öffne `game.project` im Defold-Editor und gehe zum Abschnitt **Physics**. Setze **Type** auf **2D** oder **3D**.

Wähle im Anwendungsmanifest (app manifest) unter [Physics 2D](/manuals/app-manifest/#physics-2d) und [Physics 3D](/manuals/app-manifest/#physics-3d) aus, welche Engines eingebunden werden sollen. Wähle **None**, um den jeweiligen Physiktyp auszuschließen.

Das Modul `physics` bietet gemeinsame Funktionen, etwa zum Empfangen von Kollisionsereignissen und für Strahlabfragen (raycasts). Um direkt auf Physikwelten und -körper zuzugreifen, verwende `b2d` für Box2D, `bullet3d` für Bullet 3D oder `b3d` für Box3D.

Die wichtigsten Konzepte der in Defold verwendeten Physik-Engines sind:

* **Kollisionsobjekte** - Ein Kollisionsobjekt ist eine Komponente (component), mit der du einem Spielobjekt (game object) physikalisches Verhalten gibst. Ein Kollisionsobjekt hat physikalische Eigenschaften wie Gewicht, Reibung und Form. [Erfahre, wie du ein Kollisionsobjekt erstellst](/manuals/physics-objects).
* **Kollisionsformen** - Ein Kollisionsobjekt kann entweder mehrere Grundformen oder eine einzelne komplexe Form verwenden, um seine räumliche Ausdehnung zu definieren. [Erfahre, wie du einem Kollisionsobjekt Formen hinzufügst](/manuals/physics-shapes).
* **Kollisionsgruppen** - Alle Kollisionsobjekte müssen einer vordefinierten Gruppe angehören, und jedes Kollisionsobjekt kann eine Liste anderer Gruppen angeben, mit denen es kollidieren kann. [Erfahre, wie du Kollisionsgruppen verwendest](/manuals/physics-groups).
* **Kollisionsnachrichten** - Wenn zwei Kollisionsobjekte kollidieren, sendet die Physik-Engine Nachrichten an die Spielobjekte, zu denen die Komponenten gehören. [Erfahre mehr über Kollisionsnachrichten](/manuals/physics-messages)

Zusätzlich zu den Kollisionsobjekten selbst kannst du auch **Zwangsbedingungen** für Kollisionsobjekte definieren, die meist als **Gelenke** bezeichnet werden. Damit verbindest du zwei Kollisionsobjekte und beschränkst ihre Bewegung oder übst auf andere Weise Kräfte aus, um ihr Verhalten in der Physiksimulation zu beeinflussen. [Erfahre mehr über Gelenke](/manuals/physics-joints).

Du kannst die Physikwelt außerdem entlang eines geraden Strahls untersuchen und auslesen. Das wird als **Strahlabfrage** bezeichnet. [Erfahre mehr über Strahlabfragen](/manuals/physics-ray-casts).


## Box3D

[Box3D](https://github.com/erincatto/box3d) verwendet dieselben Kollisionsobjekt-Komponenten, Kollisionsgruppen und -masken (collision masks), Kollisionsnachrichten und -ereignisse sowie dieselbe API `physics.raycast()` wie Bullet.

### Box3D aktivieren {#enable-box3d}

1. Öffne oder erstelle ein [Anwendungsmanifest](/manuals/app-manifest) und setze **Physics 3D** auf **Box3D**.
2. Weise das Manifest in `game.project` unter **Native Extension → App Manifest** zu und setze **Physics → Type** auf **3D**.
3. Erstelle einen Build oder ein Bundle des Projekts, um es mit der Box3D-Engine auszuführen.

In den [Box3D-Projekteinstellungen](/manuals/project-settings/#box3d) kannst du den Physik-Solver abstimmen und Arbeitsthreads im Hintergrund aktivieren.

### Von Bullet zu Box3D wechseln {#switching-from-bullet}

Box3D unterstützt Quader, Kugeln, Kapseln, konvexe Hüllen (convex hulls) und statische Dreiecksmeshes. Verwende für bewegliche Objekte, die in Bullet ein Dreiecksmesh nutzen, eine konvexe Hülle oder eine Kombination aus primitiven Formen. Lass die lokale Position und Drehung einer statischen Mesh-Form auf ihren Standardwerten und platziere die Form über die Transformation des Spielobjekts. [Erfahre mehr über 3D-Kollisionsformen](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Prüfe nach dem Wechsel erneut, ob der Spielablauf wie erwartet funktioniert, wenn er vom Zeitpunkt von Kontakten, vom Abprallen oder von ruhenden Körpern abhängt. Möglicherweise musst du die Eigenschaften der Kollisionsobjekte oder die Solver-Einstellungen neu abstimmen. Box3D verwendet eine eigene Einstellung für die Anzahl der Teilschritte. Die API [`bullet3d.constraint`](/manuals/physics-joints) ist spezifisch für Bullet.

## Einheiten der Physiksimulation {#units-used-by-the-physics-engine-simulation}

Die Physik-Engine simuliert Newtonsche Physik und ist darauf ausgelegt, mit den Einheiten Meter, Kilogramm und Sekunde (MKS) gut zu funktionieren. Außerdem ist die Physik-Engine auf bewegliche Objekte mit einer Größe im Bereich von 0,1 bis 10 Metern abgestimmt (statische Objekte können größer sein), und standardmäßig behandelt die Engine 1 Einheit (Pixel) als 1 Meter. Diese Umrechnung zwischen Pixeln und Metern ist auf Simulationsebene praktisch, aus Sicht der Spieleentwicklung aber nicht sehr nützlich. Mit den Standardeinstellungen würde eine Kollisionsform mit einer Größe von 200 Pixeln als 200 Meter groß behandelt. Das liegt weit außerhalb des empfohlenen Bereichs, zumindest für ein bewegliches Objekt.

Im Allgemeinen muss die Physiksimulation skaliert werden, damit sie mit der typischen Größe der Objekte in einem Spiel gut funktioniert. Der Skalierungsfaktor der Physiksimulation lässt sich in *game.project* über die [Einstellung für die Physikskalierung](/manuals/project-settings/#physics) ändern. Wenn du diesen Wert beispielsweise auf 0.02 setzt, werden 200 Pixel als 4 Meter behandelt. Beachte, dass die Schwerkraft (die ebenfalls in *game.project* geändert wird) erhöht werden muss, um die veränderte Skalierung auszugleichen.


## Physikaktualisierungen {#physics-updates}

Es wird empfohlen, die Physik-Engine in regelmäßigen Abständen zu aktualisieren, um eine stabile Simulation sicherzustellen (im Gegensatz zu Aktualisierungen in möglicherweise unregelmäßigen, von der Bildrate abhängigen Abständen). Du kannst die Physik mit einem festen Zeitschritt aktualisieren, indem du die [Einstellung Use Fixed Timestep](/manuals/project-settings/#physics) im Abschnitt Physics der Datei *game.project* aktivierst. Die Aktualisierungsfrequenz wird durch die [Einstellung Fixed Update Frequency](/manuals/project-settings/#engine) im Abschnitt Engine der Datei *game.project* gesteuert. Wenn du für die Physik einen festen Zeitschritt verwendest, wird außerdem empfohlen, über die Lebenszyklusfunktion `fixed_update(self, dt)` mit den Kollisionsobjekten deines Spiels zu interagieren, beispielsweise wenn du Kräfte auf sie ausübst.


### Arbeitsthreads in Box2D {#box2d-worker-threads}

Wenn du im App Manifest **Box2D Version 3** ausgewählt hast, kannst du die Physikberechnungen über **Box2D → Worker Count** in *game.project* auf mehrere CPU-Kerne verteilen.

```ini
[box2d]
worker_count = 3
```
Beim Standardwert `0` führt Defold die Physikberechnungen im aufrufenden Thread aus. Bei einem Wert von 1 bis 31 startet Defold pro Physikwelt entsprechend viele Arbeitsthreads im Hintergrund. Auch der Hauptthread beteiligt sich an den Berechnungen. Jede Sammlung auf oberster Ebene hat eine eigene Physikwelt mit einem eigenen Threadpool. Bei der älteren Box2D-Implementierung und bei Bullet bleibt die Einstellung wirkungslos.

Defold schließt jeden Physikschritt ab, bevor die Spiellogik weiterläuft. Skripte, Aktualisierungen von Transformationen und die Zustellung von Ereignissen laufen weiterhin im Hauptthread.
Die Aktualisierungsfrequenz der Physik und das Verhalten synchroner Abfragen bleiben dabei gleich. Erfordert ein Frame mehrere feste Physikschritte, stellt Defold die Physikereignisse unmittelbar nach jedem Schritt gebündelt zu, bevor der nächste beginnt.
Wenn du mit [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener) einen Listener registrierst, können die Arbeitsthreads auch Kontaktdaten im Hintergrund sammeln, bevor Defold das Ereignispaket an Lua übergibt.

In Builds mit Thread-Unterstützung für Windows, Linux, macOS, Android und iOS verwendet Defold dafür derzeit die nativen Scheduling-Funktionen des jeweiligen Betriebssystems. Fehlt auf einer Zielplattform die Unterstützung, protokolliert die Engine eine Warnung und führt die Physikberechnungen im aufrufenden Thread aus. Vergleiche die Leistung deines Spiels im Profiler mit und ohne Arbeitsthreads. Bei wenigen Physikobjekten können die Berechnungen mit Arbeitsthreads sogar länger dauern, weil Defold zusätzliche Zeit braucht, um die Threads zu verwalten und einzuplanen.


## Einschränkungen und häufige Probleme {#caveats-and-common-issues}

Sammlungs-Proxys
: Über Sammlungs-Proxys (collection proxies) kannst du mehr als eine Sammlung (collection) auf oberster Ebene, also eine *Spielwelt*, in die Engine laden. Dabei ist es wichtig zu wissen, dass jede Sammlung auf oberster Ebene eine eigene Physikwelt ist. Physikalische Wechselwirkungen ([Kollisionen, Trigger](/manuals/physics-messages) und [Strahlabfragen](/manuals/physics-ray-casts)) finden nur zwischen Objekten statt, die derselben Welt angehören. Selbst wenn die Kollisionsobjekte zweier Welten optisch genau übereinanderliegen, kann daher keine physikalische Wechselwirkung zwischen ihnen stattfinden.

Kollisionen werden nicht erkannt
: Wenn Kollisionen nicht korrekt behandelt oder erkannt werden, lies den Abschnitt zum [Debugging der Physik im Handbuch zur Fehlersuche](/manuals/debugging-game-logic/#debugging-problems-with-physics).
