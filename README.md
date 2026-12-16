# ДЗ 3. Сквозной CI/CD-пайплайн

Учебное Flask-приложение для лабораторной по GitHub Actions, Docker и Artifactory. `/` показывает версию приложения, а `/health` проверяет, что приложение отвечает.

## Локальная проверка в PowerShell

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r app/requirements-dev.txt
.\venv\Scripts\python.exe -m ruff check app
.\venv\Scripts\python.exe -m pytest app/tests -v
.\venv\Scripts\python.exe -m flask --app app/app.py run --port 8000
```

В другом терминале проверьте `curl.exe http://localhost:8000/` и `curl.exe http://localhost:8000/health`.

## Стенд Artifactory

При первом запуске создайте локальный ключ и запустите стенд.

```powershell
.\venv\Scripts\python.exe -c "from pathlib import Path; import secrets; p = Path('jcr-keys/master.key'); p.parent.mkdir(exist_ok=True); p.touch(exist_ok=False); p.write_text(secrets.token_hex(32), encoding='ascii')"
docker compose up -d
```

На следующих запусках используйте существующий ключ. Интерфейс Artifactory открывается на `http://localhost:8082`, адрес Docker-реестра — `localhost:8081`.

После активации JFrog задайте Base URL `http://localhost:8081`. Создайте удалённый Docker-репозиторий `docker-ghcr` с URL `https://ghcr.io`, виртуальный `docker` с включённым `docker-ghcr`, а также два локальных Docker-репозитория `docker-staging-local` и `docker-release-local`. Пакет GHCR открыт для чтения.

## Деплой и откат

Для promotion настройте JFrog CLI на `http://localhost:8082` командой `jf c add`. В PowerShell выполните следующие команды для версии `1.0.0`.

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

Чтобы откатиться, задайте в `APP_TAG` предыдущую версию из release и повторите `pull` и `up -d`.
