---
title: La fisica in Defold
brief: Defold include motori fisici per il 2D e il 3D. Consentono di simulare interazioni basate sulla fisica newtoniana tra diversi tipi di oggetti di collisione.
---

# Fisica {#physics}

I motori fisici di Defold rilevano le sovrapposizioni tra oggetti di collisione e simulano la risposta degli oggetti dinamici alla gravità, alle forze e alle collisioni. Usa la fisica 2D per le interazioni sul piano XY e la fisica 3D per quelle che dipendono anche dalla profondità.

I motori disponibili dipendono dal tipo di simulazione.

- **2D**
  - Box2D v2 (predefinito)
  - Box2D v3
- **3D**
  - Bullet 3D (predefinito)
  - [Box3D](#box3d)

Apri `game.project` nell'editor Defold e individua la sezione **Physics**. Imposta **Type** su **2D** o **3D**.

Nel manifest dell'applicazione, usa [Physics 2D](/manuals/app-manifest/#physics-2d) e [Physics 3D](/manuals/app-manifest/#physics-3d) per selezionare i motori da includere. Seleziona **None** per escludere il tipo di simulazione corrispondente.

Il modulo `physics` offre operazioni comuni, come ascoltare gli eventi di collisione e proiettare raggi. Per accedere direttamente ai mondi e ai corpi fisici, usa `b2d` con Box2D, `bullet3d` con Bullet 3D o `b3d` con Box3D.

I concetti principali dei motori fisici usati in Defold sono:

* **Oggetti di collisione** - Un oggetto di collisione è un componente che usi per assegnare un comportamento fisico a un oggetto di gioco (game object). Un oggetto di collisione ha proprietà fisiche come peso, attrito e forma. [Scopri come creare un oggetto di collisione](/manuals/physics-objects).
* **Forme di collisione** - Un oggetto di collisione può usare diverse forme primitive oppure una singola forma complessa per definire la sua estensione nello spazio. [Scopri come aggiungere forme a un oggetto di collisione](/manuals/physics-shapes).
* **Gruppi di collisione** - Tutti gli oggetti di collisione devono appartenere a un gruppo predefinito e ogni oggetto di collisione può specificare un elenco di altri gruppi con cui può entrare in collisione. [Scopri come usare i gruppi di collisione](/manuals/physics-groups).
* **Messaggi di collisione** - Quando due oggetti di collisione entrano in collisione, il motore fisico invia messaggi agli oggetti di gioco a cui appartengono i componenti. [Scopri di più sui messaggi di collisione](/manuals/physics-messages)

Oltre agli oggetti di collisione stessi, puoi anche definire **vincoli** tra gli oggetti di collisione, più comunemente chiamati **giunti**, per collegare due oggetti di collisione e limitarne il movimento o, in altri modi, applicare forze e influenzarne il comportamento nella simulazione fisica. [Scopri di più sui giunti](/manuals/physics-joints).

Puoi anche interrogare il mondo fisico e leggerne le informazioni lungo un raggio rettilineo, tramite un'operazione chiamata **proiezione di un raggio (ray cast)**. [Scopri di più sulle proiezioni di raggi](/manuals/physics-ray-casts).


## Box3D

[Box3D](https://github.com/erincatto/box3d) usa gli stessi componenti per gli oggetti di collisione di Bullet. Condivide con Bullet anche i gruppi e le maschere, i messaggi e gli eventi di collisione e l'API `physics.raycast()`.

### Abilitare Box3D {#enable-box3d}

1. Apri o crea un [manifest dell'applicazione](/manuals/app-manifest) e imposta **Physics 3D** su **Box3D**.
2. In `game.project`, assegna il manifest nella voce **Native Extension → App Manifest** e imposta **Physics → Type** su **3D**.
3. Crea una build o un bundle del progetto per eseguirlo con il motore Box3D.

Per regolare il risolutore o attivare i thread di lavoro in background, consulta le [impostazioni del progetto per Box3D](/manuals/project-settings/#box3d).

### Passare da Bullet a Box3D {#switching-from-bullet}

Box3D supporta forme a scatola, sfere, capsule, inviluppi convessi e mesh triangolari statiche. Per gli oggetti in movimento che usano una mesh triangolare in Bullet, usa un inviluppo convesso o una combinazione di forme primitive. Per una forma a mesh statica, mantieni i valori predefiniti della posizione e della rotazione locali e usa la trasformazione dell'oggetto di gioco per posizionarla. [Scopri di più sulle forme di collisione 3D](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Dopo il passaggio, verifica di nuovo le dinamiche di gioco che dipendono dalla tempistica dei contatti, dai rimbalzi o dai corpi a riposo. Potrebbe essere necessario regolare le proprietà degli oggetti di collisione o le impostazioni del risolutore. Box3D usa un proprio numero di sottopassi. L'[API `bullet3d.constraint`](/manuals/physics-joints) è specifica di Bullet.

## Unità usate nella simulazione del motore fisico {#units-used-by-the-physics-engine-simulation}

Il motore fisico simula la fisica newtoniana ed è progettato per funzionare bene con le unità metri, chilogrammi e secondi (MKS). Inoltre, il motore fisico è ottimizzato per oggetti in movimento con dimensioni comprese tra 0.1 e 10 metri (gli oggetti statici possono essere più grandi) e, per impostazione predefinita, considera 1 unità (pixel) equivalente a 1 metro. Questa conversione tra pixel e metri è comoda a livello di simulazione, ma non è molto utile dal punto di vista della creazione di un gioco. Con le impostazioni predefinite, una forma di collisione di 200 pixel verrebbe considerata grande 200 metri, un valore ben al di fuori dell'intervallo consigliato, almeno per un oggetto in movimento.

In generale, è necessario adattare la scala della simulazione fisica affinché funzioni bene con le dimensioni tipiche degli oggetti di un gioco. Puoi modificare la scala della simulazione fisica in *game.project* tramite l'[impostazione della scala della fisica](/manuals/project-settings/#physics). Impostando questo valore, per esempio, a 0.02, 200 pixel verrebbero considerati equivalenti a 4 metri. Tieni presente che anche la gravità (modificabile anch'essa in *game.project*) deve essere aumentata per compensare il cambiamento di scala.


## Aggiornamenti della fisica {#physics-updates}

È consigliabile aggiornare il motore fisico a intervalli regolari per garantire una simulazione stabile (invece di aggiornarlo a intervalli potenzialmente irregolari, dipendenti dalla frequenza dei fotogrammi). Puoi usare un aggiornamento a intervallo fisso per la fisica attivando l'[impostazione Use Fixed Timestep](/manuals/project-settings/#physics) della sezione Physics nel file *game.project*. La frequenza di aggiornamento è controllata dall'[impostazione Fixed Update Frequency](/manuals/project-settings/#engine) della sezione Engine nel file *game.project*. Quando usi un intervallo di tempo fisso per la fisica, è consigliabile usare anche la funzione del ciclo di vita `fixed_update(self, dt)` per interagire con gli oggetti di collisione del gioco, per esempio quando applichi loro delle forze.


### Thread di lavoro di Box2D {#box2d-worker-threads}

Se selezioni **Box2D Version 3** nell'App Manifest, puoi distribuire i calcoli della simulazione fisica su più core della CPU tramite l'impostazione **Box2D → Worker Count** di *game.project*.

```ini
[box2d]
worker_count = 3
```
Con il valore predefinito `0`, Defold esegue la simulazione sul thread chiamante. Se imposti un valore compreso tra 1 e 31, Defold crea altrettanti thread di lavoro in background per ogni mondo fisico. Anche il thread principale partecipa ai calcoli. Ogni collezione di primo livello ha quindi un proprio mondo fisico con un gruppo di thread dedicato. L'implementazione precedente di Box2D e Bullet ignorano questa impostazione.

Defold completa ogni passo della simulazione prima di proseguire con la logica di gioco. L'esecuzione degli script, l'aggiornamento delle trasformazioni e la consegna degli eventi avvengono sul thread principale.
L'uso dei thread di lavoro non modifica la frequenza degli aggiornamenti della fisica né il comportamento delle interrogazioni sincrone. Se un fotogramma richiede più aggiornamenti a passo fisso, Defold consegna gli eventi fisici raccolti in ciascun passo subito dopo la sua conclusione, prima che inizi il successivo.
Se registri una funzione di ascolto con [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener), i thread di lavoro possono anche raccogliere in background i dati sui contatti prima che Defold passi l'intero gruppo di eventi a Lua.

Nelle build per Windows, Linux, macOS, Android e iOS con supporto per i thread, Defold usa le primitive native del sistema operativo per pianificarne l'esecuzione. Sulle piattaforme prive di tale supporto, il motore scrive un avviso nel log e usa il thread chiamante. Usa il profilatore per confrontare le prestazioni del gioco con i thread di lavoro attivi e disattivati. Se il gioco contiene pochi oggetti fisici, il tempo necessario per gestire i thread e pianificarne l'esecuzione può rallentare la simulazione.


## Avvertenze e problemi comuni {#caveats-and-common-issues}

Proxy di collezione
: Tramite i proxy di collezione (collection proxy) puoi caricare nel motore più di una collezione di primo livello, o *mondo di gioco*. In questo caso, è importante sapere che ogni collezione di primo livello costituisce un mondo fisico separato. Le interazioni fisiche ([collisioni, trigger](/manuals/physics-messages) e [proiezioni di raggi](/manuals/physics-ray-casts)) avvengono solo tra oggetti appartenenti allo stesso mondo. Quindi, anche se gli oggetti di collisione di due mondi si trovano visivamente uno sopra l'altro, non può verificarsi alcuna interazione fisica tra loro.

Collisioni non rilevate
: Se le collisioni non vengono gestite o rilevate correttamente, consulta la sezione sul [debug della fisica nel manuale di debug](/manuals/debugging-game-logic/#debugging-problems-with-physics).
