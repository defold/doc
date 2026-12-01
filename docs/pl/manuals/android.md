---
title: Tworzenie aplikacji Defold na platformie Android
brief: Ta instrukcja opisuje, jak budować i uruchamiać aplikacje Defold na urządzeniach z Androidem
---

# Programowanie na Androidzie

Urządzenia z Androidem pozwalają swobodnie uruchamiać na nich własne aplikacje. Bardzo łatwo jest zbudować wersję gry i skopiować ją na urządzenie z Androidem. Ta instrukcja wyjaśnia kolejne kroki pakowania gry na Androida. Podczas tworzenia często wygodniej jest uruchamiać grę przez [development app](/manuals/dev-app), ponieważ umożliwia szybkie przeładowywanie zawartości i kodu bezpośrednio na urządzeniu.

## Proces podpisywania dla Androida i Google Play

Android wymaga, aby wszystkie pliki APK były przed instalacją na urządzeniu lub aktualizacją cyfrowo podpisane certyfikatem. Jeśli używasz Android App Bundles, musisz podpisać tylko swój pakiet aplikacji przed przesłaniem go do Play Console, a [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) zajmie się resztą. Możesz też ręcznie podpisać aplikację przed wysłaniem do Google Play, do innych sklepów z aplikacjami lub do dystrybucji poza sklepami.

Gdy tworzysz pakiet aplikacji Android z edytora Defold albo za pomocą [narzędzia wiersza poleceń](/manuals/bob), możesz podać keystore, który zawiera certyfikat i klucz, oraz hasło do keystore. Te dane zostaną użyte do podpisania aplikacji. Jeśli ich nie podasz, Defold wygeneruje debug keystore i użyje go do podpisania pakietu aplikacji.

::: important
**Nigdy** nie przesyłaj aplikacji do Google Play, jeśli została podpisana za pomocą debug keystore. Zawsze używaj własnego, osobnego keystore.
:::

## Tworzenie keystore {#creating-a-keystore}

::: sidenote
Defold używa keystore w procesie podpisywania Androida. [Więcej informacji znajdziesz w tym poście na forum](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084).
:::

Keystore możesz utworzyć [w Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key) albo z poziomu terminala / wiersza poleceń:

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

To utworzy plik keystore o nazwie `mykeystore.keystore`, zawierający klucz i certyfikat. Dostęp do klucza i certyfikatu będzie chroniony hasłem `5Up3r_53cR3t`. Klucz i certyfikat będą ważne przez 25 lat, czyli 9125 dni. Wygenerowany klucz i certyfikat będą identyfikowane aliasem `myAlias`.

::: important
Pamiętaj, aby przechowywać keystore i powiązane z nim hasło w bezpiecznym miejscu. Jeśli sam podpisujesz i przesyłasz aplikacje do Google Play, a keystore lub jego hasło zostanie utracone, nie będzie żadnego sposobu, aby zaktualizować aplikację w Google Play. Możesz tego uniknąć, korzystając z Google Play App Signing i pozwalając Google podpisywać aplikacje za Ciebie.
:::

## Tworzenie pakietu aplikacji Android {#creating-an-android-application-bundle}

Edytor pozwala łatwo utworzyć samodzielny pakiet aplikacji dla gry. Przed pakowaniem możesz określić, której ikony lub których ikon użyć dla aplikacji, ustawić kod wersji itd. w pliku *game.project* [plik ustawień projektu](/manuals/project-settings/#android).

Aby spakować grę, wybierz <kbd>Project ▸ Bundle... ▸ Android Application...</kbd> z menu.

Jeśli chcesz, aby edytor automatycznie tworzył losowe debug certyfikaty, pozostaw pola *Keystore* i *Keystore password* puste:

![Signing Android bundle](images/android/sign_bundle.png)

Jeśli chcesz podpisać pakiet konkretnym keystore, wskaż pola *Keystore* i *Keystore password*. Oczekuje się, że *Keystore* będzie miał rozszerzenie pliku `.keystore`, a hasło ma być zapisane w pliku tekstowym z rozszerzeniem `.txt`. Można też podać *Key password*, jeśli klucz w keystore ma inne hasło niż sam keystore:

![Signing Android bundle](images/android/sign_bundle2.png)

Defold obsługuje tworzenie zarówno plików APK, jak i AAB. Wybierz APK albo AAB z listy rozwijanej *Bundle Format*.

Naciśnij <kbd>Create Bundle</kbd>, gdy skonfigurujesz ustawienia pakietu aplikacji. Zostaniesz wtedy poproszony o wskazanie miejsca na komputerze, w którym pakiet ma zostać utworzony.

![Android Application Package file](images/android/apk_file.png)

### Szacowanie rozmiaru pobierania z Google Play {#estimating-the-google-play-download-size}

Google Play nie dostarcza graczom pliku *`.aab`*. Generuje pliki APK zoptymalizowane pod kątem konfiguracji poszczególnych urządzeń, więc dane pobierane przez gracza zajmują mniej miejsca niż plik *`.aab`* lub uniwersalny plik *`.apk`*. Zaznacz pole wyboru *Estimate download size* w oknie Bundle, aby podczas tworzenia pakietu uzyskać szacunkowy rozmiar pobieranych danych. Szacowanie działa dla pakietów w formatach APK i AAB.

![Szacowanie rozmiaru pobierania](images/android/sign_bundle.png)

Szacunkowy rozmiar jest wypisywany w konsoli:

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

Jest też zapisywany jako `download_size.json` w folderze wyjściowym pakietu. Plik zawiera minimalny i maksymalny rozmiar pobieranych danych w bajtach dla wszystkich konfiguracji urządzeń oraz taki sam zakres dla każdej architektury CPU:

```json
{
  "min" : 18208826,
  "max" : 25009450,
  "abis" : {
    "arm64-v8a" : { "min" : 25009448, "max" : 25009450 },
    "armeabi-v7a" : { "min" : 18208826, "max" : 18908828 }
  }
}
```

Podczas pakowania z wiersza poleceń przekaż narzędziu [Bob](/manuals/bob) ścieżkę do pliku raportu za pomocą `--download-size-report <path>`. Przydaje się to do śledzenia zmian rozmiaru pobieranej gry w procesie ciągłej integracji.

Do obliczania szacunkowego rozmiaru służy [bundletool](https://developer.android.com/tools/bundletool). Obliczenia opierają się na plikach APK, które Google Play wygenerowałoby z twojego pakietu, podpisanych przy użyciu tego samego keystore. Ich wygenerowanie trwa mniej więcej tyle samo co utworzenie pliku *`.aab`*, dlatego szacowanie jest domyślnie wyłączone. Jeśli oszacowanie się nie powiedzie, pojawi się ostrzeżenie, a pakiet zostanie utworzony jak zwykle, ale plik raportu nie zostanie zapisany.

:[Warianty budowania](../shared/build-variants.md)

### Instalowanie pakietu aplikacji Android

#### Instalowanie APK {#installing-an-apk}

Plik *`.apk`* można skopiować na urządzenie za pomocą narzędzia `adb` albo przesłać do Google Play przez [konsolę deweloperską Google Play](https://play.google.com/apps/publish/).

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### Instalowanie APK z poziomu edytora

Plik *`.apk`* możesz zainstalować i uruchomić za pomocą pól wyboru edytora <kbd>Install on connected device</kbd> i <kbd>Launch installed app</kbd> w oknie <kbd>Bundle</kbd>:

![instalowanie i uruchamianie APK](images/android/install_and_launch.png)

Aby ta funkcja działała, musisz mieć zainstalowany *ADB* oraz włączone *USB debugging* na podłączonym urządzeniu. Jeśli edytor nie potrafi wykryć lokalizacji narzędzia wiersza poleceń ADB, musisz ją wskazać w [preferencjach edytora](/manuals/editor-preferences/#tools).

#### Instalowanie AAB

Plik *.aab* można przesłać do Google Play przez [konsolę deweloperską Google Play](https://play.google.com/apps/publish/). Można też wygenerować plik *`.apk`* z pliku *.aab*, aby zainstalować go lokalnie za pomocą [Android bundletool](https://developer.android.com/studio/command-line/bundletool).

## Ślady wydajności systemu {#system-performance-traces}

W kompilacji debugowej na Androida możesz [zarejestrować ślad systemowy Perfetto](/manuals/profiling/#android-perfetto-system-traces), aby przeanalizować przydział czasu CPU, zdarzenia graficzne i dostępne dane GPU.

## Wycięcia ekranu {#display-cutouts}

`window.get_reserved_areas()` zwraca prostokąty wycięć ekranu w systemie Android 9 (poziom API 28) i nowszych. Użyj `window.get_safe_area()`, jeśli potrzebujesz prostokątnego obszaru bezpiecznego do rozmieszczenia interfejsu. Sekcja [Zarezerwowane obszary ekranu](/manuals/porting-guidelines/#reserved-screen-areas) opisuje jednostki współrzędnych, zachowanie na nieobsługiwanych platformach i odświeżanie układu po zmianie zgłaszanych obszarów.

## Zmniejszanie kodu Java i zasobów Androida za pomocą R8 {#shrinking-java-code-with-r8}

R8 zmniejsza rozmiar kodu Java przez usuwanie nieużywanego kodu, optymalizację i zaciemnianie nazw. W wersji Defold 1.14.0 lub nowszej, przy użyciu zgodnego serwera budowania Extender, usuwa również nieużywane zasoby Androida, takie jak układy, zasoby graficzne drawable i zasoby raw dostarczane przez rozszerzenia oraz ich zależności dla Androida. Zasoby gry Defold znajdujące się w archiwum gry nie są przetwarzane przez R8.

### Włączanie R8 {#enabling-r8}

Wybierz `/builtins/manifests/android/dmengine.keep` w **Android ▸ R8 Keep Rules** w pliku *game.project*. Pozwala to bezpośrednio użyć domyślnych reguł silnika Defold:

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Upewnij się, że każde rozszerzenie zawierające kod Java dostarcza plik `.keep` dla klas potrzebnych w czasie działania. Podczas budowania reguły rozszerzeń są łączone z wybranymi regułami projektu. Po włączeniu R8 przetestuj na urządzeniu kompilację wydania.

Pozostawienie pustego pola **R8 Keep Rules** oznacza użycie D8 bez usuwania nieużywanego kodu. Włączenie R8 wymaga usługi budowania natywnych rozszerzeń, nawet w projekcie, który takich rozszerzeń nie zawiera.

Usuwanie nieużywanych zasobów Androida jest włączane tym samym ustawieniem **R8 Keep Rules**; nie ma dla niego osobnego ustawienia projektu. Starsze wersje SDK Defold obsługują usuwanie przez R8 wyłącznie nieużywanego kodu.

### Dodawanie reguł do rozszerzenia {#adding-rules-to-an-extension}

Reguły zachowywania klas rozszerzenia należy umieścić w jego katalogu `manifests/android`, obok `build.gradle`. Sposób dodawania pliku i zachowywania klas Java rozszerzenia opisano w sekcji [reguły R8 dla rozszerzeń Androida](/manuals/extensions/#r8-keep-rules-for-android).

### Zachowywanie zasobów Androida {#keeping-android-resources}

Zasoby wyszukiwane dynamicznie według nazwy mogą wymagać jawnych reguł zachowywania. Zasoby Androida korzystają z pliku XML z `tools:keep`, niezależnie od reguł `.keep` dla klas Java. Na przykład rozszerzenie może zachować zasób raw o nazwie `dynamic_data`, dodając plik `/myextension/res/android/res/raw/com_example_myextension_keep.xml`:

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

Używaj unikalnej nazwy pliku XML z regułami zachowywania dla każdego rozszerzenia, aby uniknąć konfliktów. Wartość `tools:keep` przyjmuje listę nazw zasobów rozdzielonych przecinkami i obsługuje symbole wieloznaczne `*`. Szczegóły znajdziesz w [dokumentacji reguł zachowywania zasobów Androida](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep). Po włączeniu R8 przetestuj funkcje, które dynamicznie wczytują zasoby, w kompilacji wydania.

### Zachowywanie mapowania zaciemnionych nazw {#keeping-the-obfuscation-mapping}

Włącz **Generate debug symbols** w oknie tworzenia pakietu Android lub przekaż `--with-symbols` do narzędzia Bob, aby zachować plik `mapping.txt` narzędzia R8, gdy zostanie on wygenerowany podczas budowania. Na przykład uruchom w katalogu projektu:

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

Mapowanie jest zapisywane w pliku `<binary-name>.apk.symbols/mapping.txt` obok wygenerowanego APK lub AAB. Na przykład dla projektu o tytule `My Game` powyższe polecenie tworzy plik `build/android/MyGame/MyGame.apk.symbols/mapping.txt`.

Przechowuj plik mapowania razem z dokładnie tym wydaniem, z którego pochodzi. Umożliwia on odtworzenie pierwotnych nazw Java z nazw zaciemnionych podczas analizy śladów stosu; mapowanie z innej kompilacji może dać błędne wyniki.

## Uprawnienia

Silnik Defold wymaga szeregu różnych uprawnień, aby działały wszystkie jego funkcje. Uprawnienia są definiowane w pliku `AndroidManifest.xml`, wskazanym w pliku *game.project* [plik ustawień projektu](/manuals/project-settings/#android). Więcej o uprawnieniach Androida można przeczytać w [oficjalnej dokumentacji](https://developer.android.com/guide/topics/permissions/overview). W domyślnym manifeście są wymagane następujące uprawnienia:

### android.permission.INTERNET i android.permission.ACCESS_NETWORK_STATE (Protection level: normal)
Pozwalają aplikacjom otwierać *gniazda sieciowe* i uzyskiwać informacje o sieciach. Te uprawnienia są potrzebne do korzystania z Internetu. ([oficjalna dokumentacja Androida](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) oraz ([oficjalna dokumentacja Androida](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)).

### android.permission.WAKE_LOCK (Protection level: normal)
Pozwala używać PowerManager WakeLocks, aby zapobiec usypianiu procesora lub wygaszaniu ekranu. To uprawnienie jest potrzebne do tymczasowego powstrzymania urządzenia przed przejściem w stan uśpienia podczas odbierania powiadomienia push. ([oficjalna dokumentacja Androida](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK))

## Korzystanie z AndroidX
AndroidX to duże ulepszenie oryginalnej Android Support Library, która nie jest już rozwijana. Pakiety AndroidX całkowicie zastępują Support Library, zapewniając pełną zgodność funkcji i nowe biblioteki. Większość rozszerzeń Androida w [Portalu zasobów (Asset Portal)](/assets) obsługuje AndroidX. Jeśli nie chcesz używać AndroidX, możesz je jawnie wyłączyć na rzecz starej Android Support Library, zaznaczając `Use Android Support Lib` w [manifeście aplikacji](https://defold.com/manuals/app-manifest/).

![](images/android/enable_supportlibrary.png)

## FAQ
:[Android FAQ](../shared/android-faq.md)
