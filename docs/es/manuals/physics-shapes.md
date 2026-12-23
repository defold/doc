---
title: Formas de colisión
brief: Los objetos de colisión pueden contener formas primitivas, envolventes convexas o mallas de triángulos, o usar recursos tilemap y de formas convexas.
---

# Formas de colisión {#collision-shapes}

Un objeto de colisión puede contener varias formas integradas. En físicas 3D, estas pueden incluir envolventes convexas y mallas de triángulos de archivos glTF o GLB. También puedes usar un recurso tilemap o de forma convexa mediante la propiedad *Collision Shape* del objeto de colisión.

Hay distintas formas de colisión para físicas 2D y 3D. Configura el tipo de física en `Physics` de `game.project` mediante `Type` (`2D`/`3D`):

![Configuración de físicas](images/physics/physics_settings.png)

### Formas de colisión {#collision-shapes-list}

Para añadir una forma, haz <kbd>clic derecho</kbd> en el objeto de colisión y selecciona <kbd>Add Shape</kbd>.

![Añadir una forma primitiva con la física 2D activada](images/physics/collision_shapes_2d.png)

Formas para físicas 2D:

- **Circle** (posición, rotación, diámetro)

![Forma de colisión circular](images/physics/circle.png)

- **Rectangle** (posición, rotación, 2 dimensiones, se ignora la profundidad)

![Forma de colisión rectangular](images/physics/rectangle.png)

En la física 3D, las formas se añaden del mismo modo.

![Añadir una forma primitiva con la física 3D activada](images/physics/collision_shapes_3d.png)

Formas para físicas 3D:

- **Box** (posición, rotación, 3 dimensiones)

![Forma de colisión de caja](images/physics/box.png)

- **Capsule** (posición, rotación, diámetro, altura)

![Forma de colisión de cápsula](images/physics/capsule.png)

- **Hull** (posición, rotación, escena, malla)

![Forma de colisión de envolvente convexa](images/physics/hull.png)

- **Mesh** (posición, rotación, escena, malla)

![Forma de colisión de malla triangular](images/physics/mesh.png)

- **Sphere** (posición, rotación, diámetro)

![Forma de colisión esférica](images/physics/sphere.png)

### Formas complejas {#complex-shapes}
Las formas complejas pueden usar geometría de tilemap o datos de una envolvente convexa. Desde Defold 1.13.2, los objetos de colisión 3D también pueden crear envolventes convexas y formas de malla de triángulos a partir de mallas de escenas glTF o GLB.

## Formas Hull y Mesh en 3D {#hull-and-mesh-shapes-in-3d}

Usa una forma *Hull* para obtener una aproximación convexa de una malla, o una forma *Mesh* cuando las colisiones deban seguir sus triángulos, incluidas áreas cóncavas como aberturas en la geometría de un nivel.

1. Define **Physics ▸ Type** como `3D` en *game.project*.
2. Haz click derecho en el objeto de colisión en *Outline* y selecciona <kbd>Add Shape ▸ Hull</kbd> o <kbd>Add Shape ▸ Mesh</kbd>.
3. Selecciona la nueva forma y define su propiedad *Scene* con un archivo *.gltf* o *.glb*.
4. Selecciona una malla con nombre en el campo *Mesh*. Si no aparece en la lista, asigna un nombre a la malla en tu herramienta de modelado y vuelve a exportar la escena.
5. Posiciona y rota la forma para alinearla con la geometría visible del objeto de juego. Si la forma es *Mesh* y usas Box3D, conserva la posición y la rotación locales predeterminadas y colócala mediante la transformación del objeto de juego. Repite estos pasos para agregar más formas si es necesario.

La forma de colisión usa las posiciones locales de los vértices de la malla. Aplica directamente a la geometría de la malla las transformaciones de los nodos glTF que necesites para la colisión antes de exportar. En Box3D, las formas *Mesh* requieren que la propiedad *Type* del objeto de colisión sea `Static`. Bullet también admite formas *Mesh* en objetos de colisión que no son estáticos.

La geometría de mallas de triángulos es de solo lectura a través de las APIs de formas en runtime. Edita la malla de origen y vuelve a compilar para cambiar sus triángulos. Consulta [escalar formas de colisión](#scaling-collision-shapes) para conocer la escala del objeto de juego.

## Forma de colisión de tilemap {#tilemap-collision-shape}
Defold incluye una funcionalidad que te permite generar fácilmente formas físicas para el tile source usado por un tile map. El [manual de Tilesource](/manuals/tilesource/#tile-source-collision-shapes) explica cómo agregar grupos de colisión a un tile source y asignar tiles a grupos de colisión ([ejemplo](/examples/tilemap/collisions/)).

Para agregar colisión a un tile map:

1. Agrega el tilemap a un objeto de juego haciendo <kbd>click derecho</kbd> en el objeto de juego y seleccionando <kbd>Add Component File</kbd>. Selecciona el archivo de tile map.
2. Agrega un componente de objeto de colisión al objeto de juego haciendo <kbd>click derecho</kbd> en el objeto de juego y seleccionando <kbd>Add Component ▸ Collision Object</kbd>.
3. En lugar de agregar formas al componente, define la propiedad *Collision Shape* con el archivo *tilemap*.
4. Configura las *Properties* del componente de objeto de colisión como de costumbre.

![Colisión de tilesource](images/physics/collision_tilemap.png)

::: important
Ten en cuenta que la propiedad *Group* **no** se usa aquí, ya que los grupos de colisión se definen en el tile source del tile map.
:::

## Forma de envolvente convexa {#convex-hull-shape}
En físicas 3D puedes crear una envolvente convexa directamente a partir de una malla mediante el [procedimiento del editor descrito arriba](#hull-and-mesh-shapes-in-3d). El recurso heredado `.convexshape` también es compatible y se puede crear a partir de puntos usando un editor externo:

1. Crea un archivo de forma de envolvente convexa (extensión de archivo `.convexshape`) usando un editor externo.
2. Edita el archivo manualmente con un editor de texto o una herramienta externa (ver abajo).
3. En lugar de agregar formas al componente de objeto de colisión, define la propiedad *Collision Shape* con el archivo *convex shape*.

### Formato de archivo {#file-format}
El formato de archivo de envolvente convexa usa el mismo formato de datos que todos los demás archivos de Defold, es decir, el formato de texto protobuf. Una forma de envolvente convexa define los puntos de la envolvente. En físicas 2D, los puntos deben proporcionarse en sentido antihorario. En el modo de físicas 3D se usa una nube de puntos abstracta. Ejemplo 2D:

```
shape_type: TYPE_HULL
data: 200.000
data: 100.000
data: 0.0
data: 400.000
data: 100.000
data: 0.0
data: 400.000
data: 300.000
data: 0.0
data: 200.000
data: 300.000
data: 0.0
```

El ejemplo anterior define las cuatro esquinas de un rectángulo:

```
 200x300   400x300
    4---------3
    |         |
    |         |
    |         |
    |         |
    1---------2
 200x100   400x100
```

## Herramientas externas {#external-tools}

Hay varias herramientas externas distintas que se pueden usar para crear formas de colisión:

* [Physics Editor](https://www.codeandweb.com/physicseditor/tutorials/how-to-create-physics-shapes-for-defold), de CodeAndWeb, se puede usar para crear objetos de juego con sprites y formas de colisión coincidentes.
* [Defold Polygon Editor](https://rossgrams.itch.io/defold-polygon-editor) se puede usar para crear formas de envolvente convexa.
* [Physics Body Editor](https://selimanac.github.io/physics-body-editor/) se puede usar para crear formas de envolvente convexa.


# Escalar formas de colisión {#scaling-collision-shapes}

El objeto de colisión y sus formas heredan la escala del objeto de juego. La casilla [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) de la sección Physics de *game.project* controla si los cambios de escala se aplican en tiempo de ejecución.

Box3D admite el escalado no uniforme de cajas y envolventes convexas. En Box3D, las esferas y cápsulas se escalan uniformemente según el menor valor entre los ejes de la escala del objeto de juego en el espacio del mundo. Los backends Box2D y Bullet aplican un escalado uniforme y usan el menor valor de escala cuando la escala del objeto de juego no es uniforme.

# Redimensionar formas de colisión {#resizing-collision-shapes}
Las formas primitivas se pueden redimensionar en tiempo de ejecución usando `physics.set_shape()`. Esta función no reemplaza los vértices de las envolventes convexas ni la geometría de mallas de triángulos. Ejemplo:

```lua
-- definir datos de la forma de cápsula
local capsule_data = {
  type = physics.SHAPE_TYPE_CAPSULE,
  diameter = 10,
  height = 20,
}
physics.set_shape("#collisionobject", "my_capsule_shape", capsule_data)

-- definir datos de la forma de esfera
local sphere_data = {
  type = physics.SHAPE_TYPE_SPHERE,
  diameter = 10,
}
physics.set_shape("#collisionobject", "my_sphere_shape", sphere_data)

-- definir datos de la forma de caja
local box_data = {
  type = physics.SHAPE_TYPE_BOX,
  dimensions = vmath.vector3(10, 10, 5),
}
physics.set_shape("#collisionobject", "my_box_shape", box_data)
```

::: sidenote
Ya debe existir una forma del tipo correcto con el id especificado en el objeto de colisión.
:::

# Rotar formas de colisión {#rotating-collision-shapes}

## Rotar formas de colisión en físicas 3D {#rotating-collision-shapes-in-3d-physics}
Las formas de colisión en físicas 3D se pueden rotar alrededor de todos los ejes.


## Rotar formas de colisión en físicas 2D {#rotating-collision-shapes-in-2d-physics}
Las formas de colisión en físicas 2D solo se pueden rotar alrededor del eje z. La rotación alrededor del eje x o y dará resultados incorrectos y debe evitarse, incluso al rotar 180 grados para básicamente voltear la forma a lo largo del eje x o y. Para voltear una forma física, se recomienda usar [`physics.set_hlip(url, flip)`](/ref/physics/?#physics.set_hflip:url-flip) y [`physics.set_vlip(url, flip)`](/ref/physics/?#physics.set_vflip:url-flip).


# Depuración {#debugging}
Puedes [activar la depuración de físicas](/manuals/debugging-game-logic/#debugging-problems-with-physics) para ver las formas de colisión en tiempo de ejecución.
