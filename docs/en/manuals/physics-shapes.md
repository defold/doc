---
title: Collision shapes
brief: Collision objects can contain primitive shapes, hulls or triangle meshes, or use tilemap and convex shape resources.
---

# Collision shapes

A collision object can contain several embedded shapes. In 3D physics these can include hulls and triangle meshes from glTF or GLB files. You can also use a tilemap or a convex shape resource through the collision object's *Collision Shape* property.

Different collision shapes are available for 2D and 3D physics. You can configure the physics type in the `Physics` section of the `game.project` file using the `Type` setting (`2D`/`3D`):

![Physics settings](images/physics/physics_settings.png)


### Collision shapes

You add a shape by <kbd>right-clicking</kbd> the collision object and selecting <kbd>Add Shape</kbd>:

![Add a primitive shape when using 2D physics](images/physics/collision_shapes_2d.png)

The shapes when using 2D physics are:
- **Circle** (position, rotation and diameter)
![Circle shape](images/physics/circle.png)
- **Rectangle** (position, rotation and 2 dimensions (depth is ignored))
![Rectangle shape](images/physics/rectangle.png)

Similarly, when using 3D physics:

![Add a primitive shape when using 3D physics](images/physics/collision_shapes_3d.png)

The shapes when using 3D physics are:
- **Box** (position, rotation and 3 dimensions)
![Box shape](images/physics/box.png)
- **Capsule** (position, rotation, diameter and height)
![Capsule shape](images/physics/capsule.png)
- **Hull** (position, rotation, scene and mesh)
![Hull shape](images/physics/hull.png)
- **Mesh** (position, rotation, scene and mesh)
![Mesh shape](images/physics/mesh.png)
- **Sphere** (position, rotation and diameter)
![Sphere shape](images/physics/sphere.png)

### Complex shapes

Complex shapes can use tilemap geometry or convex hull data. Since Defold 1.13.2, 3D collision objects can also create hulls and triangle mesh shapes from meshes in glTF or GLB scenes.

## Hull and mesh shapes in 3D

Use a *Hull* shape for a convex approximation of a mesh, or a *Mesh* shape when collisions need to follow its triangles, including concave areas such as openings in level geometry.

1. Set **Physics → Type** to `3D` in *game.project*.
2. Right-click the collision object in the *Outline* and select <kbd>Add Shape ▸ Hull</kbd> or <kbd>Add Shape ▸ Mesh</kbd>.
3. Select the new shape and set its *Scene* property to a *.gltf* or *.glb* file.
4. Select a named mesh from the *Mesh* field. If it is missing from the list, name the mesh in your modeling tool and export the scene again.
5. Position and rotate the shape to align it with the game object's visible geometry. For a Box3D *Mesh* shape, keep the default local position and rotation and use the game object's transform for placement. Repeat these steps to add more shapes if needed.

The collision shape uses the mesh's local vertex positions. Bake any glTF node transforms you need for collision into the mesh geometry before exporting. Box3D requires the collision object's *Type* to be `Static` for *Mesh* shapes. Bullet also supports *Mesh* shapes on non-static collision objects.

Triangle mesh geometry is read-only through the runtime shape APIs. Edit the source mesh and rebuild to change its triangles. See [scaling collision shapes](#scaling-collision-shapes) for the game object's scale.

## Tilemap collision shape
Defold includes a feature allowing you to easily generate physics shapes for the tile source used by a tile map. The [Tilesource manual](/manuals/tilesource/#tile-source-collision-shapes) explains how to add collision groups to a tile source and assign tiles to collision groups ([example](/examples/tilemap/collisions/)).

To add collision to a tile map:

1. Add the tilemap to a game object by <kbd>right-clicking</kbd> the game object and selecting <kbd>Add Component File</kbd>. Select the tile map file.
2. Add a collision object component to the game object by <kbd>right-clicking</kbd> the game object and selecting <kbd>Add Component ▸ Collision Object</kbd>.
3. Instead of adding shapes to the component, set the *Collision Shape* property to the *tilemap* file.
4. Set up the collision object component *Properties* as usual.

![Tilesource collision](images/physics/collision_tilemap.png)

::: important
Note that the *Group* property is **not** used here since the collision groups are defined in the tile map's tile source.
:::

## Convex hull shape
In 3D physics you can create a hull directly from a mesh using the [editor workflow above](#hull-and-mesh-shapes-in-3d). The legacy `.convexshape` resource is also supported and can be created from points using an external editor:

1. Create convex hull shape file (file extension `.convexshape`) using an external editor.
2. Edit the file manually using a text editor or external tool (see below)
3. Instead of adding shapes to the collision object component, set the *Collision Shape* property to the *convex shape* file.

### File Format
The convex hull file format uses the same data format as all other Defold files, ie the protobuf text format. A convex hull shape defines the points of the hull. In 2D physics, the points should be provided in a counter clockwise order. An abstract point cloud is used in 3D physics mode. 2D example:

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

The above example defines the four corners of a rectangle:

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

## External tools

There are a number of different external tools that can be used to create collision shapes:

* The [Physics Editor](https://www.codeandweb.com/physicseditor/tutorials/how-to-create-physics-shapes-for-defold) from CodeAndWeb can be used to create game objects with sprites and matching collision shapes.
* [Defold Polygon Editor](https://rossgrams.itch.io/defold-polygon-editor) can be used to create convex hull shapes.
* [Physics Body Editor](https://selimanac.github.io/physics-body-editor/) can be used to create convex hull shapes.


# Scaling collision shapes

The collision object and its shapes inherit the scale of the game object. The [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) checkbox in the Physics section of *game.project* controls whether scale changes are applied at runtime.

Box3D supports nonuniform scale for boxes and hulls. Box3D spheres and capsules use the smallest axis of the game object's world scale for uniform scaling. The Box2D and Bullet backends use uniform scaling, with the smallest scale value used for nonuniform game object scales.

# Resizing collision shapes
Primitive shapes can be resized at runtime using `physics.set_shape()`. This function does not replace hull vertices or triangle mesh geometry. Example:

```lua
-- set capsule shape data
local capsule_data = {
  type = physics.SHAPE_TYPE_CAPSULE,
  diameter = 10,
  height = 20,
}
physics.set_shape("#collisionobject", "my_capsule_shape", capsule_data)

-- set sphere shape data
local sphere_data = {
  type = physics.SHAPE_TYPE_SPHERE,
  diameter = 10,
}
physics.set_shape("#collisionobject", "my_sphere_shape", sphere_data)

-- set box shape data
local box_data = {
  type = physics.SHAPE_TYPE_BOX,
  dimensions = vmath.vector3(10, 10, 5),
}
physics.set_shape("#collisionobject", "my_box_shape", box_data)
```

::: sidenote
A shape of the correct type with the specified id must already exist on the collision object.
:::

# Rotating collision shapes

## Rotating collision shapes in 3D physics
Collision shapes in 3D physics can be rotated around all axis.


## Rotating collision shapes in 2D physics
Collision shapes in 2D physics can only be rotated around the z-axis. Rotation around the x or y axis will yield incorrect results and should be avoided, even when rotating 180 degrees to essentially flip the shape along the x or y axis. To flip a physics shape it is recommended to use [`physics.set_hlip(url, flip)`](/ref/physics/?#physics.set_hflip:url-flip) and [`physics.set_vlip(url, flip)`](/ref/physics/?#physics.set_vflip:url-flip).


# Debugging
You can [enable Physics debugging](/manuals/debugging-game-logic/#debugging-problems-with-physics) to inspect collision shapes at runtime. Box3D draws the bounds of each shape.
