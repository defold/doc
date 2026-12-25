---
title: Live Update コンテンツのスクリプティング
brief: Live Update API でパッケージをダウンロードしてマウントし、そのコンテンツをロードする方法を説明します。
---

# Live Update のスクリプティング {#scripting-live-update}

::: sidenote
[アーカイブマニフェスト](/manuals/archive-manifest/)で名前付きパッケージを作成できます。ここで説明するダウンロードとマウントの手順は、アーカイブマニフェストと従来の Live Update 設定のどちらにも使えます。コンテンツをロードする前に、必要なパッケージをすべてダウンロードしてマウントしてください。
:::

マウント（mount）の基本的なワークフローでは、`liveupdate.add_mount()`、`liveupdate.remove_mount()`、`liveupdate.get_mounts()` を使います。利用できるすべての関数については、[`liveupdate` API リファレンス](/ref/liveupdate/)を参照してください。

バンドル（bundle）のビルドマニフェストが、除外された Live Update コンテンツを前提としているかどうかをコードで判別する必要がある場合は、`liveupdate.is_built_with_excluded_files()` を使います。

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

この関数が返すのは、ビルドマニフェストのメタデータに関する情報だけです。現在アーカイブがマウントされていることや、特定のリソース（resource）が利用できることを意味するものではありません。有効なマウントを調べるには `liveupdate.get_mounts()` を使い、コレクションプロキシ（collection proxy）に対してマニフェストに記録されたリソースのハッシュ値を調べるには [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources) を使います。

完全な ZIP アーカイブをダウンロードし、`zip:` URI でマウントします。[アーカイブマニフェスト](/manuals/archive-manifest/)でビルドしたコンテンツでは、レベルとその依存先を提供するパッケージをゲーム側で把握し、レベルをロードする前にすべてマウントしてください。

## マウントの取得 {#get-mounts}

`liveupdate.get_mounts()` は、現在のセッションで有効なマウントを返します。各エントリーには、文字列の `uri`、数値の `priority`、ハッシュ値の `name` があります。このリストには、優先度がゼロ未満で削除できない、エンジンの基本マウントも含まれます。

再起動後に、エンジンがマウントを復元することはありません。アプリケーションが後のセッションでダウンロード済みのコンテンツを必要とする場合は、パッケージの URI、名前、優先度を独自のセーブデータに永続化し、起動時に `liveupdate.add_mount()` を再度呼び出す必要があります。

`mount.name` のハッシュ値をテーブルのキーにして、各パッケージのバージョンファイルを探します。JSON ファイルには `{"version": 2}` のようにバージョン番号を数値で記述します。

パッケージをマウントした後、コンテンツを読み込む前に `remove_old_mounts()` を呼び出します。この例では `version_resources` に登録したパッケージだけを確認します。バージョン番号がない場合、無効な場合、または必要な最低バージョンを下回る場合は、そのパッケージをアンマウントします。カスタム設定 `game.minimum_lu_version` を省略すると、この例では最低バージョンを `1` とします。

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

パッケージごとに異なるメタデータパスを使ってください。リソースの検索はマウントの優先度に従うため、複数のパッケージで同じパスを使うと、最も優先度の高いマウントにあるデータが読み込まれます。

## 除外したコレクションプロキシのスクリプティング {#scripting-with-excluded-collection-proxies}

バンドル作成から除外したコレクションプロキシは、通常のコレクションプロキシと同じように動作しますが、重要な違いが1つあります。バンドルのストレージで利用できないリソースがまだある状態で `load` メッセージを送信すると、読み込みに失敗します。

アーカイブを使うワークフローでは、通常、プロキシに必要な1つまたは複数のアーカイブをあらかじめ決め、読み込みの前にマウントします。対象の除外済みプロキシについて、マニフェストに記録されたリソースのハッシュ値を調べるには、`collectionproxy.get_resources()` を使います。

パッケージをマウントした後は、除外されていて未読み込みのプロキシの参照先を、`collectionproxy.set_collection()` で別のコンパイル済みコレクション（collection）に変更することもできます。制約と読み込み順序については、[除外したプロキシのコレクションを変更する](/manuals/collection-proxy/#changing-an-excluded-proxys-collection)を参照してください。

従来の **Exclude** を使う手順では、バンドルされるメインマニフェストには外部パッケージ専用のエントリーが含まれません。`collectionproxy.get_resources()` はマニフェストの依存関係メタデータを読み取りますが、参照先の実データがすべて利用可能かどうかは検証しません。

* プロキシの除外されたエントリーを含むパッケージマニフェストがマウントされる前は、`collectionproxy.get_resources("#proxy")` は空のテーブル `{}` を返します。
* 該当するパッケージがマウントされると、そのプロキシのリソースのハッシュ値を含む、空ではないテーブルを返します。たとえば、次のようになります。

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

この例では、コレクションプロキシ `#level1` を使ってレベルを1つロードします。[アーカイブマニフェスト](/manuals/archive-manifest/)で、レベルと `/pack/version.json` を `liveupdate` パッケージにだけ含めてください。たとえば、ファイルに `{"version": 2}` と記述し、`game.minimum_lu_version` を `2` に設定します。`liveupdate.zip` をサーバーにアップロードし、`game.http_url` にそのディレクトリの URL を設定します。URL の末尾にスラッシュは付けないでください。

スクリプトはレベルをロードする前にバージョンを確認します。キャッシュした ZIP ファイルがチェックに通らなかった場合は、ファイルを一度だけダウンロードし直し、再度確認します。ロード中またはロード済みのレベルに対する重複したロード要求は無視します。別のスクリプトがすでにその ZIP ファイルをマウントしているか、同じマウント名を使っている場合は、マウントもファイルも変更しません。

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

ダウンロードのテストには、`--all-packages` を指定して作成したバンドルを使ってください。エディターからゲームを実行すると、レベルはすでに利用できるため、スクリプトはダウンロードをスキップします。
