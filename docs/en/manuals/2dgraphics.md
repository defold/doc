---
title: Your first 2D sprite in Defold
brief: Add a PNG to an atlas and display it with a Sprite component.
---

# 2D Graphics

To draw a single image, put it in an atlas and tell a sprite which image to show. The same atlas can hold the frames of an animation.

1. [Create a project](/manuals/project-setup/#creating-a-new-project) with the *Empty Project* template. Drag a small PNG into the *Assets* pane.
2. Right-click a folder in *Assets* and choose <kbd>New... ▸ Atlas</kbd>. Give the atlas a name, drag the PNG into the atlas editor and save.
3. Open *main/main.collection*. Right-click the collection in the *Outline* and choose <kbd>Add Game Object</kbd>. Set its *Position* to `(100, 100, 0)`.
4. Right-click the game object and choose <kbd>Add Component ▸ Sprite</kbd>. Set *Image* to your atlas and *Default Animation* to the name of the image.
5. Save the collection and select <kbd>Project ▸ Build</kbd>. The image should appear near the bottom left of the window.

See [Importing 2D graphics](/manuals/importing-graphics) for supported formats, [Atlas](/manuals/atlas) for animation groups and [Sprites](/manuals/sprite) for playback. For a grid of reusable tiles, use a [Tile Source](/manuals/tilesource) and a [Tile Map](/manuals/tilemap).
