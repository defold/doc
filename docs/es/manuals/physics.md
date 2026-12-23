---
title: Física en Defold
brief: Defold incluye motores de física para 2D y 3D. Permiten simular interacciones de física newtoniana entre diferentes tipos de objetos de colisión.
---

# Física

Los motores de física de Defold detectan superposiciones entre objetos de colisión y simulan cómo responden los objetos dinámicos a la gravedad, las fuerzas y las colisiones. Usa la física 2D para interacciones en el plano XY y la física 3D para interacciones que también dependen de la profundidad.

Defold admite los siguientes motores.

- **2D**
  - Box2D v2 (predeterminado)
  - Box2D v3
- **3D**
  - Bullet 3D (predeterminado)
  - [Box3D](#box3d)

Abre `game.project` en el editor Defold y busca la sección **Physics**. Establece **Type** en **2D** o **3D**.

En el manifiesto de la aplicación, usa [Physics 2D](/manuals/app-manifest/#physics-2d) y [Physics 3D](/manuals/app-manifest/#physics-3d) para seleccionar los motores que quieres incluir. Selecciona **None** para excluir cualquiera de los dos tipos de simulación.

El módulo `physics` ofrece operaciones comunes, como escuchar eventos de colisión y lanzar rayos. Para acceder directamente a los mundos y cuerpos físicos, usa `b2d` con Box2D, `bullet3d` con Bullet 3D o `b3d` con Box3D.

Los conceptos principales de los motores de física usados en Defold son:

* **Objetos de colisión** - Un objeto de colisión es un componente que usas para dar comportamiento físico a un objeto de juego. Un objeto de colisión tiene propiedades físicas como peso, fricción y forma. [Aprende cómo crear un objeto de colisión](/manuals/physics-objects).
* **Formas de colisión** - Un objeto de colisión puede usar varias formas primitivas o una sola forma compleja para definir su extensión espacial. [Aprende cómo agregar formas a un objeto de colisión](/manuals/physics-shapes).
* **Grupos de colisión** - Todos los objetos de colisión deben pertenecer a un grupo predefinido, y cada objeto de colisión puede especificar una lista de otros grupos con los que puede colisionar. [Aprende cómo usar grupos de colisión](/manuals/physics-groups).
* **Mensajes de colisión** - Cuando dos objetos de colisión colisionan, el motor de física envía mensajes a los objetos de juego a los que pertenecen los componentes. [Aprende más sobre los mensajes de colisión](/manuals/physics-messages)

También puedes definir **restricciones** (constraints), más conocidas como **articulaciones** (joints), para conectar dos objetos de colisión. Puedes limitar o aplicar fuerzas entre ellos para influir en su comportamiento en la simulación física. [Aprende más sobre las articulaciones](/manuals/physics-joints).

También puedes sondear y leer el mundo de física a lo largo de un rayo lineal conocido como **ray cast**. [Aprende más sobre ray casts](/manuals/physics-ray-casts).


## Box3D {#box3d}

[Box3D](https://github.com/erincatto/box3d) usa los mismos componentes de objetos de colisión, grupos y máscaras, mensajes y eventos de colisión y la misma API `physics.raycast()` que Bullet.

### Activar Box3D {#enable-box3d}

1. Abre o crea un [manifiesto de la aplicación](/manuals/app-manifest) y establece **Physics 3D** en **Box3D**.
2. En `game.project`, asigna el manifiesto en **Native Extension → App Manifest** y establece **Physics → Type** en **3D**.
3. Compila o empaqueta el proyecto para ejecutarlo con el motor Box3D.

Para ajustar el solver o activar hilos de trabajo en segundo plano, consulta los [ajustes de Box3D en la configuración del proyecto](/manuals/project-settings/#box3d).

### Migrar desde Bullet {#switching-from-bullet}

Box3D admite cajas, esferas, cápsulas, envolventes convexas y mallas de triángulos estáticas. Para objetos en movimiento que usaban una malla de triángulos en Bullet, usa una envolvente convexa o una combinación de formas primitivas. Conserva la posición y la rotación locales predeterminadas de las formas de malla estática y colócalas mediante la transformación del objeto de juego. [Consulta más información sobre las formas de colisión 3D](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Después de migrar, vuelve a probar las mecánicas del juego que dependan del momento en que se producen los contactos, de los rebotes o de los cuerpos en reposo. Puede que tengas que reajustar las propiedades de los objetos de colisión o la configuración del solver. Box3D usa su propio número de subpasos. La [API `bullet3d.constraint`](/manuals/physics-joints) es específica de Bullet.

## Unidades usadas por la simulación del motor de física

El motor de física simula física newtoniana y está diseñado para funcionar bien con unidades de metros, kilogramos y segundos (MKS). Además, el motor de física está ajustado para funcionar bien con objetos en movimiento de un tamaño en el rango de 0.1 a 10 metros (los objetos estáticos pueden ser más grandes) y, por defecto, el motor trata 1 unidad (píxel) como 1 metro. Esta conversión entre píxeles y metros es conveniente a nivel de simulación, pero desde la perspectiva de creación de juegos no es muy útil. Con la configuración por defecto, una forma de colisión con un tamaño de 200 píxeles se trataría como si tuviera un tamaño de 200 metros, lo cual está muy fuera del rango recomendado, al menos para un objeto en movimiento.

En general, es necesario escalar la simulación de física para que funcione bien con el tamaño típico de los objetos en un juego. La escala de la simulación de física se puede cambiar en *game.project* mediante la [configuración de escala de física](/manuals/project-settings/#physics). Establecer este valor, por ejemplo, en 0.02 significaría que 200 píxeles se tratarían como 4 metros. Ten en cuenta que la gravedad (que también se cambia en *game.project*) debe aumentarse para adaptarse al cambio de escala.


## Actualizaciones de física {#physics-updates}

Se recomienda actualizar el motor de física a intervalos regulares para asegurar una simulación estable (en lugar de actualizarlo a intervalos posiblemente irregulares y dependientes de la tasa de fotogramas). Puedes usar una actualización fija para física marcando la [configuración Use Fixed Timestep](/manuals/project-settings/#physics) de la sección Physics en el archivo *game.project*. La frecuencia de actualización se controla mediante la [configuración Fixed Update Frequency](/manuals/project-settings/#engine) de la sección Engine en el archivo *game.project*. Al usar un timestep fijo para física, también se recomienda usar la función de ciclo de vida `fixed_update(self, dt)` para interactuar con los objetos de colisión de tu juego, por ejemplo al aplicarles fuerzas.


### Hilos de trabajo de Box2D {#box2d-worker-threads}

Si seleccionas **Box2D Version 3** en el manifiesto de la aplicación, puedes repartir los cálculos de física entre varios núcleos de la CPU con el ajuste **Box2D → Worker Count** de *game.project*. Este ejemplo configura tres hilos de trabajo.

```ini
[box2d]
worker_count = 3
```

El valor predeterminado es `0`. En ese caso, Defold ejecuta la simulación en el hilo que la invoca. Si eliges un valor entre 1 y 31, Defold crea ese número de hilos en segundo plano por cada mundo de físicas. El hilo principal también participa en los cálculos. Así, cada colección de nivel superior tiene su propio mundo de físicas y su propio grupo de hilos. Este ajuste solo se aplica a Box2D 3. La implementación heredada de Box2D y Bullet no usan estos hilos.

Defold completa cada paso de física antes de continuar con la lógica del juego. Los scripts, las actualizaciones de las transformaciones y la entrega de eventos siguen ejecutándose en el hilo principal.
Al añadir hilos de trabajo se mantienen la frecuencia de actualización de la física y el comportamiento de las consultas síncronas. Si un fotograma requiere varios pasos fijos de física, Defold entrega los eventos de cada paso en un lote justo al terminar ese paso y antes de iniciar el siguiente.
Si registras un listener con [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener), los hilos de trabajo también pueden recopilar datos de contacto en segundo plano antes de que Defold entregue el lote a Lua.

En las builds de Windows, Linux, macOS, Android e iOS que admiten hilos, Defold usa los mecanismos de planificación nativos del sistema operativo. En plataformas sin este soporte, el motor registra una advertencia y ejecuta la simulación en el hilo que la invoca. Mide el rendimiento de tu juego con los hilos de trabajo activados y desactivados. Si hay pocos objetos físicos, la simulación puede ser más lenta con los hilos activados debido al tiempo que el motor dedica a gestionarlos y a planificar su ejecución.


## Advertencias y problemas comunes

Proxies de colección
: A través de proxies de colección es posible cargar más de una colección de nivel superior, o *mundo de juego*, en el motor. Al hacerlo, es importante saber que cada colección de nivel superior es un mundo físico separado. Las interacciones de física ([colisiones, triggers](/manuals/physics-messages) y [ray-casts](/manuals/physics-ray-casts)) solo ocurren entre objetos que pertenecen al mismo mundo. Por lo tanto, aunque los objetos de colisión de dos mundos visualmente estén justo uno encima del otro, no puede haber ninguna interacción de física entre ellos.

Colisiones no detectadas
: Si tienes problemas con colisiones que no se manejan o detectan correctamente, asegúrate de leer sobre la [depuración de física en el manual de depuración](/manuals/debugging-game-logic/#debugging-problems-with-physics).
