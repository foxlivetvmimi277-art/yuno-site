# yunodev.ru — сайт-био Yuno

Личный сайт-визитка: ASCII-портрет, терминал, соцсети и будущие проекты.

## Что внутри

| Файл | Что это |
|---|---|
| `Yuno.html` | Весь сайт: разметка, CSS, JS и портрет в одном файле. Внешних запросов нет — шрифты и картинки встроены. |
| `assets/Yuno-og.png` | Превью для шаринга в Telegram (1200×630). |
| `assets/yuno-src-full.jpg` | Исходник, из которого собран ASCII-портрет. |
| `previews/` | Скриншоты для проверки вёрстки: 1440, 390, hero, портрет, заставка. |

В репозиторий не попадают: `archive/` (старые версии и черновики), `BRIEF*.md` (рабочие ТЗ), `.serena/` — они перечислены в `.gitignore`.

## Как открыть

Открыть `Yuno.html` в браузере — всё. Сборка не нужна.

## Особенности

- Одна тема — розовая (Yuno).
- Заставка `crt-power` показывается при каждом открытии ~1.8 с, пропуск — клик или любая клавиша.
- Тема, портрет и анимации работают независимо от системной настройки «уменьшить движение».
- Терминал: `help`, `whoami`, `clear`, `projects`, `social`, `about`, имена соцсетей.
- Клавиши `1` / `2` / `3` — переход к разделам, `/` — фокус в терминал.

## Проекты

Пока пусто: `const projects = [{}, {}, {}]` в `Yuno.html` — три слота «Скоро». Чтобы добавить проект, вписать в массив `{ title, description, status, url }` — счётчик `[ 00 / 03 ]` пересчитается сам.

## Публикация

Сайт статический, сборка не нужна. Готовая сборка для Cloudflare Pages — папка `cloudflare-pages/` (`index.html`, `assets/Yuno-og.png`, `robots.txt`, `sitemap.xml`), она же архивом `yunodev.ru-pages.zip`.

- Домен: `yunodev.ru` (и `www.yunodev.ru`).
- Метатеги уже абсолютные: `og:url` и `canonical` → `https://yunodev.ru/`, `og:image` → `https://yunodev.ru/assets/Yuno-og.png`.
- Cloudflare Pages: проект из папки `cloudflare-pages/`, затем Custom domains → `yunodev.ru` и `www.yunodev.ru`.
- DNS в REG.RU: `yunodev.ru` → CNAME `yunodev.pages.dev` (или A-запись на IP из панели Pages), `www` → CNAME `yunodev.pages.dev`.
- Индексация: `robots.txt` ссылается на `https://yunodev.ru/sitemap.xml`; сайт добавлен в Google Search Console и Яндекс.Вебмастер, коды подтверждения владения вставляются в `<head>` `Yuno.html` (и в сборку).
