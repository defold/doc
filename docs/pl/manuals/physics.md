---
title: Fizyka w Defold
brief: Defold zawiera silniki fizyki 2D i 3D. Pozwalają one symulować newtonowskie interakcje fizyczne między różnymi typami obiektów kolizji.
---

# Fizyka

Silniki fizyki Defold wykrywają nakładanie się obiektów kolizji i symulują reakcje obiektów dynamicznych na grawitację, siły oraz kolizje. Użyj fizyki 2D do interakcji na płaszczyźnie XY, a fizyki 3D do interakcji, które zależą również od głębokości.

Defold obsługuje następujące silniki.

- **2D**
  - Box2D v2 (domyślny)
  - Box2D v3
- **3D**
  - Bullet 3D (domyślny)
  - [Box3D](#box3d)

Otwórz `game.project` w edytorze Defold i w sekcji **Physics** ustaw **Type** na **2D** lub **3D**.

W manifeście aplikacji użyj ustawień [Physics 2D](/manuals/app-manifest/#physics-2d) i [Physics 3D](/manuals/app-manifest/#physics-3d), aby wybrać silniki dołączane do aplikacji. Wybierz **None**, aby wykluczyć dany typ fizyki.

Moduł `physics` udostępnia wspólne operacje, takie jak nasłuchiwanie zdarzeń kolizji i wykonywanie testów promieniem. Aby uzyskać bezpośredni dostęp do światów fizyki i ciał, użyj modułu `b2d` dla Box2D, `bullet3d` dla Bullet 3D lub `b3d` dla Box3D.

Główne pojęcia silników fizycznych używanych w Defold to:

* **Collision objects** - Obiekty kolizji - komponent używany do nadania obiektowi gry właściwości fizycznych. Obiekt kolizji ma właściwości fizyczne, takie jak masa, tarcie i kształt. [Dowiedz się, jak utworzyć obiekt kolizji](/manuals/physics-objects).
* **Collision shapes** - Kształty kolizji - obiekt kolizji może używać kilku prostych kształtów albo jednego złożonego kształtu, aby określić swój zasięg przestrzenny. [Dowiedz się, jak dodać kształty do obiektu kolizji](/manuals/physics-shapes).
* **Collision groups** - Grupy kolizji - wszystkie obiekty kolizji muszą należeć do zdefiniowanej grupy, a każdy obiekt kolizji może określić listę innych grup, z którymi może się zderzać. [Dowiedz się, jak używać grup kolizji](/manuals/physics-groups).
* **Collision messages** - Wiadomości kolizji - gdy dwa obiekty kolizji się zderzą, silnik fizyczny wysyła wiadomości do obiektów gry, do których należą te komponenty. [Dowiedz się więcej o wiadomościach kolizji](/manuals/physics-messages)

Możesz też definiować **ograniczenia** (ang. constraints), częściej nazywane **łączeniami** (ang. joints). Łączą one dwa obiekty kolizji i pozwalają ograniczać ich ruch lub oddziaływać na nie siłą, zmieniając ich zachowanie w symulacji fizycznej. [Dowiedz się więcej o łączeniach](/manuals/physics-joints).

Możesz też sondować i odczytywać świat fizyczny wzdłuż liniowego promienia, znanego jako **ray cast**. [Dowiedz się więcej o ray castach](/manuals/physics-ray-casts).

## Box3D

[Box3D](https://github.com/erincatto/box3d) korzysta z tych samych komponentów obiektów kolizji, grup i masek, wiadomości i zdarzeń kolizji oraz API `physics.raycast()` co Bullet.

### Włączanie Box3D {#enable-box3d}

1. Otwórz lub utwórz [manifest aplikacji](/manuals/app-manifest) i ustaw **Physics 3D** na **Box3D**.
2. W pliku `game.project` przypisz manifest w polu **<kbd>Native Extension → App Manifest</kbd>** i ustaw **<kbd>Physics → Type</kbd>** na **3D**.
3. Zbuduj lub spakuj projekt, aby uruchomić go z silnikiem Box3D.

Aby dostroić solver lub włączyć wątki robocze w tle, zobacz [ustawienia projektu Box3D](/manuals/project-settings/#box3d).

### Migracja z Bullet {#switching-from-bullet}

Box3D obsługuje prostopadłościany, kule, kapsuły, otoczki wypukłe i statyczne siatki trójkątów. W przypadku obiektów ruchomych, które w Bullet korzystają z siatki trójkątów, użyj otoczki wypukłej lub kombinacji kształtów podstawowych. Zachowaj domyślne wartości lokalnej pozycji i obrotu kształtu opartego na statycznej siatce. Do umieszczenia kształtu użyj transformacji obiektu gry. [Dowiedz się więcej o kształtach kolizji 3D](/manuals/physics-shapes/#hull-and-mesh-shapes-in-3d).

Po zmianie silnika ponownie sprawdź mechanikę gry, która zależy od momentu kontaktu, odbić lub ciał w spoczynku. Może być konieczne ponowne dostrojenie właściwości obiektów kolizji lub ustawień solvera. Box3D ma własne ustawienie liczby podkroków. [API `bullet3d.constraint`](/manuals/physics-joints) jest dostępne tylko w Bullet.

## Jednostki używane przez symulację silnika fizycznego

Silnik fizyczny symuluje fizykę Newtona i został zaprojektowany tak, aby dobrze działać z jednostkami metrów, kilogramów i sekund (MKS). Ponadto silnik jest dostrojony do pracy z poruszającymi się obiektami o rozmiarze od 0,1 do 10 metrów (obiekty statyczne mogą być większe), a domyślnie traktuje 1 jednostkę (piksel) jako 1 metr. To przeliczanie pikseli na metry jest wygodne na poziomie symulacji, ale z perspektywy tworzenia gier nie jest zbyt użyteczne. Przy domyślnych ustawieniach kształt kolizji o rozmiarze 200 pikseli będzie traktowany jak obiekt o rozmiarze 200 metrów, czyli znacznie poza zalecanym zakresem, przynajmniej dla obiektu poruszającego się.

Ogólnie rzecz biorąc, trzeba przeskalować symulację fizyczną tak, aby dobrze działała z typowym rozmiarem obiektów w grze. Skalę symulacji fizycznej można zmienić w pliku *game.project* za pomocą [ustawienia skali fizyki](/manuals/project-settings/#physics). Na przykład ustawienie tej wartości na 0,02 oznaczałoby, że 200 pikseli byłoby traktowane jako 4 metry. Pamiętaj, że grawitację, również ustawianą w *game.project*, trzeba zwiększyć, aby uwzględnić zmianę skali.

## Aktualizacje fizyki {#physics-updates}

Zaleca się regularne aktualizowanie silnika fizycznego, aby zapewnić stabilną symulację, zamiast wykonywać aktualizacje w potencjalnie nieregularnych odstępach zależnych od liczby klatek na sekundę. Możesz włączyć stałą aktualizację fizyki, zaznaczając ustawienie [<kbd>Use Fixed Timestep</kbd>](/manuals/project-settings/#physics) w sekcji <kbd>Physics</kbd> pliku *game.project*. Częstotliwość aktualizacji jest kontrolowana przez ustawienie [<kbd>Fixed Update Frequency</kbd>](/manuals/project-settings/#engine) w sekcji <kbd>Engine</kbd> pliku *game.project*. Gdy używasz stałego kroku czasowego dla fizyki, zaleca się również korzystanie z funkcji cyklu życia `fixed_update(self, dt)` do interakcji z obiektami kolizji w grze, na przykład podczas przykładania do nich sił.

### Wątki robocze Box2D {#box2d-worker-threads}

Jeśli w manifeście aplikacji wybierzesz **Box2D Version 3**, możesz rozłożyć obliczenia fizyki na kilka rdzeni procesora. Liczbę wątków określa ustawienie **Box2D → Worker Count** w pliku *game.project*.

```ini
[box2d]
worker_count = 3
```

Domyślna liczba wątków roboczych wynosi `0`. Wtedy Defold wykonuje obliczenia fizyki w wątku wywołującym. Jeśli podasz wartość od 1 do 31, silnik utworzy tyle wątków roboczych dla każdego świata fizyki. Działają one w tle, a w obliczeniach uczestniczy również wątek główny. Każda kolekcja najwyższego poziomu ma własny świat fizyki i własną pulę wątków. To ustawienie nie włącza wątków roboczych w starszej implementacji Box2D ani w silniku Bullet.

Defold kończy każdy krok symulacji fizyki, zanim wznowi logikę gry. Wątek główny nadal wykonuje skrypty, aktualizuje transformacje i dostarcza zdarzenia.
Włączenie wątków roboczych nie zmienia częstotliwości aktualizacji fizyki ani działania zapytań synchronicznych. Gdy na jedną klatkę przypada kilka stałych kroków symulacji, Defold dostarcza grupę zdarzeń fizyki z danego kroku tuż po jego zakończeniu, zanim rozpocznie następny.
Jeśli zarejestrujesz słuchacza za pomocą [`physics.set_event_listener()`](/ref/stable/physics/#physics.set_event_listener), wątki robocze mogą również zbierać w tle dane o kontaktach, zanim Defold przekaże całą grupę zdarzeń do Lua.

W kompilacjach z obsługą wątków dla systemów Windows, Linux, macOS, Android i iOS Defold korzysta z mechanizmów planowania wątków dostępnych w danym systemie. Na nieobsługiwanych platformach silnik zapisuje ostrzeżenie w dzienniku i wykonuje obliczenia w wątku wywołującym. Za pomocą profilera porównaj wydajność gry przy włączonych i wyłączonych wątkach roboczych. Jeśli symulujesz tylko kilka obiektów, koszt zarządzania dodatkowymi wątkami i planowania ich pracy może spowolnić symulację.

## Zastrzeżenia i typowe problemy

Pełnomocnicy kolekcji
: Za pomocą pełnomocników kolekcji można załadować do silnika więcej niż jedną kolekcję najwyższego poziomu, czyli *świat gry*. W takiej sytuacji ważne jest, aby wiedzieć, że każda kolekcja najwyższego poziomu jest osobnym światem fizycznym. Interakcje fizyczne ([kolizje, wyzwalacze](/manuals/physics-messages) oraz [ray casty](/manuals/physics-ray-casts)) zachodzą wyłącznie między obiektami należącymi do tego samego świata. Dlatego nawet jeśli obiekty kolizji z dwóch światów wizualnie znajdują się dokładnie w tym samym miejscu, nie może między nimi dojść do żadnej interakcji fizycznej.

Kolizje nie są wykrywane
: Jeśli masz problemy z nieprawidłową obsługą lub wykrywaniem kolizji, koniecznie przeczytaj o [debugowaniu fizyki w podręczniku Debugging](/manuals/debugging-game-logic/#debugging-problems-with-physics).
