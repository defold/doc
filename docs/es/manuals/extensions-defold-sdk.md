---
title: Extensiones nativas - Defold SDK
brief: Este manual describe cómo trabajar con el Defold SDK al crear extensiones nativas.
---

# El Defold SDK

El Defold SDK contiene la funcionalidad necesaria para declarar una extensión nativa, así como para interactuar con la capa nativa de bajo nivel de la plataforma en la que se ejecuta la aplicación y con la capa Lua de alto nivel en la que se crea la lógica del juego.

## Uso

Las extensiones C++ pueden incluir el encabezado agregado `dmsdk/sdk.h`:

```cpp
#include <dmsdk/sdk.h>
```

El encabezado agregado incluye declaraciones de C++ y no se puede incluir desde un archivo fuente C. Los archivos fuente C deben incluir los encabezados `.h` individuales compatibles con C que necesiten, por ejemplo:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Actualmente solo una parte de dmSDK tiene una interfaz C pura; no todos los subsistemas de C++ tienen un equivalente en C. Las funciones y los tipos disponibles se documentan en la [descripción general de la API C](/ref/overview_defoldc/) y la [descripción general de la API C++](/ref/overview_defoldcpp/). Los archivos de encabezado del Defold SDK se incluyen como un archivo separado `defoldsdk_headers.zip` para cada [release de Defold en GitHub](https://github.com/defold/defold/releases). Puedes usar estos archivos para el autocompletado de código en el editor de tu elección.

En macOS, Defold usa AppKit para la ventana del juego. Si tu extensión usaba una ventana de GLFW, incluye `<dmsdk/graphics/graphics_native.h>` y llama a `dmGraphics::GetNativeOSXNSView()` para obtener la vista de contenido (`NSView`) de la ventana.

## Instalación del adaptador gráfico en 1.14.2 {#graphics-adapter-installation-in-1142}

Normalmente, el motor instala su adaptador gráfico antes de inicializar las extensiones. Los siguientes cambios afectan a las aplicaciones que integran un motor personalizado y al código nativo que se encarga de inicializar los gráficos. Las extensiones comunes deben usar el contexto gráfico que ya proporciona el motor.

Desde Defold 1.14.2, `dmGraphics::InstallAdapter()` devuelve `dmGraphics::Result` en lugar de `bool`. El resultado correcto es `dmGraphics::RESULT_OK`, cuyo valor es cero. Sustituye las comprobaciones booleanas de éxito por una comparación explícita:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Los resultados posibles son:

| Resultado | Significado |
|---|---|
| `RESULT_OK` | Se instaló un adaptador correctamente. |
| `RESULT_ADAPTER_UNAVAILABLE` | No hay un adaptador registrado que corresponda a la solicitud. En la selección automática indica que no hay adaptadores registrados. |
| `RESULT_ADAPTER_UNSUPPORTED` | Hay un adaptador registrado que corresponde a la solicitud, pero el sistema no lo admite. En la selección automática indica que el sistema no admite ninguno de los adaptadores registrados. |

`InstallAdapter()` sin argumentos elige el adaptador registrado compatible con mayor prioridad. `InstallAdapter(family)` solo tiene en cuenta la familia solicitada y nunca pasa a otra. `ADAPTER_FAMILY_NONE` no solicita la selección automática. Para ello, usa la variante sin argumentos.

La instalación comprueba la compatibilidad del adaptador sin crear una ventana ni un contexto gráfico. Aunque devuelva un resultado correcto, puede fallar la creación posterior del contexto. El motor gestiona por separado la selección de alternativas durante el arranque. Elimina el contexto gráfico existente antes de cambiar de adaptador o llamar a `dmGraphics::Finalize()`. Si vuelves a instalar el adaptador actual, la función devuelve un resultado correcto y omite la inicialización.

Consulta las [declaraciones del SDK de gráficos](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h) para ver la API introducida por este cambio.
