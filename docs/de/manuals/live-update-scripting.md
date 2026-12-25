---
title: Live-Update-Inhalte per Skript verwenden
brief: Lade Pakete mit der Live-Update-API herunter und binde sie ein, bevor du ihre Inhalte lädst.
---

# Live Update per Skript verwenden {#scripting-live-update}

::: sidenote
Erstelle benannte Pakete mit [Archivmanifesten](/manuals/archive-manifest/). Der hier beschriebene Ablauf zum Herunterladen und Einbinden unterstützt sowohl Archivmanifeste als auch die bisherigen Live-Update-Einstellungen. Lade alle benötigten Pakete herunter und binde sie ein, bevor du ihre Inhalte lädst.
:::

Der grundlegende Arbeitsablauf für Einbindungen (mounts) verwendet `liveupdate.add_mount()`, `liveupdate.remove_mount()` und `liveupdate.get_mounts()`. Alle verfügbaren Funktionen findest du in der vollständigen [API-Referenz zu `liveupdate`](/ref/liveupdate/).

Verwende `liveupdate.is_built_with_excluded_files()`, wenn dein Code ein Bundle erkennen muss, dessen Build-Manifest ausgeschlossene Live-Update-Inhalte erwartet:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Dies gibt nur Metadaten des Build-Manifests zurück. Es bedeutet nicht, dass derzeit ein Archiv eingebunden ist oder eine bestimmte Ressource verfügbar ist. Verwende `liveupdate.get_mounts()`, um aktive Einbindungen zu untersuchen, und [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources), um die im Manifest verzeichneten Ressourcen-Hashwerte für einen Sammlungs-Proxy (collection proxy) zu untersuchen.

Lade ein vollständiges ZIP-Archiv herunter und binde es mit einer `zip:`-URI ein. Wenn du die Inhalte mit einem [Archivmanifest](/manuals/archive-manifest/) erstellt hast, halte fest, welche Pakete ein Level und seine Abhängigkeiten bereitstellen. Binde sie alle ein, bevor du das Level lädst.

## Einbindungen abrufen {#get-mounts}

`liveupdate.get_mounts()` gibt die Einbindungen zurück, die in der aktuellen Sitzung aktiv sind. Jeder Eintrag hat eine Zeichenfolge `uri`, einen numerischen Wert `priority` und einen Hashwert `name`. Die Liste enthält auch die Basiseinbindungen der Engine, deren Prioritäten unter null liegen und die nicht entfernt werden können.

Die Engine stellt Einbindungen nach einem Neustart nicht wieder her. Wenn die Anwendung zuvor heruntergeladene Inhalte in einer späteren Sitzung benötigt, muss sie die URI, den Namen und die Priorität des Pakets in ihren eigenen Speicherdaten dauerhaft speichern und beim Start erneut `liveupdate.add_mount()` aufrufen.

Verwende den Hashwert `mount.name` als Tabellenschlüssel, um die Versionsdatei des jeweiligen Pakets zu finden. Speichere die Versionsnummer in der JSON-Datei, zum Beispiel `{"version": 2}`.

Rufe `remove_old_mounts()` nach dem Einbinden eines Pakets auf, bevor du dessen Inhalt lädst. Das Beispiel prüft nur die in `version_resources` aufgeführten Pakete. Es hängt ein Paket aus, wenn die Versionsnummer fehlt, ungültig ist oder unter der Mindestversion liegt. Ohne die benutzerdefinierte Einstellung `game.minimum_lu_version` verwendet das Beispiel `1` als Mindestversion.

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

Verwende für verschiedene Pakete eindeutige Metadatenpfade. Die Ressourcensuche folgt der Priorität der Einbindungen. Wenn du denselben Pfad in mehreren Paketen verwendest, wird daher die Kopie aus der Einbindung mit der höchsten Priorität gelesen.

## Skripte mit ausgeschlossenen Sammlungs-Proxys {#scripting-with-excluded-collection-proxies}

Ein Sammlungs-Proxy, der von der Bundle-Erstellung ausgeschlossen wurde, funktioniert wie ein normaler Sammlungs-Proxy, mit einem wichtigen Unterschied. Wenn du ihm eine `load`-Nachricht sendest, während noch Ressourcen im Bundle-Speicher fehlen, schlägt das Laden fehl.

Beim Arbeitsablauf mit Archiven legst du in der Regel im Voraus fest, welche Archive ein Proxy benötigt, und bindest sie vor dem Laden ein. Um die im Manifest verzeichneten Ressourcen-Hashwerte für einen bekannten ausgeschlossenen Proxy zu untersuchen, verwende `collectionproxy.get_resources()`.

Nachdem ein Paket eingebunden wurde, kann ein ausgeschlossener und entladener Proxy mit `collectionproxy.set_collection()` auch auf eine andere kompilierte Sammlung (collection) umgeleitet werden. Die Einschränkungen und die Ladereihenfolge findest du unter [Die Sammlung eines ausgeschlossenen Proxys ändern](/manuals/collection-proxy/#changing-an-excluded-proxys-collection).

Beim bisherigen Verfahren mit **Exclude** lässt das mitgelieferte Hauptmanifest Einträge weg, die ausschließlich zum externen Paket gehören. `collectionproxy.get_resources()` liest Abhängigkeitsmetadaten aus dem Manifest. Die Funktion prüft nicht, ob die Daten zu jeder referenzierten Ressource verfügbar sind:

* Bevor ein Paketmanifest mit den ausgeschlossenen Einträgen des Proxys eingebunden wird, gibt `collectionproxy.get_resources("#proxy")` eine leere Tabelle `{}` zurück.
* Nachdem das entsprechende Paket eingebunden wurde, gibt die Funktion eine nicht leere Tabelle mit Ressourcen-Hashwerten für diesen Proxy zurück, zum Beispiel:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Dieses Beispiel lädt ein einzelnes Level über den Sammlungs-Proxy `#level1`. Füge das Level und `/pack/version.json` im [Archivmanifest](/manuals/archive-manifest/) nur dem Paket `liveupdate` hinzu. Speichere zum Beispiel `{"version": 2}` in der Datei und setze `game.minimum_lu_version` auf `2`. Lade `liveupdate.zip` auf den Server hoch und trage in `game.http_url` die URL des Verzeichnisses ohne abschließenden Schrägstrich ein.

Das Skript prüft die Version, bevor es das Level lädt. Lehnt es das ZIP-Archiv im Cache ab, lädt es einmal eine neue Kopie herunter und prüft diese ebenfalls. Solange das Level geladen wird oder bereits geladen ist, ignoriert das Skript weitere Ladeanfragen für dieses Level. Wenn ein anderes Skript das ZIP-Archiv bereits eingebunden hat oder den Namen der Einbindung verwendet, lässt dieses Skript die Einbindung und die Datei unverändert.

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

Teste den Download in einem mit `--all-packages` erstellten Bundle. Wenn du das Spiel aus dem Editor startest, ist das Level bereits verfügbar und das Skript überspringt den Download.
