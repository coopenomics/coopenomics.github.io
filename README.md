# coopenomics.github.io

Предпросмотр собранной документации «Благономика» на GitHub Pages:
https://coopenomics.github.io/

Сборка идёт из `C9S/coopenomics` (`master`) и ветки `mono` (`mono_ref`), тем же
скриптом `newsite/build.sh`, что и боевой сайт `docs.blago.coop`, но на GitHub Pages
и без деплоя на наши серверы. Поисковикам сайт закрыт `robots.txt`.

Запуск предпросмотра ветки mono:

```bash
gh workflow run preview.yml -R coopenomics/coopenomics.github.io \
  -f mono_ref=docs/c28-124-screenshots-ci
```
