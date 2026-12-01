---
title: Defold 项目构建器手册
brief: Bob 是用于构建 Defold 项目的命令行工具。本手册详述如何使用这个工具。
---

# 构建器 Bob {#bob-the-builder}

Bob 是一个命令行工具，用于在正常编辑器工作流程之外构建 Defold 项目。

Bob 能够构建数据（对应于选择编辑器菜单项 <kbd>Project ▸ Build</kbd> 的构建步骤），创建数据存档，并创建独立的、可分发的应用程序包（对应于编辑器菜单项 <kbd>Project ▸ Bundle ▸ ...</kbd> 选项）。

Bob 作为 Java _JAR_ 存档分发，其中包含构建所需的一切。您可以在 [GitHub 发布页面](https://github.com/defold/defold/releases) 上找到最新的 *bob.jar* 分发版本。选择一个发布版本，然后下载 *bob/bob.jar*。您需要 OpenJDK 25 来运行它。

兼容的 OpenJDK 25 镜像：
* [Microsoft 提供的 OpenJDK 25](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [Adoptium 工作组提供的 OpenJDK 25](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

如果您在 Windows 上，您需要 OpenJDK 的 `.msi` 文件安装程序。

## 用法 {#usage}

Bob 通过在 shell 或命令行中调用 `java`（在 Windows 上是 `java.exe`）并提供 bob java 存档作为参数来运行：

```text
$ java -jar bob.jar --help
usage: bob [options] [commands]
 -a,--archive                            DEPRECATED! Accepted and ignored
    --all-packages                       Build or bundle Base and all
                                         external packages
 -ar,--architectures <arg>               Comma separated list of
                                         architectures to include for the
                                         platform
    --archive-resource-padding <arg>     The alignment of the resources in
                                         the game archive. Default is 4
 -bf,--bundle-format <arg>               Which formats to create the
                                         application bundle in. Comma
                                         separated list. (Android: 'apk'
                                         and 'aab')
    --binary-output <arg>                Location where built engine
                                         binary will be placed. Default is
                                         "<build-output>/<platform>/"
 -bo,--bundle-output <arg>               Bundle output directory
 -br,--build-report <arg>                DEPRECATED! Use
                                         --build-report-json instead
 -brhtml,--build-report-html <arg>       Filepath where to save a build
                                         report as HTML
 -brjson,--build-report-json <arg>       Filepath where to save a build
                                         report as JSON
    --bundle-report-html <arg>           Filepath where to save a standalone
                                         archive package report after bundling
    --build-artifacts <arg>              If left out, will default to
                                         build the engine. Choices:
                                         'engine', 'plugins', 'library'.
                                         Comma separated list
    --build-input <arg>                  Project resource path to build
                                         instead of game.project. May be
                                         specified more than once. More
                                         than one occurrence is allowed
    --build-input-file <arg>             File containing project resource
                                         paths to build instead of
                                         game.project. May be specified
                                         more than once. More than one
                                         occurrence is allowed
    --build-server <arg>                 The build server (when using
                                         native extensions)
    --build-server-header <arg>          Additional build server header to
                                         set. More than one occurrence is
                                         allowed
 -ce,--certificate <arg>                 DEPRECATED! Use --keystore
                                         instead
 -d,--debug                              DEPRECATED! Use --variant=debug
                                         instead
    --debug-ne-upload                    Outputs the files sent to build
                                         server as upload.zip
    --debug-output-glsl <arg>            Force build GLSL shaders
    --debug-output-hlsl <arg>            Force build HLSL shaders
    --debug-output-msl <arg>             Force build Metal shaders
    --debug-output-spirv <arg>           Force build SPIR-V shaders
    --debug-output-wgsl <arg>            Force build WGSL shaders
    --defoldsdk <arg>                    What version of the defold sdk
                                         (sha1) to use
    --download-size-report <arg>         Filepath where to save the
                                         estimated Google Play download
                                         size as JSON (Android)
 -e,--email <arg>                        User email
 -ea,--exclude-archive                   Exclude resource archives from
                                         application bundle. Use this to
                                         create an empty Defold
                                         application for use as a build
                                         target
    --exclude-build-folder <arg>         DEPRECATED! Use '.defignore' file
                                         instead
    --experimental-path-minification     Minimizes resource path names in
                                         order to save bundle size.
 -h,--help                               This help message
 -i,--input <arg>                        DEPRECATED! Use --root instead
    --identity <arg>                     Sign identity (iOS)
 -kp,--key-pass <arg>                    Password of the deployment key if
                                         different from the keystore
                                         password (Android)
 -ks,--keystore <arg>                    Deployment keystore used to sign
                                         APKs (Android)
 -ksa,--keystore-alias <arg>             The alias of the signing key+cert
                                         you want to use (Android)
 -ksp,--keystore-pass <arg>              Password of the deployment
                                         keystore (Android)
 -l,--liveupdate <arg>                   DEPRECATED! Use --all-packages or
                                         --package instead
    --max-cpu-threads <arg>              Max count of threads that bob.jar
                                         can use
 -mp,--mobileprovisioning <arg>          mobileprovisioning profile (iOS)
    --ne-build-dir <arg>                 Specify a folder with includes or
                                         source, to build a specific
                                         library. More than one occurrence
                                         is allowed
    --ne-output-name <arg>               Specify a library target name
 -o,--output <arg>                       Output directory. Default is
                                         "build/default"
    --package <arg>                      Build or bundle a named package.
                                         May be repeated
 -p,--platform <arg>                     Platform (when building and
                                         bundling)
 -pk,--private-key <arg>                 DEPRECATED! Use --keystore
                                         instead
 -r,--root <arg>                         Build root directory. Default is
                                         current directory
    --resource-cache-local <arg>         Path to local resource cache
    --resource-cache-remote <arg>        URL to remote resource cache
    --resource-cache-remote-pass <arg>   Password/token to authenticate
                                         access to the remote resource
                                         cache
    --resource-cache-remote-user <arg>   Username to authenticate access
                                         to the remote resource cache
    --settings <arg>                     Path to a game project settings
                                         file. The settings files are
                                         applied left to right. More than
                                         one occurrence is allowed
    --strip-executable                   Strip the dmengine of debug
                                         symbols (when bundling iOS or
                                         Android)
 -tc,--texture-compression               Use texture compression as
                                         specified in texture profiles
 -tp,--texture-profiles <arg>            DEPRECATED! Use
                                         --texture-compression instead
 -u,--auth <arg>                         User auth token
    --use-async-build-server             DEPRECATED! Asynchronous build is
                                         now the default
    --use-lua-bytecode-delta             Use byte code delta compression
                                         when building for multiple
                                         architectures
    --use-uncompressed-lua-source        Use uncompressed and unencrypted
                                         Lua source code instead of byte
                                         code
    --use-vanilla-lua                    DEPRECATED! Use
                                         --use-uncompressed-lua-source
                                         instead
 -v,--verbose                            Verbose output
    --variant <arg>                      Specify debug, release or
                                         headless version of dmengine
                                         (when bundling)
    --version                            Prints the version number to the
                                         output
    --with-sha1                          Generate (and verify) sha1
                                         signatures from build artifacts
                                         (when bunding for web)
    --with-symbols                       Generate the symbol file (if
                                         applicable)
```

`--texture-compression` 是一个不带值的开关。包含它以启用纹理配置文件中选定的压缩；省略它则禁用纹理压缩。旧式 `--texture-compression=true` 写法仍然可用。旧式 `--texture-compression=false` 写法会被忽略并产生警告；请改为省略该开关。

可用命令：

`clean`
: 删除构建目录中已构建的文件。

`distclean`
: 删除构建目录中的所有文件。

`build`
: 编译从选定构建根节点可达的资源，并将其依赖图保存为构建输出目录中的 `game.graph.json`。默认根节点是 `game.project`。可用 `--build-input` 或 `--build-input-file` 指定其他根节点。使用[归档清单](/manuals/archive-manifest/)时，包规则也可以选择资源。`build` 负责编译资源，供 `bundle` 创建归档。

`bundle`
: 利用编译好的资源创建归档；若选中了 Base，还会生成对应平台的应用包。使用 `--platform` 指定目标平台。Bob 以项目标题命名应用，并将它放入构建输出目录或 `--bundle-output` 指定的目录。引擎变体默认为 `release`。要使用调试版可执行文件，指定 `--variant debug`。要生成不含内容的应用，指定 `--exclude-archive`。

`resolve`
: 解析所有外部库依赖项。

可用平台和架构：

`x86_64-macos`
: macOS 64 位

`arm64-macos`
: macOS Apple Silicon (ARM)

`x86_64-win32`
: Windows 64 位

`x86_64-linux`
: Linux 64 位

`arm64-linux`
: 用于树莓派和基于 Linux 的掌上设备的 Linux ARM64。

`arm64_sim-ios`
: 适用于 Apple Silicon Mac 的 iOS 模拟器。模拟器包始终使用 ad-hoc 签名，因此会忽略 `--identity` 和 `--mobileprovisioning`。

`arm64-ios`
: iOS 64 位。默认情况下，`--architectures` 参数值为 `arm64-ios`。

`armv7-android`
: Android，具有可用的 32 位 `armv7-android`、64 位 `arm64-android` 和 64 位 `x86_64-android` 架构。默认情况下，`--architectures` 参数值为 `armv7-android,arm64-android`。`x86_64-android` 架构是可选的（主要用于 Android 模拟器、ChromeOS 和 Windows Subsystem for Android），需要显式添加。

`wasm-web`
: HTML5，具有可用的 `wasm-web` 和 `wasm_pthread-web` 架构。默认情况下，`--architectures` 参数值为 `wasm-web`。

默认情况下，Bob 在当前目录中寻找项目，并将从 `game.project` 可达的资源构建到 *build/default* 中。未被引用的资源不会编译。如果代码在运行时按路径加载原始文件，请通过[自定义资源项目设置](/manuals/project-settings/#custom-resources)将其包含进来；其他 Defold 资源需要有从某个构建根可达的引用。

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

可以一次运行多条命令。下面的示例解析依赖库、清空构建输出、编译资源并为 macOS 打包应用：

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### 分别运行构建和打包阶段 {#separate-build-and-bundle-stages}

在不同进程或 CI 阶段运行这两条命令时，请保留整个构建输出目录，包括 `game.graph.json`。两条命令使用的项目、构建输出目录、平台、架构、变体及编译器设置应保持一致。打包时，Bob 会读取当前归档清单并使用保存的依赖图。如果源素材发生变化，或清单规则选入了依赖图中尚未包含的资源，请重新构建。

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

使用 `--experimental-path-minification` 时，两条命令都需传入该选项，并将 `minified_paths.json` 与其他构建产物一起保留。Bob 会验证已保存的映射，在需要重新构建时报告。

### 选择归档资源包 {#selecting-archive-packages}

分别运行 `build` 和 `bundle` 时，应为两者选择相同的包。有关如何定义包，请参阅[归档清单](/manuals/archive-manifest/)。

| 选项 | 打包结果 |
| --- | --- |
| 不指定选择标志 | 输出自包含的应用，Base 中也包含外部包的内容。 |
| `--all-packages` | 输出使用拆分后的 Base 的应用，以及所有外部包。 |
| `--package base` | 只输出使用拆分后的 Base 的应用。启动所需资源仍在 Base 中。 |
| `--package common --package halloween` | 只输出指定的外部包。若还需要应用，请添加 `--package base`。 |

`--all-packages` 不接受参数值。可以单独使用它，也可以重复使用 `--package <name>` 来选择资源包。`--package` 不能与 `--all-packages`、`--build-input` 或 `--build-input-file` 同时使用。选择性构建会保留其他编译结果。打包时会重新生成选中的资源包，并保留其他包的输出。

`--archive`（`-a`）已弃用，传入后会被忽略。`--liveupdate yes` 会选择所有包，`--liveupdate no` 会保留默认选择，这两个值都会产生弃用警告。显式的资源包选择优先。使用旧版 Live Update 设置的项目可以通过 `--package liveupdate` 选择外部内容。

对 `bundle` 使用 `--bundle-report-html <file>` 可查看包内容和输出大小。`build` 的 `--build-report-html` 和 `--build-report-json` 选项用于查看编译后的资源。请参阅[构建和打包报告](/manuals/profiling/#build-reports)。


## 构建服务器 {#build-server}

Bob 根据其发行版本所属的发布通道选择默认原生扩展构建服务器：

| Bob 发布通道 | 默认构建服务器 |
|---|---|
| `stable` | `https://build.defold.com` |
| 其他任何通道，包括 `beta` 和 `alpha` | `https://build-stage.defold.com` |

运行 `java -jar bob.jar --version` 可显示发布通道，以及 Bob 的版本和构建信息。`--variant` 选项控制引擎构建变体，不会改变此发布通道。

传递 `--build-server <url>` 可显式选择服务器，包括[自行托管的 Extender 服务器](/manuals/extender-local-setup/)。此选项会覆盖所有发布通道的默认值。

## 自定义着色器编译器集成中的 HLSL 输出 {#hlsl-output-in-custom-shader-compiler-integrations}

集成 Bob 着色器编译流水线时，若最终着色器二进制文件由下游编译器生成，可以选择输出纯文本 HLSL。这是编译器 API 选项，不能作为 Bob 命令行选项传入。已有的 `--debug-output-hlsl` 标志为构建选择 HLSL 输出，并不表示用纯文本源码取代二进制输出。

向通用编译器工厂传入 `ShaderCompilePipeline.Options`，并设置 `hLSLOutputMode`：

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

通过常规着色器构建流程使用返回的编译器。默认的 `HLSL_OUTPUT_MODE_BINARY` 保留原有的 HLSL 二进制编译步骤。`HLSL_OUTPUT_MODE_SOURCE` 跳过这一步，返回供下游编译的 HLSL 文本。通用编译器还会跳过二进制根签名生成，但仍对顶点和片元阶段的接口进行规范化。此选项不影响 GLSL、MSL、WGSL 或 SPIR-V 输出。

若集成使用底层 API，请在 Java 中设置 `Shaderc.ShaderCompilerOptions.hLSLOutputMode`，或在 C++ 中设置 `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode`。这些编译器 API 属于引擎和构建工具，与运行时扩展 SDK 相互独立。输出的源码仍需经过下游编译，才能替代 DX12 运行时所需的二进制文件。

本次变更引入的接口详见[着色器流水线选项](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java)和[原生编译器选项](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h)。
