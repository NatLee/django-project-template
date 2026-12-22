# Django Project Template

![Django project template: NGINX in front of Django with REST + JWT, Channels and django-q2, backed by PostgreSQL and Redis](docs/images/cover.png)

[![CI](https://github.com/NatLee/django-project-template/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/django-project-template/actions/workflows/ci.yml)
![Python 3.14](https://img.shields.io/badge/python-3.14-3776ab)
![Django 6.1](https://img.shields.io/badge/django-6.1-0c4b33)
![Docker Compose](https://img.shields.io/badge/docker-compose-2496ed)

A Django backend you can copy and start building on today. One `docker compose up` gives you PostgreSQL, Redis, NGINX and a Django app that already knows how to log people in, talk over websockets and run background tasks. Everything that changes between projects lives in `.env`, so starting a new project means copying the repo and editing one file.

CI builds a fresh copy under a different name on every push and tests it end to end, so you know the template works before you use it.

## What's inside

| Feature | What you get |
|---|---|
| **REST API with JWT** | Token, refresh and verify endpoints; session login works as well |
| **Google and Microsoft login** | Through django-allauth, ending with a JWT for your frontend, never in a URL |
| **Websockets** | Django Channels over Redis, with a working example |
| **Background tasks** | django-q2 with the database as broker; results show up in the admin |
| **Admin** | Login history with a chart, user profiles with change history, CSV/JSON/YAML import and export |
| **API docs and proxy** | Swagger and Redoc for staff, and a route that forwards to another API |
| **Debug tools** | Debug Toolbar, Silk, pyinstrument and a model graph, only while `DEBUG=true` |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/gallery/dashboard.webp" alt="Login playground: session, JWT, social login, linked accounts and tools" width="100%">
      <br><b>Login playground</b><br>Try session, JWT and social login
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/gallery/realtime.webp" alt="WebSocket and background task demo" width="100%">
      <br><b>Websockets and tasks</b><br>See a broadcast and a queued task finish
    </td>
  </tr>
</table>

## Quick start

You need Docker with Compose v2.

```bash
git clone https://github.com/NatLee/django-project-template.git my-project   # or "Use this template" on GitHub
cd my-project
cp .env.example .env              # set PROJECT_NAME and HOST_PORT if you like
docker compose up --build --wait  # a few minutes the first time
bash dev-tool.sh create-superuser
```

Then open:

| Page | URL |
|---|---|
| Your frontend (placeholder) | http://localhost:5566/ |
| Health check | http://localhost:5566/api/health |
| Login playground (session, JWT, social login) | http://localhost:5566/api/__hidden_dev_dashboard |
| WebSocket and background tasks demo | http://localhost:5566/api/ping/index |
| Admin | http://localhost:5566/api/__hidden_admin/ |
| Swagger / Redoc (staff only) | http://localhost:5566/api/__hidden_swagger · http://localhost:5566/api/__hidden_redoc |

The playground, the demo page, the admin and the debug tools exist only while `DEBUG=true`.

## Starting your own project

1. Click **Use this template** on GitHub (or clone and delete `.git`).
2. `cp .env.example .env` and set at least `PROJECT_NAME`, `HOST_PORT` and the database password.
3. `docker compose up --build --wait`.

That's the whole rename. `PROJECT_NAME` prefixes the containers, image, network and volume, and shows up as the title in the admin, the API docs and the dev pages. The Python package is called `backend`, which is generic on purpose; nothing in the code needs to change.

For production, also read [Customising](docs/customising.md#customising) and the settings that matter with [`DEBUG=false`](docs/customising.md#configuration).

## Documentation

| Document | What's in it |
|---|---|
| [Architecture and features](docs/architecture.md) | How the containers fit together, where each feature lives, project layout |
| [Configuring and customising](docs/customising.md) | Environment variables, adding apps, tasks, websockets, login providers, your frontend, production |
| [Everyday commands and tests](docs/development.md) | `dev-tool.sh`, the test suite, what CI checks |
| [Why this kind of template](docs/why.md) | Compared with `startproject --template`, cookiecutter and copier, and with asking an AI assistant |

## License

The template itself is licensed under [Apache-2.0](LICENSE). What you build on top of it is yours to license however you like.
