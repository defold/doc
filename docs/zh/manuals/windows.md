---
title: Windows 平台下的 Defold 开发
brief: 本手册介绍了如何在 Windows 平台上构建和运行 Defold 应用程序
---

# Windows 开发 {#windows-development}

为 Windows 平台开发 Defold 应用程序是一个简单直接的过程，几乎不需要考虑任何特殊因素。

## 图形后端 {#graphics-backends}

从 Defold 1.14.2 起，Windows 构建默认使用 DirectX 12（**DX12**）；1.14.1 的默认值为 OpenGL。可在[应用清单](/manuals/app-manifest/#graphics)的 **Graphics (Windows)** 中选择 OpenGL、Vulkan 或 DX12。默认只包含 DX12。如果需要回退，选择 **OpenGL & DX12** 等组合；如果希望升级后继续使用 OpenGL，则明确选择 **OpenGL**。图形初始化失败时，自动选择机制可尝试其他已包含的后端；使用 `--graphics-adapter` 强制指定后端将禁用回退。

默认的 DX12 引擎要求 Windows 10 或更高版本，以及支持 DirectX 12 的图形设备和驱动程序。对于[引擎运行平台支持列表](/faq/#q-what-platforms-does-defold-run-on)中的更早版本，请在 **Graphics (Windows)** 中只选择 **OpenGL**，并重新打包游戏。这些系统无法使用默认的纯 DX12 引擎。在具有 DX12 运行时的系统上，**OpenGL & DX12** 组合可以在图形设备不支持时回退；对于没有 DX12 运行时的系统，请仅选择 OpenGL。

## 项目设置 {#project-settings}

Windows 特定的应用程序配置在 *game.project* 设置文件的 [Windows 部分](/manuals/project-settings/#windows) 中完成。

## 应用图标 {#application-icon}

Windows 游戏使用的应用程序图标必须是 .ico 格式。您可以使用在线工具（如 [ICOConvert](https://www.icoconverter.com/) 或 [AConvert](https://www.aconvert.com/icon/png-to-ico/)）轻松地从 .png 文件创建 .ico 文件。上传图像并至少使用以下图标尺寸：16x16、24x24、32x32、48x48、256x256。

来源：[Microsoft - Windows 应用图标构建](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### 使用 ImageMagick 软件套件在本地创建 .ico 文件 {#creating-ico-file-locally-using-imagemagick-software-suite}
[ImageMagick](https://www.imagemagick.org/) 是一个免费的开源软件套件，用于编辑和处理数字图像。

1. 安装 ImageMagick
  * Linux：使用 `apt` 安装
```
sudo apt install imagemagick
```
  * Windows：从 [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows) 下载
  * macOS：使用 `brew` 安装：
```
brew install imagemagick
```

2. 准备您的 PNG 图标。
3. 使用 [convert](https://www.imagemagick.org/script/convert.php) 工具将 PNG 转换为 ICO：
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## 常见问题 {#faq}
:[Windows 常见问题](../shared/windows-faq.md)
