---
title: Archivmanifeste
brief: Teile Spielinhalte mit geordneten Regeln und Komprimierungsvorgaben in Pakete auf und gib sie separat aus.
---

# Archivmanifeste {#archive-manifests}

Ein Archivmanifest (`.archivemanifest`) beschreibt, wie die Ressourcen deines Spiels auf Archive verteilt werden. Es enthält **Pakete**, die Ressourcen für die Auslieferung bündeln, und **Regeln**, die festlegen, welche Dateien und Abhängigkeiten zu jedem Paket gehören.

Mit einem Archivmanifest lieferst du die Inhalte, die dein Spiel beim Start benötigt, zusammen mit der Anwendung aus. Zusätzliche Episoden oder saisonale Ereignisse können die Spieler bei Bedarf herunterladen. Dadurch kann der erste Download kleiner ausfallen und dein Spiel kann später selbst auswählen, welche optionalen Inhalte es herunterlädt.

## Pakete {#packages}

Ein Paket ist eine benannte Gruppe von Laufzeitressourcen. Seine Komprimierungseinstellungen bestimmen, wie diese Ressourcen gespeichert werden. Defold ermittelt den Inhalt des besonderen Pakets **Base** automatisch und nimmt es in das Anwendungs-Bundle auf. Für weitere Pakete kannst du den Inhalt mit Regeln auswählen und die Pakete separat ausgeben:

| Paket | Zweck |
| --- | --- |
| **Base** | Defold nimmt dieses Paket in das Anwendungs-Bundle auf. Sein Inhalt steht dadurch beim Spielstart bereit. Hierher gehören die Hauptsammlung, der Ladebildschirm, die Menüs, der Code zum Herunterladen weiterer Pakete und andere Inhalte, die das Spiel beim Start benötigt. |
| **Weitere Pakete** | Speichern Inhalte getrennt von der Anwendung. Sie eignen sich für Episodenpakete, gemeinsam genutzte Assets heruntergeladener Episoden oder saisonale Ereignisse. ZIP-Pakete lassen sich zur Laufzeit herunterladen und einbinden. |

Wenn du beim Erstellen des Bundles separate Pakete aktivierst, werden die dafür ausgewählten Ressourcen aus Base entfernt. Andere Inhalte, die von den Ausgangspunkten des Projekt-Builds aus erreichbar sind, bleiben in Base. Beim Start benötigte Ressourcen bleiben immer in **Base**, auch wenn eine Regel sie zusätzlich in ein anderes Paket aufnimmt.

Verwende [Sammlungs-Proxys](/manuals/collection-proxy/), um Sammlungen erst zu laden, wenn ihre Pakete bereitstehen. Eine Ressource, auf die Startinhalte direkt verweisen, muss unter Umständen in Base bleiben. Wenn du ein Archivmanifest auswählst, bestimmen dessen Regeln, welche Ressourcen zu welchem Paket gehören. Die Option **Exclude** eines Sammlungs-Proxys hat darauf keinen Einfluss.

Sobald dein Spiel ein Paket heruntergeladen und eingebunden hat, kann Defold auf dessen Ressourcen zugreifen. Dein Spiel muss die Sammlung mit diesen Ressourcen anschließend über einen Proxy laden.

## Regeln und Dateiauswahl {#rules-and-file-selection}

Jedes externe Paket hat eine geordnete Liste von Regeln. Für jede Regel wählst du unter **Operation** entweder **Add** oder **Remove** und unter **Target** entweder **Path** oder **Package**.

- **Path** wählt Projektdateien über einen regulären Java-Ausdruck aus, der auf den gesamten Quellpfad einschließlich des führenden `/` passen muss. Um den Inhalt eines Ordners auszuwählen, gib einen Ausdruck an, der auf die Pfade unterhalb dieses Ordners passt.
- **Package** wählt den endgültigen Inhalt eines anderen benannten Pakets aus. So kannst du eine Auswahl wiederverwenden oder gemeinsam genutzte Inhalte aus einem anderen Paket herausnehmen.

Zum Beispiel:

| Pfadausdruck | Auswahl |
| --- | --- |
| `/episodes/00/episode[.]collection` | Eine einzelne Sammlungsquelldatei. |
| `/episodes/00/.*` | Alle Dateien unter `/episodes/00/` einschließlich der Unterordner. |
| `/episodes/0[0-9]/.*` | Alle Dateien in den Episodenordnern 00 bis 09. |
| `/events/halloween/.*` | Alle Dateien im Ordner für das Halloween-Ereignis. |

Diese Ausdrücke verwenden die Syntax regulärer Ausdrücke. `.*` steht für eine beliebige Zeichenfolge, `[.]` für einen Punkt. Jeder Pfadausdruck wählt Quelldateien aus. Welche Ressourcen Defold in das Paket aufnimmt, hängt davon ab, wie es diese Dateien beim Build verarbeitet.

### Quelldateien und ihre Ausgaben {#source-files-and-their-outputs}

Die Build-Pipeline verarbeitet Defold-Quelldateien wie `.collection`, `.go`, `.script` und `.atlas`. Beim Build analysiert Bob die ausgewählten Quelldateien, folgt ihren Ressourcenverweisen und kompiliert sie. Die Paketauswahl erfasst **sämtliche für die Laufzeit erzeugten Ausgaben** jeder Quelldatei einschließlich generierter Dateien sowie die kompilierten Ausgaben ihrer Laufzeitabhängigkeiten.

Wählst du etwa eine Sammlung aus, nimmt Defold die kompilierte Sammlung, referenzierte Spielobjekte, Komponenten, Skripte und weitere benötigte Ressourcen auf. Wählst du einen Atlas aus, nimmt Defold dessen kompilierte Atlasdaten und generierte Texturen auf. Eine einzige Quelldatei kann also mehrere Ausgabedateien zum Paket beitragen.

Abhängigkeiten können außerhalb des von der Regel erfassten Ordners liegen. Wählst du beispielsweise `/episodes/00/episode[.]collection` aus, kann Defold auch Ressourcen aus `/common/` aufnehmen, wenn die Sammlung darauf verweist. Du brauchst nicht jede Abhängigkeit in einer weiteren Regel aufzuführen.

### Dateien ohne Compiler {#files-without-a-compiler}

Dateien ohne registrierten Ressourcencompiler, etwa gewöhnliche `.txt`- oder `.json`-Dateien, werden **unverändert** aufgenommen. Ihr Inhalt und ihre Ressourcenpfade bleiben erhalten. Bob durchsucht sie nicht nach Verweisen auf weitere Ressourcen.

Hat dein Spiel beispielsweise ein Paket mit `/episodes/00/description.txt` eingebunden, kann es die Datei unter diesem Pfad mit `sys.load_resource()` lesen. Es genügt, die Datei mit einer Regel auszuwählen. Du brauchst sie nicht zusätzlich in `project.custom_resources` aufzuführen. Defold wendet die Komprimierungseinstellungen des Pakets auch auf diese Datei an.

## Pakete mit Add und Remove zusammenstellen {#compose-packages-with-add-and-remove}

Defold verarbeitet die Regeln eines Pakets von oben nach unten:

1. **Add** nimmt die ausgewählten Ausgaben und Abhängigkeiten oder den Inhalt des referenzierten Pakets auf.
2. **Remove** entfernt diese Auswahl aus dem aktuellen Inhalt des Pakets.
3. Mit einer späteren **Add**-Regel kannst du Ressourcen wieder aufnehmen, die eine frühere Regel entfernt hat.

Eine **Remove**-Regel wirkt nur auf das aktuelle Paket. Sie entfernt weder Ressourcen aus dem referenzierten Paket noch löscht sie Projektdateien. Wenn du auf ein anderes Paket verweist, verwendet Defold dessen endgültigen Inhalt unabhängig von seiner Position in der *Outline*.

### Episoden und saisonale Ereignisse {#episodes-and-seasonal-events}

Angenommen, dein Spiel enthält viele Episoden und zwei saisonale Ereignisse. Belasse das Startmenü und den Code zum Herunterladen in Base, lege die von heruntergeladenen Episoden und Ereignissen gemeinsam genutzten Inhalte unter `/common/` ab und verwende für jede Episode und jedes Ereignis einen eigenen Ordner.

Die Pakete kannst du so zusammenstellen:

| Paket | Regeln in Ausführungsreihenfolge |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, dann **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, dann **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, dann **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, dann **Remove Package** `common` |

Bei jedem Episoden- oder Ereignispaket fügt Defold zuerst die ausgewählten Ressourcen mit ihren Abhängigkeiten hinzu, einschließlich gemeinsam genutzter Ressourcen. Anschließend entfernt es den Inhalt von `common` aus diesem Paket. Die gemeinsam genutzten Inhalte stehen weiterhin im separat herunterladbaren Paket `common` zur Verfügung.

Damit beispielsweise Episode 07 spielbar ist, lädt dein Spiel `common` und `episodes_00_09` herunter und bindet beide Pakete ein. Zu Halloween lädt es bei Bedarf zusätzlich `halloween` herunter und bindet es ein. Die übrigen Episodenpakete müssen die Spieler dafür nicht herunterladen.

Eine Ressource kann zu mehreren Paketen gehören. Defold ordnet gemeinsam genutzte Ressourcen nicht automatisch einem einzigen Paket zu. Verwende Remove-Regeln, um doppelte Inhalte in mehreren Paketen zu vermeiden.

Du kannst Pakete auch zu einer größeren Einheit für die Auslieferung zusammenfassen. Füge beispielsweise einem Paket namens `holiday_bundle` drei Add-Package-Regeln hinzu und wähle `common`, `episodes_00_09` und `halloween` aus. Defold führt deren Inhalte in `holiday_bundle` zusammen und nimmt jede Ressource einmal auf. So kannst du neben den kleineren Paketen auch einen gemeinsamen Download anbieten.

Dein Spiel entscheidet, welche Pakete es herunterlädt und einbindet. Wenn du gemeinsam genutzte Inhalte aus einem Episodenpaket entfernst, muss dein Spiel auch das gemeinsame Paket einbinden, bevor es die Episode lädt. Defold lädt Pakete nicht anhand externer Abhängigkeitsmetadaten automatisch herunter und bindet sie auch nicht automatisch ein.
Warte vor dem Laden von Inhalten, bis die Callbacks die erfolgreiche Einbindung bestätigt haben.
Binde die benötigten Pakete nach einem Neustart der Anwendung erneut ein.

Den Ablauf zur Laufzeit beschreibt das Handbuch [Skripte für Live Update](/manuals/live-update-scripting/).

### Regeln prüfen und Vorschau verwenden {#rule-validation-and-preview}

Mit **No matches** legst du für Path-Regeln fest, was passiert, wenn ein gültiger Ausdruck auf keine Datei passt. Zur Auswahl stehen **Warn** (Standard), **Error** und **Ignore**. Fehlende Paketverweise, zyklische Verweise und ungültige Ausdrücke meldet Defold als Fehler.

In der Ansicht **Packages** des Manifests kannst du Base und die weiteren Pakete prüfen. Wähle eine Ressource aus, um ihre Quelldatei und die beteiligten Regeln zu sehen. Mit **Search resources in all packages** findest du alle Pakete, die sie enthalten. Der Editor erzeugt die Vorschau aus seinem Abhängigkeitsgraphen. Welche kompilierten Dateien tatsächlich für deine Zielplattform enthalten sind, zeigt der Bundle-Bericht.

## Container- und Dateikomprimierung {#container-and-file-compression}

Unter **Compression Types** enthält ein Archivmanifest zwei unabhängige Gruppen benannter Vorgaben. Jedes externe Paket wählt je eine Vorgabe für **Container Compression** und **File Compression**. Mehrere Pakete können dieselben Vorgaben verwenden.

### Containerkomprimierung {#container-compression}

Der Container bestimmt das Ausgabeformat des externen Pakets:

- **ZIP** schreibt eine einzelne Datei `<package-name>.zip`. Verwende dieses Format für Pakete, die du auf einem Server bereitstellen, herunterladen und mit einer `zip:`-URI einbinden möchtest. Die ZIP-Komprimierung gilt für die im Container gespeicherten Einträge.
- **Folder** schreibt ein Verzeichnis namens `<package-name>/`. Verwende dieses Format, wenn deine Bereitstellungswerkzeuge einzelne Paketdateien verarbeiten oder ein anderes Auslieferungsformat erzeugen müssen. Folder fügt keine Containerkomprimierung hinzu.
- Ein **eigener Java-Provider** kann ein anderes Containerformat und eigene Einstellungen verwenden.

Du kannst die ZIP-Komprimierungsstufe von `-1` bis `9` einstellen. Der Standardwert ist `1`. Mit `-1` verwendest du den Java-Standardwert, mit `0` deaktivierst du die ZIP-Komprimierung. Höhere Stufen erlauben einen höheren Komprimierungsaufwand beim Packen. Vergleiche deshalb die resultierende Größe und die Build-Zeit mit deinen eigenen Inhalten.

### Dateikomprimierung {#file-compression}

Defold komprimiert die Nutzdaten jeder Ressource unabhängig vom Container:

- **LZ4** speichert die Nutzdaten komprimiert. Die Engine dekomprimiert sie beim Laden. Wähle diese Option, wenn die Ressourcendaten in den Archiven weniger Platz beanspruchen sollen. Die Stufen reichen von `1` bis `12`, der Standardwert ist `9`.
- **None** speichert die Nutzdaten ohne LZ4-Komprimierung. Wähle diese Option, wenn deine Werkzeuge unkomprimierte Daten benötigen oder Messungen zeigen, dass deine Inhalte nicht von der Dateikomprimierung profitieren.

Einige Ressourcen bleiben unkomprimiert, wenn ihr Compiler das verlangt oder LZ4 ihre Größe nicht ausreichend verringert.

Du kannst die beiden Ebenen kombinieren. So kann ein ZIP-Container mit Stufe `0` LZ4-komprimierte Ressourcen enthalten. Du kannst auch die ZIP-Komprimierung verwenden und File Compression auf `None` setzen. Um beide Komprimierungsebenen zu deaktivieren, wähle Folder und None.

Standardmäßig verwendet Defold ZIP mit LZ4. Bei bereits komprimierten Ressourcendaten spart die zusätzliche ZIP-Komprimierung möglicherweise kaum noch Platz. Vergleiche die endgültigen Paketgrößen anhand eines Bundle-Berichts. Miss auch den Aufwand für das Packen und Laden auf deiner Zielplattform.

Base verwendet das normale Archivformat der Anwendung und wählt deshalb nur eine Vorgabe für **File Compression**. Bei ausgewähltem Archivmanifest ersetzen dessen Vorgaben für die Dateikomprimierung die Einstellung `project.compress_archive`.

## Builds und Bundles mit Bob erstellen {#build-and-bundle-with-bob}

Nachdem du im Manifest benannte Pakete definiert hast, legst du mit den Ausgabeoptionen von Bob fest, ob er sie getrennt von der Anwendung schreiben soll:

| Auswahl | Bundle-Ausgabe |
| --- | --- |
| Keine Paketoptionen | Eine eigenständig lauffähige Anwendung. Base enthält den Inhalt der benannten Pakete. Es werden keine externen Pakete geschrieben. |
| `--all-packages` | Die Anwendung mit dem Base-Paket des Manifests und jedes benannte Paket als separate Ausgabe. Diese Option erwartet keinen Wert. |
| `--package base` | Nur die Anwendung mit dem Base-Paket des Manifests. Die Inhalte externer Pakete müssen zur Laufzeit separat bereitgestellt werden. |
| `--package common --package episodes_00_09` | Nur die beiden ausgewählten Pakete. Es wird kein Anwendungs-Bundle erstellt. |

Verwende `--all-packages`, um die Anwendung zusammen mit sämtlichen herunterladbaren Inhalten zu erstellen:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Ersetze `arm64-macos` durch deine [Zielplattform](/manuals/bob/). Im plattformspezifischen Bundle-Dialog des Editors aktivierst du diese Trennung von Base und externen Paketen über **Publish Live Update content**.

Gib `--package <name>` mehrfach an, um nur bestimmte Pakete zu erzeugen:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Ausgaben für Paketabhängigkeiten werden nicht automatisch ausgewählt. Gib jedes Paket an, das du exportieren möchtest, etwa `common`, wenn ein Episodenpaket davon abhängt. Füge `--package base` hinzu, wenn du auch das Anwendungs-Bundle benötigst. Wählst du ein zusammengefasstes Paket wie `holiday_bundle` aus, werden seine gesamten Inhalte geschrieben. Die kleineren Pakete, auf die seine Regeln verweisen, werden nicht separat geschrieben.

### Ausgabepfade {#output-locations}

**Output Directory** im Manifest legt fest, wohin Defold externe Pakete schreibt. Der Standardwert `build/packages` ist relativ zum Projektstammverzeichnis. ZIP-Pakete erzeugen Dateien wie `build/packages/episodes_00_09.zip`. Folder-Pakete erzeugen Verzeichnisse wie `build/packages/episodes_00_09/`.

Mit `--bundle-output` legst du das Ziel für das Anwendungs-Bundle unabhängig davon fest. Externe Pakete landen nicht automatisch in diesem Anwendungsverzeichnis. Lege das Ausgabeverzeichnis für Pakete außerhalb des Anwendungsverzeichnisses ab, da dieses bei der Bundle-Erstellung neu angelegt wird.

### Befehle getrennt ausführen und Ausgabe prüfen {#building-separately-and-inspecting-output}

Die Optionen zur Paketauswahl stehen sowohl bei `build` als auch bei `bundle` zur Verfügung. Beim Aufruf von `build` kompiliert Bob die Ressourcen und speichert ihren Graphen in `game.graph.json`. Beim Aufruf von `bundle` liest Bob diesen Graphen und die kompilierten Ressourcen und erzeugt die Archive anhand des aktuellen Manifests. Der Build allein erzeugt keine Archive.

Verwende bei getrennten Aufrufen dieselbe Plattform, dieselben Architekturen, dieselbe Variante und dieselben Compilereinstellungen. Bei `bundle` kompiliert Bob keine geänderten oder fehlenden Quelldateien. Führe `build` erneut aus, wenn du Quelldateien änderst oder Ressourcen auswählst, die im gespeicherten Graphen fehlten.

Jede Bundle-Erstellung erzeugt die ausgewählten Pakete neu und erhält die Ausgaben anderer Pakete. Kombiniere `--all-packages` nicht mit `--package`. Auch `--package` lässt sich weder mit `--build-input` noch mit `--build-input-file` kombinieren.

Um zu prüfen, welche Ressourcen in den einzelnen Paketen gelandet sind, füge dem Bundle-Befehl `--bundle-report-html bundle-report.html` hinzu. Der Bericht zeigt auch die Größen der kompilierten Ressourcen und der fertigen Archive. Damit kannst du gemeinsam genutzte Ressourcen prüfen und Komprimierungsvorgaben vergleichen. Informationen zur Kompilierung erhältst du mit `--build-report-html` und `--build-report-json`.

::: sidenote
Archivmanifeste ersetzen das veraltete Verfahren zum Packen von Inhalten mit `liveupdate.settings`. Defold unterstützt weiterhin die bisherigen Ausgabeformate ZIP und Folder. Die integrierte Veröffentlichung auf Amazon S3 wurde entfernt. Lade die erzeugten Pakete deshalb mit deinen eigenen Bereitstellungswerkzeugen hoch.
:::

## Ein Episodenpaket erstellen {#create-an-episode-pack}

In diesem Beispiel erstellen wir für die Episoden 00 bis 19 ein einziges Archiv zum Herunterladen. Lege die Dateien jeder Episode in einem eigenen Ordner von `/episodes/00/` bis `/episodes/19/` ab. Verwende Sammlungs-Proxys, damit dein Spiel die jeweilige Sammlung laden kann, sobald ihr Paket verfügbar ist. Wenn du die Episoden auf kleinere Pakete aufteilen oder saisonale Inhalte ergänzen möchtest, verwende die oben beschriebenen Regeln.

1. Wähle unter <kbd>File ▸ New...</kbd> den Eintrag **Archive Manifest**, gib `content` als Namen ein und erstelle das Manifest.

    ![Erstellen von content.archivemanifest](images/archive-manifest/episodes-create.png)

2. Weise in *game.project* unter **Archive → Manifest** die Datei `/content.archivemanifest` zu. Entferne eine gegebenenfalls vorhandene Auswahl unter **Live update → Settings**, da die beiden Einstellungen nicht kombiniert werden können. Behalte im Manifest den Standardwert `build/packages` für **Output Directory** bei.

3. Wähle in der Outline `package1` aus und benenne es in `episodes_00_19` um. Belasse **Container Compression** auf **Zip** und **File Compression** auf `LZ4 hc9`.

4. Klicke mit der rechten Maustaste auf das Paket und wähle **Add Rule**. Gib der Regel den Namen `episodes_00_19`. Belasse **Operation** auf **Add** und **Target** auf **Path** und setze **Path** auf `/episodes/[01][0-9]/.*`.

    ![Add-Path-Regel zur Auswahl der Episodenordner 00 bis 19](images/archive-manifest/episodes-rule.png)

5. Wähle das Paket aus, um seine kompilierten Ressourcen und Abhängigkeiten in der Ansicht **Packages** zu prüfen. Mit **Search resources in all packages** kannst du prüfen, welche Pakete eine Ressource enthalten. Beim Start benötigte Ressourcen bleiben auch in Base.

6. Wähle <kbd>Project ▸ Bundle ▸ ...</kbd> für deine Plattform. Aktiviere **Publish Live Update content**, lasse **Contentless bundle** deaktiviert, klicke auf **Create Bundle...** und wähle einen Ausgabeordner für die Anwendung.

    ![Bundle-Erstellung mit aktiviertem Publish Live Update content](images/archive-manifest/episodes-bundle.png)

Defold erstellt die Anwendung mit Base und schreibt separat die Datei `build/packages/episodes_00_19.zip`. Lade die ZIP-Datei auf deinen Server hoch. Dein Spiel kann sie dann herunterladen und einbinden, bevor es eine Episode aus dem Paket lädt.

Teste diesen Ablauf mit dem Anwendungs-Bundle. Wenn du das Spiel im Editor baust und startest, schließt Defold die in Pakete ausgelagerten Inhalte nicht aus.
