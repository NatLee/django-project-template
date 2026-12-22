[Back to the README](../README.md)

# Configuring and customising

## Configuration

Everything is read from environment variables; `.env.example` documents each one. The ones you are most likely to touch:

| Variable | Default | What it does |
|---|---|---|
| `PROJECT_NAME` | `my-project` | Prefix for container names, page titles |
| `HOST_PORT` | `5566` | Port NGINX listens on |
| `DEBUG` | `false` in code, `true` in `.env.example` | Development pages and debug tools |
| `SECRET_KEY` | none | Required when `DEBUG=false` |
| `ALLOWED_HOSTS` | `*` in debug, `localhost,127.0.0.1` otherwise | Keep `localhost` for the container health check |
| `CSRF_TRUSTED_ORIGINS`, `CORS_ALLOWED_ORIGINS` | empty | Your public origins |
| `DB_*`, `REDIS_URL` | the Compose services | Point at managed services if you have them |
| `SOCIAL_GOOGLE_CLIENT_ID` / `_SECRET` | empty | Turns Google login on (same pattern for Microsoft) |
| `SOCIALACCOUNT_VALID_EMAIL_DOMAINS` | `gmail.com,hotmail.com` | Who may sign up with social login; empty = anyone |
| `API_URL` | empty | Target of the API proxy |

With `DEBUG=false` the app runs under daphne, cookies are HTTPS-only, CORS is closed, and the development pages are gone. `python manage.py check --deploy` passes without errors; it still reminds you about HSTS and HTTPS redirects, which you turn on (`SECURE_HSTS_SECONDS`, `SECURE_SSL_REDIRECT`) once TLS is in place in front of NGINX.

## Customising

- **Add an app:** `bash dev-tool.sh django-startapp orders`, add it to `INSTALLED_APPS`, write models, then `bash dev-tool.sh migration` and commit the new migration files.
- **Add a background task:** write a plain function and call `async_task("orders.tasks.send_receipt", order.pk)`. Schedule repeating ones in the admin under *Django Q → Scheduled tasks* (for example `django_login_history.tasks.cleanup_old_records`).
- **Add a websocket endpoint:** write a consumer like `ping/consumers.py` and add it to `backend/routing.py`.
- **Social login:** register `http://<host>:<port>/api/allauth/<provider>/login/callback/` with the provider and set its client ID and secret in `.env`. For another allauth provider, add its app to `INSTALLED_APPS` and one line to `SOCIAL_PROVIDER_SETTINGS` in `settings.py`.
- **Your frontend:** put the build output in `frontend/`, or swap the `location /` block in `nginx/default.conf` for the commented `proxy_pass` to your dev server.
- **Custom user model:** if you want one, add it before the first `migrate` of your real database.
- **Production:** set `DEBUG=false`, a `SECRET_KEY`, `ALLOWED_HOSTS` and the origins; remove the `./backend:/app` volume in `docker-compose.yml` so the image's own code is used; put TLS in front of NGINX.
