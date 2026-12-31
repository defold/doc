---
title: ネイティブ拡張 - Defold SDK
brief: このマニュアルでは、ネイティブ拡張を作成する際の Defold SDK の使い方を説明します。
---

# Defold SDK {#the-defold-sdk}

Defold SDK には、ネイティブ拡張（native extension）を宣言し、アプリケーションが動作する低水準のネイティブプラットフォーム層や、ゲームロジックを記述する高水準の Lua 層と連携するために必要な機能が含まれています。

## 使い方 {#usage}

C++ の拡張では、集約ヘッダーファイル `dmsdk/sdk.h` をインクルードできます:

```cpp
#include <dmsdk/sdk.h>
```

集約ヘッダーには C++ の宣言が含まれているため、C ソースファイルからはインクルードできません。C ソースファイルでは、必要な C 互換の `.h` ヘッダーを個別にインクルードしてください。たとえば、次のようにします:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

現時点で純粋な C インターフェースを備えているのは dmSDK の一部だけであり、すべての C++ サブシステムに C 版が用意されているわけではありません。利用できる関数と型は、[C API の概要](/ref/overview_defoldc/)と [C++ API の概要](/ref/overview_defoldcpp/)に記載されています。Defold SDK のヘッダーは、[GitHub 上の Defold の各リリース](https://github.com/defold/defold/releases)に、独立した `defoldsdk_headers.zip` アーカイブとして含まれています。これらのヘッダーを使うと、好みのエディターでコード補完を利用できます。

macOS では、Defold はゲームウィンドウに AppKit を使用します。拡張機能で GLFW ウィンドウを使用していた場合は、`<dmsdk/graphics/graphics_native.h>` をインクルードし、`dmGraphics::GetNativeOSXNSView()` を呼び出してウィンドウのコンテンツビュー (`NSView`) を取得してください。

## 1.14.2 でのグラフィックスアダプターのインストール {#graphics-adapter-installation-in-1142}

通常はエンジンが拡張の初期化前にグラフィックスアダプターをインストールします。以下の移行手順は、カスタムエンジンホストやグラフィックスの初期化を管理するネイティブコードが対象です。通常の拡張ではエンジンがすでに持つグラフィックスコンテキストを使ってください。

Defold 1.14.2 以降、`dmGraphics::InstallAdapter()` は `bool` の代わりに `dmGraphics::Result` を返します。成功を示す `dmGraphics::RESULT_OK` の値は 0 です。真偽値による成功判定を、次のような明示的な比較に置き換えてください。

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

結果は次のとおりです。

| 結果 | 意味 |
|---|---|
| `RESULT_OK` | アダプターのインストールに成功しました。 |
| `RESULT_ADAPTER_UNAVAILABLE` | 一致するアダプターが登録されていません。自動選択の場合は、アダプターが 1 つも登録されていません。 |
| `RESULT_ADAPTER_UNSUPPORTED` | 一致するアダプターは登録されていますが、サポートされていません。自動選択の場合は、登録済みのアダプターがすべて非対応です。 |

引数なしの `InstallAdapter()` は登録済みの対応アダプターのうち優先度が最も高いものを選びます。`InstallAdapter(family)` は指定されたファミリーだけを対象とし、別のファミリーにフォールバックしません。`ADAPTER_FAMILY_NONE` を指定しても自動選択にはなりません。自動選択には引数なしのオーバーロードを使います。

インストール時にはアダプターがサポートされているかどうかを確認しますが、ウィンドウやグラフィックスコンテキストは作成しません。このため、正常に戻っても、その後のコンテキスト作成が成功する保証はありません。起動時のフォールバックはエンジンが別に処理します。アダプターの変更や `dmGraphics::Finalize()` の呼び出しの前に、既存のグラフィックスコンテキストを削除してください。現在のアダプターを再度インストールすると、初期化を省略して成功を返します。

この変更で導入された API は[グラフィックス SDK の宣言](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h)を参照してください。
