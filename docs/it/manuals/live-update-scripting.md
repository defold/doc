---
title: Gestione dei contenuti Live Update tramite script
brief: Scarica e monta i pacchetti con l'API Live Update prima di caricarne i contenuti.
---

# Utilizzo di Live Update tramite script {#scripting-live-update}

::: sidenote
Usa i [manifest degli archivi](/manuals/archive-manifest/) per creare pacchetti con nome. La procedura di download e montaggio descritta qui funziona sia con i manifest degli archivi sia con le impostazioni precedenti di Live Update. Scarica e monta tutti i pacchetti necessari prima di caricarne i contenuti.
:::

Il flusso di lavoro di base per il montaggio usa `liveupdate.add_mount()`, `liveupdate.remove_mount()` e `liveupdate.get_mounts()`. Consulta il [riferimento completo dell'API `liveupdate`](/ref/liveupdate/) per conoscere tutte le funzioni disponibili.

Usa `liveupdate.is_built_with_excluded_files()` quando il codice deve distinguere un bundle il cui manifest di build prevede contenuti Live Update esclusi:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Questa funzione restituisce soltanto i metadati del manifest di build. Non indica che un archivio sia attualmente montato o che una determinata risorsa sia disponibile. Usa `liveupdate.get_mounts()` per esaminare i punti di montaggio (mount) attivi e [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) per esaminare gli hash delle risorse registrati nel manifest per un proxy di collezione (collection proxy).

Scarica e monta un archivio ZIP completo usando un URI `zip:`. Per i contenuti creati con un [manifest degli archivi](/manuals/archive-manifest/), tieni traccia dei pacchetti che contengono il livello e le sue dipendenze, quindi montali tutti prima di caricare il livello.

## Ottenere i punti di montaggio {#get-mounts}

`liveupdate.get_mounts()` restituisce i punti di montaggio attivi nella sessione corrente. Ogni voce contiene una stringa `uri`, una `priority` numerica e un hash `name`. L'elenco contiene anche i punti di montaggio di base del motore, che hanno priorità inferiori a zero e non possono essere rimossi.

Il motore non ripristina i punti di montaggio dopo un riavvio. Se l'applicazione ha bisogno di contenuti scaricati in precedenza in una sessione successiva, deve conservare l'URI, il nome e la priorità del pacchetto nei propri dati di salvataggio e chiamare di nuovo `liveupdate.add_mount()` durante l'avvio.

Usa l’hash `mount.name` come chiave della tabella per trovare il file di versione di ogni pacchetto. Salva il numero di versione nel file JSON, ad esempio `{"version": 2}`.

Chiama `remove_old_mounts()` dopo aver montato un pacchetto e prima di caricarne il contenuto. L’esempio controlla solo i pacchetti elencati in `version_resources`. Smonta un pacchetto se la versione è assente, non valida o inferiore alla versione minima. Se ometti l’impostazione personalizzata `game.minimum_lu_version`, l’esempio usa `1` come versione minima.

```lua
local function has_compatible_version(path, minimum)
	local data = sys.load_resource(path)
	if not data then
		return false
	end

	local ok, metadata = pcall(json.decode, data)
	return ok and type(metadata) == "table"
		and type(metadata.version) == "number" and metadata.version >= minimum
end

local function remove_old_mounts()
	local minimum = sys.get_config_int("game.minimum_lu_version", 1)
	local version_resources = {
		[hash("liveupdate")] = "/pack/version.json",
		[hash("level-pack")] = "/version_level_pack.json",
		[hash("season-pack")] = "/version_season_pack.json",
	}

	for _, mount in ipairs(liveupdate.get_mounts()) do
		local path = version_resources[mount.name]
		if mount.priority >= 0 and path and not has_compatible_version(path, minimum) then
			liveupdate.remove_mount(mount.name)
		end
	end
end
```

Usa percorsi univoci per i metadati di pacchetti diversi. La ricerca delle risorse segue la priorità dei punti di montaggio, quindi l'uso dello stesso percorso in più pacchetti comporterebbe la lettura della copia dal punto di montaggio con la priorità più alta.

## Utilizzo dei proxy di collezione esclusi tramite script {#scripting-with-excluded-collection-proxies}

Un proxy di collezione escluso dalla creazione del bundle funziona come un normale proxy di collezione, con una differenza importante. Se gli invii un messaggio `load` mentre alcune delle sue risorse non sono ancora disponibili nello spazio di archiviazione del bundle, il caricamento fallisce.

Nel flusso di lavoro basato sugli archivi, in genere decidi in anticipo quali archivi servono a un proxy e li monti prima del caricamento. Per esaminare gli hash delle risorse registrati nel manifest per un proxy escluso noto, usa `collectionproxy.get_resources()`.

Dopo aver montato un pacchetto, puoi anche reindirizzare un proxy escluso e non caricato a un'altra collezione compilata con `collectionproxy.set_collection()`. Consulta [Modificare la collezione di un proxy escluso](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) per le restrizioni e la sequenza di caricamento.

Nella procedura precedente basata su **Exclude**, il manifest principale incluso nel bundle omette le voci presenti esclusivamente nel pacchetto esterno. `collectionproxy.get_resources()` legge i metadati delle dipendenze dal manifest, senza verificare la disponibilità dei dati di ciascuna risorsa a cui fa riferimento:

* Prima che venga montato un manifest di pacchetto contenente le voci escluse del proxy, `collectionproxy.get_resources("#proxy")` restituisce una tabella vuota `{}`.
* Dopo il montaggio del pacchetto corrispondente, restituisce una tabella non vuota di hash delle risorse per quel proxy, ad esempio:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Questo esempio carica un solo livello tramite il proxy di collezione `#level1`. Nel [manifest degli archivi](/manuals/archive-manifest/), inserisci il livello e `/pack/version.json` solo nel pacchetto `liveupdate`. Ad esempio, salva `{"version": 2}` nel file e imposta `game.minimum_lu_version` su `2`. Carica `liveupdate.zip` sul server e assegna a `game.http_url` l’URL della directory senza la barra finale.

Lo script verifica la versione prima di caricare il livello. Se rifiuta l’archivio ZIP nella cache, scarica una sola volta una nuova copia e verifica anche quella. Ignora le richieste di caricare di nuovo lo stesso livello se il caricamento è in corso o se il livello è già caricato. Se un altro script ha già montato lo ZIP o usa il nome del punto di montaggio, questo script lascia invariati il punto di montaggio e il file.

```lua
local filename = "liveupdate.zip"
local path = sys.get_save_file("mygame", filename)
local uri = "zip:" .. path
local minimum = sys.get_config_int("game.minimum_lu_version", 1)

local function has_compatible_version(resource_path, minimum_version)
    local data = sys.load_resource(resource_path)
    if not data then
        return false
    end
    local ok, metadata = pcall(json.decode, data)
    return ok and type(metadata) == "table"
        and type(metadata.version) == "number" and metadata.version >= minimum_version
end

local function in_use()
    for _, mount in ipairs(liveupdate.get_mounts()) do
        if mount.name == hash("liveupdate") or mount.uri == uri then
            return true
        end
    end
    return false
end

local function fail(self, reason)
    self.loading = false
    print("Could not load level1", reason)
end

local function mount_zip(self, retry)
    local function on_mount(self, name, url, result)
        if result == liveupdate.LIVEUPDATE_OK then
            if has_compatible_version("/pack/version.json", minimum) then
                msg.post("#level1", "load")
                return
            end
            if liveupdate.remove_mount(name) ~= liveupdate.LIVEUPDATE_OK then
                return fail(self, "Could not unmount incompatible package")
            end
        end

        if result == liveupdate.LIVEUPDATE_INVAL or in_use() then
            return fail(self, "Package already in use")
        end
        if sys.exists(path) and not os.remove(path) then
            return fail(self, "Could not remove rejected ZIP")
        end
        if retry then
            retry(self)
        else
            fail(self, "Invalid or incompatible download")
        end
    end

    local result = liveupdate.add_mount("liveupdate", uri, 10, on_mount)
    if result ~= liveupdate.LIVEUPDATE_OK then
        fail(self, result)
    end
end

local function download(self)
    local base_url = sys.get_config_string("game.http_url")
    if not base_url then
        return fail(self, "Set game.http_url in game.project")
    end
    local url = base_url .. "/" .. filename
    http.request(url, "GET", function(self, id, response)
        if response.status == 200 then
            mount_zip(self)
        else
            fail(self, response.status)
        end
    end, nil, nil, { path = path, ignore_cache = true })
end

function init(self)
    msg.post("#", "load_level")
end

function on_message(self, message_id, message, sender)
    if message_id == hash("load_level") then
        if self.loading or self.loaded then
            return
        end
        self.loading = true
        if not liveupdate.is_built_with_excluded_files() then
            msg.post("#level1", "load")
        elseif in_use() then
            fail(self, "Package already in use")
        elseif sys.exists(path) then
            mount_zip(self, download)
        else
            download(self)
        end
    elseif message_id == hash("proxy_loaded") then
        self.loading = false
        self.loaded = true
        msg.post(sender, "init")
        msg.post(sender, "enable")
    end
end
```

Prova il download in un bundle creato con `--all-packages`. Quando avvii il gioco dall’editor, il livello è già disponibile e lo script salta il download.
