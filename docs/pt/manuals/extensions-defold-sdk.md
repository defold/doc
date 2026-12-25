---
title: Extensões nativas - SDK do Defold
brief: Este manual descreve como trabalhar com o SDK do Defold ao criar extensões nativas.
---

# O SDK do Defold

O SDK do Defold contém a funcionalidade necessária para declarar uma extensão nativa, além de fazer a interface com a camada nativa de baixo nível da plataforma em que a aplicação é executada e com a camada Lua de alto nível em que a lógica do jogo é criada.

## Uso

Extensões C++ podem incluir o arquivo de cabeçalho agregador `dmsdk/sdk.h`:

```cpp
#include <dmsdk/sdk.h>
```

O cabeçalho agregador inclui declarações C++ e não pode ser incluído em um arquivo-fonte C. Arquivos-fonte C devem incluir individualmente os cabeçalhos `.h` compatíveis com C de que precisam, por exemplo:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Apenas parte do dmSDK possui atualmente uma interface C pura; nem todo subsistema C++ tem um equivalente em C. As funções e os tipos disponíveis estão documentados na [visão geral da API C](/ref/overview_defoldc/) e na [visão geral da API C++](/ref/overview_defoldcpp/). Os cabeçalhos do SDK do Defold são incluídos como um arquivo separado `defoldsdk_headers.zip` para cada [release do Defold no GitHub](https://github.com/defold/defold/releases). Você pode usar esses cabeçalhos para autocompletar código no editor de sua escolha.

No macOS, o Defold usa o AppKit para a janela do jogo. Se a sua extensão usava uma janela GLFW, inclua `<dmsdk/graphics/graphics_native.h>` e chame `dmGraphics::GetNativeOSXNSView()` para obter a visualização de conteúdo (`NSView`) da janela.

## Instalação do adaptador gráfico na versão 1.14.2 {#graphics-adapter-installation-in-1142}

Normalmente, a engine instala seu adaptador gráfico antes de inicializar as extensões. As orientações de migração abaixo se aplicam a hosts personalizados da engine e ao código nativo responsável pela inicialização gráfica. Extensões comuns devem usar o contexto gráfico já existente na engine.

A partir do Defold 1.14.2, `dmGraphics::InstallAdapter()` retorna `dmGraphics::Result` em vez de `bool`. O valor que indica sucesso, `dmGraphics::RESULT_OK`, é zero. Substitua as verificações booleanas de sucesso por uma comparação explícita:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Os resultados possíveis são:

| Resultado | Significado |
|---|---|
| `RESULT_OK` | Um adaptador foi instalado com sucesso. |
| `RESULT_ADAPTER_UNAVAILABLE` | Nenhum adaptador correspondente está registrado. Na seleção automática, indica que nenhum adaptador está registrado. |
| `RESULT_ADAPTER_UNSUPPORTED` | Há um adaptador correspondente registrado, mas ele não é compatível. Na seleção automática, indica que nenhum adaptador registrado é compatível. |

`InstallAdapter()` sem argumentos seleciona o adaptador registrado compatível de maior prioridade. `InstallAdapter(family)` considera apenas a família solicitada, sem recorrer a outra. `ADAPTER_FAMILY_NONE` não solicita a seleção automática. Para isso, use a versão sem argumentos.

A instalação verifica se há suporte ao adaptador, mas não cria uma janela nem um contexto gráfico. Portanto, o sucesso da instalação não garante que a criação do contexto também terá sucesso. A engine controla separadamente a seleção de alternativas na inicialização. Exclua o contexto gráfico existente antes de trocar de adaptador ou chamar `dmGraphics::Finalize()`. Reinstalar o adaptador atual retorna sucesso e pula a inicialização.

Consulte as [declarações do SDK de gráficos](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h) para ver a API introduzida por essa mudança.
