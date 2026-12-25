---
title: Utiliser le contenu Live Update dans des scripts
brief: Téléchargez et montez les paquets avec l’API Live Update avant de charger leur contenu.
---

# Utiliser Live Update dans des scripts {#scripting-live-update}

::: sidenote
Utilisez des [manifestes d’archives](/manuals/archive-manifest/) pour créer des paquets nommés. La procédure de téléchargement et de montage décrite ici fonctionne aussi bien avec les manifestes d’archives qu’avec les anciens paramètres Live Update. Téléchargez et montez tous les paquets nécessaires avant de charger leur contenu.
:::

Le flux de travail de montage repose sur `liveupdate.add_mount()`, `liveupdate.remove_mount()` et `liveupdate.get_mounts()`. Consultez la [référence complète de l'API `liveupdate`](/ref/liveupdate/) pour connaître toutes les fonctions disponibles.

Utilisez `liveupdate.is_built_with_excluded_files()` lorsque le code doit identifier un bundle dont le manifeste de build attend du contenu Live Update exclu :

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Le résultat reflète uniquement les métadonnées du manifeste de build. Cela ne signifie pas qu'une archive est actuellement montée ni qu'une ressource particulière est disponible. Utilisez `liveupdate.get_mounts()` pour inspecter les montages actifs et [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) pour inspecter les hachages de ressources enregistrés dans le manifeste pour un proxy de collection (collection proxy).

Téléchargez une archive ZIP complète et montez-la avec un URI `zip:`. Pour du contenu créé avec un [manifeste d’archives](/manuals/archive-manifest/), gardez la liste des paquets qui fournissent un niveau et ses dépendances et montez-les tous avant de charger le niveau.

## Obtenir les montages {#get-mounts}

`liveupdate.get_mounts()` renvoie les montages actifs dans la session actuelle. Chaque entrée comporte une chaîne `uri`, une valeur numérique `priority` et une valeur hachée `name`. La liste contient également les montages de base du moteur, dont les priorités sont inférieures à zéro et qui ne peuvent pas être supprimés.

Le moteur ne rétablit pas les montages après un redémarrage. Si l'application a besoin de contenu précédemment téléchargé lors d'une session ultérieure, elle doit conserver l'URI, le nom et la priorité du paquet dans ses propres données de sauvegarde et rappeler `liveupdate.add_mount()` au démarrage.

Utilisez le hachage `mount.name` comme clé de la table pour retrouver le fichier de version de chaque paquet. Enregistrez le numéro de version dans le fichier JSON, par exemple `{"version": 2}`.

Appelez `remove_old_mounts()` après avoir monté un paquet et avant de charger son contenu. L’exemple vérifie uniquement les paquets répertoriés dans `version_resources`. Il démonte un paquet si sa version est absente, invalide ou inférieure au minimum requis. Si vous omettez le paramètre personnalisé `game.minimum_lu_version`, l’exemple utilise `1` comme version minimale.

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

Utilisez des chemins de métadonnées uniques pour les différents paquets. La recherche de ressources suit la priorité des montages : utiliser le même chemin dans plusieurs paquets conduirait donc à lire la copie du montage ayant la priorité la plus élevée.

## Utiliser des proxys de collection exclus dans des scripts {#scripting-with-excluded-collection-proxies}

Un proxy de collection exclu de la création du bundle fonctionne comme un proxy de collection normal, avec une différence importante. Lui envoyer un message `load` alors que certaines de ses ressources sont encore indisponibles dans le stockage du bundle provoquera un échec.

Dans le flux de travail fondé sur les archives, vous déterminez généralement à l'avance la ou les archives dont un proxy a besoin et vous les montez avant le chargement. Pour inspecter les hachages de ressources enregistrés dans le manifeste pour un proxy exclu connu, utilisez `collectionproxy.get_resources()`.

Une fois un paquet monté, un proxy exclu et non chargé peut également être redirigé vers une autre collection compilée avec `collectionproxy.set_collection()`. Consultez [Changer la collection d'un proxy exclu](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) pour connaître les restrictions et la séquence de chargement.

Dans l’ancien flux de travail **Exclude**, le manifeste principal du bundle omet les entrées propres au paquet externe. `collectionproxy.get_resources()` lit les métadonnées des dépendances du manifeste sans vérifier que les données de chaque ressource référencée sont effectivement disponibles :

* Avant le montage d'un manifeste de paquet contenant les entrées exclues du proxy, `collectionproxy.get_resources("#proxy")` renvoie une table vide `{}`.
* Une fois le paquet concerné monté, cette fonction renvoie une table non vide de hachages de ressources pour ce proxy, par exemple :

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Cet exemple charge un seul niveau à l’aide du proxy de collection `#level1`. Dans le [manifeste d’archives](/manuals/archive-manifest/), placez le niveau et `/pack/version.json` uniquement dans le paquet `liveupdate`. Par exemple, enregistrez `{"version": 2}` dans le fichier et réglez `game.minimum_lu_version` sur `2`. Envoyez `liveupdate.zip` sur le serveur et donnez à `game.http_url` l’URL du répertoire sans barre oblique finale.

Le script vérifie la version avant de charger le niveau. S’il rejette l’archive ZIP en cache, il télécharge une seule fois une nouvelle copie et la vérifie à son tour. Il ignore les demandes de chargement du même niveau si le chargement est en cours ou si le niveau est déjà chargé. Si un autre script a déjà monté l’archive ZIP ou utilise le nom du point de montage, ce script laisse le montage et le fichier intacts.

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

Testez le téléchargement dans un bundle créé avec `--all-packages`. Lorsque vous lancez le jeu depuis l’éditeur, le niveau est déjà disponible et le script saute l’étape du téléchargement.
