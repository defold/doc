---
title: Native Erweiterungen - Defold SDK
brief: Dieses Handbuch beschreibt, wie du beim Erstellen nativer Erweiterungen mit dem Defold SDK arbeitest.
---

# Das Defold SDK {#the-defold-sdk}

Das Defold SDK enthält die erforderlichen Funktionen, um eine native Erweiterung (native extension) zu deklarieren und sowohl mit der systemnahen nativen Plattformschicht, auf der die Anwendung läuft, als auch mit der übergeordneten Lua-Schicht, in der die Spiellogik erstellt wird, zu interagieren.

## Verwendung {#usage}

C++-Erweiterungen können die Sammelheaderdatei `dmsdk/sdk.h` einbinden:

```cpp
#include <dmsdk/sdk.h>
```

Der Sammelheader enthält C++-Deklarationen und kann nicht in eine C-Quelldatei eingebunden werden. C-Quelldateien sollten die einzelnen C-kompatiblen `.h`-Headerdateien einbinden, die sie benötigen, zum Beispiel:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Nur ein Teil von dmSDK verfügt derzeit über eine reine C-Schnittstelle; nicht jedes C++-Subsystem hat eine Entsprechung in C. Die verfügbaren Funktionen und Typen sind in der [Übersicht der C-API](/ref/overview_defoldc/) und der [Übersicht der C++-API](/ref/overview_defoldcpp/) dokumentiert. Die Headerdateien des Defold SDK sind als separates Archiv `defoldsdk_headers.zip` in jeder [Defold-Veröffentlichung auf GitHub](https://github.com/defold/defold/releases) enthalten. Du kannst diese Headerdateien für die Codevervollständigung im Editor deiner Wahl verwenden.

Unter macOS verwendet Defold AppKit für das Spielfenster. Falls deine Erweiterung bisher ein GLFW-Fenster verwendet hat, binde `<dmsdk/graphics/graphics_native.h>` ein und rufe `dmGraphics::GetNativeOSXNSView()` auf, um die Inhaltsansicht (`NSView`) des Fensters abzurufen.

## Grafikadapter in 1.14.2 installieren {#graphics-adapter-installation-in-1142}

Die Engine installiert ihren Grafikadapter normalerweise vor der Initialisierung der Erweiterungen. Die folgenden Migrationsschritte gelten für eigene Engine-Hosts und nativen Code, der die Grafik selbst initialisiert. Gewöhnliche Erweiterungen sollten den bereits vorhandenen Grafikkontext der Engine verwenden.

Ab Defold 1.14.2 gibt `dmGraphics::InstallAdapter()` anstelle von `bool` einen Wert vom Typ `dmGraphics::Result` zurück. Erfolg entspricht `dmGraphics::RESULT_OK` mit dem Zahlenwert null. Ersetze boolesche Erfolgsprüfungen durch einen expliziten Vergleich:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Die möglichen Rückgabewerte sind:

| Ergebnis | Bedeutung |
|---|---|
| `RESULT_OK` | Ein Adapter wurde erfolgreich installiert. |
| `RESULT_ADAPTER_UNAVAILABLE` | Kein passender Adapter ist registriert. Bei automatischer Auswahl ist überhaupt kein Adapter registriert. |
| `RESULT_ADAPTER_UNSUPPORTED` | Ein passender Adapter ist registriert, wird aber nicht unterstützt. Bei automatischer Auswahl wird keiner der registrierten Adapter unterstützt. |

`InstallAdapter()` ohne Argumente wählt den unterstützten registrierten Adapter mit der höchsten Priorität aus. `InstallAdapter(family)` berücksichtigt ausschließlich die angeforderte Familie und greift nie auf eine andere zurück. `ADAPTER_FAMILY_NONE` fordert keine automatische Auswahl an. Verwende dafür die Überladung ohne Argumente.

Die Installation prüft, ob der Adapter unterstützt wird, erstellt aber weder ein Fenster noch einen Grafikkontext. Eine erfolgreiche Installation garantiert daher nicht, dass die spätere Erstellung des Kontexts gelingt. Die Engine behandelt das Ausweichen auf andere Backends beim Start separat. Lösche einen vorhandenen Grafikkontext, bevor du den Adapter wechselst oder `dmGraphics::Finalize()` aufrufst. Die erneute Installation des aktuellen Adapters meldet Erfolg und überspringt die Initialisierung.

Die mit dieser Änderung eingeführte API findest du in den [Deklarationen des Grafik-SDK](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h).
