---
title: Live update settings (deprecated)
brief: Use Archive manifests for current packaging. This manual covers legacy Live update settings and shared runtime behavior.
---

# Live update

::: important
**Deprecated.** The legacy `liveupdate.settings` packaging workflow described below is deprecated. Use [Archive manifests](/manuals/archive-manifest/) for new projects. The runtime Live Update API remains supported and mounts content from either workflow.
:::

When bundling a game, Defold packs all the game resources into the resulting platform specific package. In most cases this is preferred since the running engine has instant access to all resources and can load them swiftly from storage. However, there are instances where you might want to postpone the loading of resources to a later stage. For instance:

- Your game features a series of episodes and you wish to include only the first one for players to try out before they decide if they want to continue with the rest of the game.
- Your game is targeted for HTML5. On the browser, loading an application from storage means that the entire application package has to be downloaded before startup. On such a platform you may wish to send a minimal start package and get the app up and running quickly before you download the rest of the game resources.
- Your game contains very large resources (images, videos etc) that you wish to postpone the downloading of until they are about to show in the game. This is to keep the install size down.

The Live update functionality expands the concept of the collection proxy with a mechanism allowing the runtime to fetch and store resources to the application bundle that were intentionally left out of the bundle at build time.

## Archive manifests

See the [Archive manifests manual](/manuals/archive-manifest/) for packages, file selection, Add/Remove rules, compression, and separate package output. It finishes with a screenshot walkthrough for an episode pack. Both packaging workflows use the same [runtime download and mount API](/manuals/live-update-scripting/).

## Legacy Live Update settings

Projects can still use a legacy `liveupdate.settings` file and the **Exclude** property of collection proxies. This workflow is deprecated. Select the settings file under **Live Update → Settings** in *game.project*. Clear that setting before selecting an archive manifest.

Defold 1.14.3 removed **Supported Engine Versions**. The editor keeps any existing `liveupdate.supported-versions` entry as a user-defined setting. Bob ignores it and no longer writes engine version hashes to manifests.

1. Check **Exclude** on the collection proxies whose content you want to publish separately. Resources also required by Base stay in the application.
2. Open <kbd>Project ▸ Live Update Settings...</kbd> and select **Zip** (the default) or **Folder**. Configure the export path in the settings file.
3. Enable **Publish Live Update content** in the bundle dialog. This exports one external package, which Bob can also select as `--package liveupdate`. The legacy published `liveupdate.game.dmanifest` retains the resource list needed for delivery. The application's manifest omits the entries exclusive to the external package.

Bundle and launch the application to test package delivery. <kbd>Project ▸ Build</kbd> runs game content from the editor's build output.

## Live Update on Android

It is possible to use Play Asset Delivery to download and mount Live Update content. Learn more [in the official manual](https://defold.com/extension-pad/).

## Content verification

`liveupdate.add_mount()` does not check the engine version. Give each package a version file with a unique resource path. After the mount succeeds, read the file with `sys.load_resource()` before loading the package’s content.

If the version is incompatible, call `liveupdate.remove_mount()` and download a compatible package. Repeat the check when you mount a saved package at startup. See [how to check each package’s version](/manuals/live-update-scripting/#get-mounts).

## Mounts

The live update system can use multiple content archives at the same time.
Each archive is "mounted" to the engine's resource system, with a name and priority.

If two archives have the same file `sprite.texturec`, the engine will load the file from the mount with the highest priority.

After you remove a mount, fully loaded resources stay in memory until you unload them. Keep the archive mounted while the engine still needs to read data from it, for example when [streaming a sound](/manuals/sound-streaming/).

Mounts are active for the current engine session only. The application must call `liveupdate.add_mount()` again for every package it needs after a restart. Store the package location, mount name and priority in application-managed persistent data if those choices need to survive between sessions.

::: sidenote
Mounting a Zip archive or folder doesn't copy or move it. The mounted content must remain at the specified location for as long as the mount is in use.
:::

## Scripting with Live Update

To actually use the live update content, you need to download and mount the data to your game.
Read more about about how to [script with live update here](/manuals/live-update-scripting).

## Development caveats

Debugging
: When running a bundled version of your game, you don't have direct access to a console. This causes problems for debugging. However, you can run the application from the command line or by double clicking the executable in the bundle directly:

  ![Running a bundle application](images/live-update/run-bundle.png)

  Now the game starts with a shell window that will output any `print()` statements:

  ![Console output](images/live-update/run-bundle-console.png)

Forcing re-download of resources
: The developer can download the content to any file/folder they wish, but often it is located under the application path. The location of the application support folder depends on the operating system. It can be found with `print(sys.get_save_file("", ""))`. To force a download, remove the downloaded package and the corresponding entry from any application-managed state. There is no engine-managed mount list to delete; mounts do not persist across restarts.

  ![Local storage](images/live-update/local-storage.png)
