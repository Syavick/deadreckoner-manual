# DeadReckoner — инструкция пользователя (GitHub Pages)

Статический сайт с инструкцией пользователя приложения **DeadReckoner 0.9.0**.

После публикации в репозитории `Syavick/deadreckoner-manual` сайт доступен по адресу:

**https://syavick.github.io/deadreckoner-manual/**

Сайт полностью автономный: без внешних скриптов, шрифтов и CDN, работает как project page GitHub Pages по относительным ссылкам.

## Состав

- `index.html` — инструкция пользователя (разделы 1–13, содержание, скриншоты, таблица состояний).
- `assets/style.css` — оформление, адаптивная вёрстка, стили для печати.
- `favicon.svg` — иконка сайта.
- `screenshots/` — 5 скриншотов приложения (JPEG 720×1280).
- `downloads/DeadReckoner-user-guide-ru-0.9.0.pdf` — версия для печати (7 страниц).
- `downloads/DeadReckoner-user-guide-ru-0.9.0.docx` — редактируемая версия для Word.
- `.nojekyll` — отключает сборку Jekyll на GitHub Pages (файл нужно скопировать обязательно).

## Публикация в `Syavick/deadreckoner-manual`

1. Клонируйте репозиторий (он должен быть пустым) и скопируйте в его корень **содержимое** каталога `docs/manual/` вместе со скрытым файлом `.nojekyll`. Команды ниже выполняются из корня репозитория DeadReckoner:

   ```bash
   git clone https://github.com/Syavick/deadreckoner-manual.git ../deadreckoner-manual
   cp -a docs/manual/. ../deadreckoner-manual/
   cd ../deadreckoner-manual
   git add -A
   git commit -m "Add DeadReckoner 0.9.0 user guide"
   git push -u origin main
   ```

2. В GitHub откройте **Settings → Pages**:
   - **Source**: `Deploy from a branch`;
   - **Branch**: `main`, folder `/ (root)`;
   - нажмите **Save**.

3. Через 1–3 минуты сайт будет доступен по адресу `https://syavick.github.io/deadreckoner-manual/`. Проверьте:
   - загрузку страницы и скриншотов;
   - ссылки «Скачать PDF» и «Скачать DOCX»;
   - ссылки на политику конфиденциальности (RU и EN).

## Локальный предпросмотр

Из корня репозитория DeadReckoner:

```bash
python -m http.server 8000 --directory docs/manual
```

Откройте http://localhost:8000/.

## Обновление инструкции

Исходные материалы в репозитории DeadReckoner:

- `tools/build_user_guide.py` — сборка DOCX (`docs/DeadReckoner-user-guide-ru-v3.docx`);
- `docs/DeadReckoner-user-guide-ru-v3.pdf` — PDF, экспортированный из Word;
- `docs/store/rustore/screenshots/` — исходные скриншоты 1080×1920;
- `docs/manual/index.html` — веб-версия инструкции.

При выпуске новой версии обновите `index.html`, скопируйте PDF/DOCX в `downloads/` под именем с новой версией, при необходимости пересоберите JPEG-скриншоты 720×1280 и опубликуйте изменения в `Syavick/deadreckoner-manual`.
