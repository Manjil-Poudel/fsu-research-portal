# Research FSU Portal

Flask app rendering Jinja templates. Google login via Authlib, SQLite storage.

## Pages
- `/` list of latest requests
- `/request/<id>` request details + Contact button (mailto poster)
- `/post` form to post a request (login required)
- `/my-requests` your own requests (login required)
- `/request/<id>/toggle` mark your request open/closed (POST, owner only)
- `/request/<id>/delete` delete a request (POST, owner or admin)
- `/login`, `/login/google`, `/auth/callback`, `/logout`

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # then fill in values
flask --app app run --debug
```

## Preview without Google keys
Put `DEV_MODE=1` in `.env`. You get sample requests and a "Dev login" button. Remove it in production.

## Moderation
- `ADMIN_EMAILS`: comma-separated Google emails of admins (trimmed and lowercased; empty = none). Admins can delete any request from the home page or detail page, but cannot close/reopen other people's requests.
- `BLOCKED_EMAILS`: comma-separated Google emails that cannot post new requests (403 on `/post`). Blocked users can still browse the site and delete their own old posts.

## Google login setup
1. Google Cloud Console -> APIs & Services -> Credentials -> Create OAuth client ID (Web application)
2. Authorized redirect URIs:
   - `http://127.0.0.1:5000/auth/callback` (local)
   - `https://YOUR-DOMAIN/auth/callback` (production)
3. Put the client ID/secret in `.env`

## Split of work
- Frontend: `templates/`, `static/`
- Backend: `app.py` (routes, DB, validation, auth), deployment

## Contract (field names)
`title`, `description`, `name`, `roll_no`, `email`, `picture`, `created_at`, `status`

## Production
```bash
gunicorn -w 2 -b 0.0.0.0:8000 app:app
```
Run behind Nginx with HTTPS (Google login requires HTTPS in production).
