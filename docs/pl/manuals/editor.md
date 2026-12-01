---
title: Przegląd edytora
brief: Ta instrukcja przedstawia, jak wygląda i działa edytor Defold oraz jak się po nim poruszać.
---

# Przegląd edytora

Edytor pozwala sprawnie przeglądać i modyfikować wszystkie pliki oraz foldery w projekcie gry. Po otwarciu pliku edytor wybiera odpowiedni widok dla jego typu i pokazuje powiązane informacje w osobnych panelach.

## Uruchamianie Edytora

Po uruchomieniu edytora Defold zobaczysz ekran wyboru i tworzenia projektu. Kliknij to, co chcesz zrobić:

MY PROJECTS
: Tutaj znajdziesz ostatnio otwierane projekty, dzięki czemu możesz szybko do nich wrócić. To domyślny widok ekranu startowego.

  Jeśli wcześniej nie otwierałeś żadnych projektów albo usunąłeś je z listy, zobaczysz dwa przyciski. `Open From Disk…` pozwala znaleźć i otworzyć projekt przez systemową przeglądarkę plików, a `Create New Project` przełącza do zakładki `TEMPLATES`.

  ![my projects](images/editor/start_no_projects.png)

  Jeśli wcześniej otwierałeś już projekty, zobaczysz ich listę, jak na ilustracji poniżej:

  ![my projects](images/editor/start_my_projects.png)

TEMPLATES
: Zawiera puste lub prawie puste projekty startowe, przygotowane do szybkiego rozpoczęcia nowego projektu Defold dla wybranych platform albo z użyciem określonych rozszerzeń.

TUTORIALS
: Zawiera projekty z samouczkami, które można uruchamiać, analizować i modyfikować, jeśli chcesz uczyć się krok po kroku.

SAMPLES
: Zawiera projekty przygotowane do prezentowania określonych zastosowań.

  ![New project](images/editor/start_templates.png)

Gdy utworzysz nowy projekt, zostanie on zapisany na lokalnym dysku, a wszystkie kolejne zmiany również będą zapisywane lokalnie.

Więcej o dostępnych opcjach przeczytasz w [instrukcji o konfiguracji projektu](https://www.defold.com/manuals/project-setup/).

## Język edytora

W lewym dolnym rogu ekranu startowego znajduje się wybór języka. Możesz wybrać jedną z aktualnie dostępnych lokalizacji językowych. Ta sama opcja jest dostępna także w edytorze w `File ▸ Preferences ▸ General ▸ Editor Language`.

![Languages](images/editor/languages.png)

## Panele edytora {#the-editor-views}

Edytor Defold jest podzielony na zestaw paneli, czyli widoków pokazujących określone informacje.

![Editor 2](images/editor/editor_overview.png)

### 1. Panel Assets

Pokazuje wszystkie pliki i foldery należące do projektu w strukturze drzewa odpowiadającej układowi na dysku. Możesz klikać i przewijać, aby poruszać się po liście. W tym widoku wykonuje się wszystkie operacje związane z plikami:

   - <kbd>Left Mouse Click</kbd>, aby wybrać plik lub folder. Przytrzymując <kbd>⇧ Shift</kbd>, rozszerzysz zaznaczenie, a przytrzymując <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd>, zaznaczysz lub odznaczysz kliknięty element.
   - <kbd>Double Mouse Click</kbd> na pliku, aby otworzyć go w edytorze właściwym dla tego typu pliku.
   - <kbd>Drag and Drop</kbd>, aby dodać pliki z innych miejsc na dysku do projektu albo przenosić pliki i foldery w obrębie projektu.
   - <kbd>Right Mouse Click</kbd>, aby otworzyć _Context Menu_, z którego możesz tworzyć nowe pliki i foldery, zmieniać nazwy, usuwać elementy, śledzić zależności plików i wykonywać inne operacje.

Pliki i foldery usunięte w panelu *Assets* są przenoszone do systemowego kosza, jeśli platforma to obsługuje. Jeśli przeniesienie elementu do kosza nie jest obsługiwane lub się nie powiedzie, edytor trwale go usuwa.

### 2. Panel edytora {#the-scene-editor}

Dwukrotne kliknięcie kolekcji, obiektu gry albo pliku komponentu wizualnego otwiera *Scene Editor* - edytor wizualny do budowania i edytowania scen. Pliki skryptów i inne niewizualne zasoby otwierają się w osobnych, przeznaczonych do tego edytorach.

![Scene Editor](images/editor/2d_scene.png)

Kilka podstawowych funkcji edytora scen:

- [nawigacja sceny 2D i 3D](/manuals/scene-editing/#2d-and-3d-scene-orientation) z trybami kamery ortograficznej i perspektywicznej,
- [narzędzia transformacji](/manuals/scene-editing/#manipulating-objects) do przesuwania, obracania i skalowania obiektów,
- [Free Camera Mode](/manuals/scene-editing/#free-camera-mode) do nawigacji 3D z perspektywy pierwszej osoby,
- [ustawienia siatki](/manuals/scene-editing/#grid-settings) z konfigurowalnym rozmiarem, płaszczyzną i wyglądem,
- [filtry widoczności](/manuals/scene-editing/#visibility-filters) do przełączania typów komponentów i prowadnic.

Więcej informacji znajdziesz w [podręczniku edytora scen](/manuals/scene-editing/).

### 3. Panel Outline

Ten widok pokazuje zawartość aktualnie edytowanego pliku w strukturze hierarchicznego drzewa. Outline odzwierciedla widok edytora i pozwala wykonywać operacje na elementach:

   - <kbd>Left Mouse Click</kbd>, aby zaznaczyć element. Przytrzymując <kbd>⇧ Shift</kbd>, rozszerzysz zaznaczenie, a przytrzymując <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd>, zaznaczysz lub odznaczysz kliknięty element.
   - <kbd>Drag and Drop</kbd>, aby przenosić elementy. Upuszczenie obiektu gry na inny obiekt gry w kolekcji tworzy relację rodzic-dziecko.
   - <kbd>Right Mouse Click</kbd>, aby otworzyć _Context Menu_, z którego możesz dodawać elementy, usuwać zaznaczone obiekty i wykonywać inne operacje.

Widoczność obiektów gry i komponentów wizualnych można przełączać, klikając małą ikonę oka `👁` po prawej stronie elementu na liście.

![Outline](images/editor/outline.png)

### 4. Panel Properties

Ten widok pokazuje właściwości powiązane z aktualnie zaznaczonym elementem, na przykład Id, URL, Position, Rotation, Scale, właściwości specyficzne dla komponentu oraz własne właściwości skryptów.

Możesz też <kbd>Drag</kbd> ikonę strzałki `↕` i poruszać myszą, aby zmieniać wartość danej właściwości liczbowej.

![Properties](images/editor/properties.png)

### 5. Panel Tools

Ten widok zawiera kilka kart:

*Console*
: pokazuje błędy, ostrzeżenia, informacje wypisywane przez silnik oraz komunikaty, które sam wypisujesz, gdy gra jest uruchomiona.

*Build Errors*
: pokazuje błędy z procesu budowania.

*Search Results*
: pokazuje wyniki wyszukiwania w całym projekcie po użyciu <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd>, jeśli klikniesz `Keep Results`.

*Curve Editor*
: jest używany podczas edytowania krzywych w [Particle Editor](/manuals/particlefx/).

Panel Tools służy również do pracy ze zintegrowanym debuggerem. Więcej informacji znajdziesz w [instrukcji debugowania](/manuals/debugging/).

### 6. Panel Changed Files

Jeśli projekt używa Git, ten widok pokazuje pliki zmienione, dodane, przemianowane lub usunięte lokalnie w porównaniu z bieżącym commitem (`HEAD`). Do synchronizacji ze zdalnym repozytorium używaj zewnętrznego klienta Git albo wiersza poleceń. Więcej informacji znajdziesz w [instrukcji kontroli wersji](/manuals/version-control/). W tym widoku można wykonywać część operacji na plikach:

   - <kbd>Left Mouse Click</kbd>, aby wybrać plik. Przytrzymując <kbd>⇧ Shift</kbd>, rozszerzysz zaznaczenie, a przytrzymując <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd>, zaznaczysz lub odznaczysz kliknięty element. Jeśli zaznaczony jest jeden zmieniony plik, możesz kliknąć `Diff`, aby zobaczyć różnice. Kliknięcie `Revert` cofa zmiany we wszystkich zaznaczonych plikach.
   - <kbd>Double Left Mouse Click</kbd> na pliku, aby otworzyć jego widok. Edytor otworzy plik w odpowiednim edytorze, tak jak w panelu `Assets`.
   - <kbd>Right Mouse Click</kbd> na pliku, aby otworzyć menu podręczne, z którego możesz wyświetlić `diff`, cofnąć wszystkie zmiany w pliku, znaleźć go w systemie plików i wykonać inne operacje.

### Pasek menu

Na górze widoku edytora, a na Macu w systemowym pasku menu, znajduje się pasek z sześcioma menu: `File`, `Edit`, `View`, `Project`, `Debug` i `Help`. Ich funkcje opisano w odpowiednich instrukcjach.

### Pasek stanu

Na dolnym pasku edytora znajduje się wąski obszar, w którym wyświetlany jest status, na przykład:

- gdy dostępna jest nowa wersja, zobaczysz klikalny przycisk `Update Available`; patrz sekcja o aktualizowaniu edytora poniżej
- podczas budowania lub bundlowania będzie tam widoczny postęp operacji

## Położenie okna silnika {#engine-window-placement}

Na platformach desktopowych okna silnika otwierane z edytora zapamiętują swój zwykły rozmiar i położenie w trybie okienkowym między uruchomieniami i restartami silnika. Dane są zapisywane osobno dla każdego projektu i instancji silnika. Uruchomienie pojedynczej instancji używa tego samego zapisanego położenia co pierwsza instancja przy uruchamianiu kilku.

Jeśli przesuniesz okno silnika lub zmienisz jego rozmiar, kolejne uruchomienie przywróci ten stan. Zapamiętany rozmiar jest używany, dopóki skonfigurowane wymiary okna nie ulegną zmianie; ich zmiana sprawia, że następne uruchomienie używa nowego rozmiaru. W systemie Linux Wayland przywracany jest tylko rozmiar, ponieważ położeniem okna steruje kompozytor pulpitu.

### Resetowanie rozmiaru okna silnika {#resetting-the-engine-window-size}

Wybierz <kbd>Debug ▸ Reset Simulated Resolution</kbd>, aby wrócić do skonfigurowanego rozmiaru. To polecenie:

- Czyści zapamiętane rozmiary okien wszystkich instancji silnika w bieżącym projekcie, również tych nieuruchomionych.
- Czyści wybraną symulowaną rozdzielczość i wyłącza **Rotated Device**.
- Zachowuje zapisane pozycje okien.

Okna wybranych działających instancji silnika są zmieniane do wartości [Display Width i Height](/manuals/project-settings/#display) projektu. Reset można wykonać również bez uruchomionego silnika; następne uruchomienie użyje skonfigurowanego rozmiaru. Późniejsze przesunięcie lub zmiana rozmiaru okna ponownie zapisze jego nowy stan.

## Orientacja sceny 2D i 3D {#2d-and-3d-scene-orientation}

:[Orientacja sceny 2D i 3D](../shared/2d-and-3d-scene-orientation.md)

## Rozmiar i widoczność paneli

Rozmiar paneli można zmieniać w edytorze przez <kbd>Dragging</kbd> granic pomiędzy opisanymi wyżej sześcioma panelami.

Widoczność paneli można przełączać z menu `View` albo skrótami:

- `Toggle Assets Pane` (<kbd>F6</kbd>) przełącza widoczność paneli `Assets` i `Changed Files`
- `Toggle Changed Files` przełącza widoczność samego panelu `Changed Files`
- `Toggle Tools Pane` (<kbd>F7</kbd>) przełącza widoczność panelu `Tools`
- `Toggle Properties Pane` (<kbd>F8</kbd>) przełącza widoczność paneli `Outline` i `Properties`

![Panes Visibility](images/editor/editor_panes.png)

W menu `View` możesz też przełączać lub zmieniać inne ustawienia widoczności, takie jak siatka, prowadnice czy kamera. Możesz też dopasować widok do zaznaczenia za pomocą `Frame Selection` lub klawisza <kbd>F</kbd>, a także przełączać się między domyślnym widokiem 2D i 3D za pomocą `Realign Camera` lub klawisza <kbd>.</kbd>. Wiele z tych funkcji jest również dostępnych z paska narzędzi albo przez skróty.

## Zakładki

Jeśli masz otwartych kilka plików, u góry widoku edytora pojawi się osobna zakładka dla każdego pliku. Zakładki w obrębie jednego panelu można przestawiać przez <kbd>Drag and Drop</kbd>, aby zamieniać ich kolejność. Możesz też:

- <kbd>Right Mouse Click</kbd> na zakładce, aby otworzyć _Context Menu_
- kliknąć `Close` (<kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> + <kbd>W</kbd>), aby zamknąć jedną zakładkę
- kliknąć `Close Others`, aby zamknąć wszystkie zakładki poza wybraną
- kliknąć `Close All` (<kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd>), aby zamknąć wszystkie zakładki w aktywnym panelu
- wybrać `➝| Open As`, aby użyć innego niż domyślny edytora albo zewnętrznego narzędzia ustawionego w `File ▸ Preferences ▸ Code ▸ Custom Editor`; więcej informacji znajdziesz w [instrukcji Preferences](/manuals/editor-preferences)

![Tabs](images/editor/tabs_custom.png)

## Edycja obok siebie

Możliwe jest otwarcie dwóch widoków edytora obok siebie.

- <kbd>Right Mouse Click</kbd> na zakładce edytora, który chcesz przenieść, a następnie wybierz `Move to Other Tab Pane`

![2 panes](images/editor/2-panes.png)

Z tego samego menu zakładki możesz też użyć `Swap with Other Tab Pane`, aby przenieść wybraną zakładkę między panelami, albo `Join Tab Panes`, aby z powrotem połączyć oba panele w jeden.

## Tworzenie nowych plików projektu {#creating-new-project-files}

Aby utworzyć nowy plik zasobu, wybierz `File ▸ New…`, a następnie typ pliku z menu albo użyj menu kontekstowego:

<kbd>Right Mouse Click</kbd> w docelowym miejscu w przeglądarce `Assets`, a następnie wybierz `New… ▸ [file type]`:

![create file](images/editor/create_file.png)

Wpisz odpowiednią *Name* dla nowego pliku, a w razie potrzeby zmień *Location*. Pełna nazwa pliku wraz z rozszerzeniem jest pokazywana w polu *Preview* w oknie dialogowym:

![create file name](images/editor/create_file_name.png)

## Szablony

Możesz zdefiniować własne szablony dla każdego projektu. W tym celu utwórz w katalogu głównym projektu folder `templates` i dodaj do niego pliki `default.*` z odpowiednimi rozszerzeniami, na przykład `/templates/default.gui` albo `/templates/default.script`. Dodatkowo, jeśli w tych plikach użyjesz znacznika `{{NAME}}`, zostanie on zastąpiony nazwą pliku podaną w oknie tworzenia pliku.

Jeśli dla danego typu pliku istnieje szablon, każdy nowo tworzony plik tego typu zostanie zainicjalizowany zawartością odpowiedniego pliku z katalogu `templates`.

![Templates](images/editor/templates.png)

## Importowanie plików do projektu

Aby dodać do projektu pliki zasobów, takie jak obrazy, dźwięki czy modele, po prostu przeciągnij je i upuść we właściwe miejsce w przeglądarce *Assets*. Spowoduje to utworzenie _kopii_ plików w wybranej lokalizacji w strukturze projektu. Więcej informacji znajdziesz w [instrukcji importowania zasobów](/manuals/importing-assets/).

![Import files](images/editor/import.png)

## Aktualizowanie edytora

Edytor automatycznie sprawdza aktualizacje, gdy ma połączenie z internetem. Gdy wykryje nową wersję, w lewym dolnym rogu ekranu wyboru projektu albo w prawym dolnym rogu okna edytora pojawi się niebieski klikalny odnośnik `Update Available`.

![Update from project selection](images/editor/update_start.png)
![Update from Editor](images/editor/update_available.png)

Kliknij odnośnik `Update Available`, aby pobrać i zainstalować aktualizację. Pojawi się okno potwierdzenia z dodatkowymi informacjami. Kliknij `Download Update`, aby kontynuować.

![Update Editor popup](images/editor/update.png)

Postęp pobierania będzie widoczny na dolnym pasku stanu:

![Download progress](images/editor/download_status.png)

Po pobraniu aktualizacji niebieski odnośnik zmieni się na `Restart to Update`. Kliknij go, aby ponownie uruchomić i otworzyć zaktualizowany edytor.

![Restart to update](images/editor/restart_to_update.png)

Gdy pojawi się nowa wersja beta, w edytorze zobaczysz odnośnik do jej pobrania. Możesz ją też pobrać w dowolnej chwili z menu <kbd>Help ▸ Try the Beta Version…</kbd>.

## Preferencje

Ustawienia edytora możesz zmieniać w oknie `Preferences`. Aby je otworzyć, kliknij `File ▸ Preferences…` albo użyj skrótu <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> + <kbd>,</kbd>.

Więcej szczegółów znajdziesz w [instrukcji Preferencje](/manuals/editor-preferences).

![Preferences](images/editor/preferences.png)

## Logi edytora {#editor-logs}

Jeśli napotkasz problem z edytorem i chcesz zgłosić błąd przez `Help ▸ Report Issue`, warto dołączyć pliki logów samego edytora. Aby otworzyć ich lokalizację w systemowej przeglądarce plików, kliknij `Help ▸ Show Logs`.

Więcej informacji znajdziesz w [instrukcji uzyskiwania pomocy](/manuals/getting-help/#getting-help).

![Show Logs](images/editor/show_logs.png)

Pliki logów edytora można znaleźć tutaj:

  * Windows: `C:\Users\ **Your Username** \AppData\Local\Defold`
  * macOS: `/Users/ **Your Username** /Library/Application Support/` albo `~/Library/Application Support/Defold`
  * Linux: `$XDG_STATE_HOME/Defold` albo `~/.local/state/Defold`

Możesz też uzyskać dostęp do logów edytora, gdy uruchomisz go z terminala lub wiersza poleceń. Aby uruchomić edytor, użyj polecenia:

```shell
# Linux:
$ ./path/to/Defold/Defold

# macOS:
$ > ./path/to/Defold.app/Contents/MacOS/Defold
```

## Serwer edytora

Gdy edytor otwiera projekt, uruchamia serwer WWW na losowym porcie. Serwer może służyć do komunikacji z edytorem z poziomu innych aplikacji. Numer portu jest zapisywany w pliku `.internal/editor.port`.

Serwer udostępnia specyfikację OpenAPI pod adresem `http://localhost:$(cat .internal/editor.port)/openapi.json`. To przydatny minimalny punkt startowy dla przepływów pracy opartych na agentach.

Dodatkowo plik wykonywalny edytora obsługuje opcję wiersza poleceń `--port` lub `-p`, która pozwala wskazać port przy uruchamianiu. Na przykład:

```shell
# Windows
.\path\to\Defold\Defold.exe --port 8181

# Linux:
./path/to/Defold/Defold --port 8181

# macOS:
./path/to/Defold/Defold.app/Contents/MacOS/Defold --port 8181
```

## Metadane instalacji edytora {#editor-installation-metadata}

Po uruchomieniu edytor zapisuje informacje o launcherze i ścieżkach instalacji w znanej lokalizacji. Integracje z zewnętrznymi IDE i inne narzędzia mogą używać tych danych, aby znaleźć zainstalowane edytory Defold:

| OS      | Lokalizacja |
|---------|-------------|
| macOS   | `~/Library/Application Support/Defold/installations.json` |
| Linux   | `${XDG_STATE_HOME:-~/.local/state}/Defold/installations.json` |
| Windows | `%LOCALAPPDATA%\Defold\installations.json` |

Plik zawiera tablicę JSON z jednym obiektem dla każdej znanej instalacji:

```json
[
  {
    "launcherPath": "/Applications/Defold.app/Contents/MacOS/Defold",
    "installPath": "/Applications/Defold.app",
    "lastLaunchedAt": "2026-07-06T12:34:56.789Z"
  }
]
```

## Stylizacja edytora

Wygląd edytora można zmieniać za pomocą własnej stylizacji. Więcej informacji znajdziesz w [instrukcji stylizacji edytora](/manuals/editor-styling).

## FAQ
:[Editor FAQ](../shared/editor-faq.md)
