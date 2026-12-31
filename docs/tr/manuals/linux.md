---
title: Linux platformu için Defold ile geliştirme
brief: Bu kılavuz, Linux'ta Defold uygulamalarının nasıl derleneceğini ve çalıştırılacağını açıklar
---

# Linux için geliştirme

Defold, Ubuntu 24.04 LTS ve sonraki sürümleri destekler. Linux düzenleyicisi x86-64 üzerinde çalışır. Oyunları hem x86-64 hem de ARM64 için paketleyebilirsiniz.

## Grafik arka uçları {#graphics-backends}

Defold 1.14.2'den itibaren Linux derlemelerinde varsayılan olarak Vulkan ve yedek olarak OpenGL bulunur. Motor önce Vulkan'ı dener. Vulkan kullanılamıyorsa veya grafikler başlatılamazsa x86-64'te OpenGL'e, ARM64'te OpenGL ES'e geçer. 1.14.1'de varsayılan arka uç x86-64'te OpenGL, ARM64'te OpenGL ES'tir.

[Uygulama bildirimindeki](/manuals/app-manifest/#graphics) **Graphics (Linux)** ayarından **OpenGL & Vulkan**, **Vulkan** veya **OpenGL** seçin. Tek bir arka uç içeren motor, kendisine dahil edilmemiş bir arka uca geçemez. `--graphics-adapter=vulkan` gibi açık bir motor argümanı da otomatik geçişi devre dışı bırakır.

1.14.2'de Vulkan çalışma zamanı dinamik olarak yüklenir. Vulkan yükleyicisinin eksikliği tek başına birleşik motorun yedek OpenGL arka ucuyla başlatılmasını engellemez. Vulkan ile çalışmak için sistemde çalışan bir Vulkan yükleyicisi ve uyumlu bir sürücü bulunması gerekir. Hangi arka ucun seçildiğini ve bir başlatma girişiminin neden başarısız olduğunu görmek için motor günlüğünü inceleyin.

Bu varsayılanlar oyun motoru için geçerlidir. Düzenleyicinin grafik gereksinimleri ayrıdır. Düzenleyici sorunlarını gidermek için aşağıdaki sık sorulan sorulara bakın.

## Sık sorulan sorular
:[Linux FAQ](../shared/linux-faq.md)
