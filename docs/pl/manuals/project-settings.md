---
title: Ustawienia projektu Defold
brief: Ta instrukcja opisuje, jak działają ustawienia specyficzne dla projektu w Defold.
---

# Ustawienia projektu

Plik *game.project* zawiera wszystkie ustawienia obowiązujące w całym projekcie. Musi znajdować się w katalogu głównym projektu i musi mieć nazwę *game.project*. Pierwszą rzeczą, jaką silnik robi podczas uruchamiania gry, jest odszukanie tego pliku.

Każde ustawienie w tym pliku należy do kategorii. Po otwarciu pliku Defold prezentuje wszystkie ustawienia pogrupowane według kategorii.

![Ustawienia projektu](images/project-settings/settings.jpg)

## Format pliku

Ustawienia w *game.project* zwykle zmienia się z poziomu Defold, ale plik można też edytować w dowolnym standardowym edytorze tekstu. Plik używa standardowego formatu INI i wygląda tak:

```ini
[category1]
setting1 = value
setting2 = value
[category2]
...
```

Prawdziwy przykład:

```ini
[bootstrap]
main_collection = /main/main.collectionc
```

co oznacza, że ustawienie *main_collection* należy do kategorii *bootstrap*. Gdy używasz odwołania do pliku, jak w powyższym przykładzie, ścieżka musi zostać zakończona literą 'c', co oznacza odwołanie do skompilowanej wersji pliku. Zwróć też uwagę, że katalog zawierający *game.project* jest katalogiem głównym projektu, dlatego ścieżka ustawienia zaczyna się od /.

## Dostęp w czasie działania {#runtime-access}

Wartości z *game.project* można odczytać w czasie działania za pomocą funkcji [`sys.get_config_string(key)`](/ref/sys/#sys.get_config_string), [`sys.get_config_number(key)`](/ref/sys/#sys.get_config_number), [`sys.get_config_int(key)`](/ref/sys/#sys.get_config_int) i [`sys.get_config_boolean(key)`](/ref/sys/#sys.get_config_boolean). Przykłady:

```lua
local title = sys.get_config_string("project.title")
local gravity_y = sys.get_config_number("physics.gravity_y")
local fullscreen = sys.get_config_boolean("display.fullscreen", false)
```

::: sidenote
Klucz jest połączeniem nazwy kategorii i nazwy ustawienia, oddzielonych kropką, zapisanym małymi literami, a spacje zastępuje się znakami podkreślenia. Na przykład pole "Title" z kategorii "Project" staje się `project.title`, a pole "Gravity Y" z kategorii "Physics" staje się `physics.gravity_y`.
:::

## Sekcje i ustawienia

Poniżej znajdują się wszystkie dostępne ustawienia, uporządkowane według kategorii.

### Project

#### Title
Tytuł aplikacji.

#### Version
Wersja aplikacji.

#### Publisher
Nazwa wydawcy.

#### Developer
Nazwa dewelopera.

#### Write Log File
Określa, kiedy silnik zapisuje plik logu. Dostępne opcje:

- "Never": nie zapisuj pliku logu.
- "Debug": zapisuj plik logu tylko dla buildów Debug.
- "Always": zapisuj plik logu zarówno dla buildów Debug, jak i Release.

Jeśli uruchamiasz z edytora więcej niż jedną instancję, plik będzie miał nazwę *instance_2_log.txt*, gdzie `2` oznacza indeks instancji. Przy pojedynczej instancji lub uruchomieniu z bundla plik będzie miał nazwę *log.txt*. Lokalizacja pliku logu będzie jedną z poniższych ścieżek, sprawdzanych w tej kolejności:

1. Ścieżka określona w *project.log_dir* (ukryte ustawienie)
2. Systemowa ścieżka logów:
  * macOS/iOS: `NSDocumentDirectory`
  * Android: `Context.getExternalFilesDir()`
  * Pozostałe platformy: katalog główny aplikacji
3. Ścieżka danych wsparcia aplikacji:
  * macOS/iOS: `NSApplicationSupportDirectory`
  * Windows: `CSIDL_APPDATA` (na przykład `C:\Users\<username>\AppData\Roaming`)
  * Android: `Context.getFilesDir()`
  * Linux: zmienna środowiskowa `HOME`

#### Minimum Log Level
Określa minimalny poziom logowania. Wyświetlane będą tylko komunikaty na tym poziomie lub wyższym.

#### Compress Archive
Włącza kompresję archiwum w starszym trybie pakowania. Projekty korzystające z [manifestu archiwów](/manuals/archive-manifest/) ustawiają kompresję plików dla Base i każdego nazwanego pakietu.

#### Dependencies
Lista adresów URL do projektów będących *Library URL*. Więcej informacji znajdziesz w [instrukcji Libraries](/manuals/libraries/).

#### Dependencies Metadata
`project.dependencies_metadata` dołącza metadane zależności bibliotecznych do pakietu aplikacji. Domyślnie wyłączone. Metadane można odczytać w czasie działania za pomocą `sys.load_resource("/.internal/dependencies.json")`.

#### Custom Resources
`custom_resources`
:[Zasoby niestandardowe](../shared/custom-resources.md)

Ładowanie zasobów niestandardowych opisano dokładniej w [instrukcji File Access](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

Ścieżki dostarczane przez rozszerzenia za pomocą `custom_resources.default` w pliku `ext.properties` są łączone z tym ustawieniem. Przykład znajdziesz w sekcji [zasoby niestandardowe rozszerzeń](/manuals/extensions/#custom-resources).

#### Bundle Resources
`bundle_resources`
:[Zasoby bundla](../shared/bundle-resources.md)

Ładowanie zasobów bundla opisano dokładniej w [instrukcji File Access](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

#### Bundle Exclude Resources
`bundle_exclude_resources`
Lista zasobów rozdzielonych przecinkami, które nie powinny zostać dołączone do bundla. Są usuwane z wyniku kroku zbierania zasobów `bundle_resources`.

---

### Bootstrap

#### Main Collection
Odwołanie do pliku kolekcji używanej do uruchamiania aplikacji. Domyślnie `/logic/main.collection`.

#### Render
Plik konfiguracji renderowania definiujący pipeline renderowania. Domyślnie `/builtins/render/default.render`.

---

### Archive

#### Manifest {#archive-manifest}
`archive.manifest` wskazuje zasób `.archivemanifest` zawierający reguły pakietów, zestawy ustawień kompresji i katalog wyjściowy pakietów zewnętrznych. Konfigurację i pakowanie opisuje [instrukcja manifestów archiwów](/manuals/archive-manifest/). Przed przypisaniem manifestu wyczyść jawnie wybrane `liveupdate.settings`.

---

### Library

#### Include Dirs
Lista katalogów rozdzielonych spacjami, które mają być współdzielone z projektu przez mechanizm bibliotek. Więcej informacji znajdziesz w [instrukcji Libraries](/manuals/libraries/).

#### Defold Min Version
`library.defold_min_version` określa minimalną wersję silnika Defold i narzędzia Bob wymaganą do używania tego projektu jako biblioteki, na przykład `1.11.2`. Pozostaw pole puste, aby nie wymagać minimalnej wersji.

---

### Engine

#### Run While Iconified
Pozwala silnikowi działać dalej, gdy okno aplikacji jest zminimalizowane lub zredukowane do ikony. Dotyczy tylko platform desktopowych.

#### Fixed Update Frequency
Częstotliwość aktualizacji funkcji cyklu życia `fixed_update(self, dt)`, wyrażona w hercach.

#### Max Time Step
Jeśli krok czasu w pojedynczej klatce stanie się zbyt duży, zostanie ograniczony do tej maksymalnej wartości. Jednostką są sekundy.

---

### Display

Na platformach desktopowych okna silnika otwierane z edytora mogą przywracać rozmiar zapisany podczas wcześniejszego uruchomienia. Wybierz <kbd>Debug ▸ Reset Simulated Resolution</kbd>, aby wyczyścić zapamiętane rozmiary i wrócić do skonfigurowanego rozmiaru, zachowując zapisane pozycje okien. Szczegóły opisano w sekcji [Położenie i resetowanie okna silnika](/manuals/editor/#engine-window-placement).

#### Width
Szerokość okna aplikacji w pikselach.

#### Height
Wysokość okna aplikacji w pikselach.

#### High Dpi
Tworzy bufor o wysokim DPI na wyświetlaczach, które to obsługują. Zwykle gra będzie renderowana w rozdzielczości dwukrotnie wyższej od ustawień *Width* i *Height*, ale nadal będzie to logiczna rozdzielczość używana w skryptach i właściwościach.

W HTML5 użyj [Min Pixel Ratio](#min-pixel-ratio) i [Max Pixel Ratio](#max-pixel-ratio), aby ograniczyć skalę renderowania przy włączonym tym ustawieniu.

#### Samples
Liczba próbek używanych do wygładzania krawędzi. Wartość domyślna `0` wyłącza wygładzanie.

To ustawienie dotyczy okna. Pozaekranowe [cele renderowania z wielokrotnym próbkowaniem](/manuals/render/#multisampled-render-targets) mają własną liczbę próbek.

#### Fullscreen
Zaznacz, jeśli aplikacja ma startować w trybie pełnoekranowym. Gdy pole nie jest zaznaczone, aplikacja uruchomi się w oknie.

#### Update Frequency
Docelowa liczba klatek na sekundę, wyrażona w hercach. Ustaw 0, aby używać zmiennej liczby klatek. Wartość większa od 0 powoduje użycie stałej liczby klatek ograniczanej w czasie działania do rzeczywistej częstotliwości, co oznacza, że pętla gry nie może zostać wykonana dwa razy w ramach jednej klatki silnika. Wartość można zmieniać w czasie działania funkcją [`sys.set_update_frequency(hz)`](https://defold.com/ref/sys/?q=set_update_frequency#sys.set_update_frequency:frequency). To ustawienie działa także w buildach headless.

#### Swap interval
Ta liczba całkowita steruje sposobem obsługi vsync. 0 wyłącza vsync, a wartością domyślną jest 1. Przy adapterze OpenGL wartość określa liczbę klatek pomiędzy [zamianami buforów](https://www.khronos.org/opengl/wiki/Swap_Interval). W przypadku Vulkana nie istnieje wbudowane pojęcie swap interval, więc wartość określa po prostu, czy vsync ma być włączony.

#### Vsync
Ustawienie zgodności ze starszymi wersjami. To ustawienie jest przestarzałe; w nowych projektach używaj **Swap Interval**. Gdy jest wyłączone, wymusza efektywną wartość swap interval równą `0`. Gdy jest włączone, efektywną wartość określa **Swap Interval**.

#### Display Profiles
Określa plik profili wyświetlania, którego należy użyć. Domyślnie `/builtins/render/default.display_profilesc`. Więcej informacji znajdziesz w [instrukcji GUI Layouts](/manuals/gui-layouts/#creating-display-profiles).

#### Dynamic Orientation
Zaznacz, jeśli aplikacja ma dynamicznie przełączać się między orientacją pionową i poziomą po obróceniu urządzenia. Aplikacja deweloperska obecnie nie respektuje tego ustawienia.

#### Display Device Info
Wypisuje informacje o GPU do konsoli podczas uruchamiania.

---

### Render

#### Clear Color Red
Czerwony kanał koloru czyszczenia, używany przez skrypt renderujący i podczas tworzenia okna.

#### Clear Color Green
Zielony kanał koloru czyszczenia, używany przez skrypt renderujący i podczas tworzenia okna.

#### Clear Color Blue
Niebieski kanał koloru czyszczenia, używany przez skrypt renderujący i podczas tworzenia okna.

#### Clear Color Alpha
Kanał alfa koloru czyszczenia, używany przez skrypt renderujący i podczas tworzenia okna.

#### GPU-Driven Instancing {#gpu-driven-instancing}
Na obsługiwanych urządzeniach Defold domyślnie używa odrzucania niewidocznych instancji na GPU i pośrednich wywołań rysowania dla [instancji modeli spełniających wymagania](/manuals/material/#instancing). Gdy brakuje obsługi tej funkcji lub ustawisz `render.gpu_driven_instancing` na `0`, odrzucanie odbywa się na CPU, a wywołania rysowania są bezpośrednie.

#### Vector Font Bands {#vector-font-bands}
`render.vector_font_bands` ustala liczbę pasm krzywych na każdej osi dla [fontów wektorowych](/manuals/font/#vector-fonts). Więcej pasm może zmniejszyć obciążenie shadera fragmentów, ale zajmuje więcej miejsca w pamięci podręcznej glifów. Dla wartości spoza zakresu `1`–`32` Defold wyświetla ostrzeżenie w czasie działania i używa domyślnej wartości `8`.

---

### Physics

#### Max Collision Object Count
Maksymalna liczba obiektów kolizji.

#### Type
Typ fizyki, którego należy użyć: `2D` albo `3D`.

#### Gravity X
Grawitacja świata wzdłuż osi X, w metrach na sekundę.

#### Gravity Y
Grawitacja świata wzdłuż osi Y, w metrach na sekundę.

#### Gravity Z
Grawitacja świata wzdłuż osi Z, w metrach na sekundę.

#### Debug
Zaznacz, aby wizualizować fizykę do celów debugowania.

#### Debug Alpha
Wartość składowej alfa dla wizualizacji fizyki, z zakresu `0`--`1`.

#### World Count
Maksymalna liczba jednoczesnych światów fizyki. Domyślnie `4`. Jeśli przez pełnomocników kolekcji wczytujesz więcej niż 4 światy jednocześnie, musisz zwiększyć tę wartość. Pamiętaj, że każdy świat fizyki zużywa sporą ilość pamięci.

#### Scale
Informuje silnik fizyki, jak skalować świat fizyczny względem świata gry dla zachowania precyzji numerycznej, w zakresie `0.01`--`1.0`. Jeśli wartość wynosi `0.02`, oznacza to, że silnik fizyki traktuje 50 jednostek jako 1 metr ($1 / 0.02$).

#### Allow Dynamic Transforms
Zaznacz, jeśli silnik fizyki ma stosować transformację obiektu gry do dołączonych komponentów obiektu kolizji. Umożliwia to przesuwanie, skalowanie i obracanie kształtów kolizji, także tych dynamicznych.

#### Use Fixed Timestep
Zaznacz, jeśli silnik fizyki ma używać stałych, niezależnych od liczby klatek aktualizacji. Tego ustawienia należy używać razem z funkcją cyklu życia `fixed_update(self, dt)` oraz ustawieniem projektu `engine.fixed_update_frequency`, aby wchodzić w interakcję z fizyką w regularnych odstępach. Dla nowych projektów zalecaną wartością jest `true`.

#### Debug Scale
Określa rozmiar obiektów jednostkowych rysowanych w debugowaniu fizyki, takich jak osie lokalne i normalne.

#### Max Collisions
Określa, ile kolizji zostanie przekazanych do skryptów.

#### Max Contacts
Określa, ile punktów kontaktu zostanie przekazanych do skryptów.

#### Contact Impulse Limit
Ignoruje impulsy kontaktu o wartościach mniejszych niż to ustawienie.

#### Ray Cast Limit 2d
Maksymalna liczba zapytań ray cast 2D na klatkę.

#### Ray Cast Limit 3d
Maksymalna liczba zapytań ray cast 3D na klatkę.

#### Trigger Overlap Capacity
Maksymalna liczba nakładających się triggerów fizyki.

#### Velocity Threshold
Minimalna prędkość powodująca zderzenia sprężyste.

#### Max Fixed Timesteps
Maksymalna liczba podkroków symulacji Bullet 3D na aktualizację. Ogranicza liczbę obliczeń potrzebnych do nadrobienia opóźnienia po klatce, której przetwarzanie trwało dłużej. Wpływa też na działanie Bullet, gdy opcja **Use Fixed Timestep** jest wyłączona. Ustawienia solvera Box3D znajdziesz w sekcji [Box3D](/manuals/project-settings/#box3d).

---

### Graphics

#### Default Texture Min Filter
Określa filtr używany przy minifikacji tekstur.

#### Default Texture Mag Filter
Określa filtr używany przy magnifikacji tekstur.

#### Max Draw Calls
Maksymalna liczba wywołań renderowania.

#### Max Render Commands {#max-render-commands}
Maksymalna liczba poleceń, które skrypt do renderowania może zarejestrować w jednej klatce (domyślnie `1024`, co najmniej `1`). Każde wywołanie zarejestrowane przez skrypt do renderowania w danej klatce liczy się jako jedno polecenie. Dotyczy to między innymi rysowania, czyszczenia buforów, zmian stanu oraz zmian obszaru widoku (viewport), celu renderowania (render target), materiału lub tekstury. Po przekroczeniu limitu Lua zgłasza błąd „Command buffer is full”, a cała klatka zostaje pominięta wraz z poleceniami zarejestrowanymi przed osiągnięciem limitu. W kompilacjach wydaniowych komunikat o błędzie nie jest wyświetlany. Zwiększ tę wartość w przypadku skryptów wykonujących wiele przebiegów w jednej klatce, na przykład podczas renderowania kilku ścian mapy sześciennej lub kilku przebiegów renderowania cieni. Większa wartość oznacza, że z góry rezerwowane jest więcej pamięci.

#### Max Characters:
Liczba znaków prealokowanych w buforze renderowania tekstu, czyli liczba znaków możliwych do wyświetlenia w każdej klatce.

#### Max Font Batches
Maksymalna liczba partii tekstu, które można wyświetlić w każdej klatce.

#### Max Debug Vertices
Maksymalna liczba wierzchołków debugowania. Używana między innymi do renderowania kształtów fizyki.

#### Texture Profiles
Plik profili teksturowania używany przez projekt, domyślnie `/builtins/graphics/default.texture_profiles`.

#### Enable Depth and Stencil Buffers {#depth-stencil-enable}
Główny bufor ramki domyślnie zawiera bufory głębi i szablonu. Ustaw `graphics.depth_stencil_enable` na `0` tylko wtedy, gdy rysowanie na ekranie nie wymaga testu głębi ani przycinania za pomocą szablonu. Próba użycia tych operacji wywołuje ostrzeżenie raz na kontekst graficzny, a renderowanie koloru trwa nadal. Cele renderowania poza ekranem używają własnych buforów.

#### Verify Graphics Calls
Sprawdza wartość zwrotną po każdym wywołaniu grafiki i raportuje błędy w logu.

#### WebGL Version Hint
`graphics.webgl_version_hint` wybiera wersję kontekstu WebGL żądaną dla HTML5. Prawidłowe wartości to `1` (WebGL 1) i `2` (WebGL 2, domyślna). Ustaw `1`, aby używać lub testować WebGL 1 nawet w przeglądarce obsługującej WebGL 2. Wyłącz [Exclude GLES 2.0](#exclude-gles-20), jeśli chcesz używać WebGL 1, aby dołączyć wymagane shadery.

#### OpenGL Version Hint
Podpowiedź dotycząca wersji kontekstu OpenGL. Jeśli wybierzesz konkretną wersję, będzie ona używana jako minimalnie wymagana wersja. Nie dotyczy OpenGL ES.

#### OpenGL Core Profile Hint
Ustawia podpowiedź profilu 'core' podczas tworzenia kontekstu. Profil core usuwa wszystkie przestarzałe funkcje OpenGL, takie jak renderowanie w trybie immediate. Nie dotyczy OpenGL ES.

#### Vulkan Version Major
`graphics.vulkan_version_major` określa główną wersję kontekstu/API Vulkan. Dotyczy tylko wybranego backendu graficznego Vulkan. Wartość domyślna to `1`.

#### Vulkan Version Minor
`graphics.vulkan_version_minor` określa drugorzędną wersję kontekstu/API Vulkan. Dotyczy tylko wybranego backendu graficznego Vulkan. Wartość domyślna to `0`.

---

### Shader

#### Exclude GLES 2.0
`shader.exclude_gles_sm100` wyklucza shadery dla OpenGLES 2.0 i WebGL 1.0. Domyślnie włączone (`1`).

Aby obsługiwać te API graficzne lub umożliwić przełączanie na nie, odznacz **Shader ▸ Exclude GLES 2.0** w *game.project* albo ustaw:

```ini
[shader]
exclude_gles_sm100 = 0
```

Projekty, które nie określają jawnie tej opcji, używają wartości domyślnej. Ustaw jawnie `0`, jeśli projekt wymaga obsługi OpenGLES 2.0 lub WebGL 1.0.

#### GLSL ES Default Precision Float
`shader.glsl_es_default_precision_float` ustawia domyślny globalny kwalifikator precyzji dla wartości zmiennoprzecinkowych w shaderach GLSL ES po kompilacji krzyżowej. Prawidłowe wartości to `mediump` i `highp`; wartość domyślna to `mediump`.

#### GLSL ES Default Precision Int
`shader.glsl_es_default_precision_int` ustawia domyślny globalny kwalifikator precyzji dla wartości całkowitych w shaderach GLSL ES po kompilacji krzyżowej. Prawidłowe wartości to `mediump` i `highp`; wartość domyślna to `highp`.

---

### Input

#### Repeat Delay
Liczba sekund oczekiwania, zanim przytrzymane wejście zacznie się powtarzać.

#### Repeat Interval
Liczba sekund pomiędzy kolejnymi powtórzeniami przytrzymanego wejścia.

#### Gamepads
Odwołanie do pliku konfiguracji gamepadów mapującego sygnały gamepada na system operacyjny. Domyślnie `/builtins/input/default.gamepads`.

#### Gamepad Database
`input.gamepad_database` wybiera bazę mapowań gamepadów w formacie SDL (`.txt`). Wartość domyślna to `/builtins/input/gamecontrollerdb.txt`. Podczas budowania projektu jej mapowania są łączone z plikiem *Gamepads*.

#### Gamepad Deadzone
`input.gamepad_deadzone` ustawia martwą strefę stosowaną w czasie działania do mapowań z bazy gamepadów SDL. Wartość domyślna to `0.2`.

#### Game Binding
Odwołanie do pliku konfiguracji wejść mapującego sprzętowe wejścia na akcje. Domyślnie `/input/game.input_binding`.

#### Use Accelerometer
Zaznacz, aby silnik otrzymywał zdarzenia z akcelerometru w każdej klatce. Wyłączenie akcelerometru może przynieść pewne korzyści wydajnościowe.

---

### Resource

#### Http Cache
Po zaznaczeniu włącza pamięć podręczną HTTP, aby szybciej ładować przez sieć zasoby do silnika uruchomionego na urządzeniu.

#### Uri
Określa lokalizację danych builda projektu w formacie URI.

#### Max Resources
Maksymalna liczba zasobów, które można załadować jednocześnie.

#### Profile
`resource.profile` włącza pomiary czasu ładowania zasobów i logi poziomu INFO dla każdego zakończonego powodzeniem lub błędem ładowania. Domyślnie wyłączone (`0`). Włącz je (`1`) przed uruchomieniem gry, aby zmierzyć ładowanie przy starcie. Profiler zasobów pokazuje zachowane pomiary pierwszego ładowania aktualnie załadowanych zasobów; kliknij **Capture**, a następnie **Show load times**, aby je sprawdzić. Kolumny pomiarów i ich interpretację opisuje sekcja [Czasy ładowania zasobów](/manuals/profiling/#resource-loading-times).

---

### Network

#### Http Timeout
Limit czasu HTTP w sekundach. Ustaw `0`, aby wyłączyć limit czasu.

#### Http Thread Count
Liczba wątków roboczych używanych przez usługę HTTP.

#### Http Cache Enabled
Zaznacz, aby włączyć pamięć podręczną HTTP dla żądań sieciowych wykonywanych przez `http.request()`. Cache HTTP przechowuje odpowiedź skojarzoną z żądaniem i ponownie używa jej przy kolejnych żądaniach. Obsługiwane są nagłówki odpowiedzi `ETag` i `Cache-Control: max-age`.

#### SSL Certificates
Plik zawierający główne certyfikaty SSL używane przy weryfikacji łańcucha certyfikatów podczas handshake SSL.

---

### Collection

#### Max Instances
Maksymalna liczba instancji obiektów gry w kolekcji. Domyślnie `1024`. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Max Input Stack Entries
Maksymalna liczba obiektów gry na stosie wejścia.

---

### Sound

#### Gain
Globalne wzmocnienie dźwięku (głośność), `0`--`1`.

#### Use Linear Gain
Po włączeniu wzmocnienie jest liniowe. Po wyłączeniu używana jest krzywa wykładnicza.

#### Max Sound Data
Maksymalna liczba zasobów dźwiękowych, czyli unikalnych plików dźwiękowych dostępnych w czasie działania.

#### Max Sound Buffers
(Obecnie nieużywane) Maksymalna liczba jednoczesnych buforów dźwięku.

#### Max Sound Sources
(Obecnie nieużywane) Maksymalna liczba jednocześnie odtwarzanych dźwięków.

#### Max Sound Instances
Maksymalna liczba jednoczesnych instancji dźwięku, czyli rzeczywistych dźwięków odtwarzanych w tym samym momencie.

#### Max Component Count
Maksymalna liczba komponentów dźwięku w jednej kolekcji.

#### Sample Frame Count
Liczba próbek używanych przy każdej aktualizacji audio. 0 oznacza tryb automatyczny (1024 dla 48 kHz, 768 dla 44.1 kHz).

#### Use Thread
Po zaznaczeniu system dźwięku używa wątków do odtwarzania audio, aby zmniejszyć ryzyko zacięć, gdy główny wątek jest mocno obciążony.

#### Stream Enabled
Włącz [strumieniowanie dźwięku](/manuals/sound-streaming/), aby wczytywać dźwięk fragmentami z archiwum zasobów.

#### Stream Cache Size
Wspólna pamięć podręczna dźwięku ma domyślnie pojemność `2097152` bajtów. Pierwszy fragment każdego strumieniowanego dźwięku pozostaje w pamięci podręcznej. Zarezerwuj dodatkowe miejsce na fragmenty potrzebne podczas odtwarzania.

#### Stream Chunk Size
Liczba bajtów odczytywanych na fragment po wstępnym załadowaniu danych.

#### Stream Preload Size
Liczba bajtów wczytywanych z wyprzedzeniem dla każdego dźwięku w archiwum. Dźwięki mieszczące się w pierwszym fragmencie są wczytywane w całości.

---

### Sprite

#### Max Count
Maksymalna liczba sprite'ów w jednej kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Subpixels
Zaznacz, aby pozwolić sprite'om pojawiać się poza siatką pełnych pikseli.

---

### Tilemap

#### Max Count
Maksymalna liczba map kafelków w jednej kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Max Tile Count
Maksymalna liczba jednocześnie widocznych kafelków w jednej kolekcji.

---

### Spine

#### Max Count
Maksymalna liczba komponentów modelu Spine. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### Mesh

#### Max Count
Maksymalna liczba komponentów Mesh w jednej kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### Model

#### Max Count
Maksymalna liczba komponentów Model w jednej kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Split Meshes
Podziel siatki mające więcej niż 65536 wierzchołków na nowe siatki.

#### Max Bone Matrix Texture Width
Maksymalna szerokość tekstury macierzy kości. Używany jest tylko rozmiar potrzebny animacjom, zaokrąglany w górę do najbliższej potęgi dwójki.

#### Max Bone Matrix Texture Height
Maksymalna wysokość tekstury macierzy kości. Używany jest tylko rozmiar potrzebny animacjom, zaokrąglany w górę do najbliższej potęgi dwójki.

#### Max Morph Target Texture Width
`model.max_morph_target_texture_width` ustawia maksymalną szerokość w pikselach tekstury generowanej dla każdej siatki, zawierającej różnice położeń, normalnych i stycznych dla kształtów docelowych (morph targets). Wartość domyślna to `1024`.

#### Max Morph Target Texture Height
`model.max_morph_target_texture_height` ustawia maksymalną wysokość w pikselach tekstury generowanej dla każdej siatki, zawierającej różnice położeń, normalnych i stycznych dla kształtów docelowych (morph targets). Wartość domyślna to `1024`.

---

### Light

#### Max Count {#light-max-count}
`light.max_count` ustawia maksymalną liczbę komponentów światła (Light), domyślnie `64`. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### GUI

#### Max Count
Maksymalna liczba komponentów GUI. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Max Particle Count
Maksymalna liczba jednoczesnych cząsteczek w GUI.

#### Max Particlefx Count
`gui.max_particlefx_count` ustawia maksymalną liczbę węzłów efektów cząsteczkowych w jednej kolekcji. Wartość domyślna to `64`.

#### Max Animation Count
Maksymalna liczba aktywnych animacji w GUI.

#### Safe Area Mode
`gui.safe_area_mode` wybiera, które marginesy obszaru bezpiecznego wpływają na dostosowanie GUI:

- `none` (domyślne): ignoruj marginesy.
- `long`: stosuj lewy i prawy margines w orientacji poziomej oraz górny i dolny w orientacji pionowej.
- `short`: stosuj górny i dolny margines w orientacji poziomej oraz lewy i prawy w orientacji pionowej.
- `both`: stosuj wszystkie cztery marginesy.

Skrypt GUI może nadpisać tryb dla swojej sceny za pomocą [`gui.set_safe_area_mode()`](/ref/gui/#gui.set_safe_area_mode). Informacje o obsłudze na poszczególnych platformach i własnych układach znajdziesz we [wskazówkach dotyczących obszaru bezpiecznego](/manuals/porting-guidelines/#mobile-phones-and-notch-and-hole-punch-cameras).

---

### Label

#### Max Count
Maksymalna liczba etykiet. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Subpixels
Zaznacz, aby pozwolić etykietom pojawiać się poza siatką pełnych pikseli.

---

### Particle FX

#### Max Count
`particle_fx.max_count` ustawia maksymalną liczbę komponentów efektów cząsteczkowych, domyślnie `64`. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

#### Max Emitter Count
`particle_fx.max_emitter_count` ustawia maksymalną liczbę jednoczesnych emiterów efektów cząsteczkowych. Wartość domyślna to `64`.

#### Max Particle Count
Maksymalna liczba jednoczesnych cząsteczek. Ogranicza rozmiar bufora wierzchołków GPU, domyślnie do `1024` cząsteczek.

#### Max Particle Buffer Count
`particle_fx.max_particle_buffer_count` ustawia maksymalną liczbę cząsteczek przesyłanych jednorazowo do GPU. Ogranicza bufor CPU używany do generowania wierzchołków cząsteczek. Wartość domyślna to `1024`.

---

### Box2D

#### Velocity Iterations
Liczba iteracji prędkości dla solvera fizyki Box2D 2.2.

#### Position Iterations
Liczba iteracji pozycji dla solvera fizyki Box2D 2.2.

#### Sub Step Count
Liczba podkroków dla solvera fizyki Box2D 3.x.

#### Worker Count
Ustawienie `box2d.worker_count` określa liczbę wątków roboczych, które Defold uruchamia w tle dla każdego świata fizyki w Box2D 3.x.
Przy wartości domyślnej (`0`) symulacja działa w wątku wywołującym. Jeśli podasz wartość od `1` do `31`, silnik utworzy tyle wątków roboczych do wykonywania obliczeń wspólnie z wątkiem głównym. Defold kończy każdy krok symulacji, zanim wznowi logikę gry. Odczytuje to ustawienie tylko przy uruchomieniu, więc nie możesz go zmienić w trakcie gry. Na platformach bez obsługi wielowątkowości obliczenia wykonuje wątek wywołujący.

Listę obsługiwanych platform i wskazówki dotyczące wydajności znajdziesz w sekcji [Wątki robocze Box2D](/manuals/physics/#box2d-worker-threads).

---

### Box3D

#### Sub Step Count {#box3d-sub-step-count}

Ustawienie `box3d.sub_step_count` określa liczbę podkroków solvera na aktualizację fizyki Box3D. Wartość domyślna to `2`, a minimalna to `1`. Zwiększenie tej wartości może poprawić stabilność kontaktów kosztem dłuższego czasu pracy procesora. Ustawienia [Use Fixed Timestep](#use-fixed-timestep) i [Fixed Update Frequency](#fixed-update-frequency) określają, kiedy odbywają się aktualizacje fizyki.

#### Worker Count {#box3d-worker-count}

Ustawienie `box3d.worker_count` określa liczbę wątków roboczych działających w tle dla każdego świata Box3D, oprócz wątku wywołującego. Wartość domyślna to `0`, a zakres to `0`–`31`. Na platformach bez obsługi wątków roboczych solver działa w wątku wywołującym.

W przypadku HTML5 wybierz [wariant WebAssembly z obsługą wątków](/manuals/html5/#creating-html5-bundle) (`wasm_pthread-web`) i zarezerwuj z wyprzedzeniem wystarczającą liczbę wątków roboczych dla światów fizyki, które mogą działać jednocześnie.

---

### Collection proxy

#### Max Count
Maksymalna liczba pełnomocników kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### Collection factory

#### Max Count
Maksymalna liczba fabryk kolekcji. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### Factory

#### Max Count
Maksymalna liczba fabryk obiektów gry. Zobacz też informacje o [optymalizacji liczników maksymalnych komponentów](#component-max-count-optimizations).

---

### iOS

#### Use High Refresh Rate
`ios.use_high_refresh_rate` pozwala grze żądać częstotliwości odświeżania powyżej 60 Hz na obsługiwanych ekranach. Opcja jest domyślnie wyłączona. Silnik żąda wartości z [Display → Update Frequency](#update-frequency) lub maksymalnej częstotliwości ekranu, jeśli ustawiono `0`. Zobacz [wysoką częstotliwość odświeżania w iOS](/manuals/ios/#high-refresh-rates).

#### Home Indicator Mode
`ios.home_indicator_mode` steruje gestami systemowymi przy krawędziach ekranu i tym, czy gra żąda automatycznego ukrywania wskaźnika Home Indicator.

| Wartość | Gesty systemowe | Żądanie automatycznego ukrywania |
|-------|-----------------|--------------------------|
| `deferred` (domyślne) | Chroni wszystkie krawędzie ekranu, odraczając gesty systemowe. Powrót do ekranu początkowego wymaga dwóch przesunięć. | Nie |
| `system` | Używa zwykłych gestów systemowych, pozwalając wrócić do ekranu początkowego jednym przesunięciem. | Nie |
| `auto_hide` | Używa zwykłych gestów systemowych, pozwalając wrócić do ekranu początkowego jednym przesunięciem. | Tak |

To iOS steruje rzeczywistą widocznością wskaźnika. Automatyczne ukrywanie jest żądaniem; w iOS 26 i nowszych system może ukrywać wskaźnik zarówno w trybie `system`, jak i `auto_hide`. Przykład konfiguracji znajdziesz w sekcji [Zachowanie wskaźnika Home Indicator](/manuals/ios/#home-indicator-behavior).

#### App Icon 57x57--180x180
Plik obrazu .png używany jako ikona aplikacji dla podanych wymiarów `W` &times; `H`.

#### Launch Screen
Plik storyboard .storyboard. Więcej informacji o tworzeniu storyboardu znajdziesz w [instrukcji iOS](/manuals/ios/#creating-a-storyboard).

#### Icons Asset
Plik zasobu ikon .car zawierający ikony aplikacji.

#### Prerendered Icons
(iOS 6 i starsze) Zaznacz, jeśli ikony są prerenderowane. Gdy to pole nie jest zaznaczone, ikony zostaną automatycznie wzbogacone o błyszczący efekt.

#### Bundle Identifier
Identyfikator bundla pozwalający iOS rozpoznawać aktualizacje aplikacji. Musi być zarejestrowany w Apple i unikalny dla aplikacji. Nie można używać tego samego identyfikatora dla aplikacji iOS i macOS. Musi składać się z co najmniej dwóch segmentów oddzielonych kropką. Każdy segment musi zaczynać się literą i może zawierać tylko litery alfanumeryczne, znak podkreślenia lub myślnik (-). Zobacz [`CFBundleIdentifier`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430).

#### Bundle Name
Krótka nazwa bundla, maksymalnie 15 znaków. Zobacz [`CFBundleName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430).

#### Bundle Version
Wersja bundla zapisana jako liczba albo x.y.z. Zobacz [`CFBundleVersion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430).

#### Info.plist
Podczas tworzenia paczki aplikacji [własny plik `Info.plist`](/manuals/ios/#custom-infoplist-and-local-target-discovery) zastępuje `/builtins/manifests/ios/Info.plist`. Własne pliki aktualizuj ręcznie. Usuń komentarze XML lub przekształć je w komentarze Mustache.

#### Privacy Manifest
Apple Privacy Manifest dla aplikacji. Domyślna wartość pola to `/builtins/manifests/ios/PrivacyInfo.xcprivacy`.

#### Custom Entitlements
Jeśli ustawiono, uprawnienia z dostarczonego profilu provisioning (`.entitlements`, `.xcent`, `.plist`) zostaną połączone z uprawnieniami z profilu provisioning podanego podczas bundlowania aplikacji.

#### Default Language
Język używany, jeśli aplikacja nie zawiera preferowanego języka użytkownika na liście `Localizations`. Zobacz [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430). Użyj dwuliterowego standardu ISO 639-1, jeśli preferowany język jest tam dostępny, w przeciwnym razie trzy-literowego ISO 639-2.

#### Localizations
Pole zawierające oddzielone przecinkami ciągi identyfikujące nazwę języka lub oznaczenie ISO dla obsługiwanych lokalizacji. Zobacz [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552).

---

### Android

#### App Icon 36x36--192x192
Plik obrazu .png używany jako ikona aplikacji dla podanych wymiarów `W` &times; `H`.

#### Push Icon Small--LargeXxxhdpi
Pliki obrazów .png używane jako własne ikony powiadomień push na Androidzie. Ikony będą automatycznie używane zarówno dla powiadomień lokalnych, jak i zdalnych. Jeśli nie są ustawione, domyślnie używana będzie ikona aplikacji.

#### Push Field Title
Określa, które pole JSON z payloadu ma zostać użyte jako tytuł powiadomienia. Jeśli pole jest puste, jako tytuł używana jest nazwa aplikacji.

#### Push Field Text
Określa, które pole JSON z payloadu ma zostać użyte jako treść powiadomienia. Jeśli pole jest puste, używana jest wartość z pola `alert`, tak jak na iOS.

#### Version Code
Całkowita wartość liczbowa oznaczająca wersję aplikacji. Należy ją zwiększać przy każdej kolejnej aktualizacji.

#### Minimum SDK Version
Minimalny poziom API wymagany do uruchomienia aplikacji (`android:minSdkVersion`).

#### Target SDK Version
Poziom API, na który aplikacja jest targetowana (`android:targetSdkVersion`).

#### Package
Identyfikator pakietu. Musi składać się z co najmniej dwóch segmentów oddzielonych kropką. Każdy segment musi zaczynać się literą i może zawierać tylko litery alfanumeryczne oraz znak podkreślenia.

#### GCM Sender Id
Google Cloud Messaging Sender Id. Ustaw tutaj ciąg znaków przypisany przez Google, aby włączyć powiadomienia push.

#### FCM Application Id
Identyfikator aplikacji Firebase Cloud Messaging.

#### Manifest
Jeśli ustawiono, podczas bundlowania zostanie użyty wskazany plik Android Manifest XML. Niestandardowy manifest zastępuje wbudowany manifest bazowy Defold. Fragmenty manifestów natywnych rozszerzeń nadal są z nim scalane, ale późniejsze zmiany wbudowanego manifestu bazowego nie są dziedziczone automatycznie, dlatego podczas aktualizacji porównuj niestandardowe manifesty z bieżącym wbudowanym manifestem. W przypadku gier ustaw `android:appCategory="game"` w elemencie `<application>`. W przypadku aplikacji innych niż gry ustaw `android:appCategory` tylko wtedy, gdy jedna z [kategorii aplikacji zdefiniowanych przez Android](https://developer.android.com/guide/topics/manifest/application-element#appCategory) trafnie opisuje aplikację.

#### Iap Provider
Określa, którego sklepu używać. Poprawne wartości to `Amazon` i `GooglePlay`. Więcej informacji znajdziesz w [extension-iap](/extension-iap/).

#### Input Method
Określa metodę pobierania wejścia z klawiatury na urządzeniach z Androidem. Poprawne wartości to `KeyEvent` (stara metoda) oraz `HiddenInputField` (nowa).

#### Immersive Mode
Po włączeniu ukrywa pasek nawigacji i pasek stanu oraz pozwala aplikacji przechwytywać wszystkie zdarzenia dotyku na ekranie.

#### Display Cutout
Pozwala rozszerzyć obraz na obszar wycięcia ekranu.

#### Debuggable
Określa, czy aplikację można debugować narzędziami takimi jak [GAPID](https://github.com/google/gapid) albo [Android Studio](https://developer.android.com/studio/profile/android-profiler). Ustawia flagę `android:debuggable` w Android Manifest. Zobacz [oficjalną dokumentację](https://developer.android.com/guide/topics/manifest/application-element#debug).

#### R8 Keep Rules
`android.r8_keep_rules` wybiera plik `.keep`, aby włączyć usuwanie nieużywanego kodu, optymalizację i zaciemnianie nazw Java przez R8 podczas budowania dla Androida. Pozostaw pole puste, aby używać D8 bez usuwania kodu.

Przy użyciu zgodnego serwera budowania Extender usuwa to również nieużywane zasoby Androida. Zasoby wczytywane dynamicznie mogą wymagać osobnych [reguł zachowywania w formacie XML](/manuals/android/#keeping-android-resources).

Wybierz `/builtins/manifests/android/dmengine.keep`, aby bezpośrednio użyć domyślnych reguł silnika Defold. Rozszerzenia dostarczają własne [reguły zachowywania klas](/manuals/extensions/#r8-keep-rules-for-android), które są łączone z tym plikiem.

Skopiuj wbudowany plik do projektu tylko wtedy, gdy musisz dodać reguły specyficzne dla projektu. Zachowaj w kopii reguły wbudowane: wybranie własnego pliku zastępuje kompletny zestaw reguł projektu.

Włączanie R8 i zachowywanie mapowania zaciemnionych nazw razem z pakietem wydania opisano w [instrukcji Androida](/manuals/android/#shrinking-java-code-with-r8).

#### Extract Native Libraries
Określa, czy instalator pakietu ma rozpakowywać biblioteki natywne z APK do systemu plików. Jeśli ustawisz `false`, biblioteki będą przechowywane nieskompresowane wewnątrz APK. APK może być wtedy większy, ale aplikacja będzie ładować się szybciej, bo biblioteki będą ładowane bezpośrednio z APK w czasie działania. To ustawienie ustawia flagę `android:extractNativeLibs` w Android Manifest. Zobacz [oficjalną dokumentację](https://developer.android.com/guide/topics/manifest/application-element#extractNativeLibs).

---

### macOS

#### App Icon
Plik ikony bundla .icns używany jako ikona aplikacji w macOS.

#### Info.plist
Jeśli ustawiono, podczas bundlowania zostanie użyty wskazany plik info.plist.

#### Privacy Manifest
Apple Privacy Manifest dla aplikacji. Domyślna wartość pola to `/builtins/manifests/osx/PrivacyInfo.xcprivacy`.

#### Custom entitlements {#osx-entitlements}
W polu `osx.entitlements` wybierz listę właściwości XML (`.entitlements`, `.xcent` lub `.plist`), aby dodać lub zastąpić uprawnienia przy podpisywaniu wybranego wariantu kompilacji. Pozostaw pole puste, aby zachować ustawienia domyślne.

#### Bundle Identifier
Identyfikator bundla pozwalający macOS rozpoznawać aktualizacje aplikacji. Musi być zarejestrowany w Apple i unikalny dla aplikacji. Nie można używać tego samego identyfikatora dla aplikacji iOS i macOS. Musi składać się z co najmniej dwóch segmentów oddzielonych kropką. Każdy segment musi zaczynać się literą i może zawierać tylko litery alfanumeryczne, znak podkreślenia lub myślnik (-).

#### Bundle Name {#osx-bundle-name}
`osx.bundle_name` określa krótką nazwę bundla (`CFBundleName`), ograniczoną do 15 znaków.

#### Bundle Version {#osx-bundle-version}
`osx.bundle_version` określa numer builda (`CFBundleVersion`), zapisany jako liczba albo `x.y.z`. Wartość domyślna to `1`.

#### Default Language
Język używany, jeśli aplikacja nie zawiera preferowanego języka użytkownika na liście `Localizations`. Zobacz [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430). Użyj dwuliterowego standardu ISO 639-1, jeśli preferowany język jest tam dostępny, w przeciwnym razie trzy-literowego ISO 639-2.

#### Localizations
Pole zawierające oddzielone przecinkami ciągi identyfikujące nazwę języka lub oznaczenie ISO dla obsługiwanych lokalizacji. Zobacz [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552).

---

### Windows

#### App Icon
Plik obrazu .ico używany jako ikona aplikacji w Windows. Więcej informacji o tworzeniu plików .ico znajdziesz w [instrukcji Windows](/manuals/windows).

---

### HTML5

Więcej informacji o wielu z tych opcji znajdziesz w [instrukcji platformy HTML5](/manuals/html5/).

#### Heap Size
Rozmiar sterty w megabajtach używanej przez Emscripten.

#### .html Shell
Podczas bundlowania używaj wskazanego szablonu HTML. Domyślnie `/builtins/manifests/web/engine_template.html`.

#### Custom .css
Podczas bundlowania używaj wskazanego pliku motywu CSS. Domyślnie `/builtins/manifests/web/light_theme.css`.

#### Splash Image
Jeśli ustawiono, podczas bundlowania użyj wskazanego obrazu startowego zamiast logo Defold.

#### Archive Location Prefix
Podczas bundlowania dla HTML5 dane gry są dzielone na jeden lub więcej plików archiwum. Gdy silnik uruchamia grę, pliki te są wczytywane do pamięci. To ustawienie określa lokalizację tych danych.

#### Archive Location Suffix
Sufiks dodawany do plików archiwum. Przydaje się na przykład do wymuszania pobierania niebuforowanej zawartości z CDN, jak `?version2`.

#### Engine Arguments
Lista argumentów przekazywanych do silnika.

#### Wasm Streaming
Włącza streaming pliku wasm. Jest szybszy i zużywa mniej pamięci, ale wymaga typu MIME `application/wasm`.

#### Show Fullscreen Button
Włącza przycisk Fullscreen w pliku `index.html`.

#### Show Made With Defold
Włącza link Made With Defold w pliku `index.html`.

#### Show Console Banner
Po włączeniu ta opcja wypisuje informacje o silniku i jego wersji w konsoli przeglądarki za pomocą `console.log()` podczas startu silnika.

#### Scale Mode
Określa metodę skalowania kanwy gry.

#### Min Pixel Ratio
`html5.min_pixel_ratio` ustawia minimalną liczbę pikseli renderowania canvasu na piksel CSS przy włączonym [High Dpi](#high-dpi). Domyślna wartość `0` wyłącza dolną granicę. Obsługiwane są dodatnie wartości ułamkowe, również poniżej `1`.

#### Max Pixel Ratio
`html5.max_pixel_ratio` ustawia maksymalną liczbę pikseli renderowania canvasu na piksel CSS przy włączonym [High Dpi](#high-dpi). Domyślna wartość `0` wyłącza górną granicę. Obsługiwane są dodatnie wartości ułamkowe, również poniżej `1`.

Oba limity muszą być skończonymi, nieujemnymi liczbami. Gdy obie granice są włączone, minimum nie może przekraczać maksimum. Przy wyłączonym *High Dpi* współczynnik wynosi `1` i żadna granica nie jest stosowana. Limity wpływają na rozdzielczość renderowania, zachowując rozmiar wyświetlania canvasu w CSS. Przykład konfiguracji zawiera sekcja [Limity współczynnika pikseli](/manuals/html5/#pixel-ratio-limits).

#### Retry Count
Liczba ponowień po nieudanym pobraniu podczas uruchamiania, obejmująca błędy sieci, nieprawidłowe statusy HTTP oraz niezgodności rozmiaru pliku JavaScript lub WebAssembly silnika. Początkowe żądanie jest liczone osobno. Weryfikacja plików archiwum ma własny limit ponowień; zobacz [weryfikację pobierania](/manuals/html5/#download-verification) i `Retry Time`.

#### Retry Time
Liczba sekund oczekiwania między kolejnymi próbami pobrania pliku po nieudanym pobraniu. Zobacz także `Retry Count`.

#### Verify Downloaded File Size
`html5.verify_downloaded_file_size` sprawdza rozmiary pobranych plików silnika i archiwum względem oczekiwanych wartości. Domyślnie włączone (`true`). Ustaw `false` tylko wtedy, gdy serwer, proxy lub CDN celowo przekształca pliki i zmienia ich rozmiary. Nieudana weryfikacja powoduje ponowienia pobierania, zanim uruchomienie zakończy się błędem. Limity ponowień różnią się dla pobierania silnika i weryfikacji plików archiwum; zobacz [weryfikację pobierania](/manuals/html5/#download-verification).

#### Transparent Graphics Context
Zaznacz, jeśli kontekst grafiki ma mieć przezroczyste tło.

---

### IAP

#### Auto Finish Transactions
Zaznacz, aby automatycznie finalizować transakcje IAP. Jeśli pole jest odznaczone, po udanej transakcji trzeba jawnie wywołać `iap.finish()`.

---

### Live update

#### Enabled {#liveupdate-enabled}
`liveupdate.enabled` włącza system Live Update w czasie działania gry. Domyślnie jest włączony. Spakuj zawartość za pomocą [manifestów archiwów](/manuals/archive-manifest/), a następnie pobierz i zamontuj ją za pomocą [skryptów Live Update](/manuals/live-update-scripting/).

#### Settings
Ustawienie przestarzałe. `liveupdate.settings` wskazuje starszy zasób ustawień dla zawartości wybranej za pomocą właściwości **Exclude** pełnomocników kolekcji. Aby skonfigurować pakiety, użyj [Archive → Manifest](#archive-manifest). Jawne wybranie zarówno `liveupdate.settings`, jak i `archive.manifest` jest błędem.

---

### Native extension

#### _App Manifest_
Jeśli ustawiono, użyj manifestu aplikacji do dostosowania builda silnika. Pozwala to usunąć nieużywane części silnika i zmniejszyć rozmiar końcowego pliku binarnego. Jak wykluczać nieużywane funkcje opisano w [instrukcji Application Manifest](/manuals/app-manifest).

---

### Debugger

Te ustawienia sterują [połączeniami debuggera](/manuals/debugging-game-logic/#native-dap-connections) w natywnych buildach debug i headless. Buildy release i webowe nie obsługują dołączania debuggera. Dodaj ustawienia, edytując *game.project* jako tekst, albo użyj [nadpisań konfiguracji przy starcie silnika](#setting-config-values-on-engine-startup). Nie są widoczne w formularzu ustawień projektu. Edytor automatycznie konfiguruje połączenie przy użyciu <kbd>Debug ▸ Start/Attach</kbd>.

Na przykład, aby uruchomić lokalne nasłuchiwanie i zaczekać na skonfigurowanie punktów przerwania przez klienta przed wykonaniem skryptów startowych:

```ini
[debugger]
enabled = 1
address = 127.0.0.1
port = 8172
wait = 1
```

#### Enabled {#debugger-enabled}
`debugger.enabled` uruchamia nasłuchiwanie podczas startu silnika przy wartości `1`. Domyślnie wyłączone (`0`). Działająca gra może też uruchomić nasłuchiwanie przez [`debugger.start()`](/manuals/debugging-game-logic/#enabling-the-listener-while-running).

#### Address {#debugger-address}
`debugger.address` to adres IPv4 przyjmujący połączenia. Domyślne `127.0.0.1` przyjmuje tylko połączenia lokalne. Dla [połączeń zdalnych](/manuals/debugging-game-logic/#remote-targets) użyj adresu interfejsu urządzenia lub `0.0.0.0`.

#### Port {#debugger-port}
`debugger.port` to port nasłuchiwania TCP z zakresu `0`–`65535`. Wartość domyślna to `8172`. Ustaw `0`, aby wybrać dostępny port, który silnik zgłosi w logu.

#### Wait {#debugger-wait}
`debugger.wait` powoduje, że przed wykonaniem skryptów startowych silnik czeka na zakończenie konfiguracji sesji debugowania przez klienta, w tym punktów przerwania. Domyślnie wyłączone (`0`). Ustaw `1` razem z `debugger.enabled=1`, aby debugować kod startowy. Późniejsze uruchomienie nasłuchiwania przez `debugger.start()` nie czeka ani nie zatrzymuje gry. Zobacz [przewodnik uruchamiania i dołączania](/manuals/debugging-game-logic/#native-dap-connections).

---

### Profiler

Ustawienie **Profiler** w manifeście aplikacji określa, czy kod profilera jest dołączany do buildów debug i release. Poniższe ustawienia sterują zachowaniem kodu profilera obecnego w wybranym buildzie. Szczegóły znajdziesz w [instrukcji profilowania](/manuals/profiling/).

#### Enabled
Włącza profiler w grze.

#### Track Cpu
Próbkowanie użycia CPU jest domyślnie włączone w buildach debug. Włącz to ustawienie, jeśli próbkowanie CPU jest również potrzebne w buildzie release, który zawiera obsługę profilera dołączoną przez manifest aplikacji.

#### Track Detailed Memory
`profiler.track_detailed_memory` włącza szczegółowe próbkowanie pamięci w profilerze. Domyślnie wyłączone. Na HTML5 może powodować duży narzut wydajnościowy.

#### Sleep Between Server Updates
Liczba milisekund uśpienia pomiędzy aktualizacjami serwera.

#### Performance Timeline Enabled
Włącza przeglądarkową oś czasu wydajności. Dotyczy tylko HTML5.

#### Max Sample Count
`profiler.max_sample_count` to maksymalna liczba próbek profilera rejestrowanych dla każdego wątku w jednej klatce. Wartość domyślna to `4096`, a minimalna `128`. Zwiększ ją tylko wtedy, gdy prawidłowy profil przekracza limit; najpierw sprawdź kod profilowania rozszerzeń natywnych pod kątem niedopasowanych wywołań rozpoczęcia i zakończenia zakresu.

---

## Ustawianie wartości konfiguracji podczas uruchamiania silnika {#setting-config-values-on-engine-startup}

Podczas uruchamiania silnika można przekazać z linii poleceń wartości konfiguracji, które nadpiszą ustawienia z *game.project*:

```bash
# Specify a bootstrap collection
$ dmengine --config=bootstrap.main_collection=/my.collectionc

# Set two custom config values
$ dmengine --config=test.my_value=4711 --config=test2.my_value2=foobar
```

Własne wartości, tak samo jak każdą inną wartość konfiguracyjną, można odczytywać za pomocą odpowiedniej funkcji opisanej w sekcji [Dostęp w czasie działania](#runtime-access):

```lua
local my_value = sys.get_config_number("test.my_value")
local my_value2 = sys.get_config_string("test.my_value2")
local my_flag = sys.get_config_boolean("test.my_flag", false)
```

:[Optymalizacje liczników maksymalnych komponentów](../shared/component-max-count-optimizations.md)

## Własne ustawienia projektu

Można definiować własne ustawienia dla głównego projektu albo dla [native extension](/manuals/extensions/). Własne ustawienia dla głównego projektu należy zdefiniować w pliku `game.properties` w katalogu głównym projektu. Pliki o nazwie `ext.properties` są wykrywane w dowolnym miejscu projektu oraz w pobranych zależnościach bibliotecznych; nie wymagają sąsiadującego pliku `ext.manifest`. Wszystkie wykryte metadane rozszerzeń są łączone, po czym stosowany jest główny plik `game.properties`, który może je nadpisać.

Plik ustawień używa tego samego formatu INI co *game.project*, a atrybuty właściwości zapisuje się notacją z kropką i sufiksem:

```
[my_category]
my_property.private = 1
...
```

Domyślny plik meta, który jest zawsze stosowany, jest dostępny [tutaj](https://github.com/defold/defold/blob/dev/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/meta.properties).

Obecnie dostępne są następujące atrybuty:

```
[my_extension]
// `type` - used for the value string parsing
my_property.type = string // one of the following values: bool, string, number, integer, string_array, resource

// `help` - displayed as a help tooltip in the editor
my_property.help = string

// `default` - value used as default if user didn't set value manually
my_property.default = string

// `private` - private value used during the bundle process but will be removed from the bundle itself
my_property.private = 1 // boolean value 1 or 0

// `label` - editor input label
my_property.label = My Awesome Property

// `minimum` and/or `maximum` - valid range for numeric properties, validated in the editor UI
my_property.minimum = 0
my_property.maximum = 255

// `options` - drop-down choices for the editor UI, comma-separated value[:label] pairs
my_property.options = android: Android, ios: iOS

// `resource` type only:
my_property.filter = jpg,png // allowed file extensions for resource selector dialog
my_property.preserve-extension = 1 // use original resource extension instead of a built one

// deprecation
my_property.deprecated = 1 // mark property as deprecated
my_property.severity-default = warning // if deprecated property is specified, but set to a default value
my_property.severity-override = error  // if deprecated property is specified and set to a non-default value

```
Dodatkowo na kategorii ustawień można ustawić następujące atrybuty:
```
[my_extension]
// `group` - game.project category group, e.g. Main, Platforms, Components, Runtime, Distribution
group = Runtime
// `title` - displayed category title
title = My Awesome Extension
// `help` - displayed category help
help = Settings for My Awesome Extension
```

Zarówno Bob, jak i edytor odczytują te pliki metadanych. Edytor używa ich do tworzenia odpowiednich pól, opcji, walidacji i podpowiedzi w widoku *game.project*.
