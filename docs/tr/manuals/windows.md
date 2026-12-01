---
title: Windows platformu için Defold geliştirme
brief: Bu kılavuz, Windows'ta Defold uygulamalarının nasıl derlenip çalıştırılacağını açıklar
---

# Windows için geliştirme {#windows-development}

Windows platformu için Defold uygulamaları geliştirmek, dikkat edilmesi gereken çok az noktanın bulunduğu basit bir süreçtir.

## Grafik arka uçları {#graphics-backends}

Defold 1.14.2'den itibaren Windows derlemeleri varsayılan olarak DirectX 12 (**DX12**) kullanır. 1.14.1'de varsayılan OpenGL'dir. OpenGL, Vulkan veya DX12 seçmek için [uygulama bildirimindeki](/manuals/app-manifest/#graphics) **Graphics (Windows)** ayarını kullanın. Varsayılan yalnızca DX12 içerir. Bir yedek arka uç eklemek için **OpenGL & DX12** gibi birleşik bir seçenek belirleyin. Yükseltmeden sonra OpenGL kullanmayı sürdürmek için **OpenGL** seçeneğini açıkça seçin. Grafikler başlatılamazsa otomatik seçim mekanizması motora dahil edilmiş başka bir arka ucu deneyebilir. `--graphics-adapter` ile belirli bir arka ucu zorlamak bu geçişi devre dışı bırakır.

Varsayılan DX12 motoru Windows 10 veya üstüyle birlikte DirectX 12'yi destekleyen bir grafik cihazı ve sürücüsü gerektirir. [Motorun çalışma zamanı destek tablosunda](/faq/#q-what-platforms-does-defold-run-on) listelenen daha eski Windows sürümleri için **Graphics (Windows)** ayarında yalnızca **OpenGL** seçeneğini belirleyin ve oyunun dağıtım paketini yeniden oluşturun. Bu sistemlerde yalnızca DX12 içeren varsayılan motor kullanılamaz. Birleşik **OpenGL & DX12** derlemesi, DX12 çalışma zamanını içeren sistemlerde grafik cihazı desteklemiyorsa diğer arka uca geçmek için yararlıdır. DX12 çalışma zamanının bulunmadığı sistemlerde yalnızca OpenGL içeren seçeneği kullanın.

## Proje ayarları {#project-settings}

Windows'a özgü uygulama yapılandırması, *game.project* ayarlar dosyasının [Windows bölümünden](/manuals/project-settings/#windows) yapılır.

## Uygulama simgesi {#application-icon}

Bir Windows oyununda kullanılan uygulama simgesinin .ico biçiminde olması gerekir. [ICOConvert](https://www.icoconverter.com/) veya [AConvert](https://www.aconvert.com/icon/png-to-ico/) gibi bir çevrimiçi araç kullanarak .png dosyasından kolayca .ico dosyası oluşturabilirsiniz. Bir görüntü yükleyin ve en azından şu simge boyutlarını kullanın: 16x16, 24x24, 32x32, 48x48, 256x256.

Kaynak: [Microsoft - Windows uygulama simgesi oluşturma](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### ImageMagick yazılım paketiyle yerel olarak .ico dosyası oluşturma. {#creating-ico-file-locally-using-imagemagick-software-suite}
[ImageMagick](https://www.imagemagick.org/), dijital görüntüleri düzenlemek ve işlemek için kullanılan ücretsiz, açık kaynaklı bir yazılım paketidir.

1. ImageMagick kurun
  * Linux: `apt` kullanarak kurun
```
sudo apt install imagemagick
```
  * Windows: [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows) adresinden indirin:
  * macOS: `brew` kullanarak kurun:
```
brew install imagemagick
```

2. PNG simgenizi hazırlayın.
3. [convert](https://www.imagemagick.org/script/convert.php) aracını kullanarak PNG dosyasını ICO biçimine dönüştürün:
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## Sık sorulan sorular {#faq}
:[Windows FAQ](../shared/windows-faq.md)
