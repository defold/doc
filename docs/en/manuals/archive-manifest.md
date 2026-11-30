---
title: Archive manifests
brief: Organize game content into packages using ordered rules, compression presets, and separate package output.
---

# Archive manifests

An archive manifest (`.archivemanifest`) describes how your game's resources are divided into archives. It contains **packages**, which group resources for delivery, and **rules**, which select the files and dependencies belonging to each package.

Use an archive manifest to ship the content needed to start your game with the application, then deliver additional episodes or seasonal events when players need them. This can reduce the initial download and lets your game choose which optional content to download.

## Packages

A package is a named group of runtime resources, with compression settings that determine how those resources are stored. **Base** is a special package that is always bundled with the application; its contents are determined automatically. Other packages use rules to select their contents and can be output separately:

| Package | Purpose |
| --- | --- |
| **Base** | Ships inside the application bundle and is available when the game starts. Keep startup content here, such as the main collection, loading screen, menus, and code that downloads other packages. |
| **Other packages** | Store content separately from the application. Use them for episode packs, assets shared by downloaded episodes, or seasonal events. ZIP packages can be downloaded and mounted at runtime. |

When separate packages are enabled during bundling, their selected resources are removed from Base. Other content reachable from the project's build roots remains in Base. Resources required at startup always remain in Base, even if a package also selects them.

Use [collection proxies](/manuals/collection-proxy/) to defer loading collections until their packages are available. A resource referenced directly by startup content may have to stay in Base. With an archive manifest selected, the manifest's rules control package membership; collection proxy **Exclude** flags do not control this selection.

Packages control content delivery. Downloading and mounting an episode package makes its resources available to the engine. Loading its collection through a proxy is a separate step.

## Rules and file selection

Each external package has an ordered list of rules. A rule has an **Operation**, either **Add** or **Remove**, and a **Target**, either **Path** or **Package**.

- **Path** selects project files using a Java regular expression. The expression matches the complete source path, including its leading `/`. Select a folder's contents by matching the paths beneath it.
- **Package** selects the final contents of another named package. This lets you reuse a selection or remove shared content from another package.

For example:

| Path expression | Selection |
| --- | --- |
| `/episodes/00/episode[.]collection` | One collection source file. |
| `/episodes/00/.*` | All files under `/episodes/00/`, including subfolders. |
| `/episodes/0[0-9]/.*` | All files in episode folders 00 through 09. |
| `/events/halloween/.*` | All files under the Halloween event folder. |

These expressions use regular expression syntax. `.*` matches any sequence of characters, and `[.]` matches a literal dot. The paths select authored files; the resources added to the package depend on how those files are built.

### Source files and their outputs

Defold source files, such as `.collection`, `.go`, `.script`, and `.atlas`, are processed by the build pipeline. During a build, Bob parses the selected source files, follows their resource references, and compiles them. Package selection gathers **all runtime outputs** produced for each source, including generated outputs, and the compiled outputs of its runtime dependencies.

For example, selecting a collection gathers its compiled collection, referenced game objects, components, scripts, and other required resources. Selecting an atlas gathers its compiled atlas data and generated texture outputs. A source file can therefore contribute several output files to a package.

Dependencies can be outside the folder matched by the rule. Selecting `/episodes/00/episode[.]collection` can also include resources from `/common/` if the collection uses them. You do not need to list each dependency in another rule.

### Files without a compiler

Files without a registered resource compiler, such as ordinary `.txt` or `.json` files, are added **as-is**. Their contents and resource paths are preserved. Bob does not parse their contents to discover resource dependencies.

For example, a selected `/episodes/00/description.txt` remains available at that path and can be read with `sys.load_resource()` after its package is mounted. Selecting it with a rule is sufficient; you do not also need to list it in `project.custom_resources`. The package's compression settings still apply to these files.

## Compose packages with Add and Remove

Rules run from top to bottom within a package:

1. **Add** includes the selected outputs and dependencies, or the referenced package's contents.
2. **Remove** subtracts that selection from the package's current contents.
3. A later Add rule can include resources that an earlier rule removed.

A Remove rule affects the current package. It does not remove resources from the referenced package or delete project files. Package references use the referenced package's final contents, regardless of its position in the Outline.

### Episodes and seasonal events

Suppose your game has many episodes and two seasonal events. Keep the startup menu and downloader in Base, put content shared by downloaded episodes and events under `/common/`, and give each episode or event its own folder.

You can compose the packages like this:

| Package | Rules in order |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, then **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, then **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, then **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, then **Remove Package** `common` |

The episode and event Add rules first gather their resources and dependencies, including any shared resources they use. The following Remove rules subtract the contents of `common`, leaving that content in a separately downloadable package.

To play episode 07, download and mount `common` and `episodes_00_09`. During Halloween, also download and mount `halloween` when its content is needed. Players do not need to download the other episode pack or the winter event to use those packages.

A resource can belong to several packages. Defold does not automatically assign a shared resource to one owner, so use Remove rules when you want to avoid duplicate content across packages. Startup-required resources still remain in Base.

You can also combine packages into a larger delivery unit. For example, a `holiday_bundle` package with three **Add Package** rules targeting `common`, `episodes_00_09`, and `halloween` contains their combined contents. Each resource appears once within that package. This lets you offer a combined download using the same selections as the smaller packages.

Your game chooses which packages to download and mount. Removing shared content from an episode package means the shared package must also be available before loading that episode. External dependency metadata does not automatically download or mount packages. Wait for successful mount callbacks before loading content, and re-add the required mounts after restarting the application. See [Live update scripting](/manuals/live-update-scripting/) for the runtime workflow.

### Rule validation and preview

For Path rules, **No matches** controls what happens when a valid expression matches no files: **Warn** (default), **Error**, or **Ignore**. Missing package references, reference cycles, and invalid expressions are errors.

Use the manifest's **Packages** view to inspect Base and the other packages. Select a resource to see its source and contributing rules. **Search resources in all packages** shows which packages contain it. The preview uses the editor's dependency graph; a bundle report shows the exact compiled contents for your target platform.

## Container and file compression

An archive manifest has two independent groups of named presets under **Compression Types**. Each external package selects a **Container Compression** preset and a **File Compression** preset. Packages can share presets.

### Container compression

The container determines the external package's output format:

- **ZIP** writes a single `<package-name>.zip` file. Use it for packages you want to host, download, and mount with a `zip:` URI. ZIP compression applies to the entries stored in that container.
- **Folder** writes a `<package-name>/` directory. Use it when your deployment tools need to process individual package files or assemble another delivery format. Folder adds no container compression.
- A **custom Java provider** can supply another container format and its own settings.

ZIP levels range from `-1` to `9`, with a default of `1`. `-1` uses the Java default and `0` disables ZIP compression. Higher levels allow more compression work during packaging; compare the resulting size and build time for your content.

### File compression

File compression applies to each resource payload, independently of the container:

- **LZ4** stores compressed resource payloads that the engine decompresses when loading them. Use it when you want smaller resource payloads in the archives. Levels range from `1` to `12`, with a default of `9`.
- **None** leaves resource payloads without LZ4 compression. Use it when your packaging pipeline needs uncompressed payloads, or measurements show that file compression is not useful for your content.

Some resources remain uncompressed when required by their compiler or when LZ4 does not reduce their size enough.

The two layers can be combined. A ZIP container at level `0` can still contain LZ4-compressed resources. A package with File Compression set to None can still use ZIP compression. Folder with None uses neither compression layer.

ZIP with LZ4 is the default. When resource payloads are already compressed, extra ZIP compression may provide little additional saving. Use a bundle report to compare final package sizes, and measure packaging and loading costs on your target platform before changing presets.

Base uses the application's normal archive format, so it selects only a **File Compression** preset. With an archive manifest selected, its file compression presets replace `project.compress_archive`.

## Build and bundle with Bob

Creating named packages in the manifest defines their contents. Bob's output options determine whether those packages are written separately from the application:

| Selection | Bundle output |
| --- | --- |
| No package options | A self-contained application. The named packages' content is included in Base, and no external packages are written. |
| `--all-packages` | The application with the manifest's Base, plus every named package as a separate output. This flag takes no value. |
| `--package base` | Only the application with the manifest's Base. External package content must be supplied separately at runtime. |
| `--package common --package episodes_00_09` | Only the two selected packages. No application bundle is created. |

Use `--all-packages` when producing the application and all downloadable content together:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

Replace `arm64-macos` with your [target platform](/manuals/bob/). In the editor's platform bundling dialog, **Publish Live Update content** enables this separation of Base and external packages.

Repeat `--package <name>` when producing only selected packages:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Package dependencies do not automatically select more outputs. Include every package you want to export, such as `common` when an episode package depends on it. Add `--package base` to the selection when you also want the application bundle. Selecting a combined package such as `holiday_bundle` writes its combined contents; it does not also write the smaller packages used by its rules.

### Output locations

The manifest's **Output Directory** controls where external packages are written. Its default, `build/packages`, is relative to the project root. ZIP packages produce files such as `build/packages/episodes_00_09.zip`; Folder packages produce directories such as `build/packages/episodes_00_09/`.

`--bundle-output` controls the application bundle's destination separately. External packages are not automatically placed inside that application folder. Keep the package output directory outside the application directory that bundling recreates.

### Building separately and inspecting output

Both `build` and `bundle` accept the package selection options. `build` compiles resources and saves their graph in `game.graph.json`. `bundle` reads that graph and the compiled resources, then applies the current manifest to create archives. Build alone does not create archives.

When running the commands separately, use matching platform, architectures, variant, and compiler settings. Bundle does not compile changed or missing source files. Run `build` again after changing sources or selecting resources absent from the saved graph.

Each bundle invocation recreates the selected packages and preserves the outputs of other packages. Do not combine `--all-packages` with `--package`. `--package` also cannot be combined with `--build-input` or `--build-input-file`.

Add `--bundle-report-html bundle-report.html` to a bundle command to inspect actual package membership, compiled resource sizes, and final archive sizes. This is useful for checking shared resources and comparing compression presets. `--build-report-html` and `--build-report-json` describe compilation instead of the final packages.

::: sidenote
Archive manifests replace the deprecated `liveupdate.settings` packaging workflow. Legacy ZIP and Folder output remain supported. Built-in Amazon S3 publishing has been removed; upload generated packages using your own deployment tools.
:::

## Create an episode pack

This walkthrough creates one downloadable archive for episodes 00–19. Keep each episode's files under `/episodes/00/` through `/episodes/19/`, and use collection proxies to defer loading their collections. Use the composition rules above if you want to divide these episodes into smaller packages or add seasonal content.

1. Choose **Archive Manifest** in <kbd>File ▸ New...</kbd>, name it `content`, and create it.

    <img src="/manuals/images/archive-manifest/episodes-create.png" srcset="/manuals/images/archive-manifest/episodes-create@2x.png 2x" alt="Creating content.archivemanifest" width="400" style="margin-top: 0.75rem;" />

2. In *game.project*, assign `/content.archivemanifest` to **Archive → Manifest**. Clear any explicit **Live update → Settings** selection; the two settings cannot be combined. In the manifest, keep the default **Output Directory**, `build/packages`.

3. Select `package1` in the Outline and rename it `episodes_00_19`. Keep **Container Compression** on **Zip** and **File Compression** on `LZ4 hc9`.

4. Right-click the package and choose **Add Rule**. Name it `episodes_00_19`, keep **Operation** as **Add** and **Target** as **Path**, and set **Path** to `/episodes/[01][0-9]/.*`.

    <img src="/manuals/images/archive-manifest/episodes-rule.png" srcset="/manuals/images/archive-manifest/episodes-rule@2x.png 2x" alt="Add Path rule selecting episode folders 00 through 19" width="400" style="margin-top: 0.75rem;" />

5. Select the package to review its compiled resources and dependencies in the **Packages** view. Use **Search resources in all packages** to check which packages contain a resource. Startup-required resources also remain in Base.

6. Choose <kbd>Project ▸ Bundle ▸ ...</kbd> for your platform. Enable **Publish Live Update content**, leave **Contentless bundle** off, click **Create Bundle...**, and choose an application output folder.

    <img src="/manuals/images/archive-manifest/episodes-bundle.png" srcset="/manuals/images/archive-manifest/episodes-bundle@2x.png 2x" alt="Bundling with Publish Live Update content enabled" width="400" style="margin-top: 0.75rem;" />

Bundling creates the application with Base and a separate `build/packages/episodes_00_19.zip`. Upload the ZIP to your server, then download and mount it before loading an episode from the pack. Test this workflow with the bundled application; building and running in the editor does not exclude content.
