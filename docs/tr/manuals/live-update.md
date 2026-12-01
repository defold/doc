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

1. İçeriğini ayrı yayımlamak istediğiniz koleksiyon vekillerinde **Exclude** kutusunu işaretleyin. Base paketinin de ihtiyaç duyduğu kaynaklar uygulamada kalır.
2. <kbd>Project ▸ Live Update Settings...</kbd> menüsünü açıp **Zip** (varsayılan) veya **Folder** seçin. Dışa aktarma yolunu ayarlar dosyasında belirtin.
3. Paketleme iletişim kutusunda **Publish Live Update content** seçeneğini etkinleştirin. Böylece tek bir harici paket dışa aktarılır. Bob'da aynı paketi `--package liveupdate` ile seçebilirsiniz. Eski yöntemle yayımlanan `liveupdate.game.dmanifest` dağıtım için gerekli kaynak listesini korur. Yalnızca harici pakette bulunan kaynakların kayıtları uygulamanın bildirimine dahil edilmez.

Paketlerin dağıtımını sınamak için uygulamanın dağıtım paketini oluşturup çalıştırın. <kbd>Project ▸ Build</kbd> oyun içeriğini düzenleyicinin derleme çıktısından çalıştırır.

## Android'de Live Update

Live Update içeriğini indirmek ve bağlamak için Play Asset Delivery kullanabilirsiniz. Daha fazla bilgiyi [resmî kılavuzda](https://defold.com/extension-pad/) bulabilirsiniz.

## İçerik doğrulama

Live Update sisteminin başlıca özelliklerinden biri, artık birçok farklı Defold sürümünden gelebilen çok sayıda içerik arşivini kullanabilmenizdir.

`liveupdate.add_mount()` işlevinin varsayılan davranışı, bir bağlama eklerken motor sürümünü kontrol etmektir.
Bu, hem oyunun temel arşivinin hem de Live Update arşivlerinin paketleme seçeneği kullanılarak aynı anda, aynı motor sürümüyle oluşturulması gerektiği anlamına gelir. Bu işlem, istemcinin daha önce indirdiği tüm arşivleri geçersiz kılar ve istemcinin içeriği yeniden indirmesini gerektirir.

Bu davranış bir seçenek bayrağıyla kapatılabilir.
Kapatıldığında, her Live Update arşivinin kullanılmakta olan motorla çalışacağını garanti etmek için içeriği doğrulama sorumluluğu tamamen geliştiriciye aittir.

Uygulamanın paketin bağlı kalıp kalmayacağına karar verebilmesi için her bağlamaya ait üst verileri saklamanızı öneririz. Uygulamanın başlangıç sırasında gereken bağlamaları yeniden eklediği durumlar da dahil olmak üzere, bağlamayı ekledikten sonra bu verileri doğrulayın.
Bunu yapmanın bir yolu, oyunun dağıtım paketi oluşturulduktan sonra zip arşivine ek bir dosya koymaktır. Örneğin, oyunun ihtiyaç duyduğu bilgileri içeren bir `metadata.json` dosyası ekleyin ve ardından bağlama işleminden sonra `sys.load_resource("/metadata.json")` ile bu dosyayı alın. _Her bağlamanın özel verileri için benzersiz bir kaynak yolu kullanın; aksi takdirde kaynak araması en yüksek önceliğe sahip bağlamadaki dosyayı döndürür._

Bunu yapmazsanız içeriğin motorla hiç uyumlu olmadığı ve motorun kapanmak zorunda kaldığı bir durumla karşılaşabilirsiniz.

## Bağlamalar

Live Update sistemi aynı anda birden fazla içerik arşivini kullanabilir.
Her arşiv, bir ad ve öncelik değeriyle motorun kaynak sistemine "bağlanır".

İki arşivde de aynı `sprite.texturec` dosyası varsa motor, dosyayı en yüksek önceliğe sahip bağlamadan yükler.

Motor, bir bağlamadaki herhangi bir kaynağa başvuru tutmaz. Bir kaynak belleğe yüklendikten sonra arşivin bağlaması kaldırılabilir. Kaynak, bellekten kaldırılana kadar bellekte kalır.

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
