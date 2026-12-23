---
title: Defold 中的物理系统
brief: Defold 包含 2D 和 3D 的物理引擎。它们允许您模拟不同类型碰撞对象之间的牛顿物理交互。
---

# 物理

Defold 的物理引擎检测碰撞对象之间的重叠，并模拟动态对象如何响应重力、力和碰撞。XY 平面上的交互使用 2D 物理，涉及深度的交互使用 3D 物理。

目前支持以下引擎：

- **2D**
  - Box2D v2（默认）
  - Box2D v3
- **3D**
  - Bullet 3D（默认）
  - [Box3D](#box3d)

在 Defold 编辑器中打开 `game.project`，找到 **Physics** 部分，将 **Type** 设为 **2D** 或 **3D**。

在应用程序清单中，通过 [Physics 2D](/manuals/app-manifest/#physics-2d) 和 [Physics 3D](/manuals/app-manifest/#physics-3d) 选择要包含的引擎。要排除某一类型的物理功能，请选择 **None**。

`physics` 模块提供监听碰撞事件、投射射线等常用操作。要直接访问物理世界和刚体，Box2D 使用 `b2d`，Bullet 3D 使用 `bullet3d`，Box3D 使用 `b3d`。

Defold 中使用的物理引擎的主要概念是：

* **碰撞对象** - 碰撞对象是您用来赋予游戏对象物理行为的组件。碰撞对象具有重量、摩擦力和形状等物理属性。[了解如何创建碰撞对象](/manuals/physics-objects)。
* **碰撞形状** - 碰撞对象可以使用多个基本形状或单个复杂形状来定义其空间范围。[了解如何向碰撞对象添加形状](/manuals/physics-shapes)。
* **碰撞组** - 所有碰撞对象必须属于预定义的组，每个碰撞对象可以指定它可以与之碰撞的其他组列表。[了解如何使用碰撞组](/manuals/physics-groups)。
* **碰撞消息** - 当两个碰撞对象碰撞时，物理引擎会向组件所属的游戏对象发送消息。[了解有关碰撞消息的更多信息](/manuals/physics-messages)

除了碰撞对象本身，您还可以定义碰撞对象 **约束**，更常称为 **关节**，以连接两个碰撞对象并限制或以其他方式施加力并影响它们在物理模拟中的行为。[了解有关关节的更多信息](/manuals/physics-joints)。

您还可以探测并沿着称为 **射线投射** 的线性射线读取物理世界。[了解有关射线投射的更多信息](/manuals/physics-ray-casts)。


## Box3D

[Box3D](https://github.com/erincatto/box3d) 与 Bullet 使用相同的碰撞对象组件、碰撞组和掩码、碰撞消息和事件，以及 `physics.raycast()` API。

### 启用 Box3D {#enable-box3d}

1. 打开或创建[应用程序清单](/manuals/app-manifest)，将 **Physics 3D** 设为 **Box3D**。
2. 在 `game.project` 中，通过 **Native Extension → App Manifest** 指定清单，并将 **Physics → Type** 设为 **3D**。
3. 构建或打包项目，即可用 Box3D 引擎运行项目。

要调整求解器或启用后台工作线程，请参阅 [Box3D 项目设置](/manuals/project-settings/#box3d)。

### 从 Bullet 迁移 {#switching-from-bullet}

Box3D 支持长方体、球体、胶囊体、凸包和静态三角网格。如果运动对象在 Bullet 中使用三角网格，请改用凸包或多个基本形状的组合。对于静态网格形状，请保留默认的局部位置和旋转，并通过游戏对象的变换来放置形状。[了解更多关于 3D 碰撞形状的信息](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d)。

切换引擎后，请重新检查依赖接触时机、反弹或静止刚体的游戏逻辑。您可能需要重新调整碰撞对象的属性或求解器设置。Box3D 使用自己的子步数设置。[`bullet3d.constraint` API](/manuals/physics-joints) 是 Bullet 专用的。

## 物理引擎模拟使用的单位

物理引擎模拟牛顿物理，它被设计为与米、千克和秒（MKS）单位一起使用良好。此外，物理引擎被调整为适用于大小在 0.1 到 10 米范围内的移动物体（静态物体可以更大），默认情况下，引擎将 1 单位（像素）视为 1 米。这种像素和米之间的转换在模拟级别上很方便，但从游戏创建的角度来看，它并不是很有用。使用默认设置时，大小为 200 像素的碰撞形状将被视为具有 200 米的大小，这超出了推荐范围，至少对于移动物体来说是如此。

通常，需要缩放物理模拟以使其与游戏中对象的典型大小良好配合。物理模拟的比例可以在 *game.project* 中通过 [物理比例设置](/manuals/project-settings/#physics) 进行更改。将此值设置为例如 0.02 将意味着 200 像素将被视为 4 米。请注意，重力（也在 *game.project* 中更改）必须增加以适应比例的变化。


## 物理更新 {#physics-updates}

建议以固定间隔更新物理引擎以确保稳定的模拟（而不是以可能不规则的帧率相关间隔更新）。您可以通过检查 *game.project* 文件中物理部分的 [使用固定时间步长设置](/manuals/project-settings/#physics) 来对物理使用固定更新。更新频率由 *game.project* 文件中引擎部分的 [固定更新频率设置](/manuals/project-settings/#engine) 控制。当对物理使用固定时间步长时，还建议使用 `fixed_update(self, dt)` 生命周期函数与游戏中的碰撞对象进行交互，例如在向它们施加力时。


### Box2D 工作线程 {#box2d-worker-threads}

在 App Manifest 中选用 **Box2D Version 3** 后，可通过 *game.project* 中的 **Box2D → Worker Count** 设置让多个 CPU 核心分担物理计算。

```ini
[box2d]
worker_count = 3
```
工作线程数默认为 `0`，此时 Defold 在调用线程上运行物理模拟。设为 1 到 31 时，Defold 会为每个物理世界创建相应数量的后台工作线程，主线程也参与计算。每个顶级集合都有独立的物理世界和工作线程池。此设置不适用于旧版 Box2D 或 Bullet。

Defold 会等到每个物理步完成后再继续执行游戏逻辑。脚本执行、变换更新和事件分发仍在主线程上进行。
启用工作线程不会改变物理更新频率或同步查询的行为。如果一帧中需要执行多个固定物理步，Defold 会在每一步结束后立即分发该步产生的一批物理事件，然后再开始下一步。
如果您通过 [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener) 注册监听器，工作线程还可以在后台收集接触数据，随后由 Defold 将这批数据传给 Lua。

目前，在支持多线程的 Windows、Linux、macOS、Android 和 iOS 构建中，Defold 使用平台原生的线程调度机制。在不支持工作线程的目标平台上，引擎会记录一条警告，并在调用线程上运行物理模拟。请分别在启用和禁用工作线程的情况下对游戏进行性能分析。如果物理对象很少，管理和调度工作线程的额外开销可能会降低性能。


## 注意事项和常见问题

集合代理
: 通过集合代理，可以将多个顶级集合或 *游戏世界* 加载到引擎中。这样做时，重要的是要知道每个顶级集合都是一个独立的物理世界。物理交互（[碰撞、触发器](/manuals/physics-messages) 和 [射线投射](/manuals/physics-ray-casts)）只发生在属于同一世界的对象之间。因此，即使来自两个世界的碰撞对象在视觉上恰好彼此重叠，它们之间也不会有任何物理交互。

未检测到碰撞
: 如果您在碰撞未被正确处理或检测方面遇到问题，请务必阅读 [调试手册中的物理调试部分](/manuals/debugging-game-logic/#debugging-problems-with-physics)。
