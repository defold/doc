---
title: Live Update ayarları (kullanımdan kaldırıldı)
brief: Yeni paketler için arşiv bildirimlerini kullanın. Bu kılavuz eski Live Update ayarlarını ve her iki paketleme yönteminde ortak olan çalışma zamanı davranışını açıklar.
---

# Live Update

::: important
**Kullanımdan kaldırıldı.** Aşağıda açıklanan eski `liveupdate.settings` paketleme yöntemi kullanımdan kaldırılmıştır. Yeni projelerde [arşiv bildirimlerini](/manuals/archive-manifest/) kullanın. Çalışma zamanı Live Update API'si desteklenmeye devam eder ve her iki yöntemle üretilen içeriği de bağlayabilir.
:::

Bir oyunun dağıtım paketi (bundle) oluşturulurken Defold, oyunun tüm kaynaklarını (resource) hedef platforma özgü pakete ekler. Çalışan motor tüm kaynaklara anında erişebildiği ve bunları depolama alanından hızla yükleyebildiği için çoğu durumda bu tercih edilir. Ancak bazı durumlarda kaynakların yüklenmesini daha sonraki bir aşamaya ertelemek isteyebilirsiniz. Örneğin:

- Oyununuz bir dizi bölümden oluşuyor ve oyuncuların oyunun geri kalanına devam edip etmeyeceklerine karar vermeden önce denemeleri için pakete yalnızca ilk bölümü eklemek istiyorsunuz.
- Oyununuz HTML5 platformunu hedefliyor. Tarayıcıda bir uygulamayı depolama alanından yüklemek, uygulama başlatılmadan önce uygulama paketinin tamamının indirilmesini gerektirir. Böyle bir platformda, oyun kaynaklarının geri kalanını indirmeden önce asgari boyutta bir başlangıç paketi gönderip uygulamayı hızla çalışır duruma getirmek isteyebilirsiniz.
- Oyununuz, indirilmelerini oyunda görüntülenmelerinden hemen öncesine kadar ertelemek istediğiniz çok büyük kaynaklar (görüntüler, videolar vb.) içeriyor. Bunun amacı kurulum boyutunu düşük tutmaktır.

Live Update özelliği, koleksiyon vekili (collection proxy) kavramını genişletir; derleme sırasında bilinçli olarak paket dışında bırakılan kaynakların çalışma zamanı ortamı tarafından getirilip uygulamanın dağıtım paketinde saklanmasını sağlayan bir mekanizma ekler.

## Arşiv bildirimleri {#archive-manifests}

Paketler, dosya seçimi, Add/Remove kuralları, sıkıştırma ve ayrı paket çıktıları için [Arşiv bildirimleri kılavuzuna](/manuals/archive-manifest/) bakın. Kılavuzun sonunda bir bölüm paketinin nasıl oluşturulduğu ekran görüntüleriyle açıklanır. Her iki paketleme yöntemi de aynı [çalışma zamanı indirme ve bağlama API'sini](/manuals/live-update-scripting/) kullanır.

## Eski Live Update ayarları {#legacy-live-update-settings}

Projeler eski bir `liveupdate.settings` dosyasıyla koleksiyon vekillerinin **Exclude** özelliğini hâlâ kullanabilir. Bu yöntem kullanımdan kaldırılmıştır. *game.project* dosyasında **Live Update → Settings** altında ayarlar dosyasını seçin. Bir arşiv bildirimi seçmeden önce bu ayarı temizleyin.

Defold 1.14.3’te **Supported Engine Versions** seçeneği kaldırıldı. Düzenleyici, varsa `liveupdate.supported-versions` kaydını kullanıcı tanımlı bir ayar olarak korur. Bob bu ayarı yok sayar ve artık motor sürümlerinin karma değerlerini bildirimlere yazmaz.

1. İçeriğini ayrı yayımlamak istediğiniz koleksiyon vekillerinde **Exclude** kutusunu işaretleyin. Base paketinin de ihtiyaç duyduğu kaynaklar uygulamada kalır.
2. <kbd>Project ▸ Live Update Settings...</kbd> menüsünü açıp **Zip** (varsayılan) veya **Folder** seçin. Dışa aktarma yolunu ayarlar dosyasında belirtin.
3. Paketleme iletişim kutusunda **Publish Live Update content** seçeneğini etkinleştirin. Böylece tek bir harici paket dışa aktarılır. Bob'da aynı paketi `--package liveupdate` ile seçebilirsiniz. Eski yöntemle yayımlanan `liveupdate.game.dmanifest` dağıtım için gerekli kaynak listesini korur. Yalnızca harici pakette bulunan kaynakların kayıtları uygulamanın bildirimine dahil edilmez.

Paketlerin dağıtımını sınamak için uygulamanın dağıtım paketini oluşturup çalıştırın. <kbd>Project ▸ Build</kbd> oyun içeriğini düzenleyicinin derleme çıktısından çalıştırır.

## Android'de Live Update

Live Update içeriğini indirmek ve bağlamak için Play Asset Delivery kullanabilirsiniz. Daha fazla bilgiyi [resmî kılavuzda](https://defold.com/extension-pad/) bulabilirsiniz.

<a id="içerik-doğrulama"></a>
<a id="i̇çerik-doğrulama"></a>

## İçerik doğrulama {#content-verification}

`liveupdate.add_mount()` motor sürümünü denetlemez. Her pakete benzersiz bir kaynak yoluna sahip bir sürüm dosyası ekleyin. Paketi başarıyla bağladıktan sonra içeriğini yüklemeden önce bu dosyayı `sys.load_resource()` ile okuyun.

Sürüm uyumsuzsa `liveupdate.remove_mount()` işlevini çağırın ve uyumlu bir paket indirin. Oyun başlatılırken kayıtlı bir paketi bağladığınızda bu denetimi tekrarlayın. [Her paketin sürümünü denetleme örneğine](/manuals/live-update-scripting/#get-mounts) bakın.

## Bağlamalar

Live Update sistemi aynı anda birden fazla içerik arşivini kullanabilir.
Her arşiv, bir ad ve öncelik değeriyle motorun kaynak sistemine "bağlanır".

İki arşivde de aynı `sprite.texturec` dosyası varsa motor, dosyayı en yüksek önceliğe sahip bağlamadan yükler.

Arşivin bağlantısını kaldırdığınızda tamamen yüklenmiş kaynaklar serbest bırakılana kadar bellekte kalır. Örneğin [ses akışı](/manuals/sound-streaming/) sırasında motor arşivden veri okumaya devam eder. Bu işlem bitene kadar arşivi bağlı tutun.

Bağlamalar yalnızca geçerli motor oturumu boyunca etkindir. Uygulama, yeniden başlatıldıktan sonra ihtiyaç duyduğu her paket için `liveupdate.add_mount()` işlevini yeniden çağırmalıdır. Bu seçimlerin oturumlar arasında korunması gerekiyorsa paket konumunu, bağlama adını ve önceliğini uygulamanın yönettiği kalıcı verilerde saklayın.

::: sidenote
Bir Zip arşivini veya klasörü bağlamak onu kopyalamaz ya da taşımaz. Bağlanan içerik, bağlama kullanımda olduğu sürece belirtilen konumda kalmalıdır.
:::

## Live Update ile betik yazma

Live Update içeriğini kullanabilmek için verileri indirip oyununuza bağlamanız gerekir.
[Live Update ile nasıl betik yazılacağı hakkında daha fazla bilgiyi burada bulabilirsiniz](/manuals/live-update-scripting).

## Geliştirme sırasında dikkat edilmesi gerekenler

Hata ayıklama
: Oyununuzun dağıtım paketi oluşturulmuş bir sürümünü çalıştırırken bir konsola doğrudan erişiminiz olmaz. Bu durum, hata ayıklamada sorunlara yol açar. Ancak uygulamayı komut satırından veya dağıtım paketindeki yürütülebilir dosyaya doğrudan çift tıklayarak çalıştırabilirsiniz:

  ![Dağıtım paketindeki uygulamayı çalıştırma](images/live-update/run-bundle.png)

  Artık oyun, tüm `print()` ifadelerinin çıktısını gösterecek bir kabuk penceresiyle başlar:

  ![Konsol çıktısı](images/live-update/run-bundle-console.png)

Kaynakların yeniden indirilmesini zorunlu kılma
: Geliştirici, içeriği istediği dosyaya veya klasöre indirebilir; ancak içerik genellikle uygulama yolunun altında bulunur. Uygulama destek klasörünün konumu işletim sistemine bağlıdır. Bu konum `print(sys.get_save_file("", ""))` ile bulunabilir. Yeniden indirmeyi zorunlu kılmak için indirilen paketi ve uygulamanın yönettiği durum verilerindeki ilgili kaydı kaldırın. Silinecek, motor tarafından yönetilen bir bağlama listesi yoktur; bağlamalar yeniden başlatmalar arasında korunmaz.

  ![Yerel depolama](images/live-update/local-storage.png)
