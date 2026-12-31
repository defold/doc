---
title: アプリケーションマニフェスト
brief: このマニュアルでは、アプリケーションマニフェストを使ってエンジンから機能を除外する方法を説明します。
---

# アプリケーションマニフェスト {#app-manifest}

アプリケーションマニフェスト（application manifest）は、エンジンにリンクする機能とバックエンドを制御します。使用していない機能を除外すると、ゲームの最終的なバイナリサイズを小さくできるため、除外することをお勧めします。アプリケーションマニフェストには、HTML5 でサポートするブラウザーの最小バージョンや WebAssembly のメモリ設定など、ビルド時のオプションも含まれています。

![](images/app_manifest/create-app-manifest.png)

## マニフェストの適用 {#applying-the-manifest}

`game.project` の **Native Extension → App Manifest** にマニフェストを割り当てます。

## Physics 2D

組み込む Box2D の実装を選択します。

* **Box2D Version 3** - Box2D 3 を組み込みます。明示的に選択した場合に有効になり、従来の実装とは異なるシミュレーション結果になる可能性があるため、既存のプロジェクトでは物理設定の再調整が必要になることがあります。
* **Box2D (Legacy Defold version)** - 従来の Defold の Box2D 実装を組み込みます。これが既定値です。
* **None** - 2D 物理を除外します。

Box2D のソルバー設定はバージョンごとに異なります。詳細は [Box2D のプロジェクト設定](/manuals/project-settings/#box2d)を参照してください。

## Physics 3D

組み込む 3D 物理エンジンを選択します。

* **Bullet** - Bullet 3D を組み込みます。これが既定値です。
* **Box3D** - Box3D とその Lua モジュール `b3d` を組み込みます。
* **None** - 3D 物理を除外します。

3D シミュレーションを実行するには、`game.project` の [Physics → Type](/manuals/project-settings/#physics) を `3D` に設定します。詳しくは、[Box3D の設定と移行のガイド](/manuals/physics/#box3d)を参照してください。

## Rig + Model

リグ（rig）とモデル（model）の機能を制御します。None を選択すると、モデルとリグを完全に除外します（[`Model`](https://defold.com/manuals/model/#model-component) のドキュメントを参照してください）。


## Exclude Record

デスクトップのデバッグビルドから、ネイティブの MP4 録画機能、[`recorder` Lua モジュール](/ref/recorder/)、録画 HTTP サービスを除外します。リリース、ヘッドレス、モバイル、Web の各ビルドには、もともと録画機能は含まれません。操作手順については、[録画マニュアル](/manuals/recording)を参照してください。


## Profiler

プロファイラーの機能をエンジンにリンクする条件を制御します。

* **Debug Only** - デバッグビルドにのみプロファイラーを組み込みます。これが既定値です。
* **None** - すべてのビルドバリアントからプロファイラーの機能を除外します。
* **Always** - デバッグビルドとリリースビルドの両方にプロファイラーを組み込みます。

アプリケーションマニフェストの設定は、ビルドにプロファイラーのコードをリンクするかどうかを制御します。*game.project* の `profiler` にある設定は、実行時のプロファイラーの動作を制御します。利用できる機能の使い方は、[プロファイリングのマニュアル](/manuals/profiling/)を参照してください。


## Sound

サウンドの設定は、エンジンにリンクするサウンドシステムとデコーダーを決定します。

デフォルトでは、Defold はスカラー版の Vorbis デコーダーを使います。SIMD を有効にするには、アプリマニフェストで対象プラットフォームの `context` を編集します。`libs` に `decoder_ogg` を、`excludeLibs` に `decoder_ogg_nosimd` を追加してください。

### Exclude Sound

エンジンからサウンド再生機能をすべて除外します。

### Exclude Sound Decoder: WAV

WAV サウンドリソースのサポートを除外します。

### Exclude Sound Decoder: OGG

Ogg Vorbis サウンドリソースのサポートを除外します。

### Include Sound Decoder: Opus

Ogg Opus サウンドリソースのサポートを組み込みます。Opus デコーダーは既定で除外されているため、`.opus` リソースを再生するには、事前にこのオプションを有効にする必要があります。サポートされている形式については、[サウンドのマニュアル](/manuals/sound/)を参照してください。


## Exclude Input

エンジンから入力処理をすべて除外します。


## Exclude GUI

エンジンから GUI リソース、コンポーネント、および Lua サポートを除外します。プロジェクトが GUI シーンや GUI スクリプトを使わない場合にのみ有効にしてください。ラベルコンポーネントは引き続き利用できます。このオプションは既定で無効です。


## Exclude Particle FX

パーティクルエフェクトのリソース、コンポーネント、および `particlefx` Lua モジュールを除外します。GUI シーン内のパーティクルノードのサポートも除外されますが、パーティクルノードのない GUI シーンは引き続きサポートされます。このオプションを有効にする前に、パーティクルエフェクトへの参照とその API 呼び出しを削除してください。既定では無効です。


## Exclude Tilemaps

タイルマップのリソース、コンポーネント、および `tilemap` Lua モジュールを除外します。プロジェクトがタイルマップコンポーネントやその API を使わない場合にのみ有効にしてください。他のコンポーネントが使うタイルソースは引き続き利用できます。このオプションは既定で無効です。


## Exclude Live Update

エンジンから [Live Update の機能](/manuals/live-update)を除外します。


## Exclude Image

エンジンから `image` スクリプトモジュールを除外します。[リンク](https://defold.com/ref/image/)


## Exclude Types

エンジンから `types` スクリプトモジュールを除外します。[リンク](https://defold.com/ref/types/)


## Exclude Basis Transcoder

エンジンから Basis Universal の[テクスチャ圧縮ライブラリ](/manuals/texture-profiles)を除外します。


## Use Android Support Lib

Android X の代わりに、非推奨の Android Support Library を使用します。[詳細情報](https://defold.com/manuals/android/#using-androidx)。


## Graphics

各プラットフォームに含めるグラフィックスバックエンドを選択します。組み合わせの選択肢には複数のバックエンドが含まれ、優先バックエンドを使用できない場合にエンジンがフォールバックできます。含めるバックエンドを増やすと、エンジンのサイズが大きくなります。

Windows と Linux には別々のフィールドがあります。**DX12** オプションは、Windows で DirectX 12 を選択します。

| フィールド | プラットフォーム | 選択肢 | 既定値 |
|---|---|---|---|
| **Graphics (Linux)** | Linux | OpenGL, Vulkan, OpenGL & Vulkan | OpenGL & Vulkan |
| **Graphics (Windows)** | Windows | OpenGL, Vulkan, DX12, OpenGL & Vulkan, OpenGL & DX12, Vulkan & DX12, OpenGL & Vulkan & DX12 | DX12 |
| **Graphics (macOS)** | macOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | Metal |
| **Graphics (iOS)** | iOS | OpenGL, Metal, Vulkan, OpenGL & Metal, OpenGL & Vulkan | OpenGL |
| **Graphics (Android)** | Android | OpenGL+Vulkan, OpenGL, Vulkan | OpenGL+Vulkan |
| **Graphics (HTML5)** | HTML5 | WebGL, WebGPU, WebGL & WebGPU | WebGL |

表に示す Linux と Windows の既定値は Defold 1.14.2 以降のものです。1.14.1 では、Linux の既定値は OpenGL（ARM64 では OpenGL ES）で、Windows の既定値は OpenGL です。アップグレード後も特定のバックエンドを使い続けるには、アプリケーションマニフェストで明示的に選択します。

Linux の既定の組み合わせでは Vulkan を優先し、利用できない場合は x86-64 では OpenGL、ARM64 では OpenGL ES に切り替わります。Linux ARM64 で **OpenGL** を選択すると OpenGL ES バックエンドを使います。Android の既定の組み合わせでも Vulkan を優先し、OpenGL ES にフォールバックします。Windows の既定構成に含まれるのは DX12 のみです。フォールバック先を含めるには **OpenGL & DX12** などの組み合わせを選択します。

Defold 1.14.2 以降では、自動選択で優先バックエンドがウィンドウを開けない場合やグラフィックスコンテキストを作成できない場合に、エンジンに含まれる別の対応バックエンドを試します。フォールバックには、エンジンに別のバックエンドが含まれている必要があります。`--graphics-adapter=vulkan` などのエンジン引数で明示的に指定すると、そのバックエンドだけが要求され、自動フォールバックは無効になります。マニフェストで除外したバックエンドは追加されません。

macOS はデフォルトでネイティブの Metal バックエンドを使います。macOS と iOS の **Vulkan** は、MoltenVK を介して Vulkan を使います。iOS シミュレーター（`arm64_sim-ios`）は、実機向けの **Graphics (iOS)** の選択にかかわらず、常に Metal を使います。

## Use full text layout system

有効（`true`）にすると、右から左に書く言語を含め、テキストのシェーピングを行う完全なテキストレイアウトシステムが含まれます。TrueType（`.ttf`）または OpenType（`.otf`）フォントを実行時に生成するには、このオプションを有効にし、必要な各フォントリソースの *Glyph Generation* を **Dynamic** に設定します。動的生成は **SDF** モードと **Vector** モードの両方に対応します。詳細は[フォントマニュアル](/manuals/font/#enabling-runtime-fonts)を参照してください。


## Use Rich Text

ラベルと GUI テキストのリッチテキスト解析およびスタイルエフェクトを組み込みます。このオプションは既定で有効です。プロジェクトでプレーンテキストだけが必要な場合は、無効にしてエンジンサイズを削減できます。ラベルと GUI テキストは引き続きサポートされますが、マークアップは書式やエフェクトを適用せずにプレーンテキストとして描画されます。


## ブラウザーの最小バージョン {#minimum-browser-versions}

YAML フィールドの **`minSafariVersion`**、**`minFirefoxVersion`**、**`minChromeVersion`** は、Emscripten が対象とするブラウザーの最小バージョンを指定します。現在の既定値とサポートされる最小バージョンは、スレッドを使用しないターゲットとスレッドを使用するターゲットで異なります。

| ターゲット | Safari | Firefox | Chrome |
|---|---:|---:|---:|
| `wasm-web` | `101000` | `40` | `45` |
| `wasm_pthread-web` | `150000` | `79` | `75` |

該当するターゲットのコンテキスト内で、上書きする値を指定します。スレッドを使用するターゲットには、追加の[ホスティング要件](/manuals/html5/#creating-html5-bundle)もあります。Emscripten の設定リファレンスの [`MIN_SAFARI_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-safari-version)、[`MIN_FIREFOX_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-firefox-version)、[`MIN_CHROME_VERSION`](https://emscripten.org/docs/tools_reference/settings_reference.html#min-chrome-version) を参照してください。

## Initial memory (HTML5)
YAML フィールド名: **`initialMemory`**
既定値: **33554432**

Web アプリケーションに最初に割り当てるメモリ量をバイト単位で指定します。値は WebAssembly のページサイズ（64 KiB）の倍数である必要があります。Emscripten の [`INITIAL_MEMORY`](https://emscripten.org/docs/tools_reference/settings_reference.html#initial-memory) 設定を参照してください。

このオプションはコンパイル時の既定値を指定します。実行時には、*game.project* の [`html5.heap_size`](/manuals/html5/#heap-size) の値がこれを上書きします。

## Stack size (HTML5)
YAML フィールド名: **`stackSize`**
既定値: **5242880**

アプリケーションのスタックサイズをバイト単位で指定します。Emscripten の [`STACK_SIZE`](https://emscripten.org/docs/tools_reference/settings_reference.html#stack-size) 設定を参照してください。
