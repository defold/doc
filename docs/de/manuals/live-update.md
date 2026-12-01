---
title: Einstellungen für Live Update (veraltet)
brief: Verwende für neue Pakete Archivmanifeste. Dieses Handbuch beschreibt die bisherigen Live-Update-Einstellungen und das gemeinsame Verhalten zur Laufzeit.
---

# Live Update

::: important
**Veraltet.** Das nachstehend beschriebene Packen von Inhalten mit `liveupdate.settings` ist veraltet. Verwende für neue Projekte [Archivmanifeste](/manuals/archive-manifest/). Die Live-Update-API wird weiterhin unterstützt und bindet zur Laufzeit Inhalte aus beiden Verfahren ein.
:::

Wenn du ein Bundle für ein Spiel erstellst, packt Defold alle Spielressourcen in das entstehende plattformspezifische Paket. In den meisten Fällen ist dies erwünscht, da die laufende Engine sofort auf alle Ressourcen zugreifen und sie schnell vom Datenträger laden kann. Es gibt jedoch Fälle, in denen du das Laden von Ressourcen auf einen späteren Zeitpunkt verschieben möchtest. Zum Beispiel:

- Dein Spiel besteht aus einer Reihe von Episoden, und du möchtest nur die erste mitliefern, damit die Spieler sie ausprobieren können, bevor sie entscheiden, ob sie mit dem Rest des Spiels fortfahren möchten.
- Dein Spiel ist für HTML5 vorgesehen. Im Browser bedeutet das Laden einer Anwendung vom Datenträger, dass das gesamte Anwendungspaket vor dem Start heruntergeladen werden muss. Auf einer solchen Plattform möchtest du möglicherweise ein minimales Startpaket bereitstellen und die Anwendung schnell starten, bevor du die restlichen Spielressourcen herunterlädst.
- Dein Spiel enthält sehr große Ressourcen (Bilder, Videos usw.), deren Download du aufschieben möchtest, bis sie im Spiel angezeigt werden sollen. So bleibt die Installationsgröße gering.

Live Update erweitert das Konzept des Sammlungs-Proxys (collection proxy) um einen Mechanismus, mit dem die Laufzeitumgebung Ressourcen abrufen und im Anwendungs-Bundle speichern kann, die beim Build absichtlich aus dem Bundle ausgelassen wurden.

## Archivmanifeste {#archive-manifests}

Das [Handbuch für Archivmanifeste](/manuals/archive-manifest/) erklärt Pakete, Dateiauswahl, Add- und Remove-Regeln, Komprimierung und die getrennte Paketausgabe. Am Ende zeigt eine bebilderte Anleitung, wie du ein Episodenpaket erstellst. Beide Verfahren verwenden dieselbe [Laufzeit-API zum Herunterladen und Einbinden](/manuals/live-update-scripting/).

## Bisherige Einstellungen für Live Update {#legacy-live-update-settings}

Projekte können weiterhin die bisherige `liveupdate.settings`-Datei und die Eigenschaft **Exclude** von Sammlungs-Proxys verwenden. Dieses Verfahren ist veraltet. Wähle die Einstellungsdatei unter **Live Update → Settings** in *game.project* aus. Entferne diese Auswahl, bevor du ein Archivmanifest zuweist.

1. Aktiviere **Exclude** für die Sammlungs-Proxys, deren Inhalte du separat veröffentlichen möchtest. Ressourcen, die auch Base benötigt, verbleiben in der Anwendung.
2. Öffne <kbd>Project ▸ Live Update Settings...</kbd> und wähle **Zip** (Standard) oder **Folder** aus. Lege in der Einstellungsdatei den Exportpfad fest.
3. Aktiviere im Bundle-Dialog **Publish Live Update content**. Damit exportierst du ein externes Paket, das du in Bob auch mit `--package liveupdate` auswählen kannst. Das mit diesem Verfahren veröffentlichte `liveupdate.game.dmanifest` behält die für die Auslieferung benötigte Ressourcenliste. Das Manifest der Anwendung lässt Einträge weg, die ausschließlich zum externen Paket gehören.

Erstelle und starte das Anwendungs-Bundle, um die Paketauslieferung zu testen. <kbd>Project ▸ Build</kbd> führt die Spielinhalte aus der Build-Ausgabe des Editors aus.

## Live Update auf Android {#live-update-on-android}

Du kannst Play Asset Delivery verwenden, um Live-Update-Inhalte herunterzuladen und einzubinden. Mehr dazu erfährst du [im offiziellen Handbuch](https://defold.com/extension-pad/).

## Inhaltsprüfung {#content-verification}

Eine der wichtigsten Funktionen des Live-Update-Systems ist, dass du nun viele Inhaltsarchive verwenden kannst, möglicherweise aus vielen verschiedenen Defold-Versionen.

Standardmäßig führt `liveupdate.add_mount()` beim Hinzufügen einer Einbindung (mount) eine Prüfung der Engine-Version durch.
Das bedeutet, dass sowohl das Basisarchiv des Spiels als auch die Live-Update-Archive zur selben Zeit mit derselben Engine-Version über die Bundle-Option erstellt werden müssen. Dadurch werden alle zuvor vom Client heruntergeladenen Archive ungültig, sodass die Inhalte erneut heruntergeladen werden müssen.

Dieses Verhalten lässt sich über ein Options-Flag deaktivieren.
Wenn es deaktiviert ist, liegt die Verantwortung für die Inhaltsprüfung vollständig bei dir als Entwickler. Du musst sicherstellen, dass jedes Live-Update-Archiv mit der laufenden Engine funktioniert.

Wir empfehlen, Metadaten für jede Einbindung zu speichern, damit die Anwendung entscheiden kann, ob das Paket eingebunden bleiben soll. Führe die Prüfung nach dem Hinzufügen der Einbindung durch, auch wenn die Anwendung beim Start ihre benötigten Einbindungen erneut hinzufügt.
Eine Möglichkeit dazu ist, nach der Bundle-Erstellung des Spiels eine zusätzliche Datei in das Zip-Archiv einzufügen. Füge beispielsweise eine `metadata.json` mit allen Informationen ein, die das Spiel benötigt, und rufe sie nach dem Einbinden mit `sys.load_resource("/metadata.json")` ab. _Verwende für die benutzerdefinierten Daten jeder Einbindung einen eindeutigen Ressourcenpfad, sonst gibt die Ressourcensuche die Datei aus der Einbindung mit der höchsten Priorität zurück._

Wenn du das nicht tust, kann es passieren, dass die Inhalte überhaupt nicht mit der Engine kompatibel sind und diese sich deshalb beenden muss.

## Einbindungen {#mounts}

Das Live-Update-System kann mehrere Inhaltsarchive gleichzeitig verwenden.
Jedes Archiv wird mit einem Namen und einer Priorität in das Ressourcensystem der Engine „eingebunden“.

Wenn zwei Archive dieselbe Datei `sprite.texturec` enthalten, lädt die Engine die Datei aus der Einbindung mit der höchsten Priorität.

Die Engine hält keine Referenz auf eine Ressource in einer Einbindung. Sobald eine Ressource in den Arbeitsspeicher geladen wurde, kann die Einbindung des Archivs aufgehoben werden. Die Ressource bleibt im Arbeitsspeicher, bis sie entladen wird.

Einbindungen sind nur für die aktuelle Engine-Sitzung aktiv. Nach einem Neustart muss die Anwendung für jedes benötigte Paket erneut `liveupdate.add_mount()` aufrufen. Speichere den Speicherort des Pakets, den Namen der Einbindung und ihre Priorität in persistenten Daten, die von der Anwendung verwaltet werden, wenn diese Angaben zwischen Sitzungen erhalten bleiben müssen.

::: sidenote
Ein Zip-Archiv oder ein Ordner wird beim Einbinden weder kopiert noch verschoben. Die eingebundenen Inhalte müssen so lange am angegebenen Speicherort bleiben, wie die Einbindung verwendet wird.
:::

## Skripting mit Live Update {#scripting-with-live-update}

Um Live-Update-Inhalte tatsächlich zu verwenden, musst du die Daten herunterladen und in dein Spiel einbinden.
Mehr zum [Skripting mit Live Update erfährst du hier](/manuals/live-update-scripting).

## Hinweise für die Entwicklung {#development-caveats}

Debugging
: Wenn du eine als Bundle erstellte Version deines Spiels ausführst, hast du keinen direkten Zugriff auf eine Konsole. Das erschwert die Fehlersuche. Du kannst die Anwendung jedoch über die Befehlszeile oder durch einen direkten Doppelklick auf die ausführbare Datei im Bundle starten:

  ![Eine Anwendung aus einem Bundle ausführen](images/live-update/run-bundle.png)

  Das Spiel startet nun mit einem Shell-Fenster, das die Ausgabe aller `print()`-Anweisungen anzeigt:

  ![Konsolenausgabe](images/live-update/run-bundle-console.png)

Erneuten Download von Ressourcen erzwingen
: Als Entwickler kannst du die Inhalte in eine beliebige Datei oder einen beliebigen Ordner herunterladen. Häufig befinden sie sich jedoch unter dem Anwendungspfad. Der Speicherort des Ordners für Anwendungsdaten hängt vom Betriebssystem ab. Du kannst ihn mit `print(sys.get_save_file("", ""))` ermitteln. Um einen Download zu erzwingen, entferne das heruntergeladene Paket und den zugehörigen Eintrag aus allen von der Anwendung verwalteten Zustandsdaten. Es gibt keine von der Engine verwaltete Liste von Einbindungen, die gelöscht werden müsste; Einbindungen bleiben über Neustarts hinweg nicht erhalten.

  ![Lokaler Speicher](images/live-update/local-storage.png)
