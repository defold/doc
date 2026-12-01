---
title: Manifiestos de archivo
brief: Organiza el contenido del juego en paquetes mediante reglas ordenadas, preajustes de compresión y la exportación de paquetes por separado.
---

# Manifiestos de archivo {#archive-manifests}

Un manifiesto de archivo (`.archivemanifest`) describe cómo se distribuyen los recursos del juego entre distintos archivos. Contiene **paquetes**, que agrupan los recursos para su distribución, y **reglas**, que determinan qué archivos y dependencias pertenecen a cada paquete.

Usa un manifiesto de archivo para distribuir con la aplicación el contenido que el juego necesita al arrancar. Así, los jugadores pueden descargar episodios adicionales o eventos de temporada cuando los necesiten. Esto puede reducir el tamaño de la descarga inicial y permite que tu juego elija qué contenido opcional descargar más adelante.

## Paquetes {#packages}

Un paquete es un grupo de recursos con nombre que el juego usa en tiempo de ejecución. Su configuración de compresión determina cómo se almacenan esos recursos. Defold determina automáticamente el contenido del paquete especial **Base** y lo incluye en el bundle de la aplicación. Puedes usar reglas para elegir el contenido de otros paquetes y exportarlos por separado:

| Paquete | Uso |
| --- | --- |
| **Base** | Defold incluye este paquete en el bundle de la aplicación, por lo que su contenido está disponible cuando arranca el juego. Guarda aquí el contenido de arranque, como la colección principal, la pantalla de carga, los menús y el código que descarga otros paquetes. |
| **Otros paquetes** | Almacenan contenido separado de la aplicación. Úsalos para grupos de episodios, recursos compartidos por episodios descargables o eventos de temporada. Los paquetes ZIP se pueden descargar y montar en tiempo de ejecución. |

Al habilitar la creación de paquetes separados durante el empaquetado, los recursos seleccionados para esos paquetes se eliminan de Base. El resto del contenido accesible desde las raíces de compilación del proyecto permanece en Base. Los recursos necesarios para arrancar siempre permanecen en **Base**, incluso si una regla también los agrega a otro paquete.

Usa [proxies de colección](/manuals/collection-proxy/) para posponer la carga de las colecciones hasta que sus paquetes estén disponibles. Si el contenido de arranque hace referencia directa a un recurso, quizá sea necesario mantenerlo en Base. Cuando seleccionas un manifiesto de archivo, Defold determina a qué paquetes pertenece cada recurso a partir de las reglas del manifiesto. En este caso, la propiedad **Exclude** de los proxies de colección no determina el contenido de los paquetes.

Después de que el juego descargue y monte un paquete, Defold puede acceder a sus recursos. Para usarlos, el juego debe cargar la colección que los contiene mediante un proxy.

## Reglas y selección de archivos {#rules-and-file-selection}

Cada paquete externo tiene una lista ordenada de reglas. Cada regla tiene una operación (**Operation**), que puede ser **Add** o **Remove**, y un destino (**Target**), que puede ser **Path** o **Package**.

- **Path** selecciona archivos del proyecto mediante una expresión regular de Java que debe coincidir con la ruta de origen completa, incluida la `/` inicial. Para seleccionar el contenido de una carpeta, haz que la expresión coincida con las rutas que hay dentro de ella.
- **Package** selecciona el contenido final de otro paquete con nombre. Así puedes reutilizar una selección o quitar de un paquete el contenido que comparte con otro.

Por ejemplo:

| Expresión de ruta | Selección |
| --- | --- |
| `/episodes/00/episode[.]collection` | Un único archivo fuente de colección. |
| `/episodes/00/.*` | Todos los archivos de `/episodes/00/`, incluidas sus subcarpetas. |
| `/episodes/0[0-9]/.*` | Todos los archivos de las carpetas de los episodios 00 a 09. |
| `/events/halloween/.*` | Todos los archivos de la carpeta del evento de Halloween. |

Estas expresiones usan la sintaxis de las expresiones regulares. `.*` coincide con cualquier secuencia de caracteres y `[.]` con un punto literal. Cada ruta selecciona archivos fuente. Los recursos que Defold agrega al paquete dependen de cómo compile esos archivos.

### Archivos fuente y resultados de la compilación {#source-files-and-their-outputs}

El proceso de compilación transforma archivos fuente de Defold como `.collection`, `.go`, `.script` y `.atlas`. Durante la compilación, Bob analiza los archivos fuente seleccionados, sigue sus referencias a otros recursos y los compila. La selección de un paquete reúne **todos los archivos que se usarán en tiempo de ejecución** producidos a partir de cada archivo fuente, incluidos los que se generan automáticamente, más los archivos compilados de sus dependencias en tiempo de ejecución.

Por ejemplo, si seleccionas una colección, Defold agrega la colección compilada, los objetos de juego, componentes y scripts a los que hace referencia, y los demás recursos necesarios. Si seleccionas un atlas, Defold agrega los datos compilados del atlas y las texturas generadas. Por tanto, un solo archivo fuente puede aportar varios archivos al paquete.

Las dependencias pueden estar fuera de la carpeta seleccionada por la regla. Por ejemplo, si seleccionas `/episodes/00/episode[.]collection`, Defold también puede incluir recursos de `/common/` si la colección hace referencia a ellos. No necesitas enumerar cada dependencia en otra regla.

### Archivos sin compilador {#files-without-a-compiler}

Los archivos sin un compilador de recursos registrado, como los archivos `.txt` o `.json` comunes, se agregan **tal cual**. Conservan su contenido y sus rutas de recursos. Bob no analiza el contenido en busca de dependencias de recursos.

Por ejemplo, después de montar un paquete que contiene `/episodes/00/description.txt`, el juego puede leer el archivo en esa ruta con `sys.load_resource()`. Basta con seleccionarlo mediante una regla. No necesitas enumerarlo también en `project.custom_resources`. Defold aplica al archivo la configuración de compresión del paquete.

## Combinar paquetes con Add y Remove {#compose-packages-with-add-and-remove}

Defold procesa las reglas de cada paquete de arriba abajo:

1. **Add** incluye los archivos compilados y las dependencias seleccionadas, o el contenido del paquete indicado.
2. **Remove** quita esa selección del contenido que el paquete ha acumulado hasta ese momento.
3. Con una regla **Add** posterior puedes volver a incluir recursos que una regla anterior había quitado.

Una regla **Remove** solo afecta al paquete actual. El paquete al que hace referencia conserva sus recursos y los archivos del proyecto permanecen en el disco. Cuando una regla hace referencia a otro paquete, Defold usa su contenido final, independientemente de su posición en el panel *Outline*.

### Episodios y eventos de temporada {#episodes-and-seasonal-events}

Supongamos que tu juego tiene muchos episodios y dos eventos de temporada. Deja el menú de inicio y el código de descarga en Base, coloca en `/common/` el contenido que comparten los episodios descargables y los eventos, y asigna una carpeta a cada episodio o evento.

Puedes combinar los paquetes de la siguiente manera:

| Paquete | Reglas en orden |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*` y después **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*` y después **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*` y después **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*` y después **Remove Package** `common` |

Para cada paquete de episodios o eventos, Defold agrega primero los recursos seleccionados y sus dependencias, incluidos los recursos compartidos. Después quita de ese paquete el contenido de `common`, que sigue disponible para descargar por separado en el paquete `common`.

Para jugar, por ejemplo, al episodio 07, descarga y monta `common` y `episodes_00_09`. Durante Halloween, descarga y monta también `halloween` cuando necesites su contenido. Los jugadores pueden omitir los demás paquetes de episodios.

Un recurso puede pertenecer a varios paquetes. Defold no asigna automáticamente un único propietario a un recurso compartido. Usa reglas Remove para evitar que varios paquetes dupliquen su contenido.

También puedes combinar varios paquetes en una descarga mayor. Por ejemplo, agrega tres reglas Add Package a un paquete `holiday_bundle` y selecciona `common`, `episodes_00_09` y `halloween`. Defold combina su contenido en `holiday_bundle` e incluye cada recurso una sola vez. Así puedes ofrecer una descarga conjunta además de los paquetes pequeños.

Tu juego elige qué paquetes descargar y montar. Si quitas contenido compartido de un paquete de episodios, el juego debe montar también el paquete compartido antes de cargar ese episodio. Defold no descarga ni monta paquetes automáticamente a partir de metadatos de dependencias externas.
Espera a que los callbacks confirmen que los paquetes se han montado correctamente antes de cargar su contenido.
Cuando la aplicación se reinicie, vuelve a agregar los montajes necesarios.

Consulta el [manual de scripting con Live update](/manuals/live-update-scripting/) para ver los pasos que debe seguir el juego en tiempo de ejecución.

### Validación y vista previa de las reglas {#rule-validation-and-preview}

En las reglas Path, **No matches** controla qué sucede cuando una expresión válida no coincide con ningún archivo. Puedes elegir **Warn** (predeterminado), **Error** o **Ignore**. Defold indica un error cuando encuentra una referencia a un paquete inexistente, una referencia circular o una expresión no válida.

Usa la vista **Packages** del manifiesto para inspeccionar Base y los demás paquetes. Selecciona un recurso para ver su origen y las reglas que lo incluyen. Usa **Search resources in all packages** para encontrar los paquetes que lo contienen. El editor genera la vista previa a partir de su grafo de dependencias. Consulta el informe del bundle para conocer el contenido exacto compilado para tu plataforma.

## Compresión de contenedores y de archivos {#container-and-file-compression}

Un manifiesto de archivo contiene dos grupos independientes de preajustes con nombre en **Compression Types**. Cada paquete externo usa un preajuste de **Container Compression** y otro de **File Compression**. Varios paquetes pueden compartir los mismos preajustes.

### Compresión del contenedor {#container-compression}

El contenedor determina el formato de salida del paquete externo:

- **ZIP** genera un solo archivo `<package-name>.zip`. Úsalo para paquetes que quieras alojar en un servidor, descargar y montar con una URI `zip:`. La compresión ZIP se aplica a las entradas almacenadas en el contenedor.
- **Folder** genera un directorio `<package-name>/`. Úsalo si tus herramientas de despliegue necesitan procesar archivos del paquete por separado o ensamblarlos en otro formato de distribución. Folder no aplica compresión de contenedor.
- Un **proveedor Java personalizado** puede usar otro formato de contenedor y sus propios ajustes.

Puedes fijar el nivel ZIP entre `-1` y `9`. El valor predeterminado es `1`. Usa `-1` para aplicar el valor predeterminado de Java o `0` para desactivar la compresión ZIP. Los niveles más altos permiten dedicar más trabajo a comprimir durante el empaquetado. Compara el tamaño resultante y el tiempo de compilación con tu propio contenido.

### Compresión de archivos {#file-compression}

Defold comprime los datos de cada recurso independientemente del contenedor:

- **LZ4** almacena los datos comprimidos. El motor los descomprime al cargar el recurso. Úsalo para reducir el tamaño de los datos de los recursos en los archivos. Los niveles van de `1` a `12`, con `9` como valor predeterminado.
- **None** deja los datos de los recursos sin compresión LZ4. Úsalo si tu proceso de empaquetado necesita datos sin comprimir o si tus mediciones indican que la compresión de archivos aporta poco a tu contenido.

Algunos recursos se conservan sin comprimir cuando su compilador lo requiere o cuando LZ4 no reduce lo suficiente su tamaño.

Puedes combinar ambas capas. Por ejemplo, un contenedor ZIP con nivel `0` puede contener recursos comprimidos con LZ4. También puedes usar compresión ZIP con File Compression en `None`. Para desactivar ambas capas de compresión, elige Folder y None.

La combinación predeterminada es ZIP con LZ4. Si los datos de los recursos ya están comprimidos, aplicar también compresión ZIP puede ahorrar poco espacio. Usa el informe del bundle para comparar el tamaño final de los paquetes. Mide también el coste de empaquetado y de carga en tu plataforma de destino.

Base usa el formato de archivo habitual de la aplicación, por lo que solo admite un preajuste de **File Compression**. Cuando seleccionas un manifiesto de archivo, sus preajustes de compresión de archivos sustituyen a `project.compress_archive`.

## Compilar y crear el bundle con Bob {#build-and-bundle-with-bob}

Después de definir los paquetes con nombre en el manifiesto, elige las opciones de salida de Bob para determinar si se generan por separado de la aplicación:

| Selección | Resultado del empaquetado |
| --- | --- |
| Sin opciones de paquetes | Una aplicación autónoma. Base incluye el contenido de los paquetes con nombre y no se generan paquetes externos. |
| `--all-packages` | La aplicación con el paquete Base definido por el manifiesto, más cada paquete con nombre por separado. Esta opción no acepta ningún valor. |
| `--package base` | Solo la aplicación con el paquete Base del manifiesto. El contenido de los paquetes externos debe proporcionarse por separado en tiempo de ejecución. |
| `--package common --package episodes_00_09` | Solo los dos paquetes seleccionados. No se crea el bundle de la aplicación. |

Usa `--all-packages` para generar la aplicación y todo el contenido descargable a la vez:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Sustituye `arm64-macos` por tu [plataforma de destino](/manuals/bob/). En el diálogo de creación de bundles del editor, la opción **Publish Live Update content** activa la separación entre Base y los paquetes externos.

Repite `--package <name>` para generar solo los paquetes que selecciones:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Los paquetes de los que dependen los seleccionados no se exportan automáticamente. Incluye todos los que quieras exportar, por ejemplo `common` si un paquete de episodios depende de él. Agrega `--package base` si también quieres el bundle de la aplicación. Si seleccionas un paquete combinado como `holiday_bundle`, se escribe todo su contenido, pero los paquetes más pequeños a los que hacen referencia sus reglas no se generan por separado.

### Ubicación de los archivos generados {#output-locations}

**Output Directory** en el manifiesto establece dónde se escriben los paquetes externos. La ruta predeterminada es `build/packages`, relativa a la raíz del proyecto. Los paquetes ZIP generan archivos como `build/packages/episodes_00_09.zip`. Los paquetes Folder generan directorios como `build/packages/episodes_00_09/`.

`--bundle-output` controla por separado el destino del bundle de la aplicación. Los paquetes externos no se colocan automáticamente en esa carpeta. Guarda los paquetes en un directorio distinto del de la aplicación, ya que el proceso de empaquetado vuelve a crear este último.

### Compilar por separado e inspeccionar el resultado {#building-separately-and-inspecting-output}

Puedes usar las opciones de selección de paquetes con `build` y con `bundle`. Al ejecutar `build`, Bob compila los recursos y guarda su grafo en `game.graph.json`. Al ejecutar `bundle`, lee ese grafo y los recursos compilados y aplica el manifiesto actual para crear los archivos de datos. El comando build por sí solo no crea estos archivos.

Si ejecutas los comandos por separado, usa la misma plataforma, arquitecturas, variante y configuración del compilador en ambos. Durante `bundle` no se compilan archivos fuente modificados o ausentes. Vuelve a ejecutar `build` si cambias los archivos fuente o seleccionas recursos que faltaban en el grafo guardado.

Cada ejecución de bundle vuelve a crear los paquetes seleccionados y conserva los resultados de los demás. No puedes combinar `--all-packages` con `--package`, ni `--package` con `--build-input` o `--build-input-file`.

Para comprobar qué recursos contiene cada paquete, agrega `--bundle-report-html bundle-report.html` al comando bundle. El informe también muestra el tamaño de los recursos compilados y el tamaño final de los archivos. Así puedes comprobar los recursos compartidos y comparar los preajustes de compresión. Para obtener información sobre la compilación, usa `--build-report-html` y `--build-report-json`.

::: sidenote
Los manifiestos de archivo sustituyen al flujo de empaquetado obsoleto basado en `liveupdate.settings`. Defold sigue admitiendo los antiguos formatos de salida ZIP y Folder. Como se ha eliminado la publicación integrada en Amazon S3, usa tus propias herramientas de despliegue para subir los paquetes generados.
:::

## Crear un paquete de episodios {#create-an-episode-pack}

En este ejemplo crearemos un archivo descargable para los episodios del 00 al 19. Guarda los archivos de cada episodio en su propia carpeta, de `/episodes/00/` a `/episodes/19/`, y usa proxies de colección para que el juego pueda cargar cada colección cuando su paquete esté disponible. Si quieres dividir los episodios en paquetes más pequeños o agregar contenido de temporada, usa las reglas de composición descritas arriba.

1. En <kbd>File ▸ New...</kbd>, elige **Archive Manifest**, escribe el nombre `content` y crea el manifiesto.

    ![Creación de content.archivemanifest](images/archive-manifest/episodes-create.png)

2. En *game.project*, asigna `/content.archivemanifest` a **Archive → Manifest**. Borra cualquier selección explícita en **Live update → Settings**, ya que las dos opciones son incompatibles. En el manifiesto, conserva el valor predeterminado de **Output Directory**, `build/packages`.

3. Selecciona `package1` en el panel Outline y cámbiale el nombre a `episodes_00_19`. Deja **Container Compression** en **Zip** y **File Compression** en `LZ4 hc9`.

4. Haz clic derecho en el paquete y elige **Add Rule**. Dale el nombre `episodes_00_19`, deja **Operation** en **Add** y **Target** en **Path**, y escribe `/episodes/[01][0-9]/.*` en **Path**.

    ![Regla Add Path que selecciona las carpetas de los episodios 00 a 19](images/archive-manifest/episodes-rule.png)

5. Selecciona el paquete para revisar los recursos compilados y sus dependencias en la vista **Packages**. Usa **Search resources in all packages** para comprobar qué paquetes contienen un recurso. Los recursos necesarios para el arranque también permanecen en Base.

6. Elige <kbd>Project ▸ Bundle ▸ ...</kbd> para tu plataforma. Activa **Publish Live Update content**, deja **Contentless bundle** desactivado, haz clic en **Create Bundle...** y elige una carpeta de salida para la aplicación.

    ![Creación del bundle con Publish Live Update content activado](images/archive-manifest/episodes-bundle.png)

Defold crea la aplicación con Base y escribe por separado `build/packages/episodes_00_19.zip`. Sube el archivo ZIP a tu servidor. El juego podrá descargarlo y montarlo antes de cargar un episodio del paquete.

Prueba estos pasos con el bundle de la aplicación. Al compilar y ejecutar el juego desde el editor, Defold incluye también el contenido de los paquetes.
