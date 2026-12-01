---
title: Manifest degli archivi
brief: Organizza i contenuti del gioco in pacchetti tramite regole ordinate, preimpostazioni di compressione e generazione di pacchetti separati.
---

# Manifest degli archivi {#archive-manifests}

Un manifest degli archivi (`.archivemanifest`) descrive come suddividere le risorse del gioco in archivi. Contiene **pacchetti**, che raggruppano le risorse da distribuire, e **regole**, che stabiliscono quali file e dipendenze appartengono a ogni pacchetto.

Usa un manifest degli archivi per distribuire insieme all'applicazione i contenuti necessari all'avvio del gioco. I giocatori potranno scaricare altri episodi o eventi stagionali quando servono. Questo può ridurre le dimensioni del download iniziale e permette al gioco di scegliere quali contenuti facoltativi scaricare in seguito.

## Pacchetti {#packages}

Un pacchetto è un gruppo di risorse di runtime identificato da un nome. Le sue impostazioni di compressione determinano come vengono memorizzate le risorse. Defold determina automaticamente il contenuto del pacchetto speciale **Base** e lo include nel bundle dell'applicazione. Puoi usare le regole per scegliere il contenuto di altri pacchetti e generarli separatamente:

| Pacchetto | Scopo |
| --- | --- |
| **Base** | Defold include questo pacchetto nel bundle dell'applicazione, così il suo contenuto è disponibile all'avvio del gioco. Inserisci qui i contenuti necessari all'avvio, come la collezione principale, la schermata di caricamento, i menu e il codice che scarica gli altri pacchetti. |
| **Altri pacchetti** | Conservano i contenuti separatamente dall'applicazione. Usali per gruppi di episodi, asset condivisi da più episodi scaricabili o eventi stagionali. Puoi scaricare e montare i pacchetti ZIP a runtime. |

Quando abiliti i pacchetti separati durante la creazione del bundle, le risorse selezionate per questi pacchetti vengono rimosse da Base. Gli altri contenuti raggiungibili dalle radici della build del progetto rimangono in Base. Le risorse necessarie all'avvio rimangono sempre in **Base**, anche se una regola le aggiunge a un altro pacchetto.

Usa i [proxy di collezione](/manuals/collection-proxy/) per rimandare il caricamento delle collezioni finché non sono disponibili i rispettivi pacchetti. Una risorsa a cui fanno riferimento direttamente i contenuti di avvio potrebbe dover rimanere in Base. Quando selezioni un manifest degli archivi, sono le sue regole a stabilire a quali pacchetti appartengono le risorse. L'opzione **Exclude** dei proxy di collezione non influisce su questa assegnazione.

Dopo che il gioco ha scaricato e montato un pacchetto, Defold può accedere alle sue risorse. Il gioco deve quindi caricare tramite un proxy la collezione che usa queste risorse.

## Regole e selezione dei file {#rules-and-file-selection}

Ogni pacchetto esterno ha un elenco ordinato di regole. Ogni regola specifica un'operazione (**Operation**), a scelta tra **Add** e **Remove**, e una destinazione (**Target**), a scelta tra **Path** e **Package**.

- **Path** seleziona i file del progetto tramite un'espressione regolare Java che deve corrispondere all'intero percorso del file sorgente, inclusa la `/` iniziale. Per selezionare il contenuto di una cartella, specifica un'espressione che corrisponda ai percorsi al suo interno.
- **Package** seleziona il contenuto finale di un altro pacchetto identificato dal nome. Puoi così riutilizzare una selezione o rimuovere i contenuti condivisi da un altro pacchetto.

Per esempio:

| Espressione per il percorso | Selezione |
| --- | --- |
| `/episodes/00/episode[.]collection` | Un singolo file sorgente di una collezione. |
| `/episodes/00/.*` | Tutti i file sotto `/episodes/00/`, comprese le sottocartelle. |
| `/episodes/0[0-9]/.*` | Tutti i file nelle cartelle degli episodi da 00 a 09. |
| `/events/halloween/.*` | Tutti i file nella cartella dell'evento di Halloween. |

Queste espressioni seguono la sintassi delle espressioni regolari. `.*` corrisponde a qualsiasi sequenza di caratteri e `[.]` a un punto letterale. Ogni percorso seleziona file sorgente. Le risorse aggiunte a un pacchetto dipendono da come Defold elabora questi file durante la build.

### File sorgente e file generati {#source-files-and-their-outputs}

La pipeline di build elabora i file sorgente di Defold, come `.collection`, `.go`, `.script` e `.atlas`. Durante la build, Bob analizza i sorgenti selezionati, segue i riferimenti alle risorse e li compila. La selezione per il pacchetto raccoglie **tutti i file di runtime** prodotti per ciascun sorgente, inclusi quelli generati, e i file compilati delle sue dipendenze di runtime.

Per esempio, se selezioni una collezione, Defold aggiunge la collezione compilata, gli oggetti di gioco a cui fa riferimento, i componenti, gli script e le altre risorse necessarie. Se selezioni un atlas, Defold aggiunge i dati compilati dell'atlas e le texture generate. Un singolo sorgente può quindi aggiungere più file a un pacchetto.

Le dipendenze possono trovarsi al di fuori della cartella selezionata dalla regola. Per esempio, se selezioni `/episodes/00/episode[.]collection`, Defold può includere anche risorse di `/common/` a cui fa riferimento la collezione. Non serve elencare ogni dipendenza in una regola separata.

### File senza compilatore {#files-without-a-compiler}

I file per cui non è registrato un compilatore di risorse, come i normali file `.txt` o `.json`, vengono aggiunti **così come sono**. Il contenuto e il percorso della risorsa vengono conservati. Bob non ne analizza il contenuto alla ricerca di dipendenze da altre risorse.

Per esempio, dopo aver montato un pacchetto che contiene `/episodes/00/description.txt`, il gioco può leggere il file a quel percorso con `sys.load_resource()`. Basta selezionare il file con una regola. Non occorre elencarlo anche in `project.custom_resources`. Defold applica comunque al file le impostazioni di compressione del pacchetto.

## Comporre i pacchetti con Add e Remove {#compose-packages-with-add-and-remove}

Defold elabora le regole di ciascun pacchetto dall'alto verso il basso:

1. **Add** include i file generati e le dipendenze selezionati, oppure il contenuto del pacchetto a cui la regola fa riferimento.
2. **Remove** sottrae la selezione dal contenuto corrente del pacchetto.
3. Con una regola **Add** successiva puoi includere risorse rimosse da una regola precedente.

Una regola **Remove** modifica solo il pacchetto corrente. Le risorse rimangono nel pacchetto a cui la regola fa riferimento e i file del progetto vengono conservati. Quando fai riferimento a un altro pacchetto, Defold ne usa il contenuto finale, indipendentemente dalla sua posizione nella vista *Outline*.

### Episodi ed eventi stagionali {#episodes-and-seasonal-events}

Supponi che il gioco includa molti episodi e due eventi stagionali. Mantieni in Base il menu di avvio e il codice che scarica i contenuti. Inserisci i contenuti comuni agli episodi scaricabili e agli eventi sotto `/common/` e assegna una cartella a ogni episodio o evento.

Puoi comporre i pacchetti in questo modo:

| Pacchetto | Regole in ordine |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, poi **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, poi **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, poi **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, poi **Remove Package** `common` |

Per ogni pacchetto di episodi o eventi, Defold aggiunge prima le risorse selezionate e le relative dipendenze, comprese le risorse condivise. Sottrae quindi il contenuto di `common` dal pacchetto. I contenuti condivisi restano disponibili nel pacchetto separato `common`, scaricabile a parte.

Per giocare, per esempio, all'episodio 07, scarica e monta `common` ed `episodes_00_09`. Ad Halloween, scarica e monta anche `halloween` quando servono i suoi contenuti. I giocatori non devono scaricare gli altri pacchetti di episodi.

Una risorsa può appartenere a più pacchetti. Defold non assegna automaticamente una risorsa condivisa a un unico pacchetto. Usa regole Remove per evitare di duplicare i contenuti tra pacchetti.

Puoi anche riunire più pacchetti per distribuirli insieme. Per esempio, aggiungi tre regole Add Package a un pacchetto `holiday_bundle` e seleziona `common`, `episodes_00_09` e `halloween`. Defold ne riunisce i contenuti in `holiday_bundle`, includendo ogni risorsa una sola volta. Puoi così offrire un unico download in aggiunta ai pacchetti più piccoli.

Il gioco sceglie quali pacchetti scaricare e montare. Se rimuovi i contenuti condivisi dal pacchetto di un episodio, il gioco deve montare anche il pacchetto condiviso prima di caricare l'episodio. Defold non scarica né monta automaticamente i pacchetti in base a metadati esterni sulle dipendenze.
Attendi che le callback confermino il montaggio prima di caricare i contenuti.
Al riavvio dell'applicazione, monta nuovamente i pacchetti richiesti.

Per la procedura a runtime, consulta [Utilizzo di Live Update tramite script](/manuals/live-update-scripting/).

### Convalida delle regole e anteprima {#rule-validation-and-preview}

Per le regole Path, **No matches** stabilisce cosa accade quando un'espressione valida non corrisponde ad alcun file. Puoi scegliere **Warn** (predefinito), **Error** o **Ignore**. Defold segnala come errori i riferimenti a pacchetti mancanti, i riferimenti circolari e le espressioni non valide.

Usa la vista **Packages** del manifest per esaminare Base e gli altri pacchetti. Seleziona una risorsa per vederne il sorgente e le regole che ne hanno determinato l'inclusione. Usa **Search resources in all packages** per trovare i pacchetti che la contengono. L'editor genera l'anteprima dal proprio grafo delle dipendenze. Per verificare l'esatto contenuto compilato per la piattaforma di destinazione, consulta il report del bundle.

## Compressione del contenitore e dei file {#container-and-file-compression}

In **Compression Types**, il manifest degli archivi contiene due gruppi indipendenti di preimpostazioni con nome. Ogni pacchetto esterno seleziona una preimpostazione per **Container Compression** e una per **File Compression**. Più pacchetti possono condividere le stesse preimpostazioni.

### Compressione del contenitore {#container-compression}

Il contenitore determina il formato di output del pacchetto esterno:

- **ZIP** genera un unico file `<package-name>.zip`. Usalo per i pacchetti che vuoi ospitare su un server, scaricare e montare tramite un URI `zip:`. La compressione ZIP si applica ai file memorizzati nel contenitore.
- **Folder** genera una directory `<package-name>/`. Usala quando gli strumenti di distribuzione devono elaborare i file del pacchetto uno alla volta o assemblarli in un altro formato. Folder non applica alcuna compressione a livello di contenitore.
- Un **provider Java personalizzato** può usare un altro formato di contenitore e impostazioni proprie.

Puoi impostare il livello ZIP da `-1` a `9`. Il valore predefinito è `1`. Usa `-1` per il valore predefinito di Java e `0` per disattivare la compressione ZIP. I livelli più alti dedicano più tempo alla compressione durante la creazione del pacchetto. Confronta le dimensioni ottenute e i tempi di build per i tuoi contenuti.

### Compressione dei file {#file-compression}

Defold comprime i dati di ogni risorsa indipendentemente dal contenitore:

- **LZ4** memorizza i dati delle risorse in forma compressa. Il motore li decomprime al caricamento. Usalo per ridurre lo spazio occupato dalle risorse negli archivi. I livelli vanno da `1` a `12`. Il valore predefinito è `9`.
- **None** conserva i dati delle risorse senza compressione LZ4. Usa questa opzione quando la pipeline di creazione dei pacchetti richiede dati non compressi o quando le misurazioni mostrano che la compressione dei file non porta vantaggi per i tuoi contenuti.

Alcune risorse rimangono non compresse se il compilatore lo richiede o se LZ4 non ne riduce abbastanza le dimensioni.

Puoi combinare i due livelli. Per esempio, un contenitore ZIP con livello `0` può contenere risorse compresse con LZ4. Puoi anche usare la compressione ZIP impostando File Compression su `None`. Per disabilitare entrambi i livelli di compressione, scegli Folder e None.

L'impostazione predefinita è ZIP con LZ4. Se i dati delle risorse sono già compressi, un'ulteriore compressione ZIP può offrire un risparmio minimo. Usa il report del bundle per confrontare le dimensioni finali dei pacchetti. Misura anche i tempi di creazione e caricamento sulla piattaforma di destinazione.

Base usa il normale formato di archivio dell'applicazione, quindi seleziona solo una preimpostazione **File Compression**. Quando selezioni un manifest degli archivi, le sue preimpostazioni per la compressione dei file sostituiscono `project.compress_archive`.

## Creare la build e il bundle con Bob {#build-and-bundle-with-bob}

Dopo aver definito i pacchetti con nome nel manifest, scegli le opzioni di output di Bob per stabilire se generarli separatamente dall'applicazione:

| Selezione | Risultato del comando bundle |
| --- | --- |
| Nessuna opzione per i pacchetti | Un'applicazione autonoma. Il contenuto dei pacchetti con nome viene incluso in Base e non viene generato alcun pacchetto esterno. |
| `--all-packages` | L'applicazione con il pacchetto Base del manifest e tutti i pacchetti con nome generati separatamente. Questa opzione non accetta valori. |
| `--package base` | Solo l'applicazione con il pacchetto Base del manifest. I contenuti dei pacchetti esterni devono essere forniti separatamente a runtime. |
| `--package common --package episodes_00_09` | Solo i due pacchetti selezionati. Non viene creato alcun bundle dell'applicazione. |

Usa `--all-packages` per generare insieme l'applicazione e tutti i contenuti scaricabili:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Sostituisci `arm64-macos` con la tua [piattaforma di destinazione](/manuals/bob/). Nella finestra di creazione del bundle per la piattaforma scelta, l'opzione **Publish Live Update content** dell'editor abilita la separazione tra Base e i pacchetti esterni.

Ripeti `--package <name>` per generare solo i pacchetti selezionati:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Le dipendenze da altri pacchetti non comportano automaticamente la generazione di quei pacchetti. Includi ogni pacchetto che vuoi esportare, per esempio `common` quando ne dipende un pacchetto di episodi. Aggiungi `--package base` se ti serve anche il bundle dell'applicazione. Se selezioni un pacchetto composto come `holiday_bundle`, vengono generati tutti i contenuti che riunisce. I pacchetti più piccoli a cui fanno riferimento le sue regole non vengono generati separatamente.

### Percorsi di output {#output-locations}

La proprietà **Output Directory** del manifest stabilisce dove scrivere i pacchetti esterni. Il valore predefinito è `build/packages`, relativo alla radice del progetto. I pacchetti ZIP generano file come `build/packages/episodes_00_09.zip`. I pacchetti Folder generano directory come `build/packages/episodes_00_09/`.

`--bundle-output` imposta separatamente la destinazione del bundle dell'applicazione. I pacchetti esterni non vengono inseriti automaticamente in questa cartella. Tieni la directory di output dei pacchetti al di fuori della directory dell'applicazione, che viene ricreata a ogni creazione del bundle.

### Eseguire i comandi separatamente ed esaminare i risultati {#building-separately-and-inspecting-output}

Puoi usare le opzioni di selezione dei pacchetti sia con `build` sia con `bundle`. Il comando `build` compila le risorse e salva il grafo delle dipendenze in `game.graph.json`. Il comando `bundle` legge il grafo e le risorse compilate, quindi applica il manifest corrente per creare gli archivi. Il solo comando build non crea archivi.

Quando esegui i comandi separatamente, usa gli stessi valori per piattaforma, architetture, variante e impostazioni del compilatore. Durante `bundle` i file sorgente modificati o mancanti non vengono compilati. Esegui nuovamente `build` dopo aver modificato i sorgenti o selezionato risorse assenti dal grafo salvato.

Ogni esecuzione di bundle ricrea i pacchetti selezionati e conserva i file generati per gli altri pacchetti. Non puoi combinare `--all-packages` con `--package`, né `--package` con `--build-input` o `--build-input-file`.

Per verificare quali risorse sono state incluse in ciascun pacchetto, aggiungi `--bundle-report-html bundle-report.html` al comando bundle. Nel report puoi anche esaminare le dimensioni delle risorse compilate e quelle finali degli archivi, controllare le risorse condivise e confrontare le preimpostazioni di compressione. Per informazioni sulla compilazione, usa `--build-report-html` e `--build-report-json`.

::: sidenote
I manifest degli archivi sostituiscono la precedente procedura, ora deprecata, che usava `liveupdate.settings` per creare i pacchetti. Defold supporta ancora i vecchi formati di output ZIP e Folder. La pubblicazione integrata su Amazon S3 è stata rimossa. Per caricare i pacchetti generati, usa i tuoi strumenti di distribuzione.
:::

## Creare un pacchetto di episodi {#create-an-episode-pack}

In questo esempio creiamo un unico archivio scaricabile per gli episodi da 00 a 19. Conserva i file di ogni episodio in una cartella dedicata, da `/episodes/00/` a `/episodes/19/`, e usa i proxy di collezione in modo che il gioco possa caricare ciascuna collezione quando il relativo pacchetto è disponibile. Per suddividere gli episodi in pacchetti più piccoli o aggiungere contenuti stagionali, usa le regole di composizione descritte sopra.

1. Scegli **Archive Manifest** in <kbd>File ▸ New...</kbd>, assegnagli il nome `content` e crealo.

    ![Creazione di content.archivemanifest](images/archive-manifest/episodes-create.png)

2. In *game.project*, assegna `/content.archivemanifest` a **Archive → Manifest**. Cancella qualsiasi selezione esplicita in **Live update → Settings**, poiché le due impostazioni non possono essere combinate. Nel manifest, mantieni il valore predefinito di **Output Directory**, `build/packages`.

3. Seleziona `package1` nella vista Outline e rinominalo `episodes_00_19`. Lascia **Container Compression** su **Zip** e **File Compression** su `LZ4 hc9`.

4. Fai clic con il pulsante destro sul pacchetto e scegli **Add Rule**. Assegna alla regola il nome `episodes_00_19`, lascia **Operation** su **Add** e **Target** su **Path**, quindi imposta **Path** su `/episodes/[01][0-9]/.*`.

    ![Regola Add Path che seleziona le cartelle degli episodi da 00 a 19](images/archive-manifest/episodes-rule.png)

5. Seleziona il pacchetto per esaminare le risorse compilate e le dipendenze nella vista **Packages**. Usa **Search resources in all packages** per verificare quali pacchetti contengono una risorsa. Le risorse necessarie all'avvio rimangono anche in Base.

6. Scegli <kbd>Project ▸ Bundle ▸ ...</kbd> per la tua piattaforma. Abilita **Publish Live Update content**, lascia disabilitato **Contentless bundle**, fai clic su **Create Bundle...** e scegli la cartella di output dell'applicazione.

    ![Creazione del bundle con Publish Live Update content abilitato](images/archive-manifest/episodes-bundle.png)

Defold crea l'applicazione con Base e genera il file separato `build/packages/episodes_00_19.zip`. Carica lo ZIP sul tuo server. Il gioco potrà scaricarlo e montarlo prima di caricare uno degli episodi del pacchetto.

Verifica la procedura con il bundle dell'applicazione. Quando esegui la build e avvii il gioco nell'editor, Defold non esclude i contenuti assegnati ai pacchetti.
