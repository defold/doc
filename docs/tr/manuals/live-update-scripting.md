---
title: Live Update içeriğini betiklerle kullanma
brief: İçeriğini yüklemeden önce paketleri Live Update API'siyle indirin ve bağlayın.
---

# Live Update'i betiklerle kullanma

::: sidenote
Adlandırılmış paketler oluşturmak için [arşiv bildirimlerini](/manuals/archive-manifest/) kullanın. Buradaki indirme ve bağlama işlemleri hem arşiv bildirimlerini hem de eski Live Update ayarlarını destekler. İçeriği yüklemeden önce gerekli tüm paketleri indirip bağlayın.
:::

Temel bağlama (mount) iş akışında `liveupdate.add_mount()`, `liveupdate.remove_mount()` ve `liveupdate.get_mounts()` kullanılır. Kullanılabilir tüm işlevler için [`liveupdate` API başvuru belgelerinin tamamına](/ref/liveupdate/) bakın.

Kodun, derleme bildirimi (build manifest) dışarıda bırakılmış Live Update içeriği bekleyen bir dağıtım paketini ayırt etmesi gerektiğinde `liveupdate.is_built_with_excluded_files()` kullanın:

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

Bu işlev yalnızca derleme bildiriminin üst verilerini bildirir. Bir arşivin şu anda bağlı olduğu veya belirli bir kaynağın (resource) kullanılabilir olduğu anlamına gelmez. Etkin bağlama kayıtlarını incelemek için `liveupdate.get_mounts()`, bir koleksiyon vekilinin (collection proxy) bildirimde kayıtlı kaynak karma değerlerini (hash) incelemek için [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) kullanın.

`zip:` URI'si kullanarak eksiksiz bir ZIP arşivi indirip bağlayın. [Arşiv bildirimiyle](/manuals/archive-manifest/) oluşturulan içerik için bölümün ve bağımlılıklarının hangi paketlerde olduğunu takip edin. Bölümü yüklemeden önce tüm bu paketleri bağlayın.

<a id="bağlama-kayıtlarını-alma"></a>

## Bağlama kayıtlarını alma {#get-mounts}

`liveupdate.get_mounts()`, geçerli oturumda etkin olan bağlama kayıtlarını döndürür. Her kayıtta bir `uri` dizesi, sayısal bir `priority` değeri ve bir `name` karma değeri bulunur. Liste ayrıca motorun öncelikleri sıfırın altında olan ve kaldırılamayan temel bağlama kayıtlarını da içerir.

Motor, yeniden başlatıldıktan sonra bağlamaları geri yüklemez. Uygulamanın daha sonraki bir oturumda önceden indirilmiş içeriğe ihtiyacı varsa paketin URI değerini, adını ve önceliğini kendi kayıt verilerinde kalıcı olarak saklaması ve başlangıçta `liveupdate.add_mount()` işlevini yeniden çağırması gerekir.

Her paketin sürüm dosyasını bulmak için `mount.name` karma değerini tablo anahtarı olarak kullanın. Sürüm numarasını JSON dosyasına `{"version": 2}` örneğindeki gibi bir sayı olarak yazın.

Paketi bağladıktan sonra, içeriğini yüklemeden önce `remove_old_mounts()` işlevini çağırın. Bu örnek yalnızca `version_resources` tablosunda listelenen paketleri denetler. Sürüm numarası eksikse, geçersizse veya gereken en düşük sürümden küçükse paketin bağlantısını kaldırır. Özel `game.minimum_lu_version` ayarını belirtmezseniz örnek, en düşük sürüm olarak `1` değerini kullanır.

```lua
local function has_compatible_version(path, minimum)
	local data = sys.load_resource(path)
	if not data then
		return false
	end

	local ok, metadata = pcall(json.decode, data)
	return ok and type(metadata) == "table"
		and type(metadata.version) == "number" and metadata.version >= minimum
end

local function remove_old_mounts()
	local minimum = sys.get_config_int("game.minimum_lu_version", 1)
	local version_resources = {
		[hash("liveupdate")] = "/pack/version.json",
		[hash("level-pack")] = "/version_level_pack.json",
		[hash("season-pack")] = "/version_season_pack.json",
	}

	for _, mount in ipairs(liveupdate.get_mounts()) do
		local path = version_resources[mount.name]
		if mount.priority >= 0 and path and not has_compatible_version(path, minimum) then
			liveupdate.remove_mount(mount.name)
		end
	end
end
```

Farklı paketler için benzersiz üst veri yolları kullanın. Kaynak arama işlemi bağlama önceliğine göre yapıldığından, aynı yolun birden fazla pakette kullanılması en yüksek öncelikli bağlamadaki kopyanın okunmasına neden olur.

## Dışarıda bırakılan koleksiyon vekillerini betiklerle kullanma

Paketleme dışında bırakılmış bir koleksiyon vekili, önemli bir farkla normal bir koleksiyon vekili gibi çalışır. Dağıtım paketinin depolama alanında bulunmayan kaynakları varken ona `load` iletisi göndermek, yüklemenin başarısız olmasına neden olur.

Arşiv tabanlı iş akışında, genellikle bir vekilin hangi arşive veya arşivlere ihtiyaç duyduğunu önceden belirler ve bunları vekili yüklemeden önce bağlarsınız. Dışarıda bırakıldığını bildiğiniz bir vekilin bildirimde kayıtlı kaynak karma değerlerini incelemek için `collectionproxy.get_resources()` kullanın.

Bir paket bağlandıktan sonra, dışarıda bırakılmış ve yüklü olmayan bir vekil `collectionproxy.set_collection()` ile derlenmiş farklı bir koleksiyona (collection) da yönlendirilebilir. Kısıtlamalar ve yükleme sırası için [Dışarıda bırakılan bir vekilin koleksiyonunu değiştirme](/manuals/collection-proxy/#changing-an-excluded-proxys-collection) bölümüne bakın.

Eski **Exclude** iş akışında, yalnızca harici pakette bulunan kaynakların kayıtları uygulamayla birlikte dağıtılan ana bildirimde yer almaz. `collectionproxy.get_resources()` bildirimin bağımlılık üst verilerini okur. Başvurulan kaynaklara ait verilerin tümünün erişilebilir olduğunu doğrulamaz:

* Vekilin dışarıda bırakılan kayıtlarını içeren bir paket bildirimi bağlanmadan önce, `collectionproxy.get_resources("#proxy")` boş bir `{}` tablosu döndürür.
* İlgili paket bağlandıktan sonra, o vekilin kaynak karma değerlerini içeren boş olmayan bir tablo döndürür. Örneğin:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

Bu örnekte betik, `#level1` koleksiyon vekilini kullanarak tek bir bölüm yükler. [Arşiv bildiriminde](/manuals/archive-manifest/) bölümü ve `/pack/version.json` dosyasını yalnızca `liveupdate` paketine ekleyin. Örneğin dosyaya `{"version": 2}` yazın ve `game.minimum_lu_version` değerini `2` olarak ayarlayın. `liveupdate.zip` dosyasını sunucuya yükleyin ve `game.http_url` ayarına dizinin URL'sini sonuna eğik çizgi eklemeden yazın.

Betik, bölümü yüklemeden önce paketin sürümünü denetler. Önbellekteki ZIP arşivi denetimden geçemezse betik arşivi yalnızca bir kez daha indirir ve indirdiği kopyanın sürümünü de denetler. Bölüm yüklenirken veya zaten yüklenmişse aynı bölümü yüklemeye yönelik yeni istekleri yok sayar. Başka bir betik bu ZIP arşivini zaten bağlamışsa veya aynı bağlama adını kullanıyorsa örnekteki betik ne bağlama kaydını ne de dosyayı değiştirir.

```lua
local filename = "liveupdate.zip"
local path = sys.get_save_file("mygame", filename)
local uri = "zip:" .. path
local minimum = sys.get_config_int("game.minimum_lu_version", 1)

local function has_compatible_version(resource_path, minimum_version)
    local data = sys.load_resource(resource_path)
    if not data then
        return false
    end
    local ok, metadata = pcall(json.decode, data)
    return ok and type(metadata) == "table"
        and type(metadata.version) == "number" and metadata.version >= minimum_version
end

local function in_use()
    for _, mount in ipairs(liveupdate.get_mounts()) do
        if mount.name == hash("liveupdate") or mount.uri == uri then
            return true
        end
    end
    return false
end

local function fail(self, reason)
    self.loading = false
    print("Could not load level1", reason)
end

local function mount_zip(self, retry)
    local function on_mount(self, name, url, result)
        if result == liveupdate.LIVEUPDATE_OK then
            if has_compatible_version("/pack/version.json", minimum) then
                msg.post("#level1", "load")
                return
            end
            if liveupdate.remove_mount(name) ~= liveupdate.LIVEUPDATE_OK then
                return fail(self, "Could not unmount incompatible package")
            end
        end

        if result == liveupdate.LIVEUPDATE_INVAL or in_use() then
            return fail(self, "Package already in use")
        end
        if sys.exists(path) and not os.remove(path) then
            return fail(self, "Could not remove rejected ZIP")
        end
        if retry then
            retry(self)
        else
            fail(self, "Invalid or incompatible download")
        end
    end

    local result = liveupdate.add_mount("liveupdate", uri, 10, on_mount)
    if result ~= liveupdate.LIVEUPDATE_OK then
        fail(self, result)
    end
end

local function download(self)
    local base_url = sys.get_config_string("game.http_url")
    if not base_url then
        return fail(self, "Set game.http_url in game.project")
    end
    local url = base_url .. "/" .. filename
    http.request(url, "GET", function(self, id, response)
        if response.status == 200 then
            mount_zip(self)
        else
            fail(self, response.status)
        end
    end, nil, nil, { path = path, ignore_cache = true })
end

function init(self)
    msg.post("#", "load_level")
end

function on_message(self, message_id, message, sender)
    if message_id == hash("load_level") then
        if self.loading or self.loaded then
            return
        end
        self.loading = true
        if not liveupdate.is_built_with_excluded_files() then
            msg.post("#level1", "load")
        elseif in_use() then
            fail(self, "Package already in use")
        elseif sys.exists(path) then
            mount_zip(self, download)
        else
            download(self)
        end
    elseif message_id == hash("proxy_loaded") then
        self.loading = false
        self.loaded = true
        msg.post(sender, "init")
        msg.post(sender, "enable")
    end
end
```

İndirme işlemini `--all-packages` seçeneğiyle oluşturduğunuz bir dağıtım paketinde sınayın. Oyunu düzenleyiciden çalıştırdığınızda bölüm zaten kullanılabilir durumda olduğundan betik indirme adımını atlar.
