[Back to the README](../README.md)

# Architecture and features

## What's inside

```mermaid
flowchart LR
    browser(["Browser / your frontend"]) -->|"localhost:HOST_PORT"| nginx

    subgraph stack["docker compose"]
        nginx["backend-nginx<br/>NGINX 1.30"]
        subgraph api["backend-api (supervisor)"]
            web["Django 6.1<br/>runserver in dev, daphne in prod<br/>REST, JWT, allauth, Channels"]
            worker["django-q2 worker<br/>qcluster"]
        end
        pg[("backend-postgres<br/>PostgreSQL 18")]
        redis[("backend-redis<br/>Redis 8")]
    end

    nginx -->|"/ : files in frontend/"| files["frontend/"]
    nginx -->|"/api : HTTP"| web
    nginx -->|"/ws : websockets"| web
    web -->|"data, queue tasks"| pg
    web -->|"cache, channel layer"| redis
    worker -->|"take tasks, store results"| pg
    oauth(["Google / Microsoft"]) -.->|"OAuth callback"| web
```

| Feature | Where | Notes |
|---|---|---|
| REST API with JWT | `custom_jwt/` | `POST /api/auth/token` returns `access_token`, `refresh_token`, `username`; refresh and verify endpoints too. Session auth works as well. |
| Social login → JWT | `authentication/` | Google and Microsoft through django-allauth. After the provider signs the user in, a small popup page turns the session into a JWT pair for your frontend (never in a URL). Email domain allow list, duplicate-email and "already linked" checks with friendly error pages, list/unlink linked accounts API. |
| Websockets | `ping/consumers.py` | Django Channels with a Redis channel layer; the ping consumer broadcasts to every connected client. |
| Background tasks | `ping/task.py`, `django_login_history/tasks.py` | django-q2 (the maintained fork of django-q) with the database as broker. Queue with `async_task(...)`, see results in the admin. |
| Admin | Django admin | Login history with a per-user chart, user profiles with change history (django-simple-history) and CSV/JSON/YAML import/export (django-import-export), task queue pages. |
| Login history | `django_login_history/` | Every login stores IP, browser and (in the background) country, region and city. |
| User profile | `userprofile/` | Created automatically for every user. |
| API proxy | `api_proxy/` | `/api/proxy/<path>` forwards an authenticated request to `{API_URL}api/<path>` and adds who asked. |
| API docs | drf-yasg | Swagger and Redoc, staff only. |
| Health check | `backend/health.py` | `GET /api/health` checks PostgreSQL and Redis; Compose waits on it. |
| Debug tools (DEBUG only) | settings | Debug Toolbar, Silk (`/api/silk/`), pyinstrument (`?profile`), cProfile middleware, model graph (`/api/__hidden_schema`). |
| Logs | `common/log.py` | Console plus hourly rotated files per category (`backend/logs/{file,database,api,auth}/`). |

![Login playground](images/dashboard.png)

![WebSocket and background task demo](images/realtime.png)

## Project layout

```text
.
├── backend/                  # Django project (mounted at /app in the container)
│   ├── backend/              # settings, urls, asgi, health check, env helpers
│   ├── authentication/       # allauth adapter + popup pages that hand out JWTs
│   ├── custom_jwt/           # token endpoints
│   ├── django_login_history/ # login records, chart, background location lookup
│   ├── userprofile/          # profile per user
│   ├── api_proxy/            # forward requests to another API
│   ├── dev_dashboard/        # login playground (DEBUG only)
│   ├── ping/                 # websocket + background task examples (DEBUG only)
│   ├── common/               # logging handler, cache decorator
│   ├── templates/, static/   # shared page layout and stylesheet
│   └── tests/                # pytest suite (+ end-to-end tests, see CI)
├── frontend/                 # served by NGINX at /
├── nginx/                    # NGINX config
├── dev-scripts/, dev-tool.sh # helper commands
├── Dockerfile, docker-compose.yml, supervisord.conf
└── .env.example              # every setting, documented
```
