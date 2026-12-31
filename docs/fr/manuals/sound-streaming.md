---
title: Lecture audio en flux continu dans Defold
brief: Ce manuel explique comment charger des sons en flux continu dans le moteur de jeu Defold
---

# Lecture audio en flux continu {#sound-streaming}

Bien que le comportement par défaut consiste à charger l'intégralité des données audio, il peut également être utile de charger les données par blocs avant leur utilisation. Ce procédé est souvent appelé « lecture en flux continu ».

La lecture audio en flux continu permet de réduire la mémoire nécessaire à l'exécution. Elle présente un autre avantage lorsque vous chargez du contenu en flux continu, par exemple depuis une URL HTTP : vous pouvez mettre à jour le contenu à tout moment et éviter le téléchargement initial.

### Exemple {#example}

Un projet exemple présente cette configuration : [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Activer la lecture audio en flux continu {#how-to-enable-streaming-sounds}

### Méthode simple {#easy-way}

Pour lire en flux continu des fichiers WAV, Ogg Vorbis ou Ogg Opus depuis l’archive de ressources, activez [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) dans *game.project*. Pour Opus, activez aussi **Include Sound Decoder: Opus** dans le [manifeste de l’application](/manuals/app-manifest/#sound).

### Ressources à l'exécution {#runtime-resources}

Vous pouvez également créer une nouvelle ressource de données audio et l'affecter à un composant (component) sonore.

Pour cela :
* Chargez le début du fichier audio, en incluant son en-tête.
* Créez une nouvelle ressource de données audio en appelant [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Affectez la nouvelle ressource de données audio au composant sonore avec [`go.set()`](/ref/go#go.set)

Voici un extrait du projet exemple qui utilise `http.request()` pour récupérer la partie initiale du fichier audio.

::: sidenote
Pour que le chargement en flux continu fonctionne, le serveur web doit prendre en charge les [requêtes HTTP par plage](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) et renvoyer le code d'état `206`. Si le serveur ignore l'en-tête `Range` et renvoie le code d'état `200`, l'exemple ci-dessous crée à la place une ressource classique, sans chargement en flux continu, à partir de la réponse complète.
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- override the resource data on the component
    sound.play(self.component)            -- start playing the sound
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- Callback for the http response.
local function http_result(self, _id, response)
    if response.status ~= 200 and response.status ~= 206 then
        return
    end

    local options = {
        data = response.response,
    }

    if response.status == 206 then
        local rstart, _, filesize = parse_content_range(response.headers["content-range"])
        if rstart ~= 0 or not filesize then
            print("Invalid Content-Range response")
            return
        end

        -- A partial resource enables streaming. filesize is the size of the
        -- complete file, not only the returned range.
        if #response.response < filesize then
            options.filesize = filesize
            options.partial = true
        end
    end

    local relative_path = self.filename
    print("Creating resource", relative_path)
    local resource_hash = resource.create_sound_data(relative_path, options)
    play_sound(self, resource_hash)
end

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end
```

## Fournisseurs de ressources {#resource-providers}

Vous pouvez utiliser d'autres moyens pour charger le bloc initial du fichier audio. Retenez que les autres blocs sont chargés depuis le système de ressources et ses fournisseurs de ressources. Dans cet exemple, nous ajoutons un nouveau fournisseur de fichiers (HTTP) en ajoutant un point de montage de mise à jour en direct à l'aide de [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Vous trouverez un exemple fonctionnel dans [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

```lua
-- See http_result() from above example

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- Request the initial part of the file
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- once the mount is ready, we can start our request for downloading the first chunk
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## Cache de blocs audio {#sound-chunk-cache}

Dans *game.project*, [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) fixe la taille du cache partagé par tous les sons lus en flux continu.

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) détermine le nombre d’octets que Defold lit au départ pour chaque son de l’archive. Les fichiers qui tiennent dans ce bloc sont chargés en entier. Pour les fichiers plus grands, le premier bloc reste en cache tant que la ressource est chargée.

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) définit la taille des lectures suivantes. Defold peut retirer ces blocs du cache pour faire de la place aux nouveaux.

::: important
Prévoyez assez de place pour tous les premiers blocs conservés en cache et les blocs supplémentaires nécessaires à la lecture. Si le cache se remplit, la lecture risque de subir des coupures ou d’échouer.
:::
