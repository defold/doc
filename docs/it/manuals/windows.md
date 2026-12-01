---
title: Sviluppo con Defold per la piattaforma Windows
brief: Questo manuale descrive come creare build ed eseguire applicazioni Defold su Windows
---

# Sviluppo per Windows {#windows-development}

Sviluppare applicazioni Defold per la piattaforma Windows è un processo semplice che richiede pochi accorgimenti.

## Backend grafici {#graphics-backends}

Da Defold 1.14.2, le build per Windows usano DirectX 12 (**DX12**) per impostazione predefinita. La versione 1.14.1 usa OpenGL. In **Graphics (Windows)** nel [manifest dell'applicazione](/manuals/app-manifest/#graphics) puoi selezionare OpenGL, Vulkan o DX12. La configurazione predefinita include solo DX12. Seleziona una combinazione come **OpenGL & DX12** per includere un backend alternativo oppure scegli esplicitamente **OpenGL** per continuare a usarlo dopo l'aggiornamento. Se l'inizializzazione grafica fallisce, la selezione automatica può provare un altro backend incluso. Forzare un backend con `--graphics-adapter` disabilita questo comportamento.

Il motore DX12 predefinito richiede Windows 10 o successivo e un dispositivo grafico con un driver compatibile con DirectX 12. Per le versioni precedenti di Windows elencate nella [tabella delle piattaforme supportate dal runtime](/faq/#q-what-platforms-does-defold-run-on), seleziona solo **OpenGL** in **Graphics (Windows)** e ricrea il bundle del gioco. Questi sistemi non possono usare il motore predefinito che include solo DX12. Una build combinata **OpenGL & DX12** consente di ripiegare su OpenGL sui sistemi che dispongono del runtime DX12 ma hanno una GPU incompatibile. Per i sistemi privi di tale runtime, scegli solo OpenGL.

## Impostazioni del progetto {#project-settings}

La configurazione dell'applicazione specifica per Windows si effettua nella [sezione Windows](/manuals/project-settings/#windows) del file delle impostazioni *game.project*.

## Icona dell'applicazione {#application-icon}

L'icona dell'applicazione usata per un gioco Windows deve essere in formato .ico. Puoi creare facilmente un file .ico a partire da un file .png con uno strumento online come [ICOConvert](https://www.icoconverter.com/) o [AConvert](https://www.aconvert.com/icon/png-to-ico/). Carica un'immagine e usa almeno le seguenti dimensioni per l'icona: 16x16, 24x24, 32x32, 48x48, 256x256.

Fonte: [Microsoft - Creazione delle icone delle applicazioni Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### Creazione di un file .ico in locale con la suite software ImageMagick. {#creating-ico-file-locally-using-imagemagick-software-suite}
[ImageMagick](https://www.imagemagick.org/) è una suite software gratuita e open source per modificare ed elaborare immagini digitali.

1. Installa ImageMagick
  * Linux: installa tramite `apt`
```
sudo apt install imagemagick
```
  * Windows: scarica da [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows):
  * macOS: installa tramite `brew`:
```
brew install imagemagick
```

2. Prepara la tua icona PNG.
3. Converti il PNG in ICO con lo strumento [convert](https://www.imagemagick.org/script/convert.php):
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## FAQ
:[Windows FAQ](../shared/windows-faq.md)
