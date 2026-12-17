# ДЗ 3. Сквозной CI/CD-пайплайн

Небольшое приложение на Flask. `/` показывает версию, а `/health` отвечает `{"status":"ok"}`.

При пуше ветки `main` или тега `v*` GitHub Actions проверяет код, собирает образ, сканирует его Trivy и публикует в GHCR. Для деплоя Docker Compose берёт образ из Artifactory.

## Как запустить локально

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r app/requirements-dev.txt
.\venv\Scripts\python.exe -m ruff check app
.\venv\Scripts\python.exe -m pytest app/tests -v
.\venv\Scripts\python.exe -m flask --app app/app.py run --port 8000
```

В другом терминале можно проверить, что приложение отвечает.

```powershell
curl.exe http://localhost:8000/
curl.exe http://localhost:8000/health
```

## Как настроить Artifactory

Перед первым запуском создай ключ для локального стенда.

```powershell
New-Item -ItemType Directory -Force jcr-keys | Out-Null
.\venv\Scripts\python.exe -c "from secrets import token_hex; open('jcr-keys/master.key', 'x', encoding='ascii').write(token_hex(32))"
```

Запусти `docker compose up -d` и открой интерфейс на `http://localhost:8082`. В мастере настройки укажи Base URL `http://localhost:8081`.

Создай Docker-репозитории в Artifactory.

- Удалённый `docker-ghcr` с адресом `https://ghcr.io`.
- Виртуальный `docker`, в который входит `docker-ghcr`.
- Локальные `docker-staging-local` и `docker-release-local`.

## Деплой и откат

Подключи JFrog CLI к `http://localhost:8082` через `jf c add`. Ниже пример для `1.0.0`. Образ сначала попадает в staging, затем копируется в release.

```powershell
docker login localhost:8081
$env:APP_TAG = '1.0.0'
$sourceImage = "localhost:8081/docker/k411y/pipeline-lab:$env:APP_TAG"
$stagingImage = "localhost:8081/docker-staging-local/pipeline-lab:$env:APP_TAG"
docker pull $sourceImage
docker tag $sourceImage $stagingImage
docker push $stagingImage
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=$env:APP_TAG --copy

docker compose -f docker-compose.deploy.yml pull
docker compose -f docker-compose.deploy.yml up -d
curl.exe -fsS http://localhost:8080/health
curl.exe -fsS http://localhost:8080/
docker compose -f docker-compose.deploy.yml ps
```

Для отката укажи в `APP_TAG` предыдущую версию из release и снова выполни `docker compose -f docker-compose.deploy.yml pull` и `docker compose -f docker-compose.deploy.yml up -d`.
