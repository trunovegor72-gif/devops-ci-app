# devops-ci-app

Приложение на Flask для проверки сборки и публикации в GHCR.
На `/` возвращается версия, на `/health` — `{"status":"ok"}`.

## Локальная проверка

```sh
python -m pip install -r app/requirements.txt -r requirements-dev.txt
python -m pytest -q
docker build -t devops-ci-app:local .
docker run --rm -p 127.0.0.1:5000:5000 devops-ci-app:local
```

В pull request запускаются Pylint, тесты и проверка контейнера.
После слияния в main образ публикуется в `ghcr.io/trunovegor72-gif/devops-ci-app`
с тегами по полному SHA коммита и `latest`.
