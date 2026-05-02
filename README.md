# Bewohnerformular Demo

Public demo repository for the Bewohnerformular Django application. This version contains the same application source without local databases, generated PDFs, private documents, or environment secrets.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py seed_demo_data
python manage.py process_schedules --limit-per-schedule 100
python manage.py process_outbox --limit 20
python manage.py runserver
```

Demo login:

```text
Username: demo.admin
Password: ChangeMe!12345
```

Test URLs:

```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/formulare/
http://127.0.0.1:8000/formulare/ausgangskorb/
http://127.0.0.1:8000/formulare/versandt/
http://127.0.0.1:8000/formulare/archiv/
http://127.0.0.1:8000/einstellungen/zeitplaene/
```

## What is excluded

- Local SQLite database
- Generated private PDFs
- `.env` secrets
- Python caches and build/runtime artifacts
