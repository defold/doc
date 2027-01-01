---
title: Your first 3D scene in Defold
brief: Import a glTF model, add a perspective camera and run a 3D scene with Defold's default renderer.
---

# 3D graphics

In this guide you'll put a red cube in the middle of the game window and turn it so you can see two faces. All you need is a model and a camera. The default render script handles the projection and depth testing.

## Add a model

1. [Create a project](/manuals/project-setup/#creating-a-new-project) with the *Empty Project* template and open *main/main.collection*.
2. Download [Box.glb](https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/Box/glTF-Binary/Box.glb) from the [Khronos glTF sample collection](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/Box). Drag it into the *Assets* pane. This cube is one unit wide and centered at the origin.
3. In the *Outline*, right-click the collection and select <kbd>Add Game Object</kbd>. Set its *Id* to `box` and leave its position at `(0, 0, 0)`.
4. Right-click `box` and select <kbd>Add Component ▸ Model</kbd>. Set *Scene* to *Box.glb*. Choose <kbd>Auto Fill</kbd> to use the cube's red material. Leave *Mesh* empty to use the whole scene.
5. Select the `box` game object and set *Rotation* on the Y axis to `30` degrees.

## Frame the cube

1. Add a second game object to the collection. Name it `view`, set *Position* to `(0, 0, 3)` and leave its rotation at zero. A camera with this orientation looks down the negative Z axis, towards the cube.
2. Right-click `view` and select <kbd>Add Component ▸ Camera</kbd>. Leave *Orthographic Projection* unchecked and enable *Auto Aspect Ratio*. Set *FOV* to `0.7854` radians (45 degrees), *Near Z* to `0.1` and *Far Z* to `100`.
3. Save the collection and select <kbd>Project ▸ Build</kbd>. You should see the cube in the center of the window. Change the camera game object's Z position from `3` to `5` and build again. The cube should look smaller.

If the window is empty, check the camera's position and rotation in the *Outline*. Moving the editor's scene view does not move the [camera](/manuals/camera) that the game uses.

## Next steps

* [Import your own model](/manuals/importing-models) and choose which meshes to display with the [Model component](/manuals/model).
* [Play an animation](/manuals/model-animation) on a model with a skeleton and animation clips.
* Run the [first-person 3D camera example](/examples/movement/3d_fps/) to see how to move the camera with the keyboard and mouse.
