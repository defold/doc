---
title: 3D models in Defold
brief: This manual describes how to bring 3D models, skeletons and animations into your game.
---

# Model component

Defold is at its core a 3D engine. Even when you work with 2D material only all rendering is done in 3D, but orthographically projected onto the screen. Defold allows you to utilize full 3D content by including 3D assets, or _Models_ into your collections. You can build games in strictly 3D with only 3D assets, or you can mix 3D and 2D content as you wish.

For a first project, [build a 3D scene with a cube and a camera](/manuals/3dgraphics). To use your own assets, see [Importing 3D models](/manuals/importing-models).

## Creating a model component

Model components are created just like any other game object component. You can do it two ways:

- Create a *Model file* by <kbd>right-clicking</kbd> a location in the *Assets* browser and select <kbd>New... ▸ Model</kbd>.
- Create the component embedded directly into a game object by <kbd>right-clicking</kbd> a game object in the *Outline* view and selecting <kbd>Add Component ▸ Model</kbd>.

![Model in game object](images/model/model_gltf.png)

With the model created you need to specify a number of properties:

### Model properties

Apart from the properties *Id*, *Position* and *Rotation* the following component specific properties exist:

*Scene*
: The glTF *.gltf* or *.glb* file that contains the model's geometry. If the file contains morph targets, they are imported together with the scene. This property was previously named *Mesh*.

*Mesh*
: An optional named mesh from the selected *Scene*. Leave this field empty to render the whole scene with its imported transforms. Select a mesh to render that mesh once in its local coordinates, without the glTF node transforms. Position, rotate and scale the model component or its game object to place the selected mesh.

*Create GO Bones*
: Check this to create a game object for every bone of the model. You can use the game objects to attach other game objects such as weapons to hand bones and so on. 

*Skeleton*
: This property should refer to the glTF *.gltf* or *.glb* file that contains the skeleton to use for animation. Note that Defold requires a single root bone in your hierarchy.

*Animations*
: Set this to the *Animation Set File* that contains the animations you want to use on the model.

*Default Animation*
: This is the animation (from the animation set) that will be automatically played on the model.

In addition to the properties above there will also be a field to assign a material for every mesh of the model:

*Material*
: Set this property to a material suitable for the model. Use a built-in `gltf` material for physically based rendering of glTF material properties, a built-in `model` material for general model shading, or your own custom material. See the [material variants below](#material) and the [PBR manual](/manuals/physically-based-rendering/#built-in-pbr-materials).

Depending on the material there will be one or more texture properties:

*Texture*
: Select a standalone texture or an embedded image from a glTF or GLB file in the *Assets* pane. Standalone Radiance `.hdr` images can be assigned here. See [HDR source textures](/manuals/texture-profiles/#hdr-source-textures) for preview behavior and compatible profiles.

Selecting a glTF or GLB *Scene*, or changing its *Mesh* selection, can offer to fill the material and texture bindings. <kbd>Auto Fill</kbd> replaces existing bindings with those from the source; <kbd>Keep Current</kbd> preserves your bindings while applying the new scene or mesh selection. See the [model import workflow](/manuals/importing-models/#using-a-model).

Defold prepares model geometry at build time. Models with identical compiled geometry can share geometry buffers while retaining their own transforms, material bindings, and mesh selection.


## Editor manipulation

With the model component in place you are free to edit and manipulate the component and/or the encapsulating game object with the regular *Scene Editor* tools to move, rotate and scale the model to your liking.

## Runtime manipulation

You can manipulate models in runtime through a number of different functions and properties (refer to the [API docs for usage](/ref/model/)).

![Wiggler ingame](images/model/runtime.png)

### Runtime animation

Defold provides powerful support for controlling animation in runtime. More in the [model animation manual](/manuals/model-animation):

```lua
local play_properties = { blend_duration = 0.1 }
model.play_anim("#model", "jump", go.PLAYBACK_ONCE_FORWARD, play_properties)
```

Models can play multiple skeletal animations at the same time using animation layers. For example, play a running animation on the base layer and a waving animation on a layer masked to the upper body. Create a definition with [`model.animation_layer()`](/ref/model#model.animation_layer) and pass its handle in the `layer` option to `model.play_anim()`. See [Playing multiple animations](/manuals/model-animation#playing-multiple-animations) for a complete example, bone masks, blending and layer cleanup.

The animation playback cursor can be animated either by hand or through the property animation system:

```lua
-- set the run animation
model.play_anim("#model", "run", go.PLAYBACK_NONE)
-- animate the cursor
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_LINEAR, 10)
```

Models can also use glTF morph target animations. Morph target weights are animated with `model.play_anim()` like other model animations, and can be read or overridden at runtime using [`model.get_blend_weights()`](/ref/model#model.get_blend_weights) and [`model.set_blend_weights()`](/ref/model#model.set_blend_weights). See the [morph targets section](/manuals/model-animation#morph-targets) in the model animation manual for details.

### Changing properties

A model also has a number of different properties that can be manipulated using `go.get()` and `go.set()`:

`animation`
: The current model animation (`hash`) (READ ONLY). You change animation using `model.play_anim()` (see above).

`cursor`
: The normalized animation cursor (`number`).

`material`
: The model material (`hash`). You can change this using a material resource property and `go.set()`. Refer to the [API reference for an example](/ref/model/#material).

`playback_rate`
: The animation playback rate (`number`).

`textureN`
: The model textures where N is 0-15 (`hash`). You can read these properties with `go.get()` and change them using a texture resource property and `go.set()`. Defold supports at most 16 textures per draw, but the number usable by a shader may be lower on graphics adapters with a smaller texture-sampler limit.

The `animation`, `cursor` and `playback_rate` properties address the base animation by default. To access an additional layer, use its name hash as the `key`:

```lua
local cursor = go.get("#model", "cursor", { key = hash("upper_body") })
go.set("#model", "playback_rate", 0.5, { key = hash("upper_body") })
```

The layer must be attached to this model. This includes layers started with `go.PLAYBACK_NONE`, whose properties remain accessible even though playback does not advance automatically. Property access uses the layer name rather than the handle returned by `model.animation_layer()`. See [Reading and changing layer playback](/manuals/model-animation#reading-and-changing-layer-playback).


## Material

3D software commonly allows you to set properties on your object vertices, like coloring and texturing. This information goes into the glTF *.gltf* or *.glb* file that you export from your 3D software. Depending on the requirements of your game you will have to select and/or create appropriate and _performant_ materials for your objects. A material combines _shader programs_ with a set of parameters for rendering of the object.

The following built-in materials are available in `/builtins/materials/`:

| Model type | General model shading | glTF PBR shading |
|---|---|---|
| Static, non-instanced | `model.material` | `gltf.material` |
| Static, instanced | `model_instanced.material` | `gltf_instanced.material` |
| Skinned (animated), non-instanced | `model_skinned.material` | `gltf_skinned.material` |
| Skinned (animated), instanced | `model_skinned_instanced.material` | `gltf_skinned_instanced.material` |

The `gltf` materials provide built-in metallic/roughness lighting using the imported glTF material data. See the [PBR manual](/manuals/physically-based-rendering/#built-in-pbr-materials) for texture bindings, lights and custom shaders.

All of these built-in materials use local vertex space. For skinned models, local vertex space allows the vertex shader to perform skinning on the GPU using a bone-matrix texture; local vertex space is also required for model instancing. A custom material intended for GPU-skinned or instanced models should therefore use the *Local* vertex-space setting.

The bone-matrix cache uses an `RGBA32F` texture. If the active graphics adapter does not support that texture format, Defold cannot create an animated Model component that uses a local-space material. On OpenGL ES 2.0 and WebGL 1.0, support therefore depends on the adapter's floating-point texture extension. For compatibility with an adapter that lacks it, use a custom world-space material, which uses CPU skinning and cannot use model instancing. The cache dimensions can be adjusted with the [Model project settings](/manuals/project-settings/#model).

If you need to create custom materials for your models, see the [Material documentation](/manuals/material) for information. The [Shader manual](/manuals/shader) contains information on how shader programs work.


### Material constants

{% include shared/material-constants.md component='model' variable='tint' %}

`tint`
: The color tint of the model (`vector4`). The `vector4` is used to represent the tint with x, y, z, and w corresponding to the red, green, blue and alpha tint.


## Rendering

The default render script draws materials with the `model` tag, including the built-in model and glTF materials. To render them in a custom render script, create a matching predicate and draw it with a view and projection suitable for your scene. For instance:

  ```lua

  function init(self)
    self.model_pred = render.predicate({"model"})
    ...
  end

  function update()
    ...
    render.set_depth_mask(true)
    render.enable_state(graphics.STATE_DEPTH_TEST)
    render.set_projection(stretch_projection(-1000, 1000))  -- orthographic
    render.draw(self.model_pred)
    render.set_depth_mask(false)
    ...
  end
  ```

See the [Render documentation](/manuals/render) for details on how render scripts work.
