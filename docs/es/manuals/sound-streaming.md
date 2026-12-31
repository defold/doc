---
title: Streaming de sonido en Defold
brief: Este manual explica cómo hacer streaming de sonidos en el motor de videojuegos Defold
---

# Streaming de sonido {#sound-streaming}

Aunque el comportamiento por defecto es cargar los datos de sonido completos, también puede ser beneficioso cargar los datos en fragmentos antes de usarlos. Esto suele llamarse "streaming".

Una ventaja del streaming de sonido es que requiere menos memoria en tiempo de ejecución. Otra es que, si haces streaming de contenido desde, por ejemplo, una URL HTTP, puedes actualizar el contenido en cualquier momento y también evitar la descarga inicial.

### Ejemplo

Hay un proyecto de ejemplo que muestra esta configuración: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Cómo habilitar sonidos en streaming

### Forma sencilla

Para reproducir en streaming archivos WAV, Ogg Vorbis u Ogg Opus desde el archivo de recursos, activa [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) en *game.project*. Para Opus, activa también **Include Sound Decoder: Opus** en el [manifiesto de la aplicación](/manuals/app-manifest/#sound).

### Recursos de runtime

También puedes crear un nuevo recurso de datos de sonido y asignarlo a un componente de sonido.

Para hacerlo:
* Carga el inicio del archivo de sonido, incluido el encabezado.
* Crea un nuevo recurso de datos de sonido llamando a [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Asigna el nuevo recurso de datos de sonido al componente de sonido usando [`go.set()`](/ref/go#go.set)

Aquí hay un extracto del proyecto de ejemplo, que usa `http.request()` para obtener la parte inicial del archivo de sonido.

::: sidenote
El streaming real requiere que el servidor web respete las [solicitudes HTTP de rango](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) y devuelva el estado `206`. Si el servidor ignora el encabezado `Range` y devuelve el estado `200`, el ejemplo siguiente crea en su lugar un recurso normal sin streaming a partir de la respuesta completa.
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- sobrescribe los datos del recurso en el componente
    sound.play(self.component)            -- empieza a reproducir el sonido
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- Callback para la respuesta HTTP.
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

        -- Un recurso parcial habilita el streaming. filesize es el tamaño del
        -- archivo completo, no solo el del rango devuelto.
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

## Proveedores de recursos

Puedes usar otros medios para cargar el fragmento inicial del archivo de sonido. Lo importante que debes recordar es que el resto de los fragmentos se cargan desde el sistema de recursos y sus proveedores de recursos. En este ejemplo, agregamos un nuevo proveedor de archivos (http) mediante un montaje de live update, llamando a [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Puedes encontrar un ejemplo funcional en [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

```lua
-- Consulta http_result() en el ejemplo anterior

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- Solicita la parte inicial del archivo
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- cuando el montaje esté listo, podemos iniciar la solicitud para descargar el primer fragmento
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## Caché de fragmentos de sonido

En *game.project*, [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) define el tamaño de la caché compartida por todos los sonidos en streaming.

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) determina cuántos bytes lee Defold inicialmente de cada sonido del archivo de recursos. Los archivos que caben se cargan por completo. En los archivos más grandes, el primer fragmento permanece en la caché mientras el recurso esté cargado.

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) define el tamaño de las lecturas posteriores. Defold puede eliminar estos fragmentos de la caché para hacer sitio a otros nuevos.

::: important
Reserva espacio suficiente para todos los fragmentos iniciales que se conservan y los fragmentos adicionales necesarios durante la reproducción. Si la caché se llena, la reproducción puede sufrir cortes o fallar.
:::
