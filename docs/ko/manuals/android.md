---
title: Android 플랫폼용 Defold 개발
brief: 이 매뉴얼은 Android 기기에서 Defold 어플리케이션을 빌드하고 실행하는 방법을 설명합니다
---

# Android 개발

Android 기기에서는 직접 만든 앱을 자유롭게 실행할 수 있습니다. 게임 버전을 빌드해서 Android 기기에 복사하는 과정도 매우 간단합니다. 이 매뉴얼은 게임을 Android용으로 번들링하는 데 필요한 단계를 설명합니다. 개발 중에는 컨텐츠와 코드를 기기에 직접 핫 리로드할 수 있으므로 [development app](/manuals/dev-app)을 통해 게임을 실행하는 방식을 선호하는 경우가 많습니다.

## Android 및 Google Play 서명 프로세스

Android는 모든 APK가 기기에 설치되거나 업데이트되기 전에 인증서로 디지털 서명되어 있어야 합니다. Android App Bundles를 사용하는 경우 Play Console에 업로드하기 전에 앱 번들만 서명하면 되며, 나머지는 [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play)이 처리합니다. 하지만 Google Play, 다른 앱 스토어 또는 스토어 외부 배포를 위해 앱을 수동으로 서명할 수도 있습니다.

Defold 에디터나 [커맨드 라인 도구](/manuals/bob)에서 Android 어플리케이션 번들을 만들 때, 어플리케이션 서명에 사용할 keystore(인증서와 키가 들어 있음)와 keystore password를 제공할 수 있습니다. 제공하지 않으면 Defold가 debug keystore를 생성하고 이를 사용해 어플리케이션 번들을 서명합니다.

::: important
debug keystore로 서명된 어플리케이션은 **절대로** Google Play에 업로드하면 안 됩니다. 항상 직접 만든 전용 keystore를 사용하세요.
:::

## keystore 만들기 {#creating-a-keystore}

::: sidenote
Defold는 Android 서명 프로세스에 keystore를 사용합니다. [자세한 정보는 이 포럼 게시물에서 확인할 수 있습니다](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084).
:::

[Android Studio를 사용해](https://developer.android.com/studio/publish/app-signing#generate-key) keystore를 만들거나 터미널/명령 프롬프트에서 만들 수 있습니다.

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

이 명령은 키와 인증서가 들어 있는 `mykeystore.keystore`라는 keystore 파일을 만듭니다. 키와 인증서에 대한 액세스는 암호 `5Up3r_53cR3t`로 보호됩니다. 키와 인증서는 25년(9125일) 동안 유효합니다. 생성된 키와 인증서는 alias `myAlias`로 식별됩니다.

::: important
keystore와 관련 암호를 안전한 위치에 보관하세요. 어플리케이션을 직접 서명해서 Google Play에 업로드한 뒤 keystore나 keystore password를 잃어버리면 Google Play의 어플리케이션을 업데이트할 방법이 없습니다. Google Play App Signing을 사용하고 Google이 어플리케이션을 대신 서명하게 하면 이 문제를 피할 수 있습니다.
:::


## Android 어플리케이션 번들 만들기 {#creating-an-android-application-bundle}

에디터를 사용하면 게임용 독립 어플리케이션 번들을 쉽게 만들 수 있습니다. 번들링하기 전에 *game.project* [프로젝트 설정 파일](/manuals/project-settings/#android)에서 앱에 사용할 아이콘, version code 등을 지정할 수 있습니다.

번들링하려면 메뉴에서 <kbd>Project ▸ Bundle... ▸ Android Application...</kbd>을 선택합니다.

에디터가 무작위 디버그 인증서를 자동으로 만들게 하려면 *Keystore* 및 *Keystore password* 필드를 비워 둡니다.

![Signing Android bundle](images/android/sign_bundle.png)

특정 keystore로 번들을 서명하려면 *Keystore*와 *Keystore password*를 지정합니다. *Keystore*는 `.keystore` 파일 확장자를 가진 파일이어야 하며, 암호는 `.txt` 확장자를 가진 텍스트 파일에 저장되어 있어야 합니다. keystore 안의 키가 keystore 자체와 다른 암호를 사용하는 경우 *Key password*를 지정할 수도 있습니다.

![Signing Android bundle](images/android/sign_bundle2.png)

Defold는 APK와 AAB 파일 생성을 모두 지원합니다. *Bundle Format* 드롭다운에서 APK 또는 AAB를 선택합니다.

어플리케이션 번들 설정을 구성했으면 <kbd>Create Bundle</kbd>을 누릅니다. 그러면 컴퓨터에서 번들을 만들 위치를 지정하라는 메시지가 표시됩니다.

![Android Application Package file](images/android/apk_file.png)

### Google Play 다운로드 크기 추정하기 {#estimating-the-google-play-download-size}

Google Play는 *`.aab`* 파일을 플레이어에게 전달하지 않습니다. 각 기기 구성에 최적화된 APK를 생성하므로 플레이어가 다운로드하는 파일은 *`.aab`* 또는 범용 *`.apk`*보다 작습니다. 번들을 만들 때 예상 다운로드 크기를 확인하려면 Bundle 대화상자에서 *Estimate download size* 체크박스를 선택합니다. 이 추정 기능은 APK와 AAB 번들 포멧 모두에서 사용할 수 있습니다.

![다운로드 크기 추정](images/android/sign_bundle.png)

추정 결과는 콘솔에 출력됩니다.

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

또한 번들 출력 폴더에 `download_size.json`으로 저장됩니다. 이 파일에는 모든 기기 구성에 걸친 최소 및 최대 다운로드 크기가 바이트 단위로 기록되며, 각 CPU 아키텍처별 최소 및 최대 크기도 기록됩니다.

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

커맨드 라인에서 번들링할 때는 `--download-size-report <path>`를 사용해 리포트 파일 경로를 [Bob](/manuals/bob)에 전달합니다. 지속적 통합 환경에서 시간에 따른 게임 다운로드 크기의 변화를 추적하는 데 유용합니다.

추정치는 [bundletool](https://developer.android.com/tools/bundletool)을 사용해, Google Play가 번들에서 생성할 APK를 같은 keystore로 서명한 뒤 계산합니다. 이 APK들을 생성하는 데는 *`.aab`* 파일을 만드는 것과 비슷한 시간이 걸리므로 추정 기능은 기본적으로 비활성화되어 있습니다. 추정에 실패하면 경고가 출력되고 번들은 평소대로 생성되지만, 리포트 파일은 작성되지 않습니다.

:[Build Variants](../shared/build-variants.md)

### Android 어플리케이션 번들 설치하기

<a id="installing-an-apk"></a>

#### APK 설치하기

*`.apk`* 파일은 `adb` 도구를 사용해 기기에 복사하거나 [Google Play developer console](https://play.google.com/apps/publish/)을 통해 Google Play에 업로드할 수 있습니다.

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### 에디터를 사용해 APK 설치하기

Bundle 대화상자의 "Install on connected device" 및 "Launch installed app" 체크박스를 사용해 *`.apk`* 파일을 설치하고 실행할 수 있습니다.

![Install and Launch APK](images/android/install_and_launch.png)

이 기능이 작동하려면 *ADB*가 설치되어 있고 연결된 기기에서 *USB debugging*이 활성화되어 있어야 합니다. 에디터가 ADB 커맨드 라인 도구의 설치 위치를 감지하지 못하면 [Preferences](/manuals/editor-preferences/#tools)에서 위치를 지정해야 합니다.

#### AAB 설치하기

*.aab* 파일은 [Google Play developer console](https://play.google.com/apps/publish/)을 통해 Google Play에 업로드할 수 있습니다. 또한 [Android bundletool](https://developer.android.com/studio/command-line/bundletool)을 사용해 *.aab* 파일에서 *`.apk`* 파일을 생성하고 로컬에 설치할 수도 있습니다.

## 시스템 성능 추적 {#system-performance-traces}

Android 디버그 빌드에서 [Perfetto 시스템 트레이스를 기록](/manuals/profiling/#android-perfetto-system-traces)하여 CPU 스케줄링, 그래픽 이벤트, 지원되는 GPU 데이터를 확인할 수 있습니다.

## 디스플레이 컷아웃 {#display-cutouts}

`window.get_reserved_areas()`는 Android 9(API level 28) 이상에서 디스플레이 컷아웃 사각형을 반환합니다. 안전한 레이아웃 사각형이 필요하면 `window.get_safe_area()`를 사용하세요. 좌표 단위, 미지원 플랫폼의 동작, 보고된 영역이 바뀔 때 레이아웃을 갱신하는 방법은 [예약된 화면 영역](/manuals/porting-guidelines/#reserved-screen-areas)을 참고하세요.

## R8로 Java 코드 및 Android 리소스 크기 줄이기 {#shrinking-java-code-with-r8}

R8은 코드 축소, 최적화, 난독화를 통해 Java 코드의 크기를 줄입니다. Defold 1.14.0 이상과 호환되는 Extender 빌드 서버에서는 익스텐션과 해당 Android 종속성이 제공하는 레이아웃, drawable, raw 리소스 등의 사용되지 않는 Android 리소스도 제거합니다. 게임 아카이브에 있는 Defold 게임 에셋은 R8이 처리하지 않습니다.

### R8 활성화하기 {#enabling-r8}

*game.project*의 **Android ▸ R8 Keep Rules**에서 `/builtins/manifests/android/dmengine.keep`를 선택합니다. 이렇게 하면 Defold의 기본 규칙을 바로 사용합니다.

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Java 코드를 사용하는 모든 익스텐션이 런타임에 필요한 클래스를 위한 `.keep` 파일을 제공하는지 확인하세요. 빌드할 때 익스텐션 규칙을 선택한 프로젝트 규칙과 결합합니다. R8을 활성화한 후에는 기기에서 릴리스 빌드를 테스트하세요.

**R8 Keep Rules**를 비워 두면 축소 없이 D8을 사용합니다. R8을 활성화하면 네이티브 익스텐션이 없는 프로젝트도 네이티브 익스텐션 빌드 서비스를 사용합니다.

Android 리소스 축소도 같은 **R8 Keep Rules** 설정으로 활성화하며, 별도의 프로젝트 설정은 없습니다. 이전 Defold SDK에서는 R8이 코드만 축소합니다.

### 익스텐션에 규칙 추가하기 {#adding-rules-to-an-extension}

익스텐션의 keep 규칙은 `build.gradle` 옆의 `manifests/android` 디렉토리에 둡니다. 파일을 추가하고 익스텐션의 Java 클래스를 보존하는 방법은 [Android 익스텐션용 R8 keep 규칙](/manuals/extensions/#r8-keep-rules-for-android)을 참고하세요.

### Android 리소스 보존하기 {#keeping-android-resources}

이름으로 동적으로 조회하는 리소스에는 명시적인 keep 규칙이 필요할 수 있습니다. Android 리소스에는 Java 클래스용 `.keep` 규칙과 별도로 `tools:keep`가 있는 XML 파일을 사용합니다. 예를 들어 익스텐션에서 `dynamic_data`라는 raw 리소스를 보존하려면 `/myextension/res/android/res/raw/com_example_myextension_keep.xml`을 추가할 수 있습니다.

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

충돌을 피하려면 각 익스텐션의 XML keep 파일에 고유한 파일명을 사용하세요. `tools:keep` 값은 쉼표로 구분된 리소스 이름 목록과 `*` 와일드카드를 지원합니다. 자세한 내용은 Android의 [리소스 keep 규칙 문서](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep)를 참고하세요. R8을 활성화한 후에는 리소스를 동적으로 로드하는 기능을 릴리스 빌드에서 테스트하세요.

### 난독화 매핑 보관하기 {#keeping-the-obfuscation-mapping}

빌드에서 R8의 `mapping.txt`가 생성될 때 이 파일을 보관하려면 Android 번들 대화상자에서 **Generate debug symbols**를 활성화하거나 Bob에 `--with-symbols`를 전달합니다. 예를 들어 프로젝트 디렉토리에서 다음을 실행합니다.

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

매핑은 생성된 APK 또는 AAB 옆에 `<binary-name>.apk.symbols/mapping.txt`로 저장됩니다. 예를 들어 프로젝트 제목이 `My Game`이면 위 명령은 `build/android/MyGame/MyGame.apk.symbols/mapping.txt`를 생성합니다.

매핑 파일은 해당 파일을 생성한 정확한 릴리스와 함께 보관하세요. 이 파일은 난독화된 Java 이름을 원래 이름에 매핑하여 스택 트레이스를 해석할 수 있게 합니다. 다른 빌드의 매핑을 사용하면 잘못된 결과가 나올 수 있습니다.

## 권한

Defold 엔진의 모든 기능이 작동하려면 여러 권한이 필요합니다. 권한은 *game.project* [프로젝트 설정 파일](/manuals/project-settings/#android)에 지정된 `AndroidManifest.xml`에 정의됩니다. Android 권한에 대한 자세한 내용은 [공식 문서](https://developer.android.com/guide/topics/permissions/overview)에서 확인할 수 있습니다. 기본 메니페스트에서는 다음 권한을 요청합니다.

### android.permission.INTERNET and android.permission.ACCESS_NETWORK_STATE (Protection level: normal)
어플리케이션이 *네트워크 소켓*을 열고 네트워크에 대한 정보에 액세스할 수 있게 합니다. 이 권한은 인터넷 액세스에 필요합니다. ([Android 공식 문서](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) 및 ([Android 공식 문서](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)).

### android.permission.WAKE_LOCK (Protection level: normal)
PowerManager WakeLocks를 사용해 프로세서가 sleep 상태가 되거나 화면이 어두워지는 것을 막을 수 있게 합니다. 이 권한은 푸시 알림을 받는 동안 기기가 잠시 sleep 상태가 되지 않도록 하는 데 필요합니다. ([Android 공식 문서](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK))


## AndroidX 사용하기
AndroidX는 더 이상 유지보수되지 않는 기존 Android Support Library를 크게 개선한 것입니다. AndroidX 패키지는 기능 동등성과 새 라이브러리를 제공하여 Support Library를 완전히 대체합니다. [Asset Portal](/assets)의 Android 익스텐션 대부분은 AndroidX를 지원합니다. AndroidX를 사용하지 않으려면 [어플리케이션 메니페스트](https://defold.com/manuals/app-manifest/)에서 `Use Android Support Lib`를 체크해 기존 Android Support Library를 명시적으로 활성화할 수 있습니다.

![](images/android/enable_supportlibrary.png)

## FAQ
:[Android FAQ](../shared/android-faq.md)
