# 0004. Secrets from environment variables

Status: Accepted (reasoning to be confirmed by the author)

## Context
Earlier versions of the project had credentials in source code.

## Decision
`SECRET_KEY` and `MONGO_URI` are read from the environment and the app refuses to start without them. `.env.example` documents them, `.env` is ignored by git, and `generate.py` prints a random key. Debug mode is off unless `FLASK_DEBUG=1`.

## Consequences
- Safe to publish the repo and easy to deploy to any host.
- Any credential that was in older commits stays in git history and must be rotated. Rewriting history was not done.
