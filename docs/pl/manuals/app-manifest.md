---
title: Manifest aplikacji
brief: Ta instrukcja wyjaśnia, jak manifest aplikacji służy do wykluczania funkcji z silnika.
---

# Manifest aplikacji

Manifest aplikacji określa, które funkcje i backendy są dołączane do silnika. Zaleca się wykluczenie nieużywanych funkcji, ponieważ zmniejsza to końcowy rozmiar pliku binarnego gry. Manifest aplikacji zawiera również opcje używane podczas budowania, takie jak minimalne obsługiwane wersje przeglądarek HTML5 i ustawienia pamięci WebAssembly.

![](images/app_manifest/create-app-manifest.png)



## Stosowanie manifestu {#applying-the-manifest}

W pliku `game.project` przypisz manifest w polu **<kbd>Native Extension → App Manifest</kbd>**.

## Physics 2D

Wybierz implementację Box2D, która ma zostać dołączona:

* **Box2D Version 3** - Dołącza Box2D 3. Jest to opcja wymagająca jawnego włączenia i może dawać inne wyniki symulacji niż starsza implementacja, dlatego istniejące projekty mogą wymagać ponownego dostrojenia ustawień fizyki.
* **Box2D (Legacy Defold version)** - Dołącza starszą implementację Box2D silnika Defold. Jest to ustawienie domyślne.
* **None** - Wyklucza fizykę 2D.

Ustawienia solvera Box2D zależą od wersji. Szczegóły znajdziesz w [ustawieniach projektu Box2D](/manuals/project-settings/#box2d).

## Physics 3D

Wybierz silnik fizyki 3D, który ma zostać dołączony.

* **Bullet** - Dołącza Bullet 3D. Jest to ustawienie domyślne.
* **Box3D** - Dołącza Box3D i jego moduł Lua `b3d`.
* **None** - Wyklucza fizykę 3D.

Aby uruchomić symulację 3D, ustaw [Physics → Type](/manuals/project-settings/#physics) na `3D` w pliku `game.project`. Szczegóły znajdziesz w [instrukcji konfiguracji Box3D i migracji z Bullet](/manuals/physics/#box3d).

## Rig + Model

Steruje funkcjami rig i model albo pozwala wybrać None, aby całkowicie wykluczyć model i rig. Zobacz dokumentację [`Model`](https://defold.com/manuals/model/#model-component).


## Exclude Record

Wyklucza natywne nagrywanie MP4, [moduł Lua `recorder`](/ref/recorder/) i usługę HTTP nagrywania z desktopowych buildów debug. Nagrywanie jest już pomijane w buildach release, headless, mobilnych i webowych. Sposób użycia opisano w [podręczniku nagrywania](/manuals/recording).


## Profiler

Określa, kiedy funkcje profilera są dołączane do silnika:

* **Debug Only** - Dołącza profiler tylko do buildów debug. Jest to ustawienie domyślne.
* **None** - Wyklucza funkcje profilera ze wszystkich wariantów buildu.
* **Always** - Dołącza profiler zarówno do buildów debug, jak i release.

Ustawienie w manifeście aplikacji określa, czy kod profilera jest dołączany do buildu. Ustawienia w sekcji `profiler` pliku *game.project* sterują zachowaniem profilera w czasie działania. Więcej informacji o dostępnych funkcjach znajdziesz w [podręczniku profilowania](/manuals/profiling/).


## Sound

Ustawienia dźwięku określają, który system dźwięku i które dekodery są dołączane do silnika.

Domyślnie Defold używa skalarnego dekodera Vorbis. Aby włączyć SIMD, edytuj sekcję `context` platformy docelowej w manifeście aplikacji. Dodaj `decoder_ogg` do `libs` i `decoder_ogg_nosimd` do `excludeLibs`.

### Exclude Sound

Wyklucza z silnika wszystkie możliwości odtwarzania dźwięku.

### Exclude Sound Decoder: WAV

Wyklucza obsługę zasobów dźwiękowych WAV.

### Exclude Sound Decoder: OGG

Wyklucza obsługę zasobów dźwiękowych Ogg Vorbis.

### Include Sound Decoder: Opus

Dołącza obsługę zasobów dźwiękowych Ogg Opus. Dekoder Opus jest domyślnie wykluczony, dlatego przed odtwarzaniem zasobów `.opus` należy włączyć tę opcję. Obsługiwane formaty opisano w [podręczniku dźwięku](/manuals/sound/).


## Exclude Input

Wyklucza z silnika całą obsługę wejścia.


## Exclude GUI

Usuwa z silnika zasoby i komponenty GUI oraz ich obsługę w Lua. Włącz tę opcję tylko wtedy, gdy projekt nie używa scen ani skryptów GUI. Komponenty Label pozostają dostępne. Opcja jest domyślnie wyłączona.


## Exclude Particle FX

Usuwa zasoby i komponenty efektów cząsteczkowych oraz moduł Lua `particlefx`. Usuwa też obsługę węzłów cząsteczkowych w scenach GUI; sceny GUI bez takich węzłów pozostają obsługiwane. Przed włączeniem tej opcji usuń odwołania do efektów cząsteczkowych i wywołania ich API. Opcja jest domyślnie wyłączona.


## Exclude Tilemaps

Usuwa zasoby i komponenty map kafelków oraz moduł Lua `tilemap`. Włącz tę opcję tylko wtedy, gdy projekt nie używa komponentów map kafelków ani ich API. Źródła kafelków używane przez inne komponenty pozostają dostępne. Opcja jest domyślnie wyłączona.


## Exclude Live Update

Wyklucza z silnika [funkcję Live Update](/manuals/live-update).


## Exclude Image

Wyklucza z silnika moduł skryptowy `image`. Więcej informacji znajdziesz w [dokumentacji](https://defold.com/ref/image/).


## Exclude Types

Wyklucza z silnika moduł skryptowy `types`. Więcej informacji znajdziesz w [dokumentacji](https://defold.com/ref/types/).


## Exclude Basis Transcoder

Wyklucza z silnika [bibliotekę kompresji tekstur Basis Universal](/manuals/texture-profiles).


## Use Android Support Lib

Korzysta z przestarzałej biblioteki Android Support Library zamiast AndroidX. [Więcej informacji](https://defold.com/manuals/android/#using-androidx).


## Graphics

Wybierz backendy graficzne dołączane dla każdej platformy. Wybór łączony dołącza kilka backendów, aby silnik mógł użyć rozwiązania zapasowego, gdy preferowany backend jest niedostępny. Dołączenie większej liczby backendów zwiększa rozmiar silnika.

Windows i Linux mają osobne pola. Opcja **DX12** wybiera DirectX 12 w systemie Windows.

| Pole | Platformy | Opcje | Domyślna |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

Wartości domyślne dla systemów Linux i Windows podane w tabeli obowiązują od wersji 1.14.2. W wersji 1.14.1 Linux domyślnie używa OpenGL (OpenGL ES na ARM64), a Windows używa OpenGL. Aby po aktualizacji nadal korzystać z określonego backendu, wybierz go jawnie w manifeście aplikacji.

W systemie Linux opcja domyślna preferuje Vulkan, a w razie potrzeby przełącza się na OpenGL na x86-64 lub OpenGL ES na ARM64. Wybór **OpenGL** na platformie Linux ARM64 oznacza backend OpenGL ES. Domyślna opcja Androida również preferuje Vulkan i w razie potrzeby przełącza się na OpenGL ES. Na Windows domyślnie dołączany jest tylko DX12. Wybierz opcję łączoną, np. **OpenGL & DX12**, aby dołączyć zapasowy backend.

Od wersji 1.14.2, jeśli preferowany backend nie może otworzyć okna lub utworzyć kontekstu graficznego, Defold automatycznie próbuje użyć innego dołączonego i obsługiwanego backendu. Jest to możliwe tylko wtedy, gdy silnik zawiera dodatkowy backend. Jawny argument silnika, np. `--graphics-adapter=vulkan`, wymusza użycie wyłącznie tego backendu i wyłącza automatyczne przełączanie. Argument ten nie dodaje backendu pominiętego w manifeście.

macOS domyślnie używa natywnego backendu Metal. Opcja **Vulkan** na macOS i iOS korzysta z Vulkan przez MoltenVK. Symulator iOS (`arm64_sim-ios`) zawsze używa Metal, niezależnie od opcji **Graphics (iOS)** wybranej dla urządzeń.

## Use full text layout system

Jeśli ta opcja jest włączona (`true`), dołącza pełny system układu tekstu obsługujący kształtowanie tekstu, w tym języki pisane od prawej do lewej. Włącz ją, aby korzystać z generowania fontów TrueType (`.ttf`) lub OpenType (`.otf`) w czasie działania, i ustaw *Glyph Generation* na **Dynamic** w każdym zasobie fontu, który tego wymaga. Generowanie dynamiczne obsługuje tryby **SDF** i **Vector**. Więcej informacji znajdziesz w [podręczniku fontów](/manuals/font/#enabling-runtime-fonts).


## Use Rich Text

Dołącza parsowanie tekstu formatowanego i efekty stylów dla etykiet oraz tekstu GUI. Opcja jest domyślnie włączona. Wyłącz ją, aby zmniejszyć rozmiar silnika, jeśli projekt potrzebuje jedynie zwykłego tekstu. Etykiety i tekst GUI pozostają obsługiwane, ale znaczniki są wyświetlane jako zwykły tekst zamiast stosowania formatowania lub efektów.


## Minimalne wersje przeglądarek

Pola YAML **`minSafariVersion`**, **`minFirefoxVersion`** i **`minChromeVersion`** określają minimalne wersje przeglądarek, na które ukierunkowany jest Emscripten. Bieżące wartości domyślne i minimalne obsługiwane wersje różnią się między celami bez wątków i z wątkami:

| Cel | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

Wartości zastępujące należy określić w kontekście właściwego celu. Cel wielowątkowy ma również dodatkowe [wymagania dotyczące hostingu](/manuals/html5/#creating-html5-bundle). Więcej informacji znajdziesz w dokumentacji ustawień Emscripten: [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version), [`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version) i [`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version).

## Initial memory (HTML5)
Nazwa pola YAML: **`initialMemory`**
Wartość domyślna: **33554432**

Początkowa ilość pamięci przydzielanej aplikacji webowej, w bajtach. Wartość musi być wielokrotnością rozmiaru strony WebAssembly (64 KiB). Zobacz ustawienie Emscripten [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory).

Ta opcja określa wartość domyślną podczas kompilacji. Wartość [`html5.heap_size`](/manuals/html5/#heap-size) w pliku *game.project* zastępuje ją w czasie działania.

## Stack size (HTML5)
Nazwa pola YAML: **`stackSize`**
Wartość domyślna: **5242880**

Rozmiar stosu aplikacji w bajtach. Zobacz ustawienie Emscripten [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size).
