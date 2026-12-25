---
title: Impostazioni di Live Update (deprecate)
brief: Per creare nuovi pacchetti usa i manifest degli archivi. Questo manuale descrive le impostazioni precedenti di Live Update e il comportamento a runtime comune alle due procedure.
---

# Live Update

::: important
**Procedura deprecata.** La procedura di creazione dei pacchetti tramite `liveupdate.settings` descritta di seguito è deprecata. Per i nuovi progetti, usa i [manifest degli archivi](/manuals/archive-manifest/). L'API di runtime di Live Update rimane supportata e consente di montare i contenuti prodotti con entrambe le procedure.
:::

Quando crea il bundle di un gioco, Defold inserisce tutte le risorse del gioco nel pacchetto risultante, specifico per la piattaforma. Nella maggior parte dei casi questa è la soluzione preferibile, perché il motore in esecuzione ha accesso immediato a tutte le risorse e può caricarle rapidamente dall'archiviazione. In alcuni casi, tuttavia, potresti voler rimandare il caricamento delle risorse a una fase successiva. Per esempio:

- Il tuo gioco è composto da una serie di episodi e vuoi includere soltanto il primo, affinché i giocatori possano provarlo prima di decidere se proseguire con il resto del gioco.
- Il tuo gioco è destinato a HTML5. Nel browser, caricare un'applicazione dall'archiviazione significa dover scaricare l'intero pacchetto dell'applicazione prima dell'avvio. Su una piattaforma di questo tipo potresti voler inviare un pacchetto iniziale minimo e avviare rapidamente l'applicazione prima di scaricare le altre risorse del gioco.
- Il tuo gioco contiene risorse molto grandi (immagini, video ecc.) di cui vuoi rimandare il download fino al momento in cui stanno per essere mostrate nel gioco. Questo permette di ridurre le dimensioni dell'installazione.

La funzionalità Live Update estende il concetto di proxy di collezione (collection proxy) con un meccanismo che consente al runtime di recuperare e memorizzare nel bundle dell'applicazione risorse escluse intenzionalmente dal bundle durante la build.

## Manifest degli archivi {#archive-manifests}

Consulta il [manuale sui manifest degli archivi](/manuals/archive-manifest/) per i pacchetti, la selezione dei file, le regole Add/Remove, la compressione e la generazione di pacchetti separati. Il manuale si conclude con un esempio illustrato che mostra come creare un pacchetto di episodi. Entrambe le procedure usano la stessa [API di runtime per scaricare e montare i pacchetti](/manuals/live-update-scripting/).

## Impostazioni precedenti di Live Update {#legacy-live-update-settings}

I progetti possono ancora usare un file `liveupdate.settings` e la proprietà **Exclude** dei proxy di collezione. Questa procedura è deprecata. Seleziona il file delle impostazioni in **Live Update → Settings** in *game.project*. Cancella questa selezione prima di scegliere un manifest degli archivi.

Defold 1.14.3 ha rimosso l'opzione **Supported Engine Versions**. Se la voce `liveupdate.supported-versions` esiste già, l'editor la conserva come impostazione definita dall'utente. Bob la ignora e non scrive più gli hash delle versioni del motore nei manifest.

1. Seleziona **Exclude** sui proxy di collezione di cui vuoi pubblicare separatamente i contenuti. Le risorse necessarie anche a Base rimangono nell'applicazione.
2. Apri <kbd>Project ▸ Live Update Settings...</kbd> e scegli **Zip** (opzione predefinita) o **Folder**. Configura il percorso di esportazione nel file delle impostazioni.
3. Abilita **Publish Live Update content** nella finestra di creazione del bundle. Viene esportato un unico pacchetto esterno, che puoi selezionare anche con Bob tramite `--package liveupdate`. Il manifest `liveupdate.game.dmanifest` pubblicato con questa procedura conserva l'elenco delle risorse necessarie alla distribuzione. Il manifest dell'applicazione omette le voci presenti esclusivamente nel pacchetto esterno.

Crea il bundle e avvia l'applicazione per verificare la distribuzione dei pacchetti. Il comando <kbd>Project ▸ Build</kbd> esegue il gioco usando i contenuti della directory di output della build dell'editor.

## Live Update su Android {#live-update-on-android}

Puoi usare Play Asset Delivery per scaricare e montare contenuti Live Update. Per saperne di più, consulta [il manuale ufficiale](https://defold.com/extension-pad/).

## Verifica dei contenuti {#content-verification}

`liveupdate.add_mount()` non verifica la versione del motore. Includi in ogni pacchetto un file di versione con un percorso di risorsa univoco. Una volta montato il pacchetto, leggi il file con `sys.load_resource()` prima di caricare il contenuto.

Se la versione è incompatibile, chiama `liveupdate.remove_mount()` e scarica un pacchetto compatibile. Ripeti il controllo quando monti un pacchetto salvato all’avvio del gioco. Vedi [come verificare la versione di ogni pacchetto](/manuals/live-update-scripting/#get-mounts).

## Punti di montaggio {#mounts}

Il sistema Live Update può usare più archivi di contenuti contemporaneamente.
Ogni archivio viene "montato" nel sistema delle risorse del motore, con un nome e una priorità.

Se due archivi contengono lo stesso file `sprite.texturec`, il motore caricherà il file dal punto di montaggio con la priorità più alta.

Quando smonti un archivio, le risorse caricate per intero restano in memoria finché non vengono liberate. Mantieni l'archivio montato finché il motore deve ancora leggervi dei dati, ad esempio durante la [riproduzione di audio in streaming](/manuals/sound-streaming/).

I punti di montaggio sono attivi soltanto per la sessione corrente del motore. Dopo un riavvio, l'applicazione deve chiamare nuovamente `liveupdate.add_mount()` per ogni pacchetto di cui ha bisogno. Memorizza la posizione del pacchetto, il nome del punto di montaggio e la priorità in dati persistenti gestiti dall'applicazione se queste scelte devono essere mantenute tra una sessione e l'altra.

::: sidenote
Montare un archivio Zip o una cartella non li copia né li sposta. I contenuti montati devono rimanere nella posizione specificata finché il punto di montaggio è in uso.
:::

## Usare Live Update negli script {#scripting-with-live-update}

Per usare effettivamente i contenuti di Live Update, devi scaricare e montare i dati nel gioco.
Per approfondire, consulta la guida su come [usare Live Update negli script](/manuals/live-update-scripting).

## Accorgimenti durante lo sviluppo {#development-caveats}

Debug
: Quando esegui una versione del gioco distribuita come bundle, non hai accesso diretto a una console. Questo crea problemi per il debug. Puoi però eseguire l'applicazione dalla riga di comando o facendo doppio clic direttamente sull'eseguibile nel bundle:

  ![Esecuzione di un'applicazione da un bundle](images/live-update/run-bundle.png)

  Ora il gioco si avvia con una finestra della shell che mostra l'output di tutte le istruzioni `print()`:

  ![Output della console](images/live-update/run-bundle-console.png)

Forzare un nuovo download delle risorse
: Lo sviluppatore può scaricare i contenuti in qualsiasi file o cartella desideri, ma spesso si trovano all'interno del percorso dell'applicazione. La posizione della cartella di supporto dell'applicazione dipende dal sistema operativo. Puoi trovarla con `print(sys.get_save_file("", ""))`. Per forzare un download, rimuovi il pacchetto scaricato e la voce corrispondente da qualsiasi stato gestito dall'applicazione. Non esiste un elenco dei punti di montaggio gestito dal motore da eliminare; i punti di montaggio non persistono dopo un riavvio.

  ![Archiviazione locale](images/live-update/local-storage.png)
