---
title: Configuración de Live update (obsoleta)
brief: Usa los manifiestos de archivo para empaquetar el contenido de proyectos nuevos. Este manual describe la configuración antigua de Live update y el comportamiento en tiempo de ejecución común a ambos métodos.
---

# Live update

::: important
**Obsoleto.** El flujo de empaquetado con `liveupdate.settings` que se describe a continuación está obsoleto. Usa [manifiestos de archivo](/manuals/archive-manifest/) en proyectos nuevos. La API de Live Update en tiempo de ejecución sigue siendo compatible y monta contenido de ambos métodos.
:::

Al crear el bundle de un juego, Defold empaqueta todos los recursos del juego en el paquete resultante específico de la plataforma. En la mayoría de los casos esto es lo preferible, ya que el motor en ejecución tiene acceso instantáneo a todos los recursos y puede cargarlos rápidamente desde el almacenamiento. Sin embargo, hay casos en los que quizá quieras posponer la carga de recursos para una etapa posterior. Por ejemplo:

- Tu juego incluye una serie de episodios y quieres incluir solo el primero para que los jugadores lo prueben antes de decidir si quieren continuar con el resto del juego.
- Tu juego está dirigido a HTML5. En el navegador, cargar una aplicación desde el almacenamiento significa que todo el paquete de la aplicación debe descargarse antes del arranque. En una plataforma así, quizá quieras enviar un paquete inicial mínimo y poner la app en marcha rápidamente antes de descargar el resto de los recursos del juego.
- Tu juego contiene recursos muy grandes (imágenes, videos, etc.) cuya descarga quieres posponer hasta que estén a punto de mostrarse en el juego. Esto sirve para mantener bajo el tamaño de instalación.

La funcionalidad Live update amplía el concepto del proxy de colección con un mecanismo que permite al runtime obtener recursos y almacenarlos en el bundle de la aplicación cuando se dejaron intencionalmente fuera del bundle en el momento de la build.

## Manifiestos de archivo {#archive-manifests}

Consulta el [manual de manifiestos de archivo](/manuals/archive-manifest/) para conocer los paquetes, la selección de archivos, las reglas Add/Remove, la compresión y la exportación de paquetes por separado. El manual termina con un ejemplo ilustrado de un paquete de episodios. Ambos métodos de empaquetado usan la misma [API de descarga y montaje en tiempo de ejecución](/manuals/live-update-scripting/).

## Configuración antigua de Live Update {#legacy-live-update-settings}

Los proyectos todavía pueden usar un archivo de configuración antiguo `liveupdate.settings` y la propiedad **Exclude** de los proxies de colección. Este método está obsoleto. Selecciona el archivo en **Live Update → Settings** en *game.project*. Borra esa selección antes de asignar un manifiesto de archivo.

1. Marca **Exclude** en los proxies de colección cuyo contenido quieras publicar por separado. Los recursos que también necesite Base permanecerán en la aplicación.
2. Abre <kbd>Project ▸ Live Update Settings...</kbd> y selecciona **Zip** (predeterminado) o **Folder**. Define la ruta de exportación en el archivo de configuración.
3. Activa **Publish Live Update content** en el diálogo de creación del bundle. Esto exporta un único paquete externo, que Bob también puede seleccionar con `--package liveupdate`. El archivo `liveupdate.game.dmanifest` publicado con el método antiguo conserva la lista de recursos necesaria para su distribución. El manifiesto de la aplicación omite las entradas exclusivas del paquete externo.

Crea el bundle y ejecuta la aplicación para probar la distribución de los paquetes. <kbd>Project ▸ Build</kbd> ejecuta el contenido del juego desde el directorio de salida de la compilación del editor.

## Live Update en Android

Es posible usar Play Asset Delivery para descargar y montar contenido de Live Update. Aprende más [en el manual oficial](https://defold.com/extension-pad/).

## Verificación de contenido

Una de las funcionalidades principales del sistema de live update es que ahora puedes usar muchos archivos de contenido, potencialmente de muchas versiones distintas de Defold.

El comportamiento por defecto de `liveupdate.add_mount()` es agregar una comprobación de versión del motor al adjuntar un montaje.
Esto significa que tanto el archivo base del juego como los archivos de live update deben crearse al mismo tiempo con la misma versión del motor, usando la opción de bundle. Esto invalidará cualquier archivo descargado previamente por el cliente, obligándolo a volver a descargar el contenido.

Este comportamiento puede desactivarse con un flag de opciones.
Cuando está desactivado, la responsabilidad de verificar el contenido recae completamente en el desarrollador, para garantizar que cada archivo de live update funcione con el motor en ejecución.

Recomendamos almacenar metadatos para cada montaje, de modo que la aplicación pueda decidir si el paquete debe permanecer montado. Valídalos después de agregar el montaje, también cuando la aplicación vuelva a agregar sus montajes durante el arranque.
Una forma de hacerlo es agregar un archivo `metadata.json` al Zip después de crear el bundle y recuperarlo con `sys.load_resource("/metadata.json")` tras montar el paquete. _Usa una ruta de recurso única para los datos de cada montaje o se devolverá el archivo del montaje con mayor prioridad._

Si no lo haces, puedes terminar en una situación en la que el contenido no sea compatible con el motor en absoluto, lo que obligará a cerrarlo.

## Montajes

El sistema de live update puede usar varios archivos de contenido al mismo tiempo.
Cada archivo se "monta" en el sistema de recursos del motor, con un nombre y una prioridad.

Si dos archivos tienen el mismo archivo `sprite.texturec`, el motor cargará el archivo desde el montaje con la prioridad más alta.

El motor no conserva una referencia a ningún recurso de un montaje. Una vez que un recurso se carga en memoria, el archivo puede desmontarse. El recurso permanecerá en memoria hasta que se descargue.

Los montajes solo están activos durante la sesión actual del motor. La aplicación debe volver a llamar a `liveupdate.add_mount()` para cada paquete que necesite después de reiniciar. Guarda la ubicación, el nombre y la prioridad del paquete en datos persistentes administrados por la aplicación si deben conservarse entre sesiones.

::: sidenote
Montar un archivo Zip o una carpeta no los copia ni los mueve. El contenido debe permanecer en la ubicación indicada mientras se use el montaje.
:::

## Scripting con Live Update

Para usar realmente el contenido de live update, necesitas descargar y montar los datos en tu juego.
Lee más sobre cómo [hacer scripting con live update aquí](/manuals/live-update-scripting).

## Consideraciones de desarrollo

Depuración
: Al ejecutar una versión con bundle de tu juego, no tienes acceso directo a una consola. Esto causa problemas para depurar. Sin embargo, puedes ejecutar la aplicación desde la línea de comando o haciendo doble click directamente en el ejecutable del bundle:

  ![Ejecutar una aplicación de bundle](images/live-update/run-bundle.png)

  Ahora el juego se inicia con una ventana de shell que mostrará cualquier sentencia `print()`:

  ![Salida de consola](images/live-update/run-bundle-console.png)

Forzar la descarga de recursos de nuevo
: El desarrollador puede descargar el contenido en cualquier archivo/carpeta que quiera, pero a menudo se ubica bajo la ruta de la aplicación. La ubicación de la carpeta de soporte depende del sistema operativo y puede encontrarse con `print(sys.get_save_file("", ""))`. Para forzar una descarga, elimina el paquete descargado y la entrada correspondiente del estado administrado por la aplicación. No existe una lista de montajes administrada por el motor; los montajes no persisten tras reiniciar.

  ![Almacenamiento local](images/live-update/local-storage.png)
