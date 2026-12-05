# itmo-design-hackathon

Доклад для ITMO Design Hackathon на Slidev в киберпанк-оформлении.
Базовая тема — копия `slidev-theme-vzhyx` в `./slidev-theme-vzhyx` (шрифт
JetBrains Mono), всё киберпанк-оформление лежит в самой колоде.

На GitHub Pages две версии:

- <https://dreamshaded.github.io/itmo-design-hackathon/> — основная,
  редизайн из `redesign/`;
- <https://dreamshaded.github.io/itmo-design-hackathon/v1/> — первая,
  киберпанк-колода из корня репо.

Деплой — `.github/workflows/deploy.yml` на каждый push в `main`: сначала
редизайн собирается в `dist/`, потом v1 в `dist/v1/`. Корневой `404.html`
на Pages принадлежит редизайну, поэтому глубокие ссылки работают только
у него (обычный history-роутинг). У v1 роутинг на хэшах
(`routerMode: hash`, ссылки вида `/v1/#/5`), иначе ссылка на слайд v1
открыла бы редизайн.

Репозиторий — сабмодуль монорепо `speech-and-reports`. Скрипт `pnpm dev`
ходит в общий лаунчер `../scripts/slidev-dev.mjs`, поэтому работает только
внутри монорепо; в отдельном клоне запускай `pnpm exec slidev`.

```bash
pnpm install
pnpm dev       # или из корня монорепо: pnpm dev itmo-design-hackathon
pnpm build
pnpm export
```

## Редизайн (v2)

В `redesign/` лежит копия доклада с тем же контентом и заметками, но в
минималистичном оформлении: тёмный фон, палитра v1, шрифты Unbounded и
Onest (ставятся из npm через `@fontsource`, работают офлайн). Главный
акцент — компонент `Lens` на титуле: живое кольцо из цветов палитры на
WebGL-шейдере. Форма плывёт по 3D-шуму, выпуклости набухают и сходят, цвет
дрейфует. Без WebGL показывается запасное CSS-кольцо. На Pages это основная
версия, в корне сайта.

```bash
pnpm dev:v2    # http://localhost:3031/, можно параллельно с pnpm dev
pnpm build:v2 --base /itmo-design-hackathon/ --out ../dist
```

`--out` считается от папки колоды (`redesign/`), отсюда `../dist`.

Колода v2 — `theme: none`, всё оформление в `redesign/styles/main.css`,
layout'ы `mu-cover`, `mu-slide`, `mu-statement`, компоненты `Lens`,
`Progress`, `Exhibit` (фото с подсветкой из размытой копии кадра),
`PhotoStack`, `SplitText` (фраза проявляется по словам). Картинки
продублированы в `redesign/public/images/`: при правке картинки в v1 обнови
и копию.

Движение: переход между слайдами `mu-next | mu-prev` («наезд камеры» из
расфокуса, назад — зеркально); элементы по клику проявляются в три такта
(карточка, текст, точка-индикатор). Анимации идут только в показе и у
презентера: в обзоре и экспорте всё сразу на месте. `prefers-reduced-motion`
сводит всё к короткому fade, а линзу — к статичному кадру.

## Layout'ы

| Layout | Назначение | Фронтматтер |
| --- | --- | --- |
| `cp-cover` | обложка и финальный слайд: глитч-заголовок, сетка-пол | `event`, `date`, `tags` |
| `cp-chapter` | разделитель акта: контурный номер, «загрузка модуля» | `act`, `actTitle` (латиницей) |
| `cp-slide` | обычный слайд, по умолчанию контент сверху и по центру | `contentPos` (top/center/bottom), `contentAlign` (center/left) |
| `cp-cols` | две колонки, правая через `::right::` | `leftWidth`, `rightAlign` |

HUD (`components/HudChrome.vue`) показывает тег события, номер слайда
и прогресс.

## CSS-классы (`style.css`)

`.cards` + `.card` (`.ok` — жёлтый вывод, `.no` — маджента-проблема),
`.stat` + `.gnum`, `.flow` + `.arrow`, `.chip` (`.magenta`, `.yellow`),
`.term` (`.prompt`, `.done`), `.neon`, `img.shot`, `.id-card`,
`h2.pivot` (одна крупная фраза на слайде), `.fullscreen` (фраза на весь
слайд без заголовка), `.lead`, `.card-lead`,
`figure.photo` (фото под заголовком + `figcaption` с источником).

`.term` вешаем только на `<pre>`: внутри `<div>` компилятор Vue схлопывает
переводы строк, и терминал превращается в одну строку.

Ещё: `.fullscreen.final` (финальный призыв), `.cards.big` (крупные
карточки-тезисы), `.credits` (подпись с лицензиями).

Компонент `PhotoStack` (`components/PhotoStack.vue`) показывает фото по
одному раз в `interval` мс (по умолчанию 1000), с частичным наложением.
Таймер идёт только на активном слайде; в обзоре, презентере и экспорте
стопка видна целиком.

Палитра — CSS-переменные `--cp-*` в `:root` файла `style.css`.

## Источники картинок

- `punks.jpg` — lenta.ru; `drink.jpg` — vgazetepv.ru; `orgy.jpg` — zi.ua
  (взяты из статей, на которые ссылается `Speech.md`).
- `gachimuchi.jpg` — экспорт фрейма из Figma автора.
- `life-*.jpg` — Wikimedia Commons: бегун и балерина — CC0; дворник —
  Svetlov Artem, CC BY 4.0; врач — Shixart1985, CC BY 2.0. Обрезаны до 3:4.
Анимации глитча и курсора отключаются при `prefers-reduced-motion`.
