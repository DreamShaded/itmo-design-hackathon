# itmo-design-hackathon

Доклад для ITMO Design Hackathon на Slidev в киберпанк-оформлении.
Базовая тема — копия `slidev-theme-vzhyx` в `./slidev-theme-vzhyx` (шрифт
JetBrains Mono), всё киберпанк-оформление лежит в самой колоде.

Опубликован на GitHub Pages: <https://dreamshaded.github.io/itmo-design-hackathon/>.
Деплой — `.github/workflows/deploy.yml` на каждый push в `main`.

Репозиторий — сабмодуль монорепо `speech-and-reports`. Скрипт `pnpm dev`
ходит в общий лаунчер `../scripts/slidev-dev.mjs`, поэтому работает только
внутри монорепо; в отдельном клоне запускай `pnpm exec slidev`.

```bash
pnpm install
pnpm dev       # или из корня монорепо: pnpm dev itmo-design-hackathon
pnpm build
pnpm export
```

## Layout'ы

| Layout | Назначение | Фронтматтер |
| --- | --- | --- |
| `cp-cover` | обложка и финальный слайд: глитч-заголовок, сетка-пол | `event`, `date`, `tags` |
| `cp-chapter` | разделитель акта: контурный номер, «загрузка модуля» | `act`, `actTitle` (латиницей, идёт в HUD) |
| `cp-slide` | обычный слайд, по умолчанию контент сверху и по центру | `contentPos` (top/center/bottom), `contentAlign` (center/left) |
| `cp-cols` | две колонки, правая через `::right::` | `leftWidth`, `rightAlign` |

HUD (`components/HudChrome.vue`) сам показывает текущий акт
(`NODE_XX · actTitle` ближайшего предыдущего слайда с `act` во фронтматтере:
обычно `cp-chapter`, но подойдёт любой layout), номер слайда и прогресс.

## CSS-классы (`style.css`)

`.cards` + `.card` (`.ok` — жёлтый вывод, `.no` — маджента-проблема),
`.stat` + `.gnum`, `.flow` + `.arrow`, `.chip` (`.magenta`, `.yellow`),
`.term` (`.prompt`, `.done`), `.neon`, `img.shot`, `.id-card`,
`h2.pivot` (одна крупная фраза на слайде), `.fullscreen` (фраза на весь
слайд без заголовка), `.lead`, `.card-lead`,
`figure.photo` (фото под заголовком + `figcaption` с источником).

`.term` вешаем только на `<pre>`: внутри `<div>` компилятор Vue схлопывает
переводы строк, и терминал превращается в одну строку.

Палитра — CSS-переменные `--cp-*` в `:root` файла `style.css`.
Анимации глитча и курсора отключаются при `prefers-reduced-motion`.
