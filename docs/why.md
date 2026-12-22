[Back to the README](../README.md)

# Why this kind of template

## Why a template repository and not `startproject --template`?

Django can render a project from a template archive: `django-admin startproject mysite --template=<zip url>` replaces `{{ project_name }}` and friends in `.py` files. Tools like cookiecutter and copier go further with questions, optional parts, and (copier) pulling template updates into old projects later.

This repo picks the plainest option on purpose:

| Approach | Good | Not so good |
|---|---|---|
| **GitHub template + `.env` (this repo)** | The template is a working app, so CI tests exactly what you get. No extra tool, no rendering step. | No questions asked; optional parts are removed by hand. The package stays `backend`. |
| `startproject --template` | Built into Django, renames the package for you. | The template's `.py` files must contain `{{ project_name }}`, so the template itself can't run or be tested as-is. Needs Django installed on your machine first. |
| cookiecutter / copier | Prompts, optional features, copier can update existing projects. | Another tool to install; the template becomes Jinja and has to be rendered before it can be tested. |

If you need prompts or template updates later, wrapping this repo in copier is a reasonable next step.

## Do you still need a template when an AI assistant can write the boilerplate?

Fair question. An assistant can produce a settings file, a JWT view or a websocket consumer in seconds. What it can't give you is the part that takes the time: knowing that this particular combination of versions boots, that social login really ends with a token in your frontend, that the worker picks tasks up, that the websocket survives the NGINX hop, and that `DEBUG=false` is actually safe. This repo is that combination, run and tested end to end in CI.

It also makes a good starting point for the assistant itself. A small, consistent codebase with tests and a CI job gives a coding agent working examples to copy and a quick way to check its own changes (`bash dev-tool.sh test`), which beats generating the whole stack from scratch every time.
