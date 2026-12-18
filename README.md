# PS 02 — HTML exercises

Офлайн-статический сайт из главной страницы и 25 отдельных страниц заданий.
Внешних зависимостей нет: только относительные пути, поэтому папку можно
заливать на GitHub Pages как есть.

## Структура

```
index.html
css/styles.css
section-1/assignment-01.html ... assignment-20.html
section-2/assignment-01.html ... assignment-05.html
```

## Репозиторий и GitHub Pages

- Репозиторий: https://github.com/David0961-hub/web-03-ps02-html-exercises
- Сайт: https://david0961-hub.github.io/web-03-ps02-html-exercises/

Статус проверен 18.12.2026 через `gh api repos/David0961-hub/web-03-ps02-html-exercises/pages`:
`status: built`, источник `main` / `/ (root)`, `html_url` совпадает с адресом выше.
По HTTP: корень — `200`, `css/styles.css` — `200`,
`section-1/assignment-01.html`, `section-1/assignment-20.html`,
`section-2/assignment-01.html`, `section-2/assignment-05.html` — все `200`.

## Как публиковалось (для повторения)

1. Содержимое папки лежит в корне репозитория, ветка `main`.

   ```bash
   cd 03-ps02-html-exercises
   git init
   git add .
   git commit -m "PS 02 HTML exercises"
   git branch -M main
   git remote add origin https://github.com/David0961-hub/web-03-ps02-html-exercises.git
   git push -u origin main
   ```

2. В репозитории: **Settings → Pages**, Source: **Deploy from a branch**.
3. Ветка **main**, папка **/ (root)**, нажать **Save**.

Важно: ветка именно `main` и папка именно `(root)` — иначе ссылки на
`section-1/...` не сработают.

## Данные студента в файлах

Подставлены `Yuhta` и группа `CS-1-26`:

- `index.html`, заголовок `<h1>`: `Assignments: Yuhta`.
- `index.html`, футер: `Yuhta, group CS-1-26`.
- Во всех страницах заданий, строка `.meta`: `Yuhta, group CS-1-26`.

## Проверка ссылок перед пушем

Все ссылки относительные и в едином регистре:

- с главной: `./section-1/assignment-01.html`, `./section-2/assignment-05.html`;
- из подстраницы назад: `../index.html`;
- стилевой файл из подстраницы: `../css/styles.css`.

Локально достаточно открыть `index.html` в браузере двойным кликом — всё
работает и без сервера.
