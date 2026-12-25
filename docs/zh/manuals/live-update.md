---
title: Live Update 设置（已弃用）
brief: 现在请使用归档清单打包。本手册介绍旧版 Live Update 设置和两种流程共用的运行时行为。
---

# Live Update

::: important
**已弃用。** 以下使用 `liveupdate.settings` 的旧版打包流程已弃用。新项目请使用[归档清单](/manuals/archive-manifest/)。运行时 Live Update API 仍受支持，两种流程产生的内容都可通过它挂载。
:::

当打包游戏时，Defold 将所有游戏资源打包到生成的平台特定包中。在大多数情况下，这是首选的，因为运行中的引擎可以即时访问所有资源，并可以从存储中快速加载它们。然而，在某些情况下，您可能希望将资源的加载推迟到稍后阶段。例如：

- 您的游戏包含一系列章节，您希望只包含第一章供玩家试用，然后再决定是否要继续游戏的其余部分。
- 您的游戏针对 HTML5。在浏览器上，从存储中加载应用程序意味着整个应用程序包必须在启动前下载完毕。在这样的平台上，您可能希望发送一个最小的启动包，并在下载其余游戏资源之前让应用程序快速启动并运行。
- 您的游戏包含非常大的资源（图像、视频等），您希望推迟它们的下载，直到它们即将在游戏中显示。这是为了保持安装大小较小。

Live Update 功能扩展了集合代理的概念，提供了一种机制，允许运行时获取和存储在构建时有意排除在应用程序包之外的资源。

## 归档清单 {#archive-manifests}

有关资源包、文件选择、Add/Remove 规则、压缩及单独输出各包，请参阅[归档清单手册](/manuals/archive-manifest/)。手册最后通过截图演示如何创建章节包。两种打包流程共用一套[运行时下载和挂载 API](/manuals/live-update-scripting/)。

## 旧版 Live Update 设置 {#legacy-live-update-settings}

项目仍可使用旧版 `liveupdate.settings` 文件和集合代理的 **Exclude** 属性，但此流程已弃用。在 *game.project* 的 **Live Update → Settings** 中选择设置文件。要改用归档清单，请先清空该设置。

Defold 1.14.3 移除了 **Supported Engine Versions** 选项。如果文件中已有 `liveupdate.supported-versions`，编辑器会将其保留为用户自定义设置。Bob 会忽略此设置，也不再将引擎版本的哈希值写入清单。

1. 在需要单独发布内容的集合代理上勾选 **Exclude**。Base 也需要的资源会保留在应用中。
2. 打开 <kbd>Project ▸ Live Update Settings...</kbd>，选择 **Zip**（默认）或 **Folder**。在设置文件中指定导出路径。
3. 在打包对话框中启用 **Publish Live Update content**。这将导出一个外部资源包，Bob 中也可以通过 `--package liveupdate` 选择它。旧流程发布的 `liveupdate.game.dmanifest` 保留分发所需的资源列表。应用自身的清单则省略外部包独有的条目。

打包并启动应用以测试资源包的分发。<kbd>Project ▸ Build</kbd> 从编辑器的构建输出中运行游戏内容。

## Android 上的 Live Update

可以使用 Play Asset Delivery 下载并挂载 Live Update 内容。请在[官方手册](https://defold.com/extension-pad/)中了解更多信息。

<a id="内容验证"></a>

## 内容验证 {#content-verification}

`liveupdate.add_mount()` 不会检查引擎版本。请在每个内容包中加入一个版本文件，并为其指定唯一的资源路径。挂载成功后，先用 `sys.load_resource()` 读取版本文件，再加载包中的内容。

如果版本不兼容，请调用 `liveupdate.remove_mount()` 并下载兼容的内容包。游戏启动时重新挂载已保存的内容包，也要执行这项检查。请参阅[检查每个内容包版本的示例](/manuals/live-update-scripting/#get-mounts)。

## 挂载点

live update 系统可以同时使用多个内容归档文件。
每个归档文件都"挂载"到引擎的资源系统，带有名称和优先级。

如果两个归档文件都有相同的文件 `sprite.texturec`，引擎将从具有最高优先级的挂载点加载文件。

卸载归档文件后，已完整加载的资源会保留在内存中，直到这些资源被释放。只要引擎还需要从归档文件中读取数据，例如在[流式播放音频](/manuals/sound-streaming/)时，就请保持挂载状态。

挂载点仅在当前引擎会话中有效。重启后，应用必须为每个所需的内容包再次调用 `liveupdate.add_mount()`。如果这些选择需要跨会话保留，请在应用自行管理的持久数据中保存内容包的位置、挂载名称和优先级。

::: sidenote
挂载 Zip 归档或文件夹不会复制或移动其内容。使用挂载点期间，内容必须保留在指定位置。
:::

## 使用 Live Update 进行脚本编写

要实际使用 live update 内容，您需要将数据下载并挂载到您的游戏中。
阅读更多关于[如何使用 live update 进行脚本编写的内容](/manuals/live-update-scripting)。

## 开发注意事项

调试
: 当运行游戏的打包版本时，您没有直接访问控制台的权限。这会导致调试问题。但是，您可以从命令行运行应用程序，或者通过双击包中的可执行文件直接运行：

  ![Running a bundle application](images/live-update/run-bundle.png)

  现在游戏启动时带有一个 shell 窗口，将输出任何 `print()` 语句：

  ![Console output](images/live-update/run-bundle-console.png)

强制重新下载资源
: 开发者可以将内容下载到任意文件或文件夹，通常位于应用程序路径下。可以使用 `print(sys.get_save_file("", ""))` 找到应用程序支持文件夹。要强制重新下载，请删除已下载的内容包及应用自行管理状态中的对应记录。引擎不再管理挂载列表；挂载点不会在重启后保留。

  ![Local storage](images/live-update/local-storage.png)
