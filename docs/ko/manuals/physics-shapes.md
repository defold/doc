---
title: 충돌 모양
brief: 충돌 오브젝트는 기본 모양, hull 또는 삼각형 메쉬를 포함하거나 타일맵 및 convex shape 리소스를 사용할 수 있습니다.
---

# 충돌 모양

충돌 오브젝트는 여러 내장 모양을 포함할 수 있습니다. 3D 물리에서는 glTF 또는 GLB 파일의 hull과 삼각형 메쉬를 포함할 수 있습니다. 충돌 오브젝트의 *Collision Shape* 프로퍼티로 타일맵이나 convex shape 리소스를 사용할 수도 있습니다.

2D와 3D 물리에서 사용할 수 있는 충돌 모양은 다릅니다. `game.project`의 `Physics` 섹션에서 `Type` (`2D`/`3D`)으로 물리 유형을 설정합니다.

![물리 설정](images/physics/physics_settings.png)

### 충돌 모양 {#collision-shapes-list}

충돌 오브젝트를 <kbd>오른쪽 클릭</kbd>하고 <kbd>Add Shape</kbd>를 선택하여 모양을 추가합니다.

![2D 물리에서 기본 충돌 모양 추가](images/physics/collision_shapes_2d.png)

2D 물리 모양:

- **Circle** (위치, 회전, 지름)

![원형 충돌 모양](images/physics/circle.png)

- **Rectangle** (위치, 회전, 2 치수, 깊이는 무시됨)

![직사각형 충돌 모양](images/physics/rectangle.png)

3D 물리에서도 같은 방법으로 모양을 추가합니다.

![3D 물리에서 기본 충돌 모양 추가](images/physics/collision_shapes_3d.png)

3D 물리 모양:

- **Box** (위치, 회전, 3 치수)

![상자 충돌 모양](images/physics/box.png)

- **Capsule** (위치, 회전, 지름, 높이)

![캡슐 충돌 모양](images/physics/capsule.png)

- **Hull** (위치, 회전, 씬, 메시)

![볼록 껍질 충돌 모양](images/physics/hull.png)

- **Mesh** (위치, 회전, 씬, 메시)

![삼각형 메쉬 충돌 모양](images/physics/mesh.png)

- **Sphere** (위치, 회전, 지름)

![구형 충돌 모양](images/physics/sphere.png)

### 복잡한 모양

복잡한 모양에는 타일맵 지오메트리나 convex hull 데이터를 사용할 수 있습니다. Defold 1.13.2부터 3D 충돌 오브젝트에서는 glTF 또는 GLB 씬의 메쉬로 hull과 삼각형 메쉬 모양을 만들 수도 있습니다.

## 3D의 Hull 및 Mesh 모양 {#hull-and-mesh-shapes-in-3d}

메쉬를 볼록한 형태로 근사하려면 *Hull* 모양을 사용합니다. 레벨 지오메트리의 구멍 같은 오목한 영역을 포함하여 메쉬의 삼각형을 따라 충돌해야 한다면 *Mesh* 모양을 사용합니다.

1. *game.project*에서 **Physics → Type**을 `3D`로 설정합니다.
2. *Outline*에서 충돌 오브젝트를 오른쪽 클릭하고 <kbd>Add Shape ▸ Hull</kbd> 또는 <kbd>Add Shape ▸ Mesh</kbd>를 선택합니다.
3. 새 모양을 선택하고 *Scene* 프로퍼티를 *.gltf* 또는 *.glb* 파일로 설정합니다.
4. *Mesh* 필드에서 이름 있는 메쉬를 선택합니다. 목록에 없다면 모델링 도구에서 메쉬에 이름을 지정하고 씬을 다시 익스포트하세요.
5. 모양의 위치와 회전을 조정하여 게임 오브젝트가 화면에 표시되는 모양에 맞춥니다. Box3D의 *Mesh* 모양은 로컬 위치와 회전을 기본값으로 유지하고 게임 오브젝트의 트랜스폼(transform)으로 배치합니다. 모양을 더 추가해야 한다면 이 단계를 반복합니다.

충돌 모양은 메쉬 버텍스의 로컬 좌표를 사용합니다. 충돌에 필요한 glTF 노드 트랜스폼이 있으면 익스포트하기 전에 메쉬 지오메트리에 미리 적용하세요. Box3D에서 *Mesh* 모양을 사용하려면 충돌 오브젝트의 *Type*을 `Static`으로 설정해야 합니다. Bullet은 비정적 충돌 오브젝트에서도 *Mesh* 모양을 지원합니다.

삼각형 메쉬 지오메트리는 런타임 모양 API를 통해 읽기만 할 수 있습니다. 삼각형을 변경하려면 소스 메쉬를 편집하고 다시 빌드하세요. 게임 오브젝트의 스케일은 [충돌 모양 스케일링](#scaling-collision-shapes)을 참고하세요.

## 타일맵 충돌 모양
Defold에는 타일 맵에서 사용하는 타일 소스에 대한 물리 모형을 쉽게 생성할 수 있는 기능이 있습니다. [Tilesource 매뉴얼](/manuals/tilesource/#tile-source-collision-shapes)에서는 타일 소스에 충돌 그룹을 추가하고 타일을 충돌 그룹에 할당하는 방법을 설명합니다([예제](/examples/tilemap/collisions/)).

타일 맵에 충돌을 추가하려면:

1. 게임 오브젝트를 <kbd>오른쪽 클릭</kbd>하고 <kbd>Add Component File</kbd>을 선택하여 게임 오브젝트에 타일맵을 추가합니다. 타일 맵 파일을 선택합니다.
2. 게임 오브젝트를 <kbd>오른쪽 클릭</kbd>하고 <kbd>Add Component ▸ Collision Object</kbd>를 선택하여 게임 오브젝트에 충돌 오브젝트 컴포넌트를 추가합니다.
3. 컴포넌트에 모양을 추가하는 대신 *Collision Shape* 프로퍼티를 *tilemap* 파일로 설정합니다.
4. 평소처럼 충돌 오브젝트 컴포넌트의 *Properties*를 설정합니다.

![Tilesource 충돌](images/physics/collision_tilemap.png)

::: important
충돌 그룹이 타일 맵의 타일 소스에 정의되므로 여기서는 *Group* 프로퍼티가 **사용되지 않는다**는 점에 유의하세요.
:::

## Convex hull 모양
3D 물리에서는 [위의 에디터 작업 절차](#hull-and-mesh-shapes-in-3d)를 사용하여 메쉬에서 직접 hull을 만들 수 있습니다. 기존 `.convexshape` 리소스도 지원되며, 외부 에디터를 사용해 점으로부터 생성할 수 있습니다:

1. 외부 에디터를 사용해 convex hull shape 파일(파일 확장자 `.convexshape`)을 생성합니다.
2. 텍스트 에디터 또는 외부 도구로 파일을 직접 편집합니다(아래 참조).
3. 충돌 오브젝트 컴포넌트에 모양을 추가하는 대신 *Collision Shape* 프로퍼티를 *convex shape* 파일로 설정합니다.

### 파일 포멧
convex hull 파일 포멧은 다른 모든 Defold 파일과 동일한 데이터 포멧, 즉 protobuf text format을 사용합니다. convex hull 모양은 hull의 점들을 정의합니다. 2D 물리에서는 점을 반시계 방향 순서로 제공해야 합니다. 3D 물리 모드에서는 추상적인 point cloud가 사용됩니다. 2D 예제:

```
shape_type: TYPE_HULL
data: 200.000
data: 100.000
data: 0.0
data: 400.000
data: 100.000
data: 0.0
data: 400.000
data: 300.000
data: 0.0
data: 200.000
data: 300.000
data: 0.0
```

위 예제는 사각형의 네 모서리를 정의합니다:

```
 200x300   400x300
    4---------3
    |         |
    |         |
    |         |
    |         |
    1---------2
 200x100   400x100
```

## 외부 도구

충돌 모양을 만드는 데 사용할 수 있는 다양한 외부 도구가 있습니다:

* CodeAndWeb의 [Physics Editor](https://www.codeandweb.com/physicseditor/tutorials/how-to-create-physics-shapes-for-defold)는 스프라이트와 이에 맞는 충돌 모양이 있는 게임 오브젝트를 만드는 데 사용할 수 있습니다.
* [Defold Polygon Editor](https://rossgrams.itch.io/defold-polygon-editor)는 convex hull 모양을 만드는 데 사용할 수 있습니다.
* [Physics Body Editor](https://selimanac.github.io/physics-body-editor/)는 convex hull 모양을 만드는 데 사용할 수 있습니다.


# 충돌 모양 스케일링 {#scaling-collision-shapes}

충돌 오브젝트와 그 모양은 게임 오브젝트의 스케일을 상속합니다. 런타임에 스케일 변경을 적용할지는 *game.project*의 Physics 섹션에 있는 [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) 체크박스로 설정합니다.

Box3D는 상자와 볼록 껍질(convex hull)에 비균일 스케일을 지원합니다. Box3D의 구와 캡슐은 게임 오브젝트의 월드 스케일에서 축별 값 중 가장 작은 값을 사용해 균일하게 스케일링합니다. Box2D와 Bullet 백엔드는 균일 스케일링을 사용하며, 게임 오브젝트의 스케일이 비균일하면 축별 값 중 가장 작은 값을 사용합니다.

# 충돌 모양 크기 변경
기본 모양은 런타임에 `physics.set_shape()`를 사용해 크기를 변경할 수 있습니다. 이 함수는 hull 버텍스나 삼각형 메쉬 지오메트리를 대체하지 않습니다. 예:

```lua
-- capsule shape 데이터 설정
local capsule_data = {
  type = physics.SHAPE_TYPE_CAPSULE,
  diameter = 10,
  height = 20,
}
physics.set_shape("#collisionobject", "my_capsule_shape", capsule_data)

-- sphere shape 데이터 설정
local sphere_data = {
  type = physics.SHAPE_TYPE_SPHERE,
  diameter = 10,
}
physics.set_shape("#collisionobject", "my_sphere_shape", sphere_data)

-- box shape 데이터 설정
local box_data = {
  type = physics.SHAPE_TYPE_BOX,
  dimensions = vmath.vector3(10, 10, 5),
}
physics.set_shape("#collisionobject", "my_box_shape", box_data)
```

::: sidenote
지정된 id를 가진 올바른 타입의 모양이 충돌 오브젝트에 이미 있어야 합니다.
:::

# 충돌 모양 회전

## 3D 물리에서 충돌 모양 회전
3D 물리의 충돌 모양은 모든 축을 중심으로 회전할 수 있습니다.


## 2D 물리에서 충돌 모양 회전
2D 물리의 충돌 모양은 z축을 중심으로만 회전할 수 있습니다. x축 또는 y축을 중심으로 회전하면 잘못된 결과가 발생하므로 피해야 합니다. 이는 모양을 x축 또는 y축을 따라 사실상 뒤집기 위해 180도 회전하는 경우에도 마찬가지입니다. 물리 모형을 뒤집으려면 [`physics.set_hlip(url, flip)`](/ref/physics/?#physics.set_hflip:url-flip) 및 [`physics.set_vlip(url, flip)`](/ref/physics/?#physics.set_vflip:url-flip)을 사용하는 것이 권장됩니다.


# 디버깅
런타임에 충돌 모양을 보려면 [물리 디버깅을 활성화](/manuals/debugging-game-logic/#debugging-problems-with-physics)할 수 있습니다.
