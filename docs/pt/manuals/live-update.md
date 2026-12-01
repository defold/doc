---
title: Configurações de Live Update (obsoletas)
brief: Use manifestos de arquivo para o empacotamento atual. Este manual descreve as configurações legadas de Live Update e o comportamento em tempo de execução comum aos dois fluxos.
---

# Live Update

::: important
**Obsoleto.** O fluxo de empacotamento com `liveupdate.settings` descrito abaixo está obsoleto. Use [manifestos de arquivo](/manuals/archive-manifest/) nos projetos novos. A API de Live Update continua disponível em tempo de execução e monta conteúdo de ambos os fluxos.
:::

Ao empacotar um jogo, o Defold empacota todos os recursos do jogo no pacote específico da plataforma resultante. Na maioria dos casos, isso é preferível, pois a engine em execução tem acesso instantâneo a todos os recursos e pode carregá-los rapidamente do armazenamento. No entanto, há situações em que você pode querer adiar o carregamento de recursos para um estágio posterior. Por exemplo:

- Seu jogo tem uma série de episódios e você deseja incluir apenas o primeiro para os jogadores experimentarem antes de decidirem se querem continuar com o restante do jogo.
- Seu jogo é voltado para HTML5. No navegador, carregar uma aplicação do armazenamento significa que todo o pacote da aplicação precisa ser baixado antes da inicialização. Em uma plataforma assim, talvez você queira enviar um pacote inicial mínimo e colocar o app em execução rapidamente antes de baixar o restante dos recursos do jogo.
- Seu jogo contém recursos muito grandes (imagens, vídeos etc.) que você deseja baixar apenas quando estiverem prestes a aparecer no jogo. Isso mantém o tamanho de instalação menor.

A funcionalidade Live Update expande o conceito de proxy de coleção com um mecanismo que permite ao runtime buscar e armazenar no pacote da aplicação recursos que foram intencionalmente deixados fora do pacote durante a build.

## Manifestos de arquivo {#archive-manifests}

Consulte o [manual de manifestos de arquivo](/manuals/archive-manifest/) para saber como usar pacotes, selecionar arquivos, combinar regras Add e Remove, configurar a compressão e gerar pacotes separados. O manual termina com um exemplo ilustrado de criação de um pacote de episódios. Os dois fluxos de empacotamento usam a mesma [API de download e montagem em tempo de execução](/manuals/live-update-scripting/).

## Configurações legadas de Live Update {#legacy-live-update-settings}

Os projetos ainda podem usar um arquivo `liveupdate.settings` legado e a propriedade **Exclude** dos proxies de coleção. Esse fluxo está obsoleto. Selecione o arquivo de configurações em **Live Update → Settings** em *game.project*. Limpe essa configuração antes de selecionar um manifesto de arquivo.

1. Marque **Exclude** nos proxies de coleção cujo conteúdo você deseja publicar separadamente. Recursos necessários também em Base permanecem na aplicação.
2. Abra <kbd>Projeto ▸ Configurações de Atualização Ao Vivo</kbd> e selecione **Zip** (padrão) ou **Folder**. Configure o caminho de exportação no arquivo de configurações.
3. Habilite **Publicar conteúdo da Atualização Ao Vivo** (Publish Live Update content) na caixa de diálogo de empacotamento. Isso exporta um pacote externo que o Bob também pode selecionar por meio de `--package liveupdate`. O manifesto legado publicado, `liveupdate.game.dmanifest`, preserva a lista de recursos necessária para a distribuição. O manifesto da aplicação omite as entradas exclusivas do pacote externo.

Empacote e inicie a aplicação para testar a distribuição dos pacotes. <kbd>Projeto ▸ Compilar</kbd> executa o conteúdo do jogo a partir da saída de build do editor.

## Live Update no Android

É possível usar Play Asset Delivery para baixar e montar conteúdo Live Update. Saiba mais [no manual oficial](https://defold.com/extension-pad/).

## Verificação de conteúdo

Uma das principais funcionalidades do sistema live update é que agora você pode usar muitos arquivos de conteúdo, potencialmente de muitas versões diferentes do Defold.

O comportamento padrão de `liveupdate.add_mount()` é adicionar uma verificação de versão da engine ao anexar um mount.
Isso significa que tanto o arquivo base do jogo quanto o(s) arquivo(s) live update precisam ser criados ao mesmo tempo com a mesma versão da engine, usando a opção de empacotamento. Isso invalidará quaisquer arquivos baixados anteriormente pelo cliente, forçando-o a baixar o conteúdo novamente.

Esse comportamento pode ser desativado com uma flag de opções.
Quando desativado, a responsabilidade pela verificação de conteúdo fica inteiramente com o desenvolvedor, para garantir que cada arquivo live update funcionará com a engine em execução.

Recomendamos armazenar metadados para cada mount, para que a aplicação possa decidir se o pacote deve permanecer montado. Valide-os depois de adicionar o mount, inclusive quando a aplicação readicionar os mounts necessários na inicialização.
Uma forma é adicionar um arquivo `metadata.json` ao Zip e recuperá-lo com `sys.load_resource("/metadata.json")` após a montagem. _Use um caminho de recurso exclusivo para os dados de cada mount; caso contrário, será retornado o arquivo do mount com maior prioridade._

Se você não fizer isso, pode acabar em uma situação em que o conteúdo não é compatível com a engine de forma alguma, forçando-a a encerrar.

## Mounts

O sistema live update pode usar vários arquivos de conteúdo ao mesmo tempo.
Cada arquivo é "montado" no sistema de recursos da engine, com um nome e prioridade.

Se dois arquivos tiverem o mesmo arquivo `sprite.texturec`, a engine carregará o arquivo do mount com a prioridade mais alta.

A engine não mantém referência a nenhum recurso em um mount. Depois que um recurso é carregado na memória, o arquivo pode ser desmontado. O recurso permanecerá na memória até ser descarregado.

Os mounts ficam ativos apenas na sessão atual da engine. Após uma reinicialização, a aplicação deve chamar `liveupdate.add_mount()` novamente para cada pacote necessário. Se essas escolhas precisarem persistir entre sessões, armazene a localização, o nome e a prioridade do pacote nos dados persistentes gerenciados pela aplicação.

::: sidenote
Montar um arquivo Zip ou uma pasta não copia nem move o conteúdo. Ele deve permanecer no local especificado enquanto o mount estiver em uso.
:::

## Programando com Live Update

Para realmente usar o conteúdo live update, você precisa baixar e montar os dados no seu jogo.
Leia mais sobre como [programar com live update aqui](/manuals/live-update-scripting).

## Observações de desenvolvimento

Depuração
: Ao executar uma versão empacotada do seu jogo, você não tem acesso direto a um console. Isso causa problemas para depuração. No entanto, você pode executar a aplicação pela linha de comando ou clicando duas vezes diretamente no executável no pacote:

  ![Running a bundle application](images/live-update/run-bundle.png)

  Agora o jogo inicia com uma janela de shell que exibirá quaisquer instruções `print()`:

  ![Console output](images/live-update/run-bundle-console.png)

Forçando novo download de recursos
: O desenvolvedor pode baixar o conteúdo para qualquer arquivo/pasta, geralmente sob o caminho da aplicação. A pasta de suporte pode ser encontrada com `print(sys.get_save_file("", ""))`. Para forçar um novo download, remova o pacote baixado e a entrada correspondente do estado gerenciado pela aplicação. Não existe uma lista de mounts gerenciada pela engine; os mounts não persistem após reiniciar.

  ![Local storage](images/live-update/local-storage.png)
