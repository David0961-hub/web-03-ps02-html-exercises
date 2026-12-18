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

## Публикация на GitHub Pages

1. Создать новый репозиторий на github.com (например, `ps02-html-exercises`),
   публичный, без README при создании — или с ним, это не мешает.
2. Загрузить содержимое **этой папки** в корень репозитория. Быстрый способ:

   ```bash
   cd 03-ps02-html-exercises
   git init
   git add .
   git commit -m "PS 02 HTML exercises"
   git branch -M main
   git remote add origin https://github.com/<ваш-логин>/ps02-html-exercises.git
   git push -u origin main
   ```

3. В репозитории открыть **Settings → Pages**.
4. В блоке **Build and deployment** выбрать Source: **Deploy from a branch**.
5. Ветка **main**, папка **/ (root)**, нажать **Save**.
6. Через минуту сайт будет доступен по адресу
   `https://<ваш-логин>.github.io/ps02-html-exercises/`.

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
