---
title: Live Update 컨텐츠 스크립팅
brief: Live Update API로 패키지를 다운로드하고 마운트한 뒤 컨텐츠를 로드하는 방법을 설명합니다.
---

# Live Update 스크립팅

::: sidenote
[아카이브 메니페스트](/manuals/archive-manifest/)로 이름이 있는 패키지를 만듭니다. 여기서 설명하는 다운로드 및 마운트 절차는 아카이브 메니페스트와 기존 Live Update 설정을 모두 지원합니다. 필요한 패키지를 모두 다운로드하고 마운트한 뒤 컨텐츠를 로드하세요.
:::

핵심 마운트 워크플로우에서는 `liveupdate.add_mount()`, `liveupdate.remove_mount()`, `liveupdate.get_mounts()`를 사용합니다. 사용 가능한 모든 함수는 전체 [`liveupdate` API 레퍼런스](/ref/liveupdate/)를 참고하세요.

코드에서 빌드 manifest가 제외된 Live Update 컨텐츠를 요구하는 번들인지 구분해야 한다면 `liveupdate.is_built_with_excluded_files()`를 사용하세요.

```lua
if liveupdate.is_built_with_excluded_files() then
    print("The bundle expects excluded Live Update content")
end
```

이 함수는 빌드 manifest 메타데이터만 보고합니다. 현재 아카이브가 마운트되었거나 특정 리소스를 사용할 수 있다는 뜻은 아닙니다. 활성 마운트는 `liveupdate.get_mounts()`로, 컬렉션 프록시에 대해 manifest에 기록된 리소스 해쉬는 [`collectionproxy.get_resources()`](/ref/collectionproxy/#collectionproxy.get_resources)로 검사하세요.

`zip:` URI로 ZIP 아카이브 전체를 다운로드하고 마운트합니다. [아카이브 메니페스트](/manuals/archive-manifest/)로 빌드한 컨텐츠의 경우, 레벨과 그 종속성이 어느 패키지에 들어 있는지 게임에서 관리하고 레벨을 로드하기 전에 해당 패키지를 모두 마운트하세요.

<a id="마운트-가져오기"></a>

## 마운트 가져오기 {#get-mounts}

`liveupdate.get_mounts()`는 현재 세션에서 활성화된 마운트를 반환합니다. 각 항목에는 `uri` 문자열, 숫자 `priority`, `name` 해쉬가 있습니다. 목록에는 우선순위가 0 미만이며 제거할 수 없는 엔진의 기본 마운트도 포함됩니다.

엔진은 재시작 후 마운트를 복원하지 않습니다. 다음 세션에서 이전에 다운로드한 컨텐츠가 필요하다면 어플리케이션이 자체 저장 데이터에 패키지 URI, 이름, 우선순위를 보관하고 시작 시 `liveupdate.add_mount()`를 다시 호출해야 합니다.

`mount.name` 해시를 테이블의 키로 사용해 각 패키지의 버전 파일을 찾습니다. JSON 파일에는 `{"version": 2}`처럼 버전 번호를 숫자로 저장합니다.

패키지를 마운트한 후 콘텐츠를 불러오기 전에 `remove_old_mounts()`를 호출하세요. 이 예제는 `version_resources`에 등록된 패키지만 검사합니다. 버전 번호가 없거나 유효하지 않거나 최소 버전보다 낮으면 해당 패키지를 마운트 해제합니다. 사용자 정의 설정 `game.minimum_lu_version`을 생략하면 이 예제에서는 최소 버전으로 `1`을 사용합니다.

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

패키지마다 고유한 메타데이터 경로를 사용하세요. 리소스 조회는 마운트 우선순위를 따르므로 여러 패키지에서 같은 경로를 사용하면 가장 높은 우선순위의 마운트에 있는 복사본을 읽게 됩니다.

## 제외된 컬렉션 프록시로 스크립팅하기

번들링에서 제외된 컬렉션 프록시는 일반 컬렉션 프록시처럼 동작하지만, 한 가지 중요한 차이가 있습니다. 번들 스토리지에 아직 사용할 수 없는 리소스가 남아 있는 상태에서 `load` 메세지를 보내면 실패합니다.

아카이브 기반 워크플로우에서는 보통 프록시에 필요한 아카이브를 미리 결정하고, 로드하기 전에 해당 아카이브를 마운트합니다. 알려진 제외 프록시에 대해 manifest에 기록된 리소스 해쉬를 검사하려면 `collectionproxy.get_resources()`를 사용하세요.

패키지를 마운트한 뒤에는 제외되어 있고 로드되지 않은 프록시를 `collectionproxy.set_collection()`으로 다른 컴파일된 컬렉션으로 전환할 수도 있습니다. 제한사항과 로드 순서는 [제외된 프록시의 컬렉션 변경하기](/manuals/collection-proxy/#changing-an-excluded-proxys-collection)를 참고하세요.

기존 **Exclude** 방식에서는 외부 패키지에만 있는 항목을 번들의 메인 메니페스트에서 제외합니다. `collectionproxy.get_resources()`는 메니페스트의 종속성 메타데이터를 읽으며, 참조된 모든 데이터 블롭을 실제로 사용할 수 있는지 확인하지는 않습니다.

* 프록시의 제외 항목을 포함하는 패키지 manifest를 마운트하기 전에는 `collectionproxy.get_resources("#proxy")`가 빈 테이블 `{}`를 반환합니다.
* 관련 패키지를 마운트한 뒤에는 해당 프록시의 리소스 해쉬가 담긴 비어 있지 않은 테이블을 반환합니다. 예:

```lua
{
    "a1b2c3...",
    "d4e5f6...",
    "7890ab...",
    ...
}
```

이 예제에서는 컬렉션 프록시 `#level1`을 통해 레벨 하나를 로드합니다. [아카이브 메니페스트](/manuals/archive-manifest/)에서 레벨과 `/pack/version.json`을 `liveupdate` 패키지에만 포함하세요. 예를 들어 파일에 `{"version": 2}`를 저장하고 `game.minimum_lu_version`을 `2`로 설정합니다. `liveupdate.zip`을 서버에 업로드한 다음 `game.http_url`에 해당 디렉터리의 URL을 입력하세요. URL 끝에는 슬래시를 붙이지 마세요.

스크립트는 레벨을 로드하기 전에 버전을 확인합니다. 캐시된 ZIP 파일이 버전 검사를 통과하지 못하면 파일을 한 번만 다시 다운로드하고 새 파일의 버전도 확인합니다. 레벨을 로드하는 중이거나 이미 로드한 경우에는 같은 레벨을 다시 로드하라는 요청을 무시합니다. 다른 스크립트가 이미 해당 ZIP 파일을 마운트했거나 같은 마운트 이름을 사용 중이면 이 스크립트는 마운트와 파일을 그대로 둡니다.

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

`--all-packages` 옵션으로 빌드한 번들에서 다운로드를 테스트하세요. 에디터에서 게임을 실행하면 레벨을 이미 사용할 수 있으므로 스크립트가 다운로드를 건너뜁니다.
