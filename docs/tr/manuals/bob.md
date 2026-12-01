---
title: Defold proje derleyicisi kılavuzu
brief: Bob, Defold projelerini derlemek için kullanılan bir komut satırı aracıdır. Bu kılavuz aracın nasıl kullanılacağını açıklar.
---

# Derleyici Bob {#bob-the-builder}

Bob, Defold projelerini normal düzenleyici iş akışının dışında derlemek (build) için kullanılan bir komut satırı aracıdır.

Bob verileri derleyebilir (düzenleyicideki <kbd>Project ▸ Build</kbd> menü öğesini seçerek yapılan derleme adımına karşılık gelir), veri arşivleri oluşturabilir ve bağımsız uygulama dağıtım paketleri (bundle) hazırlayabilir (düzenleyicideki <kbd>Project ▸ Bundle ▸ ...</kbd> menü öğesinin seçeneklerine karşılık gelir)

Bob, derleme için gereken her şeyi içeren bir Java _JAR_ arşivi olarak dağıtılır. En son *bob.jar* dağıtımını [GitHub Releases sayfasında](https://github.com/defold/defold/releases) bulabilirsiniz. Bir sürüm seçin, ardından *bob/bob.jar* dosyasını indirin. Çalıştırmak için OpenJDK 25 gerekir.

Uyumlu OpenJDK 25 dağıtımlarının indirme adresleri:
* [Microsoft tarafından sunulan OpenJDK 25](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-25)
* [Adoptium Working Group tarafından sunulan OpenJDK 25](https://github.com/adoptium/temurin25-binaries/releases) / [Adoptium.net](https://adoptium.net/)

Windows kullanıyorsanız OpenJDK için `.msi` kurulum dosyasını seçin.

## Kullanım {#usage}

Bob, bir kabuktan veya komut satırından `java` (Windows'ta `java.exe`) çağrılarak ve Bob Java arşivi bağımsız değişken olarak verilerek çalıştırılır:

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

`--texture-compression`, değer almayan bir anahtardır. Doku profillerinde (texture profile) seçilen sıkıştırmayı etkinleştirmek için bu anahtarı ekleyin; doku sıkıştırmayı devre dışı bırakmak için kullanmayın. Eski `--texture-compression=true` biçimi hâlâ kabul edilir. Eski `--texture-compression=false` biçimi yok sayılır ve bir uyarı üretir; bunun yerine anahtarı hiç kullanmayın.

Kullanılabilir komutlar:

`clean`
: Derleme dizinindeki derlenmiş dosyaları siler.

`distclean`
: Derleme dizinindeki tüm dosyaları siler.

`build`
: Seçili derleme köklerinden erişilebilen kaynakları derler ve bağımlılık grafiğini derleme çıktı dizinine `game.graph.json` olarak kaydeder. Varsayılan kök `game.project` dosyasıdır. Başka kökler belirtmek için `--build-input` veya `--build-input-file` kullanın. Bir [arşiv bildirimi](/manuals/archive-manifest/) kullanıyorsanız paket kuralları da kaynak seçebilir. `build` komutu, `bundle` komutunun arşivleyeceği derlenmiş kaynakları üretir.

`bundle`
: Derlenmiş kaynaklardan arşivler oluşturur ve Base seçiliyse platforma özgü bir uygulama dağıtım paketi üretir. Hedefi `--platform` ile belirtin. Bob, uygulamaya proje başlığını ad olarak verir ve uygulamayı derleme çıktı dizinine ya da `--bundle-output` ile belirtilen dizine yerleştirir. Varsayılan motor çeşidi `release` değeridir. Hata ayıklanabilir bir yürütülebilir dosya için `--variant debug`, içeriksiz bir uygulama için `--exclude-archive` kullanın.

`resolve`
: Tüm harici kütüphane bağımlılıklarını çözümler.

Kullanılabilir platformlar ve mimariler:

`x86_64-macos`
: 64 bit macOS

`arm64-macos`
: Apple Silicon (ARM) üzerinde macOS

`x86_64-win32`
: 64 bit Windows

`x86_64-linux`
: 64 bit Linux

`arm64-linux`
: Raspberry Pi ve Linux tabanlı el tipi cihazlar için Linux ARM64.

`arm64_sim-ios`
: Apple Silicon Mac'lerde iOS Simulator. Simülatör dağıtım paketleri bir imzalama kimliği veya sağlama profili kullanmaz, bu nedenle `--identity` ve `--mobileprovisioning` yok sayılır.

`arm64-ios`
: 64 bit iOS. Varsayılan olarak `--architectures` bağımsız değişkeninin değeri `arm64-ios` olur.

`armv7-android`
: 32 bit `armv7-android`, 64 bit `arm64-android` ve 64 bit `x86_64-android` mimarilerinin kullanılabildiği Android. Varsayılan olarak `--architectures` bağımsız değişkeninin değeri `armv7-android,arm64-android` olur. `x86_64-android` mimarisi isteğe bağlıdır (esas olarak Android emülatörleri, ChromeOS ve Windows Subsystem for Android için kullanışlıdır) ve açıkça eklenmesi gerekir.

`wasm-web`
: `wasm-web` ve `wasm_pthread-web` mimarilerinin kullanılabildiği HTML5. Varsayılan olarak `--architectures` bağımsız değişkeninin değeri `wasm-web` olur.

Bob varsayılan olarak geçerli dizinde bir proje arar ve `game.project` dosyasından erişilebilen kaynakları (resource) derleyerek *build/default* dizinine yerleştirir. Başvurusu olmayan kaynaklar derlenmez. Kod, çalışma sırasında ham dosyaları yollarını kullanarak yüklüyorsa bunları [Custom Resources proje ayarı](/manuals/project-settings/#custom-resources) aracılığıyla projeye dahil edin; diğer Defold kaynakları için bir derleme kökünden erişilebilen bir başvuru gerekir.

```sh
$ cd /Applications/Defold-beta/branches/14/4/main
$ java -jar bob.jar
100%
$
```

Birden fazla komutu birlikte çalıştırabilirsiniz. Bu örnek kitaplıkları çözümler, derleme çıktısını temizler, kaynakları derler ve macOS için uygulamanın dağıtım paketini oluşturur:

```sh
java -jar bob.jar --platform x86_64-macos resolve distclean build bundle
```

### Derleme ve paketleme aşamalarını ayrı çalıştırma {#separate-build-and-bundle-stages}

Komutları ayrı süreçlerde veya CI aşamalarında çalıştırırken `game.graph.json` dahil derleme çıktı dizinini saklayın. Her iki komutta da aynı projeyi, derleme çıktı dizinini, platformu, mimarileri, motor çeşidini ve derleyici ayarlarını kullanın. Paketleme sırasında Bob geçerli arşiv bildirimini okur ve kaydedilmiş grafiği kullanır. Kaynak varlıklar değişirse veya bildirim kuralları henüz grafikte yer almayan kaynakları seçerse derlemeyi yeniden çalıştırın.

```sh
java -jar bob.jar --platform x86_64-linux build
java -jar bob.jar --platform x86_64-linux --bundle-output dist bundle
```

`--experimental-path-minification` kullanıyorsanız bu seçeneği her iki komuta da verin ve `minified_paths.json` dosyasını derleme çıktısıyla birlikte saklayın. Bob kaydedilen eşlemeyi doğrular ve yeniden derleme gerektiğinde bunu bildirir.

### Arşiv paketlerini seçme {#selecting-archive-packages}

`build` ve `bundle` komutlarını ayrı ayrı çalıştırırken her ikisinde de aynı paketleri seçin. Paketlerin nasıl tanımlandığını öğrenmek için [Arşiv bildirimleri](/manuals/archive-manifest/) kılavuzuna bakın.

| Seçim | Dağıtım çıktısı |
| --- | --- |
| Seçim bayrağı yok | Base paketi harici paketlerin içeriğini de kapsayan, kendi kendine yeten bir uygulama. |
| `--all-packages` | Harici paketlerden ayrılmış Base paketini içeren uygulama ve tüm harici paketler. |
| `--package base` | Yalnızca harici paketlerden ayrılmış Base paketini içeren uygulama. Başlangıçta gerekli kaynaklar Base paketinde kalır. |
| `--package common --package halloween` | Yalnızca adı verilen harici paketler. Uygulama da gerekiyorsa `--package base` ekleyin. |

`--all-packages` değer almaz. Ya bu seçeneği tek başına kullanın ya da paketleri seçmek için `--package <name>` seçeneğini tekrarlayın. `--package` ile `--all-packages`, `--build-input` veya `--build-input-file` birlikte kullanılamaz. Seçili paketler derlendiğinde diğer derleme sonuçları korunur. Paketleme aşaması seçili paketleri yeniden oluşturur, diğer paketlerin çıktılarını korur.

`--archive` (`-a`) kullanımdan kaldırılmıştır ve yok sayılır. `--liveupdate yes` tüm paketleri seçer, `--liveupdate no` ise varsayılan seçimi korur. Her iki değer de seçeneğin kullanımdan kaldırıldığına ilişkin bir uyarı üretir. Açıkça belirtilen paket seçimi önceliklidir. Eski Live Update ayarlarını kullanan projeler harici içeriklerini `--package liveupdate` ile seçebilir.

Paket içeriklerini ve çıktı boyutlarını görmek için `bundle` komutuyla `--bundle-report-html <file>` kullanın. `--build-report-html` ve `--build-report-json`, `build` sırasında derlenen kaynakları raporlar. [Derleme ve dağıtım paketi raporlarına](/manuals/profiling/#build-reports) bakın.


## Derleme sunucusu {#build-server}

Bob, yerel kod eklentileri için varsayılan derleme sunucusunu dağıtımının sürüm kanalına göre seçer:

| Bob sürüm kanalı | Varsayılan derleme sunucusu |
|---|---|
| `stable` | `https://build.defold.com` |
| `beta` ve `alpha` dahil diğer tüm kanallar | `https://build-stage.defold.com` |

Bob'un sürüm ve derleme bilgileriyle birlikte sürüm kanalını görüntülemek için `java -jar bob.jar --version` komutunu çalıştırın. `--variant` seçeneği, motorun derleme varyantını denetler ve bu sürüm kanalını değiştirmez.

[Kendi barındırdığınız bir Extender sunucusu](/manuals/extender-local-setup/) dahil olmak üzere bir sunucuyu açıkça seçmek için `--build-server <url>` seçeneğini geçirin. Bu seçenek, her sürüm kanalı için varsayılan sunucunun yerine geçer.

## Özel gölgelendirici derleyicisi tümleştirmelerinde HLSL çıktısı {#hlsl-output-in-custom-shader-compiler-integrations}

Bob'un gölgelendirici derleme hattını çağıran araçlar, nihai ikili gölgelendirici dosyasını sonraki bir derleyici üretecekse düz metin HLSL çıktısını seçebilir. Bu, derleyici API'sinin bir seçeneğidir. Bob'un komut satırında sunulmaz. Mevcut `--debug-output-hlsl` bayrağı derleme için HLSL çıktısını seçer. İkili çıktı yerine düz metin kaynak kodu istemek için kullanılmaz.

Ortak derleyici fabrikasına `ShaderCompilePipeline.Options` iletin ve `hLSLOutputMode` değerini ayarlayın:

```java
import com.dynamo.bob.Platform;
import com.dynamo.bob.pipeline.Shaderc;
import com.dynamo.bob.pipeline.ShaderCompilers;
import com.dynamo.bob.pipeline.shader.ShaderCompilePipeline;

ShaderCompilePipeline.Options options = new ShaderCompilePipeline.Options();
options.hLSLOutputMode = Shaderc.HLSLOutputMode.HLSL_OUTPUT_MODE_SOURCE;
var compiler = ShaderCompilers.GetCommonShaderCompiler(Platform.X86_64Win32, options);
```

Döndürülen derleyiciyi normal gölgelendirici derleme sürecinde kullanın. Varsayılan `HLSL_OUTPUT_MODE_BINARY` normal ikili HLSL derleme yolunu korur. `HLSL_OUTPUT_MODE_SOURCE` ikili derleme aşamasını atlar ve sonraki derleyiciye iletilmek üzere HLSL metni döndürür. Bu seçenek, ortak derleyicide ikili kök imzası üretimini de atlar ancak köşe ve parça aşamaları arasındaki arayüzün normalleştirilmesini korur. GLSL, MSL, WGSL ve SPIR-V çıktıları değişmez.

Daha alt düzey API'leri kullanan araçlarda Java'da `Shaderc.ShaderCompilerOptions.hLSLOutputMode`, C++'ta `dmShaderc::ShaderCompilerOptions::m_HLSLOutputMode` değerini ayarlayın. Bu derleyici API'leri motor ve derleme araçlarının parçasıdır. Çalışma zamanı için kullanılan eklenti SDK'sından ayrıdır. Kaynak çıktısının DX12 çalışma zamanının beklediği ikili dosyanın yerini alabilmesi için sonraki bir aşamada derlenmesi gerekir.

Bu değişiklikle eklenen arayüzler için [gölgelendirici derleme hattının seçeneklerine](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/pipeline/shader/ShaderCompilePipeline.java) ve [yerel derleyicinin seçeneklerine](https://github.com/defold/defold/blob/6cdae55239d20fe3fe6918bf7ffb11aa0917fd4f/engine/shaderc/src/shaderc.h) bakın.
