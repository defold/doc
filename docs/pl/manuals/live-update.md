---
title: Ustawienia Live Update (przestarzałe)
brief: Do pakowania używaj manifestów archiwów. Ta instrukcja opisuje starsze ustawienia Live Update i wspólne zasady korzystania z pakietów podczas działania gry.
---

# Live update

::: important
**Funkcja przestarzała.** Opisana poniżej metoda pakowania z użyciem `liveupdate.settings` jest przestarzała. W nowych projektach używaj [manifestów archiwów](/manuals/archive-manifest/). API Live Update używane podczas działania gry jest nadal obsługiwane i pozwala montować zawartość przygotowaną obiema metodami.
:::

Podczas pakowania gry Defold umieszcza wszystkie zasoby gry w końcowej paczce właściwej dla danej platformy. W większości przypadków jest to korzystne, ponieważ działający silnik ma natychmiastowy dostęp do wszystkich zasobów i może szybko wczytywać je z pamięci masowej. Czasem jednak warto odłożyć wczytywanie części zasobów na później. Na przykład gdy:

- gra składa się z serii odcinków i chcesz dołączyć tylko pierwszy z nich, aby gracz mógł go wypróbować, zanim zdecyduje, czy chce przejść dalej,
- gra jest przeznaczona na HTML5. W przeglądarce wczytanie aplikacji z pamięci masowej oznacza, że cała paczka aplikacji musi zostać pobrana przed uruchomieniem. W takim przypadku możesz chcieć wysłać minimalną paczkę startową i szybko uruchomić aplikację, a resztę zasobów gry pobrać później,
- gra zawiera bardzo duże zasoby, takie jak obrazy czy filmy, których pobieranie chcesz odłożyć do chwili, gdy mają się pojawić w grze. Dzięki temu zachowasz mały rozmiar instalacji.

Funkcja Live update rozszerza koncepcję Collection proxy (pełnomocnika kolekcji) o mechanizm, który pozwala środowisku uruchomieniowemu pobierać i przechowywać w paczce aplikacji zasoby celowo pominięte podczas budowania.

## Manifesty archiwów {#archive-manifests}

[Instrukcja manifestów archiwów](/manuals/archive-manifest/) opisuje pakiety, wybór plików, reguły Add i Remove, kompresję i oddzielny zapis pakietów. Na końcu znajdziesz ilustrowany przykład tworzenia pakietu odcinków. Obie metody pakowania korzystają z tego samego [API do pobierania i montowania pakietów w czasie działania gry](/manuals/live-update-scripting/).

## Starsze ustawienia Live Update {#legacy-live-update-settings}

Projekty mogą nadal używać starszego pliku `liveupdate.settings` i właściwości **Exclude** pełnomocników kolekcji. Ta metoda jest przestarzała. Wybierz plik ustawień w polu **Live Update → Settings** w *game.project*. Wyczyść to pole przed wybraniem manifestu archiwów.

1. Zaznacz **Exclude** w pełnomocnikach kolekcji, których zawartość chcesz opublikować osobno. Zasoby potrzebne także w Base pozostaną w aplikacji.
2. Otwórz <kbd>Project ▸ Live Update Settings...</kbd> i wybierz **Zip** (domyślnie) lub **Folder**. Skonfiguruj ścieżkę eksportu w pliku ustawień.
3. Włącz **Publish Live Update content** w oknie pakowania. Wyeksportujesz w ten sposób jeden pakiet zewnętrzny, który można też wybrać w narzędziu Bob za pomocą `--package liveupdate`. Publikowany starszy manifest `liveupdate.game.dmanifest` zachowuje listę zasobów potrzebnych do dystrybucji. Manifest aplikacji pomija wpisy należące wyłącznie do pakietu zewnętrznego.

Aby przetestować dostarczanie pakietów, spakuj i uruchom aplikację. Polecenie <kbd>Project ▸ Build</kbd> uruchamia zawartość gry z katalogu wynikowego budowania edytora.

## Live Update na Androidzie

Możesz użyć Play Asset Delivery do pobierania i montowania zawartości Live Update. Więcej informacji znajdziesz [w oficjalnej instrukcji](https://defold.com/extension-pad/).

## Weryfikacja zawartości

Jedną z głównych cech systemu live update jest to, że możesz korzystać z wielu archiwów zawartości, potencjalnie pochodzących z wielu różnych wersji Defold.

Domyślne zachowanie `liveupdate.add_mount()` polega na dodaniu sprawdzenia wersji silnika podczas dołączania mounta. Oznacza to, że zarówno bazowe archiwum gry, jak i archiwa Live update muszą zostać utworzone jednocześnie, z tą samą wersją silnika i przy użyciu opcji bundle. W przeciwnym razie klient unieważni wcześniej pobrane archiwa i wymusi ponowne pobranie zawartości.

To zachowanie można wyłączyć odpowiednią flagą opcji. Po wyłączeniu pełna odpowiedzialność za weryfikację zawartości spoczywa na deweloperze, który musi zagwarantować, że każde archiwum Live update będzie działało z uruchomionym silnikiem.

Zalecamy przechowywanie metadanych dla każdego mounta, aby aplikacja mogła zdecydować, czy pakiet powinien pozostać zamontowany. Sprawdź je po dodaniu mounta, także gdy aplikacja ponownie dodaje wymagane mounty podczas startu. Możesz dodać do archiwum Zip plik `metadata.json` i odczytać go przez `sys.load_resource("/metadata.json")` po zamontowaniu. _Użyj unikalnej ścieżki zasobu dla danych każdego mounta, inaczej zostanie zwrócony plik z mounta o najwyższym priorytecie._

Jeśli tego nie zrobisz, możesz doprowadzić do sytuacji, w której zawartość w ogóle nie będzie zgodna z silnikiem, co zmusi go do zamknięcia się.

## Mounts

System Live update może jednocześnie używać wielu archiwów zawartości.
Każde archiwum jest „montowane” w systemie zasobów silnika z nazwą i priorytetem.

Jeśli dwa archiwa mają ten sam plik `sprite.texturec`, silnik wczyta plik z mounta o najwyższym priorytecie.

Silnik nie przechowuje referencji do żadnego zasobu znajdującego się w mouncie. Gdy zasób zostanie wczytany do pamięci, archiwum może zostać odmontowane. Zasób pozostanie w pamięci do momentu, gdy zostanie zwolniony.

Mounty są aktywne tylko w bieżącej sesji silnika. Po restarcie aplikacja musi ponownie wywołać `liveupdate.add_mount()` dla każdego potrzebnego pakietu. Jeśli wybór ma przetrwać między sesjami, zapisz lokalizację, nazwę i priorytet pakietu we własnych trwałych danych aplikacji.

::: sidenote
Montowanie archiwum Zip lub folderu nie kopiuje go ani nie przenosi. Zawartość musi pozostać we wskazanej lokalizacji przez cały czas używania mounta.
:::

## Skryptowanie z Live Update

Aby faktycznie korzystać z zawartości Live update, musisz pobrać dane i zamontować je w swojej grze.
Więcej informacji znajdziesz [w instrukcji skryptowania z Live update](/manuals/live-update-scripting).

## Uwagi deweloperskie

Debugowanie
: Gdy uruchamiasz zbundlowaną wersję gry, nie masz bezpośredniego dostępu do konsoli. To utrudnia debugowanie. Możesz jednak uruchomić aplikację z wiersza poleceń albo przez bezpośrednie dwukrotne kliknięcie pliku wykonywalnego w bundle:

  ![Uruchamianie aplikacji z bundle](images/live-update/run-bundle.png)

  Gra uruchomi się wtedy z oknem powłoki, w którym będą wyświetlane wszystkie wywołania `print()`:

  ![Wyjście konsoli](images/live-update/run-bundle-console.png)

Wymuszenie ponownego pobrania zasobów
: Deweloper może pobrać zawartość do dowolnego pliku lub folderu, zwykle w ścieżce aplikacji. Lokalizację folderu wsparcia można sprawdzić przez `print(sys.get_save_file("", ""))`. Aby wymusić ponowne pobranie, usuń pobrany pakiet i odpowiadający mu wpis ze stanu zarządzanego przez aplikację. Nie istnieje lista mountów zarządzana przez silnik; mounty nie są zachowywane po restarcie.

  ![Local storage](images/live-update/local-storage.png)
