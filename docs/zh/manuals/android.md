---
title: Android 平台开发
brief: 本手册描述了如何在 Android 设备上构建和运行 Defold 应用程序
---

# Android 开发 {#android-development}

Android 设备允许你自由运行自己的应用程序。构建游戏版本并将其复制到 Android 设备上非常容易。本手册解释了为 Android 打包游戏所涉及的步骤。在开发过程中，通过[开发应用](/manuals/dev-app)运行游戏通常是首选，因为它允许你直接将内容和代码热重载到设备上。

## Android 和 Google Play 签名流程 {#android-and-google-play-signing-process}

Android 要求所有 APK 在安装到设备上或更新之前都必须使用证书进行数字签名。如果你使用 Android App Bundles，只需在上传到 Play Console 之前对你的应用包进行签名，[Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play)会处理其余部分。但是，你也可以手动为应用签名，以便上传到 Google Play、其他应用商店以及在任何商店之外分发。

当你从 Defold 编辑器或[命令行工具](/manuals/bob)创建 Android 应用包时，你可以提供一个密钥库（包含你的证书和密钥）和密钥库密码，这些将在签名你的应用程序时使用。如果你不提供，Defold 会生成一个调试密钥库并在签名应用程序包时使用它。

::: important
你**绝对不应该**将使用调试密钥库签名的应用程序上传到 Google Play。始终使用你自己创建的专用密钥库。
:::

## 创建密钥库 {#creating-a-keystore}

::: sidenote
Defold 在 Android 签名流程中使用密钥库。[更多信息请参阅此论坛帖子](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084)。
:::

你可以[使用 Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key)或从终端/命令提示符创建密钥库：

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

这将创建一个名为 `mykeystore.keystore` 的密钥库文件，其中包含一个密钥和证书。对密钥和证书的访问将受到密码 `5Up3r_53cR3t` 的保护。密钥和证书将在 25 年（9125 天）内有效。生成的密钥和证书将通过别名 `myAlias` 进行标识。

::: important
确保将密钥库和相关密码存储在安全的地方。如果你自己签名并将应用程序上传到 Google Play，而密钥库或密钥库密码丢失，你将无法在 Google Play 上更新应用程序。你可以通过使用 Google Play App Signing 并让 Google 为你签名应用程序来避免这种情况。
:::


## 创建 Android 应用包 {#creating-an-android-application-bundle}

编辑器允许你轻松地为游戏创建独立的应用包。在打包之前，你可以在 *game.project* [项目设置文件](/manuals/project-settings/#android) 中指定要使用的图标、设置版本代码等。

要从菜单中选择打包，请选择 <kbd>Project ▸ Bundle... ▸ Android Application...</kbd>。

如果你希望编辑器自动创建随机调试证书，请将 *Keystore* 和 *Keystore password* 字段留空：

![Signing Android bundle](images/android/sign_bundle.png)

如果你想使用特定的密钥库为你的包签名，请指定 *Keystore* 和 *Keystore password*。*Keystore* 预期具有 `.keystore` 文件扩展名，而密码预期存储在具有 `.txt` 扩展名的文本文件中。如果密钥库中的密钥使用与密钥库本身不同的密码，也可以指定 *Key password*：

![Signing Android bundle](images/android/sign_bundle2.png)

Defold 支持创建 APK 和 AAB 文件。从 *Bundle Format* 下拉菜单中选择 APK 或 AAB。

配置好应用包设置后，按 <kbd>Create Bundle</kbd>。然后系统会提示你指定在计算机上创建包的位置。

![Android Application Package file](images/android/apk_file.png)

### 估算 Google Play 下载大小 {#estimating-the-google-play-download-size}

Google Play 不会将 *`.aab`* 文件分发给玩家，而是生成针对每种设备配置优化的 APK，因此玩家实际下载的文件比 *`.aab`* 文件或通用 *`.apk`* 文件更小。在打包对话框中勾选 *Estimate download size* 复选框，即可在创建应用包时获得预计下载大小。APK 和 AAB 两种打包格式都支持此估算。

![估算下载大小](images/android/sign_bundle.png)

估算结果会输出到控制台：

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

结果还会保存到应用包输出文件夹中的 `download_size.json`。此文件包含所有设备配置的最小和最大下载大小（以字节为单位），以及每种 CPU 架构对应的下载大小范围：

```json
{
  "min" : 18208826,
  "max" : 25009450,
  "abis" : {
    "arm64-v8a" : { "min" : 25009448, "max" : 25009450 },
    "armeabi-v7a" : { "min" : 18208826, "max" : 18908828 }
  }
}
```

从命令行打包时，使用 `--download-size-report <path>` 向 [Bob](/manuals/bob) 传递报告文件的路径。这样可以在持续集成中跟踪游戏的下载大小随时间的变化。

估算使用 [bundletool](https://developer.android.com/tools/bundletool) 进行计算，依据的是 Google Play 将从你的应用包生成、并使用同一密钥库签名的 APK。生成这些 APK 所需的时间与创建 *`.aab`* 文件大致相同，因此默认不启用估算。如果估算失败，控制台会输出警告，应用包仍会正常创建，但不会写入报告文件。

:[Build Variants](../shared/build-variants.md)

### 安装 Android 应用包 {#installing-an-android-application-bundle}

#### 安装 APK {#installing-an-apk}

一个 *`.apk`* 文件可以使用 `adb` 工具复制到你的设备上，或者通过 [Google Play 开发者控制台](https://play.google.com/apps/publish/) 复制到 Google Play。

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### 使用编辑器安装 APK {#installing-an-apk-using-editor}

你可以使用编辑器打包对话框中的"在连接的设备上安装"和"启动已安装的应用"复选框来安装和启动 *`.apk`* 文件：

![Install and Launch APK](images/android/install_and_launch.png)

要使此功能正常工作，你需要安装 *ADB* 并在连接的设备上启用 *USB 调试*。如果编辑器无法检测到 ADB 命令行工具的安装位置，你需要在[首选项](/manuals/editor-preferences/#tools)中指定它。

#### 安装 AAB {#installing-an-aab}

*.aab* 文件可以通过 [Google Play 开发者控制台](https://play.google.com/apps/publish/) 上传到 Google Play。也可以使用 [Android bundletool](https://developer.android.com/studio/command-line/bundletool) 从 *.aab* 文件生成 *`.apk`* 文件，以便在本地安装。

## 系统性能跟踪 {#system-performance-traces}

使用 Android 调试构建[录制 Perfetto 系统跟踪](/manuals/profiling/#android-perfetto-system-traces)，查看 CPU 调度、图形事件以及设备支持的 GPU 数据。

## 屏幕缺口 {#display-cutouts}

在 Android 9（API 级别 28）及更高版本上，`window.get_reserved_areas()` 返回屏幕缺口的矩形区域。需要安全布局矩形时，请使用 `window.get_safe_area()`。有关坐标单位、不支持的平台上的行为以及返回区域变化时如何刷新布局，请参阅[屏幕保留区域](/manuals/porting-guidelines/#reserved-screen-areas)。

## 使用 R8 缩减 Java 代码和 Android 资源 {#shrinking-java-code-with-r8}

R8 通过缩减、优化和混淆来减小 Java 代码的大小。在 Defold 1.14.0 或更高版本中，配合兼容的 Extender 构建服务器，R8 还会移除未使用的 Android 资源，例如扩展及其 Android 依赖项提供的布局、可绘制资源和原始资源。R8 不会处理游戏归档中的 Defold 游戏资源。

### 启用 R8 {#enabling-r8}

在 *game.project* 的 **Android ▸ R8 Keep Rules** 中选择 `/builtins/manifests/android/dmengine.keep`，即可直接使用 Defold 的默认规则：

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

确保每个包含 Java 代码的扩展都提供 `.keep` 文件，保留其在运行时需要的类。构建时，扩展规则会与选定的项目规则合并。启用 R8 后，请在设备上测试 Release 构建。

将 **R8 Keep Rules** 留空会使用 D8，不执行缩减。启用 R8 会使用原生扩展构建服务，即使项目没有原生扩展也是如此。

Android 资源缩减也由同一个 **R8 Keep Rules** 设置启用，没有单独的项目设置。较早的 Defold SDK 仍然只进行 R8 代码缩减。

### 向扩展添加规则 {#adding-rules-to-an-extension}

扩展的保留规则应放在其 `manifests/android` 目录中，与 `build.gradle` 位于同一位置。有关如何添加文件并保留扩展的 Java 类，请参阅 [Android 扩展的 R8 保留规则](/manuals/extensions/#r8-keep-rules-for-android)。

### 保留 Android 资源 {#keeping-android-resources}

按名称动态查找的资源可能需要显式的保留规则。Android 资源使用包含 `tools:keep` 的 XML 文件，与 Java 类的 `.keep` 规则分开。例如，扩展可以通过添加 `/myextension/res/android/res/raw/com_example_myextension_keep.xml`，保留名为 `dynamic_data` 的原始资源：

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

每个扩展的 XML 保留规则文件应使用唯一文件名，以避免冲突。`tools:keep` 的值接受以逗号分隔的资源名称列表，并支持 `*` 通配符。详情请参阅 Android 的[资源保留规则文档](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep)。启用 R8 后，请在 Release 构建中测试动态加载资源的功能。

### 保存混淆映射 {#keeping-the-obfuscation-mapping}

在 Android 打包对话框中启用 **Generate debug symbols**，或向 Bob 传递 `--with-symbols`，以便在构建生成 R8 的 `mapping.txt` 时保留该文件。例如，在项目目录中运行：

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

映射文件保存为生成的 APK 或 AAB 旁的 `<binary-name>.apk.symbols/mapping.txt`。例如，项目标题为 `My Game` 时，上述命令会生成 `build/android/MyGame/MyGame.apk.symbols/mapping.txt`。

请将映射文件与生成它的对应发布版本一同保存。该文件将混淆后的 Java 名称映射回原始名称，以便解读堆栈跟踪；使用其他构建的映射文件可能得到错误结果。

## 权限 {#permissions}

Defold 引擎需要许多不同的权限才能使所有引擎功能正常工作。权限在 `AndroidManifest.xml` 中定义，在 *game.project* [项目设置文件](/manuals/project-settings/#android) 中指定。你可以在[官方文档](https://developer.android.com/guide/topics/permissions/overview)中阅读更多关于 Android 权限的信息。默认清单中请求以下权限：

### android.permission.INTERNET 和 android.permission.ACCESS_NETWORK_STATE (保护级别: normal) {#androidpermissioninternet-and-androidpermissionaccess_network_state-protection-level-normal}
允许应用程序打开*网络套接字*并访问网络信息。这些权限是访问互联网所必需的。（[Android 官方文档](https://developer.android.com/reference/android/Manifest.permission#INTERNET)）和（[Android 官方文档](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)）。

### android.permission.WAKE_LOCK (保护级别: normal) {#androidpermissionwake_lock-protection-level-normal}
允许使用 PowerManager WakeLocks 来防止处理器休眠或屏幕变暗。在接收推送通知时暂时防止设备休眠需要此权限。（[Android 官方文档](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK)）


## 使用 AndroidX {#using-androidx}
AndroidX 是对原始 Android 支持库重大改进，该支持库已不再维护。AndroidX 包通过提供功能对等和新库完全取代了支持库。[资源门户](/assets) 中的大多数 Android 扩展都支持 AndroidX。如果你不想使用 AndroidX，可以通过在[应用程序清单](https://defold.com/manuals/app-manifest/)中勾选 `Use Android Support Lib` 来明确禁用它，转而使用旧的 Android 支持库。

![](images/android/enable_supportlibrary.png)

## 常见问题 {#faq}
:[Android 问答](../shared/android-faq.md)
