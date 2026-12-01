---
title: Desarrollo de Defold para la plataforma Android
brief: Este manual describe cómo crear y ejecutar aplicaciones Defold en dispositivos Android
---

# Desarrollo en Android {#android-development}

Los dispositivos Android te permiten ejecutar libremente tus propias apps en ellos. Es muy fácil crear una versión de tu juego y copiarla a un dispositivo Android. Este manual explica los pasos necesarios para crear un bundle de tu juego para Android. Durante el desarrollo, suele ser preferible ejecutar tu juego mediante la [app de desarrollo](/manuals/dev-app), ya que te permite recargar contenido y código en caliente directamente en tu dispositivo.

## Proceso de firmado de Android y Google Play {#android-and-google-play-signing-process}

Android requiere que todos los APK estén firmados digitalmente con un certificado antes de que se instalen en un dispositivo o se actualicen. Si usas Android App Bundles, solo necesitas firmar tu app bundle antes de subirlo a Play Console, y [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) se encarga del resto. Sin embargo, también puedes firmar manualmente tu app para subirla a Google Play, a otras tiendas de apps y para distribuirla fuera de cualquier tienda.

Cuando creas un bundle de aplicación Android desde el editor Defold o desde la [herramienta de línea de comando](/manuals/bob), puedes proporcionar un keystore (que contiene tu certificado y clave) y la contraseña del keystore, que se usarán al firmar tu aplicación. Si no lo haces, Defold genera un keystore de depuración y lo usa al firmar el bundle de la aplicación.

::: important
**Nunca** debes subir tu aplicación a Google Play si se firmó con un keystore de depuración. Usa siempre un keystore dedicado que hayas creado tú mismo.
:::

## Crear un keystore {#creating-a-keystore}

::: sidenote
Defold usa un keystore para el proceso de firmado de Android. [Hay más información disponible en esta publicación del foro](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084).
:::

Puedes crear un keystore [usando Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key) o desde una terminal/símbolo del sistema:

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

Esto creará un archivo keystore llamado `mykeystore.keystore` que contiene una clave y un certificado. El acceso a la clave y al certificado estará protegido por la contraseña `5Up3r_53cR3t`. La clave y el certificado serán válidos durante 25 años (9125 días). La clave y el certificado generados se identificarán con el alias `myAlias`.

::: important
Asegúrate de guardar el keystore y la contraseña asociada en un lugar seguro. Si firmas y subes tus aplicaciones a Google Play por tu cuenta y se pierde el keystore o la contraseña del keystore, no tendrás forma de actualizar la aplicación en Google Play. Puedes evitar esto usando Google Play App Signing y dejando que Google firme tus aplicaciones por ti.
:::


## Crear un bundle de aplicación Android {#creating-an-android-application-bundle}

El editor te permite crear fácilmente un bundle de aplicación independiente para tu juego. Antes de crear el bundle, puedes especificar qué iconos usar para la app, definir el código de versión, etc. en el [archivo de configuración del proyecto](/manuals/project-settings/#android) *game.project*.

Para crear el bundle, selecciona <kbd>Project ▸ Bundle... ▸ Android Application...</kbd> en el menú.

Si quieres que el editor cree automáticamente certificados de depuración aleatorios, deja vacíos los campos *Keystore* y *Keystore password*:

![Firmado de bundle Android](images/android/sign_bundle.png)

Si quieres firmar tu bundle con un keystore concreto, especifica *Keystore* y *Keystore password*. Se espera que *Keystore* tenga la extensión de archivo `.keystore`, mientras que se espera que la contraseña esté almacenada en un archivo de texto con la extensión `.txt`. También es posible especificar una *Key password* si la clave del keystore usa una contraseña distinta de la del propio keystore:

![Firmado de bundle Android](images/android/sign_bundle2.png)

Defold permite crear archivos APK y AAB. Selecciona APK o AAB en el menú desplegable *Bundle Format*.

Pulsa <kbd>Create Bundle</kbd> cuando hayas configurado las opciones del bundle de la aplicación. Luego se te pedirá que especifiques en qué lugar de tu computadora se creará el bundle.

![Archivo de paquete de aplicación Android](images/android/apk_file.png)

### Estimar el tamaño de descarga de Google Play {#estimating-the-google-play-download-size}

Google Play no entrega el archivo *`.aab`* a los jugadores. Genera APK optimizados para cada configuración de dispositivo, por lo que la descarga que recibe un jugador es menor que el archivo *`.aab`* o el *`.apk`* universal. Marca la casilla *Estimate download size* en el diálogo Bundle para obtener el tamaño estimado de descarga al crear el bundle. La estimación funciona tanto para el formato APK como para AAB.

![Estimar el tamaño de descarga](images/android/sign_bundle.png)

La estimación se muestra en la consola:

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

También se guarda como `download_size.json` en la carpeta de salida del bundle. El archivo contiene el tamaño mínimo y máximo de descarga en bytes entre todas las configuraciones de dispositivo, y el mismo rango para cada arquitectura de CPU:

```json
{
  "min" : 18208826,
  "max" : 25009450,
  "abis" : {
    "arm64-v8a" : { "min" : 25009448, "max" : 25009450 },
    "armeabi-v7a" : { "min" : 18208826, "max" : 18908828 }
  }
}
```

Al crear el bundle desde la línea de comando, pasa la ruta del archivo de reporte a [Bob](/manuals/bob) con `--download-size-report <path>`. Esto resulta útil para llevar un seguimiento del tamaño de descarga de tu juego a lo largo del tiempo en integración continua.

La estimación se calcula con [bundletool](https://developer.android.com/tools/bundletool) a partir de los APK que Google Play generaría desde tu bundle, firmados con el mismo keystore. Generarlos tarda aproximadamente lo mismo que crear el archivo *`.aab`*, por lo que la estimación está desactivada de forma predeterminada. Si la estimación falla, se muestra una advertencia y el bundle se crea como de costumbre, pero no se escribe ningún archivo de reporte.

:[Build Variants](../shared/build-variants.md)

### Instalar un bundle de aplicación Android {#installing-an-android-application-bundle}

#### Instalar un APK {#installing-an-apk}

Un archivo *`.apk`* se puede copiar a tu dispositivo con la herramienta `adb`, o a Google Play mediante la [consola para desarrolladores de Google Play](https://play.google.com/apps/publish/).

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### Instalar un APK usando el editor {#installing-an-apk-using-editor}

Puedes instalar y ejecutar un archivo *`.apk`* usando las casillas "Install on connected device" y "Launch installed app" del editor en el diálogo Bundle:

![Instalar y ejecutar APK](images/android/install_and_launch.png)

Para que esta funcionalidad funcione, necesitarás tener *ADB* instalado y *USB debugging* activado en el dispositivo conectado. Si el editor no puede detectar la ubicación de instalación de la herramienta de línea de comando ADB, tendrás que especificarla en [Preferences](/manuals/editor-preferences/#tools).

#### Instalar un AAB {#installing-an-aab}

Un archivo *.aab* se puede subir a Google Play mediante la [consola para desarrolladores de Google Play](https://play.google.com/apps/publish/). También es posible generar un archivo *`.apk`* a partir de un archivo *.aab* para instalarlo localmente usando [Android bundletool](https://developer.android.com/studio/command-line/bundletool).

## Trazas de rendimiento del sistema {#system-performance-traces}

Usa una build de depuración de Android para [grabar una traza del sistema con Perfetto](/manuals/profiling/#android-perfetto-system-traces) e inspeccionar la planificación de la CPU, los eventos gráficos y los datos de GPU disponibles.

## Recortes de pantalla {#display-cutouts}

`window.get_reserved_areas()` devuelve los rectángulos de los recortes de pantalla en Android 9 (nivel de API 28) y versiones posteriores. Usa `window.get_safe_area()` cuando necesites un rectángulo seguro para el layout. Consulta [Áreas reservadas de la pantalla](/manuals/porting-guidelines/#reserved-screen-areas) para conocer las unidades de las coordenadas, el comportamiento en plataformas no compatibles y cómo actualizar el layout cuando cambian las áreas notificadas.

## Reducir el código Java y los recursos de Android con R8 {#shrinking-java-code-with-r8}

R8 reduce el tamaño del código Java mediante eliminación de código no usado, optimización y ofuscación. Con Defold 1.14.0 o posterior y un servidor de build Extender compatible, también elimina recursos de Android no usados, como layouts, drawables y recursos sin procesar proporcionados por las extensiones y sus dependencias de Android. R8 no procesa los assets de Defold incluidos en el archivo del juego.

### Activar R8 {#enabling-r8}

Selecciona `/builtins/manifests/android/dmengine.keep` en **Android ▸ R8 Keep Rules** en *game.project*. Esto usa directamente las reglas predeterminadas de Defold:

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Asegúrate de que cada extensión con código Java proporcione un archivo `.keep` para las clases que necesita en runtime. Las reglas de las extensiones se combinan con las reglas del proyecto seleccionadas al compilar. Prueba una build de release en un dispositivo después de activar R8.

Dejar **R8 Keep Rules** vacío usa D8 sin eliminar código. Al activar R8 se usa el servicio de compilación de extensiones nativas, incluso en un proyecto sin extensiones nativas.

La reducción de recursos de Android se activa con el mismo ajuste **R8 Keep Rules**; no existe un ajuste independiente del proyecto para ello. Los SDK antiguos de Defold mantienen la reducción con R8 únicamente para el código.

### Agregar reglas a una extensión {#adding-rules-to-an-extension}

Las reglas de conservación de una extensión van en su directorio `manifests/android`, junto a `build.gradle`. Consulta [reglas de conservación de R8 para extensiones de Android](/manuals/extensions/#r8-keep-rules-for-android) para saber cómo agregar un archivo y conservar las clases Java de la extensión.

### Conservar recursos de Android {#keeping-android-resources}

Los recursos que se buscan dinámicamente por nombre pueden necesitar reglas explícitas de conservación. Los recursos de Android usan un archivo XML con `tools:keep`, separado de las reglas `.keep` para las clases Java. Por ejemplo, una extensión puede conservar un recurso sin procesar llamado `dynamic_data` agregando `/myextension/res/android/res/raw/com_example_myextension_keep.xml`:

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

Usa un nombre de archivo único para el archivo XML de conservación de cada extensión para evitar conflictos. El valor de `tools:keep` admite una lista de nombres de recursos separados por comas y comodines `*`. Consulta la [documentación de Android sobre reglas de conservación de recursos](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep) para obtener más información. Después de activar R8, prueba en una build de release las funcionalidades que cargan recursos dinámicamente.

### Conservar el mapa de ofuscación {#keeping-the-obfuscation-mapping}

Activa **Generate debug symbols** en el diálogo de bundle de Android, o pasa `--with-symbols` a Bob, para conservar el archivo `mapping.txt` de R8 cuando la build lo genere. Por ejemplo, desde el directorio del proyecto:

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

El mapa se guarda como `<binary-name>.apk.symbols/mapping.txt` junto al APK o AAB generado. Por ejemplo, con el título de proyecto `My Game`, el comando anterior genera `build/android/MyGame/MyGame.apk.symbols/mapping.txt`.

Guarda el archivo de mapa junto a la release exacta de la que procede. Permite relacionar los nombres Java ofuscados con los originales para interpretar trazas de pila; un mapa de otra build puede dar resultados incorrectos.

## Permisos {#permissions}

El motor Defold requiere varios permisos para que funcionen todas sus funcionalidades. Los permisos se definen en `AndroidManifest.xml`, especificado en el [archivo de configuración del proyecto](/manuals/project-settings/#android) *game.project*. Puedes leer más sobre los permisos de Android en [la documentación oficial](https://developer.android.com/guide/topics/permissions/overview). En el manifiesto predeterminado se solicitan los siguientes permisos:

### android.permission.INTERNET y android.permission.ACCESS_NETWORK_STATE (Nivel de protección: normal) {#androidpermissioninternet-and-androidpermissionaccess_network_state-protection-level-normal}
Permite que las aplicaciones abran *sockets de red* y accedan a información sobre redes. Estos permisos son necesarios para el acceso a internet. ([Documentación oficial de Android](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) y ([documentación oficial de Android](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)).

### android.permission.WAKE_LOCK (Nivel de protección: normal) {#androidpermissionwake_lock-protection-level-normal}
Permite usar PowerManager WakeLocks para evitar que el procesador entre en suspensión o que la pantalla se atenúe. Este permiso es necesario para evitar temporalmente que el dispositivo entre en suspensión mientras recibe una notificación push. ([Documentación oficial de Android](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK))


## Usar AndroidX {#using-androidx}
AndroidX es una mejora importante respecto a la Android Support Library original, que ya no se mantiene. Los paquetes AndroidX sustituyen por completo a la Support Library al ofrecer paridad de funcionalidades y nuevas bibliotecas. La mayoría de las extensiones Android en el [Asset Portal](/assets) son compatibles con AndroidX. Si no quieres usar AndroidX, puedes desactivarlo explícitamente en favor de la antigua Android Support Library marcando `Use Android Support Lib` en el [manifiesto de la aplicación](https://defold.com/manuals/app-manifest/).

![](images/android/enable_supportlibrary.png)

## FAQ
:[Android FAQ](../shared/android-faq.md)
