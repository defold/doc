---
title: Defold 项目设置
brief: 本手册介绍了 Defold 中项目特定设置的工作方式。
---

# 项目设置 {#project-settings}

文件 *game.project* 包含所有项目级别的设置。它必须保存在项目的根文件夹中，并且必须命名为 *game.project*。引擎在启动和运行您的游戏时做的第一件事就是查找这个文件。

文件中的每个设置都属于一个类别。当您打开文件时，Defold 会将所有设置按类别分组展示。

![Project settings](images/project-settings/settings.jpg)


## 文件格式 {#file-format}

*game.project* 中的设置通常在 Defold 内部修改，但该文件也可以在任何标准文本编辑器中编辑。该文件遵循 INI 文件格式标准，如下所示：

```ini
[category1]
setting1 = value
setting2 = value
[category2]
...
```

一个真实的例子是：

```ini
[bootstrap]
main_collection = /main/main.collectionc
```

这意味着设置 *main_collection* 属于 *bootstrap* 类别。每当使用文件引用时（如上面的例子），路径需要附加一个 'c' 字符，这意味着您引用的是文件的编译版本。还要注意，包含 *game.project* 的文件夹将成为项目根目录，这就是为什么在设置路径中有一个初始 '/'。


## 运行时访问 {#runtime-access}

可以在运行时使用 [`sys.get_config_string(key)`](/ref/sys/#sys.get_config_string)、[`sys.get_config_number(key)`](/ref/sys/#sys.get_config_number)、[`sys.get_config_int(key)`](/ref/sys/#sys.get_config_int) 和 [`sys.get_config_boolean(key)`](/ref/sys/#sys.get_config_boolean) 从 *game.project* 中读取值。例如：

```lua
local title = sys.get_config_string("project.title")
local gravity_y = sys.get_config_number("physics.gravity_y")
local fullscreen = sys.get_config_boolean("display.fullscreen", false)
```

::: sidenote
键是类别和设置名称的组合，用点分隔，并用小写字母书写，任何空格字符用下划线替换。例子：“Project”类别中的“Title”字段变成 `project.title`，“Physics”类别中的“Gravity Y”字段变成 `physics.gravity_y`。
:::


## 部分和设置 {#sections-and-settings}

下面是所有可用的设置，按类别排列。

### Project

#### Title
应用程序的标题。

#### Version
应用程序的版本。

#### Publisher
发布商名称。

#### Developer
开发商名称。

#### Write Log File
控制引擎何时写入日志文件。选项：

- “Never”：不写入日志文件。
- “Debug”：仅在 Debug 构建中写入日志文件。
- “Always”：在 Debug 和 Release 构建中都写入日志文件。

如果从编辑器运行多个实例，文件将被命名为 *instance_2_log.txt*，其中 `2` 是实例索引。如果运行单个实例或从打包运行，文件将被命名为 *log.txt*。日志文件的位置将是以下路径之一（按顺序尝试）：

1. 在 *project.log_dir* 中指定的路径（隐藏设置）
2. 系统日志路径：
  * macOS/iOS: `NSDocumentDirectory`
  * Android: `Context.getExternalFilesDir()`
  * 其他: 应用程序根目录
3. 应用程序支持路径
  * macOS/iOS: `NSApplicationSupportDirectory`
  * Windows: `CSIDL_APPDATA` （例如 `C:\Users\<username>\AppData\Roaming`）
  * Android: `Context.getFilesDir()`
  * Linux: `HOME` 环境变量

#### Minimum Log Level
指定日志系统的最低日志级别。只有在此级别或以上的日志才会显示。

#### Compress Archive
在旧版流程中启用归档压缩。使用[归档清单](/manuals/archive-manifest/)的项目，应分别为 Base 和每个具名包设置文件压缩方式。

#### Dependencies
项目 *库 URL* 的 URL 列表。有关更多信息，请参阅[库手册](/manuals/libraries/)。

#### Dependencies Metadata
`project.dependencies_metadata` 在运行时包中包含库依赖项的元数据。默认禁用。可以在运行时使用 `sys.load_resource("/.internal/dependencies.json")` 读取这些元数据。

#### Custom Resources
`custom_resources`
:[Custom Resources](../shared/custom-resources.md)

加载自定义资源在[文件访问手册](/manuals/file-access/#how-to-access-files-bundled-with-the-application)中有更详细的介绍。

扩展通过 `ext.properties` 中的 `custom_resources.default` 提供的路径会与此设置合并。示例请参阅[扩展的自定义资源](/manuals/extensions/#custom-resources)。

#### Bundle Resources
`bundle_resources`
:[Bundle Resources](../shared/bundle-resources.md)

加载打包资源在[文件访问手册](/manuals/file-access/#how-to-access-files-bundled-with-the-application)中有更详细的介绍。

#### Bundle Exclude Resources
`bundle_exclude_resources`
一个逗号分隔的资源列表，这些资源不应包含在打包中。即，它们从 `bundle_resources` 步骤的集合结果中被删除。

---

### Bootstrap

#### Main Collection
用于启动应用程序的集合文件引用，默认为 `/logic/main.collection`。

#### Render
要使用的渲染设置文件，它定义了渲染管道，默认为 `/builtins/render/default.render`。

---

### 归档 {#archive}

#### 清单 {#archive-manifest}
`archive.manifest` 用于选择一个 `.archivemanifest` 资源，其中包含分包规则、压缩预设和外部资源包的输出目录。配置和打包方法见[归档清单手册](/manuals/archive-manifest/)。指定清单前，请先清除任何显式选定的 `liveupdate.settings`。

---

### Library

#### Include Dirs
应通过库共享从您的项目中共享的目录的空格分隔列表。有关更多信息，请参阅[库手册](/manuals/libraries/)。

#### Defold Min Version
`library.defold_min_version` 指定将此项目用作库所需的最低 Defold/Bob 版本，例如 `1.11.2`。留空表示不限制最低版本。

---

### Engine

#### Run While Iconified
允许引擎在应用程序窗口最小化时继续运行（仅限桌面平台）。

#### Fixed Update Frequency
`fixed_update(self, dt)` 生命周期函数的更新频率。以赫兹为单位。

#### Max Time Step
如果单帧期间时间步长变得太大，它将被限制为此最大值。以秒为单位。

---

### Display

在桌面平台上，从编辑器打开的引擎窗口可以恢复此前运行时保存的大小。选择 <kbd>Debug ▸ Reset Simulated Resolution</kbd> 可清除记住的大小并恢复配置尺寸，同时保留保存的窗口位置。详见[引擎窗口位置与重置](/manuals/editor/#engine-window-placement)。

#### Width
应用程序窗口的宽度（以像素为单位）。

#### Height
应用程序窗口的高度（以像素为单位）。

#### High Dpi
在支持的显示器上创建高 dpi 后缓冲区。通常游戏将以比*宽度*和*高度*设置中设置的分辨率高一倍的分辨率渲染，这仍然是脚本和属性中使用的逻辑分辨率。

在 HTML5 上，启用此设置时，可使用 [Min Pixel Ratio](#min-pixel-ratio) 和 [Max Pixel Ratio](#max-pixel-ratio) 限制渲染比例。

#### Samples
抗锯齿使用的采样数。默认值 `0` 表示禁用抗锯齿。

此设置控制窗口的抗锯齿。离屏的[多重采样渲染目标](/manuals/render/#multisampled-render-targets)有自己的采样数。

#### Fullscreen
勾选应用程序是否应全屏启动。如果未勾选，应用程序将在窗口模式下运行。

#### Update Frequency
所需的帧率（以赫兹为单位）。设置为 0 表示可变帧率。大于 0 的值将导致固定帧率，在运行时上限为实际帧率（这意味着您不能在引擎帧中更新游戏循环两次）。使用 [`sys.set_update_frequency(hz)`](https://defold.com/ref/sys/?q=set_update_frequency#sys.set_update_frequency:frequency) 在运行时更改此值。此设置也适用于无头构建。

#### Swap interval
此整数值控制应用程序如何处理垂直同步。0 禁用垂直同步，默认值为 1。使用 OpenGL 适配器时，此值设置窗口应在[缓冲区交换之间更新](https://www.khronos.org/opengl/wiki/Swap_Interval)的帧数。对于 Vulkan，没有内置的交换间隔概念，该值控制是否应启用垂直同步。

#### Vsync
旧版兼容性设置。此设置已弃用；新项目请使用 **Swap Interval**。如果禁用，它会强制有效交换间隔为 `0`。如果启用，则由 **Swap Interval** 决定有效值。

#### Display Profiles
指定要使用的显示配置文件，默认为 `/builtins/render/default.display_profilesc`。在[GUI 布局手册](/manuals/gui-layouts/#creating-display-profiles)中了解更多信息。

#### Dynamic Orientation
勾选应用程序是否应在设备旋转时动态切换纵向和横向。请注意，开发应用程序目前不遵守此设置。

#### Display Device Info
在启动时将 GPU 信息输出到控制台。

---

### Render

#### Clear Color Red
清除颜色红色通道，由渲染脚本和创建窗口时使用。

#### Clear Color Green
清除颜色绿色通道，由渲染脚本和创建窗口时使用。

#### Clear Color Blue
清除颜色蓝色通道，由渲染脚本和创建窗口时使用。

#### Clear Color Alpha
清除颜色 Alpha 通道，由渲染脚本和创建窗口时使用。

#### GPU-Driven Instancing {#gpu-driven-instancing}
在支持此功能的设备上，Defold 默认对[符合条件的模型实例](/manuals/material/#instancing)使用 GPU 剔除和间接绘制。如果设备不支持此功能，或将 `render.gpu_driven_instancing` 设为 `0`，Defold 会使用 CPU 剔除和直接绘制。

#### Vector Font Bands {#vector-font-bands}
`render.vector_font_bands` 设置[矢量字体](/manuals/font/#vector-fonts)在每个轴上的曲线分带数。增加分带数可以减轻片段着色器的负担，但会占用更多字形缓存空间。如果值超出 `1` 至 `32` 的范围，Defold 会在运行时发出警告并使用默认值 `8`。

---

### Physics

#### Max Collision Object Count
碰撞对象的最大数量。

#### Type
要使用的物理类型，`2D` 或 `3D`。

#### Gravity X
沿 x 轴的世界重力。以米每秒为单位。

#### Gravity Y
沿 y 轴的世界重力。以米每秒为单位。

#### Gravity Z
沿 z 轴的世界重力。以米每秒为单位。

#### Debug
勾选是否应可视化物理以进行调试。

#### Debug Alpha
可视化物理的 Alpha 分量值，`0`--`1`。

#### World Count
并发物理世界的最大数量，默认为 `4`。如果您通过集合代理同时加载超过 4 个世界，则需要增加此值。请注意，每个物理世界都会分配相当多的内存。

#### Scale
告诉物理引擎如何相对于游戏世界缩放物理世界以获得数值精度，`0.01`--`1.0`。如果值设置为 `0.02`，这意味着物理引擎将把 50 个单位视为 1 米（$1 / 0.02$）。

#### Allow Dynamic Transforms
勾选物理引擎是否应将游戏对象的变换应用于任何附加的碰撞对象组件。这可用于移动、缩放和旋转碰撞形状，即使是动态的。

#### Use Fixed Timestep
勾选物理引擎是否应使用固定和与帧率无关的更新。将此设置与 `fixed_update(self, dt)` 生命周期函数和 `engine.fixed_update_frequency` 项目设置结合使用，以定期与物理引擎交互。对于新项目，推荐的设置是 `true`。

#### Debug Scale
在物理中绘制单位对象的大小，如三元组和法线。

#### Max Collisions
将报告回脚本的碰撞数量。

#### Max Contacts
将报告回脚本的接触点数量。

#### Contact Impulse Limit
忽略值小于此设置的接触冲量。

#### Ray Cast Limit 2d
每帧 2d 射线投射请求的最大数量。

#### Ray Cast Limit 3d
每帧 3d 射线投射请求的最大数量。

#### Trigger Overlap Capacity
重叠物理触发器的最大数量。

#### Velocity Threshold
将导致弹性碰撞的最小速度。

#### Max Fixed Timesteps
Bullet 3D 每次更新可执行的最大模拟子步数。此设置限制慢帧之后为追赶进度而执行的模拟步数，即使关闭 **Use Fixed Timestep**，也仍对 Bullet 生效。有关 Box3D 的求解器设置，请参阅 [Box3D](/manuals/project-settings/#box3d)。

---

### Graphics

#### Default Texture Min Filter
指定用于缩小过滤的过滤方式。

#### Default Texture Mag Filter
指定用于放大过滤的过滤方式。

#### Max Draw Calls
渲染调用的最大数量。

#### Max Render Commands {#max-render-commands}
渲染脚本在单帧内可以记录的最大命令数（默认值为 `1024`，最小值为 `1`）。为该帧记录的每次渲染脚本调用都算作一条命令，包括绘制、清除、更改状态、更改视口或渲染目标，以及切换材质或纹理等。如果记录的命令数超过上限，Lua 会引发“Command buffer is full”错误，整帧都不会渲染，达到上限之前记录的命令也不会执行。发布构建不会输出错误消息。如果渲染脚本在一帧内执行多次渲染，例如渲染立方体贴图的多个面或进行多次阴影渲染，请调高此值。值越大，预分配的内存越多。

#### Max Characters:
文本渲染缓冲区中预分配的字符数，即每帧可以显示的字符数。

#### Max Font Batches
每帧可以显示的文本批次的最大数量。

#### Max Debug Vertices
调试顶点的最大数量。用于物理形状渲染等。

#### Texture Profiles
用于此项目的纹理配置文件，默认为 `/builtins/graphics/default.texture_profiles`。

#### Enable Depth and Stencil Buffers {#depth-stencil-enable}
主帧缓冲区默认包含深度缓冲区和模板缓冲区。仅当在屏幕上绘制时无需深度测试和模板裁剪，才将 `graphics.depth_stencil_enable` 设为 `0`。禁用后，如果请求这些操作，Defold 会针对每个图形上下文发出一次警告，并继续渲染颜色。离屏渲染目标使用各自的缓冲区。

#### Verify Graphics Calls
验证每次图形调用后的返回值并在日志中报告任何错误。

#### WebGL Version Hint
`graphics.webgl_version_hint` 选择 HTML5 要请求的 WebGL 上下文版本。有效值为 `1`（WebGL 1）和 `2`（WebGL 2，默认值）。设为 `1`，即使浏览器支持 WebGL 2，也可以针对 WebGL 1 开发或测试。面向 WebGL 1 时，请禁用 [Exclude GLES 2.0](#exclude-gles-20)，以包含所需着色器。

#### OpenGL Version Hint
OpenGL 上下文版本提示。如果选择了特定版本，这将用作所需的最低版本（不适用于 OpenGL ES）。

#### OpenGL Core Profile Hint
创建上下文时设置 'core' OpenGL 配置文件提示。核心配置文件删除了 OpenGL 的所有已弃用功能，例如立即模式渲染。不适用于 OpenGL ES。

#### Vulkan Version Major
`graphics.vulkan_version_major` 是 Vulkan 上下文/API 主版本提示。仅在选择 Vulkan 图形后端时适用。默认值为 `1`。

#### Vulkan Version Minor
`graphics.vulkan_version_minor` 是 Vulkan 上下文/API 次版本提示。仅在选择 Vulkan 图形后端时适用。默认值为 `0`。

---

### Shader

#### Exclude GLES 2.0
`shader.exclude_gles_sm100` 排除 OpenGLES 2.0 和 WebGL 1.0 着色器。默认启用（`1`）。

要支持这些图形 API 或允许回退到它们，请在 *game.project* 中取消勾选 **Shader ▸ Exclude GLES 2.0**，或设置：

```ini
[shader]
exclude_gles_sm100 = 0
```

未显式设置此选项的项目会使用默认值。如果项目需要 OpenGLES 2.0 或 WebGL 1.0 支持，请显式设为 `0`。

#### GLSL ES Default Precision Float
`shader.glsl_es_default_precision_float` 设置交叉编译的 GLSL ES 着色器中浮点值的默认全局精度限定符。有效值为 `mediump` 和 `highp`；默认为 `mediump`。

#### GLSL ES Default Precision Int
`shader.glsl_es_default_precision_int` 设置交叉编译的 GLSL ES 着色器中整数值的默认全局精度限定符。有效值为 `mediump` 和 `highp`；默认为 `highp`。

---

### Input

#### Repeat Delay
等待按住输入开始重复的秒数。

#### Repeat Interval
按住输入的每次重复之间等待的秒数。

#### Gamepads
游戏手柄配置文件的文件引用，它将游戏手柄信号映射到操作系统，默认为 `/builtins/input/default.gamepads`。

#### Gamepad Database
`input.gamepad_database` 选择 SDL 格式的游戏手柄映射数据库（`.txt`）。默认为 `/builtins/input/gamecontrollerdb.txt`。构建项目时，其中的映射会与 *Gamepads* 文件中的映射合并。

#### Gamepad Deadzone
`input.gamepad_deadzone` 设置在运行时应用于 SDL 游戏手柄数据库映射的死区。默认值为 `0.2`。

#### Game Binding
输入配置文件的文件引用，它将硬件输入映射到操作，默认为 `/input/game.input_binding`。

#### Use Accelerometer
勾选以使引擎每帧接收加速计输入事件。禁用加速计输入可能会带来一些性能好处。

---

### Resource

#### Http Cache
如果勾选，将为通过网络更快地加载资源到设备上运行的引擎启用 HTTP 缓存。

#### Uri
在哪里找到项目构建数据，采用 URI 格式。

#### Max Resources
可以同时加载的资源的最大数量。

#### Profile
`resource.profile` 启用资源加载计时，并为每次完成或失败的加载输出 INFO 级别日志。默认禁用（`0`）。请在启动游戏前启用（`1`），以测量启动加载。资源分析器显示当前已加载资源保留的首次加载测量值；点击 **Capture**，再点击 **Show load times** 进行检查。各耗时列及其解读请参阅[资源加载耗时](/manuals/profiling/#resource-loading-times)。

---

### Network

#### Http Timeout
HTTP 超时（以秒为单位）。设置为 `0` 以禁用超时。

#### Http Thread Count
HTTP 服务的工作线程数。

#### Http Cache Enabled
勾选以启用网络请求的 HTTP 缓存（使用 `http.request()`）。HTTP 缓存将存储与请求关联的响应，并为后续请求重用存储的响应。HTTP 缓存支持 `ETag` 和 `Cache-Control: max-age` HTTP 响应头。

#### SSL Certificates
包含在 SSL 握手期间验证证书链时要使用的 SSL 根证书的文件。

---

### Collection

#### Max Instances
集合中游戏对象实例的最大数量，默认为 `1024`。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Max Input Stack Entries
输入堆栈中游戏对象的最大数量。

---

### Sound

#### Gain
全局增益（音量），`0`--`1`。

#### Use Linear Gain
如果启用，增益是线性的。如果禁用，使用指数曲线。

#### Max Sound Data
声音资源的最大数量，即运行时唯一声音文件的数量。

#### Max Sound Buffers
（当前未使用）并发声音缓冲区的最大数量。

#### Max Sound Sources
（当前未使用）并发播放声音的最大数量。

#### Max Sound Instances
并发声音实例的最大数量，即同时播放的实际声音。

#### Max Component Count
每个集合的声音组件的最大数量。

#### Sample Frame Count
每次音频更新使用的样本数。0 表示自动（48 kHz 为 1024，44.1 kHz 为 768）。

#### Use Thread
如果勾选，声音系统将使用线程进行声音播放，以减少主线程负载过重时的卡顿风险。

#### Stream Enabled
启用[音频流式加载](/manuals/sound-streaming/)，按块从资源归档中读取音频数据。

#### Stream Cache Size
共享音频缓存的默认容量为 `2097152` 字节。每个已加载声音的第一个数据块都会保留在缓存中。请为播放时所需的其他数据块预留额外空间。

#### Stream Chunk Size
初始预加载后，每个数据块读取的字节数。

#### Stream Preload Size
从归档中为每个声音预加载的字节数。能放入第一个数据块的声音会被完整加载。

---

### Sprite

#### Max Count
精灵组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Subpixels
允许精灵子像素定位。

---

### Tilemap

#### Max Count
瓦片地图组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Max Tile Count
瓦片的最大数量。

---

### Spine

#### Max Count
Spine 模型组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### Mesh

#### Max Count
网格组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### Model

#### Max Count
模型组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Split Meshes
将具有多个材质的网格拆分为多个网格。启用时，拥有多个材质的模型将被分解为每个材质一个网格。禁用时，整个模型将使用单个材质进行渲染。

#### Max Bone Matrix Texture Width
骨骼矩阵纹理的最大宽度。

#### Max Bone Matrix Texture Height
骨骼矩阵纹理的最大高度。

#### Max Morph Target Texture Width
`model.max_morph_target_texture_width` 设置为每个网格生成的变形目标纹理的最大宽度，以像素为单位。该纹理存储位置、法线和切线的增量。默认值为 `1024`。

#### Max Morph Target Texture Height
`model.max_morph_target_texture_height` 设置为每个网格生成的变形目标纹理的最大高度，以像素为单位。该纹理存储位置、法线和切线的增量。默认值为 `1024`。

---

### Light

#### Max Count {#light-max-count}
`light.max_count` 设置光源组件的最大数量，默认为 `64`。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### GUI

#### Max Count
GUI 组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Max Particle Count
GUI 粒子效果的最大粒子数量。

#### Max Particlefx Count
`gui.max_particlefx_count` 设置每个集合中粒子 FX 节点的最大数量。默认值为 `64`。

#### Max Animation Count
GUI 动画的最大数量。

#### Safe Area Mode
`gui.safe_area_mode` 选择哪些安全区域内边距会影响 GUI 调整：

- `none`（默认）：忽略内边距。
- `long`：横屏时应用左/右边距，竖屏时应用上/下边距。
- `short`：横屏时应用上/下边距，竖屏时应用左/右边距。
- `both`：应用所有四个内边距。

GUI 脚本可以使用 [`gui.set_safe_area_mode()`](/ref/gui/#gui.set_safe_area_mode) 为其场景覆盖此模式。有关平台支持和自定义布局，请参阅[安全区域指南](/manuals/porting-guidelines/#mobile-phones-and-notch-and-hole-punch-cameras)。

---

### Label

#### Max Count
标签组件的最大数量。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Subpixels
允许标签子像素定位。

---

### Particle FX

#### Max Count
`particle_fx.max_count` 设置粒子 FX 组件的最大数量，默认为 `64`。[(参见组件最大数量优化的信息)](#component-max-count-optimizations)。

#### Max Emitter Count
`particle_fx.max_emitter_count` 设置同时运行的粒子 FX 发射器的最大数量。默认值为 `64`。

#### Max Particle Count
同时存在的粒子的最大数量。此设置限制 GPU 顶点缓冲区的大小，默认为 `1024` 个粒子。

#### Max Particle Buffer Count
`particle_fx.max_particle_buffer_count` 设置每次上传到 GPU 的粒子数量上限。此设置限制用于生成粒子顶点的 CPU 缓冲区大小。默认值为 `1024`。

---

### Box2D

#### Velocity Iterations
Box2D 2.2 物理求解器的速度迭代次数。

#### Position Iterations
Box2D 2.2 物理求解器的位置迭代次数。

#### Sub Step Count
Box2D 3.x 物理求解器的子步数。

#### Worker Count
`box2d.worker_count` 设置 Defold 在 Box2D 3.x 中为每个物理世界创建的后台工作线程数。
默认值为 `0`，此时 Defold 在调用线程上运行物理模拟。设为 `1` 到 `31` 时，Defold 会创建相应数量的工作线程，与主线程分担计算。每个物理步完成后，Defold 才会继续执行游戏逻辑。此设置仅在启动时读取，无法在运行时更改。在不支持多线程的平台上，Defold 会在调用线程上运行物理模拟。

有关平台支持和性能建议，请参阅[Box2D 工作线程](/manuals/physics/#box2d-worker-threads)。

---

### Box3D

#### Sub Step Count {#box3d-sub-step-count}

`box3d.sub_step_count` 设置 Box3D 每次物理更新时求解器执行的子步数。默认值为 `2`，最小值为 `1`。增大此值可提高接触稳定性，但会消耗更多 CPU 时间。[Use Fixed Timestep](#use-fixed-timestep) 和 [Fixed Update Frequency](#fixed-update-frequency) 控制物理更新的时序。

#### Worker Count {#box3d-worker-count}

`box3d.worker_count` 设置每个 Box3D 物理世界在调用线程之外可用的后台工作线程数。默认值为 `0`，取值范围为 `0`–`31`。在不支持工作线程的目标平台上，求解器在调用线程上运行。

对于 HTML5，请使用[支持多线程的 WebAssembly 目标](/manuals/html5/#creating-html5-bundle)（`wasm_pthread-web`），并为可能同时处于活动状态的物理世界预先分配足够的工作线程。

---

### Collection proxy

#### Max Count
集合代理的最大数量。[(有关组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### Collection factory

#### Max Count
集合工厂的最大数量。[(有关组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### Factory

#### Max Count
游戏对象工厂的最大数量。[(有关组件最大数量优化的信息)](#component-max-count-optimizations)。

---

### iOS

#### Use High Refresh Rate
`ios.use_high_refresh_rate` 允许游戏在支持的显示屏上请求高于 60 Hz 的刷新率，默认关闭。引擎会请求 [Display → Update Frequency](#update-frequency) 指定的刷新率，该值为 `0` 时请求显示屏的最高刷新率。请参阅 [iOS 高刷新率](/manuals/ios/#high-refresh-rates)。

#### Home Indicator Mode
`ios.home_indicator_mode` 控制屏幕边缘的系统手势，以及游戏是否请求自动隐藏 Home Indicator。

| 值 | 系统手势 | 请求自动隐藏 |
|-------|-----------------|--------------------------|
| `deferred`（默认值） | 通过延迟系统手势保护所有屏幕边缘。返回主屏幕需要滑动两次。 | 否 |
| `system` | 使用正常系统手势，允许一次滑动返回主屏幕。 | 否 |
| `auto_hide` | 使用正常系统手势，允许一次滑动返回主屏幕。 | 是 |

iOS 控制指示条的实际可见性。自动隐藏只是一项请求；在 iOS 26 及更高版本上，系统可能在 `system` 和 `auto_hide` 模式下都隐藏指示条。配置示例请参阅 [Home Indicator 行为](/manuals/ios/#home-indicator-behavior)。

#### App Icon 57x57--180x180
用作给定宽度和高度尺寸 `W` × `H` 的应用图标的图像文件 (.png)。

#### Launch Screen
Storyboard 文件 (.storyboard)。了解如何在 [iOS 手册](/manuals/ios/#creating-a-storyboard) 中创建一个。

#### Icons Asset
包含应用图标的图标资源文件 (.car)。

#### Prerendered Icons
（iOS 6 及更早版本）如果您的图标是预渲染的，请勾选此项。如果未勾选，图标将自动添加光泽高亮。

#### Bundle Identifier
捆绑标识符让 iOS 识别您应用的任何更新。您的捆绑 ID 必须在 Apple 注册，并且对您的应用是唯一的。您不能对 iOS 和 macOS 应用使用相同的标识符。必须由两个或多个用点分隔的段组成。每个段必须以字母开头。每个段只能包含字母数字字母、下划线或连字符 (-) 字符（参见 [`CFBundleIdentifier`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)）。

#### Bundle Name
捆绑短名称（15 个字符）（参见 [`CFBundleName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)）。

#### Bundle Version
捆绑版本，可以是数字或 x.y.z（参见 [`CFBundleVersion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)）。

#### Info.plist
打包应用时，[自定义 `Info.plist`](/manuals/ios/#custom-infoplist-and-local-target-discovery) 会取代 `/builtins/manifests/ios/Info.plist`。请手动更新自定义文件，并移除 XML 注释或将其转换为 Mustache 注释。

#### Privacy Manifest
应用的 Apple 隐私清单。该字段将默认为 `/builtins/manifests/ios/PrivacyInfo.xcprivacy`。

#### Custom Entitlements
如果指定，提供的配置文件（`.entitlements`、`.xcent`、`.plist`）中的权限将与打包应用时提供的配置文件中的权限合并。

#### Default Language
如果应用在 `Localizations` 列表中没有用户的首选语言时使用的语言（参见 [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)）。如果首选语言在那里可用，请使用两字母 ISO 639-1 标准或三字母 ISO 639-2。

#### Localizations
此字段包含逗号分隔的字符串，标识支持本地化的语言名称或 ISO 语言指示符（参见 [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)）。

---

### Android

#### App Icon 36x36--192x192
用作给定宽度和高度尺寸 `W` × `H` 的应用图标的图像文件 (.png)。

#### Push Icon Small--LargeXxxhdpi
用作 Android 上自定义推送通知图标的图像文件 (.png)。图标将自动用于本地或远程推送通知。如果未设置，默认将使用应用图标。

#### Push Field Title
指定应使用哪个有效负载 JSON 字段作为通知标题。将此设置留空会使推送默认使用应用名称作为标题。

#### Push Field Text
指定应使用哪个有效负载 JSON 字段作为通知文本。如果留空，将使用 `alert` 字段中的文本，就像在 iOS 上一样。

#### Version Code
指示应用版本的整数值。为每个后续更新增加该值。

#### Minimum SDK Version
应用运行所需的最低 API 级别（`android:minSdkVersion`）。

#### Target SDK Version
应用针对的 API 级别（`android:targetSdkVersion`）。

#### Package
包标识符。必须由两个或多个用点分隔的段组成。每个段必须以字母开头。每个段只能包含字母数字字母或下划线字符。

#### GCM Sender Id
Google Cloud Messaging 发送者 ID。将其设置为 Google 分配的字符串以启用推送通知。

#### FCM Application Id
Firebase Cloud Messaging 应用 ID。

#### Manifest
设置后，打包时会使用指定的 Android 清单 XML 文件。自定义清单会替换 Defold 的内置基础清单。原生扩展的清单片段仍会合并进去，但不会自动继承内置基础清单的后续变化，因此升级时请将自定义清单与当前内置清单比较。对于游戏，请在 `<application>` 元素上设置 `android:appCategory="game"`。对于非游戏应用，仅当 Android 定义的[应用类别](https://developer.android.com/guide/topics/manifest/application-element#appCategory)能准确描述应用时，才设置 `android:appCategory`。

#### Iap Provider
指定要使用的商店。有效选项是 `Amazon` 和 `GooglePlay`。有关更多信息，请参考 [extension-iap](/extension-iap/)。

#### Input Method
指定在 Android 设备上获取键盘输入的方法。有效选项是 `KeyEvent`（旧方法）和 `HiddenInputField`（新方法）。

#### Immersive Mode
如果设置，隐藏导航和状态栏，并让您的应用捕获屏幕上的所有触摸事件。

#### Display Cutout
扩展到显示屏切口。

#### Debuggable
应用是否可以使用诸如 [GAPID](https://github.com/google/gapid) 或 [Android Studio](https://developer.android.com/studio/profile/android-profiler) 之类的工具进行调试。这将在 Android 清单中设置 `android:debuggable` 标志（[官方文档](https://developer.android.com/guide/topics/manifest/application-element#debug)）。

#### R8 Keep Rules
`android.r8_keep_rules` 选择一个 `.keep` 文件，以在 Android 构建中启用 R8 对 Java 代码的缩减、优化和混淆。将该设置留空会使用 D8，不执行缩减。

使用兼容的 Extender 构建服务器时，此设置还会移除未使用的 Android 资源。动态加载的资源可能需要单独的 [XML 保留规则](/manuals/android/#keeping-android-resources)。

选择 `/builtins/manifests/android/dmengine.keep` 可直接使用 Defold 的默认规则。扩展提供自己的[保留规则](/manuals/extensions/#r8-keep-rules-for-android)，这些规则会与此文件合并。

仅当需要添加项目特定规则时，才将内置文件复制到项目中。请在副本中保留内置规则：选择自定义文件会替换完整的项目规则集。

有关如何启用 R8 并在发布包中保留其混淆映射，请参阅 [Android 手册](/manuals/android/#shrinking-java-code-with-r8)。

#### Extract Native Libraries
指定包安装程序是否将原生库从 APK 提取到文件系统。如果设置为 `false`，您的原生库将以未压缩的形式存储在 APK 中。虽然您的 APK 可能更大，但您的应用程序加载速度更快，因为库在运行时直接从 APK 加载。这将在 Android 清单中设置 `android:extractNativeLibs` 标志（[官方文档](https://developer.android.com/guide/topics/manifest/application-element#extractNativeLibs)）。

---

### macOS

#### App Icon
用作 macOS 应用图标的捆绑图标文件 (.icns)。

#### Info.plist
如果设置，在打包时使用指定的 info.plist 文件。

#### Privacy Manifest
应用的 Apple 隐私清单。该字段将默认为 `/builtins/manifests/osx/PrivacyInfo.xcprivacy`。

#### Custom entitlements {#osx-entitlements}
将 `osx.entitlements` 设为 XML 属性列表文件（`.entitlements`、`.xcent` 或 `.plist`），即可为所选构建变体添加或覆盖签名权限。留空时使用默认值。

#### Bundle Identifier
捆绑标识符让 macOS 识别您应用的更新。您的捆绑 ID 必须在 Apple 注册，并且对您的应用是唯一的。您不能对 iOS 和 macOS 应用使用相同的标识符。必须由两个或多个用点分隔的段组成。每个段必须以字母开头。每个段只能包含字母数字字母、下划线或连字符 (-) 字符。

#### Bundle Name {#osx-bundle-name}
`osx.bundle_name` 指定捆绑短名称（`CFBundleName`），长度限制为 15 个字符。

#### Bundle Version {#osx-bundle-version}
`osx.bundle_version` 指定构建编号（`CFBundleVersion`），可以是一个数字或 `x.y.z`。默认值为 `1`。

#### Default Language
如果应用在 `Localizations` 列表中没有用户的首选语言时使用的语言（参见 [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)）。如果首选语言在那里可用，请使用两字母 ISO 639-1 标准或三字母 ISO 639-2。

#### Localizations
此字段包含逗号分隔的字符串，标识支持本地化的语言名称或 ISO 语言指示符（参见 [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)）。

---

### Windows

#### App Icon
用作 Windows 应用图标的图像文件 (.ico)。有关如何创建 .ico 文件的更多信息，请参阅 [Windows 手册](/manuals/windows)。

---

### HTML5

有关这些选项的更多信息，请参阅 [HTML5 平台手册](/manuals/html5/)。

#### Heap Size
Emscripten 要使用的堆大小（以兆字节为单位）。

#### .html Shell
在打包时使用指定的模板 HTML 文件。默认为 `/builtins/manifests/web/engine_template.html`。

#### Custom .css
在打包时使用指定的主题 CSS 文件。默认为 `/builtins/manifests/web/light_theme.css`。

#### Splash Image
如果设置，在打包时使用指定的启动图像代替 Defold 徽标。

#### Archive Location Prefix
为 HTML5 打包时，游戏数据被拆分为一个或多个存档数据文件。当引擎启动游戏时，这些存档文件被读入内存。使用此设置指定数据的位置。

#### Archive Location Suffix
要附加到存档文件的后缀。例如，对于强制来自 CDN 的非缓存内容（例如 `?version2`）很有用。

#### Engine Arguments
将传递给引擎的参数列表。

#### Wasm Streaming
启用 wasm 文件的流式传输（更快且使用更少的内存，但需要 `application/wasm` MIME 类型）。

#### Show Fullscreen Button
在 `index.html` 文件中启用全屏按钮。

#### Show Made With Defold
在 `index.html` 文件中启用 Made With Defold 链接。

#### Show Console Banner
启用此选项将在引擎启动时在浏览器控制台中打印有关引擎和引擎版本的信息（使用 `console.log()`）。

#### Scale Mode
指定用于缩放游戏画布的方法。

#### Min Pixel Ratio
`html5.min_pixel_ratio` 设置启用 [High Dpi](#high-dpi) 时，每个 CSS 像素对应的最少画布渲染像素数。默认为 `0`，表示禁用下限。支持正的小数值，包括小于 `1` 的值。

#### Max Pixel Ratio
`html5.max_pixel_ratio` 设置启用 [High Dpi](#high-dpi) 时，每个 CSS 像素对应的最多画布渲染像素数。默认为 `0`，表示禁用上限。支持正的小数值，包括小于 `1` 的值。

两项限制必须为有限的非负数。两项边界都启用时，最小值不能超过最大值。禁用 *High Dpi* 时，比例为 `1`，两项边界都不应用。这些限制影响渲染分辨率，同时保留画布的 CSS 显示尺寸。配置示例请参阅[像素比限制](/manuals/html5/#pixel-ratio-limits)。

#### Retry Count
启动期间下载失败后的重试次数，包括网络错误、失败的 HTTP 状态，以及引擎 JavaScript 或 WebAssembly 文件的大小不匹配。初次请求不计入重试次数。归档文件验证有自己的重试上限；请参阅[下载验证](/manuals/html5/#download-verification)和 `Retry Time`。

#### Retry Time
下载失败时尝试下载文件之间等待的秒数（参见 `Retry Count`）。

#### Verify Downloaded File Size
`html5.verify_downloaded_file_size` 检查下载的引擎和归档文件是否符合预期大小。默认启用（`true`）。仅当服务器、代理或 CDN 有意重写文件并改变其大小时，才将其设置为 `false`。验证失败会触发下载重试，耗尽重试后启动失败。引擎下载与归档文件验证的重试上限不同；请参阅[下载验证](/manuals/html5/#download-verification)。

#### Transparent Graphics Context
如果您希望图形上下文具有透明背景，请勾选此项。

---

### IAP

#### Auto Finish Transactions
勾选以自动完成 IAP 交易。如果未勾选，您需要在成功交易后显式调用 `iap.finish()`。

---

### Live update

#### Enabled {#liveupdate-enabled}
`liveupdate.enabled` 启用运行时的 Live Update 系统，默认开启。使用[归档清单](/manuals/archive-manifest/)打包内容，使用 [Live Update 脚本](/manuals/live-update-scripting/)下载并挂载。

#### Settings
已弃用。`liveupdate.settings` 选择旧版设置资源，分包内容由集合代理的 **Exclude** 属性指定。请通过 [Archive → Manifest](#archive-manifest) 配置资源包。如果同时显式选定 `liveupdate.settings` 和 `archive.manifest`，则会报错。

---

### Native extension

#### _App Manifest_
如果设置，使用应用清单自定义引擎构建。这允许您从引擎中删除未使用的部分以减少最终二进制文件的大小。了解如何在 [应用清单手册](/manuals/app-manifest) 中排除未使用的功能。

---

### Debugger

这些设置控制原生调试和无头构建中的[调试器连接](/manuals/debugging-game-logic/#native-dap-connections)。发布和 Web 构建不支持附加调试器。请以文本方式编辑 *game.project* 来添加这些设置，或使用[引擎启动配置覆盖项](#setting-config-values-on-engine-startup)。它们不显示在项目设置表单中。使用 <kbd>Debug ▸ Start/Attach</kbd> 时，编辑器会自动配置连接。

例如，启动本地监听器，并等待客户端在启动脚本运行前配置断点：

```ini
[debugger]
enabled = 1
address = 127.0.0.1
port = 8172
wait = 1
```

#### Enabled {#debugger-enabled}
将 `debugger.enabled` 设为 `1`，会在引擎启动时启动监听器。默认禁用（`0`）。运行中的游戏也可以通过 [`debugger.start()`](/manuals/debugging-game-logic/#enabling-the-listener-while-running) 启动监听器。

#### Address {#debugger-address}
`debugger.address` 是监听器接受连接的 IPv4 地址。默认值 `127.0.0.1` 仅接受本地连接。[远程连接](/manuals/debugging-game-logic/#remote-targets)请使用设备接口地址或 `0.0.0.0`。

#### Port {#debugger-port}
`debugger.port` 是 TCP 监听端口，范围为 `0` 到 `65535`。默认为 `8172`。设为 `0` 会选择可用端口，引擎会在日志中报告该端口。

#### Wait {#debugger-wait}
`debugger.wait` 使引擎在运行启动脚本前，等待客户端完成调试会话配置（包括断点）。默认禁用（`0`）。将其设为 `1` 并同时设置 `debugger.enabled=1`，即可调试启动代码。稍后使用 `debugger.start()` 启动监听器不会等待或暂停游戏。请参阅[启动和附加指南](/manuals/debugging-game-logic/#native-dap-connections)。

---

### Profiler

App Manifest 的 **Profiler** 设置控制是否将分析器代码链接到 Debug 和 Release 构建中。以下设置控制所选构建中已存在的分析器代码的运行时行为。详情请参阅[性能分析手册](/manuals/profiling/)。

#### Enabled
启用游戏内性能分析器。

#### Track Cpu
Debug 构建默认启用 CPU 使用率采样。当通过 App Manifest 包含了分析器支持的 Release 构建也需要 CPU 采样时，请启用此设置。

#### Track Detailed Memory
`profiler.track_detailed_memory` 启用性能分析器中的详细内存采样。默认禁用。在 HTML5 上可能会产生较大的性能开销。

#### Sleep Between Server Updates
服务器更新之间休眠的毫秒数。

#### Performance Timeline Enabled
启用浏览器内性能时间线（仅限 HTML5）。

#### Max Sample Count
`profiler.max_sample_count` 是每个线程每帧记录的分析器样本数上限。默认值为 `4096`，最小值为 `128`。仅当正常性能分析确实超出限制时才提高此值；请先检查原生扩展性能分析代码中是否存在不匹配的 scope begin/end 调用。

---

## 在引擎启动时设置配置值 {#setting-config-values-on-engine-startup}

当引擎启动时，可以从命令行提供配置值，以覆盖 *game.project* 设置：

```bash
# Specify a bootstrap collection
$ dmengine --config=bootstrap.main_collection=/my.collectionc

# Set two custom config values
$ dmengine --config=test.my_value=4711 --config=test2.my_value2=foobar
```

与其他配置值一样，自定义值也可使用[运行时访问](#runtime-access)中介绍的相应函数读取：

```lua
local my_value = sys.get_config_number("test.my_value")
local my_value2 = sys.get_config_string("test.my_value2")
local my_flag = sys.get_config_boolean("test.my_flag", false)
```


:[Component max count optimizations](../shared/component-max-count-optimizations.md)


## 自定义项目设置 {#custom-project-settings}

可以为主项目或[原生扩展](/manuals/extensions/)定义自定义设置。主项目的自定义设置必须在项目根目录的 `game.properties` 文件中定义。项目和获取的库依赖项中任何位置名为 `ext.properties` 的文件都会被发现，不要求旁边存在 `ext.manifest`。所有发现的扩展元数据会先合并，然后应用根目录的 `game.properties` 文件，并可覆盖这些元数据。

设置文件使用与 *game.project* 相同的 INI 格式，属性属性使用带后缀的点符号定义：

```
[my_category]
my_property.private = 1
...
```

始终应用的默认元文件可在[此处](https://github.com/defold/defold/blob/dev/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/meta.properties)获得

以下属性当前可用：

```
[my_extension]
// `type` - used for the value string parsing
my_property.type = string // one of the following values: bool, string, number, integer, string_array, resource

// `help` - displayed as a help tooltip in the editor
my_property.help = string

// `default` - value used as default if user didn't set value manually
my_property.default = string

// `private` - private value used during the bundle process but will be removed from the bundle itself
my_property.private = 1 // boolean value 1 or 0

// `label` - editor input label
my_property.label = My Awesome Property

// `minimum` and/or `maximum` - valid range for numeric properties, validated in the editor UI
my_property.minimum = 0
my_property.maximum = 255

// `options` - drop-down choices for the editor UI, comma-separated value[:label] pairs
my_property.options = android: Android, ios: iOS

// `resource` type only:
my_property.filter = jpg,png // allowed file extensions for resource selector dialog
my_property.preserve-extension = 1 // use original resource extension instead of a built one

// deprecation
my_property.deprecated = 1 // mark property as deprecated
my_property.severity-default = warning // if deprecated property is specified, but set to a default value
my_property.severity-override = error  // if deprecated property is specified and set to a non-default value

```
此外，您可以在设置类别上设置以下属性：
```
[my_extension]
// `group` - game.project category group, e.g. Main, Platforms, Components, Runtime, Distribution
group = Runtime
// `title` - displayed category title
title = My Awesome Extension
// `help` - displayed category help
help = Settings for My Awesome Extension
```


Bob 和编辑器都会解析这些元数据文件。编辑器使用它们在 *game.project* 查看器中创建相应字段、选项、验证和帮助工具提示。
