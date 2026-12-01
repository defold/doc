---
title: Defold'da 3B model animasyonu kılavuzu
brief: Bu kılavuz, Defold'da 3B model animasyonlarının nasıl kullanılacağını açıklar.
---

# 3B model animasyonu

Model bileşenleri (model components), glTF dosyalarından içe aktarılan iskelet animasyonlarını (skeletal animations) ve biçim hedefi animasyonlarını (morph target animations) oynatabilir. İskelet animasyonu, modelin köşelerini deforme etmek için modelin kemiklerini kullanır. Şekil harmanlama animasyonu (blend shape animation) olarak da bilinen biçim hedefi animasyonu, alternatif köşe konumlarının ağırlıklarına animasyon uygulayarak modelin şeklini değiştirir.

Animasyon için 3B verilerin bir modele nasıl içe aktarılacağı hakkında ayrıntılı bilgi için [Model belgelerine](/manuals/model) bakın.

  ![Blender animasyonu](images/animation/blender_animation.png)
  ![Sallanma döngüsü](images/animation/suzanne.gif)


## Animasyonları oynatma

Modeller [`model.play_anim()`](/ref/model#model.play_anim) işleviyle canlandırılır. Katman seçeneği belirtilmezse animasyon temel katmanda oynatılır:

```lua
function init(self)
    -- Start the "wiggle" animation back and forth on #model
    model.play_anim("#model", "wiggle", go.PLAYBACK_LOOP_PINGPONG)
end
```

::: important
Defold şu anda yalnızca önceden hesaplanıp kaydedilmiş (baked) iskelet animasyonlarını destekler. İskelet animasyonlarında konum, dönme ve ölçek için ayrı anahtarlar yerine, her anahtar karede animasyon uygulanan her kemik için bir matris bulunması gerekir.

Animasyonlarda ayrıca doğrusal ara değerleme (interpolation) uygulanır. Daha gelişmiş eğri ara değerlemesi kullanıyorsanız animasyonların dışa aktarma aracı tarafından önceden hesaplanıp kaydedilmesi gerekir.
:::

### Biçim hedefleri {#morph-targets}

Biçim hedefleri (morph targets), aynı örgünün (mesh) alternatif şekilleridir. Her hedef konum, normal ve teğet farklarını saklar ve her hedefin, o şeklin ne ölçüde uygulanacağını denetleyen bir harmanlama ağırlığı vardır. Ağırlığın `0` olması hedefin hiçbir etkisinin olmadığı anlamına gelirken, `1` olması hedef şeklin tamamını uygular. Gölgelendirici ve varlık buna uygun hazırlanmışsa bu aralığın dışındaki değerler de abartılı efektler için yararlı olabilir.

Defold, biçim hedeflerini ve başlangıçtaki biçim hedefi ağırlıklarını glTF model verilerinden içe aktarır. Biçim hedefi ağırlıklarına animasyon uygulayan glTF animasyonları, modelin animasyon kümesine içe aktarılır ve tıpkı iskelet animasyonları gibi [`model.play_anim()`](/ref/model#model.play_anim) ile oynatılabilir:

```lua
function init(self)
    model.play_anim("#model", "smile", go.PLAYBACK_LOOP_FORWARD)
end
```

Biçim hedefi (morph target) verileri tek başına veya iskelet animasyonuyla birlikte kullanılabilir. Biçim hedeflerinin ağırlıkları temel katmanda canlandırılır. [Ek animasyon katmanları](#playing-multiple-animations) yalnızca iskeleti etkiler ve biçim hedefi ağırlık izlerini yok sayar. Bu nedenle ek katmanlarda ayrı biçim hedefi klipleri oynatılamaz. Temel katmanda bir biçim hedefi klibi oynarken ek katmanlarda iskelet animasyonu klipleri oynatabilirsiniz. Modelde animasyon verileri bulunuyor ancak iskelet bulunmuyorsa yalnızca biçim hedefi animasyonu verileri kullanılır ve ek katmanlar kullanılamaz.

Yine de iskelet animasyonu oynatmayı başka kaynaklardan gelen biçim hedefi değişiklikleriyle birleştirebilirsiniz; örneğin `model.set_blend_weights()` ile betikten biçim hedefi ağırlıklarını ayarlayabilirsiniz.

Biçim hedefi ağırlıklarını betikten okuyabilir ve geçersiz kılabilirsiniz. [`model.get_blend_weights()`](/ref/model#model.get_blend_weights), modelde biçim hedefleri bulunan ilk örgünün o anki ağırlıklarını döndürür. [`model.set_blend_weights()`](/ref/model#model.set_blend_weights), modelde biçimi değiştirilen her örgüye betikten geçersiz kılma uygular:

```lua
function init(self)
    local weights = model.get_blend_weights("#model")
    weights[1] = 0.75
    weights[2] = 0.25
    model.set_blend_weights("#model", weights)
end
```

Ağırlık tablosu, örgüdeki biçim hedefleriyle aynı sırada, birden başlayan Lua indekslerini kullanır. Fazladan değerler yok sayılır; tablonun içerdiğinden daha fazla biçim hedefi olan örgülerde eksik değerler sıfır kabul edilir. Betikle geçersiz kılma işlemi, kaldırılana kadar her karede animasyondan sonra uygulanır:

```lua
model.set_blend_weights("#model")     -- clear the override
model.set_blend_weights("#model", nil) -- also clears the override
```

### Gölgelendirici desteği

Biçim hedeflerini işleyerek (rendering) görüntü oluşturmak için model materyalinin köşe gölgelendiricisinin (vertex shader), oluşturulan `morph_targets` dokusundan örnekleme yapması ve ağırlıklandırılmış farkları köşe verilerine uygulaması gerekir. Biçim hedefi dokusu, her biçim hedefinin üç dizi katmanı kullandığı bir 2B dizi dokusudur: konum farkı, normal farkı ve teğet farkı.

Motor, o anki biçim hedefi ağırlıklarını köşe gölgelendiricisine `morph_targets_weights` adlı bir uniform aracılığıyla sağlar. Her `vec4` dört ağırlık saklar, dolayısıyla `morph_targets_weights[2]` sekiz biçim hedefi için yer içerir.

Aşağıdaki örnek, örnekli çizim kullanılmayan (non-instanced) bir model materyali için köşe gölgelendiricisinin ilgili bölümlerini gösterir:

```glsl
#version 140

in highp vec4 position;
in mediump vec2 texcoord0;
in mediump vec3 normal;
in mediump vec4 tangent;

out mediump vec2 var_texcoord0;
out mediump vec3 var_normal;
out mediump vec4 var_tangent;

uniform vs_uniforms
{
    mediump mat4 mtx_worldview;
    mediump mat4 mtx_proj;
    mediump mat4 mtx_normal;
    // Each vec4 stores four blend weights. Use morph_targets_weights[1]
    // for up to 4 morph targets, [2] for up to 8, [3] for up to 12, etc.
    mediump vec4 morph_targets_weights[2];
};

uniform sampler2DArray morph_targets;

vec2 get_morph_uv(int vertex_index, int width, int height)
{
    int x = vertex_index % width;
    int y = vertex_index / width;
    return vec2(
        (float(x) + 0.5) / float(width),
        (float(y) + 0.5) / float(height)
    );
}

void apply_morph_target(vec2 uv, float weight, int target,
    inout vec3 position_delta, inout vec3 normal_delta, inout vec3 tangent_delta)
{
    if (weight == 0.0) {
        return;
    }

    int position_layer = target * 3 + 0;
    int normal_layer = target * 3 + 1;
    int tangent_layer = target * 3 + 2;

    position_delta += weight * texture(morph_targets, vec3(uv, position_layer)).xyz;
    normal_delta += weight * texture(morph_targets, vec3(uv, normal_layer)).xyz;
    tangent_delta += weight * texture(morph_targets, vec3(uv, tangent_layer)).xyz;
}

void get_morph_target_data(int vertex_index,
    out vec3 position_delta, out vec3 normal_delta, out vec3 tangent_delta)
{
    position_delta = vec3(0.0);
    normal_delta = vec3(0.0);
    tangent_delta = vec3(0.0);

#ifndef EDITOR
    ivec3 texture_size = textureSize(morph_targets, 0);
    vec2 uv = get_morph_uv(vertex_index, texture_size.x, texture_size.y);

    apply_morph_target(uv, morph_targets_weights[0].x, 0, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].y, 1, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].z, 2, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[0].w, 3, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].x, 4, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].y, 5, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].z, 6, position_delta, normal_delta, tangent_delta);
    apply_morph_target(uv, morph_targets_weights[1].w, 7, position_delta, normal_delta, tangent_delta);
#endif
}

void main()
{
    vec3 position_delta;
    vec3 normal_delta;
    vec3 tangent_delta;
    get_morph_target_data(gl_VertexIndex, position_delta, normal_delta, tangent_delta);

    vec3 morphed_position = position.xyz + position_delta;
    vec3 morphed_normal = normalize(normal + normal_delta);
    vec3 morphed_tangent = normalize(tangent.xyz + tangent_delta);

    var_texcoord0 = texcoord0;
    var_normal = normalize((mtx_normal * vec4(morphed_normal, 0.0)).xyz);
    var_tangent = vec4(normalize((mtx_normal * vec4(morphed_tangent, 0.0)).xyz), tangent.w);

    gl_Position = mtx_proj * mtx_worldview * vec4(morphed_position, 1.0);
}
```

Düzenleyicide model animasyonu önizlemesi henüz bulunmadığından, oluşturulan biçim hedefi dokusu verileri yalnızca çalışma sırasında kullanılabilir; bu nedenle `#ifndef EDITOR` sarmalayıcısı gereklidir. Örgüde daha fazla biçim hedefi varsa `morph_targets_weights` dizisinin boyutunu artırın ve daha fazla `apply_morph_target()` çağrısı ekleyin.

::: important
Yukarıdaki gölgelendirici örneği `textureSize()` kullanır ve OpenGL ES 2.0 üzerinde çalışmaz.
:::

### Kemik hiyerarşisi

Model iskeletindeki kemikler, motor içinde oyun nesneleri (game objects) olarak temsil edilir.

Kemiğe ait oyun nesnesi örneğinin kimliğini çalışma sırasında alabilirsiniz. [`model.get_go()`](/ref/model#model.get_go) işlevi, belirtilen kemiğin oyun nesnesinin kimliğini döndürür.

```lua
-- Get the middle bone go of our wiggler model
local bone_go = model.get_go("#wiggler", "Bone_002")

-- Now do something useful with the game object...
```

### İmleç animasyonu

Bir model animasyonunu ilerletmek için `model.play_anim()` kullanmanın yanı sıra, *Model* bileşenlerinin sunduğu `cursor` özelliğini `go.animate()` ile değiştirebilirsiniz ([özellik animasyonları](/manuals/property-animation) hakkında daha fazla bilgi):

```lua
-- Set the animation on #model but don't start it
model.play_anim("#model", "wiggle", go.PLAYBACK_NONE)
-- Set the cursor to the beginning of the animation
go.set("#model", "cursor", 0)
-- Tween the cursor between 0 and 1 pingpong with in-out quad easing.
go.animate("#model", "cursor", go.PLAYBACK_LOOP_PINGPONG, 1, go.EASING_INOUTQUAD, 3)
```

## Birden fazla animasyonu oynatma {#playing-multiple-animations}

Animasyon katmanları bir modelin aynı anda birden fazla iskelet animasyonu oynatmasını sağlar. Örneğin bir karakter temel katmanda koşarken gövdenin üst bölümünü etkileyen başka bir katmanda el sallayabilir. Her katmanın kendi animasyonu, oynatma imleci, oynatma hızı ve tamamlanma geri çağırımı vardır.

[`model.animation_layer()`](/ref/model#model.animation_layer) ile bir katman tanımı oluşturun ve bu tanımın sayısal tanıtıcısını `model.play_anim()` işlevine `layer` seçeneğiyle iletin. Tanımın oluşturulması oynatmayı başlatmaz veya katmanı bir modele bağlamaz.

Aşağıdaki örnekte modelin animasyon kümesinde `run` ve `wave` animasyonlarının, iskeletinde de `spine` adlı bir kemiğin bulunduğu varsayılmıştır. Bu adları kendi varlıklarınızdaki adlarla değiştirin:

```lua
local function wave_done(self, message_id, message, sender)
    if message.layer == hash("upper_body") then
        -- Reveal the running animation beneath the upper-body layer.
        model.cancel("#model", { layer = self.upper_body })
    end
end

function init(self)
    self.upper_body = model.animation_layer("upper_body", {
        order = 1,
        weight = 1,
        bones = { "spine" }
    })

    -- Run on the base layer.
    model.play_anim("#model", "run", go.PLAYBACK_LOOP_FORWARD)

    -- Wave with the spine and its descendants while the legs keep running.
    model.play_anim("#model", "wave", go.PLAYBACK_ONCE_FORWARD, {
        layer = self.upper_body,
        blend_duration = 0.15
    }, wave_done)
end

function final(self)
    model.destroy_animation_layer(self.upper_body)
end
```

### Katman tanımları ve kemik maskeleri {#layer-definitions-and-bone-masks}

Katman adı bir dize veya karma değeri olabilir. `model.animation_layer()` işlevine verilen seçenekler katmanın pozu nasıl etkileyeceğini belirler:

| Seçenek | Açıklama |
|---|---|
| `order` | Zorunlu, pozitif bir tam sayı. Önce temel katman, ardından artan sırayla ek katmanlar değerlendirilir. |
| `weight` | `0` ile `1` arasındaki etki ağırlığıdır. Varsayılanı `1` değeridir. Ağırlık `0` olduğunda poz değişmez ancak animasyon yine oynatılır ve tamamlanır. |
| `bones` | Kemik adlarını dize veya karma değeri olarak içeren, isteğe bağlı bir dizi. Belirtilen kemiklerin her biri ve tüm alt kemikleri dahil edilir. Tüm kemikleri etkilemek için bu seçeneği atlayın veya boş bir dizi kullanın. |

Belirli bir modele bağlanan katmanların hem adları hem de sıra numaraları birbirinden farklı olmalıdır. Belirttiğiniz kemik adları modelin iskeletinde bulunmalıdır. Aynı tanıtıcıyla başka bir animasyon oynatmak, o katmanda oynayan animasyonu değiştirir. Adı veya sırası çakışan farklı bir tanım oluşturup aynı modelde oynatmaya çalışırsanız hata alırsınız.

Kemik maskesi kemiklerin yerel dönüşümlerini seçer. Üst kemikler başka bir katmanda canlandırılsa bile seçili kemik onların hareketini devralır. Maskedeki bir kanal katmanın animasyonunda yer almıyorsa iskeletin dinlenme pozundaki dönüşümleri kullanılır.

Her katman kendi pozunu altındaki katmanların sonucuyla harmanlar. Katmanın ağırlığı `1` ise seçili kemiklerin pozunu tamamen geçersiz kılar. Daha küçük bir ağırlık alttaki poz ile katmanın pozu arasında harmanlama yapar. Farklı katmanlardaki ağırlıklar birlikte normalleştirilmez ve katmanların animasyon ofsetleri toplanmaz. Maskeler örtüştüğünde daha sonra değerlendirilen katmanlar önceki katmanların etkisini geçersiz kılabilir.

Tanımlar değiştirilemez. Katmanı oluşturduktan sonra seçenek tablosunu değiştirmek katmanı etkilemez. Aynı tanıtıcıyı birden fazla modelde kullanabilirsiniz. Seçili kemik adları her modelde bulunuyorsa iskeletler farklı da olabilir. Her model kendi oynatma durumunu bağımsız tutar. Bir modelde katmanı oynatmak, imlecini değiştirmek veya katmanı iptal etmek diğer modelleri etkilemez. Paylaşılan tanımları, tanıtıcılarını kullanan tüm kodun işi bitene kadar serbest bırakmayın.

### Harmanlama ve tamamlanma {#blending-and-completion}

Katmanda ilk kez oynatma başladığında `blend_duration`, etkisini sıfırdan yapılandırılmış ağırlığa kademeli olarak çıkarır. Aynı katmanda başka bir animasyon oynatırsanız `blend_duration` o katmandaki klipler arasında geçiş sağlar. Klip değiştiğinde katmanın başlangıçtaki kademeli geçişi yeniden başlamaz. Temel animasyon ve diğer katmanlar bağımsız olarak oynamaya devam eder.

`layer` seçeneği olmadan animasyon oynatmak yalnızca temel animasyonu değiştirir. Ek katmanlar kaldırılmaz.

Bir kez oynatılan bir animasyon tamamlandığında katman, o katmanda başka bir animasyon oynatana veya katmanı iptal edene kadar son pozunu korur. Tamamlanma katmanı otomatik olarak kaldırmaz. Yukarıdaki örnek, koşma animasyonunun yeniden görünmesi için el sallama katmanını tamamlanma geri çağırımında iptal eder. Tamamlanma iletisindeki alanlar için [Tamamlanma geri çağırımları](#completion-callbacks) bölümüne bakın.

### Katmanın oynatma durumunu okuma ve değiştirme {#reading-and-changing-layer-playback}

`go.get()` ve `go.set()` seçeneklerinde katman **adının karma değerini** kullanın:

```lua
local options = { key = hash("upper_body") }
local animation = go.get("#model", "animation", options)
local cursor = go.get("#model", "cursor", options)
local playback_rate = go.get("#model", "playback_rate", options)

go.set("#model", "cursor", 0.5, options)
go.set("#model", "playback_rate", 0.5, options)
```

`animation` salt okunurdur. `cursor` değeri `0` ile `1` arasına normalleştirilir. `playback_rate` bir hız çarpanıdır ve negatif bir değer verildiğinde `0` ile sınırlandırılır. Bu özellikler paylaşılan katman tanımını değil, hedef modeldeki oynatmayı tanımlar. Klipler arası geçiş sırasında başlayacak olan animasyona erişirler.

Temel animasyona erişmek için seçenekleri atlayın. Özelliklere erişirken katman adı, `model.play_anim()` ve `model.cancel()` çağrılarında ise sayısal tanıtıcı kullanılır. Tanıtıcı bir özellik anahtarı olarak kullanılamaz. Özelliklerine erişmeden önce katmanın hedef modele bağlanmış olması gerekir. Bilinmeyen veya iptal edilmiş bir katmana erişmek hata üretir.

### Katmanları iptal etme ve yok etme {#cancelling-and-destroying-layers}

Tek bir katmanı tanıtıcısıyla iptal edin:

```lua
model.cancel("#model", { layer = self.upper_body })
```

Bir sonraki poz güncellemesinde katmanın etkisi kalkar, temel katman ve kalan katmanlar görünür hâle gelir. Katmanın tamamlanma geri çağırımı çalıştırılmaz. Tanıtıcı geçerliliğini korur ve katmanı yeniden oynatmak için kullanılabilir. Modele bağlı olmayan geçerli bir katmanı iptal etmenin etkisi yoktur.

Bir modeldeki tüm animasyonları iptal etmek, temel pozu dondurmak ve tüm ek katmanları kaldırmak için katman belirtmeden `model.cancel("#model")` çağrısı yapın.

Bir tanıma artık ihtiyacınız kalmadığında [`model.destroy_animation_layer()`](/ref/model#model.destroy_animation_layer) ile onu serbest bırakın. Etkisini bir sonraki poz güncellemesinde kaldırmak istiyorsanız tanıtıcıyı yok etmeden önce katmanı iptal edin:

```lua
model.cancel("#model", { layer = self.upper_body })
model.destroy_animation_layer(self.upper_body)
self.upper_body = nil
```

Tanıtıcı yok edildiğinde geçersiz olur ve sonraki oynatma, iptal veya yok etme çağrılarında kullanılamaz. Bu işlem modellerde devam eden oynatmayı durdurmaz. Katman modele bağlı kaldığı sürece, tamamlanmış bir animasyonun son pozunu korurken bile model tanımı saklar. Katman bağlıyken özelliklerine adla erişebilirsiniz. Tanıtıcıyı yok ettikten sonra bu katmanları, katman belirtmeden `model.cancel()` çağrısı yaparak veya ilgili modeli yok ederek ya da yeniden yükleyerek kaldırabilirsiniz.

Sayısal tanıtıcıyı silmek veya Lua'nın çöp toplayıcısını çalıştırmak tanımı serbest bırakmaz. İlk örneğin `final()` işlevinde olduğu gibi tanımı açıkça yok edin. Açıkça yok edilmeyen tanımlar, ait oldukları betik bağlamı sonlandırıldığında serbest bırakılır.

## Tamamlanma geri çağırımları {#completion-callbacks}

`model.play_anim()` işlevi son argüman olarak isteğe bağlı bir Lua geri çağırımı alır. Bu geri çağırım, bir kez oynatılan animasyon tamamlandığında çalışır. Döngüsel animasyonlar geri çağırımı çalıştırmaz. Animasyonu `model.cancel()` ile iptal etmek veya aynı katmanda başka bir animasyonla değiştirmek de önceki geri çağırımı çalıştırmaz. Tamamlanan animasyonun ardından bir olayı tetiklemek veya başka bir animasyona geçmek için geri çağırımı kullanabilirsiniz.

```lua
local function wiggle_done(self, message_id, message, sender)
    -- Done animating
end

function init(self)
    model.play_anim("#model", "wiggle", go.PLAYBACK_ONCE_FORWARD, nil, wiggle_done)
end
```

Geri çağırım, `animation_id` ve `playback` alanlarını içeren bir [`model_animation_done`](/ref/model#model_animation_done) iletisi alır. Ek katmanlarda `message.layer`, katman adının karma değerini içerir. Böylece farklı katmanlarda oynatılan aynı klibi ayırt edebilirsiniz. Temel animasyonda `message.layer` alanı bulunmaz (`nil`).

Geri çağırım belirtmezseniz ileti animasyonu başlatan betiğe gönderilir ve `on_message()` içinde işlenebilir:

```lua
function on_message(self, message_id, message, sender)
    if message_id == hash("model_animation_done") then
        if message.layer == hash("upper_body") then
            -- A once-mode animation finished on the upper-body layer.
        elseif message.layer == nil then
            -- A once-mode animation finished on the base layer.
        end
    end
end
```

## Oynatma modları

Animasyonlar bir kez veya döngüde oynatılabilir. Animasyonun nasıl oynatılacağını oynatma modu belirler:

* `go.PLAYBACK_NONE`
* `go.PLAYBACK_ONCE_FORWARD`
* `go.PLAYBACK_ONCE_BACKWARD`
* `go.PLAYBACK_ONCE_PINGPONG`
* `go.PLAYBACK_LOOP_FORWARD`
* `go.PLAYBACK_LOOP_BACKWARD`
* `go.PLAYBACK_LOOP_PINGPONG`
