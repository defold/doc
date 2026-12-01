---
title: Arşiv bildirimleri
brief: Sıralı kuralları ve sıkıştırma hazır ayarlarını kullanarak oyun içeriğini paketlere ayırın ve paketleri ayrı çıktılar olarak oluşturun.
---

# Arşiv bildirimleri {#archive-manifests}

Arşiv bildirimi (`.archivemanifest`), oyununuzun kaynaklarının arşivler arasında nasıl bölüştürüleceğini tanımlar. Kaynakları dağıtım için bir araya getiren **paketler** ve hangi dosyalarla bağımlılıkların hangi pakete gireceğini belirleyen **kurallar** içerir.

Oyunun başlangıçta ihtiyaç duyduğu içeriği uygulamayla birlikte dağıtmak için bir arşiv bildirimi kullanın. Böylece oyuncular ek bölümleri veya mevsimlik etkinlikleri ihtiyaç duyduklarında indirebilir. Bu yaklaşım ilk indirme boyutunu küçültebilir. Hangi isteğe bağlı içeriğin daha sonra indirileceğine oyununuz karar verir.

## Paketler {#packages}

Paket, çalışma zamanı kaynaklarını bir ad altında toplar. Sıkıştırma ayarları bu kaynakların nasıl saklanacağını belirler. Defold, özel **Base** paketinin içeriğini otomatik olarak belirler ve bu paketi uygulamanın dağıtım paketine dahil eder. Diğer paketlerin içeriğini kurallarla seçebilir ve bunları ayrı çıktılar olarak oluşturabilirsiniz:

| Paket | Amaç |
| --- | --- |
| **Base** | Defold bu paketi uygulamanın dağıtım paketine dahil eder. Böylece oyun başlatılır başlatılmaz içeriğine erişilebilir. Ana koleksiyon, yükleme ekranı, menüler ve diğer paketleri indiren kod gibi başlangıç içeriğini burada tutun. |
| **Diğer paketler** | İçeriği uygulamadan ayrı saklar. Bölüm paketleri, indirilen bölümlerin ortak kullandığı varlıklar veya mevsimlik etkinlikler için uygundur. ZIP paketleri çalışma sırasında indirilip bağlanabilir. |

Dağıtım paketi oluşturulurken paketleri ayrı yazma seçeneği etkinse bu paketler için seçilen kaynaklar Base paketinden çıkarılır. Projenin derleme köklerinden erişilebilen diğer içerik Base paketinde kalır. Başlangıçta gerekli olan kaynaklar, bir kural onları başka bir pakete de eklese her zaman **Base** paketinde kalır.

Koleksiyonların yüklenmesini paketleri kullanılabilir olana kadar ertelemek için [koleksiyon vekillerini](/manuals/collection-proxy/) kullanın. Başlangıç içeriğinin doğrudan başvurduğu bir kaynağın Base paketinde kalması gerekebilir. Bir arşiv bildirimi seçtiğinizde Defold hangi kaynağın hangi pakete gireceğini bildirimin kurallarına göre belirler. Bu durumda koleksiyon vekillerindeki **Exclude** işaretleri paketlerin içeriğini belirlemez.

Oyununuz bir paketi indirip bağladıktan sonra Defold paketin kaynaklarına erişebilir. Ardından oyununuz bu kaynakları kullanan koleksiyonu bir vekil aracılığıyla yüklemelidir.

## Kurallar ve dosya seçimi {#rules-and-file-selection}

Her harici paketin sıralı bir kural listesi vardır. Her kuralda **Operation** için **Add** veya **Remove**, **Target** için de **Path** veya **Package** seçilir.

- **Path**, baştaki `/` dahil olmak üzere kaynak dosyanın yolunun tamamıyla eşleşen bir Java düzenli ifadesiyle proje dosyalarını seçer. Bir klasörün içeriğini seçmek için klasörün altındaki yolları eşleştirin.
- **Package**, adı verilen başka bir paketin nihai içeriğini seçer. Böylece bir seçimi tekrar kullanabilir veya ortak içeriği başka bir paketten çıkarabilirsiniz.

Örnekler:

| Yol ifadesi | Seçilen dosyalar |
| --- | --- |
| `/episodes/00/episode[.]collection` | Tek bir koleksiyon kaynak dosyası. |
| `/episodes/00/.*` | Alt klasörler dahil `/episodes/00/` içindeki tüm dosyalar. |
| `/episodes/0[0-9]/.*` | 00 ile 09 arasındaki bölüm klasörlerindeki tüm dosyalar. |
| `/events/halloween/.*` | Cadılar Bayramı etkinliğinin klasöründeki tüm dosyalar. |

Bu örnekler düzenli ifade söz dizimini kullanır. `.*` herhangi bir karakter dizisiyle, `[.]` ise nokta karakteriyle eşleşir. Her yol kaynak dosyaları seçer. Defold'un pakete hangi kaynakları ekleyeceği, bu dosyaları nasıl derlediğine bağlıdır.

### Kaynak dosyalar ve çıktıları {#source-files-and-their-outputs}

`.collection`, `.go`, `.script` ve `.atlas` gibi Defold kaynak dosyaları derleme hattında işlenir. Derleme sırasında Bob seçilen kaynak dosyaları ayrıştırır, içerdikleri kaynak başvurularını izler ve dosyaları derler. Paket seçimi, otomatik üretilenler dahil her kaynak dosya için elde edilen **tüm çalışma zamanı çıktılarını** ve çalışma zamanı bağımlılıklarının derlenmiş çıktılarını bir araya getirir.

Örneğin bir koleksiyon seçerseniz Defold derlenmiş koleksiyonu, başvurulan oyun nesnelerini, bileşenleri, betikleri ve gerekli diğer kaynakları ekler. Bir atlas seçerseniz derlenmiş atlas verilerini ve üretilen dokuları ekler. Dolayısıyla tek bir kaynak dosya pakete birden fazla çıktı dosyası ekleyebilir.

Bağımlılıklar kuralın eşleştirdiği klasörün dışında da olabilir. Örneğin `/episodes/00/episode[.]collection` seçildiğinde, koleksiyon `/common/` içindeki kaynaklara başvuruyorsa Defold bunları da dahil edebilir. Her bağımlılığı başka bir kuralda tek tek listelemeniz gerekmez.

### Derleyicisi olmayan dosyalar {#files-without-a-compiler}

Sıradan `.txt` veya `.json` dosyaları gibi, kendileri için kayıtlı bir kaynak derleyicisi bulunmayan dosyalar **olduğu gibi** eklenir. İçerikleri ve kaynak yolları korunur. Bob, kaynak bağımlılıklarını bulmak için bu dosyaların içeriğini ayrıştırmaz.

Örneğin oyununuz `/episodes/00/description.txt` dosyasını içeren bir paketi bağladıktan sonra dosyayı bu yoldan `sys.load_resource()` ile okuyabilir. Dosyayı bir kuralla seçmeniz yeterlidir. Ayrıca `project.custom_resources` içinde listelemeniz gerekmez. Defold paketin sıkıştırma ayarlarını bu dosyaya da uygular.

## Add ve Remove ile paket içeriğini oluşturma {#compose-packages-with-add-and-remove}

Defold her paketin kurallarını yukarıdan aşağıya işler:

1. **Add**, seçilen çıktıları ve bağımlılıklarını ya da başvurulan paketin içeriğini ekler.
2. **Remove**, bu seçimi paketin o andaki içeriğinden çıkarır.
3. Daha sonraki bir **Add** kuralıyla önceki bir kuralın çıkardığı kaynakları yeniden ekleyebilirsiniz.

**Remove** kuralı yalnızca geçerli paketi etkiler. Başvurulan paketin kaynaklarını çıkarmaz ve proje dosyalarını silmez. Başka bir pakete başvurduğunuzda Defold, paketin *Outline* panelindeki konumu ne olursa olsun o paketin nihai içeriğini kullanır.

### Bölümler ve mevsimlik etkinlikler {#episodes-and-seasonal-events}

Oyununuzda çok sayıda bölüm ve iki mevsimlik etkinlik olduğunu varsayalım. Başlangıç menüsünü ve indirme kodunu Base paketinde tutun. İndirilen bölümlerin ve etkinliklerin paylaştığı içeriği `/common/` altına koyun ve her bölüme veya etkinliğe ayrı bir klasör ayırın.

Paketleri şöyle oluşturabilirsiniz:

| Paket | Uygulama sırasına göre kurallar |
| --- | --- |
| `common` | **Add Path** `/common/.*` |
| `episodes_00_09` | **Add Path** `/episodes/0[0-9]/.*`, ardından **Remove Package** `common` |
| `episodes_10_19` | **Add Path** `/episodes/1[0-9]/.*`, ardından **Remove Package** `common` |
| `halloween` | **Add Path** `/events/halloween/.*`, ardından **Remove Package** `common` |
| `winter` | **Add Path** `/events/winter/.*`, ardından **Remove Package** `common` |

Defold her bölüm veya etkinlik paketine önce seçilen kaynakları ve ortak kaynaklar dahil tüm bağımlılıklarını ekler. Ardından `common` paketinin içeriğini bu paketten çıkarır. Ortak içerik, ayrı olarak indirilebilen `common` paketinde kullanılabilir durumda kalır.

Örneğin 07. bölümü oynamak için `common` ve `episodes_00_09` paketlerini indirin ve bağlayın. Cadılar Bayramı sırasında etkinlik içeriği gerektiğinde `halloween` paketini de indirip bağlayın. Oyuncuların diğer bölüm paketlerini indirmesi gerekmez.

Bir kaynak birden fazla pakete dahil olabilir. Defold ortak bir kaynağı otomatik olarak tek bir pakete atamaz. Aynı içeriğin birden fazla pakette yer kaplamasını önlemek istiyorsanız Remove kurallarını kullanın.

Birden fazla paketi tek bir indirme olarak da sunabilirsiniz. Örneğin `holiday_bundle` adlı bir pakete üç Add Package kuralı ekleyip `common`, `episodes_00_09` ve `halloween` paketlerini seçin. Defold bunların içeriğini `holiday_bundle` içinde birleştirir ve her kaynağı yalnızca bir kez ekler. Böylece küçük paketlerin yanında birleştirilmiş bir indirme seçeneği sunabilirsiniz.

Hangi paketlerin indirilip bağlanacağına oyununuz karar verir. Ortak içeriği bir bölüm paketinden çıkarırsanız oyununuz, bölümü yüklemeden önce ortak paketi de bağlamalıdır. Defold harici bağımlılık üst verilerine bakarak paketleri otomatik olarak indirmez veya bağlamaz.
İçeriği yüklemeden önce bağlama işlemlerinin başarılı olduğunu bildiren geri çağırımları bekleyin.
Uygulama yeniden başlatıldığında gerekli bağlama kayıtlarını yeniden ekleyin.

Çalışma sırasındaki adımlar için [Live Update'i betiklerle kullanma](/manuals/live-update-scripting/) kılavuzuna bakın.

### Kural doğrulama ve önizleme {#rule-validation-and-preview}

Path kurallarında, geçerli bir ifade hiçbir dosyayla eşleşmediğinde ne yapılacağını **No matches** ile belirleyin. **Warn** (varsayılan), **Error** veya **Ignore** seçilebilir. Defold bulunamayan paketlere başvuruları, döngüsel başvuruları ve geçersiz ifadeleri hata olarak bildirir.

Base paketini ve diğer paketleri incelemek için bildirimin **Packages** görünümünü açın. Bir kaynağı seçerek kaynak dosyasını ve pakete eklenmesinde rol oynayan kuralları görebilirsiniz. Kaynağın hangi paketlerde yer aldığını bulmak için **Search resources in all packages** seçeneğini kullanın. Düzenleyici önizlemeyi kendi bağımlılık grafiğinden oluşturur. Hedef platformunuz için derlenmiş içeriği tam olarak görmek istediğinizde dağıtım paketi raporunu inceleyin.

## Kapsayıcı ve dosya sıkıştırması {#container-and-file-compression}

Arşiv bildiriminde **Compression Types** altında birbirinden bağımsız iki grup adlandırılmış hazır ayar vardır. Her harici paket için bir **Container Compression** ve bir **File Compression** hazır ayarı seçilir. Paketler aynı hazır ayarları paylaşabilir.

### Kapsayıcı sıkıştırması {#container-compression}

Kapsayıcı, harici paketin çıktı biçimini belirler:

- **ZIP** tek bir `<package-name>.zip` dosyası yazar. Sunucuda barındırmak, indirmek ve `zip:` URI'si ile bağlamak istediğiniz paketlerde kullanın. ZIP sıkıştırması bu kapsayıcıdaki girdilere uygulanır.
- **Folder** bir `<package-name>/` dizini yazar. Dağıtım araçlarınızın paketteki dosyaları ayrı ayrı işlemesi veya başka bir teslim biçiminde bir araya getirmesi gerekiyorsa bunu kullanın. Folder, kapsayıcı düzeyinde sıkıştırma uygulamaz.
- **Özel bir Java sağlayıcısı**, başka bir kapsayıcı biçimini ve kendi ayarlarını kullanabilir.

ZIP düzeyini `-1` ile `9` arasında ayarlayabilirsiniz. Varsayılan değer `1`'dir. Java'nın varsayılanını kullanmak için `-1`, ZIP sıkıştırmasını kapatmak için `0` seçin. Daha yüksek düzeylerde paketleme sırasında sıkıştırmaya daha fazla işlem süresi ayrılabilir. İçeriğiniz için elde edilen boyutu ve derleme süresini karşılaştırın.

### Dosya sıkıştırması {#file-compression}

Defold her kaynağın verisini kapsayıcıdan bağımsız olarak sıkıştırır:

- **LZ4**, kaynak verilerini sıkıştırılmış olarak saklar. Motor kaynakları yüklerken sıkıştırmayı açar. Arşivlerdeki kaynak verilerinin daha az yer kaplamasını istediğinizde kullanın. Düzeyler `1` ile `12` arasındadır ve varsayılan değer `9`'dur.
- **None**, kaynak verilerine LZ4 sıkıştırması uygulamaz. Paketleme hattınız sıkıştırılmamış veri gerektiriyorsa veya ölçümler dosya sıkıştırmasının içeriğinize yarar sağlamadığını gösteriyorsa kullanın.

Bazı kaynaklar, derleyicileri öyle gerektirdiğinde veya LZ4 boyutlarını yeterince küçültmediğinde sıkıştırılmadan saklanır.

İki katmanı bir arada kullanabilirsiniz. Örneğin düzeyi `0` olan bir ZIP kapsayıcısında LZ4 ile sıkıştırılmış kaynaklar bulunabilir. File Compression değerini `None` olarak ayarlayıp ZIP sıkıştırmasını da kullanabilirsiniz. Her iki sıkıştırma katmanını da kapatmak için Folder ve None seçin.

Varsayılan ayar ZIP ile LZ4'ü birlikte kullanır. Kaynak verileri zaten sıkıştırılmışsa ek ZIP sıkıştırması boyutu ancak çok az düşürebilir. Nihai paket boyutlarını bir dağıtım paketi raporuyla karşılaştırın. Hedef platformunuzdaki paketleme ve yükleme maliyetlerini de ölçün.

Base, uygulamanın normal arşiv biçimini kullanır. Bu nedenle Base için yalnızca bir **File Compression** hazır ayarı seçilir. Bir arşiv bildirimi seçildiğinde dosya sıkıştırma hazır ayarları `project.compress_archive` ayarının yerini alır.

## Bob ile derleme ve dağıtım paketi oluşturma {#build-and-bundle-with-bob}

Bildirimde paketleri adlandırıp tanımladıktan sonra bunların uygulamadan ayrı yazılıp yazılmayacağını Bob'un çıktı seçenekleriyle belirleyin:

| Seçim | Dağıtım çıktısı |
| --- | --- |
| Paket seçeneği verilmezse | Kendi kendine yeten bir uygulama oluşturulur. Adlandırılmış paketlerin içeriği Base paketine dahil edilir ve hiçbir harici paket yazılmaz. |
| `--all-packages` | Bildirimdeki Base paketini içeren uygulama ile birlikte her adlandırılmış paket ayrı bir çıktı olarak oluşturulur. Bu bayrak değer almaz. |
| `--package base` | Yalnızca bildirimdeki Base paketini içeren uygulama oluşturulur. Harici paketlerin içeriği çalışma sırasında ayrıca sağlanmalıdır. |
| `--package common --package episodes_00_09` | Yalnızca seçilen iki paket oluşturulur. Uygulamanın dağıtım paketi oluşturulmaz. |

Uygulamayı ve indirilebilir içeriğin tamamını birlikte üretirken `--all-packages` kullanın:

```sh
java -jar bob.jar --platform arm64-macos --all-packages \
    --bundle-output bundle_output build bundle
```

`arm64-macos` yerine [hedef platformunuzu](/manuals/bob/) yazın. Düzenleyicide platforma özel dağıtım paketi oluşturma iletişim kutusundaki **Publish Live Update content** seçeneği, Base ile harici paketlerin ayrı yazılmasını sağlar.

Yalnızca belirli paketleri üretmek için her seçimde `--package <name>` seçeneğini tekrarlayın:

```sh
java -jar bob.jar --platform arm64-macos \
    --package common --package episodes_00_09 build bundle
```

Paket bağımlılıklarına ait çıktılar otomatik olarak seçilmez. Bir bölüm paketi `common` paketine bağımlıysa onu da ekleyerek dışa aktarmak istediğiniz her paketi belirtin. Uygulamanın dağıtım paketini de istiyorsanız `--package base` ekleyin. `holiday_bundle` gibi birleştirilmiş bir paketi seçerseniz birleştirilen içeriğin tamamı yazılır. Paketin kurallarının başvurduğu küçük paketler ayrı ayrı yazılmaz.

### Çıktı konumları {#output-locations}

Bildirimdeki **Output Directory**, harici paketlerin yazılacağı konumu belirler. Varsayılanı `build/packages` olup proje köküne göre değerlendirilir. ZIP paketleri `build/packages/episodes_00_09.zip` gibi dosyalar, Folder paketleri ise `build/packages/episodes_00_09/` gibi dizinler oluşturur.

`--bundle-output`, uygulamanın dağıtım paketinin hedefini ayrıca belirler. Harici paketler otomatik olarak bu uygulama klasörünün içine yerleştirilmez. Harici paketlerin çıktı dizinini, paketleme sırasında yeniden oluşturulan uygulama dizininin dışında tutun.

### Ayrı derleme ve çıktıyı inceleme {#building-separately-and-inspecting-output}

Paket seçim seçeneklerini hem `build` hem de `bundle` ile kullanabilirsiniz. `build` kaynakları derler ve bağımlılık grafiğini `game.graph.json` dosyasına kaydeder. `bundle` bu grafiği ve derlenmiş kaynakları okur, ardından geçerli bildirimi uygulayarak arşivleri oluşturur. Tek başına derleme arşiv oluşturmaz.

Komutları ayrı ayrı çalıştırırken platform, mimariler, derleme çeşidi ve derleyici ayarları aynı olmalıdır. `bundle` sırasında değişmiş veya eksik kaynak dosyalar derlenmez. Kaynakları değiştirdikten ya da kaydedilmiş grafikte yer almayan kaynakları seçtikten sonra `build` komutunu yeniden çalıştırın.

Her paketleme işlemi seçilen paketleri yeniden oluşturur ve diğer paketlerin çıktılarını korur. `--all-packages` ile `--package` birlikte kullanılamaz. `--package` ayrıca `--build-input` veya `--build-input-file` ile birlikte kullanılamaz.

Her pakete hangi kaynakların girdiğini görmek için paketleme komutuna `--bundle-report-html bundle-report.html` ekleyin. Rapor derlenmiş kaynak boyutlarını ve nihai arşiv boyutlarını da gösterir. Böylece ortak kaynakları kontrol edebilir ve sıkıştırma hazır ayarlarını karşılaştırabilirsiniz. Derleme hakkında bilgi almak için `--build-report-html` ve `--build-report-json` kullanın.

::: sidenote
Arşiv bildirimleri, kullanımdan kaldırılan `liveupdate.settings` paketleme iş akışının yerini alır. Defold eski ZIP ve Folder çıktı biçimlerini desteklemeye devam eder. Yerleşik Amazon S3 yayımlama desteği kaldırılmıştır. Üretilen paketleri yüklemek için kendi dağıtım araçlarınızı kullanın.
:::

## Bölüm paketi oluşturma {#create-an-episode-pack}

Bu örnekte 00–19 arasındaki bölümler için indirilebilir tek bir arşiv oluşturacağız. Her bölümün dosyalarını `/episodes/00/` ile `/episodes/19/` arasındaki ayrı klasörlerde tutun. Her koleksiyonu paketi kullanılabilir olduğunda yükleyebilmek için koleksiyon vekillerini kullanın. Bölümleri daha küçük paketlere ayırmak veya mevsimlik içerik eklemek için yukarıdaki paket oluşturma kurallarını kullanabilirsiniz.

1. <kbd>File ▸ New...</kbd> menüsünde **Archive Manifest** seçin, dosyaya `content` adını verin ve oluşturun.

    ![content.archivemanifest dosyasını oluşturma](images/archive-manifest/episodes-create.png)

2. *game.project* içinde **Archive → Manifest** ayarına `/content.archivemanifest` atayın. **Live update → Settings** altında açıkça yapılmış bir seçim varsa temizleyin. Bu iki ayar birlikte kullanılamaz. Bildirimde **Output Directory** için varsayılan `build/packages` değerini koruyun.

3. Outline panelinde `package1` öğesini seçip adını `episodes_00_19` olarak değiştirin. **Container Compression** değerini **Zip**, **File Compression** değerini de `LZ4 hc9` olarak bırakın.

4. Pakete sağ tıklayıp **Add Rule** seçin. Kurala `episodes_00_19` adını verin. **Operation** için **Add** ve **Target** için **Path** değerlerini koruyun. **Path** alanına `/episodes/[01][0-9]/.*` yazın.

    ![00 ile 19 arasındaki bölüm klasörlerini seçen Add Path kuralı](images/archive-manifest/episodes-rule.png)

5. Paketi seçip **Packages** görünümünde derlenmiş kaynaklarını ve bağımlılıklarını inceleyin. Bir kaynağın hangi paketlerde bulunduğunu görmek için **Search resources in all packages** kullanın. Başlangıçta gerekli kaynaklar Base paketinde de kalır.

6. Platformunuz için <kbd>Project ▸ Bundle ▸ ...</kbd> seçin. **Publish Live Update content** seçeneğini etkinleştirin, **Contentless bundle** seçeneğini kapalı bırakın, **Create Bundle...** düğmesine tıklayın ve uygulama için bir çıktı klasörü seçin.

    ![Publish Live Update content etkinken dağıtım paketi oluşturma](images/archive-manifest/episodes-bundle.png)

Defold, Base paketini içeren uygulamayı oluşturur ve ayrı bir `build/packages/episodes_00_19.zip` dosyası yazar. ZIP dosyasını sunucunuza yükleyin. Oyununuz paketteki bir bölümü yüklemeden önce bu dosyayı indirip bağlayabilir.

Bu iş akışını dağıtım paketi oluşturulmuş uygulamayla sınayın. Oyunu düzenleyicide derleyip çalıştırdığınızda Defold ayrı paketlere ayrılan içeriği dışarıda bırakmaz.
