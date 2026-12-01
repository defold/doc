---
title: Manifestos de arquivo
brief: Organize o conteúdo do jogo em pacotes com regras ordenadas, predefinições de compressão e geração de pacotes separados.
---

# Manifestos de arquivo {#archive-manifests}

Um manifesto de arquivo (`.archivemanifest`) descreve como os recursos do jogo são distribuídos entre os arquivos de dados. Ele contém **pacotes**, que agrupam recursos para distribuição, e **regras**, que determinam quais arquivos e dependências pertencem a cada pacote.

Use um manifesto de arquivo para distribuir com o aplicativo o conteúdo necessário na inicialização. Assim, os jogadores podem baixar episódios extras ou eventos sazonais quando precisarem deles. Isso pode reduzir o tamanho do download inicial e permite que o jogo escolha qual conteúdo opcional baixar depois.

## Pacotes {#packages}

Um pacote é um grupo nomeado de recursos usados em tempo de execução. Suas configurações de compressão determinam como esses recursos são armazenados. O Defold determina automaticamente o conteúdo do pacote especial **Base** e o inclui no pacote da aplicação. Você pode definir regras para escolher o conteúdo dos demais pacotes e gerá-los separadamente:

| Pacote | Finalidade |
| --- | --- |
| **Base** | O Defold inclui esse pacote na aplicação para que seu conteúdo esteja disponível assim que o jogo iniciar. Mantenha aqui o conteúdo necessário para a inicialização, como a coleção principal, a tela de carregamento, os menus e o código que baixa outros pacotes. |
| **Outros pacotes** | Armazenam conteúdo separado da aplicação. Use-os para grupos de episódios, assets compartilhados entre episódios baixados ou eventos sazonais. Pacotes ZIP podem ser baixados e montados em tempo de execução. |

Quando você habilita a geração de pacotes separados durante o empacotamento, os recursos selecionados para esses pacotes são removidos de Base. O restante do conteúdo acessível a partir das raízes da build do projeto permanece em Base. Recursos necessários na inicialização sempre permanecem em **Base**, mesmo quando uma regra também os inclui em outro pacote.

Use [proxies de coleção](/manuals/collection-proxy/) para adiar o carregamento das coleções até que seus pacotes estejam disponíveis. Um recurso referenciado diretamente pelo conteúdo de inicialização pode precisar permanecer em Base. Quando você seleciona um manifesto de arquivo, o Defold usa suas regras para determinar a quais pacotes cada recurso pertence. As opções **Exclude** dos proxies de coleção não definem essa distribuição.

Depois que o jogo baixa e monta um pacote, o Defold pode acessar seus recursos. Em seguida, o jogo deve carregar a coleção que usa esses recursos por meio de um proxy.

## Regras e seleção de arquivos {#rules-and-file-selection}

Cada pacote externo contém uma lista ordenada de regras. Cada regra tem uma operação (**Operation**), que pode ser **Add** ou **Remove**, e um alvo (**Target**), que pode ser **Path** ou **Package**.

- **Path** seleciona arquivos do projeto por meio de uma expressão regular Java que corresponde ao caminho de origem completo, incluindo a `/` inicial. Para selecionar o conteúdo de uma pasta, use uma expressão que corresponda aos caminhos dentro dela.
- **Package** seleciona o conteúdo final de outro pacote pelo nome. Isso permite reutilizar uma seleção ou remover o conteúdo compartilhado de outro pacote.

Por exemplo:

| Expressão de caminho | Seleção |
| --- | --- |
| `/episodes/00/episode[.]collection` | Um arquivo-fonte de coleção. |
| `/episodes/00/.*` | Todos os arquivos em `/episodes/00/`, incluindo subpastas. |
| `/episodes/0[0-9]/.*` | Todos os arquivos nas pastas dos episódios de 00 a 09. |
| `/events/halloween/.*` | Todos os arquivos na pasta do evento de Halloween. |

Essas expressões usam a sintaxe de expressões regulares. `.*` corresponde a qualquer sequência de caracteres e `[.]` corresponde a um ponto literal. Cada caminho seleciona arquivos-fonte. Os recursos que o Defold adiciona ao pacote dependem de como ele compila esses arquivos.

### Arquivos-fonte e suas saídas {#source-files-and-their-outputs}

O pipeline de build processa arquivos-fonte do Defold como `.collection`, `.go`, `.script` e `.atlas`. Durante a build, o Bob analisa os arquivos-fonte selecionados, segue suas referências a recursos e os compila. A seleção de um pacote reúne **todas as saídas usadas em tempo de execução** de cada arquivo-fonte, incluindo as geradas, além das saídas compiladas de suas dependências de execução.

Por exemplo, se você selecionar uma coleção, o Defold adicionará a coleção compilada, os objetos de jogo referenciados, os componentes, os scripts e os demais recursos necessários. Se você selecionar um atlas, o Defold adicionará os dados compilados do atlas e as texturas geradas. Um único arquivo-fonte pode, portanto, adicionar vários arquivos de saída ao pacote.

As dependências podem ficar fora da pasta selecionada pela regra. Por exemplo, se você selecionar `/episodes/00/episode[.]collection`, o Defold também poderá incluir recursos de `/common/` que a coleção referencia. Não é necessário listar cada dependência em outra regra.

### Arquivos sem compilador {#files-without-a-compiler}

Arquivos sem um compilador de recursos registrado, como arquivos `.txt` ou `.json` comuns, são adicionados **sem alterações**. Seu conteúdo e seus caminhos de recurso são preservados. O Bob não analisa seu conteúdo para descobrir dependências de recursos.

Por exemplo, depois que o jogo montar um pacote com `/episodes/00/description.txt`, poderá ler o arquivo nesse caminho com `sys.load_resource()`. Basta selecionar o arquivo com uma regra. Você não precisa listá-lo também em `project.custom_resources`. O Defold aplica normalmente as configurações de compressão do pacote a esse arquivo.

## Composição de pacotes com Add e Remove {#compose-packages-with-add-and-remove}

O Defold processa as regras de cada pacote de cima para baixo:

1. **Add** inclui as saídas selecionadas e suas dependências ou o conteúdo do pacote referenciado.
2. **Remove** subtrai a seleção do conteúdo atual do pacote.
3. Uma regra **Add** posterior pode incluir novamente os recursos que uma regra anterior removeu.

Uma regra **Remove** afeta apenas o pacote atual. Ela não remove recursos do pacote referenciado nem exclui arquivos do projeto. Quando você referencia outro pacote, o Defold usa o conteúdo final dele, independentemente de sua posição no painel *Estrutura* (Outline).

### Episódios e eventos sazonais {#episodes-and-seasonal-events}

Imagine que o jogo tenha muitos episódios e dois eventos sazonais. Deixe o menu inicial e o código de download em Base, coloque em `/common/` o conteúdo compartilhado pelos episódios e eventos para download e crie uma pasta para cada episódio ou evento.

Você pode montar os pacotes da seguinte forma:

| Pacote | Regras em ordem de aplicação |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, depois **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, depois **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, depois **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, depois **Remove Package** `common` |

Para cada pacote de episódio ou evento, o Defold primeiro adiciona os recursos selecionados e suas dependências, incluindo os recursos compartilhados. Em seguida, remove desse pacote o conteúdo de `common`. O conteúdo compartilhado continua disponível no pacote separado `common`, que pode ser baixado à parte.

Para jogar o episódio 07, por exemplo, baixe e monte `common` e `episodes_00_09`. Durante o Halloween, baixe e monte também `halloween` quando o jogo precisar do conteúdo desse evento. Os jogadores não precisam baixar os outros pacotes de episódios.

Um recurso pode pertencer a vários pacotes. O Defold não atribui automaticamente um único pacote a um recurso compartilhado. Use regras Remove para evitar conteúdo duplicado entre pacotes.

Você também pode combinar pacotes para distribuí-los em um único download. Por exemplo, adicione três regras Add Package a um pacote `holiday_bundle` e selecione `common`, `episodes_00_09` e `halloween`. O Defold combina o conteúdo deles em `holiday_bundle` e inclui cada recurso uma única vez. Assim, você pode oferecer um download combinado além dos pacotes menores.

O jogo escolhe quais pacotes baixar e montar. Se você remover o conteúdo compartilhado de um pacote de episódio, o jogo também precisará montar o pacote compartilhado antes de carregar esse episódio. O Defold não baixa nem monta pacotes automaticamente a partir de metadados externos de dependências.
Aguarde a confirmação de sucesso nos callbacks de montagem antes de carregar o conteúdo.
Quando a aplicação reiniciar, adicione novamente as montagens necessárias.

Consulte [Scripts de Live Update](/manuals/live-update-scripting/) para ver o fluxo em tempo de execução.

### Validação e prévia das regras {#rule-validation-and-preview}

Nas regras Path, use **No matches** para definir o que acontece quando uma expressão válida não encontra arquivos. As opções são **Warn** (padrão), **Error** e **Ignore**. O Defold informa como erros as referências a pacotes inexistentes, as referências circulares e as expressões inválidas.

Use a visualização **Packages** do manifesto para examinar Base e os outros pacotes. Selecione um recurso para ver sua origem e as regras que contribuíram para sua inclusão. Use **Search resources in all packages** para encontrar os pacotes que contêm esse recurso. O editor gera a prévia a partir do grafo de dependências. Para verificar o conteúdo exato compilado para sua plataforma-alvo, consulte um relatório de empacotamento.

## Compressão de contêineres e arquivos {#container-and-file-compression}

Em **Compression Types**, o manifesto de arquivo tem dois grupos independentes de predefinições nomeadas. Cada pacote externo usa uma predefinição de **Container Compression** e outra de **File Compression**. Vários pacotes podem usar as mesmas predefinições.

### Compressão do contêiner {#container-compression}

O contêiner determina o formato de saída do pacote externo:

- **ZIP** cria um único arquivo `<package-name>.zip`. Use-o para pacotes que você pretende hospedar, baixar e montar com uma URI `zip:`. A compressão ZIP se aplica às entradas armazenadas nesse contêiner.
- **Folder** cria um diretório `<package-name>/`. Use-o quando suas ferramentas de distribuição precisarem processar arquivos individuais do pacote ou montar outro formato de entrega. Folder não aplica compressão ao contêiner.
- Um **provedor Java personalizado** pode usar outro formato de contêiner e suas próprias configurações.

Você pode definir o nível de compressão ZIP de `-1` a `9`. O padrão é `1`. Use `-1` para adotar o padrão do Java e `0` para desativar a compressão ZIP. Níveis mais altos permitem dedicar mais tempo à compressão durante o empacotamento. Compare o tamanho final e o tempo de build para seu conteúdo.

### Compressão dos arquivos {#file-compression}

O Defold comprime os dados de cada recurso independentemente do contêiner:

- **LZ4** armazena os dados dos recursos comprimidos. A engine os descomprime ao carregá-los. Use essa opção para reduzir o tamanho dos dados dos recursos nos arquivos. Os níveis vão de `1` a `12`, com padrão `9`.
- **None** mantém os dados dos recursos sem compressão LZ4. Use essa opção quando seu pipeline de empacotamento exigir dados sem compressão ou quando suas medições mostrarem que comprimir os arquivos não traz benefícios para o conteúdo.

Alguns recursos permanecem sem compressão quando o compilador assim exige ou quando o LZ4 não reduz suficientemente o tamanho deles.

Você pode combinar as duas camadas. Por exemplo, um contêiner ZIP no nível `0` pode conter recursos comprimidos com LZ4. Também é possível usar compressão ZIP com File Compression definido como `None`. Para desativar as duas camadas de compressão, escolha Folder e None.

Por padrão, o Defold usa ZIP com LZ4. Quando os dados dos recursos já estão comprimidos, a compressão ZIP adicional pode reduzir pouco o tamanho final. Use um relatório de empacotamento para comparar os tamanhos finais dos pacotes. Meça também o custo de empacotamento e de carregamento na plataforma-alvo.

Base usa o formato de arquivo de dados normal da aplicação. Por isso, seleciona apenas uma predefinição de **File Compression**. Quando um manifesto de arquivo está selecionado, suas predefinições de compressão de arquivos substituem `project.compress_archive`.

## Compilação e empacotamento com o Bob {#build-and-bundle-with-bob}

Depois de definir pacotes nomeados no manifesto, escolha as opções de saída do Bob para determinar se ele deve gerá-los separadamente da aplicação:

| Seleção | Resultado do empacotamento |
| --- | --- |
| Nenhuma opção de pacote | Uma aplicação independente. Base inclui o conteúdo dos pacotes nomeados e nenhum pacote externo é gerado. |
| `--all-packages` | A aplicação com o Base do manifesto e cada pacote nomeado gerado separadamente. Essa opção não aceita valor. |
| `--package base` | Apenas a aplicação com o Base do manifesto. O conteúdo dos pacotes externos deve ser fornecido separadamente em tempo de execução. |
| `--package common --package episodes_00_09` | Apenas os dois pacotes selecionados. Nenhum pacote da aplicação é criado. |

Use `--all-packages` para gerar a aplicação e todo o conteúdo para download de uma só vez:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Substitua `arm64-macos` pela sua [plataforma-alvo](/manuals/bob/). Na caixa de diálogo de empacotamento da plataforma no editor, **Publicar conteúdo da Atualização Ao Vivo** (Publish Live Update content) habilita a separação entre Base e os pacotes externos.

Repita `--package <name>` para gerar apenas os pacotes selecionados:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

O Bob não seleciona automaticamente as saídas das dependências dos pacotes. Inclua cada pacote que deseja exportar, como `common` quando um pacote de episódios depender dele. Acrescente `--package base` se também quiser o pacote da aplicação. Se selecionar um pacote combinado como `holiday_bundle`, o Bob gravará todo o conteúdo combinado, sem gerar os pacotes menores referenciados pelas regras.

### Locais de saída {#output-locations}

**Output Directory**, no manifesto, controla onde os pacotes externos são gravados. O diretório padrão é `build/packages`, relativo à raiz do projeto. Os pacotes ZIP geram arquivos como `build/packages/episodes_00_09.zip`. Os pacotes Folder geram diretórios como `build/packages/episodes_00_09/`.

`--bundle-output` controla separadamente o destino do pacote da aplicação. Os pacotes externos não são colocados automaticamente nessa pasta. Mantenha o diretório de saída dos pacotes fora do diretório da aplicação que o empacotamento recria.

### Como compilar separadamente e verificar as saídas {#building-separately-and-inspecting-output}

As opções de seleção de pacotes funcionam tanto com `build` quanto com `bundle`. O comando `build` compila os recursos e salva seu grafo em `game.graph.json`. O comando `bundle` lê o grafo e os recursos compilados e aplica o manifesto atual para criar os arquivos de dados. Executar apenas a build não cria esses arquivos.

Ao executar os comandos separadamente, use a mesma plataforma, as mesmas arquiteturas, variante e configurações do compilador. A etapa `bundle` não compila arquivos-fonte alterados ou ausentes. Execute `build` novamente depois de alterar as fontes ou selecionar recursos ausentes do grafo salvo.

Cada execução de bundle recria os pacotes selecionados e preserva as saídas dos demais. Não combine `--all-packages` com `--package`. Também não é possível combinar `--package` com `--build-input` ou `--build-input-file`.

Para verificar quais recursos ficaram em cada pacote, adicione `--bundle-report-html bundle-report.html` ao comando bundle. O relatório também mostra os tamanhos dos recursos compilados e os tamanhos finais dos arquivos de dados. Com ele, você pode conferir os recursos compartilhados e comparar predefinições de compressão. Para obter informações sobre a compilação, use `--build-report-html` e `--build-report-json`.

::: sidenote
Os manifestos de arquivo substituem o fluxo de empacotamento com `liveupdate.settings`, agora obsoleto. O Defold ainda aceita os formatos de saída legados ZIP e Folder. Como a publicação integrada no Amazon S3 foi removida, use suas próprias ferramentas de distribuição para enviar os pacotes gerados.
:::

## Como criar um pacote de episódios {#create-an-episode-pack}

Neste exemplo, vamos criar um único arquivo para download com os episódios de 00 a 19. Mantenha os arquivos de cada episódio em sua própria pasta, de `/episodes/00/` a `/episodes/19/`, e use proxies de coleção para que o jogo possa carregar cada coleção assim que seu pacote estiver disponível. Para dividir os episódios em pacotes menores ou adicionar conteúdo sazonal, use as regras de composição descritas acima.

1. Escolha **Archive Manifest** em <kbd>Arquivo ▸ Novo…</kbd>, dê ao manifesto o nome `content` e crie-o.

    ![Criação de content.archivemanifest](images/archive-manifest/episodes-create.png)

2. Em *game.project*, atribua `/content.archivemanifest` a **Archive → Manifest**. Limpe qualquer seleção explícita em **Live update → Settings**, pois as duas configurações são incompatíveis. No manifesto, mantenha o **Output Directory** padrão, `build/packages`.

3. Selecione `package1` no painel Estrutura e renomeie-o para `episodes_00_19`. Mantenha **Zip** em **Container Compression** e `LZ4 hc9` em **File Compression**.

4. Clique com o botão direito no pacote e escolha **Add Rule**. Dê à regra o nome `episodes_00_19`, mantenha **Add** em **Operation** e **Path** em **Target** e defina **Path** como `/episodes/[01][0-9]/.*`.

    ![Regra Add Path que seleciona as pastas dos episódios de 00 a 19](images/archive-manifest/episodes-rule.png)

5. Selecione o pacote para conferir seus recursos compilados e suas dependências na visualização **Packages**. Use **Search resources in all packages** para verificar quais pacotes contêm determinado recurso. Os recursos necessários para a inicialização permanecem também em Base.

6. Escolha <kbd>Projeto ▸ Empacotar ▸ ...</kbd> para sua plataforma. Habilite **Publicar conteúdo da Atualização Ao Vivo**, deixe **Pacote sem conteúdo** (Contentless bundle) desabilitado, clique em **Criar Pacote…** (Create Bundle...) e escolha a pasta de saída da aplicação.

    ![Empacotamento com a opção Publish Live Update content habilitada](images/archive-manifest/episodes-bundle.png)

O Defold cria a aplicação com Base e grava separadamente `build/packages/episodes_00_19.zip`. Envie o ZIP ao seu servidor. O jogo poderá baixá-lo e montá-lo antes de carregar um episódio desse pacote.

Teste esse fluxo com a aplicação empacotada. Ao compilar e executar o jogo pelo editor, o Defold não exclui o conteúdo dos pacotes.
