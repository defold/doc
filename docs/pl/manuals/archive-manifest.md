---
title: Manifesty archiwów
brief: Podziel zawartość gry na osobne pakiety za pomocą uporządkowanych reguł i ustawień kompresji.
---

# Manifesty archiwów {#archive-manifests}

Manifest archiwów (`.archivemanifest`) opisuje podział zasobów gry na archiwa. Zawiera **pakiety**, które grupują zasoby na potrzeby dystrybucji, oraz **reguły**, które określają, jakie pliki i zależności trafią do każdego pakietu.

Za pomocą manifestu archiwów możesz dołączyć do aplikacji zasoby potrzebne do uruchomienia gry. Gracze mogą pobrać dodatkowe odcinki lub wydarzenia sezonowe dopiero wtedy, gdy będą ich potrzebować. Pozwala to zmniejszyć rozmiar początkowego pobierania i decydować w grze, którą opcjonalną zawartość pobrać później.

## Pakiety {#packages}

Pakiet to nazwana grupa zasobów używanych w czasie działania gry. Ustawienia kompresji określają sposób ich zapisu. Defold automatycznie ustala zawartość specjalnego pakietu **Base** i dołącza go do paczki aplikacji. Zawartość pozostałych pakietów możesz wybrać za pomocą reguł i zapisać osobno:

| Pakiet | Przeznaczenie |
| --- | --- |
| **Base** | Defold dołącza ten pakiet do aplikacji, więc jego zawartość jest dostępna przy uruchomieniu gry. Umieść tutaj główną kolekcję, ekran ładowania, menu i kod pobierający pozostałe pakiety. |
| **Pozostałe pakiety** | Przechowują zawartość oddzielnie od aplikacji, np. odcinki, zasoby wspólne dla pobieranych odcinków lub wydarzenia sezonowe. Pakiety ZIP można pobierać i montować podczas działania gry. |

Jeśli podczas pakowania aplikacji włączysz zapisywanie osobnych pakietów, wybrane do nich zasoby zostaną usunięte z Base. Pozostałe zasoby osiągalne z punktów początkowych grafu kompilacji projektu zostaną w Base. Zasoby niezbędne przy uruchomieniu zawsze pozostają w **Base**, nawet jeśli reguła dodaje je także do innego pakietu.

Używaj [pełnomocników kolekcji](/manuals/collection-proxy/), aby wczytywać kolekcje dopiero po udostępnieniu ich pakietów. Zasób, do którego odwołuje się bezpośrednio zawartość startowa, może wymagać pozostawienia w Base. Po wybraniu manifestu archiwów o przynależności zasobów do pakietów decydują jego reguły. Flagi **Exclude** pełnomocników kolekcji nie mają na ten podział wpływu.

Po pobraniu i zamontowaniu pakietu przez grę Defold ma dostęp do jego zasobów. Następnie gra musi wczytać korzystającą z nich kolekcję za pomocą pełnomocnika.

## Reguły i wybór plików {#rules-and-file-selection}

Każdy pakiet zewnętrzny zawiera uporządkowaną listę reguł. Reguła określa operację (**Operation**): **Add** lub **Remove**, oraz cel (**Target**): **Path** lub **Package**.

- **Path** wybiera pliki projektu za pomocą wyrażenia regularnego w składni Javy, które musi pasować do całej ścieżki źródłowej wraz z początkowym znakiem `/`. Aby wybrać zawartość folderu, dopasuj ścieżki znajdujących się w nim plików.
- **Package** wybiera końcową zawartość innego pakietu o podanej nazwie. Dzięki temu możesz ponownie wykorzystać wybrany zestaw zasobów lub usunąć wspólne zasoby z innego pakietu.

Przykłady:

| Wyrażenie dla ścieżki | Wybrane pliki |
| --- | --- |
| `/episodes/00/episode[.]collection` | Jeden plik źródłowy kolekcji. |
| `/episodes/00/.*` | Wszystkie pliki w `/episodes/00/`, także w podfolderach. |
| `/episodes/0[0-9]/.*` | Wszystkie pliki w folderach odcinków od 00 do 09. |
| `/events/halloween/.*` | Wszystkie pliki w folderze wydarzenia halloweenowego. |

W składni wyrażeń regularnych `.*` oznacza dowolny ciąg znaków, a `[.]` oznacza dosłowną kropkę. Ścieżki dopasowywane są do plików źródłowych. Zasoby dodawane do pakietu zależą od tego, jak Defold przetwarza te pliki podczas budowania.

### Pliki źródłowe i ich pliki wynikowe {#source-files-and-their-outputs}

Pliki źródłowe Defold, np. `.collection`, `.go`, `.script` i `.atlas`, są przetwarzane podczas budowania projektu. Bob analizuje wybrane pliki źródłowe, śledzi odwołania do zasobów i kompiluje pliki. Do pakietu trafiają **wszystkie pliki wynikowe potrzebne w czasie działania gry** utworzone dla każdego pliku źródłowego, w tym pliki wygenerowane, oraz skompilowane zależności używane w czasie działania.

Na przykład po wybraniu kolekcji Defold dodaje jej skompilowaną postać, obiekty gry, do których się odwołuje, komponenty, skrypty i inne potrzebne zasoby. Wybranie atlasu dodaje jego skompilowane dane oraz wygenerowane tekstury. Jeden plik źródłowy może więc dodać kilka plików wynikowych do pakietu.

Zależności mogą znajdować się poza folderem dopasowanym przez regułę. Na przykład po wybraniu `/episodes/00/episode[.]collection` Defold może również dołączyć zasoby z `/common/`, do których odwołuje się kolekcja. Nie musisz tworzyć osobnej reguły dla każdej zależności.

### Pliki bez kompilatora {#files-without-a-compiler}

Pliki bez zarejestrowanego kompilatora zasobów, np. zwykłe pliki `.txt` i `.json`, są dodawane **bez zmian**. Zachowują zawartość i ścieżki zasobów. Bob nie analizuje ich treści w poszukiwaniu zależności.

Na przykład po zamontowaniu pakietu zawierającego `/episodes/00/description.txt` gra może odczytać ten plik z podanej ścieżki za pomocą `sys.load_resource()`. Wystarczy wybrać plik za pomocą reguły. Nie trzeba dodatkowo wpisywać go w `project.custom_resources`. Defold stosuje do niego ustawienia kompresji pakietu.

## Tworzenie pakietów za pomocą Add i Remove {#compose-packages-with-add-and-remove}

Defold przetwarza reguły każdego pakietu od góry do dołu:

1. **Add** dodaje wybrane pliki wynikowe i zależności albo zawartość wskazanego pakietu.
2. **Remove** odejmuje wybrany zestaw zasobów od bieżącej zawartości pakietu.
3. Późniejsza reguła **Add** może ponownie dołączyć zasoby usunięte przez wcześniejszą regułę.

Reguła **Remove** wpływa tylko na bieżący pakiet. Nie usuwa zasobów ze wskazanego pakietu ani plików z projektu. W odwołaniach do innego pakietu Defold korzysta z jego końcowej zawartości niezależnie od jego pozycji w panelu *Outline*.

### Odcinki i wydarzenia sezonowe {#episodes-and-seasonal-events}

Załóżmy, że gra ma wiele odcinków i dwa wydarzenia sezonowe. Menu startowe i kod pobierania pozostaw w Base. Wspólne zasoby pobieranych odcinków i wydarzeń umieść w `/common/`, a na każdy odcinek lub wydarzenie przeznacz osobny folder.

Pakiety możesz zbudować w następujący sposób:

| Pakiet | Reguły w kolejności wykonania |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, następnie **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, następnie **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, następnie **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, następnie **Remove Package** `common` |

W każdym pakiecie odcinka lub wydarzenia Defold najpierw umieszcza wybrane zasoby i ich zależności, w tym zasoby wspólne. Następnie odejmuje zawartość `common` od tego pakietu. Wspólne zasoby pozostają dostępne do pobrania w osobnym pakiecie `common`.

Aby zagrać np. w odcinek 07, pobierz i zamontuj `common` oraz `episodes_00_09`. Podczas Halloween pobierz i zamontuj także `halloween`, gdy gra będzie potrzebować jego zawartości. Gracze nie muszą pobierać pakietów pozostałych odcinków.

Zasób może należeć do kilku pakietów. Defold nie przypisuje automatycznie wspólnego zasobu do jednego pakietu, więc aby uniknąć powielania zawartości, użyj reguł Remove.

Możesz także połączyć pakiety w jeden większy pakiet do pobrania. Dodaj na przykład do pakietu `holiday_bundle` trzy reguły Add Package wskazujące kolejno `common`, `episodes_00_09` i `halloween`. Defold połączy ich zawartość w `holiday_bundle`, dołączając każdy zasób tylko raz. Możesz wtedy udostępnić graczom zarówno cały zestaw, jak i mniejsze pakiety.

To gra wybiera pakiety do pobrania i zamontowania. Jeśli usuniesz wspólne zasoby z pakietu odcinka, gra musi zamontować również pakiet wspólny przed wczytaniem odcinka. Defold nie pobiera ani nie montuje pakietów automatycznie na podstawie zewnętrznych metadanych zależności.
Przed wczytaniem zawartości poczekaj, aż funkcje zwrotne potwierdzą pomyślne zamontowanie pakietów.
Po ponownym uruchomieniu aplikacji ponownie zamontuj potrzebne pakiety.

Sposób postępowania podczas działania gry opisuje [instrukcja obsługi Live Update w skryptach](/manuals/live-update-scripting/).

### Sprawdzanie reguł i podgląd {#rule-validation-and-preview}

W regułach Path ustawienie **No matches** określa, co się stanie, jeśli poprawne wyrażenie nie dopasuje żadnego pliku. Możesz wybrać **Warn** (domyślnie), **Error** lub **Ignore**. Brak wskazanego pakietu, cykliczne odwołania i niepoprawne wyrażenia Defold zgłasza jako błędy.

W widoku **Packages** manifestu możesz sprawdzić Base i pozostałe pakiety. Wybierz zasób, aby zobaczyć jego źródło i reguły, które go dodały. Polecenie **Search resources in all packages** pozwala znaleźć pakiety zawierające ten zasób. Edytor tworzy podgląd na podstawie grafu zależności. Dokładną listę skompilowanych zasobów dla platformy docelowej znajdziesz w raporcie pakowania.

## Kompresja kontenera i plików {#container-and-file-compression}

W sekcji **Compression Types** manifest archiwów zawiera dwie niezależne grupy nazwanych zestawów ustawień. Dla każdego pakietu zewnętrznego wybierasz zestaw **Container Compression** i zestaw **File Compression**. Kilka pakietów może korzystać z tych samych ustawień.

### Kompresja kontenera {#container-compression}

Kontener określa format wyjściowy pakietu zewnętrznego:

- **ZIP** zapisuje pojedynczy plik `<package-name>.zip`. Wybierz go dla pakietów, które chcesz udostępniać, pobierać i montować za pomocą identyfikatora URI ze schematem `zip:`. Kompresja ZIP obejmuje wpisy przechowywane w kontenerze.
- **Folder** zapisuje katalog `<package-name>/`. Wybierz go, jeśli narzędzia wdrożeniowe mają przetwarzać poszczególne pliki pakietu lub tworzyć inny format dystrybucyjny. Folder nie stosuje kompresji na poziomie kontenera.
- **Własny dostawca napisany w Javie** może używać innego formatu kontenera i własnych ustawień.

Poziom kompresji ZIP możesz ustawić od `-1` do `9`; wartość domyślna to `1`. Wartość `-1` wybiera domyślne ustawienie Javy, a `0` wyłącza kompresję ZIP. Wyższe poziomy pozwalają poświęcić więcej czasu na kompresję podczas pakowania. Porównaj rozmiar wynikowy i czas budowania dla własnych zasobów.

### Kompresja plików {#file-compression}

Defold kompresuje dane każdego zasobu niezależnie od kontenera:

- **LZ4** zapisuje skompresowane dane zasobów, które silnik rozpakowuje podczas wczytywania. Wybierz tę opcję, aby zmniejszyć rozmiar zasobów w archiwach. Dostępne poziomy to od `1` do `12`, a poziom domyślny to `9`.
- **None** zapisuje dane zasobów bez kompresji LZ4. Wybierz tę opcję, gdy proces pakowania wymaga nieskompresowanych danych lub pomiary wskazują, że kompresja nie przynosi korzyści.

Niektóre zasoby pozostają nieskompresowane, jeśli wymaga tego ich kompilator albo LZ4 nie zmniejsza dostatecznie ich rozmiaru.

Możesz łączyć oba poziomy kompresji. Na przykład kontener ZIP o poziomie `0` może zawierać zasoby skompresowane przy użyciu LZ4. Możesz też użyć kompresji ZIP i ustawić File Compression na `None`. Aby wyłączyć obie warstwy kompresji, wybierz Folder i None.

Domyślnie używany jest ZIP z LZ4. Jeśli dane zasobów są już skompresowane, dodatkowa kompresja ZIP może dać niewielką oszczędność. Porównaj końcowe rozmiary pakietów w raporcie pakowania. Zmierz również czas pakowania i wczytywania na platformie docelowej.

Base korzysta ze zwykłego formatu archiwum aplikacji, dlatego wybiera się dla niego tylko zestaw **File Compression**. Po wybraniu manifestu archiwów określone w nim ustawienia kompresji plików zastępują `project.compress_archive`.

## Budowanie i pakowanie za pomocą narzędzia Bob {#build-and-bundle-with-bob}

Po zdefiniowaniu nazwanych pakietów w manifeście wybierz opcje wyjściowe narzędzia Bob, aby określić, czy mają zostać zapisane osobno:

| Wybrane opcje | Wynik pakowania |
| --- | --- |
| Bez opcji wyboru pakietów | Samodzielna aplikacja. Zawartość nazwanych pakietów trafia do Base. Pakiety zewnętrzne nie są zapisywane. |
| `--all-packages` | Aplikacja z pakietem Base określonym przez manifest oraz wszystkie nazwane pakiety zapisane osobno. Flaga nie przyjmuje wartości. |
| `--package base` | Tylko aplikacja z pakietem Base określonym przez manifest. Zawartość zewnętrznych pakietów trzeba dostarczyć osobno podczas działania gry. |
| `--package common --package episodes_00_09` | Tylko dwa wybrane pakiety. Paczka aplikacji nie zostanie utworzona. |

Użyj `--all-packages`, aby utworzyć aplikację wraz z całą zawartością do pobrania:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Zastąp `arm64-macos` oznaczeniem swojej [platformy docelowej](/manuals/bob/). W oknie pakowania dla danej platformy w edytorze opcja **Publish Live Update content** włącza rozdzielenie Base i pakietów zewnętrznych.

Powtórz opcję `--package <name>`, aby utworzyć tylko wybrane pakiety:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Zależne pakiety nie są automatycznie dodawane do wyników. Wskaż każdy pakiet do wyeksportowania, np. `common`, jeśli zależy od niego pakiet odcinka. Dodaj `--package base`, jeśli potrzebujesz również aplikacji. Wybranie pakietu zbiorczego, np. `holiday_bundle`, zapisuje całą jego zawartość. Mniejsze pakiety wskazane w jego regułach nie zostaną zapisane osobno.

### Katalogi wyjściowe {#output-locations}

Pole **Output Directory** manifestu wskazuje miejsce zapisu zewnętrznych pakietów. Domyślna ścieżka `build/packages` jest liczona względem katalogu głównego projektu. Pakiety ZIP tworzą pliki, np. `build/packages/episodes_00_09.zip`, a pakiety Folder tworzą katalogi, np. `build/packages/episodes_00_09/`.

Opcja `--bundle-output` osobno określa miejsce zapisu aplikacji. Pakiety zewnętrzne nie trafiają automatycznie do jej katalogu. Zapisuj pakiety poza katalogiem aplikacji, który jest odtwarzany przy pakowaniu.

### Oddzielne etapy budowania i sprawdzanie wyników {#building-separately-and-inspecting-output}

Opcji wyboru pakietów możesz używać z poleceniami `build` i `bundle`. Polecenie `build` kompiluje zasoby i zapisuje ich graf w `game.graph.json`. Polecenie `bundle` odczytuje graf oraz skompilowane zasoby i tworzy archiwa na podstawie aktualnego manifestu. Samo budowanie nie tworzy archiwów.

Uruchamiając polecenia oddzielnie, zachowaj tę samą platformę, zestaw architektur, wariant i ustawienia kompilatora. W trakcie `bundle` zmienione i brakujące pliki źródłowe nie są kompilowane. Ponownie uruchom `build` po zmianie źródeł lub wybraniu zasobów, których brak w zapisanym grafie.

Każde wywołanie polecenia pakowania odtwarza wybrane pakiety i zachowuje pliki wynikowe pozostałych. Nie łącz `--all-packages` z `--package`. Opcji `--package` nie można też używać z `--build-input` ani `--build-input-file`.

Aby sprawdzić, które zasoby trafiły do poszczególnych pakietów, dodaj `--bundle-report-html bundle-report.html` do polecenia pakowania. Raport pokazuje również rozmiary skompilowanych zasobów i gotowych archiwów, co pozwala sprawdzić wspólne zasoby i porównać ustawienia kompresji. Informacje o kompilacji uzyskasz za pomocą opcji `--build-report-html` i `--build-report-json`.

::: sidenote
Manifesty archiwów zastępują przestarzały sposób pakowania oparty na `liveupdate.settings`. Defold nadal obsługuje starsze formaty wyjściowe ZIP i Folder. Wbudowane publikowanie do Amazon S3 zostało usunięte. Prześlij wygenerowane pakiety za pomocą własnych narzędzi wdrożeniowych.
:::

## Tworzenie pakietu odcinków {#create-an-episode-pack}

W tym przykładzie utworzymy jedno archiwum do pobrania dla odcinków 00–19. Umieść pliki każdego odcinka w osobnym folderze, od `/episodes/00/` do `/episodes/19/`. Użyj pełnomocników kolekcji, aby gra mogła wczytać kolekcję dopiero po udostępnieniu jej pakietu. Aby podzielić odcinki na mniejsze pakiety lub dodać zawartość sezonową, użyj opisanych wyżej reguł.

1. W menu <kbd>File ▸ New...</kbd> wybierz **Archive Manifest**, wpisz nazwę `content` i utwórz manifest.

    ![Tworzenie pliku content.archivemanifest](images/archive-manifest/episodes-create.png)

2. W *game.project* przypisz `/content.archivemanifest` do **Archive → Manifest**. Wyczyść pole **Live update → Settings**, jeśli wybrano w nim plik. Tych ustawień nie można łączyć. W manifeście pozostaw domyślną wartość pola **Output Directory**, czyli `build/packages`.

3. W panelu Outline wybierz `package1` i zmień nazwę na `episodes_00_19`. Pozostaw **Zip** jako **Container Compression** i `LZ4 hc9` jako **File Compression**.

4. Kliknij pakiet prawym przyciskiem myszy i wybierz **Add Rule**. Nadaj regule nazwę `episodes_00_19`, pozostaw **Add** w polu **Operation** i **Path** w polu **Target**, a w polu **Path** wpisz `/episodes/[01][0-9]/.*`.

    ![Reguła Add Path wybierająca foldery odcinków od 00 do 19](images/archive-manifest/episodes-rule.png)

5. Wybierz pakiet, aby sprawdzić jego skompilowane zasoby i zależności w widoku **Packages**. Za pomocą **Search resources in all packages** sprawdź, które pakiety zawierają dany zasób. Zasoby wymagane przy uruchomieniu pozostają też w Base.

6. Wybierz <kbd>Project ▸ Bundle ▸ ...</kbd> dla swojej platformy. Włącz **Publish Live Update content**, pozostaw **Contentless bundle** wyłączone, kliknij **Create Bundle...** i wybierz katalog wyjściowy aplikacji.

    ![Pakowanie z włączoną opcją Publish Live Update content](images/archive-manifest/episodes-bundle.png)

Defold tworzy aplikację z pakietem Base i osobno zapisuje plik `build/packages/episodes_00_19.zip`. Prześlij ZIP na serwer. Gra może go teraz pobrać i zamontować przed wczytaniem odcinka z tego pakietu.

Przetestuj tę procedurę na spakowanej aplikacji. Podczas budowania i uruchamiania gry w edytorze Defold nie wyklucza zawartości umieszczonej w pakietach.
