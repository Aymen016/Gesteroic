# 0001. Server-rendered Flask app

Status: Accepted (reasoning to be confirmed by the author)

## Context
The audience is deaf learners and children on ordinary devices. The team needed pages for three roles quickly.

## Decision
Use Flask with Jinja templates and cookie sessions, one template per page, instead of a separate single-page frontend and API.

## Consequences
- One deployable, no API contract to maintain, pages work with little JavaScript.
- Route handlers mix HTTP, validation and database access in `main.py`, which makes testing harder.
- No CSRF protection yet. Adding Flask-WTF or a token check is the natural next step.
