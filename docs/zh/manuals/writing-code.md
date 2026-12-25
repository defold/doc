---
title: 编写代码
brief: 本手册简要介绍了如何在 Defold 中编写代码。
---

# 编写代码

虽然 Defold 允许您使用诸如瓦片地图和粒子效果编辑器等可视化工具创建大量游戏内容，但您仍然需要使用代码编辑器来创建游戏逻辑。游戏逻辑使用 [Lua 编程语言](https://www.lua.org/) 编写，而引擎本身的扩展则使用目标平台的原生语言编写。

## 编写 Lua 代码

Defold 使用 Lua 5.1 和 LuaJIT（取决于目标平台），在编写游戏逻辑时，您需要遵循这些特定 Lua 版本的语言规范。有关在 Defold 中使用 Lua 的更多详细信息，请参阅我们的 [Defold 中的 Lua 手册](/manuals/lua)。

## 使用可转换为 Lua 的其他语言

Defold 支持使用可生成 Lua 代码的转换器。安装转换器扩展后，您可以使用替代语言（例如 [Teal](https://github.com/defold/extension-teal)）来编写带有静态类型检查的 Lua。这是一个预览功能，存在一些限制：当前的转换器支持不会暴露在 Defold Lua 运行时中定义的模块和函数信息。这意味着使用像 `go.animate` 这样的 Defold API 将需要您自己编写外部定义。

## 编写原生代码

Defold 允许您使用原生代码扩展游戏引擎，以访问引擎本身未提供的平台特定功能。当 Lua 的性能不足时（例如资源密集型计算、图像处理等），您也可以使用原生代码。请参阅我们的 [原生扩展手册](/manuals/extensions/) 了解更多信息。

## 使用内置代码编辑器 {#using-the-built-in-code-editor}

Defold 有一个内置代码编辑器，允许您打开和编辑 Lua 文件（.lua）、Defold 脚本文件（.script、.gui_script 和 .render_script）以及编辑器本身不原生处理的任何其他扩展名文件。此外，该编辑器为 Lua 和脚本文件提供语法高亮。

![](images/editor/code-editor.png)

要在当前文件中查找下一个匹配项，请在 Windows 或 Linux 上按 <kbd>Ctrl</kbd> + <kbd>G</kbd>，在 macOS 上按 <kbd>⌘ Cmd</kbd> + <kbd>G</kbd>。在 Windows 上也可以按 <kbd>F3</kbd>。


### 代码补全 {#code-completion}

内置代码编辑器在编写代码时会显示函数的代码补全：

![](images/editor/codecompletion.png)

按 <kbd>CTRL</kbd> + <kbd>Space</kbd> 将显示有关函数、参数和返回值的附加信息：

![](images/editor/apireference.png)

内置 Lua 语言服务器包含 Defold API 的类型注解。补全、悬停信息和诊断可以识别 Defold 类型（例如哈希、URL、向量和四元数），以及函数参数和返回值。编辑器为游戏脚本和 `.editor_script` 文件中使用的 `editor.*` API 提供注解。使用 Defold 代码编辑器时，内置 API 无需额外的注解库。

第三方扩展 API 可能需要自己的注解。

### 格式化代码 {#formatting-code}

选择 <kbd>Edit ▸ Format Document/Selection</kbd> 或按 <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd>，即可运行语言服务器的格式化工具。有选区时，编辑器会格式化选中的行；没有选区时，会格式化整个文档。格式化需要语言服务器支持相应的格式化操作。

要在保存时格式化已修改且处于打开状态的文件，请在 <kbd>Preferences ▸ Code</kbd> 中启用 **Format on save**。此偏好设置默认禁用，需要语言服务器支持文档格式化。请参阅[代码偏好设置](/manuals/editor-preferences/#code)。

### 跳转到符号 {#jump-to-symbol}

内置代码编辑器可以显示当前代码文件中可搜索的符号列表，例如函数、对象和变量。选择 <kbd>View ▸ Jump to Symbol…</kbd>，或者在 Windows 和 Linux 上按 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd>，在 macOS 上按 <kbd>⌘ Cmd</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd>。

开始输入以对符号进行模糊搜索，使用方向键在结果中移动并在编辑器中预览其位置，然后按 <kbd>Enter</kbd> 跳转到所选符号。按 <kbd>Esc</kbd> 关闭对话框并返回此前的光标和滚动位置。

![](images/editor/jump-to-symbol.png)

### 代码检查配置 {#linting-configuration}

内置代码编辑器使用 [Luacheck](https://luacheck.readthedocs.io/en/stable/index.html) 和 [Lua 语言服务器](https://luals.github.io/wiki/diagnostics/) 进行代码检查。要配置 Luacheck，请在项目根目录创建一个 `.luacheckrc` 文件。您可以阅读 [Luacheck 配置页面](https://luacheck.readthedocs.io/en/stable/config.html) 了解可用选项列表。Defold 对 Luacheck 配置使用以下默认值：

```lua
unused_args = false      -- 不要对未使用的参数发出警告（常见于 .script 文件）
max_line_length = false  -- 不要对长行发出警告
ignore = {
    "611",               -- 行只包含空白字符
    "612",               -- 行尾包含空白字符
    "614"                -- 注释中包含尾随空白字符
},
```

## 使用外部代码编辑器 {#using-an-external-code-editor}

Defold 中的代码编辑器提供了编写代码所需的基本功能，但对于更高级的用例或拥有喜爱代码编辑器的专业用户，可以让 Defold 使用外部编辑器打开文件。在 [首选项窗口的代码选项卡下](/manuals/editor-preferences/#code)，可以定义在编辑代码时应使用的外部编辑器。

### Visual Studio Code - Defold Kit

Defold Kit 是一个 Visual Studio Code 插件，具有以下功能：

* 安装推荐的扩展
* Lua 高亮显示、自动补全和代码检查
* 将相关设置应用于工作区
* Defold API 的 Lua 注释
* 依赖项的 Lua 注释
* 构建和启动
* 使用断点进行调试
* 为所有平台打包
* 部署到已连接的移动设备

了解更多信息并从 [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=astronachos.defold) 安装 Defold Kit。


## 文档软件

社区创建的 API 参考包可用于 [Dash 和 Zeal](https://forum.defold.com/t/defold-docset-for-dash/2417)。
