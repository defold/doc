---
title: Розробка в Defold для платформи Android
brief: У цьому посібнику описано, як збирати й запускати застосунки Defold на пристроях Android
---

# Розробка для Android {#android-development}

На пристроях Android можна вільно запускати власні застосунки. Зібрати версію гри та скопіювати її на пристрій Android дуже просто. У цьому посібнику пояснено кроки пакування гри для Android. Під час розробки часто зручніше запускати гру через [застосунок для розробки](/manuals/dev-app), оскільки він дає змогу виконувати гаряче перезавантаження вмісту й коду безпосередньо на пристрої.

## Процес підписування для Android і Google Play {#android-and-google-play-signing-process}

Android вимагає, щоб усі APK були підписані цифровим підписом із використанням сертифіката перед установленням або оновленням на пристрої. Якщо ви використовуєте Android App Bundles, потрібно підписати лише пакет застосунку перед завантаженням у Play Console, а про решту подбає [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play). Однак ви також можете вручну підписати застосунок для завантаження в Google Play, інші магазини застосунків або для розповсюдження поза магазинами.

Коли ви створюєте пакет застосунку Android у редакторі Defold або за допомогою [засобу командного рядка](/manuals/bob), можна вказати сховище ключів (keystore), що містить ваш сертифікат і ключ, та пароль до нього. Їх буде використано для підписування застосунку. Якщо цього не зробити, Defold створить налагоджувальне сховище ключів і використає його для підписування пакета застосунку.

::: important
**Ніколи** не завантажуйте застосунок у Google Play, якщо його підписано за допомогою налагоджувального сховища ключів. Завжди використовуйте окреме сховище ключів, яке ви створили самостійно.
:::

## Створення сховища ключів {#creating-a-keystore}

::: sidenote
Defold використовує сховище ключів для підписування застосунків Android. [Докладнішу інформацію наведено в цьому дописі на форумі](https://forum.defold.com/t/upcoming-change-to-the-android-build-pipeline/66084).
:::

Сховище ключів можна створити [за допомогою Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key) або в терміналі чи командному рядку:

```bash
keytool -genkey -v -noprompt -dname "CN=John Smith, OU=Area 51, O=US Air Force, L=Unknown, ST=Nevada, C=US" -keystore mykeystore.keystore -storepass 5Up3r_53cR3t -alias myAlias -keyalg RSA -validity 9125
```

Ця команда створить файл сховища ключів із назвою `mykeystore.keystore`, що міститиме ключ і сертифікат. Доступ до ключа й сертифіката буде захищено паролем `5Up3r_53cR3t`. Ключ і сертифікат будуть дійсними протягом 25 років (9125 днів). Створені ключ і сертифікат матимуть псевдонім `myAlias`.

::: important
Обов’язково зберігайте сховище ключів і відповідний пароль у безпечному місці. Якщо ви самостійно підписуєте й завантажуєте застосунки в Google Play та втратите сховище ключів або пароль до нього, ви не зможете оновити застосунок у Google Play. Щоб уникнути цього, можна скористатися Google Play App Signing і доручити Google підписувати ваші застосунки.
:::


## Створення пакета застосунку Android {#creating-an-android-application-bundle}

У редакторі можна легко створити самостійний пакет застосунку для вашої гри. Перед пакуванням можна вказати піктограми застосунку, задати код версії тощо у [файлі налаштувань проєкту](/manuals/project-settings/#android) *game.project*.

Щоб створити пакет, виберіть у меню <kbd>Project ▸ Bundle... ▸ Android Application...</kbd>.

Якщо ви хочете, щоб редактор автоматично створював випадкові налагоджувальні сертифікати, залиште поля *Keystore* і *Keystore password* порожніми:

![Підписування пакета Android](images/android/sign_bundle.png)

Якщо ви хочете підписати пакет за допомогою певного сховища ключів, укажіть *Keystore* і *Keystore password*. Файл *Keystore* повинен мати розширення `.keystore`, а пароль має зберігатися в текстовому файлі з розширенням `.txt`. Також можна вказати *Key password*, якщо ключ у сховищі має інший пароль, ніж саме сховище:

![Підписування пакета Android](images/android/sign_bundle2.png)

Defold підтримує створення файлів APK і AAB. Виберіть APK або AAB у розкривному списку *Bundle Format*.

Після налаштування пакета застосунку натисніть <kbd>Create Bundle</kbd>. Після цього вам буде запропоновано вказати місце на комп’ютері, де буде створено пакет.

![Файл пакета застосунку Android](images/android/apk_file.png)

### Оцінювання розміру завантаження з Google Play {#estimating-the-google-play-download-size}

Google Play не передає гравцям файл *`.aab`*. Він створює APK, оптимізовані для кожної конфігурації пристрою, тому обсяг даних, які завантажує гравець, менший за розмір *`.aab`* або універсального *`.apk`*. Установіть прапорець *Estimate download size* у діалоговому вікні Bundle, щоб отримати оцінку розміру завантаження під час створення пакета. Оцінювання працює для обох форматів пакета — APK і AAB.

![Оцінювання розміру завантаження](images/android/sign_bundle.png)

Оцінка виводиться в консоль:

```
Estimated Play Store download size: 18.2 MB - 25.0 MB (arm64-v8a: 25.0 MB, armeabi-v7a: 18.2 MB - 18.9 MB)
```

Вона також зберігається у файлі `download_size.json` у вихідному каталозі пакета. Файл містить мінімальний і максимальний розмір завантаження в байтах для всіх конфігурацій пристроїв, а також такий самий діапазон для кожної архітектури процесора:

```json
{
  "min" : 18208826,
  "max" : 25009450,
  "abis" : {
    "arm64-v8a" : { "min" : 25009448, "max" : 25009450 },
    "armeabi-v7a" : { "min" : 18208826, "max" : 18908828 }
  }
}
```

Під час пакування з командного рядка передайте шлях до файлу звіту в [Bob](/manuals/bob) за допомогою `--download-size-report <path>`. Це корисно для відстеження змін розміру завантаження вашої гри з часом у процесі безперервної інтеграції.

Оцінка обчислюється за допомогою [bundletool](https://developer.android.com/tools/bundletool) на основі APK, які Google Play створив би з вашого пакета та які підписано тим самим сховищем ключів. Їх створення триває приблизно стільки ж, скільки створення файлу *`.aab`*, тому типово оцінювання вимкнено. Якщо оцінювання завершується невдало, виводиться попередження, а пакет створюється як звичайно, але файл звіту не записується.

:[Варіанти збірки](../shared/build-variants.md)

### Установлення пакета застосунку Android {#installing-an-android-application-bundle}

#### Установлення APK {#installing-an-apk}

Файл *`.apk`* можна скопіювати на пристрій за допомогою засобу `adb` або завантажити в Google Play через [консоль розробника Google Play](https://play.google.com/apps/publish/).

:[Android ADB](../shared/android-adb.md)

```
$ adb install Defold\ examples.apk
4826 KB/s (18774344 bytes in 3.798s)
  pkg: /data/local/tmp/my_app.apk
Success
```

#### Установлення APK за допомогою редактора {#installing-an-apk-using-editor}

Ви можете встановити й запустити файл *`.apk`* за допомогою прапорців «Install on connected device» і «Launch installed app» у діалоговому вікні Bundle редактора:

![Установлення та запуск APK](images/android/install_and_launch.png)

Для роботи цієї функції потрібно встановити *ADB* й увімкнути *USB debugging* на під’єднаному пристрої. Якщо редактор не може визначити місце встановлення засобу командного рядка ADB, його потрібно вказати в [Preferences](/manuals/editor-preferences/#tools).

#### Установлення AAB {#installing-an-aab}

Файл *.aab* можна завантажити в Google Play через [консоль розробника Google Play](https://play.google.com/apps/publish/). Також можна створити файл *`.apk`* із файлу *.aab* для локального встановлення за допомогою [Android bundletool](https://developer.android.com/studio/command-line/bundletool).

## Системні трасування продуктивності {#system-performance-traces}

У налагоджувальній збірці для Android можна [записати системне трасування Perfetto](/manuals/profiling/#android-perfetto-system-traces) та дослідити планування завдань на процесорі, графічні події та доступні дані GPU.

## Вирізи дисплея {#display-cutouts}

`window.get_reserved_areas()` повертає прямокутники вирізів дисплея на Android 9 (API level 28) і новіших версіях. Якщо потрібен безпечний прямокутник для компонування, використовуйте `window.get_safe_area()`. Про одиниці координат, поведінку на непідтримуваних платформах і оновлення компонування після зміни цих областей див. розділ [Зарезервовані області екрана](/manuals/porting-guidelines/#reserved-screen-areas).

## Зменшення коду Java та ресурсів Android за допомогою R8 {#shrinking-java-code-with-r8}

R8 зменшує розмір коду Java шляхом вилучення невикористаного коду, оптимізації й обфускації. У Defold 1.14.0 і новіших версіях із сумісним сервером збирання Extender він також вилучає невикористані ресурси Android, зокрема макети, графічні та необроблені ресурси, які надають розширення та їхні залежності для Android. R8 не обробляє ігрові ресурси Defold в архіві гри.

### Увімкнення R8 {#enabling-r8}

Виберіть `/builtins/manifests/android/dmengine.keep` у **Android ▸ R8 Keep Rules** у *game.project*. Так ви безпосередньо застосуєте стандартні правила Defold:

```ini
[android]
r8_keep_rules = /builtins/manifests/android/dmengine.keep
```

Переконайтеся, що кожне розширення з кодом Java надає файл `.keep` для класів, потрібних йому під час виконання. Під час збирання правила розширень об’єднуються з вибраними правилами проєкту. Після ввімкнення R8 перевірте збірку випуску на пристрої.

Якщо залишити **R8 Keep Rules** порожнім, використовується D8 без вилучення невикористаного коду. Увімкнення R8 задіює сервіс збирання нативних розширень навіть для проєкту без нативних розширень.

Вилучення невикористаних ресурсів Android вмикається тим самим налаштуванням **R8 Keep Rules**; окремого налаштування проєкту для цього немає. У старіших SDK Defold R8 вилучає лише невикористаний код.

### Додавання правил до розширення {#adding-rules-to-an-extension}

Правила збереження для розширення мають розташовуватися в його каталозі `manifests/android`, поряд із `build.gradle`. Про додавання файлу та збереження класів Java розширення читайте в розділі [Правила збереження R8 для розширень Android](/manuals/extensions/#r8-keep-rules-for-android).

### Збереження ресурсів Android {#keeping-android-resources}

Для ресурсів, які шукають динамічно за іменем, можуть знадобитися явні правила збереження. Для ресурсів Android використовується файл XML із `tools:keep`, окремий від правил `.keep` для класів Java. Наприклад, розширення може зберегти необроблений ресурс із назвою `dynamic_data`, додавши `/myextension/res/android/res/raw/com_example_myextension_keep.xml`:

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/dynamic_data" />
```

Використовуйте унікальне ім’я файлу XML із правилами збереження для кожного розширення, щоб уникнути конфліктів. Значення `tools:keep` приймає розділений комами список імен ресурсів і підтримує символи підстановки `*`. Докладніше читайте в [документації Android щодо правил збереження ресурсів](https://developer.android.com/topic/performance/app-optimization/customize-which-resources-to-keep). Після ввімкнення R8 перевірте функції, які динамічно завантажують ресурси, у збірці випуску.

### Збереження таблиці відповідностей обфускації {#keeping-the-obfuscation-mapping}

Увімкніть **Generate debug symbols** у діалоговому вікні пакування для Android або передайте Bob параметр `--with-symbols`, щоб зберегти файл `mapping.txt` R8, якщо його створено під час збирання. Наприклад, із каталогу проєкту:

```sh
java -jar bob.jar --platform arm64-android --variant release \
  --with-symbols --bundle-output build/android \
  resolve build bundle
```

Таблиця відповідностей зберігається як `<binary-name>.apk.symbols/mapping.txt` поряд зі створеним APK або AAB. Наприклад, для проєкту з назвою `My Game` наведена вище команда створить `build/android/MyGame/MyGame.apk.symbols/mapping.txt`.

Зберігайте файл відповідностей разом із тим самим випуском, для якого його створено. Він зіставляє обфусковані назви Java з початковими для інтерпретації трасувань стека; таблиця з іншої збірки може дати неправильні результати.

## Дозволи {#permissions}

Для роботи всіх функцій рушію Defold потрібна низка дозволів. Дозволи визначено в `AndroidManifest.xml`, указаному у [файлі налаштувань проєкту](/manuals/project-settings/#android) *game.project*. Докладніше про дозволи Android можна прочитати в [офіційній документації](https://developer.android.com/guide/topics/permissions/overview). Стандартний маніфест запитує такі дозволи:

### android.permission.INTERNET і android.permission.ACCESS_NETWORK_STATE (рівень захисту: normal) {#androidpermissioninternet-and-androidpermissionaccess_network_state-protection-level-normal}
Дають застосункам змогу відкривати *мережеві сокети* й отримувати інформацію про мережі. Ці дозволи потрібні для доступу до інтернету. ([Офіційна документація Android](https://developer.android.com/reference/android/Manifest.permission#INTERNET)) і ([Офіційна документація Android](https://developer.android.com/reference/android/Manifest.permission#ACCESS_NETWORK_STATE)).

### android.permission.WAKE_LOCK (рівень захисту: normal) {#androidpermissionwake_lock-protection-level-normal}
Дає змогу використовувати PowerManager WakeLocks, щоб запобігати переходу процесора в режим сну або затемненню екрана. Цей дозвіл потрібний, щоб тимчасово запобігати переходу пристрою в режим сну під час отримання push-сповіщення. ([Офіційна документація Android](https://developer.android.com/reference/android/Manifest.permission#WAKE_LOCK))


## Використання AndroidX {#using-androidx}
AndroidX — це значне вдосконалення початкової бібліотеки Android Support Library, яка більше не підтримується. Пакети AndroidX повністю замінюють Support Library, забезпечуючи ті самі можливості та пропонуючи нові бібліотеки. Більшість розширень Android на [порталі ресурсів](/assets) підтримують AndroidX. Якщо ви не хочете використовувати AndroidX, ви можете явно вимкнути його на користь старої Android Support Library, установивши прапорець `Use Android Support Lib` у [маніфесті застосунку](https://defold.com/manuals/app-manifest/).

![](images/android/enable_supportlibrary.png)

## Поширені запитання {#faq}
:[Поширені запитання про Android](../shared/android-faq.md)
