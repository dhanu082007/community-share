# ShareLoop — Community Sharing & Exchange Platform

ShareLoop is a community platform for sharing, requesting and exchanging **any kind of useful item**: books, clothing, furniture, stationery, sports equipment, household goods, electronics, tools and more.

## Pages
1. `/` — branded welcome screen with sparkle background and Get started.
2. `/login` — sign in and account registration.
3. `/exchange` — authenticated community workspace with separate Available Things, Pass It On, Request Something and Community Chat sections.

## Features
- Email/password registration and login using Flask-Login and password hashing.
- Publish and browse items across flexible categories.
- Send exchange offers and manage exchange requests.
- Publish resource requests and respond to other members.
- Community group chat with messages persisted in the database and refreshed automatically.
- Private messages, notifications, reviews, reports and admin APIs.
- SQLite by default; configurable database URL.

## Run locally (Windows / VS Code)
From the project root:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000/`.

## Configuration
Copy `backend/.env.example` to `backend/.env` and set a unique `SECRET_KEY`. The default SQLite database is created automatically. For production, set a secure secret, configure a production database, use HTTPS, and run behind a production WSGI server.

## Main API routes
- `GET /api/health`
- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`
- `GET /api/items`, `POST /api/items`, `GET /api/items/<id>`
- `POST /api/exchanges`, `GET /api/exchanges`, `PATCH /api/exchanges/<id>`
- `GET /api/resource-requests`, `POST /api/resource-requests`, `POST /api/resource-requests/<id>/respond`
- `GET /api/messages/community`, `POST /api/messages/community`
- `GET /api/messages/private/<user_id>`, `POST /api/messages/private/<user_id>`
- `GET /api/notifications`

## Notes
- This project is intended for community sharing, not restricted to electronic devices.
- Community messages are persisted and the page refreshes the feed every five seconds. For a production deployment, add rate limiting, stronger moderation controls and HTTPS.
- Never commit `.env`, database files, uploaded private content or virtual environments.
