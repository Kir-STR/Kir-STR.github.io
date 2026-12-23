# Kir-STR.github.io

Личный сайт на GitHub Pages: <https://kir-str.github.io/>. Сборка — встроенный Jekyll GitHub Pages, тема `minima`, публикуется из ветки `main`.

## Устройство

- `index.md` — главная. Список инструкций строится сам: в него попадает каждая страница с `guide: true` во front matter, новые сверху (по `date`).
- `<slug>/index.md` и `<slug>/img/` — инструкция. Генерируется из заметки Obsidian, руками не править: правки делаются в заметке.
- `scripts/obsidian2pages.mjs` — конвертер заметки Obsidian в страницу сайта.

## Опубликовать или обновить инструкцию

Оригинал инструкции — заметка в Obsidian. После правки:

```bash
node scripts/obsidian2pages.mjs "<путь к заметке>.md" <slug>
git add -A && git commit -m "<что изменилось>" && git push
```

Через минуту-две страница обновится на сайте.

Скрипт:

- переводит вставки `![[картинка.png|подпись|650]]` (подпись становится alt), выноски `> [!info]`, свёрнутые выноски `> [!example]-` и ссылки `[[#Заголовок]]` в обычный Markdown;
- копирует картинки в `<slug>/img/`;
- берёт заголовок страницы из строки `# …` заметки;
- сохраняет остальные поля front matter существующей страницы (`description`, `date`).

Картинки ищутся так же, как их находит Obsidian: путь от корня хранилища, путь от папки заметки или имя файла (короткая ссылка, которую Obsidian пишет после переносов). Корнем считается папка заметки. Если картинки лежат вне её, укажите корень хранилища ключом `--vault <папка>`.

Опубликованные инструкции (исходники — в личной части хранилища, `my/1.Projects/social-capital/guides/<slug>/`, рядом с картинками в `img/`):

| slug | Заметка в Obsidian |
| --- | --- |
| `claudian-mimo` | `my/1.Projects/social-capital/guides/claudian-mimo/Инструкция MiMo.md` |
| `pishi` | `my/1.Projects/social-capital/guides/pishi/Инструкция pishi.md` |
| `logic` | `my/1.Projects/social-capital/guides/logic/Инструкция logic.md` |
| `cross-model-review` | `my/1.Projects/social-capital/guides/cross-model-review/Инструкция cross-model-review.md` |
