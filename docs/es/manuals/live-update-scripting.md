---
title: Scripting con contenido de Live Update
brief: Descarga y monta los paquetes con la API de Live update antes de cargar su contenido.
---

# Scripting con Live Update

::: sidenote
Usa [manifiestos de archivo](/manuals/archive-manifest/) para crear paquetes con nombre. Los pasos de descarga y montaje de este manual sirven tanto para manifiestos de archivo como para la configuración antigua de Live update. Descarga y monta todos los paquetes necesarios antes de cargar su contenido.
:::

El flujo de montaje principal usa `liveupdate.add_mount()`, `liveupdate.remove_mount()` y `liveupdate.get_mounts()`. Consulta la [referencia completa de la API `liveupdate`](/ref/liveupdate/) para conocer todas las funciones disponibles.

Usa `liveupdate.is_built_with_excluded_files()` cuando el código necesite distinguir un bundle cuyo manifiesto de build espera contenido excluido de Live Update:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Esto solo informa sobre los metadatos del manifiesto de build. No significa que haya un archivo montado en ese momento ni que un recurso concreto esté disponible. Usa `liveupdate.get_mounts()` para inspeccionar los montajes activos y [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) para inspeccionar los hashes de recursos registrados en el manifiesto de un proxy de colección.

Descarga y monta un archivo ZIP completo mediante una URI `zip:`. Para el contenido creado con un [manifiesto de archivo](/manuals/archive-manifest/), lleva un registro de los paquetes que contienen cada nivel y sus dependencias, y móntalos todos antes de cargar el nivel.

<a id="obtener-montajes"></a>

## Obtener montajes {#get-mounts}

`liveupdate.get_mounts()` devuelve los montajes activos en la sesión actual. Cada entrada contiene una cadena `uri`, una prioridad numérica `priority` y un hash `name`. La lista también incluye los montajes base del motor, que tienen prioridades inferiores a cero y no pueden eliminarse.

El motor no restaura los montajes después de reiniciar. Si la aplicación necesita contenido descargado previamente en una sesión posterior, debe guardar la URI, el nombre y la prioridad del paquete en sus propios datos persistentes y volver a llamar a `liveupdate.add_mount()` durante el inicio.

Usa el hash `mount.name` como clave de la tabla para localizar el archivo de versión de cada paquete. Guarda el número de versión en el archivo JSON, por ejemplo `{"version": 2}`.

Llama a `remove_old_mounts()` después de montar un paquete y antes de cargar su contenido. El ejemplo solo comprueba los paquetes incluidos en `version_resources`. Desmonta el paquete si falta la versión, si no es válida o si es inferior a la mínima. Si omites el ajuste personalizado `game.minimum_lu_version`, el ejemplo usa `1` como versión mínima.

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

Usa rutas de metadatos únicas para paquetes distintos. La búsqueda de recursos sigue la prioridad de los montajes, por lo que usar la misma ruta en varios paquetes haría que se leyera la copia del montaje de mayor prioridad.

## Scripting con proxies de colección excluidos

Un proxy de colección (collection proxy) que se ha excluido del bundling funciona como un proxy de colección normal, con una diferencia importante. Enviarle un mensaje `load` mientras todavía tiene recursos que no están disponibles en el almacenamiento del bundle hará que falle.

En el flujo de trabajo basado en archivos comprimidos de Live Update, por lo general decides de antemano qué archivo comprimido o archivos comprimidos necesita un proxy y los montas antes de cargar. Para inspeccionar los hashes de recursos registrados en el manifiesto de un proxy excluido conocido, usa `collectionproxy.get_resources()`.

Después de montar un paquete, un proxy excluido y no cargado también puede redirigirse a otra colección compilada con `collectionproxy.set_collection()`. Consulta [Cambiar la colección de un proxy excluido](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) para conocer las restricciones y la secuencia de carga.

En el flujo antiguo con **Exclude**, el manifiesto principal del bundle omite las entradas exclusivas del paquete externo. `collectionproxy.get_resources()` lee los metadatos de dependencias del manifiesto sin comprobar si están disponibles todos los bloques de datos a los que hace referencia:

* Antes de montar un manifiesto de paquete que contenga las entradas excluidas del proxy, `collectionproxy.get_resources("#proxy")` devuelve una tabla vacía `{}`.
* Después de montar el paquete correspondiente, devuelve una tabla no vacía de hashes de recursos para ese proxy, por ejemplo:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Este ejemplo carga un único nivel mediante el proxy de colección `#level1`. En el [manifiesto de archivo](/manuals/archive-manifest/), incluye el nivel y `/pack/version.json` únicamente en el paquete `liveupdate`. Por ejemplo, guarda `{"version": 2}` en el archivo y asigna el valor `2` a `game.minimum_lu_version`. Sube `liveupdate.zip` al servidor y asigna a `game.http_url` la URL del directorio sin la barra final.

El script comprueba la versión antes de cargar el nivel. Si rechaza el ZIP de la caché, descarga una nueva copia una sola vez y también la comprueba. Mientras el nivel se está cargando o ya está cargado, el script ignora las solicitudes de volver a cargarlo. Si otro script ya ha montado el ZIP o está usando el nombre del montaje, este script deja intactos el montaje y el archivo.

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

Prueba la descarga en un bundle creado con `--all-packages`. Al ejecutar el juego desde el editor, el nivel ya está disponible y el script omite la descarga.
