---
title: 原生扩展 - Defold SDK
brief: 本手册介绍了创建原生扩展时如何使用 Defold SDK。
---

# Defold SDK

Defold SDK 包含了声明原生扩展所需的功能，以及与应用运行的原生平台底层接口和创建游戏逻辑的高层Lua层进行交互的功能。

## 用法

C++ 扩展可以包含聚合头文件 `dmsdk/sdk.h`：

```cpp
#include <dmsdk/sdk.h>
```

该聚合头文件包含 C++ 声明，不能从 C 源文件中包含。C 源文件应包含它们所需的各个 C 兼容 `.h` 头文件，例如：

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

目前 dmSDK 只有一部分具有纯 C 接口；并非每个 C++ 子系统都有对应的 C 接口。可用函数和类型详见 [C API 概览](/ref/overview_defoldc/) 和 [C++ API 概览](/ref/overview_defoldcpp/)。Defold SDK 头文件作为单独的 `defoldsdk_headers.zip` 压缩包包含在每个 Defold [GitHub 发布版本](https://github.com/defold/defold/releases)中。您可以在自选编辑器中使用这些头文件进行代码补全。

在 macOS 上，Defold 使用 AppKit 创建游戏窗口。如果扩展之前使用的是 GLFW 窗口，请包含头文件 `<dmsdk/graphics/graphics_native.h>` 并调用 `dmGraphics::GetNativeOSXNSView()` 来获取窗口的内容视图（`NSView`）。

## 1.14.2 中图形适配器的安装 {#graphics-adapter-installation-in-1142}

引擎通常会先安装图形适配器，再初始化扩展。以下迁移说明适用于自定义引擎宿主和负责图形初始化的原生代码。常规扩展应使用引擎已有的图形上下文。

从 Defold 1.14.2 起，`dmGraphics::InstallAdapter()` 返回 `dmGraphics::Result`，原先的返回类型为 `bool`。成功的结果是数值为零的 `dmGraphics::RESULT_OK`。请将布尔判断改为显式比较：

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

可能的返回结果如下：

| 结果 | 含义 |
|---|---|
| `RESULT_OK` | 已成功安装适配器。 |
| `RESULT_ADAPTER_UNAVAILABLE` | 未注册匹配的适配器；自动选择时表示未注册任何适配器。 |
| `RESULT_ADAPTER_UNSUPPORTED` | 已注册匹配的适配器，但系统不支持；自动选择时表示系统不支持任何已注册的适配器。 |

无参的 `InstallAdapter()` 会选择系统支持的已注册适配器中优先级最高的一个。`InstallAdapter(family)` 只考虑指定的系列，不会回退到其他系列。`ADAPTER_FAMILY_NONE` 不会触发自动选择；如需自动选择，请使用无参重载。

安装时会检查适配器是否受支持，但不会创建窗口或图形上下文。因此，即使返回成功，后续创建上下文仍可能失败。引擎另行处理启动时的回退。更换适配器或调用 `dmGraphics::Finalize()` 前，请先删除已有的图形上下文。重新安装当前适配器会直接返回成功，跳过初始化。

这次变更引入的 API 见[图形 SDK 声明](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h)。
