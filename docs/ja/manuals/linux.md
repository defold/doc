---
title: Linux プラットフォーム向けの Defold 開発
brief: このマニュアルでは、Linux で Defold アプリケーションをビルドして実行する方法を説明します
---

# Linux 向けの開発 {#linux-development}

Defold は Ubuntu 24.04 LTS 以降をサポートしています。Linux 版エディターは x86-64 で動作します。ゲームは x86-64 向けにも ARM64 向けにもバンドルできます。

## グラフィックスバックエンド {#graphics-backends}

Defold 1.14.2 以降の Linux ビルドには、既定で Vulkan とフォールバック用の OpenGL が含まれます。エンジンはまず Vulkan を試し、利用できない場合やグラフィックスの初期化に失敗した場合は、x86-64 では OpenGL、ARM64 では OpenGL ES を試します。1.14.1 の既定値は x86-64 では OpenGL、ARM64 では OpenGL ES です。

[アプリケーションマニフェスト](/manuals/app-manifest/#graphics)の **Graphics (Linux)** で **OpenGL & Vulkan**、**Vulkan**、**OpenGL** を選択できます。バックエンドが 1 種類だけのエンジンでは、含まれていないバックエンドにフォールバックできません。`--graphics-adapter=vulkan` などのエンジン引数で明示的に指定した場合も、自動フォールバックは無効になります。

1.14.2 では Vulkan ランタイムを動的に読み込みます。Vulkan ローダーがない場合でも、両方のバックエンドを含むエンジンは OpenGL を使って起動できます。Vulkan で動作させるには、機能する Vulkan ローダーと互換性のあるドライバーが必要です。どのバックエンドが選択されたか、初期化に失敗した理由は何かを確認するには、エンジンのログを調べてください。

これらはゲームエンジンの既定値です。エディター自体のグラフィックス要件は別に定められています。エディターの問題を調べるには、以下の FAQ を参照してください。

## よくある質問 {#faq}
:[Linux FAQ](../shared/linux-faq.md)
