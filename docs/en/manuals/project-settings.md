---
title: Defold project settings
brief: This manual describes how project specific settings work in Defold.
---

# Project settings

The file *game.project* contains all project wide settings. It must stay in the root folder of the project and must be named *game.project*. The first thing the engine does when starting up and launching your game is look for this file.

Every setting in the file belongs to a category. When you open the file Defold presents all settings grouped by category.

![Project settings](images/project-settings/settings.jpg)


## File format

The settings in *game.project* are usually changed from within Defold, but the file can also be edited in any standard text editor. The file follows the INI file format standard and looks like this:

```ini
[category1]
setting1 = value
setting2 = value
[category2]
...
```

A real example is:

```ini
[bootstrap]
main_collection = /main/main.collectionc
```

which means that the setting *main_collection* belongs to the *bootstrap* category. Whenever a file reference is used, like the example above, the path needs to be appended with a 'c' character, which means you're referencing the compiled version of the file. Also note that the folder containing *game.project* will be the project root, which is why there is an initial '/' in the setting path.


## Runtime access

It is possible to read values from *game.project* at runtime using [`sys.get_config_string(key)`](/ref/sys/#sys.get_config_string), [`sys.get_config_number(key)`](/ref/sys/#sys.get_config_number), [`sys.get_config_int(key)`](/ref/sys/#sys.get_config_int), and [`sys.get_config_boolean(key)`](/ref/sys/#sys.get_config_boolean). Examples:

```lua
local title = sys.get_config_string("project.title")
local gravity_y = sys.get_config_number("physics.gravity_y")
local fullscreen = sys.get_config_boolean("display.fullscreen", false)
```

::: sidenote
The key is a combination of the category and setting name, separated by a dot, and written in lowercase letters with any space characters replaced by underscores. Examples: The field "Title" from the "Project" category becomes `project.title` and the "Gravity Y" field from the "Physics" category becomes `physics.gravity_y`.
:::


## Sections and settings

Below are all the available settings, arranged by category.

### Project

#### Title
The title of the application.

#### Version
The version of the application.

#### Publisher
Publisher name.

#### Developer
Developer name.

#### Write Log File
Controls when the engine writes a log file. Options:

- "Never": Do not write a log file.
- "Debug": Write a log file only for Debug builds.
- "Always": Write a log file for both Debug and Release builds.

If running more than one instance from the editor the file will be named *instance_2_log.txt* with `2` being the instance index. If running a single instance or from a bundle the file will be named *log.txt*. The location of the log file will be one of the following paths (tried in order):

1. The path specified in *project.log_dir* (hidden setting)
2. The system log path:
  * macOS/iOS: `NSDocumentDirectory`
  * Android: `Context.getExternalFilesDir()`
  * Others: Application root
3. The application support path
  * macOS/iOS: `NSApplicationSupportDirectory`
  * Windows: `CSIDL_APPDATA` (e.g. `C:\Users\<username>\AppData\Roaming`)
  * Android: `Context.getFilesDir()`
  * Linux: `HOME` environment variable

#### Minimum Log Level
Specify the minimum log level for the logging system. Only logs at or above this level will be shown.

#### Compress Archive
Enables archive compression in the legacy workflow. Projects using an [archive manifest](/manuals/archive-manifest/) set file compression on Base and each named package.

#### Dependencies
A list of URLs to the project *Library URL*s. Refer to the [Libraries manual](/manuals/libraries/) for more information.

#### Dependencies Metadata
`project.dependencies_metadata` includes metadata about library dependencies in the runtime bundle. Disabled by default. The metadata can be read at runtime using `sys.load_resource("/.internal/dependencies.json")`.

#### Custom Resources
`custom_resources`
:[Custom Resources](../shared/custom-resources.md)

Loading custom resources is covered in more detail in the [File Access manual](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

Paths contributed by extensions through `custom_resources.default` in `ext.properties` are combined with this setting. See [extension custom resources](/manuals/extensions/#custom-resources) for an example.

#### Bundle Resources
`bundle_resources`
:[Bundle Resources](../shared/bundle-resources.md)

Loading bundle resources is covered in more detail in the [File Access manual](/manuals/file-access/#how-to-access-files-bundled-with-the-application).

#### Bundle Exclude Resources
`bundle_exclude_resources`
A comma separated list of resources that should not be included in the bundle. That is, they're removed from the result of the collection of the `bundle_resources` step.

---

### Bootstrap

#### Main Collection
File reference of the collection to use for starting the application, `/logic/main.collection` by default.

#### Render
Which render setup file to use, which defines the render pipeline, `/builtins/render/default.render` by default.

---

### Archive

#### Manifest {#archive-manifest}
`archive.manifest` selects an `.archivemanifest` resource containing package rules, compression presets, and the external package output directory. See the [Archive manifests manual](/manuals/archive-manifest/) for setup and bundling. Clear any explicit `liveupdate.settings` selection before assigning a manifest.

---

### Library

#### Include Dirs
A space separated list of directories that should be shared from your project via library sharing. Refer to the [Libraries manual](/manuals/libraries/) for more information.

#### Defold Min Version
`library.defold_min_version` specifies the minimum Defold/Bob version required to use this project as a library, for example `1.11.2`. Leave empty to specify no minimum version.

---

### Engine

#### Run While Iconified
Allow the engine to continue running while the application window is iconified (desktop platforms only).

#### Fixed Update Frequency
The update frequency of the `fixed_update(self, dt)` lifecycle function. In Hertz.

#### Max Time Step
If the time step becomes too large during a single frame, it will be capped to this max value. Seconds.

---

### Display

On desktop platforms, engine windows opened from the editor can restore a size saved during an earlier run. Choose <kbd>Debug ▸ Reset Simulated Resolution</kbd> to clear remembered sizes and return to the configured size while keeping saved window positions. See [engine window placement and reset](/manuals/editor/#engine-window-placement) for details.

#### Width
The width in pixels of the application window.

#### Height
The height in pixels of the application window.

#### High Dpi
Creates a high dpi back buffer on displays that support it. Typically the game will render in double the resolution than what is set in the *Width* and *Height* settings, which will still be the logical resolution used in scripts and properties.

On HTML5, use [Min Pixel Ratio](#min-pixel-ratio) and [Max Pixel Ratio](#max-pixel-ratio) to bound the rendering scale when this setting is enabled.

#### Samples
The number of samples used for anti-aliasing. The default value of `0` disables anti-aliasing.

This setting controls the window. Offscreen [multisampled render targets](/manuals/render/#multisampled-render-targets) have their own sample count.

#### Fullscreen
Check if the application should start full screen. If unchecked, the application runs windowed.

#### Update Frequency
The desired frame rate in Hertz. Set to 0 for variable frame rate. A value larger than 0 will result in a fixed frame rate capped at runtime towards the actual frame rate (which means that you cannot update the game loop twice in an engine frame). Use [`sys.set_update_frequency(hz)`](https://defold.com/ref/sys/?q=set_update_frequency#sys.set_update_frequency:frequency) to change this value at runtime. This setting also works in headless builds.

#### Swap interval
This integer value controls how the application deals with vsync. 0 disables vsync, and the default value is 1. When using an OpenGL adapter, this value sets the number of frames the window should [update between buffer swaps](https://www.khronos.org/opengl/wiki/Swap_Interval). For Vulkan, there is no built-in concept of swap interval, the value instead controls if vsync should be enabled or not.

#### Vsync
Legacy compatibility setting. This setting is deprecated; use **Swap Interval** for new projects. If disabled, it forces the effective swap interval to `0`. If enabled, **Swap Interval** determines the effective value.

#### Display Profiles
Specifies which display profiles file to use, `/builtins/render/default.display_profilesc` by default. Learn more in the [GUI Layouts manual](/manuals/gui-layouts/#creating-display-profiles).

#### Dynamic Orientation
Check if the app should dynamically switch between portrait and landscape on device rotation. Note that the development app does not currently respect this setting.

#### Display Device Info
Output GPU info to console at startup.

---

### Render

#### Clear Color Red
Clear color red channel, used by the render script and when the window is created.

#### Clear Color Green
Clear color green channel, used by the render script and when the window is created.

#### Clear Color Blue
Clear color blue channel, used by the render script and when the window is created.

#### Clear Color Alpha
Clear color alpha channel, used by the render script and when the window is created.

#### GPU-Driven Instancing {#gpu-driven-instancing}
On supported devices, Defold uses GPU culling and indirect draws for [eligible model instances](/manuals/material/#instancing) by default. If the device lacks support or you set `render.gpu_driven_instancing` to `0`, Defold uses CPU culling and direct draws.

#### Vector Font Bands {#vector-font-bands}
`render.vector_font_bands` sets the number of curve bands per axis for [vector fonts](/manuals/font/#vector-fonts). More bands can reduce fragment shader work but use more glyph cache space. Values outside `1`–`32` trigger a warning at runtime and fall back to the default of `8`.

---

### Physics

#### Max Collision Object Count
Max number of collision objects.

#### Type
Which type of physics to use, `2D` or `3D`.

#### Gravity X
World gravity along x-axis. In meters per second.

#### Gravity Y
World gravity along y-axis. In meters per second.

#### Gravity Z
World gravity along z-axis. In meters per second.

#### Debug
Check if physics should be visualized for debugging.

#### Debug Alpha
Alpha component value for visualized physics, `0`--`1`.

#### World Count
Max number of concurrent physics worlds, `4` by default. If you load more than 4 worlds simultaneously through collection proxies you need to increase this value. Be aware that each physics world allocates a fair amount of memory.

#### Scale
Tells the physics engine how to scale the physics worlds in relation to the game world for numerical precision, `0.01`--`1.0`. If the value is set to `0.02`, it means that the physics engine will view 50 units as 1 meter ($1 / 0.02$).

#### Allow Dynamic Transforms
Check if the physics engine should apply the transform of a game object to any attached collision object components. This can be used to move, scale and rotate collision shapes, even those that are dynamic.

#### Use Fixed Timestep
Check if the physics engine should use fixed and framerate independent updates. Use this setting in combination with the `fixed_update(self, dt)` lifecycle function and the `engine.fixed_update_frequency` project setting to interact with the physics engine at regular intervals. For new projects the recommended setting is `true`.

#### Debug Scale
How big to draw unit objects in physics, like triads and normals.

#### Max Collisions
How many collisions that will be reported back to the scripts.

#### Max Contacts
How many contact points that will be reported back to the scripts.

#### Contact Impulse Limit
Ignore contact impulses with values less than this setting.

#### Ray Cast Limit 2d
The max number of 2d ray cast requests per frame.

#### Ray Cast Limit 3d
The max number of 3d ray cast requests per frame.

#### Trigger Overlap Capacity
The maximum number of overlapping physics triggers.

#### Velocity Threshold
Minimum velocity that will result in elastic collisions.

#### Max Fixed Timesteps
Maximum number of Bullet 3D simulation substeps per update. It limits catch-up work after a slow frame and also affects Bullet when **Use Fixed Timestep** is disabled. See [Box3D](/manuals/project-settings/#box3d) for its solver settings.

---

### Graphics

#### Default Texture Min Filter
Specifies which filtering to use for minification filtering.

#### Default Texture Mag Filter
Specifies which filtering to use for magnification filtering.

#### Max Draw Calls
The max number of render calls.

#### Max Render Commands {#max-render-commands}
The maximum number of commands a render script can record in a single frame (default `1024`, minimum `1`). Every render script call that is recorded for the frame counts as one command: draws, clears, state changes, viewport and render target changes, material and texture switches and so on. If a frame records more commands than this, a Lua error ("Command buffer is full") is raised and the whole frame is not rendered, including the commands recorded before the limit was reached. In release builds no error message is printed. Increase the value for render scripts that do many passes in one frame, for example rendering several cube map faces or shadow passes. A higher value preallocates more memory.

#### Max Characters:
The number of characters preallocated in the text rendering buffer, i.e. the number of characters that can be displayed each frame.

#### Max Font Batches
The maximum number of text batches that can be displayed each frame.

#### Max Debug Vertices
The maximum number of debug vertices. Used for physics shape rendering among other things.

#### Texture Profiles
The texture profiles file to use for this project, `/builtins/graphics/default.texture_profiles` by default.

#### Enable Depth and Stencil Buffers {#depth-stencil-enable}
The main framebuffer includes depth and stencil buffers by default. Set `graphics.depth_stencil_enable` to `0` only if you draw to the screen without depth testing or stencil clipping. If a render script requests either operation with the buffers disabled, Defold warns once per graphics context and continues rendering color. Offscreen render targets use their own buffers.

#### Verify Graphics Calls
Verify the return value after each graphics call and report any errors in the log.

#### WebGL Version Hint
`graphics.webgl_version_hint` selects the WebGL context version to request for HTML5. Valid values are `1` (WebGL 1) and `2` (WebGL 2, the default). Set it to `1` to target or test WebGL 1 even on a browser that supports WebGL 2. Disable [Exclude GLES 2.0](#exclude-gles-20) when targeting WebGL 1 so the required shaders are included.

#### OpenGL Version Hint
OpenGL context version hint. If a specific version is selected, this will be used as the minimum version required (does not apply to OpenGL ES).

#### OpenGL Core Profile Hint
Set the 'core' OpenGL profile hint when creating the context. The core profile removes all deprecated features from OpenGL, such as immediate mode rendering. Does not apply to OpenGL ES.

#### Vulkan Version Major
`graphics.vulkan_version_major` is the Vulkan context/API major version hint. This applies only when the Vulkan graphics backend is selected. The default is `1`.

#### Vulkan Version Minor
`graphics.vulkan_version_minor` is the Vulkan context/API minor version hint. This applies only when the Vulkan graphics backend is selected. The default is `0`.

---

### Shader

#### Exclude GLES 2.0
`shader.exclude_gles_sm100` excludes shaders for OpenGLES 2.0 and WebGL 1.0. Enabled by default (`1`).

To target these graphics APIs or allow fallback to them, uncheck **Shader ▸ Exclude GLES 2.0** in *game.project*, or set:

```ini
[shader]
exclude_gles_sm100 = 0
```

Projects that do not explicitly set this option use the default. Set it to `0` explicitly if the project needs OpenGLES 2.0 or WebGL 1.0 support.

#### GLSL ES Default Precision Float
`shader.glsl_es_default_precision_float` sets the default global precision qualifier for floating-point values in cross-compiled GLSL ES shaders. Valid values are `mediump` and `highp`; the default is `mediump`.

#### GLSL ES Default Precision Int
`shader.glsl_es_default_precision_int` sets the default global precision qualifier for integer values in cross-compiled GLSL ES shaders. Valid values are `mediump` and `highp`; the default is `highp`.

---

### Input

#### Repeat Delay
Seconds to wait before a held down input should start repeating itself.

#### Repeat Interval
Seconds to wait between each repetition of a held down input.

#### Gamepads
File reference of the gamepads config file, which maps gamepad signals to OS, `/builtins/input/default.gamepads` by default.

#### Gamepad Database
`input.gamepad_database` selects an SDL-format gamepad mapping database (`.txt`). The default is `/builtins/input/gamecontrollerdb.txt`. Its mappings are combined with the *Gamepads* file when building the project.

#### Gamepad Deadzone
`input.gamepad_deadzone` sets the runtime dead zone applied to mappings from the SDL gamepad database. The default is `0.2`.

#### Game Binding
File reference of the input config file, which maps hardware inputs to actions, `/input/game.input_binding` by default.

#### Use Accelerometer
Check to make the engine receive accelerator input events each frame. Disabling accelerometer input may give some performance benefit.

---

### Resource

#### Http Cache
If checked, a HTTP cache is enabled for faster loading of resources over the network to the running engine on device.

#### Uri
Where to find the project build data, in URI format.

#### Max Resources
The max number of resources that can be loaded at the same time.

#### Profile
`resource.profile` enables resource loading timings and INFO-level logs for each completed or failed load. Disabled by default (`0`). Enable it (`1`) before launching the game to measure startup loads. The resource profiler shows retained initial-load measurements for currently loaded resources; click **Capture**, then **Show load times** to inspect them. See [Resource loading times](/manuals/profiling/#resource-loading-times) for the timing columns and how to interpret them.

---

### Network

#### Http Timeout
The HTTP timeout in seconds. Set to `0` to disable timeout.

#### Http Thread Count
The number of worker threads for the HTTP service.

#### Http Cache Enabled
Check to enable the HTTP cache for network requests (using `http.request()`. The HTTP cache will store the response associated with a request and reuse the stored response for subsequent requests. The HTTP cache supports the `ETag` and `Cache-Control: max-age` HTTP response headers.

#### SSL Certificates
File containing SSL root certificates to use when verifying the certificate chain during SSL handshakes.

---

### Collection

#### Max Instances
Max number of game object instances in a collection, `1024` by default. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Max Input Stack Entries
Max number of game objects in the input stack.

---

### Sound

#### Gain
Global gain (volume), `0`--`1`.

#### Use Linear Gain
If enabled, gain is linear. If disabled, uses an exponential curve.

#### Max Sound Data
Max number of sound resources, i.e the number of unique sound files at runtime.

#### Max Sound Buffers
(Currently not used) Max number of concurrent sound buffers.

#### Max Sound Sources
(Currently not used) Max number of concurrently playing sounds.

#### Max Sound Instances
Max number of concurrent sound instances, i.e. actual sounds played at the same time.

#### Max Component Count
Max number of sound components per collection.

#### Sample Frame Count
Number of samples used for each audio update. 0 means automatic (1024 for 48 kHz, 768 for 44.1 kHz).

#### Use Thread
If checked, the sound system will use threads for sound playback to reduce risk of stutter when the main thread is under heavy load.

#### Stream Enabled
Enable [sound streaming](/manuals/sound-streaming/) to load audio from the resource archive in chunks.

#### Stream Cache Size
The shared sound cache holds up to `2097152` bytes by default. The first chunk of each streamed sound stays in the cache. Allow extra space for the chunks needed during playback.

#### Stream Chunk Size
The number of bytes to read per chunk after the initial preload.

#### Stream Preload Size
The number of bytes to preload from each sound in the archive. Sounds that fit in this first chunk load in full.

---

### Sprite

#### Max Count
Max number of sprites per collection. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Subpixels
Check to allow sprites to appear unaligned with respect to pixels.

---

### Tilemap

#### Max Count
Max number of tile maps per collection. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Max Tile Count
Max number of concurrent visible tiles per collection.

---

### Spine

#### Max Count
Max number of spine model components. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### Mesh

#### Max Count
Max number of mesh components per collection. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### Model

#### Max Count
Max number of model components per collection. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Split Meshes
Split meshes with more than 65536 vertices into new meshes.

#### Max Bone Matrix Texture Width
Maximum width of the bone matrix texture. Only the size needed for animations is used, rounded up to nearest power-of-two.

#### Max Bone Matrix Texture Height
Maximum height of the bone matrix texture. Only the size needed for animations is used, rounded up to nearest power-of-two.

#### Max Morph Target Texture Width
`model.max_morph_target_texture_width` sets the maximum width in pixels of the texture generated per mesh for morph target position, normal, and tangent deltas. The default is `1024`.

#### Max Morph Target Texture Height
`model.max_morph_target_texture_height` sets the maximum height in pixels of the texture generated per mesh for morph target position, normal, and tangent deltas. The default is `1024`.

---

### Light

#### Max Count {#light-max-count}
`light.max_count` sets the maximum number of light components, `64` by default. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### GUI

#### Max Count
Max number of GUI components. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Max Particle Count
The max number of concurrent particles in GUI.

#### Max Particlefx Count
`gui.max_particlefx_count` sets the maximum number of particle FX nodes per collection. The default is `64`.

#### Max Animation Count
The max number of active animations in gui.

#### Safe Area Mode
`gui.safe_area_mode` selects which safe-area insets affect GUI adjustment:

- `none` (default): Ignore the insets.
- `long`: Apply left/right insets in landscape and top/bottom insets in portrait.
- `short`: Apply top/bottom insets in landscape and left/right insets in portrait.
- `both`: Apply all four insets.

A GUI script can override the mode for its scene with [`gui.set_safe_area_mode()`](/ref/gui/#gui.set_safe_area_mode). See the [safe area guidance](/manuals/porting-guidelines/#mobile-phones-and-notch-and-hole-punch-cameras) for platform support and custom layouts.

---

### Label

#### Max Count
Max number of labels. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Subpixels
Check to allow labels to appear unaligned with respect to pixels.

---

### Particle FX

#### Max Count
`particle_fx.max_count` sets the maximum number of particle FX components, `64` by default. [(See information about component max count optimizations)](#component-max-count-optimizations).

#### Max Emitter Count
`particle_fx.max_emitter_count` sets the maximum number of concurrent particle FX emitters. The default is `64`.

#### Max Particle Count
The max number of concurrent particles. This limits the GPU vertex buffer size, `1024` particles by default.

#### Max Particle Buffer Count
`particle_fx.max_particle_buffer_count` sets the maximum number of particles per upload to the GPU. This limits the CPU buffer used to generate particle vertices. The default is `1024`.

---

### Box2D

#### Velocity Iterations
Number of velocity iterations for the Box2D 2.2 physics solver.

#### Position Iterations
Number of position iterations for the Box2D 2.2 physics solver.

#### Sub Step Count
Number of sub-steps for the Box2D 3.x physics solver.

#### Worker Count
Use `box2d.worker_count` to set how many background worker threads Defold spawns per physics world in Box2D 3.x.
By default (`0`), Defold runs physics on the calling thread. If you enter a value between `1` and `31`, Defold creates that many workers to share the load alongside the main thread, always finishing each physics tick before continuing gameplay. Because Defold reads this setting only at startup, you cannot change it at runtime. On platforms that don't support multithreading, Defold falls back to the calling thread.

See [Box2D worker threads manual](/manuals/physics/#box2d-worker-threads) for platform support and performance guidance.

---

### Box3D

#### Sub Step Count {#box3d-sub-step-count}

`box3d.sub_step_count` sets the number of solver substeps per Box3D physics update. The default is `2`, and the minimum is `1`. Increasing this value can improve contact stability and costs more CPU time. [Use Fixed Timestep](#use-fixed-timestep) and [Fixed Update Frequency](#fixed-update-frequency) control the timing of the physics updates.

#### Worker Count {#box3d-worker-count}

`box3d.worker_count` sets the number of background workers per Box3D world, in addition to the calling thread. The default is `0`, and the range is `0`–`31`. Targets without worker support run the solver on the calling thread.

For HTML5, use the [threaded WebAssembly target](/manuals/html5/#creating-html5-bundle) (`wasm_pthread-web`) and preallocate enough workers for the physics worlds that can be active at the same time.

---

### Collection proxy

#### Max Count
Max number of collection proxies. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### Collection factory

#### Max Count
Max number of collection factories. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### Factory

#### Max Count
Max number of game object factories. [(See information about component max count optimizations)](#component-max-count-optimizations).

---

### iOS

#### Use High Refresh Rate
`ios.use_high_refresh_rate` lets the game request refresh rates above 60 Hz on supported displays. It is disabled by default. The engine requests [Display → Update Frequency](#update-frequency), or the display maximum when that value is `0`. See [high refresh rates on iOS](/manuals/ios/#high-refresh-rates).

#### Home Indicator Mode
`ios.home_indicator_mode` controls system gestures at the screen edges and whether the game requests automatic hiding of the Home Indicator.

| Value | System gestures | Request automatic hiding |
|-------|-----------------|--------------------------|
| `deferred` (default) | Protects all screen edges by deferring system gestures. Returning Home requires two swipes. | No |
| `system` | Uses normal system gestures, allowing a single swipe to return Home. | No |
| `auto_hide` | Uses normal system gestures, allowing a single swipe to return Home. | Yes |

iOS controls the indicator's actual visibility. Automatic hiding is a request, and on iOS 26 and later the system may hide the indicator in both `system` and `auto_hide` modes. See [Home Indicator behavior](/manuals/ios/#home-indicator-behavior) for a configuration example.

#### App Icon 57x57--180x180
Image file (.png) to use as application icon at given width and height dimensions `W` &times; `H`.

#### Launch Screen
Storyboard file (.storyboard). Learn more about how to create one in the [iOS manual](/manuals/ios/#creating-a-storyboard).

#### Icons Asset
The icons asset file (.car) containing app icons.

#### Prerendered Icons
(iOS 6 and earlier) Check if your icons are prerendered. If this is unchecked the icons will get a glossy highlight added automatically.

#### Bundle Identifier
The bundle identifier lets iOS recognize any updates to your app. Your bundle ID must be registered with Apple and be unique to your app. You cannot use the same identifier for both iOS and macOS apps. Must consist of two or more segments separated by a dot. Each segment must start with a letter. Each segment must only consist of alphanumeric letters, the underscore or hyphen (-) character (see [`CFBundleIdentifier`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Bundle Name
The bundle short name (15 characters) (see [`CFBundleName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)).

#### Bundle Version
The bundle version, either a number or x.y.z. (see [`CFBundleVersion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Info.plist
A [custom `Info.plist`](/manuals/ios/#custom-infoplist-and-local-target-discovery) replaces `/builtins/manifests/ios/Info.plist` when you bundle your app. Update custom files manually. Remove XML comments or convert them to Mustache comments.

#### Privacy Manifest
The Apple Privacy Manifest for the application. The field will default to `/builtins/manifests/ios/PrivacyInfo.xcprivacy`.

#### Custom Entitlements
If specified, the entitlements in the supplied provisioning profile (`.entitlements`, `.xcent`, `.plist`) will be merged with the entitlements from the provisioning profile supplied when bundling the application.

#### Default Language
The language used if the application doesn't have user's preferred language in `Localizations` list (see [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Use the two-letter ISO 639-1 standard if preferred language is available there or the three-letter ISO 639-2.

#### Localizations
This field contains comma-separated strings identifying the language name or ISO language designator of the supported localizations (see [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Android

#### App Icon 36x36--192x192
Image file (.png) to use as application icon at given width and height dimensions `W` &times; `H`.

#### Push Icon Small--LargeXxxhdpi
Image files (.png) to be used as custom push notification icon on Android. The icons will automatically be used for both local or remote push notifications. If not set the application icon will be used by default.

#### Push Field Title
Specifies which payload JSON field should be used as notification title. Leaving this setting empty makes the pushes default to the application name as title.

#### Push Field Text
Specifies which payload JSON field should be used as notification text. If left empty, the text in the field `alert` is used, just as on iOS.

#### Version Code
An integer value indicating the version of the app. Increase the value for each subsequent update.

#### Minimum SDK Version
The minimum API Level required for the application to run (`android:minSdkVersion`).

#### Target SDK Version
The API Level that the application targets (`android:targetSdkVersion`).

#### Package
Package identifier. Must consist of two or more segments separated by a dot. Each segment must start with a letter. Each segment must only consist of alphanumeric letters or the underscore character.

#### GCM Sender Id
Google Cloud Messaging Sender Id. Set this to the string assigned by Google to enable push notifications.

#### FCM Application Id
Firebase Cloud Messaging Application Id.

#### Manifest
If set, use the specified Android manifest XML file when bundling. A custom manifest replaces Defold's built-in base manifest. Native-extension manifest fragments are still merged into it, but later changes to the built-in base manifest are not inherited automatically, so compare custom manifests with the current built-in manifest when upgrading. For games, set `android:appCategory="game"` on the `<application>` element. For non-game applications, set `android:appCategory` only if one of Android's defined [application categories](https://developer.android.com/guide/topics/manifest/application-element#appCategory) accurately describes the app.

#### Iap Provider
Specifies which store to use. Valid options are `Amazon` and `GooglePlay`. Refer to [extension-iap](/extension-iap/) for more information.

#### Input Method
Specifies which method to use to get keyboard input on Android devices. Valid options are `KeyEvent` (old method) and `HiddenInputField` (new).

#### Immersive Mode
If set, hides the navigation and status bars and lets your app capture all touch events on the screen.

#### Display Cutout
Extend to display cutout.

#### Debuggable
Whether or not the application can be debugged using tools such as [GAPID](https://github.com/google/gapid) or [Android Studio](https://developer.android.com/studio/profile/android-profiler). This will set the `android:debuggable` flag in the Android manifest ([official documentation](https://developer.android.com/guide/topics/manifest/application-element#debug)).

#### R8 Keep Rules
`android.r8_keep_rules` selects a `.keep` file to enable R8 shrinking, optimization and obfuscation of Java code in Android builds. Leave the setting empty to use D8 without shrinking.

With a compatible Extender build server, this also removes unused Android resources. Resources loaded dynamically may need separate [XML keep rules](/manuals/android/#keeping-android-resources).

Select `/builtins/manifests/android/dmengine.keep` to use Defold's default rules directly. Extensions supply their own [keep rules](/manuals/extensions/#r8-keep-rules-for-android), which are combined with this file.

Only copy the built-in file into your project if you need to add project-specific rules. Preserve the built-in rules in the copy: selecting a custom file replaces the complete project rule set.

See the [Android manual](/manuals/android/#shrinking-java-code-with-r8) for enabling R8 and retaining its obfuscation mapping with a release bundle.

#### Extract Native Libraries
Specifies whether the package installer extracts native libraries from the APK to the file system. If set to `false`, your native libraries are stored uncompressed in the APK. Although your APK might be larger, your application loads faster because the libraries load directly from the APK at runtime. This will set the `android:extractNativeLibs` flag in the Android Manifest ([official documentation](https://developer.android.com/guide/topics/manifest/application-element#extractNativeLibs)).

---

### macOS

#### App Icon
Bundle icon file (.icns) to use as application icon on macOS.

#### Info.plist
If set, use the specified info.plist file when bundling.

#### Privacy Manifest
The Apple Privacy Manifest for the application. The field will default to `/builtins/manifests/osx/PrivacyInfo.xcprivacy`.

#### Custom entitlements {#osx-entitlements}
Set `osx.entitlements` to an XML property list (`.entitlements`, `.xcent` or `.plist`) to add or override signing entitlements for the selected build variant. Leave it empty to keep the defaults.

#### Bundle Identifier
The bundle identifier lets macOS recognize updates to your app. Your bundle ID must be registered with Apple and be unique to your app. You cannot use the same identifier for both iOS and macOS apps. Must consist of two or more segments separated by a dot. Each segment must start with a letter. Each segment must only consist of alphanumeric letters, the underscore or hyphen (-) character.

#### Bundle Name {#osx-bundle-name}
`osx.bundle_name` specifies the short bundle name (`CFBundleName`), limited to 15 characters.

#### Bundle Version {#osx-bundle-version}
`osx.bundle_version` specifies the build number (`CFBundleVersion`), either a number or `x.y.z`. The default is `1`.

#### Default Language
The language used if the application doesn't have user's preferred language in `Localizations` list (see [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Use the two-letter ISO 639-1 standard if preferred language is available there or the three-letter ISO 639-2.

#### Localizations
This field contains comma-separated strings identifying the language name or ISO language designator of the supported localizations (see [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Windows

#### App Icon
Image file (.ico) to use as application icon on Windows. Read more about how to create a .ico file in the [Windows manual](/manuals/windows).

---

### HTML5

Refer to the [HTML5 platform manual](/manuals/html5/) for more information about many of these options.

#### Heap Size
Heap size in megabytes for Emscripten to use.

#### .html Shell
Use the specified template HTML file when bundling. By default `/builtins/manifests/web/engine_template.html`.

#### Custom .css
Use the specified theme CSS file when bundling. By default `/builtins/manifests/web/light_theme.css`.

#### Splash Image
If set, use the specified splash image on startup when bundling instead of Defold logo.

#### Archive Location Prefix
When bundling for HTML5 game data is split up into one or more archive data files. When the engine starts the game, these archive files are read into memory. Use this setting to specify the location of the data.

#### Archive Location Suffix
Suffix to be appended to the archive files. Useful to, for instance, force non-cached content from a CDN (`?version2` for example).

#### Engine Arguments
List of arguments that will be passed to the engine.

#### Wasm Streaming
Enable streaming of the wasm file (faster and uses less memory, but requires the `application/wasm` MIME type).

#### Show Fullscreen Button
Enables Fullscreen Button in `index.html` file.

#### Show Made With Defold
Enables Made With Defold link in `index.html` file.

#### Show Console Banner
When enabled this option will print information about the engine and engine version in the browser console (using `console.log()`) when the engine starts.

#### Scale Mode
Specifies which method to use to scale the game canvas.

#### Min Pixel Ratio
`html5.min_pixel_ratio` sets the minimum number of canvas render pixels per CSS pixel when [High Dpi](#high-dpi) is enabled. The default is `0`, which disables the lower bound. Positive fractional values are supported, including values below `1`.

#### Max Pixel Ratio
`html5.max_pixel_ratio` sets the maximum number of canvas render pixels per CSS pixel when [High Dpi](#high-dpi) is enabled. The default is `0`, which disables the upper bound. Positive fractional values are supported, including values below `1`.

Both limits must be finite, non-negative numbers. When both bounds are enabled, the minimum must not exceed the maximum. With *High Dpi* disabled, the ratio is `1` and neither bound is applied. These limits affect rendering resolution while preserving the canvas's CSS display size. See [Pixel ratio limits](/manuals/html5/#pixel-ratio-limits) for a configuration example.

#### Retry Count
The number of retries after a failed download during startup, including network errors, failed HTTP statuses and size mismatches in the engine's JavaScript or WebAssembly file. The initial request is separate. Archive-file verification has its own retry limit; see [download verification](/manuals/html5/#download-verification) and `Retry Time`.

#### Retry Time
The number of seconds to wait between attempts to download a file when the download failed (see `Retry Count`).

#### Verify Downloaded File Size
`html5.verify_downloaded_file_size` checks downloaded engine and archive files against their expected sizes. Enabled by default (`true`). Set it to `false` only if a server, proxy or CDN intentionally rewrites files and changes their sizes. Failed verification causes download retries before startup fails. The retry limits differ for engine downloads and archive-file verification; see [download verification](/manuals/html5/#download-verification).

#### Transparent Graphics Context
Check if you want the graphics context to have a transparent backdrop.

---

### IAP

#### Auto Finish Transactions
Check to automatically finish IAP transactions. If unchecked, you need to explicitly call `iap.finish()` after a successful transaction.

---

### Live update

#### Enabled {#liveupdate-enabled}
`liveupdate.enabled` enables the Live update system at runtime. Enabled by default. Use [archive manifests](/manuals/archive-manifest/) to package content and [Live update scripting](/manuals/live-update-scripting/) to download and mount it.

#### Settings
Deprecated. `liveupdate.settings` selects a legacy settings resource for content selected by collection proxy **Exclude** properties. Use [Archive → Manifest](#archive-manifest) to configure packages. Explicitly selecting both `liveupdate.settings` and `archive.manifest` is an error.

---

### Native extension

#### _App Manifest_
If set, use the app manifest to customize the engine build. This allows you to remove unused parts from the engine to decrease the final binary size. Learn how to exclude unused feature [in the application manifest manual](/manuals/app-manifest).

---

### Debugger

These settings control [debugger connections](/manuals/debugging-game-logic/#native-dap-connections) in native debug and headless builds. Release and Web builds do not support attaching the debugger. Add these settings by editing *game.project* as text, or use [configuration overrides on engine startup](#setting-config-values-on-engine-startup). They are not shown in the project settings form. The editor configures the connection automatically when you use <kbd>Debug ▸ Start/Attach</kbd>.

For example, to start a local listener and wait for a client to configure breakpoints before startup scripts run:

```ini
[debugger]
enabled = 1
address = 127.0.0.1
port = 8172
wait = 1
```

#### Enabled {#debugger-enabled}
`debugger.enabled` starts the listener during engine startup when set to `1`. Disabled by default (`0`). A running game can also start the listener with [`debugger.start()`](/manuals/debugging-game-logic/#enabling-the-listener-while-running).

#### Address {#debugger-address}
`debugger.address` is the IPv4 address on which the listener accepts connections. The default, `127.0.0.1`, accepts local connections only. Use a device interface address or `0.0.0.0` for [remote connections](/manuals/debugging-game-logic/#remote-targets).

#### Port {#debugger-port}
`debugger.port` is the TCP listening port, from `0` to `65535`. The default is `8172`. Set it to `0` to select an available port, which the engine reports in its log.

#### Wait {#debugger-wait}
`debugger.wait` makes the engine wait for the client to finish configuring the debug session, including breakpoints, before running startup scripts. Disabled by default (`0`). Set it to `1` together with `debugger.enabled=1` to debug startup code. Starting the listener later with `debugger.start()` does not wait or pause the game. See the [startup and attach guide](/manuals/debugging-game-logic/#native-dap-connections).

---

### Profiler

The App Manifest **Profiler** setting controls whether profiler code is linked into debug and release builds. The settings below control the runtime behavior of profiler code that is present in the selected build. See the [Profiling manual](/manuals/profiling/) for details.

#### Enabled
Enable the in-game profiler.

#### Track Cpu
CPU usage sampling is enabled by default in debug builds. Enable this setting when CPU sampling is also needed in a release build that includes profiler support through the App Manifest.

#### Track Detailed Memory
`profiler.track_detailed_memory` enables detailed memory sampling in the profiler. Disabled by default. This can be expensive on HTML5.

#### Sleep Between Server Updates
Number of milliseconds to sleep between server updates.

#### Performance Timeline Enabled
Enable in-browser performance timeline (HTML5 only).

#### Max Sample Count
`profiler.max_sample_count` is the maximum number of profiler samples recorded per thread per frame. The default is `4096` and the minimum is `128`. Increase this only when a legitimate profile exceeds the limit; first check native-extension profiling code for mismatched scope begin/end calls.

---

## Setting config values on engine startup

When the engine starts, it is possible to provide config values from the command line that override the *game.project* settings:

```bash
# Specify a bootstrap collection
$ dmengine --config=bootstrap.main_collection=/my.collectionc

# Set two custom config values
$ dmengine --config=test.my_value=4711 --config=test2.my_value2=foobar
```

Custom values can---just like any other config value---be read with the matching function described under [Runtime access](#runtime-access):

```lua
local my_value = sys.get_config_number("test.my_value")
local my_value2 = sys.get_config_string("test.my_value2")
local my_flag = sys.get_config_boolean("test.my_flag", false)
```


:[Component max count optimizations](../shared/component-max-count-optimizations.md)


## Custom project settings

It is possible to define custom settings for the main project or for a [native extension](/manuals/extensions/). Custom settings for the main project must be defined in a `game.properties` file in the project root. Files named `ext.properties` are discovered anywhere in the project and fetched library dependencies; they do not require a neighboring `ext.manifest`. All discovered extension metadata is merged, after which the root `game.properties` file is applied and can override it.

The settings file uses the same INI format as *game.project* and property attributes are defined using a dot notation with a suffix:

```
[my_category]
my_property.private = 1
...
```

The default meta file that is always applied is available [here](https://github.com/defold/defold/blob/dev/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/meta.properties)

The following attributes are currently available:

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
Additionally, you can set the following attributes on a setting category:
```
[my_extension]
// `group` - game.project category group, e.g. Main, Platforms, Components, Runtime, Distribution
group = Runtime
// `title` - displayed category title
title = My Awesome Extension
// `help` - displayed category help
help = Settings for My Awesome Extension
```


Both Bob and the Editor parse these metadata files. The Editor uses them to create the corresponding fields, choices, validation, and help tooltips in the *game.project* viewer.
