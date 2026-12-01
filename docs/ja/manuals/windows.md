---
title: Windows プラットフォーム向けの Defold 開発
brief: このマニュアルでは、Windows で Defold アプリケーションをビルドして実行する方法を説明します
---

# Windows 向けの開発 {#windows-development}

Windows プラットフォーム向けの Defold アプリケーション開発では、考慮すべき点はごく少なく、手順もシンプルです。

## グラフィックスバックエンド {#graphics-backends}

Defold 1.14.2 以降の Windows ビルドでは、既定で DirectX 12（**DX12**）を使います。1.14.1 は OpenGL が既定です。[アプリケーションマニフェスト](/manuals/app-manifest/#graphics)の **Graphics (Windows)** で OpenGL、Vulkan、DX12 を選択できます。既定構成に含まれるのは DX12 のみです。フォールバック先を含めるには **OpenGL & DX12** などの組み合わせを選択してください。アップグレード後も OpenGL を使うには **OpenGL** を明示的に選択します。自動選択ではグラフィックスの初期化に失敗した際、エンジンに含まれる別のバックエンドを試せます。`--graphics-adapter` でバックエンドを指定するとフォールバックは無効になります。

既定の DX12 エンジンには Windows 10 以降と、DirectX 12 に対応するグラフィックスデバイスとドライバーが必要です。[エンジン実行環境の対応表](/faq/#q-what-platforms-does-defold-run-on)に挙がっている以前の Windows バージョンを対象とする場合は、**Graphics (Windows)** で **OpenGL** だけを選び、ゲームをバンドルし直してください。これらのシステムでは DX12 専用の既定エンジンは使えません。**OpenGL & DX12** ビルドは DX12 ランタイムがあるシステムでのデバイスのフォールバックに適しています。DX12 ランタイムがないシステムでは OpenGL のみを選択してください。

## プロジェクト設定 {#project-settings}

Windows 固有のアプリケーション設定は、*game.project* 設定ファイルの [Windows セクション](/manuals/project-settings/#windows)で行います。

## アプリケーションアイコン {#application-icon}

Windows ゲームで使用するアプリケーションアイコンは、.ico 形式である必要があります。[ICOConvert](https://www.icoconverter.com/) や [AConvert](https://www.aconvert.com/icon/png-to-ico/) などのオンラインツールを使うと、.png ファイルから .ico ファイルを簡単に作成できます。画像をアップロードし、少なくとも次のアイコンサイズを使用します: 16x16、24x24、32x32、48x48、256x256。

出典: [Microsoft - Windows アプリのアイコンの作成](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### ImageMagick ソフトウェアスイートで .ico ファイルをローカルに作成する {#creating-ico-file-locally-using-imagemagick-software-suite}
[ImageMagick](https://www.imagemagick.org/) は、デジタル画像の編集や加工に使用する、無料のオープンソースソフトウェアスイートです。

1. ImageMagick をインストールします
  * Linux: `apt` を使ってインストールします
```
sudo apt install imagemagick
```
  * Windows: [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows) からダウンロードします:
  * macOS: `brew` を使ってインストールします:
```
brew install imagemagick
```

2. PNG アイコンを用意します。
3. [convert](https://www.imagemagick.org/script/convert.php) ツールを使って PNG を ICO に変換します:
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## よくある質問 {#faq}
:[Windows FAQ](../shared/windows-faq.md)
