---
title: Estensioni native - SDK di Defold
brief: Questo manuale descrive come utilizzare l'SDK di Defold per creare estensioni native.
---

# L'SDK di Defold {#the-defold-sdk}

L'SDK di Defold contiene le funzionalità necessarie per dichiarare un'estensione nativa e per interfacciarsi con lo strato nativo di basso livello della piattaforma su cui viene eseguita l'applicazione e con lo strato Lua di alto livello in cui viene creata la logica di gioco.

## Utilizzo {#usage}

Le estensioni C++ possono includere il file di intestazione aggregato `dmsdk/sdk.h`:

```cpp
#include <dmsdk/sdk.h>
```

Il file di intestazione aggregato include dichiarazioni C++ e non può essere incluso in un file sorgente C. I file sorgente C devono includere i singoli file di intestazione `.h` compatibili con C di cui hanno bisogno, per esempio:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Attualmente solo una parte di dmSDK dispone di un'interfaccia in C puro; non tutti i sottosistemi C++ hanno un equivalente in C. Le funzioni e i tipi disponibili sono documentati nella [panoramica dell'API C](/ref/overview_defoldc/) e nella [panoramica dell'API C++](/ref/overview_defoldcpp/). I file di intestazione dell'SDK di Defold sono inclusi in un archivio separato `defoldsdk_headers.zip` per ogni [release di Defold su GitHub](https://github.com/defold/defold/releases). Puoi utilizzare questi file di intestazione per il completamento del codice nell'editor che preferisci.

Su macOS, Defold usa AppKit per la finestra del gioco. Se la tua estensione usava una finestra GLFW, includi `<dmsdk/graphics/graphics_native.h>` e chiama `dmGraphics::GetNativeOSXNSView()` per ottenere la vista del contenuto (`NSView`) della finestra.

## Installazione dell'adattatore grafico nella versione 1.14.2 {#graphics-adapter-installation-in-1142}

Di norma il motore installa l'adattatore grafico prima di inizializzare le estensioni. Le istruzioni di migrazione che seguono riguardano gli host personalizzati del motore e il codice nativo che gestisce l'inizializzazione grafica. Le normali estensioni devono usare il contesto grafico già creato dal motore.

A partire da Defold 1.14.2, `dmGraphics::InstallAdapter()` restituisce `dmGraphics::Result` al posto di `bool`. Il valore restituito in caso di successo è `dmGraphics::RESULT_OK`, che vale zero. Sostituisci i controlli booleani con un confronto esplicito:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

I risultati possibili sono:

| Risultato | Significato |
|---|---|
| `RESULT_OK` | È stato installato un adattatore. |
| `RESULT_ADAPTER_UNAVAILABLE` | Non è registrato alcun adattatore corrispondente. Nel caso della selezione automatica, non è registrato alcun adattatore. |
| `RESULT_ADAPTER_UNSUPPORTED` | È registrato un adattatore corrispondente, ma non è supportato. Nel caso della selezione automatica, nessuno degli adattatori registrati è supportato. |

Senza argomenti, `InstallAdapter()` seleziona l'adattatore supportato con la priorità più alta tra quelli registrati. `InstallAdapter(family)` considera solo la famiglia richiesta e non ripiega mai su un'altra famiglia. `ADAPTER_FAMILY_NONE` non richiede la selezione automatica. Per ottenerla, usa la versione della funzione senza argomenti.

L'installazione verifica il supporto per l'adattatore senza creare una finestra o un contesto grafico. Un esito positivo non garantisce quindi che la successiva creazione del contesto riesca. Il motore gestisce separatamente il passaggio a un backend alternativo all'avvio. Elimina l'eventuale contesto grafico esistente prima di cambiare adattatore o chiamare `dmGraphics::Finalize()`. Reinstallare l'adattatore corrente restituisce un esito positivo e salta l'inizializzazione.

Per l'API introdotta con questa modifica, consulta le [dichiarazioni dell'SDK grafico](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h).
