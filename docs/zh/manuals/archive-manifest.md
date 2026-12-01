---
title: 归档清单
brief: 使用有序规则和压缩预设将游戏内容分包，并单独输出各个资源包。
---

# 归档清单 {#archive-manifests}

归档清单（`.archivemanifest`）描述如何将游戏资源分配到各个归档中。其中的**资源包**把资源分组以便分发，**规则**决定各个包包含哪些文件和依赖项。

使用归档清单，可以随应用一起发布游戏启动时需要的内容，再让玩家按需下载后续章节或季节活动。这有助于缩小首次下载的体积，游戏也可以决定稍后要下载哪些可选内容。

## 资源包 {#packages}

资源包是一组有名称的运行时资源，其压缩设置决定资源的存储方式。Defold 会自动确定特殊资源包 **Base** 的内容，并将其打入应用包。其他包的内容可以用规则指定，并单独输出：

| 资源包 | 用途 |
| --- | --- |
| **Base** | Defold 将其打入应用包，因此游戏一启动就能访问其中的内容。请把主集合、加载画面、菜单以及下载其他资源包的代码等启动所需内容放在这里。 |
| **其他资源包** | 与应用分开存储内容，例如章节包、多个可下载章节共用的素材或季节活动。ZIP 包可以在运行时下载并挂载。 |

打包应用时，如果启用了单独输出资源包，选入这些包的资源会从 Base 中移出。其他能从项目构建根节点访问的内容会保留在 Base 中。启动必需的资源始终保留在 **Base** 中，即使某条规则也将其添加到了另一个包。

使用[集合代理](/manuals/collection-proxy/)可推迟加载集合，直到所需的包可用。启动内容直接引用的资源可能必须保留在 Base 中。选择归档清单后，由清单中的规则决定资源归属，集合代理的 **Exclude** 标志不参与分包。

游戏下载并挂载资源包后，Defold 就可以访问其中的资源。接下来，游戏必须通过集合代理加载使用这些资源的集合。

## 规则与文件选择 {#rules-and-file-selection}

每个外部包都有一组有序的规则。每条规则的操作（**Operation**）可选 **Add** 或 **Remove**，目标（**Target**）可选 **Path** 或 **Package**。

- **Path** 使用 Java 正则表达式选择项目文件，表达式必须匹配完整源文件路径，包括开头的 `/`。要选择某个文件夹中的内容，请匹配其下方的路径。
- **Package** 选择另一个具名包的最终内容。这样可以复用一次选择的结果，也可以从当前包中剔除另一个包已有的共享内容。

例如：

| 路径表达式 | 选中的内容 |
| --- | --- |
| `/episodes/00/episode[.]collection` | 单个集合源文件。 |
| `/episodes/00/.*` | `/episodes/00/` 下的所有文件，包括各级子目录中的文件。 |
| `/episodes/0[0-9]/.*` | 编号 00 到 09 的章节目录中的所有文件。 |
| `/events/halloween/.*` | 万圣节活动目录下的所有文件。 |

这些表达式采用正则表达式语法。`.*` 匹配任意字符序列，`[.]` 匹配句点本身。路径表达式匹配的是源文件。Defold 实际添加到包中的资源取决于这些文件的构建方式。

### 源文件及其构建产物 {#source-files-and-their-outputs}

Defold 的构建流水线处理 `.collection`、`.go`、`.script` 和 `.atlas` 等源文件。构建时，Bob 会解析选中的源文件，跟踪它们引用的资源并进行编译。资源包收集每个源文件的**全部运行时产物**（包括自动生成的产物），以及其运行时依赖的编译产物。

例如，选中集合时，Defold 会添加编译后的集合、引用的游戏对象、组件、脚本及其他必需资源。选中图集时，Defold 会添加编译后的图集数据和生成的纹理。因此，一个源文件可能会为包引入多个输出文件。

依赖项也可以位于规则匹配的文件夹之外。例如，选择 `/episodes/00/episode[.]collection` 时，如果集合引用了 `/common/` 下的资源，Defold 也会将它们包含进来。无需为每个依赖另写规则。

### 没有编译器的文件 {#files-without-a-compiler}

普通 `.txt` 或 `.json` 等文件没有注册的资源编译器，Defold 会将它们**原样添加**到包中，保留其内容和资源路径。Bob 不会解析这些文件来查找资源依赖。

例如，游戏挂载含有 `/episodes/00/description.txt` 的包后，可以通过 `sys.load_resource()` 按原路径读取该文件。只需用规则选中该文件，无需另外在 `project.custom_resources` 中列出。包的压缩设置仍然适用于该文件。

## 使用 Add 和 Remove 组合资源包 {#compose-packages-with-add-and-remove}

Defold 从上到下执行每个包的规则：

1. **Add** 添加选中的产物及其依赖项，或添加所引用包的内容。
2. **Remove** 从当前包已有的内容中移除选中的部分。
3. 后面的 **Add** 规则可以重新添加前面的规则移除的资源。

**Remove** 规则只影响当前包，被引用的包和项目文件都保持原样。引用另一个包时，Defold 使用它的最终内容，与该包在 *Outline* 中的位置无关。

### 章节与季节活动 {#episodes-and-seasonal-events}

假设游戏有很多章节和两个季节活动。把启动菜单和下载器保留在 Base 中，将可下载章节和活动共用的内容放在 `/common/` 下，并为每个章节或活动建立单独的文件夹。

可以按如下方式组合资源包：

| 资源包 | 依次执行的规则 |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`，然后 **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`，然后 **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`，然后 **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`，然后 **Remove Package** `common` |

对每个章节或活动包，Defold 先添加选中的资源及其依赖项（包括共享资源），然后从该包中移除 `common` 的内容。共享内容仍然保存在可单独下载的 `common` 包中。

例如，要游玩第 07 章，下载并挂载 `common` 和 `episodes_00_09` 即可。万圣节期间，如果需要活动内容，再下载并挂载 `halloween`。玩家无需下载其他章节包。

同一资源可以属于多个包。Defold 不会自动将共享资源分配给某个唯一的包。如需避免多个包中出现重复内容，请使用 Remove 规则。

还可以将多个包合并为一个更大的下载包。例如，为 `holiday_bundle` 添加三条 Add Package 规则，分别选择 `common`、`episodes_00_09` 和 `halloween`。Defold 会在 `holiday_bundle` 中合并其内容，每个资源只保留一份。这样就能同时提供合并下载和单独的小包下载。

由游戏决定下载和挂载哪些包。如果从章节包中移除了共享内容，游戏必须先挂载共享包，再加载该章节。Defold 不会根据外部依赖元数据自动下载或挂载资源包。
等挂载回调报告成功后再加载内容。
应用重启后，请重新添加所需的挂载。

运行时的具体操作参见 [Live Update 脚本](/manuals/live-update-scripting/)。

### 规则验证与预览 {#rule-validation-and-preview}

对于 Path 规则，**No matches** 控制有效表达式未匹配任何文件时的处理方式。可选 **Warn**（默认）、**Error** 或 **Ignore**。若引用的包不存在、包之间循环引用或表达式无效，Defold 会报告错误。

在清单的 **Packages** 视图中可以查看 Base 和其他包。选中资源可查看其来源及将其选入包中的规则。使用 **Search resources in all packages** 可以查找哪些包包含该资源。编辑器根据依赖图生成预览；要了解目标平台上确切的编译产物，请查看打包报告。

## 容器压缩与文件压缩 {#container-and-file-compression}

归档清单的 **Compression Types** 下有两组独立的具名预设。每个外部包分别选择一个 **Container Compression** 预设和一个 **File Compression** 预设。多个包可以共用预设。

### 容器压缩 {#container-compression}

容器决定外部包的输出格式：

- **ZIP** 输出单个 `<package-name>.zip` 文件。需要托管、下载并通过 `zip:` URI 挂载的包可以使用此格式。ZIP 压缩作用于容器内的各个条目。
- **Folder** 输出 `<package-name>/` 目录。如果部署工具需要单独处理包中的文件，或将它们组装为另一种分发格式，请使用此选项。Folder 不会额外进行容器压缩。
- **自定义 Java 提供程序**可以使用其他容器格式及其专有设置。

ZIP 压缩级别可设为 `-1` 到 `9`，默认为 `1`。设为 `-1` 表示使用 Java 默认值，设为 `0` 表示禁用 ZIP 压缩。级别越高，打包时可投入的压缩工作越多，建议用自己的内容比较产物大小和构建耗时。

### 文件压缩 {#file-compression}

Defold 可单独压缩每个资源的数据，与所用容器无关：

- **LZ4** 存储压缩后的资源数据，引擎在加载时解压。要缩减归档中资源数据的大小，可使用此选项。压缩级别范围为 `1` 到 `12`，默认为 `9`。
- **None** 不对资源数据进行 LZ4 压缩。若打包流程需要未压缩的数据，或实测表明文件压缩没有收益，可使用此选项。

某些资源的编译器要求保留未压缩数据，或经 LZ4 压缩后体积缩减不足，此时资源会保持未压缩状态。

两层压缩可以组合使用。例如，级别为 `0` 的 ZIP 容器可以存放经过 LZ4 压缩的资源。也可以使用 ZIP 压缩，并将 File Compression 设为 `None`。要关闭两层压缩，选择 Folder 和 None。

默认组合为 ZIP 和 LZ4。资源数据已经压缩时，额外的 ZIP 压缩可能只能再节省很少的空间。请用打包报告比较最终包大小，并在目标平台上测量打包和加载开销。

Base 使用应用常规的归档格式，因此只需选择 **File Compression** 预设。选中归档清单后，文件压缩由其预设控制，取代 `project.compress_archive`。

## 使用 Bob 构建和打包 {#build-and-bundle-with-bob}

在清单中定义好具名包后，可以通过 Bob 的输出选项决定是否将它们与应用分开输出：

| 选项 | 打包结果 |
| --- | --- |
| 不指定资源包选项 | 输出自包含的应用。各具名包的内容合并到 Base 中，不会输出外部包。 |
| `--all-packages` | 输出带有清单所定义的 Base 的应用，并单独输出每个具名包。此标志不接受参数值。 |
| `--package base` | 只输出带有清单所定义的 Base 的应用。运行时必须另行提供外部包内容。 |
| `--package common --package episodes_00_09` | 只输出选中的两个资源包，不创建应用包。 |

要一次生成应用和全部可下载内容，请使用 `--all-packages`：

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

将 `arm64-macos` 替换为自己的[目标平台](/manuals/bob/)。在编辑器的平台打包对话框中，启用 **Publish Live Update content** 就会将 Base 与外部包分开。

要仅生成指定的包，请重复使用 `--package <name>`：

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Bob 不会自动选中并输出依赖包。请明确列出需要导出的每个包，例如，章节包依赖 `common` 时也要选中它。如果还需要应用包，请添加 `--package base`。如果选择的是 `holiday_bundle` 这样的组合包，输出会包含合并后的全部内容，但不会单独输出其规则引用的小包。

### 输出位置 {#output-locations}

清单的 **Output Directory** 指定外部包的输出位置，默认为相对于项目根目录的 `build/packages`。ZIP 包生成的文件类似于 `build/packages/episodes_00_09.zip`，Folder 包生成的目录类似于 `build/packages/episodes_00_09/`。

`--bundle-output` 单独指定应用包的输出位置。外部包不会自动放入应用目录。打包时会重新创建应用目录，因此请将资源包输出目录放在应用目录之外。

### 分步构建并检查输出 {#building-separately-and-inspecting-output}

`build` 和 `bundle` 都支持资源包选择选项。`build` 编译资源并将依赖图保存为 `game.graph.json`。`bundle` 读取依赖图和编译后的资源，再根据当前清单创建归档。单独运行 build 不会创建归档。

分别运行两个命令时，平台、架构、构建变体和编译器设置必须一致。`bundle` 不会编译修改过或缺失的源文件。修改源文件或选入已保存的依赖图中没有的资源后，请重新运行 `build`。

每次打包都会重新生成选中的资源包，并保留其他包的输出。不要把 `--all-packages` 和 `--package` 一起使用。`--package` 也不能与 `--build-input` 或 `--build-input-file` 一起使用。

要检查每个包最终包含哪些资源，请在打包命令中添加 `--bundle-report-html bundle-report.html`。这份报告也列出编译后的资源大小和最终归档大小，便于检查共享资源和比较压缩预设。要查看编译阶段的信息，请使用 `--build-report-html` 和 `--build-report-json`。

::: sidenote
归档清单取代了已弃用的 `liveupdate.settings` 打包流程。Defold 仍支持旧版 ZIP 和 Folder 输出格式。内置的 Amazon S3 发布功能已移除，请用自己的部署工具上传生成的包。
:::

## 创建章节包 {#create-an-episode-pack}

下面以第 00 至 19 章为例，将它们放入同一个可下载的归档。每章的文件放入独立的目录，从 `/episodes/00/` 一直到 `/episodes/19/`。使用集合代理，这样游戏就可以在资源包就绪后加载相应的集合。若要将章节拆分为更小的包或添加季节活动，可使用前面介绍的组合规则。

1. 在 <kbd>File ▸ New...</kbd> 中选择 **Archive Manifest**，将其命名为 `content` 并创建。

    ![创建 content.archivemanifest](images/archive-manifest/episodes-create.png)

2. 在 *game.project* 中，将 **Archive → Manifest** 设为 `/content.archivemanifest`。若已显式指定 **Live update → Settings**，请将其清空，两项设置不能同时使用。在清单中保留默认的 **Output Directory**，即 `build/packages`。

3. 在 Outline 中选择 `package1`，将其重命名为 `episodes_00_19`。**Container Compression** 保持为 **Zip**，**File Compression** 保持为 `LZ4 hc9`。

4. 右键单击资源包，选择 **Add Rule**。将规则命名为 `episodes_00_19`，保持 **Operation** 为 **Add**、**Target** 为 **Path**，将 **Path** 设为 `/episodes/[01][0-9]/.*`。

    ![用 Add Path 规则选择第 00 到 19 章的文件夹](images/archive-manifest/episodes-rule.png)

5. 选中包后，在 **Packages** 视图中检查其编译后的资源和依赖项。使用 **Search resources in all packages** 检查哪些包包含某个资源。启动所需的资源也会保留在 Base 中。

6. 为目标平台选择 <kbd>Project ▸ Bundle ▸ ...</kbd>。启用 **Publish Live Update content**，保持 **Contentless bundle** 关闭，单击 **Create Bundle...** 并选择应用输出目录。

    ![启用 Publish Live Update content 后打包](images/archive-manifest/episodes-bundle.png)

Defold 会创建包含 Base 的应用，并单独输出 `build/packages/episodes_00_19.zip`。将 ZIP 文件上传到服务器，游戏就可以先下载并挂载它，再加载包中的章节。

请用打包后的应用测试此流程。在编辑器中构建并运行游戏时，Defold 不会排除已选入资源包的内容。
