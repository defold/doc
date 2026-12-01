---
title: Defold プロジェクトビルダーのマニュアル
brief: Bob は Defold プロジェクトをビルドするためのコマンドラインツールです。このマニュアルでは、ツールの使い方を説明します。
---

# ビルドツール Bob {#bob-the-builder}

Bob は、通常のエディターでのワークフローを使わずに Defold プロジェクトをビルドするためのコマンドラインツールです。

Bob は、データのビルド（エディターのメニュー項目 <kbd>Project ▸ Build</kbd> を選択したときのビルド処理に相当）、データアーカイブの作成、スタンドアロンで配布可能なアプリケーションバンドル（bundle）の作成（エディターのメニュー項目 <kbd>Project ▸ Bundle ▸ ...</kbd> の各オプションに相当）ができます。

Bob は、ビルドに必要なものをすべて含む Java _JAR_ アーカイブとして配布されています。最新の *bob.jar* は [GitHub のリリースページ](https://github.com/defold/defold/releases) で入手できます。リリースを選択し、*bob/bob.jar* をダウンロードします。実行には OpenJDK 25 が必要です。

互換性のある OpenJDK 25 のミラー:
* [Microsoft による OpenJDK 25](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [Adoptium Working Group による OpenJDK 25](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Windows を使用している場合は、OpenJDK の `.msi` ファイルのインストーラーを使用します。

## 使い方 {#usage}

Bob は、シェルまたはコマンドラインから `java`（Windows では `java.exe`）を呼び出し、引数に Bob の Java アーカイブを指定して実行します。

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

`--texture-compression` は値を指定しないスイッチです。指定すると、テクスチャプロファイル（texture profiles）で選択した圧縮が有効になります。テクスチャ圧縮を無効にするには、このスイッチを省略します。従来の `--texture-compression=true` という形式も引き続き使用できます。従来の `--texture-compression=false` という形式は無視され、警告が出力されます。代わりにスイッチを省略してください。

使用可能なコマンド:

`clean`
: ビルドディレクトリ内のビルド済みファイルを削除します。

`distclean`
: ビルドディレクトリ内のすべてのファイルを削除します。

`build`
: 選択したビルドルートからたどれるリソースをコンパイルし、その依存関係グラフをビルド出力ディレクトリの `game.graph.json` に保存します。既定のルートは `game.project` です。別のルートは `--build-input` または `--build-input-file` で指定します。[アーカイブマニフェスト](/manuals/archive-manifest/)を使うと、パッケージのルールでもリソースを選択できます。`build` が生成したコンパイル済みリソースを `bundle` がアーカイブにまとめます。

`bundle`
: コンパイル済みリソースからアーカイブを作成します。Base を選択すると、プラットフォーム固有のアプリケーションバンドルも生成します。対象は `--platform` で指定します。Bob はプロジェクトのタイトルをアプリケーション名とし、ビルド出力ディレクトリまたは `--bundle-output` で指定したディレクトリに配置します。エンジンバリアントの既定値は `release` です。デバッグ用実行ファイルには `--variant debug` を、コンテンツを含まないアプリケーションには `--exclude-archive` を使います。

`resolve`
: 外部ライブラリへの依存関係をすべて解決します。

使用可能なプラットフォームとアーキテクチャ:

`x86_64-macos`
: macOS 64 ビット

`arm64-macos`
: macOS Apple Silicon（ARM）

`x86_64-win32`
: Windows 64 ビット

`x86_64-linux`
: Linux 64 ビット

`arm64-linux`
: Raspberry Pi と Linux ベースの携帯型デバイス向けの Linux ARM64。

`arm64_sim-ios`
: Apple Silicon 搭載 Mac 上の iOS シミュレーター。シミュレーターのバンドルは署名 ID やプロビジョニングプロファイルを使用しないため、`--identity` と `--mobileprovisioning` は無視されます。

`arm64-ios`
: iOS 64 ビット。`--architectures` 引数のデフォルト値は `arm64-ios` です。

`armv7-android`
: Android では、32 ビットの `armv7-android`、64 ビットの `arm64-android`、64 ビットの `x86_64-android` アーキテクチャを使用できます。`--architectures` 引数のデフォルト値は `armv7-android,arm64-android` です。`x86_64-android` アーキテクチャは任意で選択するもので（主に Android エミュレーター、ChromeOS、Windows Subsystem for Android で役立ちます）、明示的に追加する必要があります。

`wasm-web`
: HTML5 では、`wasm-web` と `wasm_pthread-web` アーキテクチャを使用できます。`--architectures` 引数のデフォルト値は `wasm-web` です。

デフォルトでは、Bob は現在のディレクトリでプロジェクトを探し、`game.project` から到達可能なリソース（resource）を *build/default* にビルドします。参照されていないリソースはコンパイルされません。コードが実行時にパスを指定して未加工のファイルを読み込む場合は、[プロジェクト設定の Custom Resources](/manuals/project-settings/#custom-resources) を使って、それらを含めてください。それ以外の Defold リソースには、ビルドルートから到達可能な参照が必要です。

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

複数のコマンドをまとめて実行できます。次の例では、ライブラリを解決し、ビルド出力を消去してから、リソースをコンパイルして macOS アプリケーションをバンドルします。

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### ビルドとバンドルの個別実行 {#separate-build-and-bundle-stages}

別のプロセスや CI ステージでコマンドを実行する場合は、`game.graph.json` を含むビルド出力ディレクトリを保持してください。両方のコマンドで同じプロジェクト、ビルド出力ディレクトリ、プラットフォーム、アーキテクチャ、バリアント、コンパイラー設定を使います。バンドル時に Bob は現在のアーカイブマニフェストを読み込み、保存済みのグラフを使います。ソースアセットに変更があった場合や、マニフェストのルールでグラフに含まれていないリソースを選択した場合は、ビルドを再実行します。

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

`--experimental-path-minification` を使う場合は両方のコマンドに指定し、ビルド出力と一緒に `minified_paths.json` を保持します。Bob は保存された対応関係を検証し、再ビルドが必要な場合はその旨を報告します。

### アーカイブパッケージの選択 {#selecting-archive-packages}

`build` と `bundle` を別々に実行する場合は、両方で同じパッケージを選択します。パッケージの定義方法は[アーカイブマニフェスト](/manuals/archive-manifest/)を参照してください。

| 指定 | バンドルの出力 |
| --- | --- |
| 選択フラグなし | 外部パッケージの内容を Base に含む、単体で動作するアプリケーション。 |
| `--all-packages` | 外部パッケージを分離した Base を含むアプリケーションと、すべての外部パッケージ。 |
| `--package base` | 外部パッケージを分離した Base を含むアプリケーションのみ。起動に必要なリソースは Base に残ります。 |
| `--package common --package halloween` | 指定した外部パッケージのみ。アプリケーションも必要な場合は `--package base` を追加します。 |

`--all-packages` は値を取らず、単独で使います。パッケージを個別に選ぶ場合は `--package <name>` を繰り返し指定します。`--package` は `--all-packages`、`--build-input`、`--build-input-file` と併用できません。選択したパッケージだけをビルドしても、他のコンパイル結果は保持されます。バンドルは選択したパッケージを再作成し、他のパッケージの出力は保持します。

`--archive`（`-a`）は非推奨で、指定しても無視されます。`--liveupdate yes` はすべてのパッケージを選択し、`--liveupdate no` は既定の選択を維持します。どちらの値でも非推奨の警告が表示されます。明示的なパッケージ選択が優先されます。従来の Live Update 設定を使うプロジェクトでは、`--package liveupdate` で外部コンテンツを選択できます。

パッケージの内容と出力サイズを確認するには、`bundle` に `--bundle-report-html <file>` を指定します。`--build-report-html` と `--build-report-json` は `build` でコンパイルしたリソースについて報告します。[ビルドレポートとバンドルレポート](/manuals/profiling/#build-reports)を参照してください。


## ビルドサーバー {#build-server}

Bob は、その配布物のリリースチャンネルに応じて、ネイティブ拡張のデフォルトのビルドサーバーを選択します。

| Bob のリリースチャンネル | 既定のビルドサーバー |
|---|---|
| `stable` | `https://build.defold.com` |
| `beta` や `alpha` を含むその他のチャンネル | `https://build-stage.defold.com` |

`java -jar bob.jar --version` を実行すると、Bob のバージョンやビルド情報とともにリリースチャンネルを表示できます。`--variant` オプションはエンジンのビルドバリアントを指定するもので、このリリースチャンネルを変更しません。

`--build-server <url>` を渡すと、[自分でホストする Extender サーバー](/manuals/extender-local-setup/)などのサーバーを明示的に選択できます。このオプションは、すべてのリリースチャンネルで既定値を上書きします。

## カスタムシェーダーコンパイラーとの統合における HLSL 出力 {#hlsl-output-in-custom-shader-compiler-integrations}

Bob のシェーダーコンパイルパイプラインを呼び出すツールでは、後段のコンパイラーで最終的なシェーダーバイナリを生成する場合に HLSL をプレーンテキストで出力できます。これはコンパイラー API のオプションです。Bob のコマンドラインには指定しません。既存の `--debug-output-hlsl` フラグはビルドの HLSL 出力を選択しますが、バイナリの代わりにプレーンテキストのソースを選択するものではありません。

共通のコンパイラーファクトリーに `ShaderCompilePipeline.Options` を渡し、`hLSLOutputMode` を設定します。

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

返されたコンパイラーを通常のシェーダービルド処理で使います。既定値の `HLSL_OUTPUT_MODE_BINARY` は通常どおり HLSL をバイナリにコンパイルします。`HLSL_OUTPUT_MODE_SOURCE` はその段階を省略し、後段のコンパイラーに渡す HLSL テキストを返します。共通コンパイラーによるバイナリのルートシグネチャ生成も省略しますが、頂点ステージとフラグメントステージの間のインターフェースの正規化は維持します。このオプションは GLSL、MSL、WGSL、SPIR-V の出力には影響しません。

低レベル API を使う場合は、Java で `Shaderc.ShaderCompilerOptions.hLSLOutputMode`、C++ で `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` を設定します。これらのコンパイラー API はエンジンやビルドのツール群に含まれ、実行時の拡張 SDK とは別です。ソース出力を DX12 ランタイムが要求するバイナリの代わりに使うには、後段でコンパイルする必要があります。

この変更で導入されたインターフェースについては、[シェーダーパイプラインのオプション](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java)と[ネイティブコンパイラーのオプション](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h)を参照してください。
