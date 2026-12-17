---
title: Physics in Defold
brief: Defold includes physics engines for 2D and 3D. They allow you to simulate Newtonian physics interactions between different types of collision objects.
---

# Physics

Defold simulates collisions and motion in 2D and 3D.

- **2D**
  - Box2D v2 (default)
  - Box2D v3
- **3D**
  - Bullet 3D (default)
  - [Box3D](#box3d)

Set **Physics → Type** in `game.project` to choose between 2D and 3D simulation. In the app manifest, use [Physics 2D](/manuals/app-manifest/#physics-2d) and [Physics 3D](/manuals/app-manifest/#physics-3d) to select the engines to include. Select **None** to exclude either type.

The `physics` module provides common operations such as listening for collision events and casting rays. For direct access to physics worlds and bodies, use `b2d` with Box2D, `bullet3d` with Bullet 3D, or `b3d` with Box3D.

The main concepts of the physics engines used in Defold are:

* **Collision objects** - A collision object is a component you use to give a game object physical behaviour. A collision object has physical properties like weight, friction and shape. [Learn how to create a collision object](/manuals/physics-objects).
* **Collision shapes** - A collision object can either use several primitive shapes or a single complex shape to define its spatial extension. [Learn how to add shapes to a collision object](/manuals/physics-shapes).
* **Collision groups** - All collision objects must belong to a predefined group and each collision object can specify a list of other groups it can collide with. [Learn how to use collision groups](/manuals/physics-groups).
* **Collision messages** - When two collision objects collide the physics engine send messages to the game objects the components belong to. [Learn more about collision messages](/manuals/physics-messages)

In addition to the collision objects themselves you can also define collision object **constraints**, more commonly known as **joints**, to connect two collision objects and limit or in other ways apply force and influence how they behave in the physics simulation. [Learn more about joints](/manuals/physics-joints).

You can also probe and read the physics world along a linear ray known as a **ray cast**. [Learn more about ray casts](/manuals/physics-ray-casts).


## Box3D

[Box3D](https://github.com/erincatto/box3d) uses the same collision object components, groups and masks, collision messages and events, and `physics.raycast()` API as Bullet.

### Enable Box3D

1. Open or create an [app manifest](/manuals/app-manifest) and set **Physics 3D** to **Box3D**.
2. In `game.project`, assign the manifest under **Native Extension → App Manifest** and set **Physics → Type** to **3D**.
3. Build or bundle the project to run it with the Box3D engine.

To tune the solver or enable background workers, see the [Box3D project settings](/manuals/project-settings/#box3d).

### Switching from Bullet

Box3D supports boxes, spheres, capsules, convex hulls and static triangle meshes. For moving objects that use a triangle mesh in Bullet, use a convex hull or a combination of primitive shapes. Keep a static mesh shape's local position and rotation at their defaults and place it using the game object's transform. [Read more about 3D collision shapes](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Recheck gameplay that depends on contact timing, bouncing or resting bodies after switching. You may need to retune collision object properties or solver settings. Box3D uses its own substep count. Projects that use `bullet3d.constraint` need Bullet for [Lua constraints](/manuals/physics-joints).

### Box3D Lua API

Use `b3d.get_world()` to access the calling script's collection world and `b3d.get_body()` to access the body owned by a collision object component. The `b3d.body` API reads and sets a body's transform, velocity and sleep state. Positions use game units, linear velocities use game units per second, and angular velocities use radians per second.

This script gives an enabled dynamic collision object with the component ID `collisionobject` an initial velocity on its first update.

```lua
function update(self, dt)
    if self.launched then
        return
    end

    local body = b3d.get_body("#collisionobject")
    b3d.body.set_linear_velocity(body, vmath.vector3(10, 0, 0))
    self.launched = true
end
```

Body handles expire when the component or its world is destroyed. Use `b3d.body.is_valid()` to check a cached body handle and `b3d.world.is_valid()` to check a cached world handle.

`b3d.body.set_transform()` changes the physics body's world pose immediately. At the next physics step, enabled kinematic bodies and triggers take their game object's transform. Enabled dynamic bodies also take their game object's transform when [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) is enabled.


## Units used by the physics engine simulation

The physics engine simulates Newtonian physics and it is designed to work well with meters, kilograms and seconds (MKS) units. Furthermore, the physics engine is tuned to work well with moving objects of a size in the 0.1 to 10 meters range (static objects can be larger) and by default the engine treats 1 unit (pixel) as 1 meter. This conversion between pixels and meters is convenient on a simulation level, but from a game creation perspective it isn't very useful. With default settings a collision shape with a size of 200 pixels would be treated as having a size of 200 meters which is well outside of the recommended range, at least for a moving object.

In general it is required that the physics simulation is scaled for it to work well with the typical size of objects in a game. The scale of the physics simulation can be changed in *game.project* via the [physics scale setting](/manuals/project-settings/#physics). Setting this value to for instance 0.02 would mean that 200 pixels would be treated as a 4 meters. Do note that the gravity (also changed in *game.project*) has to be increased to accommodate for the change in scale.


## Physics updates

It is recommended to update the physics engine at regular intervals to ensure a stable simulation (as opposed to updating at possibly irregular frame-rate dependent intervals). You can use a fixed update for physics by checking the [Use Fixed Timestep setting](/manuals/project-settings/#physics) of the Physics section in the *game.project* file. The update frequency is controlled by the [Fixed Update Frequency setting](/manuals/project-settings/#engine) of the Engine section in the *game.project* file. When using a fixed timestep for physics it is also recommended to use the `fixed_update(self, dt)` lifecycle function to interact with the collision objects of your game, for instance when applying forces to them.


## Caveats and common issues

Collection proxies
: Through collection proxies it is possible to load more than one top level collection, or *game world* into the engine. When doing so it is important to know that each top level collection is a separate physical world. Physics interactions ([collisions, triggers](/manuals/physics-messages) and [ray-casts](/manuals/physics-ray-casts)) only happen between objects belonging to the same world. So even if the collision objects from two worlds visually sits right on top of each other, there cannot be any physics interaction between them.

Collisions not detected
: If you have problems with collisions not being handled or detected properly then make sure to read up on [physics debugging in the Debugging manual](/manuals/debugging-game-logic/#debugging-problems-with-physics).
