---
title: Tworzenie gier dla platformy HTML5 w Defold
brief: Ta instrukcja opisuje proces tworzenia gry HTML5 oraz znane problemy i ograniczenia.
---

# Tworzenie gier HTML5

Defold obsługuje budowanie gier dla platformy HTML5 przez zwykłe menu bundlowania, tak samo jak dla innych platform. Dodatkowo wynikowa gra jest osadzana na zwykłej stronie HTML, którą można stylować za pomocą prostego systemu szablonów.

Plik *game.project* zawiera ustawienia specyficzne dla HTML5:

![Ustawienia projektu](images/html5/html5_project_settings.png)

## Rozmiar sterty {#heap-size}

Wsparcie dla HTML5 w Defold opiera się na Emscripten (zob. http://en.wikipedia.org/wiki/Emscripten). W skrócie tworzy on odizolowany obszar pamięci dla sterty, w którym działa aplikacja. Domyślnie silnik przydziela sporą ilość pamięci (256 MB). Powinno to być więcej niż wystarczające dla typowej gry. W ramach optymalizacji możesz zdecydować się na mniejszą wartość. Aby to zrobić, wykonaj następujące kroki:

1. Ustaw *heap_size* na wybraną wartość. Powinna być wyrażona w megabajtach.
2. Utwórz pakiet HTML5 (zobacz poniżej).

## Testowanie builda HTML5

Do testowania builda HTML5 potrzebny jest serwer HTTP. Defold utworzy taki serwer za ciebie, jeśli wybierzesz <kbd>Project ▸ Build HTML5</kbd>.

![Build HTML5](images/html5/html5_build_launch.png)

Jeśli chcesz przetestować swój pakiet, po prostu wgraj go na zdalny serwer HTTP albo utwórz lokalny serwer, na przykład używając Pythona w folderze pakietu.
Python 2:

```sh
python -m SimpleHTTPServer
```

Python 3:

```sh
python -m http.server
```

lub

```sh
python3 -m http.server
```

::: important
Nie możesz przetestować pakietu HTML5, otwierając pliku `index.html` w przeglądarce. Wymaga to serwera HTTP.
:::

::: important
Jeśli w konsoli zobaczysz błąd `"wasm streaming compile failed: TypeError: Failed to execute ‘compile’ on ‘WebAssembly’: Incorrect response MIME type. Expected ‘application/wasm’."`, upewnij się, że twój serwer używa typu MIME `application/wasm` dla plików `.wasm`.
:::

## Tworzenie pakietu HTML5 {#creating-html5-bundle}

Tworzenie zawartości HTML5 w Defold jest proste i odbywa się tak samo jak dla wszystkich innych obsługiwanych platform: wybierz z menu <kbd>Project ▸ Bundle... ▸ HTML5 Application...</kbd>.

![Utwórz pakiet HTML5](images/html5/html5_bundle.png)

Pakiety HTML5 obsługują dwie architektury WebAssembly:

* `wasm-web` - zwykły, jednowątkowy silnik WebAssembly.
* `wasm_pthread-web` - silnik WebAssembly, który może korzystać z wątków.

Możesz dołączyć jedną z tych architektur albo obie. Gdy dołączone są obie, loader wybiera `wasm_pthread-web`, jeśli przeglądarka i środowisko hostingu go obsługują, a w przeciwnym razie używa `wasm-web`. Kanoniczne nazwy celów znajdziesz w [instrukcji Boba](/manuals/bob/#usage).

::: important
Silnik wielowątkowy wymaga `SharedArrayBuffer` na bezpiecznej stronie z [izolacją między źródłami](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated). Udostępniaj pakiet przez HTTPS (lub localhost) i skonfiguruj serwer z odpowiednimi nagłówkami izolacji między źródłami, zazwyczaj:

```txt
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Zasoby z innych źródeł wczytywane przez stronę również muszą używać zgodnych nagłówków CORS lub Cross-Origin-Resource-Policy. Pakiet zawierający wyłącznie `wasm_pthread-web` nie uruchomi się, gdy te wymagania nie są spełnione; dołącz `wasm-web` jako rozwiązanie zapasowe, jeśli gra może być hostowana w witrynie bez obsługi izolacji między źródłami.
:::

Pakiety HTML5 silnika Defold wymagają nowoczesnej przeglądarki z obsługą WebAssembly. Internet Explorer 11 nie jest obsługiwany.

Po kliknięciu przycisku <kbd>Create bundle</kbd> zostaniesz poproszony o wybranie folderu, w którym ma zostać utworzona aplikacja. Po zakończeniu eksportu znajdziesz wszystkie pliki potrzebne do uruchomienia aplikacji.

## Wersja kontekstu WebGL {#webgl-context-version}

Wybierz żądany kontekst graficzny za pomocą [`graphics.webgl_version_hint`](/manuals/project-settings/#webgl-version-hint). Domyślnie jest to WebGL 2; wybierz WebGL 1, aby testować lub obsługiwać ten kontekst w przeglądarkach obsługujących obie wersje.

Od wersji Defold 1.14.1 shadery WebGL 1 są domyślnie wykluczone. Wyłącz [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20), aby je dołączyć, zarówno przy bezpośrednim żądaniu WebGL 1, jak i przy dopuszczeniu przełączenia z WebGL 2. Aby jawnie zażądać WebGL 1, ustaw obie opcje w *game.project*:

```ini
[graphics]
webgl_version_hint = 1

[shader]
exclude_gles_sm100 = 0
```

## Limity współczynnika pikseli {#pixel-ratio-limits}

`html5.min_pixel_ratio` i `html5.max_pixel_ratio` określają, ile pikseli renderowania canvasu przypada na piksel CSS. Rozmiar canvasu w CSS określa rozmiar gry na stronie, a rozdzielczość renderowania określa liczbę pikseli rysowanych przez silnik.

Włącz *High Dpi* w sekcji *Display* pliku *game.project*, aby używać tych limitów. Współczynnik pikseli urządzenia zgłaszany przez przeglądarkę jest wtedy ograniczany do włączonych granic. Oba limity mają domyślną wartość `0`, która wyłącza daną granicę. Wartości muszą być skończone i nieujemne; jeśli obie są dodatnie, minimum nie może przekraczać maksimum.

Na przykład ogranicz współczynnik do `1.5`, aby zmniejszyć rozdzielczość renderowania na ekranach o dużej gęstości pikseli:

```ini
[display]
high_dpi = 1

[html5]
min_pixel_ratio = 0
max_pixel_ratio = 1.5
```

W przeglądarce zgłaszającej współczynnik pikseli urządzenia `3` canvas wyświetlany w rozmiarze 800 × 600 pikseli CSS będzie z tą konfiguracją renderowany w rozdzielczości 1200 × 900 pikseli. Jego rozmiar na stronie pozostanie niezmieniony. Przy współczynniku przeglądarki `1` ten sam canvas nadal renderuje w rozdzielczości 800 × 600, ponieważ limit maksymalny nie podwyższa współczynnika.

Obsługiwane są też współczynniki ułamkowe poniżej `1`: na przykład maksimum `0.75` renderuje mniej pikseli niż rozmiar wyświetlania CSS. Minimum większe niż współczynnik pikseli urządzenia zwiększa rozdzielczość renderowania w celu supersamplingu. Limity dotyczą wszystkich czterech opcji *Scale Mode*, zachowując ich układ CSS.

Przy wyłączonym *High Dpi* współczynnik pozostaje równy `1`, niezależnie od limitów. W HTML5 [`window.get_display_scale()`](/ref/window/#window.get_display_scale) zwraca efektywny współczynnik renderowania po zastosowaniu ustawienia High DPI i limitów.

## Weryfikacja pobierania {#download-verification}

Program ładujący ponownie wykorzystuje lokalnie zapisany plik archiwum tylko wtedy, gdy jego skrót SHA-1 odpowiada skrótowi z paczki aplikacji. Jeśli paczka nie zawiera skrótu dla danego pliku, pobiera go ponownie.

Moduł ładujący HTML5 domyślnie sprawdza rozmiary pobranych plików silnika i archiwum. Nieudana weryfikacja powoduje ponowienie pobierania, zanim moduł zgłosi błąd:

* Błędy sieci, nieprawidłowe statusy HTTP oraz niezgodności rozmiaru podczas pobierania plików JavaScript lub WebAssembly silnika korzystają z limitu ponowień `html5.retry_count`.
* Weryfikacja plików archiwum ma własny limit ponowień w przypadku niezgodności rozmiaru lub SHA-1. Każde ponowienie weryfikacji ponownie pobiera części pliku, a dla każdego pobrania dostępne są zwykłe ponowienia po błędach sieci.

Ustawienie `html5.retry_time` określa opóźnienie między ponowieniami w obu przypadkach.

Jeśli serwer, proxy lub CDN celowo przekształca udostępniane pliki i zmienia ich rozmiary, wyłącz weryfikację rozmiaru w pliku *game.project*:

```ini
[html5]
verify_downloaded_file_size = 0
```

Wyłączenie **Verify Downloaded File Size** pozostawia włączoną weryfikację SHA-1, jeśli została dołączona do pakietu. Zobacz [ustawienia projektu HTML5](/manuals/project-settings/#verify-downloaded-file-size).

## Znane problemy i ograniczenia

* Szybkie przeładowanie (Hot Reload) - szybkie przeładowanie nie działa w buildach HTML5. Aplikacje Defold muszą uruchamiać własny niewielki serwer WWW, aby odbierać aktualizacje z edytora, a nie jest to możliwe w buildzie HTML5.
* Chrome
  * Powolne buildy debug (Slow debug builds) - w buildach debug HTML5 sprawdzamy wszystkie wywołania grafiki WebGL, aby wykrywać błędy. Niestety podczas testowania w Chrome jest to bardzo powolne. Można to wyłączyć, ustawiając pole *`Engine Arguments`* w *game.project* na `--verify-graphics-calls=false`.
* Obsługa gamepadów (Gamepad support) - [dokumentacja gamepadów](/manuals/input-gamepads/#gamepads-in-html5) zawiera szczególne uwagi i kroki, które mogą być potrzebne w HTML5.

## Dostosowywanie pakietu HTML5

Podczas generowania wersji HTML5 swojej gry Defold udostępnia domyślną stronę WWW. Odwołuje się ona do zasobów stylów i skryptów, które określają sposób prezentacji gry.

Za każdym razem, gdy aplikacja jest eksportowana, ta zawartość jest tworzona od nowa. Jeśli chcesz dostosować którykolwiek z tych elementów, musisz zmodyfikować ustawienia projektu. W tym celu otwórz *game.project* w edytorze Defold i przewiń do sekcji *html5*:

![Sekcja HTML5](images/html5/html5_section.png)

Więcej informacji o każdej opcji znajdziesz w [instrukcji ustawień projektu](/manuals/project-settings/#html5).

::: important
Nie możesz modyfikować plików domyślnego szablonu html/css w folderze `builtins`. Aby wprowadzić swoje zmiany, skopiuj potrzebny plik z `builtins` i ustaw ten plik w *game.project*.
:::

::: important
Canvas nie powinien mieć żadnej ramki ani odstępów wewnętrznych. Jeśli je dodasz, współrzędne wejścia myszy będą nieprawidłowe.
:::

W *game.project* można wyłączyć przycisk `Fullscreen` i link `Made with Defold`.
Defold udostępnia ciemny i jasny motyw dla `index.html`. Jasny motyw jest ustawiony domyślnie, ale można go zmienić, modyfikując plik `Custom CSS`. W polu `Scale Mode` dostępne są także cztery predefiniowane tryby skalowania.

::: important
Gdy *High Dpi* jest włączone w sekcji *Display* pliku *game.project*, wszystkie tryby skalowania używają efektywnego współczynnika pikseli, uwzględniającego [limity współczynnika pikseli](#pixel-ratio-limits), do określenia rozmiaru bufora renderowania canvasu.
:::

### Downscale Fit i Fit

W trybie `Fit` rozmiar canvasu zostanie zmieniony tak, aby cały obszar gry był widoczny na ekranie przy zachowaniu oryginalnych proporcji. Jedyna różnica w `Downscale Fit` polega na tym, że rozmiar jest zmieniany tylko wtedy, gdy wewnętrzny rozmiar strony WWW jest mniejszy od oryginalnego canvasu gry, ale nie następuje powiększanie, gdy strona WWW jest większa od oryginalnego canvasu gry.

![Sekcja HTML5](images/html5/html5_fit.png)

### Stretch

W trybie `Stretch` rozmiar canvasu zostanie zmieniony tak, aby całkowicie wypełnić wewnętrzny rozmiar strony WWW.

![Sekcja HTML5](images/html5/html5_stretch.png)

### No Scale
W trybie `No Scale` szerokość i wysokość canvasu w CSS odpowiadają wartościom *Width* i *Height* w sekcji *Display* pliku *game.project*. Rozdzielczość renderowania nadal korzysta z efektywnego współczynnika pikseli.

![Sekcja HTML5](images/html5/html5_no_scale.png)

## Tokeny

Do tworzenia pliku `index.html` używamy języka szablonów [Mustache](https://mustache.github.io/mustache.5.html). Podczas budowania lub tworzenia pakietu pliki HTML i CSS są przepuszczane przez kompilator, który potrafi zastępować wybrane tokeny wartościami zależnymi od ustawień projektu. Tokeny te są zawsze ujęte w podwójne albo potrójne nawiasy klamrowe (`{{TOKEN}}` lub `{{{TOKEN}}}`), zależnie od tego, czy sekwencje znaków mają być escapowane. Ta funkcja może być przydatna, jeśli często zmieniasz ustawienia projektu albo chcesz ponownie używać materiałów w innych projektach.

::: sidenote
Więcej informacji o języku szablonów Mustache znajdziesz w [instrukcji](https://mustache.github.io/mustache.5.html).
:::

Każde ustawienie w *game.project* może być tokenem. Na przykład, jeśli chcesz użyć wartości `Width` z sekcji `Display`:

![Sekcja Display](images/html5/html5_display.png)

Otwórz *game.project* jako tekst i sprawdź `[section_name]` oraz nazwę pola, którego chcesz użyć. Następnie możesz użyć go jako tokenu: `{{section_name.field}}` albo `{{{section_name.field}}}`.

![Sekcja Display](images/html5/html5_game_project.png)

Na przykład w szablonie HTML w JavaScript:

```javascript
function doSomething() {
    var x = {{display.width}};
    // ...
}
```

Mamy też następujące własne tokeny:

DEFOLD_SPLASH_IMAGE
: Zapisuje nazwę pliku obrazu startowego albo `false`, jeśli `html5.splash_image` w *game.project* jest puste.


```css
{{#DEFOLD_SPLASH_IMAGE}}
		background-image: url("{{DEFOLD_SPLASH_IMAGE}}");
{{/DEFOLD_SPLASH_IMAGE}}
```

exe-name
: Nazwa projektu bez niedozwolonych znaków.

DEFOLD_ARCHIVE_LOCATION_PREFIX
: Wynikowy prefiks ścieżki archiwum używany przez moduł ładujący, oparty na `html5.archive_location_prefix`.

DEFOLD_ARCHIVE_LOCATION_SUFFIX
: Wynikowy przyrostek dodawany do adresów URL archiwum, oparty na `html5.archive_location_suffix`.

DEFOLD_HAS_ARCHIVE_ORIGIN
: `true`, gdy prefiks archiwum określa źródło HTTP lub HTTPS, w tym adres URL względny wobec protokołu, taki jak `//cdn.example.com/archive`. Dla względnych prefiksów archiwum ma wartość `false`.

DEFOLD_ARCHIVE_ORIGIN
: Źródło archiwum obejmujące schemat, host i opcjonalny port albo pusty ciąg, jeśli nie określono źródła. Prefiks względny wobec protokołu daje źródło względne wobec protokołu. Używany do wskazówki preconnect.

DEFOLD_HAS_WASM_ENGINE
: `true`, jeśli pakiet zawiera silnik WebAssembly: `wasm-web` lub `wasm_pthread-web`.

DEFOLD_HAS_WASM_PTHREAD_ENGINE
: `true`, jeśli pakiet zawiera `wasm_pthread-web`. Użyj tego tokenu, aby uniknąć wstępnego ładowania niewłaściwego wariantu silnika, gdy moduł ładujący wybiera architekturę w czasie działania.


DEFOLD_CUSTOM_CSS_INLINE
: To miejsce, w którym wstawiana jest bezpośrednio zawartość pliku CSS określonego w ustawieniach *game.project*.


```html
<style>
{{{DEFOLD_CUSTOM_CSS_INLINE}}}
</style>
```

::: important
Ważne jest, aby ten blok wstawiany bezpośrednio pojawił się przed załadowaniem głównego skryptu aplikacji. Ponieważ zawiera znaczniki HTML, to makro powinno używać potrójnych nawiasów klamrowych `{{{TOKEN}}}`, aby sekwencje znaków nie zostały escapowane.
:::

DEFOLD_SCALE_MODE_IS_DOWNSCALE_FIT
: Ten token ma wartość `true`, jeśli `html5.scale_mode` ma ustawienie `Downscale Fit`.

DEFOLD_SCALE_MODE_IS_FIT
: Ten token ma wartość `true`, jeśli `html5.scale_mode` ma ustawienie `Fit`.

DEFOLD_SCALE_MODE_IS_NO_SCALE
: Ten token ma wartość `true`, jeśli `html5.scale_mode` ma ustawienie `No Scale`.

DEFOLD_SCALE_MODE_IS_STRETCH
: Ten token ma wartość `true`, jeśli `html5.scale_mode` ma ustawienie `Stretch`.

DEFOLD_HEAP_SIZE
: Rozmiar sterty określony w *game.project* przez `html5.heap_size`, przeliczony na bajty.

DEFOLD_ENGINE_ARGUMENTS
: Argumenty silnika określone w *game.project* w polu `html5.engine_arguments`, rozdzielone symbolem `,`.

build-timestamp
: Bieżący znacznik czasu kompilacji w sekundach.


## Dodatkowe parametry

Jeśli tworzysz własny szablon, możesz zmienić parametry loadera silnika, przypisując wartości w globalnym obiekcie `CUSTOM_PARAMETERS`. Wbudowany szablon zawiera celowo pusty blok `<script id="engine-setup">` przeznaczony na te ustawienia.
::: important
Blok `engine-setup` umieść po skrypcie wczytującym `dmloader.js`, ale przed blokiem `engine-start`, który wywołuje `EngineLoader.load()`.
:::
Na przykład:

```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.disable_context_menu = false;
        CUSTOM_PARAMETERS.unsupported_webgl_callback = function() {
            console.log("Oh-oh. WebGL not supported...");
        };
    </script>
```

`CUSTOM_PARAMETERS` może zawierać między innymi następujące pola:

```
'archive_location_filter':
    Filter function that will run for each archive path.

'unsupported_webgl_callback':
    Function that is called if WebGL is not supported.

'engine_arguments':
    List of arguments (strings) that will be passed to the engine.

'custom_heap_size':
    Number of bytes specifying the memory heap size.

'disable_context_menu':
    Disables the right-click context menu on the canvas element if true.

'retry_time':
    Pause in seconds before retry file loading after error.

'retry_count':
    How many attempts we do when trying to download a file.

'can_not_download_file_callback':
    Function that is called if you can't download file after 'retry_count' attempts.

'resize_window_callback':
    Function that is called when resize/orientationchanges/focus events happened

'start_success':
    Function that is called just before main is called upon successful load.

'update_progress':
    Function that is called as progress is updated. Parameter progress is updated 0-100.
```

## Operacje na plikach w HTML5

Buildy HTML5 obsługują operacje na plikach, takie jak `sys.save()`, `sys.load()` i `io.open()`, ale sposób ich obsługi wewnętrznej różni się od innych platform. Gdy JavaScript działa w przeglądarce, nie istnieje prawdziwe pojęcie systemu plików, a lokalny dostęp do plików jest blokowany ze względów bezpieczeństwa. Zamiast tego Emscripten (a więc i Defold) używa [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB), przeglądarkowej bazy danych służącej do trwałego przechowywania danych, aby utworzyć w przeglądarce wirtualny system plików. Istotną różnicą względem dostępu do systemu plików na innych platformach jest to, że między zapisaniem pliku a rzeczywistym zapisaniem zmiany w bazie danych może wystąpić niewielkie opóźnienie. Zawartość IndexedDB zwykle można sprawdzić w konsoli deweloperskiej przeglądarki.


## Przekazywanie argumentów do gry HTML5

Czasami trzeba przekazać grze dodatkowe argumenty jeszcze przed jej uruchomieniem albo podczas uruchamiania. Może to być na przykład identyfikator użytkownika, token sesji albo informacja, który poziom wczytać przy starcie gry. Można to zrobić na kilka sposobów, z których niektóre opisano tutaj.

### Argumenty silnika

Można określić dodatkowe argumenty silnika podczas jego konfiguracji i wczytywania. Te dodatkowe argumenty można w czasie działania odczytać za pomocą `sys.get_config_string()`. Przypisz argumenty bezpośrednio do `CUSTOM_PARAMETERS.engine_arguments` w bloku `engine-setup` pliku `index.html`:

```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.engine_arguments = [
            "--config=example.foo1=bar1",
            "--config=example.foo2=bar2"
        ];
    </script>
```

Przypisanie nowej tablicy zastępuje argumenty silnika skonfigurowane w *game.project*. Aby zachować te argumenty i dodać kolejny, użyj zamiast tego `CUSTOM_PARAMETERS.engine_arguments.push("--config=example.foo3=bar3")`.

Możesz też dodać `--config=example.foo1=bar1, --config=example.foo2=bar2` do pola *Engine Arguments* w sekcji HTML5 pliku *game.project*. Wartości rozdzielone przecinkami zostaną dodane do `CUSTOM_PARAMETERS.engine_arguments` w wygenerowanym pliku `dmloader.js`.

W czasie działania wartości odczytasz w ten sposób:

```lua
local foo1 = sys.get_config_string("example.foo1")
local foo2 = sys.get_config_string("example.foo2")
print(foo1) -- bar1
print(foo2) -- bar2
```


### Parametry zapytania w adresie URL

Możesz przekazać argumenty jako część parametrów zapytania w adresie strony i odczytać je w czasie działania:

```
https://www.mygame.com/index.html?foo1=bar1&foo2=bar2
```

```lua
local url = html5.run("window.location")
print(url)
```

Pełna funkcja pomocnicza pobierająca wszystkie parametry zapytania jako tabelę Lua:

```lua
local function get_query_parameters()
    local url = html5.run("window.location")
    -- pobierz część zapytania z adresu URL (fragment po znaku ?)
    local query = url:match(".*?(.*)")
    if not query then
        return {}
    end

    local params = {}
    -- iteruj po wszystkich parach klucz-wartość
    for kvp in query:gmatch("([^&]+)") do
        local key, value = kvp:match("(.+)=(.+)")
        params[key] = value
    end
    return params
end

function init(self)
    local params = get_query_parameters()
    print(params.foo1) -- bar1
end
```

## Optymalizacje
Gry HTML5 zwykle mają bardzo rygorystyczne wymagania dotyczące początkowego rozmiaru pobieranych danych, czasu uruchamiania i zużycia pamięci, aby gry ładowały się szybko i działały dobrze na słabszych urządzeniach oraz przy wolnych połączeniach internetowych. Aby zoptymalizować grę HTML5, zaleca się skupić na następujących obszarach:

* [Zużycie pamięci](/manuals/optimization-memory)
* [Rozmiar silnika](/manuals/optimization-size)
* [Rozmiar gry](/manuals/optimization-size)

## FAQ
:[FAQ HTML5](../shared/html5-faq.md)
