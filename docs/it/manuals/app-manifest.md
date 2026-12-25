---
title: Manifest dell'applicazione
brief: Questo manuale descrive come usare il manifest dell'applicazione per escludere funzionalità dal motore.
---

# Manifest dell'applicazione {#app-manifest}

Il manifest dell'applicazione determina quali funzionalità e backend vengono integrati nel motore. È consigliabile escludere le funzionalità inutilizzate, perché questo riduce le dimensioni finali del file binario del gioco. Il manifest dell'applicazione contiene anche opzioni applicate in fase di build, come le versioni minime dei browser supportate per HTML5 e le impostazioni della memoria WebAssembly.

![](images/app_manifest/create-app-manifest.png)

## Applicazione del manifest {#applying-the-manifest}

In `game.project`, assegna il manifest nella voce **Native Extension → App Manifest**.

## Physics 2D

Seleziona l'implementazione di Box2D da includere:

* **Box2D Version 3** - Include Box2D 3. Questa opzione deve essere attivata esplicitamente e può produrre risultati di simulazione diversi rispetto all'implementazione precedente, quindi nei progetti esistenti potrebbe essere necessario ricalibrare le impostazioni della fisica.
* **Box2D (Legacy Defold version)** - Include l'implementazione precedente di Box2D di Defold. Questa è l'impostazione predefinita.
* **None** - Esclude la fisica 2D.

Le impostazioni del risolutore di Box2D dipendono dalla versione. Consulta le [impostazioni del progetto per Box2D](/manuals/project-settings/#box2d) per i dettagli.

## Physics 3D

Seleziona il motore fisico 3D da includere.

* **Bullet** - Include Bullet 3D. È l'opzione predefinita.
* **Box3D** - Include Box3D e il relativo modulo Lua `b3d`.
* **None** - Esclude la fisica 3D.

Per eseguire una simulazione 3D, imposta [Physics → Type](/manuals/project-settings/#physics) su `3D` in `game.project`. Per maggiori dettagli, consulta la [guida alla configurazione e alla migrazione a Box3D](/manuals/physics/#box3d).

## Rig + Model

Controlla le funzionalità di rig e modelli, oppure seleziona None per escludere completamente modelli e rig. (Consulta la documentazione di [`Model`](https://defold.com/manuals/model/#model-component)).


## Exclude Record

Esclude la registrazione MP4 nativa, il [modulo Lua `recorder`](/ref/recorder/) e il servizio HTTP di registrazione dalle build di debug desktop. La registrazione è già esclusa dalle build di release, headless, mobili e web. Consulta il [manuale della registrazione](/manuals/recording) per il flusso di lavoro.


## Profiler

Determina quando le funzionalità del profilatore vengono integrate nel motore:

* **Debug Only** - Include il profilatore solo nelle build di debug. Questa è l'impostazione predefinita.
* **None** - Esclude le funzionalità del profilatore da tutte le varianti di build.
* **Always** - Include il profilatore sia nelle build di debug sia in quelle di release.

L'impostazione del manifest dell'applicazione determina se il codice del profilatore viene integrato in una build. Le impostazioni nella sezione `profiler` di *game.project* controllano il comportamento del profilatore durante l'esecuzione. Scopri come usare gli strumenti disponibili nel [manuale sulla profilazione](/manuals/profiling/).


## Sound

Le impostazioni audio determinano quale sistema audio e quali decodificatori vengono integrati nel motore.

Per impostazione predefinita Defold usa il decoder Vorbis scalare. Per abilitare SIMD, modifica la sezione `context` della piattaforma di destinazione nel manifest dell’applicazione. Aggiungi `decoder_ogg` a `libs` e `decoder_ogg_nosimd` a `excludeLibs`.

### Exclude Sound

Esclude dal motore tutte le funzionalità di riproduzione audio.

### Exclude Sound Decoder: WAV

Esclude il supporto per le risorse audio WAV.

### Exclude Sound Decoder: OGG

Esclude il supporto per le risorse audio Ogg Vorbis.

### Include Sound Decoder: Opus

Include il supporto per le risorse audio Ogg Opus. Il decodificatore Opus è escluso per impostazione predefinita, quindi questa opzione deve essere attivata per poter riprodurre le risorse `.opus`. Consulta il [manuale sull'audio](/manuals/sound/) per i formati supportati.


## Exclude Input

Esclude dal motore tutta la gestione dell'input.


## Exclude GUI

Rimuove dal motore le risorse GUI, i componenti GUI e il relativo supporto Lua. Abilita questa opzione solo se il progetto non usa scene GUI o script GUI. I componenti Label rimangono disponibili. Questa opzione è disabilitata per impostazione predefinita.


## Exclude Particle FX

Rimuove le risorse degli effetti particellari, i relativi componenti e il modulo Lua `particlefx`. Rimuove anche il supporto per i nodi particellari nelle scene GUI; le scene GUI senza nodi particellari rimangono supportate. Prima di abilitare questa opzione, rimuovi i riferimenti agli effetti particellari e le chiamate alle loro API. È disabilitata per impostazione predefinita.


## Exclude Tilemaps

Rimuove le risorse tilemap, i relativi componenti e il modulo Lua `tilemap`. Abilita questa opzione solo se il progetto non usa componenti tilemap o le loro API. Le sorgenti di tile usate da altri componenti rimangono disponibili. Questa opzione è disabilitata per impostazione predefinita.


## Exclude Live Update

Esclude dal motore la [funzionalità Live Update](/manuals/live-update).


## Exclude Image

Esclude dal motore il modulo di script `image` [collegamento](https://defold.com/ref/image/).


## Exclude Types

Esclude dal motore il modulo di script `types` [collegamento](https://defold.com/ref/types/).


## Exclude Basis Transcoder

Esclude dal motore la [libreria di compressione delle texture](/manuals/texture-profiles) Basis Universal.


## Use Android Support Lib

Usa la libreria deprecata Android Support Library al posto di Android X. [Ulteriori informazioni](https://defold.com/manuals/android/#using-androidx).


## Graphics

Seleziona i backend grafici da includere per ogni piattaforma. Una scelta combinata include più backend, consentendo al motore di usarne un altro quando quello preferito non è disponibile. Includere più backend aumenta le dimensioni del motore.

Windows e Linux usano campi separati. L'opzione **DX12** seleziona DirectX 12 su Windows.

| Campo | Piattaforme | Opzioni | Predefinito |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

Le impostazioni predefinite per Linux e Windows riportate nella tabella si applicano a partire da Defold 1.14.2. Nella versione 1.14.1, Linux usa OpenGL per impostazione predefinita (OpenGL ES su ARM64) e Windows usa OpenGL. Per continuare a usare un determinato backend dopo l'aggiornamento, selezionalo esplicitamente nel manifest dell'applicazione.

Su Linux, la combinazione predefinita dà la precedenza a Vulkan e ripiega su OpenGL su x86-64 o su OpenGL ES su ARM64. L'opzione **OpenGL** su Linux ARM64 usa il backend OpenGL ES. Anche la combinazione predefinita per Android dà la precedenza a Vulkan e ripiega su OpenGL ES. Per impostazione predefinita Windows include solo DX12. Per includere un backend alternativo, seleziona una combinazione come **OpenGL & DX12**.

Da Defold 1.14.2, se il backend preferito non riesce ad aprire la finestra o a creare il contesto grafico, la selezione automatica prova un altro backend supportato, purché incluso nel motore. Un argomento esplicito del motore come `--graphics-adapter=vulkan` richiede solo quel backend e disabilita il passaggio automatico a un'alternativa. Non può aggiungere un backend escluso dal manifest.

macOS usa il backend Metal nativo per impostazione predefinita. L'opzione **Vulkan** su macOS e iOS usa Vulkan tramite MoltenVK. Il simulatore iOS (`arm64_sim-ios`) usa sempre Metal, indipendentemente dall'opzione **Graphics (iOS)** scelta per i dispositivi.

## Use full text layout system

Se abilitata (`true`), include il sistema completo di layout del testo per la composizione tipografica, comprese le lingue scritte da destra a sinistra. Abilita questa opzione per generare a runtime i font TrueType (`.ttf`) o OpenType (`.otf`) e imposta *Glyph Generation* su **Dynamic** in ogni risorsa font che ne ha bisogno. La generazione dinamica supporta sia la modalità **SDF** sia **Vector**. Per ulteriori informazioni, consulta il [manuale dei font](/manuals/font/#enabling-runtime-fonts).


## Use Rich Text

Include l'analisi del testo formattato e gli effetti di stile per le etichette e il testo GUI. Questa opzione è abilitata per impostazione predefinita. Disabilitala per ridurre le dimensioni del motore quando al progetto serve soltanto testo semplice. Le etichette e il testo GUI rimangono supportati, ma il markup viene visualizzato come testo semplice senza applicare formattazione o effetti.


## Versioni minime dei browser {#minimum-browser-versions}

I campi YAML **`minSafariVersion`**, **`minFirefoxVersion`** e **`minChromeVersion`** specificano le versioni minime dei browser a cui si rivolge Emscripten. I valori predefiniti attuali e le versioni minime supportate differiscono tra le destinazioni senza e con supporto ai thread:

| Destinazione | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

Specifica i valori sostitutivi nel contesto della destinazione interessata. La destinazione con supporto ai thread ha anche ulteriori [requisiti di hosting](/manuals/html5/#creating-html5-bundle). Consulta il riferimento delle impostazioni di Emscripten per [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version), [`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version) e [`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version).

## Memoria iniziale (HTML5) {#initial-memory-html5}
Nome del campo YAML: **`initialMemory`**
Valore predefinito: **33554432**

La quantità iniziale di memoria allocata per l'applicazione web, in byte. Il valore deve essere un multiplo della dimensione di pagina di WebAssembly (64 KiB). Consulta l'impostazione [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory) di Emscripten.

Questa opzione fornisce il valore predefinito in fase di compilazione. Il valore [`html5.heap_size`](/manuals/html5/#heap-size) in *game.project* lo sostituisce durante l'esecuzione.

## Dimensione dello stack (HTML5) {#stack-size-html5}
Nome del campo YAML: **`stackSize`**
Valore predefinito: **5242880**

La dimensione dello stack dell'applicazione, in byte. Consulta l'impostazione [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size) di Emscripten.
