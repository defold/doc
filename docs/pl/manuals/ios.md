---
title: Tworzenie gier i aplikacji na iOS w Defold
brief: Ta instrukcja wyjaśnia, jak budować i uruchamiać gry oraz aplikacje na urządzeniach z iOS w Defold.
---

# Tworzenie na iOS

::: sidenote
Pakietowanie gry na iOS jest dostępne tylko w wersji edytora Defold na Maca.
:::

iOS wymaga, aby każda aplikacja, którą zbudujesz i chcesz uruchomić na telefonie lub tablecie, była podpisana certyfikatem wydanym przez Apple i profilem provisioningowym. Ta instrukcja opisuje kroki potrzebne do utworzenia pakietu gry na iOS. Podczas tworzenia często lepiej jest uruchamiać grę przez [aplikację deweloperską](/manuals/dev-app), ponieważ umożliwia ona szybkie przeładowywanie zawartości i kodu bezpośrednio na urządzenie.

## Proces podpisywania kodu przez Apple

Bezpieczeństwo związane z aplikacjami iOS składa się z kilku elementów. Dostęp do wymaganych narzędzi uzyskasz po zapisaniu się do [Programu Apple iOS Developer](https://developer.apple.com/programs/). Gdy już się zarejestrujesz, przejdź do [Apple Developer Member Center](https://developer.apple.com/membercenter/index.action).

![Centrum członkowskie Apple](images/ios/apple_member_center.png)

Sekcja *Certificates, Identifiers & Profiles* zawiera wszystkie narzędzia, których potrzebujesz. Stąd możesz tworzyć, usuwać i edytować:

Certificates
: Certyfikaty wydane przez Apple, które identyfikują Cię jako dewelopera. Możesz tworzyć certyfikaty deweloperskie lub produkcyjne. Certyfikaty deweloperskie pozwalają testować niektóre funkcje, takie jak mechanizm zakupów wewnątrz aplikacji, w środowisku testowym typu sandbox. Certyfikaty produkcyjne służą do podpisywania finalnej aplikacji przed wysłaniem do App Store. Do podpisania aplikacji przed instalacją na urządzeniu potrzebujesz certyfikatu.

Identifiers
: Identyfikatory do różnych zastosowań. Można rejestrować identyfikatory wieloznacznikowe, na przykład `some.prefix.*`, które można używać z kilkoma aplikacjami. App ID mogą zawierać informacje o Application Services, takie jak włączenie integracji z Passbookiem, Game Center itd. Takie App ID nie mogą być identyfikatorami wieloznacznikowymi. Aby Application Services działały, *bundle identifier* Twojej aplikacji musi zgadzać się z identyfikatorem App ID.

Devices
: Każde urządzenie deweloperskie trzeba zarejestrować, podając jego UDID (Unique Device IDentifier, zobacz niżej).

Provisioning Profiles
: Profile provisioningowe powiązują certyfikaty z App ID i listą urządzeń. Określają, która aplikacja, od którego dewelopera, może znajdować się na których urządzeniach.

Podczas podpisywania gier i aplikacji w Defold potrzebujesz poprawnego certyfikatu i poprawnego profilu provisioningowego.

::: sidenote
Niektóre rzeczy, które możesz zrobić na stronie głównej Member Center, możesz też wykonać z poziomu środowiska deweloperskiego Xcode, jeśli masz je zainstalowane.
:::

Device identifier (UDID)
: UDID urządzenia iOS można znaleźć, podłączając je do komputera przez Wi-Fi lub kabel. Otwórz Xcode i wybierz <kbd>Window ▸ Devices and Simulators</kbd>. Po wybraniu urządzenia wyświetlą się numer seryjny i identyfikator.

  ![urządzenia Xcode](images/ios/xcode_devices.png)

  Jeśli nie masz zainstalowanego Xcode, identyfikator znajdziesz w iTunes. Kliknij ikonę urządzeń i wybierz swoje urządzenie.

  ![urządzenia iTunes](images/ios/itunes_devices.png)

  1. Na stronie *Summary* znajdź pole *Serial Number*.
  2. Kliknij *Serial Number* raz, aby pole zmieniło się w *UDID*. Jeśli będziesz klikać dalej, pojawią się kolejne informacje o urządzeniu. Klikaj, aż pojawi się *UDID*.
  3. Kliknij prawym przyciskiem długi ciąg UDID i wybierz <kbd>Copy</kbd>, aby skopiować identyfikator do schowka i łatwo wkleić go do pola UDID podczas rejestrowania urządzenia w Apple Developer Member Center.

## Tworzenie przy użyciu bezpłatnego konta Apple Developer

Od Xcode 7 każdy może zainstalować Xcode i tworzyć na urządzeniu za darmo. Nie musisz rejestrować się w iOS Developer Program. Zamiast tego Xcode automatycznie wystawi certyfikat deweloperski (ważny 1 rok) oraz profil provisioningowy dla Twojej aplikacji (ważny 1 tydzień) dla konkretnego urządzenia.

1. Podłącz urządzenie.
2. Zainstaluj Xcode.
3. Dodaj nowe konto do Xcode i zaloguj się przy użyciu Apple ID.
4. Utwórz nowy projekt. Najprostsza opcja, `Single View App`, działa bez problemu.
5. Wybierz swój `Team` (utworzony automatycznie) i nadaj aplikacji bundle identifier.

::: important
Zanotuj bundle identifier, ponieważ musisz użyć tego samego bundle identifier w projekcie Defold.
:::

6. Upewnij się, że Xcode utworzył dla aplikacji *Provisioning Profile* i *Signing Certificate*.

   ![](images/ios/xcode_certificates.png)

7. Zbuduj aplikację na urządzeniu. Przy pierwszym uruchomieniu Xcode poprosi o włączenie trybu deweloperskiego i przygotuje urządzenie ze wsparciem debuggera. Może to chwilę potrwać.
8. Gdy potwierdzisz, że aplikacja działa, znajdź ją na dysku. Lokalizację kompilacji zobaczysz w raporcie budowania w `Report Navigator`.

   ![](images/ios/app_location.png)

9. Znajdź aplikację, kliknij ją prawym przyciskiem i wybierz <kbd>Show Package Contents</kbd>.

   ![](images/ios/app_contents.png)

10. Skopiuj plik `embedded.mobileprovision` w miejsce na dysku, w którym będzie łatwo go znaleźć.

   ![](images/ios/free_provisioning.png)

Ten plik provisioningowy możesz wykorzystać razem z tożsamością podpisywania kodu, aby podpisywać aplikacje w Defold przez tydzień.

Gdy profil wygaśnie, musisz ponownie zbudować aplikację w Xcode i uzyskać nowy tymczasowy plik provisioningowy, jak opisano powyżej.

## Tworzenie pakietu aplikacji iOS {#creating-an-ios-application-bundle}

Gdy masz tożsamość podpisywania kodu i profil provisioningowy, możesz utworzyć samodzielny pakiet aplikacji dla swojej gry z poziomu edytora. Po prostu wybierz <kbd>Project ▸ Bundle... ▸ iOS Application...</kbd> z menu.

![Podpisywanie pakietu iOS](images/ios/sign_bundle.png)

Wybierz tożsamość podpisywania kodu i wskaż plik profilu provisioningowego oraz wariant Debug lub Release. Opcjonalnie możesz odznaczyć pole wyboru `Sign application`, aby pominąć proces podpisywania i podpisać pakiet ręcznie później. Zaznacz `Simulator`, aby zamiast pakietu na urządzenie utworzyć pakiet `arm64_sim-ios` dla symulatora iOS.

::: important
Pakiety dla symulatora działają wyłącznie w symulatorze iOS na komputerach Mac z Apple Silicon. Są zawsze podpisywane ad-hoc, więc po zaznaczeniu `Simulator` opcje podpisywania, instalacji i uruchamiania są wyłączone. Zainstaluj pakiet za pomocą `xcrun simctl`, jak opisano poniżej.
:::

Naciśnij *Create Bundle*, a potem zostaniesz poproszony o wskazanie miejsca na komputerze, w którym pakiet ma zostać utworzony.

![plik aplikacji ipa iOS](images/ios/ipa_file.png){.left}

Ikonę aplikacji, storyboard ekranu startowego i inne ustawienia określasz w pliku ustawień projektu *game.project* w [sekcji iOS](/manuals/project-settings/#ios).

### Wysoka częstotliwość odświeżania {#high-refresh-rates}

Włącz **iOS → Use High Refresh Rate** w *game.project*, aby renderować z częstotliwością powyżej 60 Hz na obsługiwanych ekranach, do 120 Hz na urządzeniach z ProMotion. Defold żąda częstotliwości wskazanej w **Display → Update Frequency**. Ustaw `0`, aby zażądać maksymalnej częstotliwości ekranu. iOS może wybrać zbliżoną obsługiwaną częstotliwość, np. 80 Hz przy żądanych 90 Hz.

Przy włączonej opcji domyślny plik *Info.plist* w Defold ustawia wymagany klucz dla iPhone’a. Jeśli używasz własnego *Info.plist*, dodaj poniższy wpis do jego głównego słownika:

```xml
<key>CADisableMinimumFrameDurationOnPhone</key>
<true/>
```

Opcja jest domyślnie wyłączona. Większa liczba klatek na sekundę może zwiększyć zużycie energii.

### Zachowanie wskaźnika Home Indicator {#home-indicator-behavior}

Możesz wybrać *Home Indicator Mode* w sekcji *iOS* pliku *game.project*. Domyślne *Deferred* chroni wszystkie krawędzie ekranu i wymaga dwóch przesunięć, aby wrócić do ekranu początkowego. Wybierz *System*, aby używać zwykłych gestów systemowych, w tym pojedynczego przesunięcia do ekranu początkowego.

Wybierz *Auto Hide*, aby używać zwykłych gestów systemowych i dodatkowo żądać automatycznego ukrywania wskaźnika Home Indicator. Ten tryb możesz ustawić bezpośrednio w *game.project*:

```ini
[ios]
home_indicator_mode = auto_hide
```

Ponownie utwórz paczkę i przetestuj ją na urządzeniu z Home Indicator. To iOS decyduje, kiedy wskaźnik jest widoczny; wybór *Auto Hide* nie gwarantuje, że pozostanie ukryty. W iOS 26 i nowszych system może ukrywać go zarówno w trybie *System*, jak i *Auto Hide*. Wszystkie wartości i ich wpływ na gesty opisano w [Home Indicator Mode](/manuals/project-settings/#home-indicator-mode).

### Zarezerwowane obszary i obrót {#reserved-areas-and-rotation}

`window.get_reserved_areas()` zgłasza wycięcia na kamerę i Dynamic Island w iOS 27.1 i nowszych, uwzględniając marginesy interakcji UIKit. Zmiany orientacji w iOS wysyłają również `window.WINDOW_EVENT_RESIZED`, w tym obroty, które nie zmieniają wymiarów okna ani wcięć bezpiecznego obszaru. Odświeżaj rozmieszczenie interfejsu oparte na tych obszarach przy każdym wywołaniu zwrotnym zmiany rozmiaru. Sekcja [Zarezerwowane obszary ekranu](/manuals/porting-guidelines/#reserved-screen-areas) opisuje współrzędne, ograniczenia i przykład odświeżania.

<a id="własny-infoplist-i-wykrywanie-celów-w-sieci-lokalnej"></a>

### Własny Info.plist i wykrywanie celów w sieci lokalnej {#custom-infoplist-and-local-target-discovery}

Jeśli używasz własnego pliku `Info.plist` dla iOS, usuń komentarze XML lub zastąp je komentarzami Mustache, np. `{{! comment }}`. Zachowaj istniejące klucze i wartości. Jeśli używasz wbudowanego szablonu, wystarczy ponownie utworzyć pakiet.

Wbudowany plik iOS `Info.plist` zawiera usługę Bonjour oraz opis użycia sieci lokalnej, które są wymagane do automatycznego wykrywania celów edytora w buildach innych niż release. Własny plik `Info.plist` zastępuje ten wbudowany manifest bazowy. Jeśli używasz własnego manifestu w buildzie debug i potrzebujesz wykrywania celów, profilowania, szybkiego przeładowania lub przesyłania logów przez sieć lokalną, dodaj następujące wpisy:

```xml
{{^variant_release}}
<key>NSBonjourServices</key>
<array>
    <string>_defold._tcp</string>
</array>
<key>NSLocalNetworkUsageDescription</key>
<string>Discover Defold targets on the local network.</string>
{{/variant_release}}
```

Warunek Mustache pomija wpisy wykrywania w pakietach release. Tekst opisu użycia jest pokazywany użytkownikowi przez iOS i można go zmienić lub zlokalizować. Usuń warunek tylko wtedy, gdy sama aplikacja release korzysta z tej samej usługi Bonjour i funkcji sieci lokalnej.

:[Warianty budowania](../shared/build-variants.md)

## Instalowanie i uruchamianie pakietu na podłączonym iPhonie

Zbudowany pakiet możesz zainstalować i uruchomić, używając w oknie Bundle pól wyboru edytora `Install on connected device` i `Launch installed app`:

![Instalowanie i uruchamianie pakietu iOS](images/ios/install_and_launch.png)

Do działania tej funkcji wymagane jest zainstalowane narzędzie wiersza poleceń [ios-deploy](https://github.com/ios-control/ios-deploy). Najprościej zainstalować je przez Homebrew:
```
$ brew install ios-deploy
```

Jeśli edytor nie może wykryć lokalizacji instalacji narzędzia ios-deploy, musisz podać ją w [Preferences](/manuals/editor-preferences/#tools).

### Tworzenie storyboardu {#creating-a-storyboard}

Storyboard tworzysz w Xcode. Uruchom Xcode i utwórz nowy projekt. Wybierz iOS i Single View App:

![Utwórz projekt](images/ios/xcode_create_project.png)

Kliknij <kbd>Next</kbd> i przejdź do konfiguracji projektu. Wpisz nazwę produktu:

![Ustawienia projektu](images/ios/xcode_storyboard_create_project_settings.png)

Kliknij <kbd>Create</kbd>, aby zakończyć proces. Projekt jest już utworzony i możemy przejść do tworzenia storyboardu:

![Widok projektu](images/ios/xcode_storyboard_project_view.png)

Przeciągnij i upuść obraz, aby zaimportować go do projektu. Następnie wybierz `Assets.xcassets` i upuść obraz do `Assets.xcassets`:

![Dodaj obraz](images/ios/xcode_storyboard_add_image.png)

Otwórz `LaunchScreen.storyboard` i kliknij przycisk plusa (<kbd>+</kbd>). Wpisz `imageview` w oknie dialogowym, aby znaleźć komponent Image View.

![Dodaj widok obrazu](images/ios/xcode_storyboard_add_imageview.png)

Przeciągnij komponent Image View na storyboard:

![Dodaj do storyboardu](images/ios/xcode_storyboard_add_imageview_to_storyboard.png)

Wybierz obraz, który wcześniej dodałeś do `Assets.xcassets`, z listy rozwijanej Image:

![](images/ios/xcode_storyboard_select_image.png)

Ustaw pozycję obrazu i wprowadź inne potrzebne poprawki, na przykład dodając Label albo inny element UI. Gdy skończysz, ustaw aktywny schemat na **Any iOS Device (arm64)** (albo **Generic iOS Device**) i wybierz **Product ▸ Build**. Defold obsługuje iOS 15.0 lub nowszy na urządzeniach 64-bitowych, dlatego pozostaw target wdrożeniowy na poziomie 15.0 lub nowszym. Poczekaj, aż proces budowania się zakończy.

Jeśli używasz obrazów w storyboardzie, nie zostaną one automatycznie uwzględnione w `LaunchScreen.storyboardc`. Aby dołączyć zasoby, użyj pola `Bundle Resources` w *game.project*. Na przykład utwórz folder `LaunchScreen` w projekcie Defold oraz folder `ios` wewnątrz niego (`ios` jest potrzebny, aby dołączać te pliki tylko dla bundli iOS), a następnie umieść pliki w `LaunchScreen/ios/`. Dodaj tę ścieżkę w `Bundle Resources`.

![](images/ios/bundle_res.png)

Ostatnim krokiem jest skopiowanie skompilowanego pliku `LaunchScreen.storyboardc` do projektu Defold. Otwórz Finder w następującej lokalizacji i skopiuj plik `LaunchScreen.storyboardc` do projektu Defold:

    /Library/Developer/Xcode/DerivedData/YOUR-PRODUCT-NAME-cbqnwzfisotwygbybxohrhambkjy/Build/Intermediates.noindex/YOUR-PRODUCT-NAME.build/Debug-iphonesimulator/YOUR-PRODUCT-NAME.build/Base.lproj/LaunchScreen.storyboardc

::: sidenote
Użytkownik forum Sergey Lerg przygotował [samouczek wideo pokazujący ten proces](https://www.youtube.com/watch?v=6jU8wGp3OwA&feature=emb_logo).
:::

Gdy masz już plik storyboardu, możesz odwołać się do niego w *game.project*.


### Tworzenie katalogu zasobów ikon

Korzystanie z katalogu zasobów jest preferowanym przez Apple sposobem zarządzania ikonami aplikacji. W praktyce jest to jedyny sposób na dostarczenie ikony używanej w App Store. Katalog zasobów tworzysz tak samo jak storyboard, używając Xcode. Uruchom Xcode i utwórz nowy projekt. Wybierz iOS i Single View App:

![Utwórz projekt](images/ios/xcode_create_project.png)

Kliknij <kbd>Next</kbd> i przejdź do konfiguracji projektu. Wpisz nazwę produktu:

![Ustawienia projektu](images/ios/xcode_icons_create_project_settings.png)

Kliknij <kbd>Create</kbd>, aby zakończyć proces. Projekt jest już utworzony i możemy przejść do tworzenia katalogu zasobów:

![Widok projektu](images/ios/xcode_icons_project_view.png)

Przeciągnij i upuść obrazy do pustych pól odpowiadających różnym obsługiwanym rozmiarom ikon:

![Dodaj ikony](images/ios/xcode_icons_add_icons.png)

::: sidenote
Nie dodawaj żadnych ikon dla Notifications, Settings ani Spotlight.
:::

Gdy skończysz, ustaw aktywny schemat na `Build -> Any iOS Device (arm64)` (albo `Generic iOS Device`) i wybierz <kbd>Product -> Build</kbd>. Poczekaj, aż proces budowania się zakończy.

::: sidenote
Upewnij się, że budujesz dla `Any iOS Device (arm64)` albo `Generic iOS Device`, bo w przeciwnym razie podczas wysyłania builda pojawi się błąd `ERROR ITMS-90704`.
:::

![Zbuduj projekt](images/ios/xcode_icons_build.png)

Ostatnim krokiem jest skopiowanie skompilowanego pliku `Assets.car` do projektu Defold. Otwórz Finder w następującej lokalizacji i skopiuj plik `Assets.car` do projektu Defold:

    /Library/Developer/Xcode/DerivedData/YOUR-PRODUCT-NAME-cbqnwzfisotwygbybxohrhambkjy/Build/Products/Debug-iphoneos/Icons.app/Assets.car

Gdy masz już plik katalogu zasobów, możesz odwołać się do niego i do ikon w *game.project*:

![Dodaj ikonę i katalog zasobów do game.project](images/ios/defold_icons_game_project.png)

::: sidenote
Ikony App Store nie muszą być odwoływane w *game.project*. Są automatycznie wyodrębniane z pliku `Assets.car` podczas wysyłania do iTunes Connect.
:::


## Instalowanie pakietu aplikacji iOS

Edytor zapisuje plik *.ipa*, który jest pakietem aplikacji iOS. Aby zainstalować ten plik na urządzeniu, możesz użyć jednego z poniższych narzędzi:

* Xcode przez okno `Devices and Simulators`
* [`ios-deploy`](https://github.com/ios-control/ios-deploy) command line tool
* [`Apple Configurator 2`](https://apps.apple.com/us/app/apple-configurator-2/) z macOS App Store
* iTunes

Możesz też użyć narzędzia wiersza poleceń `xcrun simctl`, aby pracować z symulatorami iOS dostępnymi przez Xcode:

```
# show a list of available devices
xcrun simctl list

# boot an iPhone X simulator
xcrun simctl boot "iPhone X"

# install your.app to a booted simulator
xcrun simctl install booted your.app

# launch the simulator
open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app
```

:[Apple Privacy Manifest](../shared/apple-privacy-manifest.md)


## Informacje o zgodności eksportowej

Gdy zgłaszasz grę do App Store, zostaniesz poproszony o podanie informacji o zgodności eksportowej dotyczącej użycia szyfrowania w grze. [Apple wyjaśnia, dlaczego jest to wymagane](https://developer.apple.com/documentation/security/complying_with_encryption_export_regulations):

"Gdy zgłaszasz aplikację do TestFlight lub App Store, przesyłasz ją na serwer w Stanach Zjednoczonych. Jeśli dystrybuujesz aplikację poza USA lub Kanadą, podlega ona amerykańskim przepisom eksportowym, niezależnie od miejsca rejestracji Twojej firmy. Jeśli aplikacja używa, uzyskuje dostęp do, zawiera, implementuje lub włącza szyfrowanie, jest to traktowane jako eksport oprogramowania szyfrującego, co oznacza, że aplikacja podlega wymaganiom zgodności eksportowej USA oraz wymaganiom importowym krajów, w których ją dystrybuujesz."

Silnik Defold używa szyfrowania w następujących celach:

* wykonywanie połączeń przez bezpieczne kanały, czyli HTTPS i SSL
* ochrona praw autorskich kodu Lua, aby zapobiec kopiowaniu

Te zastosowania szyfrowania w silniku Defold są zwolnione z wymogu dokumentacji zgodności eksportowej na mocy prawa Stanów Zjednoczonych i Unii Europejskiej. Większość projektów Defold nadal będzie zwolniona, ale dodanie innych metod kryptograficznych może zmienić ten status. To Twoja odpowiedzialność, aby upewnić się, że Twój projekt spełnia wymagania tych przepisów i reguły App Store. Więcej informacji znajdziesz w [Export Compliance Overview](https://help.apple.com/app-store-connect/#/dev88f5c7bf9).

Jeśli uważasz, że Twój projekt jest zwolniony, ustaw klucz [`ITSAppUsesNonExemptEncryption`](https://developer.apple.com/documentation/bundleresources/information-property-list/itsappusesnonexemptencryption) na `False` w pliku `Info.plist` projektu. Więcej szczegółów znajdziesz w [Application Manifests](/manuals/extensions-manifest-merge-tool).

## FAQ
:[FAQ dotyczące iOS](../shared/ios-faq.md)
