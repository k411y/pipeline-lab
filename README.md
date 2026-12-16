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
