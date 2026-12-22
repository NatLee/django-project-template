[Back to the README](../README.md)

# Everyday commands and tests

## Everyday commands

`dev-tool.sh` wraps the common `docker exec` calls (it reads `PROJECT_NAME` from `.env`):

| Command | Does |
|---|---|
| `bash dev-tool.sh create-superuser` | Create an admin account |
| `bash dev-tool.sh migration` | `makemigrations` + `migrate` |
| `bash dev-tool.sh test` | Run pytest in the container (extra args are passed on) |
| `bash dev-tool.sh shell [cmd]` | Bash in the container, or run one command |
| `bash dev-tool.sh ipython` | Django shell |
| `bash dev-tool.sh backend-debug` | Run Django in the foreground so `breakpoint()` works |
| `bash dev-tool.sh supervisorctl` | Control the web server and worker processes |
| `bash dev-tool.sh django-startapp <name>` | New app, owned by you, not root |
| `bash dev-tool.sh collect-static` / `reload-nginx` | What they say |
| `bash dev-tool.sh clean-migrations` | Delete all migrations (asks first; only before your first deploy) |

Rebuild from scratch, including the database: `docker compose down -v && docker compose up --build --wait`.

## Tests and CI

`bash dev-tool.sh test` runs the suite (106 tests) against the real PostgreSQL and Redis containers: settings parsing, production defaults, JWT, the social login rules, the popup pages, websockets through the ASGI app and Redis, background tasks, the admin pages, login history, the API proxy and the health check.

[CI](../.github/workflows/ci.yml) goes further. It copies the repo the way **Use this template** does, renames it to `acme-shop` through `.env` only, builds and starts the stack, checks that no migration is missing, runs the tests, and then runs end-to-end tests through NGINX: JWT login, a websocket round trip, a task picked up by the real worker, static files and API docs. Finally it switches the copy to `DEBUG=false` and checks that daphne serves, `check --deploy` passes and the development pages are gone.
