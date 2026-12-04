Live-сайт: https://belyakkkk.github.io/vcs-guide/

Тема проекта Системы контроля версий (Git, SVN).

Использованный CSS-фреймворк Marx — classless CSS framework (https://mblode.github.io/marx/).

Технологии

HTML5 (семантическая разметка)
CSS3 (кастомные стили в css/custom.css)
Marx CSS (v5)
JavaScript (нативный, js/menu.js — бургер-меню)
Git + GitHub Pages
Структура проекта

"index.html" — Главная
"history.html" — История VCS
"git.html" — О Git
"svn.html" — О SVN
"comparison.html" — Сравнение Git и SVN
"commands.html" — Шпаргалка команд
"workflow.html" — Рабочий процесс
"video.html" — Видео
"contact.html" — Контакты

Автор Белякова Арина Николаевна, группа 835

Ссылка на репозиторий https://github.com/belyakkkk/vcs-guide

## Как запустить сайт

Распакуйте архив и откройте `index.html` в браузере. Для просмотра видео требуется интернет.
Если нужен локальный HTTP-сервер, откройте терминал в папке проекта и выполните:

```powershell
python -m http.server 8000
```

Откройте `http://localhost:8000/`. Для остановки сервера нажмите Ctrl+C.

## Публикация в корне GitHub Pages

Адрес проекта `https://belyakkkk.github.io/vcs-guide/` относится к репозиторию `vcs-guide`.
Для публикации в корне `https://belyakkkk.github.io/` владелец аккаунта может
опубликовать эти же файлы из корня ветки `main` репозитория `belyakkkk.github.io`
через Settings → Pages. В проекте используются относительные пути.
