---
title: Sviluppo con Defold per la piattaforma Android
brief: Questo manuale descrive come creare build ed eseguire applicazioni Defold sui dispositivi Android
---

# Sviluppo per Android {#android-development}

I dispositivi Android consentono di eseguire liberamente le proprie applicazioni. È molto semplice creare una build del gioco e copiarla su un dispositivo Android. Questo manuale illustra i passaggi necessari per creare un bundle del gioco per Android. Durante lo sviluppo, spesso è preferibile eseguire il gioco tramite l'[applicazione di sviluppo](/manuals/dev-app), poiché consente di ricaricare a caldo contenuti e codice direttamente sul dispositivo.

## Processo di firma per Android e Google Play {#android-and-google-play-signing-process}

Android richiede che tutti gli APK siano firmati digitalmente con un certificato prima di essere installati su un dispositivo o aggiornati. Se utilizzi gli Android App Bundle, devi firmare solo il bundle dell'applicazione prima di caricarlo nella Play Console; [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) si occupa del resto. Puoi comunque firmare manualmente l'applicazione per caricarla su Google Play, su altri store di applicazioni o per distribuirla al di fuori di qualsiasi store.

Quando crei un bundle di un'applicazione Android dall'editor Defold o dallo [strumento a riga di comando](/manuals/bob), puoi fornire un keystore (contenente il certificato e la chiave) e la relativa password, che verranno utilizzati per firmare l'applicazione. Se non li fornisci, Defold genera un keystore di debug e lo utilizza per firmare il bundle dell'applicazione.

::: important
Non caricare **mai** l'applicazione su Google Play se è stata firmata con un keystore di debug. Utilizza sempre un keystore dedicato che hai creato personalmente.
:::

## Creazione di un keystore {#creating-a-keystore}

::: sidenote
Defold utilizza un keystore per il processo di firma Android. [Ulteriori informazioni sono disponibili in questo post sul forum](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084).
:::

Puoi creare un keystore [utilizzando Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key) oppure da un terminale/prompt dei comandi:

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

Questo comando crea un file keystore chiamato `mykeystore.keystore`, contenente una chiave e un certificato. L'accesso alla chiave e al certificato sarà protetto dalla password `5Up3r_53cR3t`. La chiave e il certificato saranno validi per 25 anni (9125 giorni). La chiave e il certificato generati saranno identificati dall'alias `myAlias`.

::: important
Assicurati di conservare il keystore e la relativa password in un luogo sicuro. Se firmi e carichi personalmente le applicazioni su Google Play e perdi il keystore o la sua password, non potrai più aggiornare l'applicazione su Google Play. Puoi evitare questo problema utilizzando Google Play App Signing e lasciando che sia Google a firmare le applicazioni per te.
:::


## Creazione di un bundle di un'applicazione Android {#creating-an-android-application-bundle}

L'editor consente di creare facilmente un bundle autonomo del gioco. Prima di creare il bundle, puoi specificare le icone da utilizzare per l'applicazione, impostare il codice di versione e altri parametri nel [file delle impostazioni del progetto](/manuals/project-settings/#android) *game.project*.

Per creare il bundle, seleziona <kbd>Project ▸ Bundle... ▸ Android Application...</kbd> dal menu.

Se vuoi che l'editor crei automaticamente certificati di debug casuali, lascia vuoti i campi *Keystore* e *Keystore password*:

![Firma del bundle Android](images/android/sign_bundle.png)

Se vuoi firmare il bundle con un keystore specifico, indica *Keystore* e *Keystore password*. Il file *Keystore* deve avere l'estensione `.keystore`, mentre la password deve essere salvata in un file di testo con estensione `.txt`. Puoi anche specificare una *Key password* se la chiave nel keystore utilizza una password diversa da quella del keystore stesso:

![Firma del bundle Android](images/android/sign_bundle2.png)

Defold supporta la creazione di file APK e AAB. Seleziona APK o AAB dal menu a discesa *Bundle Format*.

Premi <kbd>Create Bundle</kbd> dopo aver configurato le impostazioni del bundle dell'applicazione. Ti verrà quindi chiesto di specificare dove creare il bundle sul computer.

![File del pacchetto dell'applicazione Android](images/android/apk_file.png)

### Stimare le dimensioni del download da Google Play {#estimating-the-google-play-download-size}

Google Play non distribuisce il file *`.aab`* ai giocatori. Genera APK ottimizzati per ogni configurazione del dispositivo, quindi il download ricevuto dal giocatore è più piccolo del file *`.aab`* o dell'APK universale *`.apk`*. Seleziona la casella di controllo *Estimate download size* nella finestra di dialogo Bundle per ottenere una stima delle dimensioni del download quando viene creato il bundle. La stima funziona per entrambi i formati di bundle, APK e AAB.

![Stima delle dimensioni del download](images/android/sign_bundle.png)

La stima viene stampata nella console:

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

Viene anche salvata come `download_size.json` nella cartella di output del bundle. Il file contiene le dimensioni minime e massime del download in byte per tutte le configurazioni dei dispositivi, oltre allo stesso intervallo per ogni architettura CPU:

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

Quando crei un bundle dalla riga di comando, passa il percorso del file di report a [Bob](/manuals/bob) con `--download-size-report <path>`. Questo permette di monitorare nel tempo le dimensioni del download del gioco nell'integrazione continua.

La stima viene calcolata con [bundletool](https://developer.android.com/tools/bundletool) a partire dagli APK che Google Play genererebbe dal bundle, firmati con lo stesso keystore. La loro generazione richiede circa lo stesso tempo della creazione del file *`.aab`*, per questo la stima è disattivata per impostazione predefinita. Se la stima non riesce, viene stampato un avviso e il bundle viene creato come di consueto, ma non viene scritto alcun file di report.

:[Build Variants](../shared/build-variants.md)

### Installazione di un bundle di un'applicazione Android {#installing-an-android-application-bundle}

#### Installazione di un APK {#installing-an-apk}

Un file *`.apk`* può essere copiato sul dispositivo con lo strumento `adb`, oppure caricato su Google Play tramite la [console per sviluppatori di Google Play](https://play.google.com/apps/publish/).

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### Installazione di un APK dall'editor {#installing-an-apk-using-editor}

Puoi installare e avviare un file *`.apk`* utilizzando le caselle di controllo "Install on connected device" e "Launch installed app" dell'editor nella finestra di dialogo Bundle:

![Installazione e avvio dell'APK](images/android/install_and_launch.png)

Per utilizzare questa funzionalità, devi avere *ADB* installato e *USB debugging* abilitato sul dispositivo collegato. Se l'editor non riesce a rilevare il percorso di installazione dello strumento a riga di comando ADB, devi specificarlo in [Preferences](/manuals/editor-preferences/#tools).

#### Installazione di un AAB {#installing-an-aab}

Un file *.aab* può essere caricato su Google Play tramite la [console per sviluppatori di Google Play](https://play.google.com/apps/publish/). Puoi anche generare un file *`.apk`* da un file *.aab* per installarlo localmente utilizzando [Android bundletool](https://developer.android.com/studio/command-line/bundletool).

## Tracce di sistema {#system-performance-traces}

Usa una build di debug per Android per [registrare una traccia di sistema con Perfetto](/manuals/profiling/#android-perfetto-system-traces) ed esaminare la pianificazione della CPU, gli eventi grafici e i dati disponibili per la GPU.

## Ritagli dello schermo {#display-cutouts}

`window.get_reserved_areas()` restituisce i rettangoli dei ritagli dello schermo su Android 9 (livello API 28) e versioni successive. Usa `window.get_safe_area()` quando ti serve un rettangolo sicuro per il layout. Consulta [Aree riservate dello schermo](/manuals/porting-guidelines/#reserved-screen-areas) per le unità delle coordinate, il comportamento sulle piattaforme non supportate e come aggiornare il layout quando cambiano le aree riportate.

## Ridurre il codice Java e le risorse Android con R8 {#shrinking-java-code-with-r8}

R8 riduce le dimensioni del codice Java eliminando quello inutilizzato, ottimizzandolo e offuscandolo. Con Defold 1.14.0 o versioni successive e un server di build Extender compatibile, rimuove anche le risorse Android inutilizzate, come layout, drawable e risorse raw fornite dalle estensioni e dalle loro dipendenze Android. Le risorse di gioco Defold contenute nell'archivio del gioco non vengono elaborate da R8.

### Abilitare R8 {#enabling-r8}

Seleziona `/builtins/manifests/android/dmengine.keep` in **Android ▸ R8 Keep Rules** in *game.project*. In questo modo vengono usate direttamente le regole predefinite di Defold:

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Assicurati che ogni estensione con codice Java fornisca un file `.keep` per le classi necessarie a runtime. Durante la build, le regole delle estensioni vengono combinate con quelle selezionate per il progetto. Dopo aver abilitato R8, prova una build di release su un dispositivo.

Lasciando vuoto **R8 Keep Rules**, viene usato D8 senza rimuovere il codice inutilizzato. Abilitando R8 viene utilizzato il servizio di build delle estensioni native, anche per un progetto privo di estensioni native.

La rimozione delle risorse Android inutilizzate è abilitata dalla stessa impostazione **R8 Keep Rules**; non esiste un'impostazione separata del progetto. Gli SDK Defold precedenti mantengono la rimozione tramite R8 del solo codice inutilizzato.

### Aggiungere regole a un'estensione {#adding-rules-to-an-extension}

Le regole di conservazione di un'estensione vanno nella sua directory `manifests/android`, accanto a `build.gradle`. Consulta [Regole di conservazione R8 per le estensioni Android](/manuals/extensions/#r8-keep-rules-for-android) per sapere come aggiungere un file e conservare le classi Java dell'estensione.

### Conservare le risorse Android {#keeping-android-resources}

Le risorse cercate dinamicamente per nome possono richiedere regole di conservazione esplicite. Per le risorse Android si usa un file XML con `tools:keep`, separato dalle regole `.keep` per le classi Java. Per esempio, un'estensione può conservare una risorsa raw chiamata `dynamic_data` aggiungendo `/myextension/res/android/res/raw/com_example_myextension_keep.xml`:

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

Usa un nome di file univoco per il file XML di conservazione di ogni estensione, per evitare conflitti. Il valore di `tools:keep` accetta un elenco di nomi di risorse separati da virgole e supporta i caratteri jolly `*`. Per i dettagli, consulta la [documentazione Android sulle regole di conservazione delle risorse](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep). Dopo aver abilitato R8, prova in una build di release le funzionalità che caricano risorse dinamicamente.

### Conservare la mappatura dell'offuscamento {#keeping-the-obfuscation-mapping}

Abilita **Generate debug symbols** nella finestra di creazione dei bundle Android oppure passa `--with-symbols` a Bob per conservare il file `mapping.txt` di R8, quando viene prodotto dalla build. Per esempio, dalla directory del progetto:

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

La mappatura viene salvata come `<binary-name>.apk.symbols/mapping.txt` accanto all'APK o all'AAB generato. Per esempio, con il titolo del progetto `My Game`, il comando precedente produce `build/android/MyGame/MyGame.apk.symbols/mapping.txt`.

Conserva il file di mappatura insieme alla precisa release da cui proviene. Permette di risalire dai nomi Java offuscati a quelli originali per interpretare le tracce dello stack; una mappatura di una build diversa può dare risultati errati.

## Autorizzazioni {#permissions}

Il motore Defold richiede diverse autorizzazioni affinché tutte le sue funzionalità possano operare. Le autorizzazioni sono definite in `AndroidManifest.xml`, specificato nel [file delle impostazioni del progetto](/manuals/project-settings/#android) *game.project*. Puoi approfondire le autorizzazioni Android nella [documentazione ufficiale](https://developer.android.com/guide/topics/permissions/overview). Il manifest predefinito richiede le seguenti autorizzazioni:

### android.permission.INTERNET e android.permission.ACCESS_NETWORK_STATE (Livello di protezione: normal) {#androidpermissioninternet-and-androidpermissionaccess_network_state-protection-level-normal}
Consente alle applicazioni di aprire *socket di rete* e di accedere alle informazioni sulle reti. Queste autorizzazioni sono necessarie per l'accesso a Internet. ([Documentazione ufficiale di Android](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) e ([Documentazione ufficiale di Android](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)).

### android.permission.WAKE_LOCK (Livello di protezione: normal) {#androidpermissionwake_lock-protection-level-normal}
Consente di utilizzare i WakeLock di PowerManager per impedire la sospensione del processore o l'oscuramento dello schermo. Questa autorizzazione è necessaria per impedire temporaneamente al dispositivo di entrare in sospensione durante la ricezione di una notifica push. ([Documentazione ufficiale di Android](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK))


## Utilizzo di AndroidX {#using-androidx}
AndroidX rappresenta un importante miglioramento rispetto alla libreria Android Support Library originale, che non è più mantenuta. I pacchetti AndroidX sostituiscono completamente la Support Library, offrendo le stesse funzionalità e nuove librerie. La maggior parte delle estensioni Android nell'[Asset Portal](/assets) supporta AndroidX. Se non vuoi utilizzare AndroidX, puoi disabilitarlo esplicitamente a favore della vecchia Android Support Library selezionando `Use Android Support Lib` nel [manifest dell'applicazione](https://defold.com/manuals/app-manifest/).

![](images/android/enable_supportlibrary.png)

## FAQ
:[Android FAQ](../shared/android-faq.md)
