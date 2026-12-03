---
title: Manual do construtor de projetos do Defold
brief: Bob é uma ferramenta de linha de comando para compilar projetos Defold. Este manual explica como usar a ferramenta.
---

# Bob the builder

Bob é uma ferramenta de linha de comando para compilar projetos Defold fora do fluxo normal de trabalho do editor.

Bob é capaz de compilar dados (correspondendo à etapa de build de selecionar o item de menu do editor <kbd>Projeto ▸ Compilar</kbd>), criar arquivos de dados e criar pacotes de aplicação independentes e distribuíveis (correspondendo às opções do item de menu do editor <kbd>Projeto ▸ Empacotar ▸ ...</kbd>).

Bob é distribuído como um arquivo Java _JAR_ contendo tudo o que é necessário para compilar. Você encontra a distribuição mais recente de *bob.jar* na [página GitHub Releases](https://github.com/defold/defold/releases). Selecione uma release e baixe *bob/bob.jar*. Você precisará do OpenJDK 25 para executá-lo.

Mirrors compatíveis do OpenJDK 25:
* [OpenJDK 25 by Microsoft](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [OpenJDK 25 by Adoptium Working Group](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

No Windows, use o instalador `.msi` do OpenJDK.

## Uso {#usage}

Bob é executado a partir de um shell ou da linha de comando chamando `java` (ou `java.exe` no Windows) e fornecendo o arquivo Java do Bob como argumento:

```text
$ java -jar bob.jar --help
usage: bob [options] [commands]
 -a,--archive                            DEPRECATED! Accepted and ignored
    --all-packages                       Build or bundle Base and all
                                         external packages
 -ar,--architectures <arg>               Comma separated list of
                                         architectures to include for the
                                         platform
    --archive-resource-padding <arg>     The alignment of the resources in
                                         the game archive. Default is 4
 -bf,--bundle-format <arg>               Which formats to create the
                                         application bundle in. Comma
                                         separated list. (Android: 'apk'
                                         and 'aab')
    --binary-output <arg>                Location where built engine
                                         binary will be placed. Default is
                                         "<build-output>/<platform>/"
 -bo,--bundle-output <arg>               Bundle output directory
 -br,--build-report <arg>                DEPRECATED! Use
                                         --build-report-json instead
 -brhtml,--build-report-html <arg>       Filepath where to save a build
                                         report as HTML
 -brjson,--build-report-json <arg>       Filepath where to save a build
                                         report as JSON
    --bundle-report-html <arg>           Filepath where to save a standalone
                                         archive package report after bundling
    --build-artifacts <arg>              If left out, will default to
                                         build the engine. Choices:
                                         'engine', 'plugins', 'library'.
                                         Comma separated list
    --build-input <arg>                  Project resource path to build
                                         instead of game.project. May be
                                         specified more than once. More
                                         than one occurrence is allowed
    --build-input-file <arg>             File containing project resource
                                         paths to build instead of
                                         game.project. May be specified
                                         more than once. More than one
                                         occurrence is allowed
    --build-server <arg>                 The build server (when using
                                         native extensions)
    --build-server-header <arg>          Additional build server header to
                                         set. More than one occurrence is
                                         allowed
 -ce,--certificate <arg>                 DEPRECATED! Use --keystore
                                         instead
 -d,--debug                              DEPRECATED! Use --variant=debug
                                         instead
    --debug-ne-upload                    Outputs the files sent to build
                                         server as upload.zip
    --debug-output-glsl <arg>            Force build GLSL shaders
    --debug-output-hlsl <arg>            Force build HLSL shaders
    --debug-output-msl <arg>             Force build Metal shaders
    --debug-output-spirv <arg>           Force build SPIR-V shaders
    --debug-output-wgsl <arg>            Force build WGSL shaders
    --defoldsdk <arg>                    What version of the defold sdk
                                         (sha1) to use
    --download-size-report <arg>         Filepath where to save the
                                         estimated Google Play download
                                         size as JSON (Android)
 -e,--email <arg>                        User email
 -ea,--exclude-archive                   Exclude resource archives from
                                         application bundle. Use this to
                                         create an empty Defold
                                         application for use as a build
                                         target
    --exclude-build-folder <arg>         DEPRECATED! Use '.defignore' file
                                         instead
    --experimental-path-minification     Minimizes resource path names in
                                         order to save bundle size.
 -h,--help                               This help message
 -i,--input <arg>                        DEPRECATED! Use --root instead
    --identity <arg>                     Sign identity (iOS)
 -kp,--key-pass <arg>                    Password of the deployment key if
                                         different from the keystore
                                         password (Android)
 -ks,--keystore <arg>                    Deployment keystore used to sign
                                         APKs (Android)
 -ksa,--keystore-alias <arg>             The alias of the signing key+cert
                                         you want to use (Android)
 -ksp,--keystore-pass <arg>              Password of the deployment
                                         keystore (Android)
 -l,--liveupdate <arg>                   DEPRECATED! Use --all-packages or
                                         --package instead
    --max-cpu-threads <arg>              Max count of threads that bob.jar
                                         can use
 -mp,--mobileprovisioning <arg>          mobileprovisioning profile (iOS)
    --ne-build-dir <arg>                 Specify a folder with includes or
                                         source, to build a specific
                                         library. More than one occurrence
                                         is allowed
    --ne-output-name <arg>               Specify a library target name
 -o,--output <arg>                       Output directory. Default is
                                         "build/default"
    --package <arg>                      Build or bundle a named package.
                                         May be repeated
 -p,--platform <arg>                     Platform (when building and
                                         bundling)
 -pk,--private-key <arg>                 DEPRECATED! Use --keystore
                                         instead
 -r,--root <arg>                         Build root directory. Default is
                                         current directory
    --resource-cache-local <arg>         Path to local resource cache
    --resource-cache-remote <arg>        URL to remote resource cache
    --resource-cache-remote-pass <arg>   Password/token to authenticate
                                         access to the remote resource
                                         cache
    --resource-cache-remote-user <arg>   Username to authenticate access
                                         to the remote resource cache
    --settings <arg>                     Path to a game project settings
                                         file. The settings files are
                                         applied left to right. More than
                                         one occurrence is allowed
    --strip-executable                   Strip the dmengine of debug
                                         symbols (when bundling iOS or
                                         Android)
 -tc,--texture-compression               Use texture compression as
                                         specified in texture profiles
 -tp,--texture-profiles <arg>            DEPRECATED! Use
                                         --texture-compression instead
 -u,--auth <arg>                         User auth token
    --use-async-build-server             DEPRECATED! Asynchronous build is
                                         now the default
    --use-lua-bytecode-delta             Use byte code delta compression
                                         when building for multiple
                                         architectures
    --use-uncompressed-lua-source        Use uncompressed and unencrypted
                                         Lua source code instead of byte
                                         code
    --use-vanilla-lua                    DEPRECATED! Use
                                         --use-uncompressed-lua-source
                                         instead
 -v,--verbose                            Verbose output
    --variant <arg>                      Specify debug, release or
                                         headless version of dmengine
                                         (when bundling)
    --version                            Prints the version number to the
                                         output
    --with-sha1                          Generate (and verify) sha1
                                         signatures from build artifacts
                                         (when bunding for web)
    --with-symbols                       Generate the symbol file (if
                                         applicable)
```

`--texture-compression` é um switch sem valor. Inclua-o para habilitar a compactação selecionada pelos perfis de textura; omita-o para desabilitar a compactação de texturas. A forma legada `--texture-compression=true` ainda é aceita. A forma legada `--texture-compression=false` é ignorada e gera um aviso; em vez disso, omita o switch.

Comandos disponíveis:

`clean`
: Exclui os arquivos gerados no diretório de build.

`distclean`
: Exclui todos os arquivos no diretório de build.

`build`
: Compila os recursos acessíveis a partir das raízes de build selecionadas e salva seu grafo de dependências em `game.graph.json` no diretório de saída da build. A raiz padrão é `game.project`. Use `--build-input` ou `--build-input-file` para indicar outras raízes. Com um [manifesto de arquivo](/manuals/archive-manifest/), as regras de pacotes também podem selecionar recursos. O comando `build` gera os recursos compilados que `bundle` reúne nos arquivos de dados.

`bundle`
: Cria arquivos de dados a partir dos recursos compilados e, quando Base está selecionado, gera um pacote da aplicação específico da plataforma. Indique a plataforma-alvo com `--platform`. O Bob usa o título do projeto como nome da aplicação e a coloca no diretório de saída da build ou no diretório especificado por `--bundle-output`. A variante padrão da engine é `release`. Use `--variant debug` para gerar um executável de depuração. Use `--exclude-archive` para gerar uma aplicação sem conteúdo.

`resolve`
: Resolve todas as dependências de bibliotecas externas.

Plataformas e arquiteturas disponíveis:

`x86_64-macos`
: macOS 64 bit

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows 64 bit

`x86_64-linux`
: Linux 64 bit

`arm64-linux`
: Linux ARM64 para Raspberry Pi e dispositivos portáteis baseados em Linux.

`arm64_sim-ios`
: iOS Simulator em Macs com Apple Silicon. Os bundles para o simulador não usam identidade de assinatura de código nem perfil de provisionamento, por isso as opções `--identity` e `--mobileprovisioning` são ignoradas.

`arm64-ios`
: iOS 64 bit. Por padrão, o valor do argumento `--architectures` é `arm64-ios`.

`armv7-android`
: Android com arquiteturas disponíveis de 32 bits `armv7-android`, 64 bits `arm64-android` e 64 bits `x86_64-android`. Por padrão, o valor do argumento `--architectures` é `armv7-android,arm64-android`. A arquitetura `x86_64-android` é opcional (útil principalmente para emuladores Android, ChromeOS e Windows Subsystem for Android) e deve ser adicionada explicitamente.

`wasm-web`
: HTML5 com arquiteturas disponíveis `wasm-web` e `wasm_pthread-web`. Por padrão, o valor do argumento `--architectures` é `wasm-web`.

Por padrão, Bob procura um projeto no diretório atual e compila em *build/default* os recursos alcançáveis a partir de `game.project`. Recursos não referenciados não são compilados. Se o código carregar arquivos brutos por caminho em tempo de execução, inclua-os pela [configuração de projeto Custom Resources](/manuals/project-settings/#custom-resources); outros recursos Defold precisam de uma referência alcançável a partir de uma raiz de build.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Você pode executar vários comandos juntos. Este exemplo resolve as bibliotecas, limpa a saída da build, compila os recursos e empacota a aplicação para macOS:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Etapas separadas de compilação e empacotamento {#separate-build-and-bundle-stages}

Preserve o diretório de saída da build, incluindo `game.graph.json`, ao executar os comandos em processos ou etapas de CI separados. Use o mesmo projeto, diretório de saída, plataforma, arquiteturas, variante e configurações do compilador nos dois comandos. Ao empacotar, o Bob lê o manifesto de arquivo atual e usa o grafo salvo. Execute build novamente se os assets de origem mudarem ou se as regras do manifesto passarem a selecionar recursos que ainda não estão no grafo.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

Ao usar `--experimental-path-minification`, passe a opção aos dois comandos e mantenha `minified_paths.json` junto à saída da build. O Bob valida o mapeamento salvo e informa quando é necessário recompilar.

### Seleção dos pacotes do manifesto {#selecting-archive-packages}

Use a mesma seleção para `build` e `bundle` quando executá-los separadamente. Consulte [Manifestos de arquivo](/manuals/archive-manifest/) para saber como definir pacotes.

| Seleção | Resultado do empacotamento |
| --- | --- |
| Nenhuma opção de seleção | Uma aplicação independente, com o conteúdo dos pacotes externos incluído em Base. |
| `--all-packages` | A aplicação com Base separado, mais todos os pacotes externos. |
| `--package base` | Apenas a aplicação com Base separado. Os recursos necessários para a inicialização permanecem em Base. |
| `--package common --package halloween` | Apenas os pacotes externos indicados. Acrescente `--package base` se também precisar da aplicação. |

`--all-packages` não aceita valor. Use essa opção sozinha ou repita `--package <name>` para selecionar pacotes. `--package` é incompatível com `--all-packages`, `--build-input` e `--build-input-file`. Builds seletivas preservam os outros resultados de compilação. O empacotamento recria os pacotes selecionados e preserva as saídas dos demais.

`--archive` (`-a`) está obsoleto e é ignorado. `--liveupdate yes` seleciona todos os pacotes e `--liveupdate no` mantém a seleção padrão. Ambos os valores geram um aviso de obsolescência. A seleção explícita de pacotes tem precedência. Projetos com configurações legadas de Live Update podem selecionar o conteúdo externo com `--package liveupdate`.

Use `--bundle-report-html <file>` com `bundle` para ver o conteúdo e os tamanhos finais dos pacotes. `--build-report-html` e `--build-report-json` informam sobre os recursos compilados durante `build`. Consulte [Relatórios de build e empacotamento](/manuals/profiling/#build-reports).


## Servidor de build {#build-server}

O Bob seleciona o servidor padrão de build de extensões nativas de acordo com o canal de lançamento de sua distribuição:

| Canal de lançamento do Bob | Servidor de build padrão |
|---|---|
| `stable` | `https://build.defold.com` |
| Qualquer outro canal, incluindo `beta` e `alpha` | `https://build-stage.defold.com` |

Execute `java -jar bob.jar --version` para exibir o canal de lançamento junto com a versão do Bob e as informações de build. A opção `--variant` controla a variante de build da engine e não altera esse canal de lançamento.

Passe `--build-server <url>` para selecionar um servidor explicitamente, incluindo um [servidor Extender hospedado por você](/manuals/extender-local-setup/). Essa opção substitui o padrão em todos os canais de lançamento.

## Saída HLSL em integrações com compiladores de shaders personalizados {#hlsl-output-in-custom-shader-compiler-integrations}

Integrações que usam o pipeline do compilador de shaders do Bob podem solicitar HLSL em texto quando outra etapa de compilação produz o binário final do shader. Essa opção faz parte da API do compilador. A opção de linha de comando `--debug-output-hlsl` do Bob seleciona a saída HLSL para a build, mas não permite escolher o código-fonte em texto no lugar da saída binária.

Passe `ShaderCompilePipeline.Options` à fábrica comum de compiladores e defina `hLSLOutputMode`:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Use o compilador retornado na integração de build de shaders como de costume. O padrão, `HLSL_OUTPUT_MODE_BINARY`, mantém o fluxo normal de compilação binária de HLSL. `HLSL_OUTPUT_MODE_SOURCE` pula a etapa binária e retorna HLSL em texto para compilação posterior. O compilador comum também pula a geração da assinatura raiz binária, mas preserva a normalização das interfaces entre os estágios de vértice e fragmento. A opção não altera a saída GLSL, MSL, WGSL nem SPIR-V.

Nas integrações que usam as APIs de nível mais baixo, defina `Shaderc.ShaderCompilerOptions.hLSLOutputMode` em Java ou `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` em C++. Essas APIs de compilação fazem parte das ferramentas de build da engine e são separadas do SDK de extensões de runtime. A saída em código-fonte ainda precisa ser compilada antes de substituir o binário que o runtime DX12 espera.

Consulte as [opções do pipeline de shaders](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) e as [opções do compilador nativo](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h) para ver as interfaces introduzidas por essa mudança.
