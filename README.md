# <img src="https://github.com/user-attachments/assets/b81b9503-948e-4cba-b0a1-f5f809588aad" width="48"> SwitchWave

> **Hardware-accelerated media player for Nintendo Switch, built on mpv and FFmpeg.**
> Fork by [Dimasick-git](https://github.com/Dimasick-git), based on [averne/SwitchWave](https://github.com/averne/SwitchWave).

[![Сборка / Build](https://github.com/Dimasick-git/SwitchWave/actions/workflows/build.yml/badge.svg)](https://github.com/Dimasick-git/SwitchWave/actions/workflows/build.yml)
[![Последний релиз / Latest Release](https://img.shields.io/github/v/release/Dimasick-git/SwitchWave?label=релиз)](https://github.com/Dimasick-git/SwitchWave/releases/latest)
[![Лицензия / License](https://img.shields.io/github/license/Dimasick-git/SwitchWave)](LICENSE)

---

## О проекте

**SwitchWave** — аппаратно-ускоренный медиаплеер для Nintendo Switch на базе [mpv](https://mpv.io/) и [FFmpeg](https://ffmpeg.org/). Этот форк включает русскую локализацию интерфейса.

---

## Скриншоты

<p float="center">
    <img src="https://github.com/user-attachments/assets/09aed446-148a-4276-8b07-336890c224a3" width="413" />
    <img src="https://github.com/user-attachments/assets/6e354511-47bc-4898-881c-348d5a9e6fbc" width="413" />
    <img src="https://github.com/user-attachments/assets/b86eb7c6-4229-46c6-8709-86d1a6ee8eed" width="413" />
    <img src="https://github.com/user-attachments/assets/70f4be3e-fa1e-434a-b76c-4fb6b671f80e" width="413" />
</p>

---

## Возможности

### Видео
- Аппаратное декодирование:
  - MPEG1/2/4 и VC1/WMV3
  - H.264/AVC (10+ бит — без аппаратного ускорения)
  - H.265/HEVC (12+ бит — без аппаратного ускорения)
  - VP8/VP9 (10+ бит — без аппаратного ускорения)
- AV1 декодируется программно с помощью dav1d.
- Воспроизведение до **4K60fps** через кастомный бэкенд [deko3d](https://github.com/devkitPro/deko3d).
- Прямой рендеринг, постобработочные шейдеры, фильтры резкости и шумоподавления.

### Аудио
- Вывод через нативные API Nintendo, поддержка до **5.1 surround**.
- Регулировка громкости, задержки и микширования каналов.
- Приоритет русских аудиодорожек задаётся в `misc/mpv.conf`.

### Субтитры
- Поддержка ASS/SSA через libass и загрузка внешних файлов субтитров.
- Регулировка размера, позиции, задержки и FPS.

### Сеть и хранилище
- Потоковое воспроизведение через HTTP/S, Samba, NFS и SFTP.
- Внешние USB-накопители через [libusbhsfs](https://github.com/DarkMatterCore/libusbhsfs) и карта памяти SD.

### Интерфейс
- Русский интерфейс на базе [ImGui](https://github.com/ocornut/imgui).
- Панель воспроизведения с главами и состоянием кэша; меню настроек видео, аудио и субтитров.
- Консоль mpv, история файлов и сохранение позиции воспроизведения.
- Сенсорные жесты для перемотки, регулировки яркости и громкости.

---

## Установка

1. Скачайте [последний релиз](https://github.com/Dimasick-git/SwitchWave/releases/latest).
2. Распакуйте архив в корень SD-карты, объединив папки без перезаписи существующих файлов.
3. Запустите SwitchWave через hbmenu.

### Настройка

- Сетевые ресурсы настраиваются в приложении: **Настройки → Сеть**.
- Параметры mpv можно изменить во встроенном редакторе на вкладке **Редактор**.
- Большинство параметров воспроизведения доступны в меню плеера (`Y`).
- Справочник по параметрам mpv: [mpv.io/manual](https://mpv.io/manual/master/).

---

## Управление

### Воспроизведение

| Действие | Кнопка |
|----------|--------|
| Выход | `+` |
| Пауза / воспроизведение | `A` или `X` |
| Перемотка ±5 сек | `L` / `R` |
| Перемотка ±60 сек | `ZL` / `ZR` |
| Переключение глав | `ZL`/`ZR` + `↑`/`↓` |
| Скриншот | `Стик L` или `Стик R` |
| Показать панель воспроизведения | `↑` / `↓` |
| Скрыть панель воспроизведения | `B` |
| Открыть меню | `Y` |
| Открыть консоль | `-` |

### Сенсорное управление

| Жест | Действие |
|------|----------|
| Горизонтальное скольжение | Перемотка |
| Скольжение по правой стороне | Громкость |
| Скольжение по левой стороне | Яркость |

---

## Сборка

### Docker (рекомендуется)

```sh
./build-docker.sh
```

Скрипт собирает зависимости и приложение в Docker; результат сохраняется в `build/`.

Для сборки с GIMP 3:

```sh
GIMP_VERSION=3 ./build-docker.sh
```

### Вручную

1. Установите окружение [devkitPro](https://devkitpro.org/wiki/devkitPro_pacman) для разработки homebrew-приложений Nintendo Switch.
2. Установите пакеты:
   ```
   switch-bzip2 switch-dav1d switch-freetype switch-glm switch-harfbuzz
   switch-libarchive switch-libass switch-libfribidi switch-libjpeg-turbo
   switch-libpng switch-libwebp switch-curl switch-libssh2 switch-mbedtls
   switch-ntfs-3g switch-lwext4 switch-pkg-config dkp-meson-scripts
   dkp-toolchain-vars
   ```
3. Установите [GIMP](https://www.gimp.org/) (версия 2 или 3).
4. Соберите и установите [libusbhsfs](https://github.com/DarkMatterCore/libusbhsfs) в GPL-версии.
5. Соберите [libsmb2](misc/libsmb2/) и [libnfs](misc/libnfs/).
6. Настройте и соберите зависимости:
   ```sh
   make configure-ffmpeg && make build-ffmpeg -j$(nproc)
   make configure-uam && make build-uam
   make configure-mpv && make build-mpv
   ```
7. Соберите приложение:
   ```sh
   make dist -j$(nproc)
   ```

---

## Система локализации

Локализация выбирается во время компиляции. Русский язык используется по умолчанию.

- `src/i18n.hpp` — выбор языка.
- `src/i18n/ru.hpp` — русские строки.
- `src/i18n/en.hpp` — английские строки.

Чтобы собрать интерфейс на английском, добавьте флаг `-DSWITCHWAVE_LANG=0` в `CXXFLAGS` в `Makefile`.

---

## Разработка

Основные каталоги и файлы исходного кода:

```
src/
├── main.cpp           — точка входа, основной цикл
├── context.cpp/.hpp   — конфигурация, настройки, файловые системы
├── libmpv.cpp/.hpp    — привязки к libmpv
├── render.cpp/.hpp    — рендеринг через deko3d
├── waves.cpp/.hpp     — визуализация аудио
├── i18n.hpp           — система локализации
├── i18n/
│   ├── ru.hpp         — русские строки
│   └── en.hpp         — английские строки
├── ui/
│   ├── ui_main_menu   — главное меню
│   ├── ui_explorer    — файловый проводник
│   └── ui_player      — интерфейс плеера
└── fs/
    ├── fs_smb         — Samba
    ├── fs_nfs         — NFS
    ├── fs_sftp        — SFTP
    ├── fs_http        — HTTP/S
    ├── fs_ums         — USB
    └── fs_recent      — история
```

---

## Авторы и благодарности

- **[averne](https://github.com/averne)** — автор оригинального SwitchWave.
- **[Dimasick-git](https://github.com/Dimasick-git)** — русская локализация и изменения в этом форке.
- **[Behemoth](https://github.com/HookedBehemoth)** — метод перехвата кнопки скриншота.
- **[ViRb3](https://github.com/ViRb3)** — поддержка HTTP/S (v1.1.0).

---

## Лицензия

Проект распространяется по лицензии **GNU GPL v3.0**. Подробности — в файле [LICENSE](LICENSE).

<!--RYAZHENKA-ECOSYSTEM-->

## Экосистема Ryazhenka

[![Ryazhenka CFW](https://img.shields.io/badge/Ryazhenka-CFW-c55a2b?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka)
[![экосистема все проекты](https://img.shields.io/badge/%D1%8D%D0%BA%D0%BE%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%B2%D1%81%D0%B5%20%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-3e6b48?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dimasick-git/Ryzhenka#-экосистема)
[![Telegram сообщество](https://img.shields.io/badge/Telegram-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Ryazhenkacfw)

**SwitchWave** — часть **Ryazhenka CFW**, раздел «Приложения».

- Карта связей и список проектов — в [хабе Ryzhenka](https://github.com/Dimasick-git/Ryzhenka#-экосистема).

EN: part of the [Ryazhenka CFW](https://github.com/Dimasick-git/Ryzhenka) ecosystem for Nintendo Switch.

<!--/RYAZHENKA-ECOSYSTEM-->
