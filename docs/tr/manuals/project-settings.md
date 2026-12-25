---
title: Defold proje ayarları
brief: Bu kılavuz, Defold'da projeye özgü ayarların nasıl çalıştığını açıklar.
---

# Proje ayarları {#project-settings}

*game.project* dosyası, proje genelindeki tüm ayarları içerir. Bu dosya projenin kök klasöründe kalmalı ve adı *game.project* olmalıdır. Motor, başlatılıp oyununuzu çalıştırırken ilk olarak bu dosyayı arar.

Dosyadaki her ayar bir kategoriye aittir. Dosyayı açtığınızda Defold, tüm ayarları kategorilere göre gruplandırarak gösterir.

![Proje ayarları](images/project-settings/settings.jpg)


## Dosya biçimi {#file-format}

*game.project* içindeki ayarlar genellikle Defold içinden değiştirilir; ancak dosya, herhangi bir standart metin düzenleyicisinde de düzenlenebilir. Dosya, INI dosya biçimi standardına uyar ve şu şekilde görünür:

```ini
[category1]
setting1 = value
setting2 = value
[category2]
...
```

Gerçek bir örnek:

```ini
[bootstrap]
main_collection = /main/main.collectionc
```

Bu, *main_collection* ayarının *bootstrap* kategorisine ait olduğu anlamına gelir. Yukarıdaki örnekte olduğu gibi bir dosya başvurusu kullanıldığında yolun sonuna 'c' karakteri eklenmelidir; bu, dosyanın derlenmiş sürümüne başvurduğunuz anlamına gelir. Ayrıca *game.project* dosyasını içeren klasörün proje kökü olacağını unutmayın; ayar yolunun başında '/' bulunmasının nedeni budur.


## Çalışma sırasında erişim {#runtime-access}

Çalışma sırasında *game.project* içindeki değerleri [`sys.get_config_string(key)`](/ref/sys/#sys.get_config_string), [`sys.get_config_number(key)`](/ref/sys/#sys.get_config_number), [`sys.get_config_int(key)`](/ref/sys/#sys.get_config_int) ve [`sys.get_config_boolean(key)`](/ref/sys/#sys.get_config_boolean) işlevleriyle okuyabilirsiniz. Örnekler:

```lua
local title = sys.get_config_string("project.title")
local gravity_y = sys.get_config_number("physics.gravity_y")
local fullscreen = sys.get_config_boolean("display.fullscreen", false)
```

::: sidenote
Anahtar, kategori adıyla ayar adının bir noktayla ayrılarak birleştirilmesinden oluşur; tüm harfler küçük yazılır ve boşluk karakterleri alt çizgilerle değiştirilir. Örnekler: "Project" kategorisindeki "Title" alanı `project.title`, "Physics" kategorisindeki "Gravity Y" alanı ise `physics.gravity_y` olur.
:::


## Bölümler ve ayarlar {#sections-and-settings}

Kullanılabilir tüm ayarlar aşağıda kategorilere göre sıralanmıştır.

### Project

#### Title
Uygulamanın başlığı.

#### Version
Uygulamanın sürümü.

#### Publisher
Yayımcının adı.

#### Developer
Geliştiricinin adı.

#### Write Log File
Motorun ne zaman günlük dosyası yazacağını belirler. Seçenekler:

- "Never": Günlük dosyası yazılmaz.
- "Debug": Yalnızca Debug derlemeleri için günlük dosyası yazılır.
- "Always": Hem Debug hem de Release derlemeleri için günlük dosyası yazılır.

Düzenleyiciden birden fazla örnek (instance) çalıştırılıyorsa dosyanın adı *instance_2_log.txt* olur; buradaki `2`, örnek indeksidir. Tek bir örnek çalıştırılıyorsa veya uygulama dağıtım paketinden (bundle) çalıştırılıyorsa dosyanın adı *log.txt* olur. Günlük dosyasının konumu aşağıdaki yollardan biri olacaktır (sırayla denenir):

1. *project.log_dir* içinde belirtilen yol (gizli ayar)
2. Sistem günlük yolu:
  * macOS/iOS: `NSDocumentDirectory`
  * Android: `Context.getExternalFilesDir()`
  * Diğerleri: Uygulama kökü
3. Uygulama destek yolu
  * macOS/iOS: `NSApplicationSupportDirectory`
  * Windows: `CSIDL_APPDATA` (ör. `C:\Users\<username>\AppData\Roaming`)
  * Android: `Context.getFilesDir()`
  * Linux: `HOME` ortam değişkeni

#### Minimum Log Level
Günlüğe kaydetme sistemi için en düşük günlük düzeyini belirtin. Yalnızca bu düzeydeki veya daha üst düzeylerdeki günlük kayıtları gösterilir.

#### Compress Archive
Eski iş akışında arşiv sıkıştırmasını etkinleştirir. [Arşiv bildirimi](/manuals/archive-manifest/) kullanan projelerde dosya sıkıştırması Base ve her adlandırılmış paket için ayrı ayarlanır.

#### Dependencies
Projenin *Library URL* adreslerinin listesi. Daha fazla bilgi için [Kütüphaneler kılavuzuna](/manuals/libraries/) bakın.

#### Dependencies Metadata
`project.dependencies_metadata`, kütüphane bağımlılıkları hakkındaki üst verileri çalışma zamanı dağıtım paketine ekler. Varsayılan olarak devre dışıdır. Üst veriler, çalışma sırasında `sys.load_resource("/.internal/dependencies.json")` kullanılarak okunabilir.

#### Custom Resources
`custom_resources`
:[Custom Resources](../shared/custom-resources.md)

Özel kaynakların (custom resource) yüklenmesi, [Dosya erişimi kılavuzunda](/manuals/file-access/#how-to-access-files-bundled-with-the-application) daha ayrıntılı açıklanır.

Eklentilerin `custom_resources.default` üzerinden `ext.properties` dosyasında sağladığı yollar, bu ayarla birleştirilir. Bir örnek için [eklentilerin özel kaynaklarına](/manuals/extensions/#custom-resources) bakın.

#### Bundle Resources
`bundle_resources`
:[Bundle Resources](../shared/bundle-resources.md)

Dağıtım paketine eklenen kaynakların yüklenmesi, [Dosya erişimi kılavuzunda](/manuals/file-access/#how-to-access-files-bundled-with-the-application) daha ayrıntılı açıklanır.

#### Bundle Exclude Resources
`bundle_exclude_resources`
Dağıtım paketine dahil edilmemesi gereken kaynakların virgülle ayrılmış listesi. Başka bir deyişle bu kaynaklar, `bundle_resources` adımında toplanan kaynaklardan çıkarılır.

---

### Bootstrap

#### Main Collection
Uygulamayı başlatmak için kullanılacak koleksiyonun (collection) dosya başvurusu; varsayılan olarak `/logic/main.collection`.

#### Render
Görüntü oluşturma hattını tanımlayan işleme (rendering) yapılandırma dosyası; varsayılan olarak `/builtins/render/default.render`.

---

### Archive

#### Manifest {#archive-manifest}
`archive.manifest`, paket kurallarını, sıkıştırma hazır ayarlarını ve harici paketlerin çıktı dizinini içeren bir `.archivemanifest` kaynağı seçer. Kurulum ve paketleme için [Arşiv bildirimleri kılavuzuna](/manuals/archive-manifest/) bakın. Bir bildirim atamadan önce açıkça seçilmiş bir `liveupdate.settings` dosyası varsa bu seçimi temizleyin.

---

### Library

#### Include Dirs
Projenizden kütüphane paylaşımı yoluyla paylaşılacak dizinlerin boşlukla ayrılmış listesi. Daha fazla bilgi için [Kütüphaneler kılavuzuna](/manuals/libraries/) bakın.

#### Defold Min Version
`library.defold_min_version`, bu projeyi kütüphane olarak kullanmak için gereken en düşük Defold/Bob sürümünü belirtir; örneğin `1.11.2`. En düşük sürüm belirtmemek için boş bırakın.

---

### Engine

#### Run While Iconified
Uygulama penceresi simge durumuna küçültüldüğünde motorun çalışmaya devam etmesine izin verir (yalnızca masaüstü platformları).

#### Fixed Update Frequency
`fixed_update(self, dt)` yaşam döngüsü işlevinin Hertz cinsinden güncelleme sıklığı.

#### Max Time Step
Tek bir kare sırasında zaman adımı çok büyürse bu en yüksek değerle sınırlandırılır. Saniye cinsindendir.

---

### Display


Masaüstü platformlarında, düzenleyiciden açılan motor pencereleri önceki bir çalıştırmada kaydedilen boyutu geri yükleyebilir. Kaydedilmiş pencere konumlarını korurken hatırlanan boyutları temizlemek ve yapılandırılmış boyuta dönmek için <kbd>Debug ▸ Reset Simulated Resolution</kbd> seçeneğini seçin. Ayrıntılar için [motor penceresinin yerleşimi ve sıfırlama](/manuals/editor/#engine-window-placement) bölümüne bakın.
#### Width
Uygulama penceresinin piksel cinsinden genişliği.

#### Height
Uygulama penceresinin piksel cinsinden yüksekliği.

#### High Dpi
Destekleyen ekranlarda yüksek DPI değerine sahip bir arka arabellek oluşturur. Oyun genellikle *Width* ve *Height* ayarlarında belirtilenin iki katı çözünürlükte işlenir; bu ayarlardaki değerler, betiklerde ve özelliklerde kullanılan mantıksal çözünürlük olarak kalır.

HTML5'te bu ayar etkin olduğunda işleme ölçeğini sınırlamak için [Min Pixel Ratio](#min-pixel-ratio) ve [Max Pixel Ratio](#max-pixel-ratio) ayarlarını kullanın.

#### Samples
Kenar yumuşatma için kullanılacak örnek sayısı. Varsayılan `0` değeri kenar yumuşatmayı kapatır.

Bu ayar pencereyi denetler. Ekran dışı [çok örneklemeli işleme hedeflerinin](/manuals/render/#multisampled-render-targets) kendi örnek sayıları vardır.

#### Fullscreen
Uygulamanın tam ekran başlaması için işaretleyin. İşaretli değilse uygulama pencerede çalışır.

#### Update Frequency
Hertz cinsinden istenen kare hızı. Değişken kare hızı için 0 olarak ayarlayın. 0'dan büyük bir değer, çalışma sırasında gerçek kare hızına göre sınırlanan sabit bir kare hızı sağlar (yani oyun döngüsünü bir motor karesinde iki kez güncelleyemezsiniz). Bu değeri çalışma sırasında değiştirmek için [`sys.set_update_frequency(hz)`](https://defold.com/ref/sys/?q=set_update_frequency#sys.set_update_frequency:frequency) işlevini kullanın. Bu ayar, grafik arayüzü olmadan çalışan derlemelerde de geçerlidir.

#### Swap interval
Bu tam sayı değeri, uygulamanın dikey eşitlemeyi (vsync) nasıl kullanacağını belirler. 0, dikey eşitlemeyi devre dışı bırakır; varsayılan değer 1'dir. OpenGL bağdaştırıcısı kullanılırken bu değer, pencerenin [arabellek takasları arasında güncelleneceği](https://www.khronos.org/opengl/wiki/Swap_Interval) kare sayısını belirler. Vulkan'da yerleşik bir takas aralığı kavramı olmadığından bu değer, dikey eşitlemenin etkinleştirilip etkinleştirilmeyeceğini belirler.

#### Vsync
Eski sürümlerle uyumluluk ayarı. Bu ayarın kullanımı artık önerilmez; yeni projelerde **Swap Interval** kullanın. Devre dışı bırakılırsa geçerli takas aralığını `0` yapar. Etkinleştirilirse geçerli değeri **Swap Interval** belirler.

#### Display Profiles
Kullanılacak ekran profilleri dosyasını belirtir; varsayılan olarak `/builtins/render/default.display_profilesc`. Daha fazla bilgi için [GUI yerleşimleri kılavuzuna](/manuals/gui-layouts/#creating-display-profiles) bakın.

#### Dynamic Orientation
Cihaz döndürüldüğünde uygulamanın dikey ve yatay yönelimler arasında dinamik olarak geçiş yapması için işaretleyin. Geliştirme uygulamasının şu anda bu ayarı dikkate almadığını unutmayın.

#### Display Device Info
Başlangıçta GPU bilgilerini konsola yazdırır.

---

### Render

#### Clear Color Red
İşleme betiğinde (render script) ve pencere oluşturulurken kullanılan temizleme renginin kırmızı kanalı.

#### Clear Color Green
İşleme betiğinde ve pencere oluşturulurken kullanılan temizleme renginin yeşil kanalı.

#### Clear Color Blue
İşleme betiğinde ve pencere oluşturulurken kullanılan temizleme renginin mavi kanalı.

#### Clear Color Alpha
İşleme betiğinde ve pencere oluşturulurken kullanılan temizleme renginin alfa kanalı.

#### GPU-Driven Instancing {#gpu-driven-instancing}
Defold, desteklenen cihazlarda [uygun model örnekleri](/manuals/material/#instancing) için varsayılan olarak GPU'da eleme ve dolaylı çizim çağrıları kullanır. Bu özellik desteklenmiyorsa veya `render.gpu_driven_instancing` değerini `0` olarak ayarlarsanız eleme CPU'da yapılır ve doğrudan çizim çağrıları kullanılır.

#### Vector Font Bands {#vector-font-bands}
`render.vector_font_bands`, [vektör yazı tiplerinde](/manuals/font/#vector-fonts) her eksendeki eğri bandı sayısını belirler. Bant sayısını artırmak fragment shader'ın iş yükünü azaltabilir ancak glif önbelleğinde daha fazla yer kaplar. Değer `1`–`32` aralığının dışındaysa Defold çalışma zamanında bir uyarı verir ve varsayılan `8` değerini kullanır.

---

### Physics

#### Max Collision Object Count
En fazla çarpışma nesnesi (collision object) sayısı.

#### Type
Kullanılacak fizik türü: `2D` veya `3D`.

#### Gravity X
Dünyanın x eksenindeki yer çekimi. Saniyede metre cinsindendir.

#### Gravity Y
Dünyanın y eksenindeki yer çekimi. Saniyede metre cinsindendir.

#### Gravity Z
Dünyanın z eksenindeki yer çekimi. Saniyede metre cinsindendir.

#### Debug
Fiziğin hata ayıklama amacıyla görselleştirilmesi için işaretleyin.

#### Debug Alpha
Görselleştirilen fiziğin alfa bileşeni değeri, `0`--`1`.

#### World Count
Aynı anda var olabilecek en fazla fizik dünyası sayısı; varsayılan olarak `4`. Koleksiyon vekilleri (collection proxy) aracılığıyla aynı anda 4'ten fazla dünya yüklüyorsanız bu değeri artırmanız gerekir. Her fizik dünyasının kayda değer miktarda bellek ayırdığını unutmayın.

#### Scale
Fizik motoruna, sayısal hassasiyet için fizik dünyalarını oyun dünyasına göre nasıl ölçekleyeceğini bildirir; `0.01`--`1.0`. Değer `0.02` olarak ayarlanırsa fizik motoru 50 birimi 1 metre olarak kabul eder ($1 / 0.02$).

#### Allow Dynamic Transforms
Fizik motorunun bir oyun nesnesinin (game object) dönüşümünü, nesneye bağlı tüm çarpışma nesnesi bileşenlerine (component) uygulaması için işaretleyin. Bu, dinamik olanlar dahil çarpışma şekillerini taşımak, ölçeklemek ve döndürmek için kullanılabilir.

#### Use Fixed Timestep
Fizik motorunun sabit ve kare hızından bağımsız güncellemeler kullanması için işaretleyin. Fizik motoruyla düzenli aralıklarla etkileşime girmek için bu ayarı, `fixed_update(self, dt)` yaşam döngüsü işlevi ve `engine.fixed_update_frequency` proje ayarıyla birlikte kullanın. Yeni projeler için önerilen ayar `true` değeridir.

#### Debug Scale
Fizikte eksen üçlüleri ve normaller gibi birim nesnelerin ne büyüklükte çizileceği.

#### Max Collisions
Betiklere bildirilecek çarpışma sayısı.

#### Max Contacts
Betiklere bildirilecek temas noktası sayısı.

#### Contact Impulse Limit
Değeri bu ayardan küçük olan temas itmelerini yok sayar.

#### Ray Cast Limit 2d
Kare başına en fazla 2B ışın sorgusu isteği sayısı.

#### Ray Cast Limit 3d
Kare başına en fazla 3B ışın sorgusu isteği sayısı.

#### Trigger Overlap Capacity
Üst üste gelen en fazla fizik tetikleyicisi sayısı.

#### Velocity Threshold
Esnek çarpışmayla sonuçlanacak en düşük hız.

#### Max Fixed Timesteps
Bullet 3D simülasyonunun her güncellemede yapabileceği en fazla alt adım sayısı. Yavaş işlenen bir karenin ardından simülasyonun arayı kapatmak için yapacağı işlemleri sınırlar. **Use Fixed Timestep** devre dışıyken de Bullet'ı etkiler. Box3D'nin çözücü ayarları için [Box3D](/manuals/project-settings/#box3d) bölümüne bakın.

---

### Graphics

#### Default Texture Min Filter
Küçültme filtrelemesinde kullanılacak filtreleme türünü belirtir.

#### Default Texture Mag Filter
Büyütme filtrelemesinde kullanılacak filtreleme türünü belirtir.

#### Max Draw Calls
En fazla işleme çağrısı sayısı.

#### Max Render Commands {#max-render-commands}
Bir işleme betiğinin tek bir karede kaydedebileceği en fazla komut sayısıdır (varsayılan `1024`, en az `1`). İşleme betiğinin kare için kaydedilen her çağrısı bir komut sayılır. Çizim, arabellek temizleme, durum değişiklikleri, görüntü alanı (viewport) ve işleme hedefi (render target) değişiklikleri, materyal ve doku değişiklikleri gibi işlemler de sayılır. Sınır aşılırsa Lua "Command buffer is full" hatasını verir ve sınıra ulaşılmadan önce kaydedilen komutlar da dahil olmak üzere karenin tamamı atlanır. Yayıma yönelik derlemelerde hata iletisi yazdırılmaz. Küp haritasının birden fazla yüzünü işlemek veya birden çok gölge geçişi yapmak gibi, tek bir karede çok sayıda geçiş gerçekleştiren işleme betikleri için bu değeri artırın. Değer yükseldikçe önceden ayrılan bellek miktarı artar.

#### Max Characters:
Metin işleme arabelleğinde önceden yer ayrılan karakter sayısı; başka bir deyişle her karede görüntülenebilecek karakter sayısı.

#### Max Font Batches
Her karede görüntülenebilecek en fazla metin çizim grubu sayısı.

#### Max Debug Vertices
En fazla hata ayıklama köşesi sayısı. Diğer kullanımların yanı sıra fizik şekillerinin işlenmesinde kullanılır.

#### Texture Profiles
Bu proje için kullanılacak doku profilleri dosyası; varsayılan olarak `/builtins/graphics/default.texture_profiles`.

#### Enable Depth and Stencil Buffers {#depth-stencil-enable}
Ana kare arabelleği varsayılan olarak derinlik ve stencil arabelleklerini içerir. `graphics.depth_stencil_enable` değerini yalnızca ekrana çizim sırasında derinlik testi veya stencil ile kırpma gerekmiyorsa `0` olarak ayarlayın. Arabellekler kapalıyken bu işlemler istenirse Defold her grafik bağlamı için bir kez uyarı verir ve renkleri çizmeye devam eder. Ekran dışı çizim hedefleri kendi arabelleklerini kullanır.

#### Verify Graphics Calls
Her grafik çağrısından sonra dönüş değerini doğrular ve hataları günlüğe kaydeder.

#### WebGL Version Hint
`graphics.webgl_version_hint`, HTML5 için istenecek WebGL bağlamı sürümünü seçer. Geçerli değerler `1` (WebGL 1) ve `2` (WebGL 2, varsayılan) değerleridir. WebGL 2'yi destekleyen bir tarayıcıda bile WebGL 1'i hedeflemek veya test etmek için `1` olarak ayarlayın. Gerekli gölgelendiricilerin dahil edilmesi için WebGL 1'i hedeflerken [Exclude GLES 2.0](#exclude-gles-20) ayarını devre dışı bırakın.

#### OpenGL Version Hint
OpenGL bağlamı sürüm ipucu. Belirli bir sürüm seçilirse gereken en düşük sürüm olarak kullanılır (OpenGL ES için geçerli değildir).

#### OpenGL Core Profile Hint
Bağlam oluşturulurken 'core' OpenGL profil ipucunu ayarlar. Çekirdek profil, anında modda işleme gibi kullanımı artık önerilmeyen tüm özellikleri OpenGL'den kaldırır. OpenGL ES için geçerli değildir.

#### Vulkan Version Major
`graphics.vulkan_version_major`, Vulkan bağlamının/API'sinin ana sürüm ipucudur. Yalnızca Vulkan grafik arka ucu seçildiğinde geçerlidir. Varsayılan değer `1`'dir.

#### Vulkan Version Minor
`graphics.vulkan_version_minor`, Vulkan bağlamının/API'sinin alt sürüm ipucudur. Yalnızca Vulkan grafik arka ucu seçildiğinde geçerlidir. Varsayılan değer `0`'dır.

---

### Shader

#### Exclude GLES 2.0
`shader.exclude_gles_sm100`, OpenGLES 2.0 ve WebGL 1.0 gölgelendiricilerini dışarıda bırakır. Varsayılan olarak etkindir (`1`).

Bu grafik API'lerini hedeflemek veya bunlara geri dönüşe izin vermek için *game.project* dosyasında **Shader ▸ Exclude GLES 2.0** seçeneğinin işaretini kaldırın veya şunu ayarlayın:

```ini
[shader]
exclude_gles_sm100 = 0
```

Bu seçeneği açıkça ayarlamayan projeler varsayılanı kullanır. Proje OpenGLES 2.0 veya WebGL 1.0 desteğine ihtiyaç duyuyorsa açıkça `0` olarak ayarlayın.

#### GLSL ES Default Precision Float
`shader.glsl_es_default_precision_float`, çapraz derlenen GLSL ES gölgelendiricilerinde kayan noktalı değerler için varsayılan genel hassasiyet niteleyicisini ayarlar. Geçerli değerler `mediump` ve `highp`; varsayılan değer `mediump`.

#### GLSL ES Default Precision Int
`shader.glsl_es_default_precision_int`, çapraz derlenen GLSL ES gölgelendiricilerinde tam sayı değerleri için varsayılan genel hassasiyet niteleyicisini ayarlar. Geçerli değerler `mediump` ve `highp`; varsayılan değer `highp`.

---

### Input

#### Repeat Delay
Basılı tutulan bir girdinin yinelenmeye başlaması için beklenecek saniye sayısı.

#### Repeat Interval
Basılı tutulan bir girdinin her yinelenmesi arasında beklenecek saniye sayısı.

#### Gamepads
Oyun kumandası sinyallerini işletim sistemiyle eşleyen oyun kumandaları yapılandırma dosyasının başvurusu; varsayılan olarak `/builtins/input/default.gamepads`.

#### Gamepad Database
`input.gamepad_database`, SDL biçiminde bir oyun kumandası eşleme veritabanı (`.txt`) seçer. Varsayılan değer `/builtins/input/gamecontrollerdb.txt`'dir. İçindeki eşlemeler, proje derlenirken *Gamepads* dosyasıyla birleştirilir.

#### Gamepad Deadzone
`input.gamepad_deadzone`, SDL oyun kumandası veritabanından gelen eşlemelere çalışma sırasında uygulanacak ölü bölgeyi ayarlar. Varsayılan değer `0.2`'dir.

#### Game Binding
Donanım girdilerini eylemlere eşleyen girdi yapılandırma dosyasının başvurusu; varsayılan olarak `/input/game.input_binding`.

#### Use Accelerometer
Motorun her karede ivmeölçer girdi olaylarını alması için işaretleyin. İvmeölçer girdisini devre dışı bırakmak bir miktar performans artışı sağlayabilir.

---

### Resource

#### Http Cache
İşaretlenirse kaynakların ağ üzerinden cihazda çalışan motora daha hızlı yüklenmesi için bir HTTP önbelleği etkinleştirilir.

#### Uri
Projenin derleme verilerinin nerede bulunacağı; URI biçimindedir.

#### Max Resources
Aynı anda yüklenebilecek en fazla kaynak sayısı.

#### Profile
`resource.profile`, kaynak yükleme sürelerini ve tamamlanan ya da başarısız olan her yükleme için INFO düzeyindeki günlükleri etkinleştirir. Varsayılan olarak devre dışıdır (`0`). Başlangıç yüklemelerini ölçmek için oyunu başlatmadan önce etkinleştirin (`1`). Kaynak profil çıkarıcısı, o anda yüklü kaynakların saklanmış ilk yükleme ölçümlerini gösterir; bunları incelemek için önce **Capture**, ardından **Show load times** düğmesine tıklayın. Süre sütunları ve nasıl yorumlanacakları için [Kaynak yükleme süreleri](/manuals/profiling/#resource-loading-times) bölümüne bakın.

---

### Network

#### Http Timeout
Saniye cinsinden HTTP zaman aşımı. Zaman aşımını devre dışı bırakmak için `0` olarak ayarlayın.

#### Http Thread Count
HTTP hizmeti için çalışan iş parçacığı sayısı.

#### Http Cache Enabled
Ağ istekleri (`http.request()` kullanılarak yapılan) için HTTP önbelleğini etkinleştirmek üzere işaretleyin. HTTP önbelleği, bir istekle ilişkili yanıtı saklar ve saklanan yanıtı sonraki isteklerde yeniden kullanır. HTTP önbelleği, `ETag` ve `Cache-Control: max-age` HTTP yanıt üstbilgilerini destekler.

#### SSL Certificates
SSL el sıkışmaları sırasında sertifika zincirini doğrulamak için kullanılacak SSL kök sertifikalarını içeren dosya.

---

### Collection

#### Max Instances
Bir koleksiyondaki en fazla oyun nesnesi örneği sayısı; varsayılan olarak `1024`. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Max Input Stack Entries
Girdi yığınındaki en fazla oyun nesnesi sayısı.

---

### Sound

#### Gain
Genel kazanç (ses düzeyi), `0`--`1`.

#### Use Linear Gain
Etkinleştirilirse kazanç doğrusaldır. Devre dışı bırakılırsa üstel bir eğri kullanılır.

#### Max Sound Data
En fazla ses kaynağı sayısı; başka bir deyişle çalışma sırasındaki benzersiz ses dosyalarının sayısı.

#### Max Sound Buffers
(Şu anda kullanılmıyor) Aynı anda var olabilecek en fazla ses arabelleği sayısı.

#### Max Sound Sources
(Şu anda kullanılmıyor) Aynı anda çalınabilecek en fazla ses sayısı.

#### Max Sound Instances
Aynı anda var olabilecek en fazla ses örneği sayısı; başka bir deyişle aynı anda gerçekten çalınan sesler.

#### Max Component Count
Koleksiyon başına en fazla ses bileşeni sayısı.

#### Sample Frame Count
Her ses güncellemesinde kullanılan örnek sayısı. 0, otomatik anlamına gelir (48 kHz için 1024, 44,1 kHz için 768).

#### Use Thread
İşaretlenirse ses sistemi, ana iş parçacığı yoğun yük altındayken takılma riskini azaltmak için ses oynatmada iş parçacıkları kullanır.

#### Stream Enabled
Ses verilerini kaynak arşivinden parçalar hâlinde yüklemek için [ses akışını](/manuals/sound-streaming/) etkinleştirin.

#### Stream Cache Size
Paylaşılan ses önbelleğinin varsayılan kapasitesi `2097152` bayttır. Akış yoluyla oynatılan her sesin ilk parçası önbellekte kalır. Çalma sırasında gereken parçalar için ek yer ayırın.

#### Stream Chunk Size
İlk ön yüklemeden sonra her parçada okunacak bayt sayısı.

#### Stream Preload Size
Arşivdeki her ses için önceden yüklenecek bayt sayısı. İlk parçaya sığan seslerin tamamı yüklenir.

---

### Sprite

#### Max Count
Koleksiyon başına en fazla sprite bileşeni sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Subpixels
Sprite bileşenlerinin piksellere hizalanmadan görüntülenmesine izin vermek için işaretleyin.

---

### Tilemap

#### Max Count
Koleksiyon başına en fazla karo haritası (tile map) sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Max Tile Count
Koleksiyon başına aynı anda görünür olabilecek en fazla karo sayısı.

---

### Spine

#### Max Count
En fazla Spine model bileşeni sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### Mesh

#### Max Count
Koleksiyon başına en fazla örgü (mesh) bileşeni sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### Model

#### Max Count
Koleksiyon başına en fazla model bileşeni sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Split Meshes
65536'dan fazla köşesi olan örgüleri yeni örgülere böler.

#### Max Bone Matrix Texture Width
Kemik matrisi dokusunun en büyük genişliği. Yalnızca animasyonlar için gereken boyut kullanılır ve yukarı doğru ikinin en yakın kuvvetine yuvarlanır.

#### Max Bone Matrix Texture Height
Kemik matrisi dokusunun en büyük yüksekliği. Yalnızca animasyonlar için gereken boyut kullanılır ve yukarı doğru ikinin en yakın kuvvetine yuvarlanır.

#### Max Morph Target Texture Width
`model.max_morph_target_texture_width`, biçim hedeflerinin (morph target) konum, normal ve teğet farkları için örgü başına oluşturulan dokunun piksel cinsinden en büyük genişliğini ayarlar. Varsayılan değer `1024`'tür.

#### Max Morph Target Texture Height
`model.max_morph_target_texture_height`, biçim hedeflerinin konum, normal ve teğet farkları için örgü başına oluşturulan dokunun piksel cinsinden en büyük yüksekliğini ayarlar. Varsayılan değer `1024`'tür.

---

### Light

#### Max Count {#light-max-count}
`light.max_count`, en fazla ışık bileşeni sayısını ayarlar; varsayılan değer `64`'tür. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### GUI

#### Max Count
En fazla GUI bileşeni sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Max Particle Count
GUI'de aynı anda var olabilecek en fazla parçacık sayısı.

#### Max Particlefx Count
`gui.max_particlefx_count`, koleksiyon başına en fazla parçacık efekti düğümü sayısını ayarlar. Varsayılan değer `64`'tür.

#### Max Animation Count
GUI'deki en fazla etkin animasyon sayısı.

#### Safe Area Mode
`gui.safe_area_mode`, hangi güvenli alan kenar paylarının GUI uyarlamasını etkileyeceğini seçer:

- `none` (varsayılan): Kenar paylarını yok sayar.
- `long`: Yatay modda sol/sağ, dikey modda üst/alt kenar paylarını uygular.
- `short`: Yatay modda üst/alt, dikey modda sol/sağ kenar paylarını uygular.
- `both`: Dört kenar payının tümünü uygular.

Bir GUI betiği, [`gui.set_safe_area_mode()`](/ref/gui/#gui.set_safe_area_mode) ile kendi sahnesi için modu geçersiz kılabilir. Platform desteği ve özel yerleşimler için [güvenli alan yönergelerine](/manuals/porting-guidelines/#mobile-phones-and-notch-and-hole-punch-cameras) bakın.

---

### Label

#### Max Count
En fazla etiket (label) sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Subpixels
Etiketlerin piksellere hizalanmadan görüntülenmesine izin vermek için işaretleyin.

---

### Particle FX

#### Max Count
`particle_fx.max_count`, en fazla parçacık efekti bileşeni sayısını ayarlar; varsayılan değer `64`'tür. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

#### Max Emitter Count
`particle_fx.max_emitter_count`, aynı anda var olabilecek en fazla parçacık efekti yayıcısı (emitter) sayısını ayarlar. Varsayılan değer `64`'tür.

#### Max Particle Count
Aynı anda var olabilecek en fazla parçacık sayısı. GPU köşe arabelleğinin boyutunu sınırlar; varsayılan olarak `1024` parçacık.

#### Max Particle Buffer Count
`particle_fx.max_particle_buffer_count`, GPU'ya tek bir aktarımda gönderilebilecek en fazla parçacık sayısını ayarlar. Parçacık köşelerini oluşturmak için kullanılan CPU arabelleğini sınırlar. Varsayılan değer `1024`'tür.

---

### Box2D

#### Velocity Iterations
Box2D 2.2 fizik çözücüsü için hız yinelemesi sayısı.

#### Position Iterations
Box2D 2.2 fizik çözücüsü için konum yinelemesi sayısı.

#### Sub Step Count
Box2D 3.x fizik çözücüsü için alt adım sayısı.

#### Worker Count
`box2d.worker_count`, Box2D 3.x'te Defold'un her fizik dünyası için arka planda kaç yardımcı iş parçacığı başlatacağını belirler.
Varsayılan değerle (`0`) Defold, fizik hesaplamalarını çağrıyı yapan iş parçacığında yürütür. `1` ile `31` arasında bir değer girerseniz Defold, yükü ana iş parçacığıyla paylaşmak üzere bu sayıda yardımcı iş parçacığı oluşturur. Oyun mantığını yürütmeye devam etmeden önce her fizik adımını tamamlar. Defold bu ayarı yalnızca başlangıçta okuduğu için ayarı çalışma sırasında değiştiremezsiniz. Birden çok iş parçacığını desteklemeyen platformlarda Defold, hesaplamaları çağrıyı yapan iş parçacığında yürütür.

Platform desteği ve performans önerileri için [Box2D'de yardımcı iş parçacıkları bölümüne](/manuals/physics/#box2d-worker-threads) bakın.

---

### Box3D

#### Sub Step Count {#box3d-sub-step-count}

`box3d.sub_step_count`, Box3D'nin her fizik güncellemesinde çözücünün kaç alt adım çalıştıracağını belirler. Varsayılan değer `2`, en düşük değer `1`'dir. Bu değeri artırmak temas kararlılığını iyileştirebilir ve daha fazla CPU süresi gerektirir. [Use Fixed Timestep](#use-fixed-timestep) ve [Fixed Update Frequency](#fixed-update-frequency), fizik güncellemelerinin zamanlamasını belirler.

#### Worker Count {#box3d-worker-count}

`box3d.worker_count`, çağrıyı yapan iş parçacığına ek olarak her Box3D dünyası için arka planda çalışacak yardımcı iş parçacığı sayısını belirler. Varsayılan değer `0`'dır, değer aralığı `0`–`31`'dir. Yardımcı iş parçacıklarını desteklemeyen hedeflerde çözücü, çağrıyı yapan iş parçacığında çalışır.

HTML5 için [iş parçacıklı WebAssembly hedefini](/manuals/html5/#creating-html5-bundle) (`wasm_pthread-web`) kullanın ve aynı anda etkin olabilecek fizik dünyaları için önceden yeterli sayıda yardımcı iş parçacığı ayırın.

---

### Collection proxy

#### Max Count
En fazla koleksiyon vekili sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### Collection factory

#### Max Count
En fazla koleksiyon fabrikası (collection factory) sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### Factory

#### Max Count
En fazla oyun nesnesi fabrikası (factory) sayısı. [(Bileşen sayısı üst sınırı optimizasyonlarıyla ilgili bilgilere bakın)](#component-max-count-optimizations).

---

### iOS

#### Use High Refresh Rate
`ios.use_high_refresh_rate`, desteklenen ekranlarda oyunun 60 Hz'in üzerinde yenileme hızı istemesini sağlar. Varsayılan olarak kapalıdır. Motor [Display → Update Frequency](#update-frequency) ayarındaki hızı, değer `0` olduğunda ise ekranın desteklediği en yüksek hızı ister. [iOS'ta yüksek yenileme hızları](/manuals/ios/#high-refresh-rates) bölümüne bakın.

#### Home Indicator Mode
`ios.home_indicator_mode`, ekran kenarlarındaki sistem hareketlerini ve oyunun ana ekran göstergesinin otomatik gizlenmesini isteyip istemediğini kontrol eder.

| Değer | Sistem hareketleri | Otomatik gizleme isteği |
|-------|-----------------|--------------------------|
| `deferred` (varsayılan) | Sistem hareketlerini erteleyerek tüm ekran kenarlarını korur. Ana ekrana dönmek için iki kaydırma gerekir. | Hayır |
| `system` | Normal sistem hareketlerini kullanır; ana ekrana tek kaydırmayla dönülebilir. | Hayır |
| `auto_hide` | Normal sistem hareketlerini kullanır; ana ekrana tek kaydırmayla dönülebilir. | Evet |

iOS, göstergenin gerçek görünürlüğünü kontrol eder. Otomatik gizleme bir istektir; iOS 26 ve sonraki sürümlerde sistem, hem `system` hem de `auto_hide` modunda göstergeyi gizleyebilir. Yapılandırma örneği için [Ana ekran göstergesinin davranışı](/manuals/ios/#home-indicator-behavior) bölümüne bakın.

#### App Icon 57x57--180x180
Belirtilen `W` &times; `H` genişlik ve yükseklik boyutlarında uygulama simgesi olarak kullanılacak görüntü dosyası (.png).

#### Launch Screen
Storyboard dosyası (.storyboard). Böyle bir dosyanın nasıl oluşturulacağını [iOS kılavuzundan](/manuals/ios/#creating-a-storyboard) öğrenebilirsiniz.

#### Icons Asset
Uygulama simgelerini içeren simge varlığı dosyası (.car).

#### Prerendered Icons
(iOS 6 ve öncesi) Simgeleriniz önceden işlenmişse işaretleyin. İşaretli değilse simgelere otomatik olarak parlak bir vurgu eklenir.

#### Bundle Identifier
Paket tanımlayıcısı, iOS'un uygulamanızın güncellemelerini tanımasını sağlar. Paket kimliğiniz Apple'a kaydedilmeli ve uygulamanıza özgü olmalıdır. iOS ve macOS uygulamaları için aynı tanımlayıcıyı kullanamazsınız. Noktayla ayrılmış iki veya daha fazla bölümden oluşmalıdır. Her bölüm bir harfle başlamalıdır. Her bölüm yalnızca harflerden, rakamlardan, alt çizgi veya kısa çizgi (-) karakterinden oluşmalıdır (bkz. [`CFBundleIdentifier`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Bundle Name
Paketin kısa adı (15 karakter) (bkz. [`CFBundleName`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)).

#### Bundle Version
Paketin sürümü; bir sayı veya x.y.z biçiminde (bkz. [`CFBundleVersion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430))

#### Info.plist
Uygulamayı paketlerken [özel `Info.plist` dosyası](/manuals/ios/#custom-infoplist-and-local-target-discovery), `/builtins/manifests/ios/Info.plist` dosyasının yerini alır. Özel dosyaları elle güncelleyin. XML yorumlarını kaldırın veya Mustache yorumlarına dönüştürün.

#### Privacy Manifest
Uygulamanın Apple Privacy Manifest dosyası. Alanın varsayılan değeri `/builtins/manifests/ios/PrivacyInfo.xcprivacy` olacaktır.

#### Custom Entitlements
Belirtilirse sağlanan sağlama profilindeki (provisioning profile; `.entitlements`, `.xcent`, `.plist`) yetkiler, uygulama paketlenirken sağlanan sağlama profilindeki yetkilerle birleştirilir.

#### Default Language
Uygulamanın `Localizations` listesinde kullanıcının tercih ettiği dil bulunmuyorsa kullanılacak dil (bkz. [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Tercih edilen dil iki harfli ISO 639-1 standardında bulunuyorsa bu standardı, bulunmuyorsa üç harfli ISO 639-2 standardını kullanın.

#### Localizations
Bu alan, desteklenen yerelleştirmelerin dil adını veya ISO dil kodunu belirten, virgülle ayrılmış dizeleri içerir (bkz. [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Android

#### App Icon 36x36--192x192
Belirtilen `W` &times; `H` genişlik ve yükseklik boyutlarında uygulama simgesi olarak kullanılacak görüntü dosyası (.png).

#### Push Icon Small--LargeXxxhdpi
Android'de özel anlık bildirim simgesi olarak kullanılacak görüntü dosyaları (.png). Simgeler hem yerel hem de uzak anlık bildirimlerde otomatik olarak kullanılır. Ayarlanmazsa varsayılan olarak uygulama simgesi kullanılır.

#### Push Field Title
Bildirim başlığı olarak JSON yükündeki hangi alanın kullanılacağını belirtir. Bu ayar boş bırakılırsa anlık bildirimlerin başlığı varsayılan olarak uygulama adı olur.

#### Push Field Text
Bildirim metni olarak JSON yükündeki hangi alanın kullanılacağını belirtir. Boş bırakılırsa iOS'ta olduğu gibi `alert` alanındaki metin kullanılır.

#### Version Code
Uygulamanın sürümünü belirten bir tam sayı değeri. Sonraki her güncellemede bu değeri artırın.

#### Minimum SDK Version
Uygulamanın çalışması için gereken en düşük API düzeyi (`android:minSdkVersion`).

#### Target SDK Version
Uygulamanın hedeflediği API düzeyi (`android:targetSdkVersion`).

#### Package
Paket tanımlayıcısı. Noktayla ayrılmış iki veya daha fazla bölümden oluşmalıdır. Her bölüm bir harfle başlamalıdır. Her bölüm yalnızca harflerden, rakamlardan veya alt çizgi karakterinden oluşmalıdır.

#### GCM Sender Id
Google Cloud Messaging gönderen tanımlayıcısı. Anlık bildirimleri etkinleştirmek için bunu Google'ın atadığı dizeye ayarlayın.

#### FCM Application Id
Firebase Cloud Messaging uygulama tanımlayıcısı.

#### Manifest
Ayarlanırsa paketleme sırasında belirtilen Android bildirim XML dosyası kullanılır. Özel bir bildirim, Defold'un yerleşik temel bildiriminin yerini alır. Yerel kod eklentilerinin (native extension) bildirim parçaları yine bu dosyayla birleştirilir; ancak yerleşik temel bildirimde daha sonra yapılan değişiklikler otomatik olarak aktarılmaz. Bu nedenle sürüm yükseltirken özel bildirimleri geçerli yerleşik bildirimle karşılaştırın. Oyunlar için `android:appCategory="game"` ayarını `<application>` öğesinde yapın. Oyun olmayan uygulamalarda `android:appCategory` ayarını yalnızca Android'in tanımlı [uygulama kategorilerinden](https://developer.android.com/guide/topics/manifest/application-element#appCategory) biri uygulamayı doğru şekilde tanımlıyorsa yapın.

#### Iap Provider
Kullanılacak mağazayı belirtir. `Amazon` ve `GooglePlay` seçenekleri geçerlidir. Daha fazla bilgi için [extension-iap](/extension-iap/) sayfasına bakın.

#### Input Method
Android cihazlarda klavye girdisi almak için kullanılacak yöntemi belirtir. Geçerli seçenekler `KeyEvent` (eski yöntem) ve `HiddenInputField` (yeni).

#### Immersive Mode
Ayarlanırsa gezinme ve durum çubuklarını gizler ve uygulamanızın ekrandaki tüm dokunma olaylarını yakalamasını sağlar.

#### Display Cutout
Ekran çentiğine kadar genişletir.

#### Debuggable
[GAPID](https://github.com/google/gapid) veya [Android Studio](https://developer.android.com/studio/profile/android-profiler) gibi araçlarla uygulamada hata ayıklanıp ayıklanamayacağını belirler. Android bildirimindeki `android:debuggable` bayrağını ayarlar ([resmî belgeler](https://developer.android.com/guide/topics/manifest/application-element#debug)).

#### R8 Keep Rules
`android.r8_keep_rules`, Android derlemelerinde Java kodunun R8 ile küçültülmesini, optimize edilmesini ve karartılmasını etkinleştirmek için bir `.keep` dosyası seçer. D8'i küçültme yapmadan kullanmak için ayarı boş bırakın.

Uyumlu bir Extender derleme sunucusuyla kullanıldığında bu işlem kullanılmayan Android kaynaklarını da kaldırır. Dinamik olarak yüklenen kaynaklar için ayrı [XML koruma kuralları](/manuals/android/#keeping-android-resources) gerekebilir.

Defold'un varsayılan kurallarını doğrudan kullanmak için `/builtins/manifests/android/dmengine.keep` dosyasını seçin. Eklentiler kendi [koruma kurallarını](/manuals/extensions/#r8-keep-rules-for-android) sağlar; bu kurallar bu dosyayla birleştirilir.

Yerleşik dosyayı yalnızca projeye özgü kurallar eklemeniz gerekiyorsa projenize kopyalayın. Kopyadaki yerleşik kuralları koruyun: özel bir dosya seçmek, projenin tüm kural kümesini değiştirir.

R8'i etkinleştirmek ve karartma eşlemesini yayıma yönelik bir dağıtım paketiyle birlikte saklamak için [Android kılavuzuna](/manuals/android/#shrinking-java-code-with-r8) bakın.

#### Extract Native Libraries
Paket yükleyicisinin yerel kod kütüphanelerini APK dosyasından dosya sistemine çıkarıp çıkarmayacağını belirtir. `false` olarak ayarlanırsa yerel kod kütüphaneleriniz APK içinde sıkıştırılmadan saklanır. APK dosyanız daha büyük olsa da kütüphaneler çalışma sırasında doğrudan APK dosyasından yüklendiği için uygulamanız daha hızlı yüklenir. Android bildirimindeki `android:extractNativeLibs` bayrağını ayarlar ([resmî belgeler](https://developer.android.com/guide/topics/manifest/application-element#extractNativeLibs)).

---

### macOS

#### App Icon
macOS'ta uygulama simgesi olarak kullanılacak paket simgesi dosyası (.icns).

#### Info.plist
Ayarlanırsa paketleme sırasında belirtilen info.plist dosyası kullanılır.

#### Privacy Manifest
Uygulamanın Apple Privacy Manifest dosyası. Alanın varsayılan değeri `/builtins/manifests/osx/PrivacyInfo.xcprivacy` olacaktır.

#### Custom entitlements {#osx-entitlements}
Seçili derleme çeşidi için imzalama yetkilerini eklemek veya geçersiz kılmak üzere `osx.entitlements` alanında bir XML özellik listesi (`.entitlements`, `.xcent` veya `.plist`) seçin. Varsayılanları korumak için alanı boş bırakın.

#### Bundle Identifier
Paket tanımlayıcısı, macOS'un uygulamanızın güncellemelerini tanımasını sağlar. Paket kimliğiniz Apple'a kaydedilmeli ve uygulamanıza özgü olmalıdır. iOS ve macOS uygulamaları için aynı tanımlayıcıyı kullanamazsınız. Noktayla ayrılmış iki veya daha fazla bölümden oluşmalıdır. Her bölüm bir harfle başlamalıdır. Her bölüm yalnızca harflerden, rakamlardan, alt çizgi veya kısa çizgi (-) karakterinden oluşmalıdır.

#### Bundle Name {#osx-bundle-name}
`osx.bundle_name`, en fazla 15 karakterden oluşan kısa paket adını (`CFBundleName`) belirtir.

#### Bundle Version {#osx-bundle-version}
`osx.bundle_version`, bir sayı veya `x.y.z` biçimindeki derleme numarasını (`CFBundleVersion`) belirtir. Varsayılan değer `1`'dir.

#### Default Language
Uygulamanın `Localizations` listesinde kullanıcının tercih ettiği dil bulunmuyorsa kullanılacak dil (bkz. [`CFBundleDevelopmentRegion`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-130430)). Tercih edilen dil iki harfli ISO 639-1 standardında bulunuyorsa bu standardı, bulunmuyorsa üç harfli ISO 639-2 standardını kullanın.

#### Localizations
Bu alan, desteklenen yerelleştirmelerin dil adını veya ISO dil kodunu belirten, virgülle ayrılmış dizeleri içerir (bkz. [`CFBundleLocalizations`](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-109552)).

---

### Windows

#### App Icon
Windows'ta uygulama simgesi olarak kullanılacak görüntü dosyası (.ico). .ico dosyası oluşturma hakkında daha fazla bilgi için [Windows kılavuzuna](/manuals/windows) bakın.

---

### HTML5

Bu seçeneklerin çoğu hakkında daha fazla bilgi için [HTML5 platformu kılavuzuna](/manuals/html5/) bakın.

#### Heap Size
Emscripten'in kullanacağı öbeğin megabayt cinsinden boyutu.

#### .html Shell
Paketleme sırasında belirtilen HTML şablon dosyasını kullanır. Varsayılan olarak `/builtins/manifests/web/engine_template.html`.

#### Custom .css
Paketleme sırasında belirtilen CSS tema dosyasını kullanır. Varsayılan olarak `/builtins/manifests/web/light_theme.css`.

#### Splash Image
Ayarlanırsa oluşturulan dağıtım paketinde, başlangıçta Defold logosu yerine belirtilen açılış görüntüsü kullanılır.

#### Archive Location Prefix
HTML5 için paketleme yapılırken oyun verileri bir veya daha fazla arşiv veri dosyasına bölünür. Motor oyunu başlattığında bu arşiv dosyaları belleğe okunur. Verilerin konumunu belirtmek için bu ayarı kullanın.

#### Archive Location Suffix
Arşiv dosyalarının sonuna eklenecek son ek. Örneğin bir CDN'den önbelleğe alınmamış içeriğin alınmasını zorlamak için yararlıdır (örneğin `?version2`).

#### Engine Arguments
Motora geçirilecek bağımsız değişkenlerin listesi.

#### Wasm Streaming
wasm dosyasının akışla aktarılmasını etkinleştirir (daha hızlıdır ve daha az bellek kullanır, ancak `application/wasm` MIME türünü gerektirir).

#### Show Fullscreen Button
`index.html` dosyasında Fullscreen Button düğmesini etkinleştirir.

#### Show Made With Defold
`index.html` dosyasında Made With Defold bağlantısını etkinleştirir.

#### Show Console Banner
Bu seçenek etkinleştirildiğinde, motor başladığında motor ve sürümü hakkında bilgiler tarayıcı konsoluna yazdırılır (`console.log()` kullanılarak).

#### Scale Mode
Oyun tuvalini ölçeklemek için kullanılacak yöntemi belirtir.

#### Min Pixel Ratio
`html5.min_pixel_ratio`, [High Dpi](#high-dpi) etkin olduğunda CSS pikseli başına en az tuval işleme pikseli sayısını ayarlar. Varsayılan `0` değeridir; bu, alt sınırı devre dışı bırakır. `1` altındaki değerler dahil pozitif kesirli değerler desteklenir.

#### Max Pixel Ratio
`html5.max_pixel_ratio`, [High Dpi](#high-dpi) etkin olduğunda CSS pikseli başına en fazla tuval işleme pikseli sayısını ayarlar. Varsayılan `0` değeridir; bu, üst sınırı devre dışı bırakır. `1` altındaki değerler dahil pozitif kesirli değerler desteklenir.

Her iki sınır da sonlu, negatif olmayan sayılar olmalıdır. İki sınır da etkin olduğunda alt sınır üst sınırı aşmamalıdır. *High Dpi* devre dışıysa oran `1` olur ve hiçbir sınır uygulanmaz. Bu sınırlar, tuvalin CSS görüntüleme boyutunu koruyarak işleme çözünürlüğünü etkiler. Yapılandırma örneği için [Piksel oranı sınırları](/manuals/html5/#pixel-ratio-limits) bölümüne bakın.

#### Retry Count
Başlangıç sırasında başarısız bir indirmeden sonraki yeniden deneme sayısı; ağ hatalarını, başarısız HTTP durumlarını ve motorun JavaScript veya WebAssembly dosyasındaki boyut uyuşmazlıklarını kapsar. İlk istek ayrı sayılır. Arşiv dosyası doğrulamasının kendi yeniden deneme sınırı vardır; [indirme doğrulamasına](/manuals/html5/#download-verification) ve `Retry Time` ayarına bakın.

#### Retry Time
İndirme başarısız olduğunda dosyayı indirme girişimleri arasında beklenecek saniye sayısı (bkz. `Retry Count`).

#### Verify Downloaded File Size
`html5.verify_downloaded_file_size`, indirilen motor ve arşiv dosyalarını beklenen boyutlarıyla karşılaştırır. Varsayılan olarak etkindir (`true`). Yalnızca bir sunucu, ara sunucu veya CDN dosyaları bilerek yeniden yazıp boyutlarını değiştiriyorsa `false` olarak ayarlayın. Doğrulama başarısız olursa başlatma başarısızlıkla sonuçlanmadan önce indirme yeniden denenir. Motor indirmeleriyle arşiv dosyası doğrulamasının yeniden deneme sınırları farklıdır; [indirme doğrulamasına](/manuals/html5/#download-verification) bakın.

#### Transparent Graphics Context
Grafik bağlamının saydam bir arka plana sahip olması için işaretleyin.

---

### IAP

#### Auto Finish Transactions
IAP işlemlerini otomatik olarak tamamlamak için işaretleyin. İşaretli değilse başarılı bir işlemden sonra `iap.finish()` işlevini açıkça çağırmanız gerekir.

---

### Live update

#### Enabled {#liveupdate-enabled}
`liveupdate.enabled`, çalışma sırasında Live Update sistemini etkinleştirir. Varsayılan olarak açıktır. İçeriği paketlemek için [arşiv bildirimlerini](/manuals/archive-manifest/), indirip bağlamak için [Live Update betiklerini](/manuals/live-update-scripting/) kullanın.

#### Settings
Kullanımdan kaldırılmıştır. `liveupdate.settings`, koleksiyon vekillerinin **Exclude** özellikleriyle seçilen içerik için eski bir ayarlar kaynağı belirtir. Paketleri yapılandırmak için [Archive → Manifest](#archive-manifest) kullanın. Hem `liveupdate.settings` hem de `archive.manifest` açıkça seçilirse hata oluşur.

---

### Native extension

#### _App Manifest_
Ayarlanırsa motor derlemesini özelleştirmek için uygulama bildirimi (app manifest) kullanılır. Bu, son ikili dosyanın boyutunu azaltmak için motorun kullanılmayan bölümlerini kaldırmanızı sağlar. Kullanılmayan özellikleri nasıl hariç tutacağınızı [uygulama bildirimi kılavuzundan](/manuals/app-manifest) öğrenebilirsiniz.

---

### Debugger

Bu ayarlar, yerel hata ayıklama ve görüntüsüz derlemelerde [hata ayıklayıcı bağlantılarını](/manuals/debugging-game-logic/#native-dap-connections) kontrol eder. Yayıma yönelik derlemeler ve Web derlemeleri hata ayıklayıcı bağlamayı desteklemez. Ayarları, *game.project* dosyasını metin olarak düzenleyerek veya [motor başlangıcında yapılandırmayı geçersiz kılarak](#setting-config-values-on-engine-startup) ekleyin. Proje ayarları formunda gösterilmezler. <kbd>Debug ▸ Start/Attach</kbd> kullandığınızda düzenleyici bağlantıyı otomatik yapılandırır.

Örneğin yerel bir dinleyici başlatmak ve başlangıç betikleri çalışmadan önce istemcinin kesme noktalarını yapılandırmasını beklemek için:

```ini
[debugger]
enabled = 1
address = 127.0.0.1
port = 8172
wait = 1
```

#### Enabled {#debugger-enabled}
`debugger.enabled`, `1` olarak ayarlandığında motor başlangıcında dinleyiciyi başlatır. Varsayılan olarak devre dışıdır (`0`). Çalışan bir oyun da [`debugger.start()`](/manuals/debugging-game-logic/#enabling-the-listener-while-running) ile dinleyiciyi başlatabilir.

#### Address {#debugger-address}
`debugger.address`, dinleyicinin bağlantıları kabul ettiği IPv4 adresidir. Varsayılan `127.0.0.1`, yalnızca yerel bağlantıları kabul eder. [Uzak bağlantılar](/manuals/debugging-game-logic/#remote-targets) için bir cihaz arayüzü adresi veya `0.0.0.0` kullanın.

#### Port {#debugger-port}
`debugger.port`, `0` ile `65535` arasındaki TCP dinleme bağlantı noktasıdır. Varsayılan `8172` değeridir. Motorun günlüğünde bildirdiği kullanılabilir bir bağlantı noktasını seçmek için `0` olarak ayarlayın.

#### Wait {#debugger-wait}
`debugger.wait`, başlangıç betiklerini çalıştırmadan önce istemcinin kesme noktaları dahil hata ayıklama oturumunu yapılandırmasını bitirmesini motorun beklemesini sağlar. Varsayılan olarak devre dışıdır (`0`). Başlangıç kodunda hata ayıklamak için `debugger.enabled=1` ile birlikte `1` olarak ayarlayın. Dinleyiciyi daha sonra `debugger.start()` ile başlatmak beklemez veya oyunu duraklatmaz. [Başlatma ve bağlanma kılavuzuna](/manuals/debugging-game-logic/#native-dap-connections) bakın.

---

### Profiler

App Manifest içindeki **Profiler** ayarı, profil çıkarıcı kodunun hata ayıklama derlemelerine ve yayıma yönelik derlemelere bağlanıp bağlanmayacağını belirler. Aşağıdaki ayarlar, seçilen derlemede bulunan profil çıkarıcı kodunun çalışma sırasındaki davranışını denetler. Ayrıntılar için [Profil çıkarma kılavuzuna](/manuals/profiling/) bakın.

#### Enabled
Oyun içi profil çıkarıcıyı etkinleştirir.

#### Track Cpu
CPU kullanımı örneklemesi, hata ayıklama derlemelerinde varsayılan olarak etkindir. App Manifest aracılığıyla profil çıkarıcı desteği içeren, yayıma yönelik bir derlemede de CPU örneklemesi gerekiyorsa bu ayarı etkinleştirin.

#### Track Detailed Memory
`profiler.track_detailed_memory`, profil çıkarıcıda ayrıntılı bellek örneklemesini etkinleştirir. Varsayılan olarak devre dışıdır. HTML5'te performans maliyeti yüksek olabilir.

#### Sleep Between Server Updates
Sunucu güncellemeleri arasında beklenecek milisaniye sayısı.

#### Performance Timeline Enabled
Tarayıcı içi performans zaman çizelgesini etkinleştirir (yalnızca HTML5).

#### Max Sample Count
`profiler.max_sample_count`, her karede iş parçacığı başına kaydedilen en fazla profil çıkarıcı örneği sayısıdır. Varsayılan değer `4096`, en düşük değer ise `128`'dir. Bunu yalnızca geçerli bir profil sınırı aşıyorsa artırın; önce yerel kod eklentilerinin profil çıkarma kodunda eşleşmeyen kapsam başlatma/bitirme çağrılarını kontrol edin.

---

## Motor başlangıcında yapılandırma değerlerini ayarlama {#setting-config-values-on-engine-startup}

Motor başlarken komut satırından *game.project* ayarlarını geçersiz kılan yapılandırma değerleri sağlanabilir:

```bash
# Specify a bootstrap collection
$ dmengine --config=bootstrap.main_collection=/my.collectionc

# Set two custom config values
$ dmengine --config=test.my_value=4711 --config=test2.my_value2=foobar
```

Özel değerler---tıpkı diğer yapılandırma değerleri gibi---[Çalışma sırasında erişim](#runtime-access) bölümünde açıklanan uygun işlevle okunabilir:

```lua
local my_value = sys.get_config_number("test.my_value")
local my_value2 = sys.get_config_string("test.my_value2")
local my_flag = sys.get_config_boolean("test.my_flag", false)
```


:[Component max count optimizations](../shared/component-max-count-optimizations.md)


## Özel proje ayarları {#custom-project-settings}

Ana proje veya bir [yerel kod eklentisi](/manuals/extensions/) için özel ayarlar tanımlanabilir. Ana projenin özel ayarları, proje kökündeki bir `game.properties` dosyasında tanımlanmalıdır. `ext.properties` adlı dosyalar, projenin ve alınan kütüphane bağımlılıklarının herhangi bir yerinde bulunabilir; aynı dizinde bir `ext.manifest` bulunmasını gerektirmezler. Bulunan tüm eklenti üst verileri birleştirilir, ardından kökteki `game.properties` dosyası uygulanır ve bu üst verileri geçersiz kılabilir.

Ayarlar dosyası, *game.project* ile aynı INI biçimini kullanır ve özellik öznitelikleri, son ek içeren noktalı bir gösterimle tanımlanır:

```
[my_category]
my_property.private = 1
...
```

Her zaman uygulanan varsayılan üst veri dosyası [burada](https://github.com/defold/defold/blob/dev/com.dynamo.cr/com.dynamo.cr.bob/src/com/dynamo/bob/meta.properties) bulunur

Şu anda aşağıdaki öznitelikler kullanılabilir:

```
[my_extension]
// `type` - used for the value string parsing
my_property.type = string // one of the following values: bool, string, number, integer, string_array, resource

// `help` - displayed as a help tooltip in the editor
my_property.help = string

// `default` - value used as default if user didn't set value manually
my_property.default = string

// `private` - private value used during the bundle process but will be removed from the bundle itself
my_property.private = 1 // boolean value 1 or 0

// `label` - editor input label
my_property.label = My Awesome Property

// `minimum` and/or `maximum` - valid range for numeric properties, validated in the editor UI
my_property.minimum = 0
my_property.maximum = 255

// `options` - drop-down choices for the editor UI, comma-separated value[:label] pairs
my_property.options = android: Android, ios: iOS

// `resource` type only:
my_property.filter = jpg,png // allowed file extensions for resource selector dialog
my_property.preserve-extension = 1 // use original resource extension instead of a built one

// deprecation
my_property.deprecated = 1 // mark property as deprecated
my_property.severity-default = warning // if deprecated property is specified, but set to a default value
my_property.severity-override = error  // if deprecated property is specified and set to a non-default value

```
Ayrıca bir ayar kategorisinde aşağıdaki öznitelikleri ayarlayabilirsiniz:
```
[my_extension]
// `group` - game.project category group, e.g. Main, Platforms, Components, Runtime, Distribution
group = Runtime
// `title` - displayed category title
title = My Awesome Extension
// `help` - displayed category help
help = Settings for My Awesome Extension
```


Hem Bob hem de düzenleyici bu üst veri dosyalarını ayrıştırır. Düzenleyici, *game.project* görüntüleyicisinde ilgili alanları, seçenekleri, doğrulamayı ve yardım araç ipuçlarını oluşturmak için bunları kullanır.
