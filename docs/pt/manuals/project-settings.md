---
title: Configurações de projeto do Defold
brief: Este manual descreve como as configurações específicas de projeto funcionam no Defold.
---

# Configurações de projeto {#project-settings}

O arquivo *game.project* contém todas as configurações globais do projeto. Ele deve permanecer na pasta raiz do projeto e deve se chamar *game.project*. A primeira coisa que a engine faz ao iniciar e lançar seu jogo é procurar esse arquivo.

Toda configuração no arquivo pertence a uma categoria. Quando você abre o arquivo, o Defold apresenta todas as configurações agrupadas por categoria.

![Project settings](images/project-settings/settings.jpg)


## Formato do arquivo {#file-format}

As configurações em *game.project* geralmente são alteradas dentro do Defold, mas o arquivo também pode ser editado em qualquer editor de texto padrão. O arquivo segue o padrão de formato de arquivo INI e se parece com isto:

```ini
[category1]
setting1 = value
setting2 = value
[category2]
...
```

Um exemplo real é:

```ini
[bootstrap]
main_collection = /main/main.collectionc
```

o que significa que a configuração *main_collection* pertence à categoria *bootstrap*. Sempre que uma referência de arquivo é usada, como no exemplo acima, o caminho precisa receber um caractere 'c' no final, o que significa que você está referenciando a versão compilada do arquivo. Observe também que a pasta que contém *game.project* será a raiz do projeto, por isso há uma '/' inicial no caminho da configuração.


## Acesso em tempo de execução {#runtime-access}

É possível ler valores de *game.project* em tempo de execução usando [`sys.get_config_string(key)`](/ref/sys/#sys.get_config_string), [`sys.get_config_number(key)`](/ref/sys/#sys.get_config_number), [`sys.get_config_int(key)`](/ref/sys/#sys.get_config_int) e [`sys.get_config_boolean(key)`](/ref/sys/#sys.get_config_boolean). Exemplos:

```lua
local title = sys.get_config_string("project.title")
local gravity_y = sys.get_config_number("physics.gravity_y")
local fullscreen = sys.get_config_boolean("display.fullscreen", false)
```

::: sidenote
A chave é uma combinação da categoria e do nome da configuração, separados por ponto, escrita em letras minúsculas com quaisquer espaços substituídos por underscores. Exemplos: o campo "Title" da categoria "Project" se torna `project.title` e o campo "Gravity Y" da categoria "Physics" se torna `physics.gravity_y`.
:::


## Seções e configurações {#sections-and-settings}

Abaixo estão todas as configurações disponíveis, organizadas por categoria.

### Project

#### Title
O título da aplicação.

#### Version
A versão da aplicação.

#### Publisher
Nome do publisher.

#### Developer
Nome do desenvolvedor.

#### Write Log File
Controla quando a engine grava um arquivo de log. Opções:

- "Never": Não grava um arquivo de log.
- "Debug": Grava um arquivo de log apenas para builds Debug.
- "Always": Grava um arquivo de log para builds Debug e Release.

Se mais de uma instância estiver sendo executada a partir do editor, o arquivo será chamado *instance_2_log.txt*, com `2` sendo o índice da instância. Se uma única instância estiver sendo executada, ou se estiver sendo executada a partir de um pacote, o arquivo será chamado *log.txt*. O local do arquivo de log será um dos seguintes caminhos (tentados em ordem):

1. O caminho especificado em *project.log_dir* (configuração oculta)
2. O caminho de log do sistema:
  * macOS/iOS: `NSDocumentDirectory`
  * Android: `Context.getExternalFilesDir()`
  * Outros: raiz da aplicação
3. O caminho de suporte da aplicação
  * macOS/iOS: `NSApplicationSupportDirectory`
  * Windows: `CSIDL_APPDATA` (por exemplo, `C:\Users\<username>\AppData\Roaming`)
  * Android: `Context.getFilesDir()`
  * Linux: variável de ambiente `HOME`

#### Minimum Log Level
Especifica o nível mínimo de log para o sistema de logging. Somente logs nesse nível ou acima dele serão mostrados.

#### Compress Archive
Habilita a compressão de arquivos de dados no fluxo legado. Em projetos que usam um [manifesto de arquivo](/manuals/archive-manifest/), a compressão de arquivos é definida em Base e em cada pacote nomeado.

#### Dependencies
Uma lista de URLs para os *Library URL*s do projeto. Consulte o [manual de Bibliotecas](/manuals/libraries/) para mais informações.

#### Dependencies Metadata
`project.dependencies_metadata` inclui metadados sobre dependências de bibliotecas no pacote da aplicação. Desativado por padrão. Os metadados podem ser lidos em tempo de execução com `sys.load_resource("/.internal/dependencies.json")`.

#### Custom Resources
`custom_resources`
:[Custom Resources](../shared/custom-resources.md)

O carregamento de recursos personalizados é abordado em mais detalhes no [manual de Acesso a Arquivos](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

Caminhos contribuídos por extensões por meio de `custom_resources.default` em `ext.properties` são combinados com esta configuração. Consulte [recursos personalizados de extensões](/manuals/extensions/#custom-resources) para ver um exemplo.

#### Bundle Resources
`bundle_resources`
:[Bundle Resources](../shared/bundle-resources.md)

O carregamento de recursos de pacote é abordado em mais detalhes no [manual de Acesso a Arquivos](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

#### Bundle Exclude Resources
`bundle_exclude_resources`
Uma lista separada por vírgulas de recursos que não devem ser incluídos no pacote. Ou seja, eles são removidos do resultado da coleta da etapa `bundle_resources`.

---

### Bootstrap

#### Main Collection
Referência de arquivo da coleção a usar para iniciar a aplicação, `/logic/main.collection` por padrão.

#### Render
Qual arquivo de configuração de renderização usar, que define o pipeline de renderização, `/builtins/render/default.render` por padrão.

---

### Archive

#### Manifest {#archive-manifest}
`archive.manifest` seleciona um recurso `.archivemanifest` com as regras dos pacotes, as predefinições de compressão e o diretório de saída dos pacotes externos. Consulte o [manual de manifestos de arquivo](/manuals/archive-manifest/) para configurá-lo e empacotar a aplicação. Limpe qualquer seleção explícita de `liveupdate.settings` antes de atribuir um manifesto.

---

### Library

#### Include Dirs
Uma lista de diretórios separados por espaço que devem ser compartilhados a partir do seu projeto via compartilhamento de biblioteca. Consulte o [manual de Bibliotecas](/manuals/libraries/) para mais informações.

#### Defold Min Version
`library.defold_min_version` especifica a versão mínima do Defold/Bob necessária para usar este projeto como biblioteca, por exemplo, `1.11.2`. Deixe vazio para não exigir uma versão mínima.

---

### Engine

#### Run While Iconified
Permite que a engine continue em execução enquanto a janela da aplicação está iconificada (somente plataformas desktop).

#### Fixed Update Frequency
A frequência de atualização da função de ciclo de vida `fixed_update(self, dt)`. Em Hertz.

#### Max Time Step
Se o passo de tempo ficar grande demais durante um único frame, ele será limitado a este valor máximo. Em segundos.

---

### Display

Em plataformas desktop, janelas da engine abertas pelo editor podem restaurar um tamanho salvo em uma execução anterior. Escolha <kbd>Debug ▸ Reset Simulated Resolution</kbd> para limpar os tamanhos memorizados e voltar ao tamanho configurado, mantendo as posições de janela salvas. Consulte [posicionamento e redefinição da janela da engine](/manuals/editor/#engine-window-placement) para mais detalhes.

#### Width
A largura em pixels da janela da aplicação.

#### Height
A altura em pixels da janela da aplicação.

#### High Dpi
Cria um back buffer high dpi em displays que oferecem suporte a isso. Normalmente o jogo será renderizado no dobro da resolução definida nas configurações *Width* e *Height*, que ainda serão a resolução lógica usada em scripts e propriedades.

No HTML5, use [Min Pixel Ratio](#min-pixel-ratio) e [Max Pixel Ratio](#max-pixel-ratio) para limitar a escala de renderização quando esta configuração estiver habilitada.

#### Samples
Número de amostras usadas na suavização de bordas. O valor padrão `0` desativa a suavização.

Esta configuração controla a janela. [Alvos de renderização com múltiplas amostras](/manuals/render/#multisampled-render-targets) fora da tela têm sua própria contagem de amostras.

#### Fullscreen
Marque se a aplicação deve iniciar em tela cheia. Se desmarcado, a aplicação roda em janela.

#### Update Frequency
A taxa de quadros desejada em Hertz. Defina como 0 para taxa de quadros variável. Um valor maior que 0 resultará em uma taxa de quadros fixa, limitada em tempo de execução em relação à taxa de quadros real (o que significa que você não pode atualizar o loop do jogo duas vezes em um frame da engine). Use [`sys.set_update_frequency(hz)`](https://defold.com/ref/sys/?q=set_update_frequency#sys.set_update_frequency:frequency) para alterar esse valor em tempo de execução. Essa configuração também funciona em builds headless.

#### Swap interval
Este valor inteiro controla como a aplicação lida com vsync. 0 desabilita vsync, e o valor padrão é 1. Ao usar um adaptador OpenGL, esse valor define o número de frames entre [trocas de buffer](https://www.khronos.org/opengl/wiki/Swap_Interval) da janela. Para Vulkan, não há conceito integrado de swap interval; em vez disso, o valor controla se vsync deve ser habilitado ou não.

#### Vsync
Configuração de compatibilidade legada. Esta configuração está obsoleta; use **Swap Interval** em projetos novos. Se desabilitada, ela força o intervalo de troca efetivo para `0`. Se habilitada, **Swap Interval** determina o valor efetivo.

#### Display Profiles
Especifica qual arquivo de perfis de exibição usar, `/builtins/render/default.display_profilesc` por padrão. Saiba mais no [manual de Layouts de GUI](/manuals/gui-layouts/#creating-display-profiles).

#### Dynamic Orientation
Marque se o app deve alternar dinamicamente entre retrato e paisagem na rotação do dispositivo. Observe que o aplicativo de desenvolvimento atualmente não respeita essa configuração.

#### Display Device Info
Emite informações da GPU no console durante a inicialização.

---

### Render

#### Clear Color Red
Canal vermelho da cor de limpeza, usado pelo script de renderização e quando a janela é criada.

#### Clear Color Green
Canal verde da cor de limpeza, usado pelo script de renderização e quando a janela é criada.

#### Clear Color Blue
Canal azul da cor de limpeza, usado pelo script de renderização e quando a janela é criada.

#### Clear Color Alpha
Canal alfa da cor de limpeza, usado pelo script de renderização e quando a janela é criada.

#### GPU-Driven Instancing {#gpu-driven-instancing}
Em dispositivos compatíveis, o Defold usa por padrão o descarte na GPU e chamadas de desenho indiretas para [instâncias de modelos que atendem aos requisitos](/manuals/material/#instancing). Se o recurso não estiver disponível ou se você definir `render.gpu_driven_instancing` como `0`, o Defold usa o descarte na CPU e chamadas de desenho diretas.

#### Vector Font Bands {#vector-font-bands}
`render.vector_font_bands` define o número de faixas de curvas por eixo para [fontes vetoriais](/manuals/font/#vector-fonts). Usar mais faixas pode reduzir o trabalho do shader de fragmentos, mas ocupa mais espaço no cache de glifos. Se o valor estiver fora do intervalo de `1` a `32`, o Defold emite um aviso em tempo de execução e usa o valor padrão `8`.

---

### Physics

#### Max Collision Object Count
Número máximo de objetos de colisão.

#### Type
Qual tipo de física usar, `2D` ou `3D`.

#### Gravity X
Gravidade do mundo ao longo do eixo x. Em metros por segundo.

#### Gravity Y
Gravidade do mundo ao longo do eixo y. Em metros por segundo.

#### Gravity Z
Gravidade do mundo ao longo do eixo z. Em metros por segundo.

#### Debug
Marque se a física deve ser visualizada para depuração.

#### Debug Alpha
Valor do componente alfa para física visualizada, `0`--`1`.

#### World Count
Número máximo de mundos de física simultâneos, `4` por padrão. Se você carregar mais de 4 mundos simultaneamente por meio de proxies de coleção, precisa aumentar esse valor. Esteja ciente de que cada mundo de física aloca uma quantidade considerável de memória.

#### Scale
Diz à engine de física como escalar os mundos de física em relação ao mundo do jogo para precisão numérica, `0.01`--`1.0`. Se o valor for definido como `0.02`, isso significa que a engine de física verá 50 unidades como 1 metro ($1 / 0.02$).

#### Allow Dynamic Transforms
Marque se a engine de física deve aplicar a transformação de um objeto de jogo a quaisquer componentes de objeto de colisão anexados. Isso pode ser usado para mover, escalar e rotacionar formas de colisão, mesmo as dinâmicas.

#### Use Fixed Timestep
Marque se a engine de física deve usar atualizações fixas e independentes da taxa de quadros. Use esta configuração em combinação com a função de ciclo de vida `fixed_update(self, dt)` e a configuração de projeto `engine.fixed_update_frequency` para interagir com a engine de física em intervalos regulares. Para novos projetos, a configuração recomendada é `true`.

#### Debug Scale
O tamanho para desenhar objetos unitários em física, como tríades e normais.

#### Max Collisions
Quantas colisões serão relatadas de volta aos scripts.

#### Max Contacts
Quantos pontos de contato serão relatados de volta aos scripts.

#### Contact Impulse Limit
Ignora impulsos de contato com valores menores que esta configuração.

#### Ray Cast Limit 2d
O número máximo de requisições de ray cast 2d por frame.

#### Ray Cast Limit 3d
O número máximo de requisições de ray cast 3d por frame.

#### Trigger Overlap Capacity
O número máximo de gatilhos de física sobrepostos.

#### Velocity Threshold
Velocidade mínima que resultará em colisões elásticas.

#### Max Fixed Timesteps
O <kbd>Limite de Timesteps Fixos</kbd> define o número máximo de subpassos que a simulação do Bullet 3D executa por atualização. Esse limite restringe o trabalho de recuperação após um quadro lento e afeta o Bullet mesmo quando <kbd>Usar Timestep Fixo</kbd> (**Use Fixed Timestep**) está desativado. Consulte [Box3D](/manuals/project-settings/#box3d) para ver as configurações do solver dessa engine.

---

### Graphics

#### Default Texture Min Filter
Especifica qual filtragem usar para filtragem de minificação.

#### Default Texture Mag Filter
Especifica qual filtragem usar para filtragem de magnificação.

#### Max Draw Calls
O número máximo de chamadas de renderização.

#### Max Render Commands {#max-render-commands}
O número máximo de comandos que um script de renderização pode registrar em um único frame (valor padrão `1024`, mínimo `1`). Cada chamada do script registrada para o frame conta como um comando. Isso inclui chamadas de desenho, limpeza de buffers, mudanças de estado, alterações da área de visualização (viewport) ou do alvo de renderização (render target) e trocas de material ou de textura. Se o número de comandos ultrapassar o limite, Lua gera o erro “Command buffer is full” e o frame inteiro deixa de ser renderizado, inclusive os comandos registrados antes de atingir o limite. Em builds Release, nenhuma mensagem de erro é exibida. Aumente o valor para scripts de renderização que executam muitos passes em um frame, como ao renderizar várias faces de um mapa cúbico ou executar vários passes de sombra. Um valor maior reserva mais memória com antecedência.

#### Max Characters:
O número de caracteres pré-alocados no buffer de renderização de texto, isto é, o número de caracteres que podem ser exibidos a cada frame.

#### Max Font Batches
O número máximo de batches de texto que podem ser exibidos a cada frame.

#### Max Debug Vertices
O número máximo de vértices de depuração. Usado para renderização de formas de física, entre outras coisas.

#### Texture Profiles
O arquivo de perfis de textura a usar para este projeto, `/builtins/graphics/default.texture_profiles` por padrão.

#### Enable Depth and Stencil Buffers {#depth-stencil-enable}
Por padrão, o framebuffer principal inclui buffers de profundidade e de estêncil. Defina `graphics.depth_stencil_enable` como `0` somente se você desenhar na tela sem teste de profundidade nem recorte por estêncil. Se você solicitar essas operações com os buffers desativados, o Defold emite um aviso por contexto gráfico e continua a renderizar as cores. Os alvos de renderização fora da tela usam seus próprios buffers.

#### Verify Graphics Calls
Verifica o valor de retorno após cada chamada gráfica e relata quaisquer erros no log.

#### WebGL Version Hint
`graphics.webgl_version_hint` seleciona a versão do contexto WebGL a solicitar no HTML5. Os valores válidos são `1` (WebGL 1) e `2` (WebGL 2, o padrão). Defina como `1` para direcionar ou testar WebGL 1 mesmo em um navegador compatível com WebGL 2. Desabilite [Exclude GLES 2.0](#exclude-gles-20) ao direcionar WebGL 1 para que os shaders necessários sejam incluídos.

#### OpenGL Version Hint
Hint de versão de contexto OpenGL. Se uma versão específica for selecionada, ela será usada como a versão mínima exigida (não se aplica ao OpenGL ES).

#### OpenGL Core Profile Hint
Define a hint de perfil OpenGL 'core' ao criar o contexto. O core profile remove todos os recursos obsoletos do OpenGL, como renderização em modo imediato. Não se aplica ao OpenGL ES.

#### Vulkan Version Major
`graphics.vulkan_version_major` é a hint da versão principal do contexto/API Vulkan. Aplica-se somente quando o backend gráfico Vulkan está selecionado. O padrão é `1`.

#### Vulkan Version Minor
`graphics.vulkan_version_minor` é a hint da versão secundária do contexto/API Vulkan. Aplica-se somente quando o backend gráfico Vulkan está selecionado. O padrão é `0`.

---

### Shader

#### Exclude GLES 2.0
`shader.exclude_gles_sm100` exclui shaders para OpenGLES 2.0 e WebGL 1.0. Habilitado por padrão (`1`).

Para direcionar essas APIs gráficas ou permitir fallback para elas, desmarque **Shader ▸ Exclude GLES 2.0** em *game.project* ou defina:

```ini
[shader]
exclude_gles_sm100 = 0
```

Projetos que não definem essa opção explicitamente usam o valor padrão. Defina-a explicitamente como `0` se o projeto precisar de suporte a OpenGLES 2.0 ou WebGL 1.0.

#### GLSL ES Default Precision Float
`shader.glsl_es_default_precision_float` define o qualificador global de precisão padrão para valores de ponto flutuante em shaders GLSL ES gerados por compilação cruzada. Os valores válidos são `mediump` e `highp`; o padrão é `mediump`.

#### GLSL ES Default Precision Int
`shader.glsl_es_default_precision_int` define o qualificador global de precisão padrão para valores inteiros em shaders GLSL ES gerados por compilação cruzada. Os valores válidos são `mediump` e `highp`; o padrão é `highp`.

---

### Input

#### Repeat Delay
Segundos a aguardar antes que uma entrada mantida pressionada comece a se repetir.

#### Repeat Interval
Segundos a aguardar entre cada repetição de uma entrada mantida pressionada.

#### Gamepads
Referência de arquivo do arquivo de configuração de gamepads, que mapeia sinais de gamepad para o SO, `/builtins/input/default.gamepads` por padrão.

#### Gamepad Database
`input.gamepad_database` seleciona um banco de dados de mapeamentos de gamepad no formato SDL (`.txt`). O padrão é `/builtins/input/gamecontrollerdb.txt`. Seus mapeamentos são combinados com o arquivo *Gamepads* ao compilar o projeto.

#### Gamepad Deadzone
`input.gamepad_deadzone` define a zona morta aplicada em tempo de execução aos mapeamentos do banco de dados de gamepads SDL. O padrão é `0.2`.

#### Game Binding
Referência de arquivo do arquivo de configuração de entrada, que mapeia entradas de hardware para ações, `/input/game.input_binding` por padrão.

#### Use Accelerometer
Marque para fazer a engine receber eventos de entrada do acelerômetro a cada frame. Desabilitar a entrada do acelerômetro pode trazer algum ganho de desempenho.

---

### Resource

#### Http Cache
Se marcado, um cache HTTP é habilitado para carregar recursos mais rapidamente pela rede na engine em execução no dispositivo.

#### Uri
Onde encontrar os dados de build do projeto, em formato URI.

#### Max Resources
O número máximo de recursos que podem ser carregados ao mesmo tempo.

#### Profile {#profile}
`resource.profile` habilita medições de tempo de carregamento de recursos e logs no nível INFO para cada carregamento concluído ou com falha. Desabilitado por padrão (`0`). Habilite (`1`) antes de iniciar o jogo para medir os carregamentos da inicialização. O profiler de recursos mostra as medições armazenadas do carregamento inicial dos recursos atualmente carregados; clique em **Capture** e depois em **Show load times** para inspecioná-las. Consulte [Tempos de carregamento de recursos](/manuals/profiling/#resource-loading-times) para conhecer as colunas de tempo e sua interpretação.

---

### Network

#### Http Timeout
O timeout HTTP em segundos. Defina como `0` para desabilitar timeout.

#### Http Thread Count
O número de worker threads para o serviço HTTP.

#### Http Cache Enabled
Marque para habilitar o cache HTTP para requisições de rede (usando `http.request()`). O cache HTTP armazenará a resposta associada a uma requisição e reutilizará a resposta armazenada em requisições posteriores. O cache HTTP oferece suporte aos cabeçalhos de resposta HTTP `ETag` e `Cache-Control: max-age`.

#### SSL Certificates
Arquivo contendo certificados raiz SSL a usar ao verificar a cadeia de certificados durante handshakes SSL.

---

### Collection

#### Max Instances
Número máximo de instâncias de objetos de jogo em uma coleção, `1024` por padrão. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Max Input Stack Entries
Número máximo de objetos de jogo na pilha de entrada.

---

### Sound

#### Gain
Ganho global (volume), `0`--`1`.

#### Use Linear Gain
Se habilitado, o ganho é linear. Se desabilitado, usa uma curva exponencial.

#### Max Sound Data
Número máximo de recursos de som, isto é, o número de arquivos de som únicos em tempo de execução.

#### Max Sound Buffers
(Atualmente não usado) Número máximo de buffers de som simultâneos.

#### Max Sound Sources
(Atualmente não usado) Número máximo de sons tocando simultaneamente.

#### Max Sound Instances
Número máximo de instâncias de som simultâneas, isto é, sons reais reproduzidos ao mesmo tempo.

#### Max Component Count
Número máximo de componentes de som por coleção.

#### Sample Frame Count
Número de amostras usadas para cada atualização de áudio. 0 significa automático (1024 para 48 kHz, 768 para 44,1 kHz).

#### Use Thread
Se marcado, o sistema de som usará threads para reprodução de som para reduzir o risco de engasgos quando a thread principal estiver sob carga elevada.

#### Stream Enabled
Ative o [streaming de áudio](/manuals/sound-streaming/) para carregar o áudio em blocos a partir do arquivo de recursos.

#### Stream Cache Size
O cache de áudio compartilhado tem capacidade padrão de `2097152` bytes. O primeiro bloco de cada som reproduzido por streaming permanece no cache. Reserve espaço extra para os blocos necessários durante a reprodução.

#### Stream Chunk Size
Número de bytes a ler por bloco após o pré-carregamento inicial.

#### Stream Preload Size
Número de bytes a pré-carregar de cada som do arquivo. Os sons que cabem no primeiro bloco são carregados por inteiro.

---

### Sprite

#### Max Count
Número máximo de sprites por coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Subpixels
Marque para permitir que sprites apareçam desalinhados em relação aos pixels.

---

### Tilemap

#### Max Count
Número máximo de tile maps por coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Max Tile Count
Número máximo de tiles visíveis simultâneos por coleção.

---

### Spine

#### Max Count
Número máximo de componentes de modelo spine. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### Mesh

#### Max Count
Número máximo de componentes de mesh por coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### Model

#### Max Count
Número máximo de componentes de modelo por coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Split Meshes
Divide meshes com mais de 65536 vértices em novas meshes.

#### Max Bone Matrix Texture Width
Largura máxima da textura de matriz de ossos. Apenas o tamanho necessário para animações é usado, arredondado para a potência de dois mais próxima.

#### Max Bone Matrix Texture Height
Altura máxima da textura de matriz de ossos. Apenas o tamanho necessário para animações é usado, arredondado para a potência de dois mais próxima.

#### Max Morph Target Texture Width
`model.max_morph_target_texture_width` define a largura máxima em pixels da textura gerada para cada mesh com os deltas de posição, normal e tangente dos morph targets. O padrão é `1024`.

#### Max Morph Target Texture Height
`model.max_morph_target_texture_height` define a altura máxima em pixels da textura gerada para cada mesh com os deltas de posição, normal e tangente dos morph targets. O padrão é `1024`.

---

### Light

#### Max Count {#light-max-count}
`light.max_count` define o número máximo de componentes de luz, `64` por padrão. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### GUI

#### Max Count
Número máximo de componentes GUI. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Max Particle Count
O número máximo de partículas simultâneas na GUI.

#### Max Particlefx Count
`gui.max_particlefx_count` define o número máximo de nós de efeitos de partículas por coleção. O padrão é `64`.

#### Max Animation Count
O número máximo de animações ativas na gui.

#### Safe Area Mode
`gui.safe_area_mode` seleciona quais margens da área segura afetam o ajuste da GUI:

- `none` (padrão): Ignora as margens.
- `long`: Aplica as margens esquerda e direita na orientação paisagem e as margens superior e inferior na orientação retrato.
- `short`: Aplica as margens superior e inferior na orientação paisagem e as margens esquerda e direita na orientação retrato.
- `both`: Aplica as quatro margens.

Um script de GUI pode sobrescrever o modo de sua cena com [`gui.set_safe_area_mode()`](/ref/gui/#gui.set_safe_area_mode). Consulte as [orientações sobre área segura](/manuals/porting-guidelines/#mobile-phones-and-notch-and-hole-punch-cameras) para informações sobre suporte nas plataformas e layouts personalizados.

---

### Label

#### Max Count
Número máximo de rótulos. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Subpixels
Marque para permitir que rótulos apareçam desalinhados em relação aos pixels.

---

### Particle FX

#### Max Count
`particle_fx.max_count` define o número máximo de componentes de efeitos de partículas, `64` por padrão. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

#### Max Emitter Count
`particle_fx.max_emitter_count` define o número máximo de emissores de efeitos de partículas simultâneos. O padrão é `64`.

#### Max Particle Count
O número máximo de partículas simultâneas. Isso limita o tamanho do buffer de vértices da GPU, com `1024` partículas por padrão.

#### Max Particle Buffer Count
`particle_fx.max_particle_buffer_count` define o número máximo de partículas por envio à GPU. Isso limita o buffer da CPU usado para gerar os vértices das partículas. O padrão é `1024`.

---

### Box2D

#### Velocity Iterations
Número de iterações de velocidade para o solver de física Box2D 2.2.

#### Position Iterations
Número de iterações de posição para o solver de física Box2D 2.2.

#### Sub Step Count
Número de subpassos para o solver de física Box2D 3.x.

#### Worker Count
Use `box2d.worker_count` para definir quantas threads de trabalho o Defold cria em segundo plano para cada mundo de física no Box2D 3.x.
Com o valor padrão (`0`), o Defold executa a simulação na thread que fez a chamada. Com um valor entre `1` e `31`, o Defold cria esse número de threads para dividir o trabalho com a thread principal. Em todos os casos, o Defold conclui cada passo de física antes de retomar a lógica do jogo. O Defold lê essa configuração apenas na inicialização, por isso o valor fica fixo durante a execução. Em plataformas sem suporte a múltiplas threads, a simulação é executada na thread que fez a chamada.

Consulte a seção sobre [threads de trabalho do Box2D](/manuals/physics/#box2d-worker-threads) para saber quais plataformas oferecem esse recurso e como avaliar o desempenho.

---

### Box3D

#### Sub Step Count {#box3d-sub-step-count}

`box3d.sub_step_count` define o número de subpassos do solver por atualização de física do Box3D. O padrão é `2` e o mínimo é `1`. Aumentar esse valor pode melhorar a estabilidade dos contatos e aumenta o tempo de CPU. As opções [<kbd>Usar Timestep Fixo</kbd> (Use Fixed Timestep)](#use-fixed-timestep) e [<kbd>Frequência de Atualização Fixa</kbd> (Fixed Update Frequency)](#fixed-update-frequency) controlam quando as atualizações de física ocorrem.

#### Worker Count {#box3d-worker-count}

`box3d.worker_count` define o número de threads de trabalho em segundo plano por mundo do Box3D, além da thread que fez a chamada. O padrão é `0` e o intervalo é de `0` a `31`. Em plataformas sem suporte a threads de trabalho, o solver é executado na thread que fez a chamada.

Para HTML5, use o [alvo WebAssembly com suporte a threads](/manuals/html5/#creating-html5-bundle) (`wasm_pthread-web`) e aloque de antemão threads de trabalho suficientes para os mundos de física que podem estar ativos ao mesmo tempo.

---

### Collection proxy

#### Max Count
Número máximo de proxies de coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### Collection factory

#### Max Count
Número máximo de fábricas de coleção. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### Factory

#### Max Count
Número máximo de fábricas de objetos de jogo. [(Veja informações sobre otimizações de contagem máxima de componentes)](#component-max-count-optimizations).

---

### iOS

#### Use High Refresh Rate
`ios.use_high_refresh_rate` permite que o jogo solicite taxas de atualização superiores a 60 Hz em telas compatíveis. Por padrão, a configuração fica desabilitada. A engine solicita a taxa definida em [Display → Update Frequency](#update-frequency) ou a taxa máxima da tela quando o valor é `0`. Consulte [Altas taxas de atualização no iOS](/manuals/ios/#high-refresh-rates).

#### Home Indicator Mode {#home-indicator-mode}
`ios.home_indicator_mode` controla os gestos do sistema nas bordas da tela e se o jogo solicita que o indicador de início seja ocultado automaticamente.

| Valor | Gestos do sistema | Solicita ocultação automática |
|-------|-----------------|--------------------------|
| `deferred` (padrão) | Protege todas as bordas da tela adiando os gestos do sistema. Voltar ao início exige dois gestos de deslizar. | Não |
| `system` | Usa os gestos normais do sistema, permitindo voltar ao início com um único gesto de deslizar. | Não |
| `auto_hide` | Usa os gestos normais do sistema, permitindo voltar ao início com um único gesto de deslizar. | Sim |

O iOS controla a visibilidade real do indicador. A ocultação automática é uma solicitação, e no iOS 26 e posteriores o sistema pode ocultar o indicador tanto no modo `system` quanto no `auto_hide`. Consulte [Comportamento do indicador de início](/manuals/ios/#home-indicator-behavior) para ver um exemplo de configuração.

#### App Icon 57x57--180x180
Arquivo de imagem (.png) a usar como ícone da aplicação nas dimensões de largura e altura fornecidas `W` &times; `H`.

#### Launch Screen
Arquivo Storyboard (.storyboard). Saiba mais sobre como criar um no [manual de iOS](/manuals/ios/#creating-a-storyboard).

#### Icons Asset
O arquivo de asset de ícones (.car) contendo ícones do app.

#### Prerendered Icons
(iOS 6 e anteriores) Marque se seus ícones são pré-renderizados. Se isso estiver desmarcado, os ícones receberão automaticamente um destaque brilhante.

#### Bundle Identifier
O bundle identifier permite que o iOS reconheça quaisquer atualizações do seu app. Seu bundle ID deve ser registrado na Apple e ser único para seu app. Você não pode usar o mesmo identificador para apps iOS e macOS. Deve consistir em dois ou mais segmentos separados por ponto. Cada segmento deve começar com uma letra. Cada segmento deve consistir apenas em letras alfanuméricas, underscore ou hífen (-) (veja [`CFBundleIdentifier`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Bundle Name
O nome curto do bundle (15 caracteres) (veja [`CFBundleName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)).

#### Bundle Version
A versão do bundle, seja um número ou x.y.z. (veja [`CFBundleVersion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Info.plist
Ao gerar o bundle do aplicativo, o [arquivo `Info.plist` personalizado](/manuals/ios/#custom-infoplist-and-local-target-discovery) substitui `/builtins/manifests/ios/Info.plist`. Atualize os arquivos personalizados manualmente. Remova os comentários XML ou converta-os em comentários Mustache.

#### Privacy Manifest
O Apple Privacy Manifest da aplicação. O campo usará `/builtins/manifests/ios/PrivacyInfo.xcprivacy` como padrão.

#### Custom Entitlements
Se especificado, os entitlements no provisioning profile fornecido (`.entitlements`, `.xcent`, `.plist`) serão mesclados com os entitlements do provisioning profile fornecido ao empacotar a aplicação.

#### Default Language
O idioma usado se a aplicação não tiver o idioma preferido do usuário na lista `Localizations` (veja [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Use o padrão ISO 639-1 de duas letras se o idioma preferido estiver disponível ali, ou o ISO 639-2 de três letras.

#### Localizations
Este campo contém strings separadas por vírgula que identificam o nome do idioma ou designador ISO de idioma das localizações suportadas (veja [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Android

#### App Icon 36x36--192x192
Arquivo de imagem (.png) a usar como ícone da aplicação nas dimensões de largura e altura fornecidas `W` &times; `H`.

#### Push Icon Small--LargeXxxhdpi
Arquivos de imagem (.png) a serem usados como ícone personalizado de notificação push no Android. Os ícones serão usados automaticamente para notificações push locais e remotas. Se não definido, o ícone da aplicação será usado por padrão.

#### Push Field Title
Especifica qual campo JSON do payload deve ser usado como título da notificação. Deixar esta configuração vazia faz com que os pushes usem o nome da aplicação como título por padrão.

#### Push Field Text
Especifica qual campo JSON do payload deve ser usado como texto da notificação. Se deixado vazio, o texto no campo `alert` é usado, assim como no iOS.

#### Version Code
Um valor inteiro que indica a versão do app. Aumente o valor a cada atualização subsequente.

#### Minimum SDK Version
O API Level mínimo necessário para a aplicação executar (`android:minSdkVersion`).

#### Target SDK Version
O API Level que a aplicação tem como alvo (`android:targetSdkVersion`).

#### Package
Identificador do pacote. Deve consistir em dois ou mais segmentos separados por ponto. Cada segmento deve começar com uma letra. Cada segmento deve consistir apenas em letras alfanuméricas ou no caractere underscore.

#### GCM Sender Id
Google Cloud Messaging Sender Id. Defina isto como a string atribuída pelo Google para habilitar notificações push.

#### FCM Application Id
Firebase Cloud Messaging Application Id.

#### Manifest
Se definido, usa o arquivo XML de manifesto Android especificado ao empacotar. Um manifesto personalizado substitui o manifesto-base integrado do Defold. Fragmentos de manifesto de extensões nativas ainda são mesclados a ele, mas alterações posteriores no manifesto-base integrado não são herdadas automaticamente; portanto, compare os manifestos personalizados com o manifesto integrado atual ao atualizar. Para jogos, defina `android:appCategory="game"` no elemento `<application>`. Para aplicações que não são jogos, defina `android:appCategory` apenas se uma das [categorias de aplicação](https://developer.android.com/guide/topics/manifest/application-element#appCategory) definidas pelo Android descrever corretamente a aplicação.

#### Iap Provider
Especifica qual loja usar. As opções válidas são `Amazon` e `GooglePlay`. Consulte [extension-iap](/extension-iap/) para mais informações.

#### Input Method
Especifica qual método usar para obter entrada de teclado em dispositivos Android. As opções válidas são `KeyEvent` (método antigo) e `HiddenInputField` (novo).

#### Immersive Mode
Se definido, oculta as barras de navegação e status e permite que seu app capture todos os eventos de toque na tela.

#### Display Cutout
Estende até o recorte da tela.

#### Debuggable
Se a aplicação pode ou não ser depurada usando ferramentas como [GAPID](https://github.com/google/gapid) ou [Android Studio](https://developer.android.com/studio/profile/android-profiler). Isso definirá a flag `android:debuggable` no manifesto Android ([documentação oficial](https://developer.android.com/guide/topics/manifest/application-element#debug)).

#### R8 Keep Rules
`android.r8_keep_rules` seleciona um arquivo `.keep` para ativar a remoção de código não utilizado, a otimização e a ofuscação de código Java pelo R8 em builds Android. Deixe a configuração vazia para usar o D8 sem remover código não utilizado.

Com um servidor de build Extender compatível, isso também remove recursos Android não utilizados. Recursos carregados dinamicamente podem precisar de [regras XML de preservação](/manuals/android/#keeping-android-resources) separadas.

Selecione `/builtins/manifests/android/dmengine.keep` para usar diretamente as regras padrão do Defold. As extensões fornecem suas próprias [regras de preservação](/manuals/extensions/#r8-keep-rules-for-android), que são combinadas com esse arquivo.

Copie o arquivo integrado para seu projeto somente se precisar adicionar regras específicas do projeto. Preserve as regras integradas na cópia: selecionar um arquivo personalizado substitui o conjunto completo de regras do projeto.

Consulte o [manual de Android](/manuals/android/#shrinking-java-code-with-r8) para ativar o R8 e preservar seu mapeamento de ofuscação junto com um pacote de lançamento.

#### Extract Native Libraries
Especifica se o instalador do pacote extrai bibliotecas nativas do APK para o sistema de arquivos. Se definido como `false`, suas bibliotecas nativas são armazenadas sem compressão no APK. Embora seu APK possa ficar maior, sua aplicação carrega mais rápido porque as bibliotecas são carregadas diretamente do APK em tempo de execução. Isso definirá a flag `android:extractNativeLibs` no Android Manifest ([documentação oficial](https://developer.android.com/guide/topics/manifest/application-element#extractNativeLibs)).

---

### macOS

#### App Icon
Arquivo de ícone do bundle (.icns) a usar como ícone da aplicação no macOS.

#### Info.plist
Se definido, usa o arquivo info.plist especificado ao empacotar.

#### Privacy Manifest
O Apple Privacy Manifest da aplicação. O campo usará `/builtins/manifests/osx/PrivacyInfo.xcprivacy` como padrão.

#### Custom entitlements {#osx-entitlements}
Em `osx.entitlements`, selecione uma lista de propriedades XML (`.entitlements`, `.xcent` ou `.plist`) para adicionar ou substituir permissões de assinatura da variante de build escolhida. Deixe o campo vazio para manter os valores padrão.

#### Bundle Identifier
O bundle identifier permite que o macOS reconheça atualizações do seu app. Seu bundle ID deve ser registrado na Apple e ser único para seu app. Você não pode usar o mesmo identificador para apps iOS e macOS. Deve consistir em dois ou mais segmentos separados por ponto. Cada segmento deve começar com uma letra. Cada segmento deve consistir apenas em letras alfanuméricas, underscore ou hífen (-).

#### Bundle Name {#osx-bundle-name}
`osx.bundle_name` especifica o nome curto do bundle (`CFBundleName`), limitado a 15 caracteres.

#### Bundle Version {#osx-bundle-version}
`osx.bundle_version` especifica o número do build (`CFBundleVersion`), seja um número ou `x.y.z`. O padrão é `1`.

#### Default Language
O idioma usado se a aplicação não tiver o idioma preferido do usuário na lista `Localizations` (veja [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Use o padrão ISO 639-1 de duas letras se o idioma preferido estiver disponível ali, ou o ISO 639-2 de três letras.

#### Localizations
Este campo contém strings separadas por vírgula que identificam o nome do idioma ou designador ISO de idioma das localizações suportadas (veja [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Windows

#### App Icon
Arquivo de imagem (.ico) a usar como ícone da aplicação no Windows. Leia mais sobre como criar um arquivo .ico no [manual de Windows](/manuals/windows).

---

### HTML5

Consulte o [manual da plataforma HTML5](/manuals/html5/) para mais informações sobre muitas dessas opções.

#### Heap Size
Tamanho do heap em megabytes para o Emscripten usar.

#### .html Shell
Usa o arquivo HTML de template especificado ao empacotar. Por padrão, `/builtins/manifests/web/engine_template.html`.

#### Custom .css
Usa o arquivo CSS de tema especificado ao empacotar. Por padrão, `/builtins/manifests/web/light_theme.css`.

#### Splash Image
Se definido, usa a imagem splash especificada na inicialização ao empacotar, em vez do logo Defold.

#### Archive Location Prefix
Ao empacotar para HTML5, os dados do jogo são divididos em um ou mais arquivos de dados de archive. Quando a engine inicia o jogo, esses arquivos de archive são lidos para a memória. Use esta configuração para especificar a localização dos dados.

#### Archive Location Suffix
Sufixo a ser anexado aos arquivos de archive. Útil, por exemplo, para forçar conteúdo sem cache de uma CDN (`?version2`, por exemplo).

#### Engine Arguments
Lista de argumentos que serão passados à engine.

#### Wasm Streaming
Habilita streaming do arquivo wasm (mais rápido e usa menos memória, mas exige o tipo MIME `application/wasm`).

#### Show Fullscreen Button
Habilita Fullscreen Button no arquivo `index.html`.

#### Show Made With Defold
Habilita o link Made With Defold no arquivo `index.html`.

#### Show Console Banner
Quando habilitada, esta opção imprimirá informações sobre a engine e a versão da engine no console do navegador (usando `console.log()`) quando a engine iniciar.

#### Scale Mode
Especifica qual método usar para escalar o canvas do jogo.

#### Min Pixel Ratio {#min-pixel-ratio}
`html5.min_pixel_ratio` define o número mínimo de pixels de renderização do canvas por pixel CSS quando [High Dpi](#high-dpi) está habilitado. O padrão é `0`, que desabilita o limite inferior. Valores fracionários positivos são aceitos, incluindo valores abaixo de `1`.

#### Max Pixel Ratio {#max-pixel-ratio}
`html5.max_pixel_ratio` define o número máximo de pixels de renderização do canvas por pixel CSS quando [High Dpi](#high-dpi) está habilitado. O padrão é `0`, que desabilita o limite superior. Valores fracionários positivos são aceitos, incluindo valores abaixo de `1`.

Ambos os limites devem ser números finitos e não negativos. Quando ambos estão habilitados, o mínimo não deve exceder o máximo. Com *High Dpi* desabilitado, a proporção é `1` e nenhum limite é aplicado. Esses limites afetam a resolução de renderização preservando o tamanho de exibição CSS do canvas. Consulte [Limites da proporção de pixels](/manuals/html5/#pixel-ratio-limits) para ver um exemplo de configuração.

#### Retry Count
O número de novas tentativas após um download com falha durante a inicialização, incluindo erros de rede, status HTTP de falha e divergências de tamanho no arquivo JavaScript ou WebAssembly da engine. A requisição inicial é separada. A verificação dos arquivos do arquivo de jogo tem seu próprio limite de novas tentativas; consulte [verificação de downloads](/manuals/html5/#download-verification) e `Retry Time`.

#### Retry Time
O número de segundos a aguardar entre tentativas de baixar um arquivo quando o download falha (veja `Retry Count`).

#### Verify Downloaded File Size
`html5.verify_downloaded_file_size` verifica se os arquivos baixados da engine e do arquivo de jogo têm os tamanhos esperados. Vem ativado por padrão (`true`). Defina como `false` somente se um servidor, proxy ou CDN reescrever intencionalmente os arquivos e alterar seus tamanhos. Uma falha na verificação provoca novas tentativas de download antes de a inicialização falhar. Os limites de novas tentativas diferem entre os downloads da engine e a verificação dos arquivos do arquivo de jogo; consulte [verificação de downloads](/manuals/html5/#download-verification).

#### Transparent Graphics Context
Marque se você quer que o contexto gráfico tenha um fundo transparente.

---

### IAP

#### Auto Finish Transactions
Marque para finalizar automaticamente transações IAP. Se desmarcado, você precisa chamar explicitamente `iap.finish()` após uma transação bem-sucedida.

---

### Live update

#### Enabled {#liveupdate-enabled}
`liveupdate.enabled` habilita o sistema de Live Update em tempo de execução. É habilitado por padrão. Use [manifestos de arquivo](/manuals/archive-manifest/) para empacotar o conteúdo e [scripts de Live Update](/manuals/live-update-scripting/) para baixá-lo e montá-lo.

#### Settings
Obsoleto. `liveupdate.settings` seleciona um recurso de configurações legado para o conteúdo selecionado pela propriedade **Exclude** dos proxies de coleção. Use [Archive → Manifest](#archive-manifest) para configurar os pacotes. É um erro selecionar explicitamente `liveupdate.settings` e `archive.manifest` ao mesmo tempo.

---

### Native extension

#### _App Manifest_
Se definido, usa o app manifest para personalizar a build da engine. Isso permite remover partes não usadas da engine para diminuir o tamanho final do binário. Aprenda como excluir recursos não usados [no manual de manifesto da aplicação](/manuals/app-manifest).

---

### Debugger {#debugger}

Estas configurações controlam as [conexões do depurador](/manuals/debugging-game-logic/#native-dap-connections) em builds nativos de depuração e headless. Builds de release e Web não permitem conectar o depurador. Adicione essas configurações editando *game.project* como texto ou use [substituições de configuração na inicialização da engine](#setting-config-values-on-engine-startup). Elas não são exibidas no formulário de configurações do projeto. O editor configura a conexão automaticamente quando você usa <kbd>Debug ▸ Start/Attach</kbd>.

Por exemplo, para iniciar uma escuta local e aguardar um cliente configurar os pontos de interrupção antes de executar os scripts de inicialização:

```ini
[debugger]
enabled = 1
address = 127.0.0.1
port = 8172
wait = 1
```

#### Enabled {#debugger-enabled}
`debugger.enabled` inicia a escuta durante a inicialização da engine quando definido como `1`. Desabilitado por padrão (`0`). Um jogo em execução também pode iniciar a escuta com [`debugger.start()`](/manuals/debugging-game-logic/#enabling-the-listener-while-running).

#### Address {#debugger-address}
`debugger.address` é o endereço IPv4 em que a escuta aceita conexões. O padrão, `127.0.0.1`, aceita apenas conexões locais. Use um endereço de interface do dispositivo ou `0.0.0.0` para [conexões remotas](/manuals/debugging-game-logic/#remote-targets).

#### Port {#debugger-port}
`debugger.port` é a porta TCP de escuta, de `0` a `65535`. O padrão é `8172`. Defina como `0` para selecionar uma porta disponível, que a engine informa no log.

#### Wait {#debugger-wait}
`debugger.wait` faz a engine aguardar o cliente concluir a configuração da sessão de depuração, incluindo pontos de interrupção, antes de executar os scripts de inicialização. Desabilitado por padrão (`0`). Defina como `1` junto com `debugger.enabled=1` para depurar o código de inicialização. Iniciar a escuta posteriormente com `debugger.start()` não aguarda nem pausa o jogo. Consulte o [guia de inicialização e conexão](/manuals/debugging-game-logic/#native-dap-connections).

---

### Profiler

A configuração **Profiler** do Manifesto do aplicativo controla se o código do profiler é vinculado a builds debug e release. As configurações abaixo controlam o comportamento em tempo de execução do código do profiler presente no build selecionado. Consulte o [manual de Profiling](/manuals/profiling/) para obter detalhes.

#### Enabled
Habilita o perfilador dentro do jogo.

#### Track Cpu
A amostragem de uso da CPU vem ativada por padrão em builds debug. Ative esta configuração quando a amostragem de CPU também for necessária em uma build release que inclua suporte ao profiler por meio do Manifesto do aplicativo.

#### Track Detailed Memory
`profiler.track_detailed_memory` ativa a amostragem detalhada de memória no profiler. Desativado por padrão. Isso pode consumir muitos recursos no HTML5.

#### Sleep Between Server Updates
Número de milissegundos a dormir entre atualizações do servidor.

#### Performance Timeline Enabled
Habilita a timeline de desempenho no navegador (somente HTML5).

#### Max Sample Count
`profiler.max_sample_count` é o número máximo de amostras do profiler registradas por thread e por frame. O padrão é `4096` e o mínimo é `128`. Aumente-o somente quando um perfil legítimo exceder o limite; primeiro verifique se o código de profiling das extensões nativas tem chamadas de início/fim de escopo sem correspondência.

---

## Definindo valores de configuração na inicialização da engine {#setting-config-values-on-engine-startup}

Quando a engine inicia, é possível fornecer valores de configuração pela linha de comando que sobrescrevem as configurações de *game.project*:

```bash
# Specify a bootstrap collection
$ dmengine --config=bootstrap.main_collection=/my.collectionc

# Set two custom config values
$ dmengine --config=test.my_value=4711 --config=test2.my_value2=foobar
```

Valores personalizados podem, assim como qualquer outro valor de configuração, ser lidos com a função correspondente descrita em [Acesso em tempo de execução](#runtime-access):

```lua
local my_value = sys.get_config_number("test.my_value")
local my_value2 = sys.get_config_string("test.my_value2")
local my_flag = sys.get_config_boolean("test.my_flag", false)
```


:[Component max count optimizations](../shared/component-max-count-optimizations.md)


## Configurações personalizadas de projeto {#custom-project-settings}

É possível definir configurações personalizadas para o projeto principal ou para uma [extensão nativa](/manuals/extensions/). Configurações personalizadas para o projeto principal devem ser definidas em um arquivo `game.properties` na raiz do projeto. Arquivos chamados `ext.properties` são encontrados em qualquer lugar do projeto e nas dependências de bibliotecas obtidas; eles não precisam estar ao lado de um `ext.manifest`. Todos os metadados de extensão encontrados são mesclados e, depois, o arquivo `game.properties` da raiz é aplicado e pode sobrescrevê-los.

O arquivo de configurações usa o mesmo formato INI de *game.project*, e atributos de propriedade são definidos usando notação com ponto e um sufixo:

```
[my_category]
my_property.private = 1
...
```

O meta arquivo padrão que é sempre aplicado está disponível [aqui](https://github.com/defold/defold/blob/dev/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/meta.properties)

Os seguintes atributos estão disponíveis atualmente:

```
[my_extension]
// `type` - used for the value string parsing
my_property.type = string // one of the following values: bool, string, number, integer, string_array, resource

// `help` - displayed as a help tooltip in the editor
my_property.help = string

// `default` - value used as default if user didn't set value manually
my_property.default = string

// `private` - private value used during the bundle process but will be removed from the bundle itself
my_property.private = 1 // boolean value 1 or 0

// `label` - editor input label
my_property.label = My Awesome Property

// `minimum` and/or `maximum` - valid range for numeric properties, validated in the editor UI
my_property.minimum = 0
my_property.maximum = 255

// `options` - drop-down choices for the editor UI, comma-separated value[:label] pairs
my_property.options = android: Android, ios: iOS

// `resource` type only:
my_property.filter = jpg,png // allowed file extensions for resource selector dialog
my_property.preserve-extension = 1 // use original resource extension instead of a built one

// deprecation
my_property.deprecated = 1 // mark property as deprecated
my_property.severity-default = warning // if deprecated property is specified, but set to a default value
my_property.severity-override = error  // if deprecated property is specified and set to a non-default value

```
Além disso, você pode definir os seguintes atributos em uma categoria de configuração:
```
[my_extension]
// `group` - game.project category group, e.g. Main, Platforms, Components, Runtime, Distribution
group = Runtime
// `title` - displayed category title
title = My Awesome Extension
// `help` - displayed category help
help = Settings for My Awesome Extension
```


Tanto o Bob quanto o Editor analisam esses arquivos de metadados. O Editor os usa para criar os campos, as opções, a validação e as tooltips de ajuda correspondentes no visualizador de *game.project*.
