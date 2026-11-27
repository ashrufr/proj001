# proj001 (HairNet)

**HairNet** — a Flask web application for hair salon management, backed by
Azure SQL. Serves a static frontend and a JSON REST API.

## Features

- Static frontend served by Flask
- JSON REST API
- Gmail SMTP for email notifications
- Azure SQL database backend
- Configurable via environment variables (`FLASK_SECRET_KEY`,
  `GMAIL_SMTP_*`)

## Tech stack

- Python 3 / Flask
- Azure SQL (via `db.py`)
- Gmail SMTP for email

## Setup

```sh
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
# server starts on the configured port
```

Environment variables:

- `FLASK_SECRET_KEY` — Flask session secret (auto-generated if unset)
- `GMAIL_SMTP_HOST`, `GMAIL_SMTP_PORT`, `GMAIL_SMTP_USER`,
  `GMAIL_SMTP_PASS` — email configuration

## Azure deployment

Includes `startup.sh` for Azure App Service deployment.

## Project

Source: <https://github.com/ashrufr/proj001>
