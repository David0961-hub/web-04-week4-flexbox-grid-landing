# README — Week 4: адаптивный лендинг (Flexbox и Grid)

Одностраничный лендинг студии веб-разработки на чистом CSS, без
фреймворков. Навигация в шапке собрана на Flexbox: на телефоне ссылки идут
вертикально, начиная с 768px — рядом. Контент построен на CSS Grid: hero-секция,
сетка карточек и блок «как проходит работа» перестраиваются от одной колонки к
трем. Футер тоже на Grid и меняет раскладку вместе с экраном.

## Файлы

```
index.html
css/styles.css
```

Брейкпоинты в `css/styles.css`:

- по умолчанию — телефон (mobile-first);
- `@media (min-width: 768px)` — планшет;
- `@media (min-width: 1024px)` — десктоп;
- `@media (min-width: 1280px)` — широкий экран.

Переходы на кнопках и ссылках заданы на базовых правилах (`transition`),
поэтому работают в обе стороны.

## Как открыть

Достаточно открыть `index.html` в браузере. Если захочется поднять локальный
сервер:

```bash
cd 04-week4-flexbox-grid-landing
python3 -m http.server 8000
```

и открыть `http://localhost:8000`.

## Публикация

Репозиторий: https://github.com/David0961-hub/web-04-week4-flexbox-grid-landing

GitHub Pages для этого репозитория на 18.12.2026 не включён: запрос
`gh api repos/David0961-hub/web-04-week4-flexbox-grid-landing/pages`
возвращает `404`, и `https://david0961-hub.github.io/web-04-week4-flexbox-grid-landing/`
тоже отдаёт `404`. Чтобы включить: **Settings → Pages → Deploy from a branch →
main / (root) → Save**, после чего адрес станет
`https://david0961-hub.github.io/web-04-week4-flexbox-grid-landing/`.

## Данные студента в файлах

- В футере `index.html`: подставлено `Yuhta, group CS-1-26`.
