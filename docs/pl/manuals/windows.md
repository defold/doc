---
title: Tworzenie aplikacji Defold na Windows
brief: Ta instrukcja opisuje, jak budować i uruchamiać aplikacje Defold na Windows
---

# Tworzenie aplikacji na Windows

Tworzenie aplikacji Defold na Windows jest prostym procesem i wymaga niewielu dodatkowych uwag.

## Backendy graficzne {#graphics-backends}

Od wersji 1.14.2 kompilacje na Windows domyślnie używają DirectX 12 (**DX12**), a w wersji 1.14.1 używają OpenGL. W polu **Graphics (Windows)** w [manifeście aplikacji](/manuals/app-manifest/#graphics) wybierz OpenGL, Vulkan lub DX12. Domyślnie dołączany jest tylko DX12. Wybierz opcję łączoną, np. **OpenGL & DX12**, aby dołączyć zapasowy backend, lub jawnie wybierz **OpenGL**, aby nadal używać go po aktualizacji. Przy automatycznym wyborze silnik może wypróbować inny dołączony backend, gdy uruchomienie grafiki się nie powiedzie. Wymuszenie backendu za pomocą `--graphics-adapter` wyłącza tę możliwość.

Domyślny silnik DX12 wymaga systemu Windows 10 lub nowszego oraz urządzenia graficznego i sterownika obsługujących DirectX 12. Dla starszych wersji Windows wymienionych w [wykazie platform obsługiwanych przez silnik](/faq/#q-what-platforms-does-defold-run-on) wybierz samo **OpenGL** w polu **Graphics (Windows)** i ponownie spakuj grę. Te systemy nie mogą korzystać z domyślnego silnika zawierającego tylko DX12. Połączenie **OpenGL & DX12** pozwala przełączyć backend na urządzeniach z zainstalowanym środowiskiem DX12. Dla systemów bez tego środowiska wybierz samo OpenGL.

## Ustawienia projektu

Konfigurację aplikacji dla Windows wykonuje się w sekcji [Windows](/manuals/project-settings/#windows) pliku ustawień *game.project*.

## Ikona aplikacji

Ikona aplikacji używana w grze na Windows musi być w formacie .ico. Plik .ico można łatwo utworzyć z pliku .png za pomocą narzędzia online, takiego jak [ICOConvert](https://www.icoconverter.com/) lub [AConvert](https://www.aconvert.com/icon/png-to-ico/). Prześlij obraz i użyj co najmniej następujących rozmiarów ikon: 16x16, 24x24, 32x32, 48x48, 256x256.

Źródło: [Microsoft - tworzenie ikon aplikacji Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### Tworzenie lokalnego pliku .ico za pomocą ImageMagick
[ImageMagick](https://www.imagemagick.org/) to darmowy, otwartoźródłowy zestaw narzędzi do edycji i przetwarzania obrazów cyfrowych.

1. Zainstaluj ImageMagick
  * Linux: Zainstaluj za pomocą `apt`
```
sudo apt install imagemagick
```
  * Windows: Pobierz z [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows):
  * macOS: Zainstaluj za pomocą `brew`:
```
brew install imagemagick
```

2. Przygotuj ikonę PNG.
3. Przekonwertuj PNG do ICO za pomocą narzędzia [convert](https://www.imagemagick.org/script/convert.php):
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## FAQ
:[FAQ dotyczące Windows](../shared/windows-faq.md)
