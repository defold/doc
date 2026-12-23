---
title: 碰撞形状
brief: 碰撞对象可以包含基本形状、凸包或三角网格，也可以使用瓦片地图和凸形状资源。
---

# 碰撞形状 {#collision-shapes}

碰撞对象可以包含多个内嵌形状。在 3D 物理中，这些形状可以包括来自 glTF 或 GLB 文件的凸包和三角网格。您也可以通过碰撞对象的 *Collision Shape* 属性使用瓦片地图或凸形状资源。

2D 和 3D 物理支持不同的碰撞形状。可在 `game.project` 的 `Physics` 部分通过 `Type`（`2D`/`3D`）设置物理类型：

![物理设置](images/physics/physics_settings.png)

### 碰撞形状 {#collision-shapes-list}

<kbd>右键单击</kbd>碰撞对象并选择 <kbd>Add Shape</kbd>，即可添加形状：

![使用 2D 物理时添加基本碰撞形状](images/physics/collision_shapes_2d.png)

2D 物理形状：

- **Circle** (位置, 旋转, 直径)

![圆形碰撞形状](images/physics/circle.png)

- **Rectangle** (位置, 旋转, 2 尺寸, 忽略深度)

![矩形碰撞形状](images/physics/rectangle.png)

使用 3D 物理时，添加形状的方法相同。

![使用 3D 物理时添加基本碰撞形状](images/physics/collision_shapes_3d.png)

3D 物理形状：

- **Box** (位置, 旋转, 3 尺寸)

![长方体碰撞形状](images/physics/box.png)

- **Capsule** (位置, 旋转, 直径, 高度)

![胶囊体碰撞形状](images/physics/capsule.png)

- **Hull** (位置, 旋转, 场景, 网格)

![凸包碰撞形状](images/physics/hull.png)

- **Mesh** (位置, 旋转, 场景, 网格)

![三角网格碰撞形状](images/physics/mesh.png)

- **Sphere** (位置, 旋转, 直径)

![球形碰撞形状](images/physics/sphere.png)

### 复杂形状 {#complex-shapes}
复杂形状可以使用瓦片地图几何体或凸包数据。自 Defold 1.13.2 起，3D 碰撞对象还可以从 glTF 或 GLB 场景中的网格创建凸包和三角网格形状。

## 3D 中的凸包和网格形状 {#hull-and-mesh-shapes-in-3d}

使用 *Hull* 形状可以得到网格的凸近似；如果碰撞需要遵循网格的三角形，包括关卡几何体开口等凹陷区域，请使用 *Mesh* 形状。

1. 在 *game.project* 中将 **Physics → Type** 设置为 `3D`。
2. 在 *Outline* 中右键点击碰撞对象，选择 <kbd>Add Shape ▸ Hull</kbd> 或 <kbd>Add Shape ▸ Mesh</kbd>。
3. 选择新形状，将其 *Scene* 属性设置为 *.gltf* 或 *.glb* 文件。
4. 从 *Mesh* 字段中选择一个命名网格。如果列表中没有该网格，请在建模工具中为网格命名，然后重新导出场景。
5. 移动并旋转形状，使其与游戏对象的可见几何体对齐。对于 Box3D 的 *Mesh* 形状，请保留默认的局部位置和旋转，并通过游戏对象的变换来放置形状。如需更多形状，请重复这些步骤。

碰撞形状使用网格的局部顶点位置。如果碰撞需要用到 glTF 节点变换，请在导出前将这些变换烘焙到网格几何体中。使用 Box3D 的 *Mesh* 形状时，碰撞对象的 *Type* 必须设为 `Static`。Bullet 也支持在非静态碰撞对象上使用 *Mesh* 形状。

运行时形状 API 只能读取三角网格几何体。要更改其三角形，请编辑源网格并重新构建。有关游戏对象的缩放，请参阅[缩放碰撞形状](#scaling-collision-shapes)。

## 瓦片地图碰撞形状 {#tilemap-collision-shape}
Defold包含一项功能，允许您轻松为瓦片地图使用的瓦片源生成物理形状。[瓦片源手册](/manuals/tilesource/#tile-source-collision-shapes)解释了如何向瓦片源添加碰撞组以及将瓦片分配给碰撞组（[示例](/examples/tilemap/collisions/)）。

要向瓦片地图添加碰撞：

1. 通过<kbd>右键单击</kbd>游戏对象并选择<kbd>Add Component File</kbd>将瓦片地图添加到游戏对象。选择瓦片地图文件。
2. 通过<kbd>右键单击</kbd>游戏对象并选择<kbd>Add Component ▸ Collision Object</kbd>向游戏对象添加碰撞对象组件。
3. 不要向组件添加形状，而是将*Collision Shape*属性设置为*瓦片地图*文件。
4. 像往常一样设置碰撞对象组件的*属性*。

![Tilesource collision](images/physics/collision_tilemap.png)

::: important
请注意，这里的*Group*属性**不**使用，因为碰撞组已在瓦片地图的瓦片源中定义。
:::

## 凸包形状 {#convex-hull-shape}
在 3D 物理中，您可以使用[上述编辑器工作流程](#hull-and-mesh-shapes-in-3d)直接从网格创建凸包。旧的 `.convexshape` 资源仍然受支持，可以使用外部编辑器从点创建：

1. 使用外部编辑器创建凸包形状文件（文件扩展名`.convexshape`）。
2. 使用文本编辑器或外部工具手动编辑文件（见下文）
3. 不要向碰撞对象组件添加形状，而是将*Collision Shape*属性设置为*凸包形状*文件。

### 文件格式 {#file-format}
凸包文件格式使用与其他所有Defold文件相同的数据格式，即protobuf文本格式。凸包形状定义了包的点。在2D物理中，点应以逆时针顺序提供。在3D物理模式中使用抽象点云。2D示例：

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

上面的示例定义了一个矩形的四个角：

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

## 外部工具 {#external-tools}

有几种不同的外部工具可用于创建碰撞形状：

* CodeAndWeb的[Physics Editor](https://www.codeandweb.com/physicseditor/tutorials/how-to-create-physics-shapes-for-defold)可用于创建带有精灵和匹配碰撞形状的游戏对象。
* [Defold Polygon Editor](https://rossgrams.itch.io/defold-polygon-editor)可用于创建凸包形状。
* [Physics Body Editor](https://selimanac.github.io/physics-body-editor/)可用于创建凸包形状。


# 缩放碰撞形状 {#scaling-collision-shapes}

碰撞对象及其形状继承游戏对象的缩放比例。*game.project* 的 Physics 部分中的 [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) 复选框控制是否在运行时应用缩放变化。

Box3D 的长方体和凸包支持非均匀缩放。对于球体和胶囊体，Box3D 使用游戏对象世界空间中各轴缩放值的最小值进行均匀缩放。Box2D 和 Bullet 后端使用均匀缩放，游戏对象的缩放不均匀时，会取各轴缩放值的最小值。

# 调整碰撞形状大小 {#resizing-collision-shapes}
可以在运行时使用 `physics.set_shape()` 调整基本形状的大小。此函数不会替换凸包顶点或三角网格几何体。示例：

```lua
-- 设置胶囊形状数据
local capsule_data = {
  type = physics.SHAPE_TYPE_CAPSULE,
  diameter = 10,
  height = 20,
}
physics.set_shape("#collisionobject", "my_capsule_shape", capsule_data)

-- 设置球形数据
local sphere_data = {
  type = physics.SHAPE_TYPE_SPHERE,
  diameter = 10,
}
physics.set_shape("#collisionobject", "my_sphere_shape", sphere_data)

-- 设置盒形数据
local box_data = {
  type = physics.SHAPE_TYPE_BOX,
  dimensions = vmath.vector3(10, 10, 5),
}
physics.set_shape("#collisionobject", "my_box_shape", box_data)
```

::: sidenote
碰撞对象上必须已存在具有指定ID的正确类型的形状。
:::

# 旋转碰撞形状 {#rotating-collision-shapes}

## 在3D物理中旋转碰撞形状 {#rotating-collision-shapes-in-3d-physics}
在3D物理中，碰撞形状可以围绕所有轴旋转。


## 在2D物理中旋转碰撞形状 {#rotating-collision-shapes-in-2d-physics}
在2D物理中，碰撞形状只能围绕z轴旋转。围绕x或y轴旋转将产生不正确的结果，应避免这样做，即使旋转180度以基本上沿x或y轴翻转形状也不行。要翻转物理形状，建议使用[`physics.set_hlip(url, flip)`](/ref/physics/?#physics.set_hflip:url-flip)和[`physics.set_vlip(url, flip)`](/ref/physics/?#physics.set_vflip:url-flip)。


# 调试 {#debugging}
您可以[启用物理调试](/manuals/debugging-game-logic/#debugging-problems-with-physics)以在运行时查看碰撞形状。
