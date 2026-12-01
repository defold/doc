---
title: Defold HTML5平台开发
brief: 本手册描述了创建HTML5游戏的过程，以及已知问题和局限性。
---

# HTML5开发 {#html5-development}

Defold支持通过常规打包菜单为HTML5平台构建游戏，与其他平台一样。此外，生成的游戏会嵌入到一个常规HTML页面中，该页面可以通过简单的模板系统进行样式设置。

*game.project* 文件包含了 HTML5 相关设置:

![Project settings](images/html5/html5_project_settings.png)

## 堆大小 {#heap-size}

Defold对HTML5的支持由Emscripten驱动（参见http://en.wikipedia.org/wiki/Emscripten）。简而言之，它为应用程序运行的堆创建了一个内存沙箱。默认情况下，引擎分配了大量的内存（256MB）。这对于典型游戏来说应该绰绰有余。作为优化过程的一部分，您可以选择使用较小的值。为此，请按照以下步骤操作：

1. 将*heap_size*设置为您偏好的值。它应以兆字节表示。
2. 创建您的HTML5包（见下文）

## 测试HTML5构建 {#testing-html5-build}

对于测试，HTML5构建需要一个HTTP服务器。如果您选择<kbd>Project ▸ Build HTML5</kbd>，Defold会为您创建一个。

![Build HTML5](images/html5/html5_build_launch.png)

如果您想测试您的包，只需将其上传到远程HTTP服务器或在包文件夹中创建本地服务器，例如，使用python：
Python 2：

```sh
python -m SimpleHTTPServer
```

Python 3：

```sh
python -m http.server
```

或者

```sh
python3 -m http.server
```

::: important
您不能通过在浏览器中打开`index.html`文件来测试HTML5包。这需要HTTP服务器。
:::

::: important
如果您在控制台中看到`"wasm streaming compile failed: TypeError: Failed to execute 'compile' on 'WebAssembly': Incorrect response MIME type. Expected 'application/wasm'."`错误，您必须确保您的服务器对`.wasm`文件使用`application/wasm` MIME类型。
:::

## 创建HTML5包 {#creating-html5-bundle}

使用Defold创建HTML5内容很简单，并且遵循与所有其他支持平台相同的模式：从菜单中选择<kbd>Project ▸ Bundle... ▸ HTML5 Application...</kbd>：

![Create HTML5 bundle](images/html5/html5_bundle.png)

HTML5 bundle 支持两种 WebAssembly 架构：

* `wasm-web` - 常规的非线程 WebAssembly 引擎。
* `wasm_pthread-web` - 可使用线程的 WebAssembly 引擎。

您可以包含其中一种架构，也可以同时包含两种。同时包含时，如果浏览器和托管环境支持，加载器会选择 `wasm_pthread-web`，否则回退到 `wasm-web`。规范的目标名称请参阅 [Bob 手册](/manuals/bob/#usage)。

::: important
线程引擎要求在安全的[跨源隔离](https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated)页面中使用 `SharedArrayBuffer`。请通过 HTTPS（或 localhost）提供 bundle，并为服务器配置兼容的跨源隔离标头，通常为：

```txt
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

页面加载的跨源资源也必须使用兼容的 CORS 或 Cross-Origin-Resource-Policy 标头。如果不满足这些要求，仅包含 `wasm_pthread-web` 的 bundle 将无法运行；如果游戏可能托管在不支持跨源隔离的网站上，请包含 `wasm-web` 作为后备。
:::

Defold HTML5 bundle 需要支持 WebAssembly 的现代浏览器。不支持 Internet Explorer 11。

当您单击<kbd>Create bundle</kbd>按钮时，系统将提示您选择一个文件夹来创建您的应用程序。导出过程完成后，您将找到运行应用程序所需的所有文件。

## WebGL 上下文版本 {#webgl-context-version}

通过 [`graphics.webgl_version_hint`](/manuals/project-settings/#webgl-version-hint) 选择请求的图形上下文。默认使用 WebGL 2；请求 WebGL 1 可在同时支持这两个版本的浏览器中测试或面向该上下文。

从 Defold 1.14.1 起，默认排除 WebGL 1 着色器。无论是直接请求 WebGL 1，还是允许从 WebGL 2 回退，都需要禁用 [Exclude GLES 2.0](/manuals/project-settings/#exclude-gles-20) 才会包含它们。要显式请求 WebGL 1，请在 *game.project* 中同时设置以下两项：

```ini
[graphics]
webgl_version_hint = 1

[shader]
exclude_gles_sm100 = 0
```

## 像素比限制 {#pixel-ratio-limits}

`html5.min_pixel_ratio` 和 `html5.max_pixel_ratio` 控制每个 CSS 像素对应多少画布渲染像素。画布的 CSS 尺寸决定游戏在页面上的显示大小，而其渲染分辨率决定引擎绘制多少像素。

在 *game.project* 的 *Display* 部分启用 *High Dpi*，才能使用这些限制。随后，浏览器的设备像素比会被限制在启用的边界内。两项限制均默认为 `0`，表示禁用该边界。值必须有限且非负；如果两者均为正数，最小值不能超过最大值。

例如，将比例上限设为 `1.5`，可限制高密度显示器上的渲染分辨率：

```ini
[display]
high_dpi = 1

[html5]
min_pixel_ratio = 0
max_pixel_ratio = 1.5
```

采用此配置时，在设备像素比为 `3` 的浏览器中，以 800 × 600 CSS 像素显示的画布会按 1200 × 900 像素渲染，而显示大小保持不变。在设备像素比为 `1` 的浏览器中，同一画布仍按 800 × 600 像素渲染，因为最大值不会提高比例。

也支持小于 `1` 的小数比例：例如，最大值 `0.75` 会使渲染像素数少于 CSS 显示尺寸对应的像素数。如果最小值高于浏览器的设备像素比，就会提高渲染分辨率以进行超采样。这些限制适用于全部四个 *Scale Mode* 选项，同时保留其 CSS 布局。

禁用 *High Dpi* 时，无论限制如何设置，比例都保持为 `1`。在 HTML5 上，[`window.get_display_scale()`](/ref/window/#window.get_display_scale) 返回应用 High DPI 设置和限制后的有效渲染比例。

## 下载验证 {#download-verification}

仅当本地保存的归档文件的 SHA-1 与应用包提供的哈希值一致时，加载器才会复用它。如果应用包没有提供该文件的哈希值，加载器会重新下载该文件。

HTML5 加载器默认会检查下载的引擎和归档文件的大小。检查失败会触发重新下载，然后加载器才会报告错误：

* 引擎 JavaScript 或 WebAssembly 下载中的网络错误、失败的 HTTP 状态和大小不匹配，使用 `html5.retry_count` 指定的重试上限。
* 归档文件验证对于大小或 SHA-1 不匹配有自己的重试上限。每次验证重试都会重新下载文件的各个分片，每个下载仍可使用常规网络重试。

`html5.retry_time` 设置控制这两种情况下的重试间隔。

如果服务器、代理或 CDN 有意重写提供的文件并改变其大小，请在 *game.project* 中禁用大小验证：

```ini
[html5]
verify_downloaded_file_size = 0
```

禁用 **Verify Downloaded File Size** 后，包中包含的 SHA-1 验证仍然启用。请参阅 [HTML5 项目设置](/manuals/project-settings/#verify-downloaded-file-size)。

## 已知问题和局限性 {#known-issues-and-limitations}

* 热重载 - 热重载在HTML5构建中不起作用。Defold应用程序必须运行自己的小型Web服务器才能从编辑器接收更新，这在HTML5构建中是不可能的。
* Chrome
  * 调试构建缓慢 - 在HTML5的调试构建中，我们验证所有WebGL图形调用以检测错误。不幸的是，在Chrome上测试时这非常慢。可以通过将*game.project*的*`Engine Arguments`*字段设置为`--verify-graphics-calls=false`来禁用此功能。
* 游戏手柄支持 - 有关HTML5上可能需要采取的特殊考虑和步骤，请[参阅游戏手柄文档](/manuals/input-gamepads/#gamepads-in-html5)。

## 自定义HTML5包 {#customizing-html5-bundle}

当生成游戏的HTML5版本时，Defold提供了一个默认网页。它引用了样式和脚本资源，这些资源决定了游戏的呈现方式。

每次导出应用程序时，都会重新创建此内容。如果您希望自定义这些元素中的任何一个，您必须对项目设置进行修改。为此，请在Defold编辑器中打开*game.project*并滚动到*html5*部分：

![HTML5 Section](images/html5/html5_section.png)

有关每个选项的更多信息，请参见[项目设置手册](/manuals/project-settings/#html5)。

::: important
您不能修改`builtins`文件夹中的默认html/css模板文件。要应用您的修改，请从`builtins`复制所需的文件，并在*game.project*中设置此文件。
:::

::: important
画布不应使用任何边框或内边距进行样式设置。如果这样做，鼠标输入坐标将会出错。
:::

在*game.project*中，可以关闭`Fullscreen`按钮和`Made with Defold`链接。
Defold为`index.html`提供了深色和浅色主题。默认情况下设置浅色主题，但可以通过更改`Custom CSS`文件来更改。在`Scale Mode`字段中还有四种预定义的缩放模式可供选择。

::: important
在 *game.project* 的 *Display* 部分启用 *High Dpi* 后，所有缩放模式都使用有效像素比（包含[像素比限制](#pixel-ratio-limits)）来设置画布渲染缓冲区的大小。
:::

### Downscale Fit和Fit {#downscale-fit-and-fit}

对于`Fit`模式，画布大小将更改为以原始比例在屏幕上显示完整游戏画布。`Downscale Fit`的唯一区别是，仅当网页内部大小小于游戏的原始画布时才更改大小，但当网页大于原始游戏画布时不会放大。

![HTML5 Section](images/html5/html5_fit.png)

### Stretch

对于`Stretch`模式，画布大小将更改为完全填充网页的内部大小。

![HTML5 Section](images/html5/html5_stretch.png)

### No Scale
在 `No Scale` 模式下，画布的 CSS 宽高与 *game.project* 的 *Display* 部分中的 *Width* 和 *Height* 一致。渲染分辨率仍使用有效像素比。

![HTML5 Section](images/html5/html5_no_scale.png)

## 标记 {#tokens}

我们使用[Mustache模板语言](https://mustache.github.io/mustache.5.html)来创建`index.html`文件。当您构建或打包时，HTML和CSS文件会通过一个编译器，该编译器能够用取决于您的项目设置的值替换某些标记。这些标记总是用双大括号或三重大括号（`{{TOKEN}}`或`{{{TOKEN}}}`）括起来，取决于字符序列是否应该被转义。如果您经常更改项目设置或打算材料在其他项目中重用，此功能可能很有用。

::: sidenote
有关Mustache模板语言的更多信息，请参见[手册](https://mustache.github.io/mustache.5.html)。
:::

任何*game.project*都可以是一个标记。例如，如果您想使用`Display`部分中的`Width`值：

![Display section](images/html5/html5_display.png)

将*game.project*作为文本打开，并检查您想使用的字段的`[section_name]`和字段名称。然后您可以将其用作标记：`{{section_name.field}}`或`{{{section_name.field}}}`。

![Display section](images/html5/html5_game_project.png)

例如，在HTML模板中的JavaScript中：

```javascript
function doSomething() {
    var x = {{display.width}};
    // ...
}
```

此外，我们还有以下自定义标记：

DEFOLD_SPLASH_IMAGE
: 写入启动图像文件的文件名，如果*game.project*中的`html5.splash_image`为空，则为`false`


```css
{{#DEFOLD_SPLASH_IMAGE}}
		background-image: url("{{DEFOLD_SPLASH_IMAGE}}");
{{/DEFOLD_SPLASH_IMAGE}}
```

exe-name
: 不包含不可接受符号的项目名称

DEFOLD_ARCHIVE_LOCATION_PREFIX
: 加载器使用的已解析归档路径前缀，基于 `html5.archive_location_prefix`。

DEFOLD_ARCHIVE_LOCATION_SUFFIX
: 添加到归档 URL 的已解析后缀，基于 `html5.archive_location_suffix`。

DEFOLD_HAS_ARCHIVE_ORIGIN
: 归档前缀指定 HTTP 或 HTTPS 源时为 `true`，也包括 `//cdn.example.com/archive` 这样的协议相对 URL。相对归档前缀则为 `false`。

DEFOLD_ARCHIVE_ORIGIN
: 归档的源，包括协议、主机和可选端口；未指定源时为空字符串。协议相对前缀会生成协议相对的源。此值用于预连接提示。

DEFOLD_HAS_WASM_ENGINE
: 如果包中包含 WebAssembly 引擎（`wasm-web` 或 `wasm_pthread-web`），则为 `true`。

DEFOLD_HAS_WASM_PTHREAD_ENGINE
: 如果包中包含 `wasm_pthread-web`，则为 `true`。当加载器在运行时选择架构时，可用此值避免预加载错误的引擎变体。


DEFOLD_CUSTOM_CSS_INLINE
: 这是我们在*game.project*设置中指定的CSS文件内联的地方。


```html
<style>
{{{DEFOLD_CUSTOM_CSS_INLINE}}}
</style>
```

::: important
这个内联块出现在主应用程序脚本加载之前很重要。由于它包含HTML标签，此宏应该出现在三重大括号`{{{TOKEN}}}`中，以防止字符序列被转义。
:::

DEFOLD_SCALE_MODE_IS_DOWNSCALE_FIT
: 如果`html5.scale_mode`是`Downscale Fit`，则此标记为`true`。

DEFOLD_SCALE_MODE_IS_FIT
: 如果`html5.scale_mode`是`Fit`，则此标记为`true`。

DEFOLD_SCALE_MODE_IS_NO_SCALE
: 如果`html5.scale_mode`是`No Scale`，则此标记为`true`。

DEFOLD_SCALE_MODE_IS_STRETCH
: 如果`html5.scale_mode`是`Stretch`，则此标记为`true`。

DEFOLD_HEAP_SIZE
: 在*game.project*`html5.heap_size`中指定的堆大小，转换为字节。

DEFOLD_ENGINE_ARGUMENTS
: 在*game.project*`html5.engine_arguments`中指定的引擎参数，以`,`符号分隔。

build-timestamp
: 当前构建时间戳（以秒为单位）。


## 额外参数 {#extra-parameters}

如果创建自定义模板，您可以通过在全局 `CUSTOM_PARAMETERS` 对象中赋值来更改引擎加载器的参数。内置模板为这些自定义项提供了一个特意留空的 `<script id="engine-setup">` 块。
::: important
请将 `engine-setup` 块放在加载 `dmloader.js` 的脚本之后，并放在调用 `EngineLoader.load()` 的 `engine-start` 块之前。
:::
例如：

```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.disable_context_menu = false;
        CUSTOM_PARAMETERS.unsupported_webgl_callback = function() {
            console.log("Oh-oh. WebGL not supported...");
        };
    </script>
```

`CUSTOM_PARAMETERS` 可能包含以下字段：

```
'archive_location_filter':
    Filter function that will run for each archive path.

'unsupported_webgl_callback':
    Function that is called if WebGL is not supported.

'engine_arguments':
    List of arguments (strings) that will be passed to the engine.

'custom_heap_size':
    Number of bytes specifying the memory heap size.

'disable_context_menu':
    Disables the right-click context menu on the canvas element if true.

'retry_time':
    Pause in seconds before retry file loading after error.

'retry_count':
    How many attempts we do when trying to download a file.

'can_not_download_file_callback':
    Function that is called if you can't download file after 'retry_count' attempts.

'resize_window_callback':
    Function that is called when resize/orientationchanges/focus events happened

'start_success':
    Function that is called just before main is called upon successful load.

'update_progress':
    Function that is called as progress is updated. Parameter progress is updated 0-100.
```

## HTML5中的文件操作 {#file-operations-in-html5}

HTML5构建支持诸如`sys.save()`、`sys.load()`和`io.open()`之类的文件操作，但这些操作的内部处理方式与其他平台不同。当Javascript在浏览器中运行时，没有真正的文件系统概念，并且出于安全原因阻止了本地文件访问。相反，Emscripten（因此Defold）使用[IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)，这是一个用于持久存储数据的浏览器内数据库，在浏览器中创建虚拟文件系统。与其他平台文件系统访问的重要区别在于，写入文件和更改实际存储在数据库之间可能存在轻微延迟。浏览器开发者控制台通常允许您检查IndexedDB的内容。


## 向HTML5游戏传递参数 {#passing-arguments-to-an-html5-game}

有时有必要在游戏启动之前或启动时向游戏提供额外的参数。例如，这可能是用户ID、会话令牌或游戏启动时要加载的关卡。这可以通过多种不同的方式实现，其中一些在此描述。

### 引擎参数 {#engine-arguments}

可以在配置和加载引擎时指定额外的引擎参数。这些额外的引擎参数可以在运行时使用 `sys.get_config_string()` 获取。请在 `index.html` 的 `engine-setup` 块中将参数直接分配给 `CUSTOM_PARAMETERS.engine_arguments`：


```html
    <script id="engine-setup" type="text/javascript">
        CUSTOM_PARAMETERS.engine_arguments = [
            "--config=example.foo1=bar1",
            "--config=example.foo2=bar2"
        ];
    </script>
```

分配新数组会替换 *game.project* 中配置的所有引擎参数。要保留这些参数并添加另一个参数，请改用 `CUSTOM_PARAMETERS.engine_arguments.push("--config=example.foo3=bar3")`。

您也可以将 `--config=example.foo1=bar1, --config=example.foo2=bar2` 添加到 *game.project* 的 HTML5 部分的 *Engine Arguments* 字段中。这些用逗号分隔的值会添加到生成的 `dmloader.js` 中的 `CUSTOM_PARAMETERS.engine_arguments`。

在运行时，您可以这样获取值：

```lua
local foo1 = sys.get_config_string("example.foo1")
local foo2 = sys.get_config_string("example.foo2")
print(foo1) -- bar1
print(foo2) -- bar2
```


### URL中的查询参数 {#query-arguments-in-the-url}

您可以将参数作为页面URL中查询参数的一部分传递，并在运行时读取这些参数：

```
https://www.mygame.com/index.html?foo1=bar1&foo2=bar2
```

```lua
local url = html5.run("window.location")
print(url)
```

一个完整的辅助函数，用于将所有查询参数作为Lua表获取：

```lua
local function get_query_parameters()
    local url = html5.run("window.location")
    -- 获取url的查询部分（？号后面的部分）
    local query = url:match(".*?(.*)")
    if not query then
        return {}
    end

    local params = {}
    -- 迭代所有键值对
    for kvp in query:gmatch("([^&]+)") do
        local key, value = kvp:match("(.+)=(.+)")
        params[key] = value
    end
    return params
end

function init(self)
    local params = get_query_parameters()
    print(params.foo1) -- bar1
end
```

## 优化 {#optimizations}
HTML5游戏通常对初始下载大小、启动时间和内存使用有严格要求，以确保游戏在低端设备和慢速互联网连接上加载快速并运行良好。要优化HTML5游戏，建议重点关注以下领域：

* [内存使用](/manuals/optimization-memory)
* [引擎大小](/manuals/optimization-size)
* [游戏大小](/manuals/optimization-size)

## 常见问题 {#faq}
:[HTML5 常见问题](../shared/html5-faq.md)
