# HUDline

**A Steam-style OSD line for any game — one line, every launcher.**

Русский · [English](#english)

[![HUDline — строка OSD в стиле Steam Overlay для любой игры](docs/social-preview.png)](https://godofslaves.github.io/HUDline/)

**[Открыть редактор в браузере →](https://godofslaves.github.io/HUDline/)**

Оверлей Steam показывает кадры только в играх Steam. Всё остальное — Epic, GOG,
Battle.net, обычный `.exe` с рабочего стола — остаётся без счётчика или обзаводится
своим, непохожим. HUDline даёт одну строку, которая выглядит одинаково везде: тот же
шрифт, тот же размер, то же место на экране, из какого бы лаунчера игра ни запускалась.

Строка собрана по образцу оверлея Steam и работает на сенсорах
[FPS Monitor](https://fpsmon.com/) — программы, которая умеет рисовать поверх любой игры.

![Строка в игре](docs/row-in-game.png)

```
FPS 60 ↓15 ↑538 | CPU 19 % 62 °C | GPU 22 % 43 °C 3.2 /12.0 GB | RAM 14.3 /32.0 GB | TIME 12:51
```

## Скачать

**[Открыть редактор в браузере →](https://godofslaves.github.io/HUDline/)** — ничего
устанавливать не нужно, страница откроется прямо из GitHub Pages. Файл сцены при этом
скачивается вам в «Загрузки»: страница работает на вашей машине, наружу ничего не уходит.

**[HUDline.zip](https://github.com/godOFslaves/HUDline/releases/latest/download/HUDline.zip)** — два файла,
`index.html` и `HUDline.json`. Распакуйте в любую папку; редактор откроется двойным щелчком
и без интернета.

Ни GitHub Actions, ни установщика, ни зависимостей: собранный архив весит меньше 60 КБ.
Если менять ничего не хотите — берите один `HUDline.json` из архива и пропускайте
редактор. Права администратора не нужны, папка сцен доступна на запись обычному пользователю.

## Установка

1. Откройте редактор: [онлайн](https://godofslaves.github.io/HUDline/) или `index.html`
   из архива двойным щелчком — сетевых запросов в самом файле нет.
2. Поправьте строку под себя и нажмите **Скачать HUDline.json**.
3. Положите файл в `C:\ProgramData\FPSMonitor\Scenes\`.
4. Перезапустите FPS Monitor — сцены читаются только при старте.
5. Выберите сцену **HUDline** в списке сцен программы.
6. В игре нажмите <kbd>F11</kbd>. Если игра запускалась раньше — перезапустите её.

## Настройка под свою машину

![Редактор](docs/editor.png)

**Видеопамять.** Полного объёма VRAM нет ни сенсором, ни макросом. Ёмкость — статичный
параметр, и HWInfo (на его данных работает FPS Monitor) сознательно не отдаёт её как
сенсор. Поэтому знаменатель `/ 12.0 GB` — вписанное число, один раз под свою карту:

```powershell
nvidia-smi --query-gpu=memory.total --format=csv
```

Ответ вида `12282 MiB`; делим на 1024 — получаем `12.0`. Без NVIDIA: диспетчер задач →
«Производительность» → «Графический процессор» → «Выделенная память графического
процессора». Или GPU-Z, поле *Memory Size*.

**Оперативная память.** Здесь наоборот: полный объём есть живым сенсором `PHYS_TOTAL`,
поэтому он и стоит в знаменателе — `14.3 / 32.0 GB` подхватывается само.

## Почему раскладка именно такая

- **Каждая часть на фиксированных координатах.** FPS Monitor игнорирует выравнивание
  у групп сенсоров, а склеить части нечем — формул в программе нет.
- **Ширина слота — под худший случай.** FPS — 24 px, потому что кадров бывает и 6,
  и 1562; загрузка CPU — 64 px под `100 % 100 °C`. Слот уже значения не сдвинет
  соседей, а наложит цифры друг на друга.
- **Кегль и цвета замерены по эталону,** а не подобраны: значения `#B0B0B0`,
  подписи `#C17C7C` / `#ADAD6F` / `#51A465` / `#987DB9`, высота заглавных 8 px.
- **Знаменатель VRAM — текст, RAM — сенсор.** См. выше.

## Безопасность

Один HTML без библиотек и один JSON. Ничего не скачивается и никуда не отправляется:
в странице нет ни одного сетевого вызова, ни CDN, ни счётчиков. Проверяется поиском
по файлу — `http`, `fetch`, `eval`.

Страница, открытая двойным щелчком, принципиально не может писать на диск: браузер
выдаёт ей `origin: null` и отклоняет запрос доступа к папке. Поэтому файл скачивается,
а кладёте его вы. Это не недоделка, а единственный путь без локального сервера.

## Что проверено, а что нет

Проверено вживую на Windows 11, RTX 4070, FPS Monitor и Factorio: сенсоры
`FPS_CURRENT`/`FPS_MIN`/`FPS_MAX`, `CPUA_LOAD`/`CPUA_PACKAGE_TEMP`,
`GPU_CORE_LOAD`/`GPU_CORE_TEMP`, `GPU_MEM_USAGE` (гигабайты, не проценты),
`PHYS_LOAD`/`PHYS_TOTAL`; макросы `${GPU0}`, `${GPU0_MEM}`, `${RAM_TOTAL}` и прочие;
поведение выравнивания; наложение перекрывающихся коробок элементов.

Не проверено: разрешения кроме 2560×1440 (сцена центрируется по этому числу),
несколько мониторов, карты AMD, старые сборки FPS Monitor.

## Лицензия

MIT. Автор — [godOFslaves](https://github.com/godOFslaves).

---

## English

The Steam overlay shows frame rate in Steam games only. Everything else — Epic, GOG,
Battle.net, a plain `.exe` launched from the desktop — shows nothing, or gets some other
counter that looks different. HUDline is a single line that looks identical everywhere:
same font, same size, same position, whichever launcher started the game.

Built to match the Steam overlay and driven by [FPS Monitor](https://fpsmon.com/) sensors.

### Install

![Editor, English UI](docs/editor-en.png)

**[Open the editor in your browser →](https://godofslaves.github.io/HUDline/)** — nothing to
install; the page runs on your machine, so the HTML file keeps working with no internet.

**[Download HUDline.zip](https://github.com/godOFslaves/HUDline/releases/latest/download/HUDline.zip)** —
`index.html` and `HUDline.json`. Unpack anywhere.

1. Open the editor: [online](https://godofslaves.github.io/HUDline/) or `index.html` from the
   archive — the file itself makes no network calls.
2. Tweak the line and click **Download HUDline.json**.
3. Put the file into `C:\ProgramData\FPSMonitor\Scenes\`.
4. Restart FPS Monitor — it reads scenes at startup only.
5. Select the **HUDline** scene in the program.
6. Press <kbd>F11</kbd> in game; restart the game if it was already running.

If you do not need changes, skip the editor and use `HUDline.json` from the archive as is.
No installer, no admin rights, no dependencies: the archive is under 60 KB.

### Configuration

**VRAM.** Neither a sensor nor a macro exposes total video memory — capacity is static
and HWInfo (which drives FPS Monitor sensors) deliberately keeps it out. The denominator
`/ 12.0 GB` is a typed constant; get yours from
`nvidia-smi --query-gpu=memory.total --format=csv` (12282 MiB → `12.0`), Task Manager
(“Dedicated GPU memory”) or GPU-Z (*Memory Size*).

**RAM.** The opposite case: total size is a live sensor (`PHYS_TOTAL`) and is used by
default, so `14.3 / 32.0 GB` updates itself.

### Why the layout looks like this

Fixed coordinates because alignment is ignored on sensor groups and there are no
formulas to glue parts together. Slot widths sized for the worst case (FPS can read 6 or
1562; CPU load can read `100 % 100 °C`). Font size and colours measured against the
reference screenshot, not guessed. VRAM denominator typed, RAM denominator live.

### Security

One HTML file with no libraries and one JSON. No network calls, no CDN, no analytics —
search the file for `http`, `fetch`, `eval` to confirm. A page opened from disk cannot
write to your folders (the browser assigns `origin: null`), which is why the file is
downloaded and moved by hand instead of installed by a script.

### Tested

Live on Windows 11, RTX 4070, FPS Monitor and Factorio: the sensors and macros listed
above, alignment behaviour, overlap of colliding element boxes, reference sizes and
colours. Not tested: resolutions other than 2560×1440, multiple monitors, AMD cards,
older FPS Monitor builds.

### Licence

MIT. By [godOFslaves](https://github.com/godOFslaves).
