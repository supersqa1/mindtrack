# Mindtrack — Learning Progress Tracker

**Paused teaching prototype, not a finished service.** The April 2025 idea was to teach Python and REST APIs through a learner's checklist. A student can try a demo, register for an API key, and work through assigned tasks. The UI and API were partway through a redesign when work stopped.

## Start here

Before the recovery PR merges, clone `archive/mindtrack-revival` rather than the original README-only `main`. After merge, clone normally. The original implementation remains on `version_1_of_app` at `0e92e09`.

```sh
git clone --branch archive/mindtrack-revival https://github.com/supersqa1/mindtrack.git
cd mindtrack
```

Use Docker Desktop or Docker Engine with Compose v2. From the repository root, on a fresh checkout:

1. Run `cp .env.example .env` and `chmod 600 .env`. Run `openssl rand -hex 32` **twice** and paste one different result into each blank in `.env`. MySQL creates its local root credential on first initialization. The second value signs Flask sessions. No cloud account or pre-existing user key is required.
2. Run `docker compose -p mindtrack-local config -q` and `docker compose -p mindtrack-local up --build -d --wait`. Use a new project name if that name already owns a database. The development database is private to Docker; changing `.env` later does not reset its password.
3. Open [the demo](http://127.0.0.1:8000/demo), **not `/`**. Try [Swagger UI](http://127.0.0.1:8000/api/docs), then check the separate backend from a terminal:

```sh
curl -fsS http://127.0.0.1:6000/demo/projects
curl -fsS http://127.0.0.1:6000/demo/tasks
```

`docker compose -p mindtrack-local logs backend mysql` helps diagnose startup. Stop with `docker compose -p mindtrack-local down` to retain your data. Adding `-v` permanently removes that project's database. Keep this legacy stack local; the app uses development defaults outside Compose and the backend uses a local root login. Don't reuse real passwords, expose it to the internet or deploy these dependency pins.

## What works and how to reproduce it

The recovery check built both service images against a new MySQL 8.0.45 volume on an isolated Compose network. It tested HTTP responses inside Docker, not a full browser journey. The test did not use the old database.

- **Backend, port 6000:** `backend/app.py` calls `backend/db.py` on startup. A first start created the five tables, one Learn Python project and four tasks. `GET /demo/projects` and `/demo/tasks` returned the seeds. No SQL dump is needed.
- **First learner:** `POST /register` with JSON fields `email` and `password` returned 201; `POST /login` with the same body returned 200. Both returned the same `api_key`. Send it as `X-API-Key` on the protected routes below. Do not save keys in the repository.
- **Progress:** `GET /me/tasks` returned 401 without a key and an empty list for a newly registered user. On a fresh database, register the first user **before** `POST /demo/tasks/create` (send `{}`). It assigns a demo task to user ID 1, not to the caller. Read its ID from `GET /me/tasks`. `POST /me/tasks/{id}/toggle` changed the stored status and `POST /me/tasks/{id}/feedback` accepted JSON with a `content` string.
- **Frontend, port 8000:** `frontend/app.py` serves the templates and talks to `http://backend:6000`. `/login`, `/register`, `/demo`, `/api/demo/projects`, `/demo/projects`, `/api/docs` and `/swagger.json` returned 200. The frontend demo uses in-memory examples; it is not proof of MySQL persistence.

## Where to resume

1. Fix the duplicate `/` registrations. Flask-RESTX's `root` and the HTML `index` both claim `/`; the smoke check returned 404. Keep `/demo` as the working entry point until then.
2. Pick one API contract. [openapi.yaml](openapi.yaml) is a seven-path design draft, not the running spec. The preserved Flask-RESTX experiment generates four paths. The UI expects project and API-key reset endpoints that the backend doesn't implement. Compare `frontend/app.py` with `backend/routes/user.py` and `backend/routes/demo.py` before changing either. Test the full sign-in → assignment → completion flow through the UI.
3. Make seeding safe on restarts: `INSERT IGNORE` does not prevent duplicate task titles without a matching unique constraint. Replace the fixed demo user ID with explicit assignment. The old database contained repeated seed rows and a single incomplete demo assignment, not a separate curriculum.
4. Review the legacy Python images and Flask/Werkzeug/requests pins before further use. The Swagger work intentionally remains available for inspection, including its older frontend requirements. Add automated tests before upgrading.

[Original brief](Mindtrack-PRD.md) · [Historical progress notes](mindtrack_project_status.md) · [Backend notes](backend/README.md) · [Frontend notes](frontend/README.md). Those notes describe plans as well as code. Use this README for setup and tested behavior.
