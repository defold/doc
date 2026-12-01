---
title: Defold GUI metin düğümleri
brief: Bu kılavuz, GUI sahnelerine nasıl metin ekleneceğini açıklar.
---

# GUI metin düğümleri {#gui-text-nodes}

Defold, GUI sahnesinde metin işleme (rendering) için özel bir GUI düğümü (GUI node) türünü destekler. Projeye eklenen herhangi bir yazı tipi kaynağı, metin düğümlerini (text node) işlemek için kullanılabilir.

Düzenleyici önizlemesi, motorun yazı tipi işleyicisini kullanarak metin şekillendirmeyi ve sağdan sola yerleşimi destekler. Gerekli yazı tipi ve App Manifest ayarları için [metin yerleşimi desteğine](/manuals/font/#text-layout-support-eg-right-to-left) bakın.

## Metin düğümleri ekleme {#adding-text-nodes}

GUI metin düğümlerinde kullanmak istediğiniz yazı tiplerinin GUI bileşenine (GUI component) eklenmesi gerekir. Bunun için *Fonts* klasörüne sağ tıklayın, üstteki <kbd>GUI</kbd> menüsünü kullanın veya ilgili klavye kısayoluna basın.

![Yazı tipleri](images/gui-text/fonts.png)

Metin düğümlerinin bir dizi özel özelliği vardır:

*Font*
: Oluşturduğunuz her metin düğümünün *Font* özelliği ayarlanmalıdır.

*Text*
: Bu özellik, görüntülenen metni içerir.

*Line Break*
: Metin, düğümün boyutuyla veya etkin yayın ya da eğrinin uzunluğuyla belirlenen kullanılabilir genişliği aşarsa birden fazla satıra bölünmesini sağlar.

*Blend Mode*
: Metnin arka planla nasıl harmanlanacağını belirler. Metin düğümleri **Alpha**, **Add**, **Multiply** ve **Screen** modlarını destekler.

## Vektör yazı tipleri ve renkli emoji {#vector-fonts-and-color-emoji}

[Vektör yazı tipi kurulumunu](/manuals/font/#vector-fonts) izleyin, `.font` kaynağını GUI sahnesinin *Fonts* listesine ekleyin ve metin düğümünde seçin. Yazı tipi kaynağının *Material* özelliğini `/builtins/fonts/font-vector.material` olarak ayarlayın. Görüntülenen boyutu kontrol etmek için düğümün *Font Size* özelliğini kullanın.

Renkli emoji için [COLRv1 yedek yazı tipi ve paketleme kurulumunu](/manuals/font/#color-emoji) da tamamlayın. `text` kimliğine sahip bir metin düğümü oluşturun, *Text* alanını boş bırakın ve GUI sahnesinin `.gui_script` dosyasına şunu ekleyin:

```lua
function init(self)
    local node = gui.get_node("text")
    local text = "Hello 😀 🍎 🚀"
    local font_resource = gui.get_font_resource(gui.get_font(node))
    -- Add the fallback once for this shared font resource.
    font.add_font(font_resource, "/fonts/NotoColorEmoji-Regular.ttf")
    font.prewarm_text(font_resource, text, function(self, request_id, result, err)
        if result then
            gui.set_text(node, text)
        else
            print("Could not prepare GUI text:", err)
        end
    end)
end
```

[`gui.get_font()`](/ref/gui/#gui.get_font), GUI sahnesindeki yazı tipi adını döndürür; [`gui.get_font_resource()`](/ref/gui/#gui.get_font_resource) ise bu adı `font.add_font()` işlevinin kullandığı yazı tipi kaynağına çözümler. Bu kaynağı paylaşan diğer düğümler ve etiketler de yedek yazı tipini alır; bu nedenle onu yalnızca bir kez başlatın. Metin, ön hazırlık başarıyla tamamlandıktan sonra ayarlanır.

## Hizalama {#alignment}

Düğümün dayanak noktasını ayarlayarak metnin hizalama modunu değiştirebilirsiniz.

*Ortalanmış*
: Dayanak noktası `Center`, `North` veya `South` olarak ayarlanırsa metin ortalanır.

*Sola hizalı*
: Dayanak noktası `West` modlarından herhangi birine ayarlanırsa metin sola hizalanır.

*Sağa hizalı*
: Dayanak noktası `East` modlarından herhangi birine ayarlanırsa metin sağa hizalanır.

![Metin hizalaması](images/gui-text/align.png)

## Yay veya eğri üzerinde metin {#text-on-an-arc-or-curve}

Düzenleyicide metin düğümünün **Arc Radius** ve **Arc Angle** özelliklerini ayarlayın ya da özellikleri GUI betiğinden değiştirin:

```lua
local node = gui.get_node("text")
gui.set(node, "arc_radius", 160)
gui.set(node, "arc_angle", 90)
```

Düğümün başlangıç noktası dairenin merkezidir. Metni özel bir yol boyunca bükmek için koordinatları düğümün yerel uzayında vererek [`gui.set_curve(node, knots, options)`](/ref/gui/#gui.set_curve) işlevini çağırın.
Yolu kaldırmak için `gui.set_curve(node, nil)` çağrısı yapın.

Düğüm noktalarının biçimi, satır kaydırma ve yerleşim önceliği hakkında ayrıntılar için [Etiket kılavuzuna](/manuals/label/#text-on-an-arc-or-curve) bakın.

## Çalışma sırasında metin düğümlerini değiştirme {#modifying-text-nodes-in-runtime}

Metin düğümleri, boyut, dayanak noktası, renk ve benzerlerini ayarlayan tüm genel düğüm düzenleme işlevleriyle değiştirilebilir. Yalnızca metin düğümlerine özgü birkaç işlev de vardır:

* Bir metin düğümünün yazı tipini değiştirmek için [`gui.set_font()`](/ref/gui/#gui.set_font) işlevini kullanın.
* Bir metin düğümünün satır kaydırma davranışını değiştirmek için [`gui.set_line_break()`](/ref/gui/#gui.set_line_break) işlevini kullanın.
* Bir metin düğümünün içeriğini değiştirmek için [`gui.set_text()`](/ref/gui/#gui.set_text) işlevini kullanın.

```lua
function on_message(self, message_id, message, sender)
    if message_id == hash("set_score") then
        local s = gui.get_node("score")
        gui.set_text(s, message.score)
    end
end
```
