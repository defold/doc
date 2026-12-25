---
title: Yerel kod eklentileri - Defold SDK
brief: Bu kılavuz, yerel kod eklentileri oluştururken Defold SDK ile nasıl çalışılacağını açıklar.
---

# Defold SDK

Defold yazılım geliştirme kiti (SDK), bir yerel kod eklentisini (native extension) bildirmek için gereken işlevlerin yanı sıra uygulamanın çalıştığı düşük düzeyli yerel platform katmanıyla ve oyun mantığının oluşturulduğu yüksek düzeyli Lua katmanıyla etkileşim kurmak için gereken işlevleri içerir.

## Kullanım

C++ eklentileri, diğer başlıkları bir araya getiren `dmsdk/sdk.h` başlık dosyasını (header file) dahil edebilir:

```cpp
#include <dmsdk/sdk.h>
```

Birleştirilmiş başlık dosyası, C++ bildirimleri içerir ve bir C kaynak dosyasından dahil edilemez. C kaynak dosyalarına, gereken C uyumlu `.h` başlık dosyalarını ayrı ayrı dahil etmeniz önerilir; örneğin:

```c
#include <dmsdk/extension/extension.h>
#include <dmsdk/dlib/configfile.h>
#include <dmsdk/resource/resource.h>
```

Şu anda dmSDK'nin yalnızca bir bölümünde saf C arayüzü bulunur; her C++ alt sisteminin C karşılığı yoktur. Kullanılabilir işlevler ve türler, [C API'sine genel bakış](/ref/overview_defoldc/) ve [C++ API'sine genel bakış](/ref/overview_defoldcpp/) sayfalarında belgelenmiştir. Defold SDK başlık dosyaları, ayrı bir `defoldsdk_headers.zip` arşivi olarak Defold'un [GitHub'da yayımlanan her sürümüne](https://github.com/defold/defold/releases) dahil edilir. Bu başlık dosyalarını, tercih ettiğiniz düzenleyicide kod tamamlama için kullanabilirsiniz.

Defold, macOS'ta oyun penceresi için AppKit kullanır. Uzantınız daha önce bir GLFW penceresi kullanıyorsa pencerenin içerik görünümünü (`NSView`) almak için `<dmsdk/graphics/graphics_native.h>` başlık dosyasını ekleyin ve `dmGraphics::GetNativeOSXNSView()` çağrısı yapın.

## 1.14.2'de grafik bağdaştırıcısını kurma {#graphics-adapter-installation-in-1142}

Motor normalde eklentileri başlatmadan önce grafik bağdaştırıcısını kurar. Aşağıdaki geçiş adımları, motoru barındıran özel uygulamalar ve grafikleri kendisi başlatan yerel kod için geçerlidir. Sıradan eklentiler motorun mevcut grafik bağlamını kullanmalıdır.

Defold 1.14.2'den itibaren `dmGraphics::InstallAdapter()`, `bool` yerine `dmGraphics::Result` döndürür. Başarı, sayısal değeri sıfır olan `dmGraphics::RESULT_OK` ile bildirilir. Mantıksal başarı denetimlerini açık bir karşılaştırmayla değiştirin:

```cpp
#include <dmsdk/graphics/graphics.h>

// Automatic selection before creating a graphics context.
dmGraphics::Result result = dmGraphics::InstallAdapter();
if (result != dmGraphics::RESULT_OK)
{
    // Report failure and stop graphics initialization.
}
```

Olası sonuçlar şunlardır:

| Sonuç | Anlamı |
|---|---|
| `RESULT_OK` | Bir bağdaştırıcı başarıyla kuruldu. |
| `RESULT_ADAPTER_UNAVAILABLE` | İstekle eşleşen kayıtlı bağdaştırıcı yoktur. Otomatik seçimde bu sonuç hiçbir bağdaştırıcının kayıtlı olmadığını gösterir. |
| `RESULT_ADAPTER_UNSUPPORTED` | İstekle eşleşen bir bağdaştırıcı kayıtlıdır ancak sistem tarafından desteklenmez. Otomatik seçimde bu sonuç kayıtlı bağdaştırıcıların hiçbirinin desteklenmediğini gösterir. |

Argümansız `InstallAdapter()` çağrısı, desteklenen kayıtlı bağdaştırıcılar arasından en yüksek öncelikliyi seçer. `InstallAdapter(family)` yalnızca belirtilen aileyi değerlendirir, başka bir aileye geçmez. `ADAPTER_FAMILY_NONE` otomatik seçim istemez. Otomatik seçim için işlevin argümansız biçimini kullanın.

Kurulum sırasında bağdaştırıcının desteklenip desteklenmediği denetlenir ancak pencere veya grafik bağlamı oluşturulmaz. Bu yüzden başarılı bir sonuç sonraki bağlam oluşturma işleminin başarılı olacağını garanti etmez. Motor, başlatma sırasında başka bir arka uca geçişi ayrı olarak yönetir. Bağdaştırıcı değiştirmeden veya `dmGraphics::Finalize()` çağrısı yapmadan önce varsa mevcut grafik bağlamını silin. Etkin bağdaştırıcıyı yeniden kurma girişimi başarılı sonuç döndürür ve başlatma atlanır.

Bu değişiklikle sunulan API için [grafik SDK'sındaki bildirimlere](https://github.com/defold/defold/blob/62f039ae1fafc5a036563fd8f44edf269288254f/engine/graphics/src/dmsdk/graphics/graphics.h) bakın.
