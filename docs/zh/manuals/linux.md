
---
title: Linux平台Defold开发
brief: 本手册描述了如何在 Linux 上构建和运行 Defold 应用程序
---

# Linux 开发

为 Linux 平台开发 Defold 应用程序是一个直接明了的过程，几乎不需要考虑什么。

## 图形后端 {#graphics-backends}

从 Defold 1.14.2 起，Linux 构建默认包含 Vulkan，并以 OpenGL 为后备。引擎先尝试 Vulkan，如果 Vulkan 不可用或图形初始化失败，则在 x86-64 上回退到 OpenGL，在 ARM64 上回退到 OpenGL ES。在 1.14.1 中，x86-64 默认使用 OpenGL，ARM64 默认使用 OpenGL ES。

在[应用清单](/manuals/app-manifest/#graphics)的 **Graphics (Linux)** 中，可以选择 **OpenGL & Vulkan**、**Vulkan** 或 **OpenGL**。只编入一个后端的引擎无法回退到未包含的后端。显式传入 `--graphics-adapter=vulkan` 等引擎参数也会禁用自动回退。

在 1.14.2 中，Vulkan 运行时动态加载。即使缺少 Vulkan 加载器，包含两种后端的引擎仍可通过 OpenGL 启动。要运行 Vulkan，系统仍需可用的 Vulkan 加载器和兼容的驱动程序。查看引擎日志可以确定选中了哪个后端，以及初始化尝试失败的原因。

上述默认值适用于游戏引擎。编辑器有自己的图形要求；编辑器故障排除请参阅下方常见问题。

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
