---
title: Natywne rozszerzenia - Defold SDK
brief: Ta instrukcja opisuje, jak pracować z Defold SDK podczas tworzenia natywnych rozszerzeń.
---

# Defold SDK

Defold SDK zawiera funkcje potrzebne do zadeklarowania natywnego rozszerzenia oraz do komunikacji z niskopoziomową natywną warstwą platformy, na której działa aplikacja, i wysokopoziomową warstwą Lua, w której tworzona jest logika gry.

## Użycie

C++ rozszerzenia mogą dołączać zbiorczy plik nagłówkowy `dmsdk/sdk.h`:

```cpp
#include <dmsdk/sdk.h>
```

Zbiorczy nagłówek zawiera deklaracje C++ i nie można go dołączać z pliku źródłowego C. Pliki źródłowe C powinny dołączać potrzebne im pojedyncze nagłówki `.h` zgodne z C, na przykład:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Tylko część dmSDK ma obecnie interfejs w czystym C; nie każdy podsystem C++ ma odpowiednik w C. Dostępne funkcje i typy są opisane w [przeglądzie API C](/ref/overview_defoldc/) oraz [przeglądzie API C++](/ref/overview_defoldcpp/). Pliki nagłówkowe Defold SDK są udostępniane jako osobne archiwum `defoldsdk_headers.zip` dla każdego wydania Defold opublikowanego na [GitHub](https://github.com/defold/defold/releases). Możesz używać tych plików nagłówkowych do podpowiadania kodu w wybranym edytorze.

W systemie macOS Defold używa AppKit do obsługi okna gry. Jeśli rozszerzenie korzystało z okna GLFW, dołącz `<dmsdk/graphics/graphics_native.h>` i wywołaj `dmGraphics::GetNativeOSXNSView()`, aby uzyskać widok zawartości okna (`NSView`).

## Instalowanie adaptera graficznego w wersji 1.14.2 {#graphics-adapter-installation-in-1142}

Silnik zwykle instaluje adapter graficzny przed inicjalizacją rozszerzeń. Poniższe zmiany dotyczą własnych aplikacji uruchamiających silnik i kodu natywnego odpowiedzialnego za inicjalizację grafiki. Zwykłe rozszerzenia powinny korzystać z istniejącego kontekstu graficznego silnika.

Od wersji 1.14.2 funkcja `dmGraphics::InstallAdapter()` zwraca `dmGraphics::Result` zamiast `bool`. Powodzenie oznacza `dmGraphics::RESULT_OK` o wartości zero. Zastąp sprawdzanie wartości logicznej jawnym porównaniem:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Możliwe wyniki:

| Wynik | Znaczenie |
|---|---|
| `RESULT_OK` | Pomyślnie zainstalowano adapter. |
| `RESULT_ADAPTER_UNAVAILABLE` | Nie zarejestrowano pasującego adaptera. Przy wyborze automatycznym oznacza to brak jakiegokolwiek zarejestrowanego adaptera. |
| `RESULT_ADAPTER_UNSUPPORTED` | Pasujący adapter jest zarejestrowany, lecz nieobsługiwany. Przy wyborze automatycznym żaden z zarejestrowanych adapterów nie jest obsługiwany. |

`InstallAdapter()` bez argumentów wybiera obsługiwany zarejestrowany adapter o najwyższym priorytecie. `InstallAdapter(family)` uwzględnia wyłącznie żądaną rodzinę i nigdy nie przełącza się na inną. `ADAPTER_FAMILY_NONE` nie włącza automatycznego wyboru. W tym celu użyj wariantu funkcji bez argumentów.

Instalacja sprawdza obsługę adaptera, ale nie tworzy okna ani kontekstu graficznego. Pomyślny wynik nie gwarantuje więc, że uda się później utworzyć kontekst. Podczas uruchamiania silnik osobno obsługuje przejście na zapasowy backend. Przed zmianą adaptera lub wywołaniem `dmGraphics::Finalize()` usuń istniejący kontekst graficzny. Ponowna instalacja bieżącego adaptera zwraca powodzenie i pomija inicjalizację.

Zobacz [deklaracje graficzne SDK](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h), aby poznać wprowadzone interfejsy.
