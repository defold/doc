---
title: Kształty kolizji
brief: Obiekty kolizji mogą zawierać kształty podstawowe, otoczki wypukłe lub siatki trójkątów albo używać zasobów map kafelków i kształtów wypukłych.
---

# Kształty kolizji

Obiekt kolizji może zawierać kilka osadzonych kształtów. W fizyce 3D mogą to być otoczki wypukłe i siatki trójkątów z plików glTF lub GLB. Możesz też używać zasobu mapy kafelków lub kształtu wypukłego przez właściwość *Collision Shape* obiektu kolizji.

Dostępne kształty kolizji różnią się dla fizyki 2D i 3D. Typ fizyki ustawisz w sekcji `Physics` pliku `game.project` za pomocą `Type` (`2D`/`3D`):

![Ustawienia fizyki](images/physics/physics_settings.png)

### Kształty kolizji {#collision-shapes-list}

Aby dodać kształt, kliknij obiekt kolizji <kbd>prawym przyciskiem myszy</kbd> i wybierz <kbd>Add Shape</kbd>:

![Dodawanie podstawowego kształtu kolizji w fizyce 2D](images/physics/collision_shapes_2d.png)

Kształty dla fizyki 2D:

- **Circle** (pozycja, obrót, średnica)

![Kształt kolizji w postaci koła](images/physics/circle.png)

- **Rectangle** (pozycja, obrót, 2 wymiary, głębokość jest ignorowana)

![Prostokątny kształt kolizji](images/physics/rectangle.png)

W fizyce 3D kształty dodaje się w ten sam sposób.

![Dodawanie podstawowego kształtu kolizji w fizyce 3D](images/physics/collision_shapes_3d.png)

Kształty dla fizyki 3D:

- **Box** (pozycja, obrót, 3 wymiary)

![Kształt kolizji w postaci prostopadłościanu](images/physics/box.png)

- **Capsule** (pozycja, obrót, średnica, wysokość)

![Kształt kolizji w postaci kapsuły](images/physics/capsule.png)

- **Hull** (pozycja, obrót, scena, siatka)

![Otoczka wypukła jako kształt kolizji](images/physics/hull.png)

- **Mesh** (pozycja, obrót, scena, siatka)

![Siatka trójkątów jako kształt kolizji](images/physics/mesh.png)

- **Sphere** (pozycja, obrót, średnica)

![Kulisty kształt kolizji](images/physics/sphere.png)

### Kształty złożone

Kształty złożone mogą korzystać z geometrii mapy kafelków lub danych otoczki wypukłej. Od wersji Defold 1.13.2 obiekty kolizji 3D mogą też tworzyć otoczki wypukłe i kształty siatek trójkątów z siatek w scenach glTF lub GLB.

## Kształty Hull i Mesh w 3D {#hull-and-mesh-shapes-in-3d}

Użyj kształtu *Hull*, aby uzyskać wypukłe przybliżenie siatki, lub kształtu *Mesh*, gdy kolizje mają odpowiadać jej trójkątom, w tym obszarom wklęsłym, takim jak otwory w geometrii poziomu.

1. Ustaw **Physics → Type** na `3D` w pliku *game.project*.
2. Kliknij prawym przyciskiem myszy obiekt kolizji w *Outline* i wybierz <kbd>Add Shape ▸ Hull</kbd> lub <kbd>Add Shape ▸ Mesh</kbd>.
3. Wybierz nowy kształt i ustaw jego właściwość *Scene* na plik *.gltf* lub *.glb*.
4. Wybierz siatkę o określonej nazwie z pola *Mesh*. Jeśli nie ma jej na liście, nadaj siatce nazwę w narzędziu do modelowania i ponownie wyeksportuj scenę.
5. Ustaw pozycję i obrót kształtu tak, aby dopasować go do widocznej geometrii obiektu gry. W przypadku kształtu *Mesh* w Box3D pozostaw domyślną pozycję lokalną i domyślny obrót lokalny, a kształt umieść za pomocą transformacji obiektu gry. W razie potrzeby powtórz te kroki, aby dodać kolejne kształty.

Kształt kolizji korzysta z lokalnych współrzędnych wierzchołków siatki. Przed eksportem zastosuj bezpośrednio do geometrii siatki wszystkie transformacje węzłów glTF, które mają wpływać na kolizje. W Box3D obiekt kolizji z kształtem *Mesh* musi mieć ustawienie *Type* o wartości `Static`. Bullet obsługuje kształty *Mesh* także w niestatycznych obiektach kolizji.

Geometria siatki trójkątów jest dostępna tylko do odczytu przez API kształtów w czasie działania. Aby zmienić trójkąty, edytuj siatkę źródłową i ponownie zbuduj projekt. Informacje o skali obiektu gry znajdziesz w sekcji [skalowanie kształtów kolizji](#scaling-collision-shapes).

## Kształt kolizji mapy kafelków

Defold zawiera funkcję, która pozwala łatwo generować kształty fizyki dla źródła kafelków używanego przez mapę kafelków. W [instrukcji Tile source](/manuals/tilesource/#tile-source-collision-shapes) wyjaśniono, jak dodawać grupy kolizji do źródła kafelków i przypisywać kafelki do grup kolizji ([przykład](/examples/tilemap/collisions/)).

Aby dodać kolizję do mapy kafelków:

1. Dodaj mapę kafelków do obiektu gry, klikając prawym przyciskiem myszy obiekt gry i wybierając <kbd>Add Component File</kbd>. Następnie wybierz plik mapy kafelków.
2. Dodaj komponent obiektu kolizji do obiektu gry, klikając prawym przyciskiem myszy obiekt gry i wybierając <kbd>Add Component ▸ Collision Object</kbd>.
3. Zamiast dodawać kształty do komponentu, ustaw właściwość *Collision Shape* na plik *tilemap*.
4. Skonfiguruj *Properties* komponentu obiektu kolizji jak zwykle.

![Kolizja mapy kafelków](images/physics/collision_tilemap.png)

::: important
Zwróć uwagę, że właściwość *Group* **nie** jest tutaj używana, ponieważ grupy kolizji są definiowane w źródle kafelków mapy.
:::

## Kształt wypukły (convex hull)

W fizyce 3D możesz utworzyć otoczkę wypukłą bezpośrednio z siatki, korzystając z [opisanego wyżej sposobu pracy w edytorze](#hull-and-mesh-shapes-in-3d). Starszy zasób `.convexshape` jest nadal obsługiwany i można go utworzyć z punktów w zewnętrznym edytorze:

1. Utwórz plik kształtu convex hull o rozszerzeniu `.convexshape` przy użyciu zewnętrznego edytora.
2. Edytuj plik ręcznie w edytorze tekstu albo przy użyciu zewnętrznego narzędzia, opisanego poniżej.
3. Zamiast dodawać kształty do komponentu obiektu kolizji, ustaw właściwość *Collision Shape* na plik *convex shape*.

### Format pliku

Format pliku convex hull używa tego samego formatu danych co pozostałe pliki Defold, czyli tekstowego formatu protobuf. Kształt convex hull definiuje punkty bryły. W fizyce 2D punkty powinny być podane w kolejności przeciwnej do ruchu wskazówek zegara. W trybie fizyki 3D używana jest abstrakcyjna chmura punktów. Przykład dla 2D:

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

Powyższy przykład definiuje cztery narożniki prostokąta:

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

## Narzędzia zewnętrzne

Istnieje kilka narzędzi zewnętrznych, których można użyć do tworzenia kształtów kolizji:

* [Physics Editor](https://www.codeandweb.com/physicseditor/tutorials/how-to-create-physics-shapes-for-defold) od CodeAndWeb pozwala tworzyć obiekty gry ze sprite’ami i pasującymi do nich kształtami kolizji.
* [Defold Polygon Editor](https://rossgrams.itch.io/defold-polygon-editor) można użyć do tworzenia kształtów convex hull.
* [Physics Body Editor](https://selimanac.github.io/physics-body-editor/) również można użyć do tworzenia kształtów convex hull.


# Skalowanie kształtów kolizji {#scaling-collision-shapes}

Obiekt kolizji i jego kształty dziedziczą skalę obiektu gry. Pole wyboru [Allow Dynamic Transforms](/manuals/project-settings/#allow-dynamic-transforms) w sekcji Physics pliku *game.project* określa, czy zmiany skali są stosowane w czasie działania.

Box3D pozwala skalować prostopadłościany i otoczki wypukłe w różnym stopniu wzdłuż każdej osi. Kule i kapsuły w Box3D są skalowane jednolicie według najmniejszej składowej skali obiektu gry w układzie współrzędnych świata. Box2D i Bullet stosują skalowanie jednolite. Jeśli skala obiektu gry różni się między osiami, oba silniki używają najmniejszej wartości.

# Zmienianie rozmiaru kształtów kolizji

Rozmiar kształtów podstawowych można zmieniać w czasie działania za pomocą `physics.set_shape()`. Ta funkcja nie zastępuje wierzchołków otoczki wypukłej ani geometrii siatki trójkątów. Przykład:

```lua
-- ustaw dane kształtu kapsuły
local capsule_data = {
  type = physics.SHAPE_TYPE_CAPSULE,
  diameter = 10,
  height = 20,
}
physics.set_shape("#collisionobject", "my_capsule_shape", capsule_data)

-- ustaw dane kształtu sfery
local sphere_data = {
  type = physics.SHAPE_TYPE_SPHERE,
  diameter = 10,
}
physics.set_shape("#collisionobject", "my_sphere_shape", sphere_data)

-- ustaw dane kształtu prostopadłościanu
local box_data = {
  type = physics.SHAPE_TYPE_BOX,
  dimensions = vmath.vector3(10, 10, 5),
}
physics.set_shape("#collisionobject", "my_box_shape", box_data)
```

::: sidenote
Na obiekcie kolizji musi już istnieć kształt właściwego typu o podanym id.
:::

# Obracanie kształtów kolizji

## Obracanie kształtów kolizji w fizyce 3D

Kształty kolizji w fizyce 3D można obracać wokół wszystkich osi.


## Obracanie kształtów kolizji w fizyce 2D

Kształty kolizji w fizyce 2D można obracać tylko wokół osi Z. Obracanie wokół osi X albo Y daje nieprawidłowe wyniki i należy go unikać, nawet przy obrocie o 180 stopni, który pozornie miałby tylko odwrócić kształt wzdłuż osi X albo Y. Do odwracania kształtu fizyki zaleca się używać [`physics.set_hlip(url, flip)`](/ref/physics/?#physics.set_hflip:url-flip) oraz [`physics.set_vlip(url, flip)`](/ref/physics/?#physics.set_vflip:url-flip).


# Debugowanie

Możesz [włączyć debugowanie fizyki](/manuals/debugging-game-logic/#debugging-problems-with-physics), aby zobaczyć kształty kolizji w czasie działania.
