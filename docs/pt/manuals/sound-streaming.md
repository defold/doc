---
title: Streaming de som no Defold
brief: Este manual explica como fazer streaming de sons para a engine de jogos Defold
---

# Streaming de som {#sound-streaming}

Embora o comportamento padrão seja carregar os dados de som por completo, também pode ser vantajoso carregar os dados em partes, antes de serem usados. Isso costuma ser chamado de "streaming".

Um benefício do streaming de som é que ele exige menos memória em tempo de execução. Outro é que, se você estiver transmitindo conteúdo de, por exemplo, uma url http, pode atualizar esse conteúdo a qualquer momento e também evitar o download inicial.

### Exemplo

Há um projeto de exemplo demonstrando essa configuração: [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming)

## Como ativar streaming de sons

### Forma fácil

Para reproduzir arquivos WAV, Ogg Vorbis ou Ogg Opus por streaming a partir do arquivo de recursos, ative [`sound.stream_enabled`](/manuals/project-settings/#stream-enabled) em *game.project*. Para Opus, ative também **Include Sound Decoder: Opus** no [Manifesto do aplicativo](/manuals/app-manifest/#sound).

### Recursos em tempo de execução

Você também pode criar um novo recurso de dados de som e atribuí-lo a um componente de som.

Faça isso assim:
* Carregue o início do arquivo de som, incluindo o cabeçalho.
* Crie um novo recurso de dados de som chamando [`resource.create_sound_data()`](/ref/resource/#resource.create_sound_data).
* Atribua o novo recurso de dados de som ao componente de som usando [`go.set()`](/ref/go#go.set)

Aqui está um trecho do projeto de exemplo, usando `http.request()` para obter o arquivo de som inicial.

::: sidenote
O streaming propriamente dito exige que o servidor web respeite as [requisições HTTP range](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) e retorne o status `206`. Se o servidor ignorar o cabeçalho `Range` e retornar o status `200`, o exemplo abaixo criará um recurso normal, sem streaming, a partir da resposta completa.
:::

```lua
local function play_sound(self, hash)
    go.set(self.component, "sound", hash) -- sobrescreve os dados de recurso no componente
    sound.play(self.component)            -- começa a tocar o som
end

local function parse_content_range(value)
    if not value then
        return nil
    end
    local rstart, rend, filesize = value:match("^bytes%s+(%d+)%-(%d+)/(%d+)$")
    return tonumber(rstart), tonumber(rend), tonumber(filesize)
end

-- Callback da resposta http.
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

        -- Um recurso parcial ativa o streaming. filesize é o tamanho do
        -- arquivo completo, não apenas do intervalo retornado.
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

## Provedores de recursos

Você pode usar outros meios para carregar o bloco inicial do arquivo de som. O ponto importante é lembrar que o restante dos blocos é carregado pelo sistema de recursos e seus provedores de recursos. Neste exemplo, adicionamos um novo provedor de arquivos (http) ao adicionar uma montagem de live update, chamando [liveupdate.add_mount()](/ref/liveupdate/#liveupdate.add_mount).

Você pode encontrar um exemplo funcional em [https://github.com/defold/example-sound-streaming](https://github.com/defold/example-sound-streaming).

```lua
-- Veja http_result() no exemplo acima

local function load_web_sound(base_url, relative_path)
    local url = base_url .. "/" .. relative_path
    local headers = {}
    -- Solicita a parte inicial do arquivo
    headers['Range'] = string.format("bytes=%d-%d", 0, 16384-1)

    http.request(url, "GET", http_result, headers, nil, { ignore_cache = true })
end

function init(self)
    self.base_url = "http://my.server.com"
    self.filename = "/path/to/sound.ogg"

    liveupdate.add_mount("webmount", self.base_url, 100, function (_self, _name, _uri, _result)
                    -- quando a montagem estiver pronta, podemos iniciar a requisição para baixar o primeiro bloco
                    load_web_sound(self.base_url, self.filename)
                end)
end

function final(self)
    liveupdate.remove_mount("webmount")
end
```

## Cache de blocos de som

Em *game.project*, [`sound.stream_cache_size`](/manuals/project-settings/#stream-cache-size) define o tamanho do cache compartilhado por todos os sons reproduzidos por streaming.

[`sound.stream_preload_size`](/manuals/project-settings/#stream-preload-size) determina quantos bytes o Defold lê inicialmente de cada som no arquivo de recursos. Os arquivos que cabem nesse limite são carregados por inteiro. Para arquivos maiores, o primeiro bloco permanece no cache enquanto o recurso estiver carregado.

[`sound.stream_chunk_size`](/manuals/project-settings/#stream-chunk-size) define o tamanho das leituras seguintes. O Defold pode remover esses blocos do cache para abrir espaço para novos blocos.

::: important
Reserve espaço suficiente para todos os blocos iniciais retidos e os blocos adicionais necessários durante a reprodução. Se o cache ficar cheio, a reprodução poderá sofrer interrupções ou falhar.
:::
