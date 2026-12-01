---
title: L'editor di scena di Defold
brief: L'editor di scena permette di modificare collezioni, oggetti di gioco, GUI, effetti particellari e altri asset visivi. Questo manuale spiega la selezione, gli strumenti e come navigare nella vista della scena in 2D e 3D, comprese la modalità telecamera libera e le impostazioni della telecamera.
---

# L'editor di scena di Defold {#the-defold-scene-editor}

L'**editor di scena (Scene Editor)** è l'editor visivo utilizzato per creare e modificare scene come collezioni, oggetti di gioco e altri asset visivi.

La vista iniziale della telecamera dipende dalla risorsa. Le risorse 3D, come i modelli e le scene glTF, usano per impostazione predefinita la **prospettiva**, mentre quelle 2D, come sprite, tilemap e scene GUI, usano la proiezione **ortografica**. Puoi modificare l'orientamento della telecamera, la proiezione e la griglia dalla barra degli strumenti della scena.

## Aprire l'editor di scena {#opening-the-scene-editor}

Apri l'editor di scena facendo doppio clic su una risorsa visiva nel pannello *Assets*, ad esempio:

- **Struttura della scena** — collezioni (`.collection`), oggetti di gioco (`.go`)
- **Asset 2D** — atlas (`.atlas`), mappe di tile (`.tilemap`), sprite (`.sprite`), sorgenti di tile (`.tilesource`)
- **Asset 3D** — modelli (`.model`, `.glb`, `.gltf`)
- **UI** — scene GUI (`.gui`)
- **Effetti** — effetti particellari (`.particlefx`)
- E altri ancora

## Viste delle scene memorizzate {#remembered-scene-views}

L'editor memorizza lo stato della telecamera per ogni risorsa di scena quando la relativa scheda viene chiusa o quando esci dall'editor. Riaprire la stessa risorsa ripristina la sua vista, quindi collezioni o modelli diversi possono conservare posizioni, orientamenti e proiezioni della telecamera differenti.

Anche i filtri di visibilità vengono memorizzati per ciascuna scena. Nascondere i modelli o le guide dei componenti in una scena non richiede di usare gli stessi filtri in un'altra. Queste impostazioni della vista nell'editor non modificano la telecamera del gioco né la visibilità a runtime.

Per le risorse senza uno stato della telecamera salvato, i modelli, le mesh e le risorse glTF si aprono in prospettiva. Gli oggetti di collisione scelgono la vista in base all'impostazione della fisica 2D/3D del progetto; le collezioni e gli oggetti di gioco scelgono la vista iniziale in base alla geometria della scena.

## Navigazione nella vista della scena (controlli della telecamera) {#scene-view-navigation-camera-controls}

La telecamera dell'editor di scena può essere controllata con il mouse e la tastiera. I controlli disponibili dipendono dall'uso della navigazione standard della telecamera o della **modalità telecamera libera (Free Camera Mode)**.

### Navigazione standard (tutti gli editor visivi) {#standard-navigation-all-visual-editors}

Questi controlli sono disponibili negli editor visivi:

- **Traslazione**
  - <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> + <kbd>Left Mouse Button</kbd>
- **Zoom**
  - <kbd>Mouse Wheel</kbd>, oppure
  - <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> + <kbd>Left Mouse Button</kbd>
- **Rotazione/orbita (3D) attorno alla selezione**
  - <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>Left Mouse Button</kbd>

Puoi anche utilizzare **Frame Selection** (<kbd>F</kbd>) per inquadrare la selezione corrente con la telecamera.

### Gizmo degli assi {#axis-gizmo}

Il **Scene View Axis Gizmo** compare nell'angolo inferiore destro della vista della scena in modalità 3D. Mostra l'orientamento della camera rispetto agli assi del mondo: **X** è rosso, **Y** è verde e **Z** è blu.

![Vista della scena con il gizmo degli assi nell'angolo inferiore destro](images/editor/axis_gizmo.gif)

| Controllo | Azione |
| --- | --- |
| <kbd>Clic con il pulsante sinistro del mouse</kbd> su una maniglia di un asse | Allinea la camera per guardare lungo quell'asse. Le maniglie opposte forniscono le viste dall'altro lato. |
| Clic su una maniglia di un asse già allineato | Passa alla vista opposta lungo lo stesso asse. |
| Tieni premuto il <kbd>pulsante sinistro del mouse</kbd> e trascina il gizmo | Orbita attorno al punto di interesse corrente della camera. Puoi trascinare da una maniglia di un asse o dall'area circolare attorno alle maniglie, senza tenere premuto un tasto modificatore. |

L'allineamento agli assi conserva il punto di interesse, la distanza e la proiezione della camera. Usa prima **Frame Selection** (<kbd>F</kbd>) per inquadrare un oggetto, poi il gizmo per ispezionarlo da direzioni diverse. Restano disponibili i controlli standard di panoramica, zoom e orbita con <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>pulsante sinistro del mouse</kbd>.

Il gizmo è disponibile con proiezione sia prospettica sia ortografica in modalità 3D. In modalità 2D è nascosto; usa **Align/Realign Camera 2D/3D** nella [barra degli strumenti](#toolbar-overview), oppure premi <kbd>.</kbd>, per passare al 3D. Usa il [controllo separato della proiezione della camera](#camera-type-perspective-vs-orthographic) per scegliere la proiezione prospettica o ortografica. Il gizmo controlla la vista della scena nell'editor delle scene.

## Orientamento della scena in 2D e 3D {#2d-and-3d-scene-orientation}

:[Orientamento della scena in 2D e 3D](../shared/2d-and-3d-scene-orientation.md)

Usa il [gizmo degli assi](#axis-gizmo) in modalità 3D per allineare la vista a un asse o orbitare con il mouse.

## Panoramica della barra degli strumenti {#toolbar-overview}

In alto a destra nella vista della scena si trova una barra con gli strumenti e le opzioni di visualizzazione più comuni.

![Barra degli strumenti dell'editor di scena con i comandi numerati da 1 a 7](images/editor/toolbar.png)

Opzioni numerate da sinistra a destra:

1. **Move tool** (<kbd>W</kbd>) - Sposta gli oggetti selezionati.
2. **Rotate tool** (<kbd>E</kbd>) - Ruota gli oggetti selezionati.
3. **Scale tool** (<kbd>R</kbd>) - Ridimensiona gli oggetti selezionati.
4. **Grid** - Mostra o nasconde la griglia. Il menu apre Grid Settings.
5. **2D mode** (`2D`) - Passa tra orientamento 2D e 3D. Puoi usare anche **Realign Camera** (<kbd>.</kbd>).
6. **Perspective camera** - Passa tra proiezione prospettica e ortografica in 3D. Il menu apre le impostazioni della telecamera.
7. **Visibility filters** - Mostra o nasconde tipi di componenti e guide nella vista della scena.

Passa il puntatore su un pulsante della barra degli strumenti per visualizzare la scorciatoia da tastiera, anche se è stata personalizzata.

## Selezionare e manipolare gli oggetti {#manipulating-objects}

### Selezionare gli oggetti {#selecting-objects}

<kbd>Fai clic con il pulsante sinistro del mouse</kbd> sugli oggetti nella finestra principale per selezionarli. Il rettangolo (o parallelepipedo) che circonda l'oggetto nella vista dell'editor viene evidenziato in ciano per indicare quale elemento è selezionato. L'oggetto selezionato viene evidenziato anche nella vista `Outline`, come nell'immagine sopra.

  Puoi selezionare gli oggetti anche nei seguenti modi:

- <kbd>Fai clic con il pulsante sinistro del mouse</kbd> e <kbd>trascina</kbd> per selezionare tutti gli oggetti all'interno dell'area di selezione.
- <kbd>Fai clic con il pulsante sinistro del mouse</kbd> sugli oggetti nella vista `Outline`: tenendo premuto <kbd>⇧ Shift</kbd> puoi estendere la selezione, mentre tenendo premuto <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> puoi selezionare o deselezionare l'oggetto su cui fai clic.

#### Strumento di spostamento {#move-tool}

![Strumento di spostamento](images/editor/icon_move.png){.left}

Per spostare gli oggetti, usa lo strumento *Move Tool*. Puoi trovarlo nella barra degli strumenti in alto a destra nell'editor di scena oppure attivarlo premendo il tasto <kbd>W</kbd>.

![Spostamento di un oggetto](images/editor/move.png){.inline}![Spostamento di un oggetto in 3D](images/editor/move_3d.png){.inline}

Il gizmo cambia e mostra una serie di manipolatori, quadrati e frecce (il manipolatore selezionato diventa arancione), che puoi <kbd>trascinare</kbd> per spostare l'oggetto:

- una maniglia quadrata centrale ciano per spostare l'oggetto solo nello spazio dello schermo,
- 3 frecce rosse, verdi e blu lungo ciascun asse per spostare l'oggetto solo lungo l'asse X, Y o Z corrispondente.
- 3 maniglie quadrate rosse, verdi e blu (con contorno e riempimento trasparente) per spostare l'oggetto solo sul piano corrispondente, ad esempio il piano X-Y (blu) e i piani X-Z (verde) e Y-Z (rosso), visibili ruotando la telecamera in 3D.

#### Strumento di rotazione {#rotate-tool}

![Strumento di rotazione](images/editor/icon_rotate.png){.left}

Per ruotare gli oggetti, usa lo strumento *Rotate Tool* selezionandolo nella barra degli strumenti oppure premendo il tasto <kbd>E</kbd>.

![Rotazione di un oggetto](images/editor/rotate.png){.inline}![Rotazione di un oggetto in 3D](images/editor/rotate_3d.png){.inline}

Questo strumento è composto da quattro manipolatori circolari (il manipolatore selezionato diventa arancione) che puoi <kbd>trascinare</kbd> per ruotare l'oggetto:

- un manipolatore ciano (il cerchio esterno, più grande) che ruota l'oggetto nello spazio dello schermo
- 3 manipolatori circolari più piccoli, rossi, verdi e blu, che consentono di ruotare separatamente attorno a ciascuno degli assi X, Y e Z. Nella vista ortografica 2D, due di essi sono perpendicolari agli assi X e Y, quindi i cerchi appaiono come due linee che attraversano l'oggetto.

#### Strumento di ridimensionamento {#scale-tool}

![Strumento di ridimensionamento](images/editor/icon_scale.png){.left}

Per ridimensionare gli oggetti, usa lo strumento *Scale Tool* selezionandolo nella barra degli strumenti oppure premendo il tasto <kbd>R</kbd>.

![Ridimensionamento di un oggetto](images/editor/scale.png){.inline}![Ridimensionamento di un oggetto in 3D](images/editor/scale_3d.png){.inline}

Questo strumento è composto da una serie di manipolatori quadrati e cubici (il manipolatore selezionato diventa arancione) che puoi <kbd>trascinare</kbd> per ridimensionare l'oggetto:

- un cubo ciano al centro ridimensiona l'oggetto uniformemente su tutti gli assi (compreso Z).
- 3 manipolatori cubici rossi, blu e verdi ridimensionano l'oggetto separatamente lungo ciascuno degli assi X, Y e Z.
- 3 manipolatori quadrati rossi, verdi e blu (con contorno e riempimento trasparente) ridimensionano l'oggetto separatamente sui piani X-Y, X-Z o Y-Z.

### Filtri di visibilità {#visibility-filters}

Fai clic sull'**icona a forma di occhio della visibilità** (`👁`) nella barra degli strumenti per attivare o disattivare la visualizzazione dei vari tipi di componenti, dei riquadri di delimitazione e delle linee guida (`Component Guides` oppure la scorciatoia <kbd>Ctrl</kbd> + <kbd>H</kbd> (Win/Linux) o <kbd>^ Ctrl</kbd> + <kbd>⌘ Cmd</kbd> + <kbd>H</kbd>(Mac)).

![Filtri di visibilità](images/editor/visibilityfilters.png)

## Impostazioni della griglia {#grid-settings}

Puoi personalizzare la griglia in base al tuo flusso di lavoro (particolarmente utile in 3D). Fai clic sul pulsante **Grid Settings** (`▦`) per aprire il popup delle impostazioni della griglia.

L'editor conserva impostazioni della griglia separate per le viste 2D e 3D. Imposta dimensioni, piano e aspetto mentre è attiva la modalità desiderata; passando da una modalità all'altra, vengono ripristinate le relative impostazioni della griglia. **Reset to Defaults** ripristina le impostazioni della modalità attiva.

![Impostazioni della griglia](images/editor/grid_popup.png)

Le impostazioni comprendono:

- **Grid size (X/Y/Z)**
  Imposta la distanza tra le linee della griglia lungo ciascun asse. Utilizza valori più piccoli per posizionare con precisione gli oggetti piccoli, oppure valori più grandi per una visione d'insieme più ampia.
- **Active plane (X/Y/Z)**
  Seleziona il piano su cui viene disegnata la griglia. Quando lavori in 2D, in genere è **Z** (il piano X-Y predefinito). In 3D, si usa spesso **Y** per rappresentare un terreno o un pavimento.
- **Align Plane to View**
  Aggiorna il piano della griglia quando fai clic su un asse del [gizmo degli assi](#axis-gizmo) 3D. Disabilita l'opzione per mantenere il piano selezionato quando cambi vista.
- **Grid color**
  Imposta il colore delle linee della griglia. Utile per ottenere contrasto con i diversi sfondi della scena.
- **Grid opacity**
  Controlla la trasparenza delle linee della griglia. Valori più bassi rendono la griglia meno invadente, mantenendola comunque come riferimento.
- Un pulsante **Reset to Defaults**
  Ripristina tutte le impostazioni della griglia ai valori originali.

## Tipo di telecamera: prospettica e ortografica {#camera-type-perspective-vs-orthographic}

L'editor di scena supporta entrambi i tipi:

- Telecamera **ortografica** (comune quando si lavora in 2D)
- Telecamera **prospettica** (comune quando si lavora in 3D)

Utilizza il pulsante della telecamera nella barra degli strumenti per passare da un tipo all'altro. Nelle scene 3D, la navigazione prospettica risulta in genere più naturale.

## Modalità telecamera libera {#free-camera-mode}

Per navigare rapidamente in 3D, l'editor di scena offre la **modalità telecamera libera**, una telecamera in prima persona, in “stile FPS”.

![Modalità telecamera libera](images/editor/free_camera.png)

### Attivare la modalità telecamera libera {#activating-free-camera-mode}

- Tieni premuto <kbd>Right Mouse Button</kbd> — la modalità telecamera libera rimane attiva finché tieni premuto il pulsante
- <kbd>Shift</kbd> + <kbd>`</kbd> (accento grave) — attiva la modalità telecamera libera, mantenendola attiva anche dopo il rilascio

::: sidenote
In alcuni layout di tastiera (ad esempio quello svedese), il tasto dell'accento grave è un tasto morto e potrebbe non attivare la scorciatoia come previsto. Puoi
riassegnare questa scorciatoia in `File ▸ Preferences ▸ Keys` e inserire una combinazione per `Scene -> Free Camera -> Activate`
:::

Quando la modalità telecamera libera è attiva, la vista della scena viene evidenziata da una linea lungo i bordi.

### Uscire dalla modalità telecamera libera {#exiting-free-camera-mode}

- Rilascia <kbd>Right Mouse Button</kbd> (se l'hai attivata tenendolo premuto), oppure
- Premi <kbd>Left Mouse Button</kbd>, <kbd>Right Mouse Button</kbd> (premi e rilascia) oppure <kbd>Esc</kbd> se la modalità telecamera libera è stata attivata in modo persistente.

### Guardarsi intorno (visuale con il mouse) {#looking-around-mouse-look}

Quando la modalità telecamera libera è attiva, questi controlli gestiscono il movimento della telecamera (anziché gli strumenti dell'editor):

- Muovi il mouse per controllare l'**imbardata** (sinistra/destra) e il **beccheggio** (alto/basso)
- Il beccheggio è limitato per evitare che la telecamera si capovolga

Puoi anche invertire l'asse Y (vedi **Impostazioni della telecamera libera** di seguito).

### Spostarsi {#moving}

Quando la modalità telecamera libera è attiva:

- <kbd>W</kbd> — avanti
- <kbd>S</kbd> — indietro
- <kbd>A</kbd> — a sinistra
- <kbd>D</kbd> — a destra
- <kbd>E</kbd> — in alto
- <kbd>Q</kbd> — in basso

::: sidenote
Tutti i tasti di movimento possono essere riassegnati in `File ▸ Preferences ▸ Keys`. Cerca poi `Scene -> Free Camera`
:::

Modificatori di velocità:

- Tieni premuto <kbd>Shift</kbd> — muoviti più velocemente
- Tieni premuto <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> — muoviti più lentamente e con maggiore precisione

### Modalità camminata (facoltativa) {#walking-mode-optional}

La modalità telecamera libera supporta la **modalità camminata (Walking Mode)**.

Quando è attiva:
- Il movimento verso l'alto e il basso è vincolato per riprodurre meglio una camminata in prima persona su un piano del terreno.
- È utile quando esplori un livello e vuoi mantenere un movimento coerente “a terra”.

## Popup delle impostazioni della telecamera {#camera-settings-popup}

Il pulsante della telecamera prospettica nella barra degli strumenti dispone di un popup con le preferenze relative alla telecamera.

![Impostazioni della telecamera prospettica](images/editor/camera_popup.png)

Il popup contiene:

- **Move Speed**
  Regola la velocità di movimento della telecamera libera.

- **Look Sensitivity**
  Regola la velocità con cui la telecamera ruota in risposta al movimento del mouse.

- **Invert Y**
  Inverte il movimento verticale della visuale con il mouse.

- **Walking Mode**
  Vincola il movimento per una navigazione simile a una camminata sul terreno.

- **Reset to Defaults**
  Ripristina le impostazioni predefinite della telecamera.
