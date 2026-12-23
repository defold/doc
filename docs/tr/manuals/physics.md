---
title: Defold'da fizik
brief: Defold, 2B ve 3B fizik motorları içerir. Bu motorlar, farklı türdeki çarpışma nesneleri arasındaki Newton fiziği etkileşimlerini simüle etmenizi sağlar.
---

# Fizik

Defold'un fizik motorları, çarpışma nesnelerinin (collision objects) örtüşmelerini algılar ve dinamik nesnelerin yer çekimine, kuvvetlere ve çarpışmalara nasıl tepki verdiğini simüle eder. XY düzlemindeki etkileşimler için 2B fizik, derinliğe de bağlı olan etkileşimler için 3B fizik kullanın.

Defold şu anda aşağıdaki motorları destekler.

- **2B**
  - Box2D v2 (varsayılan)
  - Box2D v3
- **3B**
  - Bullet 3D (varsayılan)
  - [Box3D](#box3d)

Defold düzenleyicisinde `game.project` dosyasını açın ve **Physics** bölümünü bulun. **Type** ayarını **2D** veya **3D** olarak belirleyin.

Dahil edilecek motorları seçmek için uygulama bildirimindeki (app manifest) [Physics 2D](/manuals/app-manifest/#physics-2d) ve [Physics 3D](/manuals/app-manifest/#physics-3d) ayarlarını kullanın. Bir fizik türünü dışarıda bırakmak için ilgili ayarda **None** seçeneğini seçin.

`physics` modülü, çarpışma olaylarını dinleme ve ışın sorguları (ray casts) yapma gibi ortak işlemleri sunar. Fizik dünyalarına ve cisimlerine doğrudan erişmek için Box2D ile `b2d`, Bullet 3D ile `bullet3d` veya Box3D ile `b3d` modülünü kullanın.

Defold'da kullanılan fizik motorlarının temel kavramları şunlardır:

* **Çarpışma nesneleri** - Çarpışma nesnesi, bir oyun nesnesine (game object) fiziksel davranış kazandırmak için kullandığınız bir bileşendir (component). Çarpışma nesnesinin ağırlık, sürtünme ve şekil gibi fiziksel özellikleri vardır. [Çarpışma nesnesi oluşturmayı öğrenin](/manuals/physics-objects).
* **Çarpışma şekilleri (collision shapes)** - Bir çarpışma nesnesi, uzayda kapladığı alanı tanımlamak için birkaç temel şekil veya tek bir karmaşık şekil kullanabilir. [Çarpışma nesnesine şekil eklemeyi öğrenin](/manuals/physics-shapes).
* **Çarpışma grupları (collision groups)** - Tüm çarpışma nesneleri önceden tanımlanmış bir gruba ait olmalıdır ve her çarpışma nesnesi, çarpışabileceği diğer grupların listesini belirtebilir. [Çarpışma gruplarını kullanmayı öğrenin](/manuals/physics-groups).
* **Çarpışma iletileri (collision messages)** - İki çarpışma nesnesi çarpıştığında fizik motoru, bileşenlerin ait olduğu oyun nesnelerine iletiler gönderir. [Çarpışma iletileri hakkında daha fazla bilgi edinin](/manuals/physics-messages)

Çarpışma nesnelerinin yanı sıra, daha yaygın olarak **eklem (joint)** adıyla bilinen çarpışma nesnesi **kısıtları (constraints)** da tanımlayabilirsiniz. Bunlar iki çarpışma nesnesini birbirine bağlamanızı ve nesneleri sınırlayarak veya başka şekillerde kuvvet uygulayarak fizik simülasyonundaki davranışlarını etkilemenizi sağlar. [Eklemler hakkında daha fazla bilgi edinin](/manuals/physics-joints).

Ayrıca **ışın sorgusu** olarak bilinen işlemle fizik dünyasını doğrusal bir ışın boyunca sorgulayabilir ve okuyabilirsiniz. [Işın sorguları hakkında daha fazla bilgi edinin](/manuals/physics-ray-casts).


## Box3D

[Box3D](https://github.com/erincatto/box3d), Bullet ile aynı çarpışma nesnesi bileşenlerini, grupları ve maskeleri, çarpışma iletilerini ve olaylarını ve `physics.raycast()` API'sini kullanır.

### Box3D'yi etkinleştirme {#enable-box3d}

1. Bir [uygulama bildirimi](/manuals/app-manifest) açın veya oluşturun ve **Physics 3D** ayarını **Box3D** olarak belirleyin.
2. `game.project` dosyasında bildirimi **Native Extension → App Manifest** alanına atayın ve **Physics → Type** ayarını **3D** olarak belirleyin.
3. Projeyi Box3D motoruyla çalıştırmak için derleyin veya paketleyin.

Çözücüyü ayarlamak veya arka planda yardımcı iş parçacıklarını etkinleştirmek için [Box3D proje ayarlarına](/manuals/project-settings/#box3d) bakın.

### Bullet'tan geçiş {#switching-from-bullet}

Box3D kutuları, küreleri, kapsülleri, dışbükey zarfları (convex hulls) ve statik üçgen örgülerini (triangle meshes) destekler. Bullet ile üçgen örgüsü kullanan hareketli nesneler için dışbükey bir zarf veya birkaç temel şeklin birleşimini kullanın. Statik örgü şeklinin yerel konum ve dönme değerlerini varsayılan hâliyle bırakın ve şekli oyun nesnesinin dönüşümüyle yerleştirin. [3B çarpışma şekilleri hakkında daha fazla bilgi edinin](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Geçişten sonra temas zamanlamasına, sekmeye veya hareketsiz duran cisimlere bağlı oynanışı yeniden kontrol edin. Çarpışma nesnelerinin özelliklerini veya çözücü ayarlarını yeniden ayarlamanız gerekebilir. Box3D kendi alt adım sayısını kullanır. [`bullet3d.constraint` API'si](/manuals/physics-joints) Bullet'a özgüdür.


## Fizik motoru simülasyonunda kullanılan birimler

Fizik motoru Newton fiziğini simüle eder ve metre, kilogram ve saniye (MKS) birimleriyle iyi çalışacak şekilde tasarlanmıştır. Ayrıca fizik motoru, boyutu 0,1 ile 10 metre arasında olan hareketli nesnelerle iyi çalışacak şekilde ayarlanmıştır (statik nesneler daha büyük olabilir) ve varsayılan olarak 1 birimi (pikseli) 1 metre olarak kabul eder. Piksel ile metre arasındaki bu dönüşüm, simülasyon düzeyinde kullanışlıdır, ancak oyun oluşturma açısından pek yararlı değildir. Varsayılan ayarlarla, 200 piksel boyutundaki bir çarpışma şekli 200 metre boyutunda kabul edilir. Bu değer, en azından hareketli bir nesne için, önerilen aralığın oldukça dışındadır.

Genel olarak fizik simülasyonunun, bir oyundaki nesnelerin tipik boyutlarıyla iyi çalışabilmesi için ölçeklendirilmesi gerekir. Fizik simülasyonunun ölçeği, *game.project* dosyasındaki [fizik ölçeği ayarı](/manuals/project-settings/#physics) aracılığıyla değiştirilebilir. Örneğin bu değeri 0.02 olarak ayarlamak, 200 pikselin 4 metre olarak kabul edilmesi anlamına gelir. Ölçekteki değişikliğe uyum sağlamak için yerçekiminin de (yine *game.project* dosyasında değiştirilir) artırılması gerektiğini unutmayın.


## Fizik güncellemeleri {#physics-updates}

Kararlı bir simülasyon sağlamak için fizik motorunu, kare hızına bağlı ve düzensiz olabilecek aralıklarla güncellemek yerine düzenli aralıklarla güncellemeniz önerilir. *game.project* dosyasının Physics bölümündeki [Use Fixed Timestep ayarını](/manuals/project-settings/#physics) işaretleyerek fizik için sabit aralıklı güncelleme kullanabilirsiniz. Güncelleme sıklığı, *game.project* dosyasının Engine bölümündeki [Fixed Update Frequency ayarı](/manuals/project-settings/#engine) ile denetlenir. Fizik için sabit zaman adımı kullanırken, oyununuzdaki çarpışma nesneleriyle etkileşim kurmak, örneğin onlara kuvvet uygulamak için `fixed_update(self, dt)` yaşam döngüsü işlevini kullanmanız da önerilir.


### Box2D'de yardımcı iş parçacıkları {#box2d-worker-threads}

App Manifest içinde **Box2D Version 3** seçiliyken *game.project* dosyasındaki **Box2D → Worker Count** ayarıyla fizik hesaplamalarını işlemci çekirdeklerine dağıtabilirsiniz.

```ini
[box2d]
worker_count = 3
```
Yardımcı iş parçacığı sayısı varsayılan olarak `0`'dır. Bu durumda Defold, fizik hesaplamalarını çağrıyı yapan iş parçacığında yürütür. 1 ile 31 arasında bir değer girerseniz Defold, her fizik dünyası için bu sayıda yardımcı iş parçacığını arka planda başlatır. Ana iş parçacığı da hesaplamalara katılır. Böylece en üst düzeydeki her koleksiyonun kendi fizik dünyası ve iş parçacığı havuzu olur. Bu ayar, eski Box2D uygulamasında veya Bullet'ta yardımcı iş parçacıklarını etkinleştirmez.

Defold, oyun mantığını yürütmeye devam etmeden önce her fizik adımını tamamlar. Betikler, dönüşüm güncellemeleri ve olayların iletimi ana iş parçacığında kalır.
Yardımcı iş parçacıklarını etkinleştirmek, fizik güncellemelerinin sıklığını veya eşzamanlı sorguların davranışını değiştirmez. Tek bir karede birden çok sabit fizik adımı gerekiyorsa Defold, her adım biter bitmez ve bir sonraki adım başlamadan önce o adımın fizik olaylarını topluca iletir.
[`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener) ile bir dinleyici ayarlarsanız Defold olay grubunu Lua'ya iletmeden önce yardımcı iş parçacıkları temas verilerini de arka planda toplayabilir.

Yardımcı iş parçacıkları şu anda Windows, Linux, macOS, Android ve iOS'un iş parçacığı desteği olan derlemelerinde işletim sisteminin zamanlayıcısını kullanır. Desteklenmeyen hedeflerde motor, günlüğe bir uyarı yazar ve hesaplamaları çağrıyı yapan iş parçacığında yürütür. Oyununuzun profilini yardımcı iş parçacıkları hem açıkken hem de kapalıyken çıkarın. Oyunda yalnızca birkaç fizik nesnesi varsa bu iş parçacıklarını yönetmek ve zamanlamak için harcanan ek süre oyunu yavaşlatabilir.


## Dikkat edilmesi gerekenler ve yaygın sorunlar

Koleksiyon vekilleri
: Koleksiyon vekilleri (collection proxies) aracılığıyla motora birden fazla en üst düzey koleksiyon (collection) veya *oyun dünyası (game world)* yüklemek mümkündür. Bunu yaparken her en üst düzey koleksiyonun ayrı bir fizik dünyası olduğunu bilmek önemlidir. Fizik etkileşimleri ([çarpışmalar, tetikleyiciler](/manuals/physics-messages) ve [ışın sorguları](/manuals/physics-ray-casts)) yalnızca aynı dünyaya ait nesneler arasında gerçekleşir. Dolayısıyla, iki dünyadaki çarpışma nesneleri görsel olarak tam üst üste dursa bile aralarında herhangi bir fizik etkileşimi gerçekleşemez.

Çarpışmaların algılanmaması
: Çarpışmaların düzgün işlenmemesi veya algılanmamasıyla ilgili sorun yaşıyorsanız [Hata ayıklama kılavuzundaki fizik hatalarını ayıklama bölümünü](/manuals/debugging-game-logic/#debugging-problems-with-physics) mutlaka okuyun.
