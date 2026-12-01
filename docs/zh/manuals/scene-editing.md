---
title: Defold 场景编辑器
brief: 场景编辑器用于编辑集合、游戏对象、GUI、粒子效果和其他可视资源。本手册说明选择、工具，以及如何在 2D 和 3D 中导航场景视图，包括自由摄像机模式和摄像机设置。
---

# Defold 场景编辑器 {#the-defold-scene-editor}

**Scene Editor** 是用于构建和编辑场景的可视化编辑器，例如集合、游戏对象和其他可视资源。

初始摄像机视图取决于资源。模型和 glTF 场景等 3D 资源默认使用**透视**视图，而精灵、瓦片地图和 GUI 场景等 2D 资源默认使用**正交**视图。您可以通过场景工具栏更改摄像机方向、投影和网格。

## 打开场景编辑器 {#opening-the-scene-editor}

在 *Assets* 面板中双击可视资源即可打开 Scene Editor，例如：

- **场景结构** — 集合（`.collection`）、游戏对象（`.go`）
- **2D 资源** — 图集（`.atlas`）、瓦片地图（`.tilemap`）、精灵（`.sprite`）、瓦片源（`.tilesource`）
- **3D 资源** — 模型（`.model`、`.glb`、`.gltf`）
- **UI** — GUI 场景（`.gui`）
- **效果** — 粒子效果（`.particlefx`）
- 以及其他资源

## 记忆场景视图 {#remembered-scene-views}

关闭场景资源的标签页或退出编辑器时，编辑器会记住每个场景资源的摄像机状态。重新打开同一资源时会恢复其视图，因此不同集合或模型可以保留不同的摄像机位置、方向和投影。

可见性筛选器也会按场景分别保存。在一个场景中隐藏模型或组件辅助线，不要求另一个场景使用相同的筛选器。这些属于编辑器视图设置，不会更改游戏的摄像机或运行时可见性。

对于没有已保存摄像机状态的资源，模型、网格和 glTF 资源会以透视视图打开。碰撞对象根据项目的 2D/3D 物理设置选择视图；集合和游戏对象则根据其场景几何体选择初始视图。

## 场景视图导航（摄像机控制） {#scene-view-navigation-camera-controls}

Scene Editor 摄像机可以通过鼠标和键盘控制。可用控制取决于您使用的是标准摄像机导航还是 **Free Camera Mode**。

### 标准导航（所有可视编辑器） {#standard-navigation-all-visual-editors}

这些控制在可视编辑器中可用：

- **平移**
  - <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> + <kbd>Left Mouse Button</kbd>
- **缩放**
  - <kbd>Mouse Wheel</kbd>，或
  - <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> + <kbd>Left Mouse Button</kbd>
- **围绕选择旋转/环绕（3D）**
  - <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>Left Mouse Button</kbd>

您也可以使用 **Frame Selection**（<kbd>F</kbd>）将摄像机聚焦到当前选择。

### 坐标轴控件 {#axis-gizmo}

在 3D 模式下，**Scene View Axis Gizmo** 显示在场景视图右下角。它显示摄像机相对于世界坐标轴的方向：**X** 为红色，**Y** 为绿色，**Z** 为蓝色。

![右下角显示坐标轴控件的场景视图](images/editor/axis_gizmo.gif)

| 操作 | 效果 |
| --- | --- |
| 在坐标轴手柄上<kbd>单击鼠标左键</kbd> | 将摄像机对齐为沿该轴观察。相对的手柄提供另一侧的视图。 |
| 单击已对齐的坐标轴手柄 | 切换到沿同一坐标轴的反向视图。 |
| 按住<kbd>鼠标左键</kbd>拖动控件 | 围绕摄像机当前焦点旋转视图。可以从坐标轴手柄或手柄周围的圆形区域开始拖动，无需按修饰键。 |

坐标轴对齐会保留摄像机焦点、距离和投影。先使用 **Frame Selection**（<kbd>F</kbd>）聚焦对象，再用控件从不同方向检查它。标准的平移、缩放以及 <kbd>Ctrl</kbd>/<kbd>^ Control</kbd> + <kbd>鼠标左键</kbd> 环绕控制仍然可用。

此控件在 3D 模式下的透视和正交投影中均可用，2D 模式中则隐藏。使用[工具栏](#toolbar-overview)中的 **Align/Realign Camera 2D/3D**，或按 <kbd>.</kbd> 切换到 3D。使用独立的[摄像机投影切换按钮](#camera-type-perspective-vs-orthographic)选择透视或正交投影。此控件控制的是场景编辑器观察场景的视角。

## 2D 和 3D 场景方向 {#2d-and-3d-scene-orientation}

:[2D 和 3D 场景方向](../shared/2d-and-3d-scene-orientation.md)

在 3D 模式下，使用[坐标轴控件](#axis-gizmo)可将视图对齐到坐标轴，或通过鼠标环绕观察。

## 工具栏概览 {#toolbar-overview}

场景视图的右上角有一个工具栏，包含常用工具和视图选项。

![场景编辑器工具栏，控件按 1 到 7 编号](images/editor/toolbar.png)

工具栏中从左到右编号的选项如下：

1. **Move tool** (<kbd>W</kbd>) - 移动所选对象。
2. **Rotate tool** (<kbd>E</kbd>) - 旋转所选对象。
3. **Scale tool** (<kbd>R</kbd>) - 调整所选对象的大小。
4. **Grid** - 显示或隐藏网格。下拉菜单可打开 Grid Settings。
5. **2D mode** (`2D`) - 切换 2D 和 3D 方向。也可使用 **Realign Camera**（<kbd>.</kbd>）。
6. **Perspective camera** - 在 3D 中切换透视投影和正交投影。下拉菜单可打开摄像机设置。
7. **Visibility filters** - 在场景视图中显示或隐藏组件类型和辅助线。

将鼠标悬停在工具栏按钮上可查看其快捷键，包括自定义绑定。

## 选择和操作对象 {#manipulating-objects}

### 选择对象 {#selecting-objects}

在主窗口中的对象上 <kbd>Left Mouse Click</kbd> 可选择它们。编辑器视图中围绕对象的矩形（或长方体）会以青色高亮，表示当前选择的项目。所选对象也会像上图一样在 `Outline` 视图中高亮。

  您也可以通过以下方式选择对象：

- <kbd>Left Mouse Click</kbd> 并 <kbd>Drag</kbd>，选择选择区域内的所有对象。
- 在 `Outline` 中 <kbd>Left Mouse Click</kbd> 对象，按住 <kbd>⇧ Shift</kbd> 可以扩展选择，按住 <kbd>Ctrl</kbd>/<kbd>⌘ Cmd</kbd> 可以选择或取消选择点击的对象。

#### 移动工具 {#move-tool}

![Move tool](images/editor/icon_move.png){.left}

要移动对象，请使用 *Move Tool*。您可以在场景编辑器右上角的工具栏中找到它，也可以按 <kbd>W</kbd> 键。

![Move object](images/editor/move.png){.inline}![Move object 3D](images/editor/move_3d.png){.inline}

gizmo 会变化并显示一组操纵器 - 方块和箭头（选中的操纵器会变为橙色），您可以 <kbd>Drag</kbd> 来移动：

- 一个位于中心的青色方块手柄，仅在屏幕空间中移动对象，
- 3 个沿各轴的红、绿、蓝箭头，仅沿给定的 X、Y 或 Z 轴移动对象。
- 3 个红、绿、蓝方块手柄（透明填充轮廓），仅在给定平面上移动对象，例如 X-Y（蓝色），以及（在 3D 中旋转摄像机时可见的）X-Z（绿色）和 Y-Z（红色）平面。

#### 旋转工具 {#rotate-tool}

![Rotate tool](images/editor/icon_rotate.png){.left}

要旋转对象，请在工具栏中选择 *Rotate Tool*，或按 <kbd>E</kbd> 键。

![Rotate object](images/editor/rotate.png){.inline}![Rotate object 3D](images/editor/rotate_3d.png){.inline}

此工具由四个圆形操纵器组成（选中的操纵器会变为橙色），您可以 <kbd>Drag</kbd> 来旋转：

- 一个青色（外侧、最大的圆）操纵器，用于在屏幕空间中旋转对象
- 3 个较小的红、绿、蓝圆形操纵器，分别允许围绕 X、Y 和 Z 轴旋转。对于 2D 正交视图，其中两个与 X 轴和 Y 轴垂直，因此圆只会显示为穿过对象的两条线。

#### 缩放工具 {#scale-tool}

![Scale tool](images/editor/icon_scale.png){.left}

要缩放对象，请在工具栏中选择 *Scale Tool*，或按 <kbd>R</kbd> 键。

![Scale object](images/editor/scale.png){.inline}![Scale object 3D](images/editor/scale_3d.png){.inline}

此工具由一组方形/立方体操纵器组成（选中的操纵器会变为橙色），您可以 <kbd>Drag</kbd> 来缩放：

- 中心的一个青色立方体会在所有轴上等比缩放对象（包括 Z）。
- 3 个红、蓝、绿立方体操纵器分别沿 X、Y 和 Z 轴缩放对象。
- 3 个红、绿、蓝方形操纵器（透明填充轮廓）分别在 X-Y、X-Z 或 Y-Z 平面上缩放对象。

### 可见性过滤器 {#visibility-filters}

单击工具栏中的**可见性眼睛图标**（`👁`），可以切换各种组件类型以及边界框和辅助线（`Component Guides`，快捷键 <kbd>Ctrl</kbd> + <kbd>H</kbd>（Win/Linux）或 <kbd>^ Ctrl</kbd> + <kbd>⌘ Cmd</kbd> + <kbd>H</kbd>（Mac））的可见性。

![Visibility filters](images/editor/visibilityfilters.png)

## 网格设置 {#grid-settings}

可以自定义网格以适配您的工作流（在 3D 中尤其有用）。单击 **Grid Settings** 按钮（`▦`）打开网格设置弹窗。

编辑器分别保存 2D 和 3D 视图的网格设置。在所需模式下设置大小、平面和外观；切换模式时会恢复该模式的网格设置。**Reset to Defaults** 会重置当前模式的设置。

![Grid Settings](images/editor/grid_popup.png)

设置包括：

- **网格大小（X/Y/Z）**
  设置每个轴上网格线之间的间距。小数值适合精确放置小对象，大数值适合获得更宽的概览。
- **活动平面（X/Y/Z）**
  选择绘制网格的平面。在 2D 工作流中，这通常是 **Z**（默认 X-Y 平面）。在 3D 工作流中，**Y** 通常用于表示地面/地板平面。
- **Align Plane to View**
  单击三维[坐标轴控件](#axis-gizmo)上的某个轴时，更新网格平面。关闭此选项后，切换视图时将保留所选平面。
- **网格颜色**
  设置网格线颜色。用于在不同场景背景下获得更好的对比。
- **网格不透明度**
  控制网格线的透明程度。较低的值会让网格不那么干扰视图，同时仍提供参考。
- 一个 **Reset to Defaults** 按钮
  将所有网格设置恢复为原始值。

## 摄像机类型：透视与正交 {#camera-type-perspective-vs-orthographic}

Scene Editor 支持两种摄像机：

- **正交**摄像机（常用于 2D 工作流）
- **透视**摄像机（常用于 3D 工作流）

使用工具栏中的摄像机切换按钮进行切换。在 3D 场景中，透视导航通常更自然。

## 自由摄像机模式 {#free-camera-mode}

为了快速进行 3D 导航，Scene Editor 提供 **Free Camera Mode**，即第一人称 / “FPS 风格”的摄像机。

![自由摄像机模式](images/editor/free_camera.png)

### 激活自由摄像机模式 {#activating-free-camera-mode}

- 按住 <kbd>Right Mouse Button</kbd> — 只要按住按钮，Free Camera Mode 就保持激活
- <kbd>Shift</kbd> + <kbd>`</kbd>（反引号）— 切换开启 Free Camera Mode，松开后仍保持激活

::: sidenote
在某些键盘布局（例如瑞典语）上，反引号键是死键，可能无法按预期触发快捷键。您
可以在 `File ▸ Preferences ▸ Keys` 中重新绑定此快捷键，并为 `Scene -> Free Camera -> Activate` 输入新的快捷键
:::

当 Free Camera Mode 激活时，Scene View 边缘会显示一圈高亮线。

### 退出自由摄像机模式 {#exiting-free-camera-mode}

- 松开 <kbd>Right Mouse Button</kbd>（通过按住激活时），或
- <kbd>Left Mouse Button</kbd>、<kbd>Right Mouse Button</kbd>（按下并松开），或在 Free Camera Mode 通过切换激活时按 <kbd>Esc</kbd>。

### 环顾四周（鼠标视角） {#looking-around-mouse-look}

Free Camera Mode 激活时，这些按键会控制摄像机移动（而不是编辑器工具）：

- 移动鼠标控制 **yaw**（左/右）和 **pitch**（上/下）
- Pitch 会被限制，以避免摄像机翻转

您也可以选择反转 Y 轴（见下方 **Free camera settings**）。

### 移动 {#moving}

Free Camera Mode 激活时：

- <kbd>W</kbd> — 前进
- <kbd>S</kbd> — 后退
- <kbd>A</kbd> — 左移
- <kbd>D</kbd> — 右移
- <kbd>E</kbd> — 上移
- <kbd>Q</kbd> — 下移

::: sidenote
所有移动按键都可以在 `File ▸ Preferences ▸ Keys` 中重新绑定。然后搜索 `Scene -> Free Camera`
:::

速度修饰键：

- 按住 <kbd>Shift</kbd> — 更快移动
- 按住 <kbd>Alt</kbd>/<kbd>⌥ Option</kbd> — 更慢/更精确地移动

### 行走模式（可选） {#walking-mode-optional}

Free Camera Mode 支持 **Walking Mode**。

启用后：
- 上/下移动会被约束，使其更像在地面平面上的第一人称行走。
- 当您探索关卡并希望保持一致的“贴地”移动时，这很有用。

## 摄像机设置弹窗 {#camera-settings-popup}

工具栏中的透视摄像机按钮带有一个摄像机相关偏好的设置弹窗。

![Perspective Camera Settings](images/editor/camera_popup.png)

弹窗包含：

- **移动速度**
  调整自由摄像机移动速度。

- **视角灵敏度**
  调整摄像机响应鼠标移动旋转的速度。

- **反转 Y**
  反转垂直鼠标视角。

- **行走模式**
  约束移动，以便进行类似地面的导航。

- **Reset to Defaults**
  恢复默认摄像机设置。
