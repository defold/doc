---
title: Programando conteúdo Live Update
brief: Baixe e monte pacotes com a API de Live Update antes de carregar seu conteúdo.
---

# Programando Live Update

::: sidenote
Use [manifestos de arquivo](/manuals/archive-manifest/) para criar pacotes nomeados. O fluxo de download e montagem descrito aqui funciona tanto com manifestos de arquivo quanto com configurações legadas de Live Update. Baixe e monte todos os pacotes necessários antes de carregar seu conteúdo.
:::

O fluxo principal de montagem usa `liveupdate.add_mount()`, `liveupdate.remove_mount()` e `liveupdate.get_mounts()`. Consulte a [referência completa da API `liveupdate`](/ref/liveupdate/) para conhecer todas as funções disponíveis.

Use `liveupdate.is_built_with_excluded_files()` quando o código precisar identificar um pacote cujo manifesto de build espera conteúdo de Live Update excluído:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Essa função informa apenas os metadados do manifesto de build. Ela não significa que um arquivo está montado no momento nem que um recurso específico está disponível. Use `liveupdate.get_mounts()` para inspecionar mounts ativos e [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) para inspecionar os hashes de recursos registrados no manifesto de um proxy de coleção.

Baixe e monte um arquivo ZIP completo usando uma URI `zip:`. Para conteúdo criado com um [manifesto de arquivo](/manuals/archive-manifest/), acompanhe quais pacotes fornecem uma fase e suas dependências e monte todos eles antes de carregar a fase.

<a id="obter-mounts"></a>

## Obter mounts {#get-mounts}

`liveupdate.get_mounts()` retorna os mounts ativos na sessão atual. Cada entrada contém uma string `uri`, uma prioridade numérica `priority` e um hash `name`. A lista também contém os mounts-base da engine, cujas prioridades são menores que zero e que não podem ser removidos.

Os mounts não são restaurados pela engine após uma reinicialização. Se a aplicação precisar usar conteúdo baixado anteriormente em uma sessão posterior, ela deverá persistir a URI, o nome e a prioridade do pacote em seus próprios dados salvos e chamar `liveupdate.add_mount()` novamente durante a inicialização.

Use o hash `mount.name` como chave da tabela para localizar o arquivo de versão de cada pacote. Salve o número da versão no arquivo JSON, por exemplo, `{"version": 2}`.

Chame `remove_old_mounts()` após montar um pacote e antes de carregar seu conteúdo. O exemplo verifica apenas os pacotes listados em `version_resources`. Ele desmonta o pacote se a versão estiver ausente, for inválida ou for inferior à mínima exigida. Se você omitir a configuração personalizada `game.minimum_lu_version`, o exemplo usará `1` como versão mínima.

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

Use caminhos de metadados exclusivos para pacotes diferentes. A busca de recursos segue a prioridade dos mounts; portanto, usar o mesmo caminho em vários pacotes faria com que a cópia do mount de maior prioridade fosse lida.

## Programando com proxies de coleção excluídos

Um proxy de coleção que foi excluído do empacotamento funciona como um proxy de coleção normal, com uma diferença importante. Enviar uma mensagem `load` enquanto ele ainda tiver recursos indisponíveis no armazenamento do pacote fará com que ele falhe.

No fluxo baseado em arquivos, você geralmente decide com antecedência de qual arquivo ou arquivos um proxy precisa e os monta antes de carregar. Para inspecionar os hashes de recursos registrados no manifesto de um proxy excluído conhecido, use `collectionproxy.get_resources()`.

Depois que um pacote for montado, um proxy excluído e descarregado também pode ser redirecionado para outra coleção compilada com `collectionproxy.set_collection()`. Consulte [Alterando a coleção de um proxy excluído](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) para conhecer as restrições e a sequência de carregamento.

No fluxo legado com **Exclude**, o manifesto principal incluído na aplicação omite as entradas exclusivas do pacote externo. `collectionproxy.get_resources()` lê os metadados de dependências do manifesto. A função não verifica se todos os blocos de dados referenciados estão disponíveis:

* Antes que um manifesto de pacote contendo as entradas excluídas do proxy seja montado, `collectionproxy.get_resources("#proxy")` retorna uma tabela vazia `{}`.
* Depois que o pacote relevante é montado, ela retorna uma tabela não vazia de hashes de recursos para esse proxy, por exemplo:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Este exemplo carrega uma única fase por meio do proxy de coleção `#level1`. No [manifesto de arquivo](/manuals/archive-manifest/), inclua a fase e `/pack/version.json` somente no pacote `liveupdate`. Por exemplo, salve `{"version": 2}` no arquivo e defina `game.minimum_lu_version` como `2`. Envie `liveupdate.zip` para o servidor e defina `game.http_url` como a URL do diretório sem a barra final.

O script verifica a versão antes de carregar a fase. Se rejeitar o ZIP em cache, ele baixa uma nova cópia uma única vez e também verifica a versão dessa cópia. O script ignora novas solicitações para carregar a mesma fase se ela estiver sendo carregada ou já estiver carregada. Se outro script já tiver montado o ZIP ou estiver usando o nome do mount, este script mantém o mount e o arquivo intactos.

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

Teste o download em um bundle criado com `--all-packages`. Quando você executa o jogo pelo editor, a fase já está disponível e o script pula a etapa de download.
