---
title: Розробка застосунків Defold для платформи Windows
brief: У цьому посібнику описано, як збирати й запускати застосунки Defold у Windows
---

# Розробка для Windows {#windows-development}

Розробка застосунків Defold для платформи Windows — простий процес, що потребує врахування лише кількох особливостей.

## Графічні бекенди {#graphics-backends}

Починаючи з Defold 1.14.2, збірки для Windows типово використовують DirectX 12 (**DX12**). У версії 1.14.1 типово використовується OpenGL. Щоб вибрати OpenGL, Vulkan або DX12, скористайтеся **Graphics (Windows)** у [маніфесті застосунку](/manuals/app-manifest/#graphics). Стандартна збірка містить лише DX12. Щоб додати запасний бекенд, виберіть комбінований варіант, наприклад **OpenGL & DX12**. Щоб після оновлення й далі використовувати OpenGL, явно виберіть **OpenGL**. Якщо графічна підсистема не запускається, під час автоматичного вибору рушій може спробувати інший включений до збірки бекенд. Примусовий вибір бекенду за допомогою `--graphics-adapter` вимикає цю можливість.

Стандартний рушій із DX12 потребує Windows 10 або новішої версії, графічного пристрою й драйвера з підтримкою DirectX 12. Для попередніх версій Windows із [таблиці підтримки середовища виконання рушія](/faq/#q-what-platforms-does-defold-run-on) виберіть лише **OpenGL** у **Graphics (Windows)** і заново спакуйте гру. У цих системах стандартний рушій лише з DX12 не працює. Комбінована збірка **OpenGL & DX12** дає змогу перейти на запасний бекенд на системах із середовищем виконання DX12, якщо цього потребує графічний пристрій. Для систем без цього середовища виберіть лише OpenGL.

## Налаштування проєкту {#project-settings}

Специфічні для Windows налаштування застосунку задаються в [розділі Windows](/manuals/project-settings/#windows) файлу налаштувань *game.project*.

## Значок застосунку {#application-icon}

Значок застосунку для гри у Windows має бути у форматі .ico. Ви можете легко створити файл .ico з файлу .png за допомогою онлайн-інструмента, наприклад [ICOConvert](https://www.icoconverter.com/) або [AConvert](https://www.aconvert.com/icon/png-to-ico/). Завантажте зображення й використовуйте щонайменше такі розміри значків: 16x16, 24x24, 32x32, 48x48, 256x256.

Джерело: [Microsoft — створення значків застосунків Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### Локальне створення файлу .ico за допомогою пакета програм ImageMagick. {#creating-ico-file-locally-using-imagemagick-software-suite}
[ImageMagick](https://www.imagemagick.org/) — безкоштовний пакет програм із відкритим вихідним кодом для редагування й обробки цифрових зображень.

1. Установіть ImageMagick
  * Linux: установіть за допомогою `apt`
```
sudo apt install imagemagick
```
  * Windows: завантажте з [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows):
  * macOS: установіть за допомогою `brew`:
```
brew install imagemagick
```

2. Підготуйте значок у форматі PNG.
3. Перетворіть PNG на ICO за допомогою інструмента [convert](https://www.imagemagick.org/script/convert.php):
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## Поширені запитання {#faq}
:[Поширені запитання про Windows](../shared/windows-faq.md)
