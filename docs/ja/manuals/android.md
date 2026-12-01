---
title: Android プラットフォーム向けの Defold 開発
brief: このマニュアルでは、Android デバイスで Defold アプリケーションをビルドして実行する方法を説明します
---

# Android 向け開発 {#android-development}

Android デバイスでは、自作のアプリを自由に実行できます。ゲームをビルドして Android デバイスにコピーするのは非常に簡単です。このマニュアルでは、Android 向けにゲームのバンドル（bundle）を作成する手順を説明します。開発中は、コンテンツとコードをデバイスに直接ホットリロード（hot reload）できるため、[開発用アプリ（development app）](/manuals/dev-app) でゲームを実行する方法がよく選ばれます。

## Android と Google Play の署名プロセス {#android-and-google-play-signing-process}

Android では、すべての APK に、デバイスへのインストールまたは更新の前に証明書でデジタル署名を行う必要があります。Android App Bundle を使用する場合は、Play Console にアップロードする前にアプリバンドルに署名するだけで、残りは [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) が処理します。ただし、Google Play やほかのアプリストアへのアップロード、またはストアを介さない配布のために、アプリに手動で署名することもできます。

Defold エディターまたは[コマンドラインツール](/manuals/bob) で Android アプリケーションのバンドルを作成するときに、アプリケーションの署名に使うキーストア（証明書とキーを含みます）とキーストアのパスワードを指定できます。指定しない場合、Defold はデバッグ用キーストアを生成し、アプリケーションバンドルの署名に使用します。

::: important
デバッグ用キーストアで署名したアプリケーションは、Google Play に **絶対に** アップロードしないでください。必ず自分で作成した専用のキーストアを使用してください。
:::

## キーストアの作成 {#creating-a-keystore}

::: sidenote
Defold は Android の署名プロセスにキーストアを使用します。[詳細はこのフォーラムの投稿を参照してください](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084)。
:::

キーストアは [Android Studio を使用して](https://developer.android.com/studio/publish/app-signing#generate-key)、またはターミナル/コマンドプロンプトから作成できます。

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

これにより、キーと証明書を含む `mykeystore.keystore` という名前のキーストアファイルが作成されます。キーと証明書へのアクセスは、パスワード `5Up3r_53cR3t` で保護されます。キーと証明書の有効期間は25年（9125日）です。生成されたキーと証明書は、エイリアス `myAlias` で識別されます。

::: important
キーストアとそのパスワードは、安全な場所に保管してください。自分でアプリケーションに署名して Google Play にアップロードしている場合、キーストアまたはキーストアのパスワードを紛失すると、Google Play 上のアプリケーションを更新する方法がなくなります。Google Play App Signing を使用して Google にアプリケーションの署名を任せると、この問題を回避できます。
:::


## Android アプリケーションバンドルの作成 {#creating-an-android-application-bundle}

エディターを使うと、ゲームのスタンドアロンアプリケーションバンドルを簡単に作成できます。バンドルの作成前に、*game.project* [プロジェクト設定ファイル](/manuals/project-settings/#android) で、アプリに使用するアイコンやバージョンコードなどを指定できます。

バンドルを作成するには、メニューから <kbd>Project ▸ Bundle... ▸ Android Application...</kbd> を選択します。

ランダムなデバッグ用証明書をエディターで自動生成する場合は、*Keystore* と *Keystore password* のフィールドを空のままにします。

![Android バンドルの署名](images/android/sign_bundle.png)

特定のキーストアでバンドルに署名する場合は、*Keystore* と *Keystore password* を指定します。*Keystore* のファイルの拡張子は `.keystore` とし、パスワードは拡張子 `.txt` のテキストファイルに保存する必要があります。キーストア内のキーがキーストア自体とは異なるパスワードを使う場合は、*Key password* も指定できます。

![Android バンドルの署名](images/android/sign_bundle2.png)

Defold は APK ファイルと AAB ファイルの両方の作成に対応しています。*Bundle Format* ドロップダウンから APK または AAB を選択します。

アプリケーションバンドルの設定が完了したら、<kbd>Create Bundle</kbd> を押します。続いて、コンピューター上でバンドルを作成する場所を指定するよう求められます。

![Android アプリケーションパッケージファイル](images/android/apk_file.png)

### Google Play のダウンロードサイズの推定 {#estimating-the-google-play-download-size}

Google Play は、*`.aab`* ファイルをそのままプレイヤーに配信するわけではありません。デバイスの構成ごとに最適化した APK を生成するため、プレイヤーがダウンロードするデータのサイズは、*`.aab`* やユニバーサル *`.apk`* より小さくなります。Bundle ダイアログの *Estimate download size* チェックボックスを有効にすると、バンドルの作成時に推定ダウンロードサイズを確認できます。この推定は、APK と AAB の両方のバンドル形式で利用できます。

![ダウンロードサイズの推定](images/android/sign_bundle.png)

推定値はコンソールに出力されます:

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

また、バンドルの出力フォルダーに `download_size.json` として保存されます。このファイルには、すべてのデバイス構成における最小および最大のダウンロードサイズと、CPU アーキテクチャごとの同じ範囲が、バイト単位で記録されます:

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

コマンドラインからバンドルを作成する場合は、`--download-size-report <path>` を使ってレポートファイルのパスを [Bob](/manuals/bob) に渡します。これは、継続的インテグレーションでゲームのダウンロードサイズの推移を追跡する場合に役立ちます。

推定には [bundletool](https://developer.android.com/tools/bundletool) を使います。Google Play がバンドルから生成する APK を、同じキーストアで署名して生成し、その APK から推定値を計算します。APK の生成には *`.aab`* ファイルの作成と同程度の時間がかかるため、推定はデフォルトでは無効です。推定に失敗した場合は警告が出力され、バンドルは通常どおり作成されますが、レポートファイルは書き込まれません。

:[Build Variants](../shared/build-variants.md)

### Android アプリケーションバンドルのインストール {#installing-an-android-application-bundle}

#### APK のインストール {#installing-an-apk}

*`.apk`* ファイルは、`adb` ツールでデバイスにコピーするか、[Google Play デベロッパーコンソール](https://play.google.com/apps/publish/) 経由で Google Play にコピーできます。

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### エディターを使った APK のインストール {#installing-an-apk-using-editor}

エディターの Bundle ダイアログにある「Install on connected device」と「Launch installed app」のチェックボックスを使うと、*`.apk`* ファイルをインストールして起動できます。

![APK のインストールと起動](images/android/install_and_launch.png)

この機能を使うには、*ADB* をインストールし、接続したデバイスで *USB debugging* を有効にする必要があります。エディターが ADB コマンドラインツールのインストール場所を検出できない場合は、[Preferences](/manuals/editor-preferences/#tools) で指定する必要があります。

#### AAB のインストール {#installing-an-aab}

*.aab* ファイルは、[Google Play デベロッパーコンソール](https://play.google.com/apps/publish/) 経由で Google Play にアップロードできます。[Android bundletool](https://developer.android.com/studio/command-line/bundletool) を使い、*.aab* ファイルから *`.apk`* ファイルを生成してローカルにインストールすることもできます。

## システムパフォーマンスのトレース {#system-performance-traces}

Android のデバッグビルドを使って [Perfetto のシステムトレースを記録](/manuals/profiling/#android-perfetto-system-traces)すると、CPU のスケジューリング、グラフィックスイベント、およびデバイスが対応する GPU データを調べられます。

## ディスプレイのカットアウト {#display-cutouts}

`window.get_reserved_areas()` は、Android 9（API レベル 28）以降でディスプレイのカットアウトの矩形を返します。安全に配置できるレイアウト矩形が必要な場合は `window.get_safe_area()` を使います。座標の単位、非対応プラットフォームでの動作、報告された領域が変化したときのレイアウトの更新方法については、[画面の予約領域](/manuals/porting-guidelines/#reserved-screen-areas)を参照してください。

## R8 による Java コードと Android リソースの縮小 {#shrinking-java-code-with-r8}

R8 は、縮小、最適化、難読化によって Java コードのサイズを削減します。Defold 1.14.0 以降を、対応する Extender ビルドサーバーと組み合わせて使用すると、拡張とその Android 依存関係が提供するレイアウト、ドローアブル、raw リソースなど、未使用の Android リソースも削除します。ゲームアーカイブ内の Defold のゲームアセットは、R8 の処理対象ではありません。

### R8 の有効化 {#enabling-r8}

*game.project* の **Android ▸ R8 Keep Rules** で `/builtins/manifests/android/dmengine.keep` を選択します。これにより Defold の既定のルールを直接使います。

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Java コードを持つすべての拡張に、実行時に必要なクラスの `.keep` ファイルが含まれていることを確認してください。拡張のルールは、ビルド時に選択したプロジェクトのルールと統合されます。R8 を有効にした後、デバイス上でリリースビルドをテストしてください。

**R8 Keep Rules** を空にすると、縮小を行わない D8 を使います。R8 を有効にすると、ネイティブ拡張を含まないプロジェクトでもネイティブ拡張ビルドサービスを使います。

Android のリソース縮小も同じ **R8 Keep Rules** 設定で有効になります。専用のプロジェクト設定はありません。古い Defold SDK では、R8 による縮小の対象はコードのみです。

### 拡張へのルールの追加 {#adding-rules-to-an-extension}

拡張の保持ルールは、`manifests/android` ディレクトリ内の `build.gradle` と同じ場所に配置します。ファイルを追加し、拡張の Java クラスを保持する方法については、[Android 拡張の R8 保持ルール](/manuals/extensions/#r8-keep-rules-for-android)を参照してください。

### Android リソースの保持 {#keeping-android-resources}

名前を指定して動的に参照するリソースには、明示的な保持ルールが必要な場合があります。Android リソースの保持には、Java クラス用の `.keep` ルールとは別に、`tools:keep` を指定した XML ファイルを使います。たとえば、拡張で `dynamic_data` という名前の raw リソースを保持するには、`/myextension/res/android/res/raw/com_example_myextension_keep.xml` を追加します。

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

競合を避けるため、各拡張の XML 保持ファイルには一意のファイル名を使ってください。`tools:keep` の値には、リソース名をカンマ区切りで指定でき、`*` のワイルドカードも使えます。詳しくは、Android の[リソース保持ルールのドキュメント](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep)を参照してください。R8 を有効にした後は、リソースを動的に読み込む機能をリリースビルドでテストしてください。

### 難読化マッピングの保持 {#keeping-the-obfuscation-mapping}

Android のバンドルダイアログで **Generate debug symbols** を有効にするか、Bob に `--with-symbols` を渡すと、ビルドで生成された R8 の `mapping.txt` を保持できます。たとえば、プロジェクトディレクトリで次を実行します。

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

マッピングは、生成された APK または AAB の隣の `<binary-name>.apk.symbols/mapping.txt` に保存されます。たとえば、プロジェクトのタイトルが `My Game` の場合、上記のコマンドは `build/android/MyGame/MyGame.apk.symbols/mapping.txt` を生成します。

マッピングファイルは、生成元のリリースと正確に対応付けて保管してください。このファイルは難読化された Java 名を元の名前に対応付け、スタックトレースを解釈するために使います。別のビルドのマッピングを使うと、誤った結果になることがあります。

## 権限 {#permissions}

Defold エンジンのすべての機能を動作させるには、いくつかの異なる権限が必要です。権限は、*game.project* [プロジェクト設定ファイル](/manuals/project-settings/#android) で指定した `AndroidManifest.xml` に定義されています。Android の権限について詳しくは、[公式ドキュメント](https://developer.android.com/guide/topics/permissions/overview) を参照してください。デフォルトのマニフェストでは、次の権限を要求します。

### android.permission.INTERNET と android.permission.ACCESS_NETWORK_STATE（保護レベル: normal） {#androidpermissioninternet-and-androidpermissionaccess_network_state-protection-level-normal}
アプリケーションが *ネットワークソケット* を開き、ネットワークに関する情報にアクセスできるようにします。これらの権限は、インターネットアクセスに必要です。（[Android 公式ドキュメント](https://developer.android.com/reference/android/Manifest.permission#INTERNET)）および（[Android 公式ドキュメント](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)）。

### android.permission.WAKE_LOCK（保護レベル: normal） {#androidpermissionwake_lock-protection-level-normal}
PowerManager WakeLocks を使い、プロセッサーがスリープ状態になったり、画面が暗くなったりするのを防げるようにします。この権限は、プッシュ通知の受信中にデバイスがスリープ状態になるのを一時的に防ぐために必要です。（[Android 公式ドキュメント](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK)）


## AndroidX の使用 {#using-androidx}
AndroidX は、メンテナンスが終了した従来の Android Support Library を大幅に改善したものです。AndroidX パッケージは、同等の機能と新しいライブラリを提供することで、Support Library を完全に置き換えます。[Asset Portal](/assets) にある Android 拡張のほとんどは AndroidX に対応しています。AndroidX を使用せず、従来の Android Support Library を使用する場合は、[アプリケーションマニフェスト](https://defold.com/manuals/app-manifest/) で `Use Android Support Lib` にチェックを入れると、AndroidX を明示的に無効にできます。

![](images/android/enable_supportlibrary.png)

## よくある質問 {#faq}
:[Android FAQ](../shared/android-faq.md)
