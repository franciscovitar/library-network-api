# Library Network

Public portfolio demo of interlibrary lending: transactional domain logic, concurrency, idempotency and per-visitor isolation. FastAPI and PostgreSQL behind a Next.js app. Python 3.13 in Docker and CI, Node.js 22.

## Verify

```bash
python -m pip install -e ".[dev]"
python -m ruff check . && python -m ruff format --check .
python -m pytest -ra
node --test showcase/model.test.mjs
cd web && npm ci && npm run test && npm run typecheck && npm run build
```

Without `TEST_DATABASE_URL`, the PostgreSQL tests are skipped: a green run is then incomplete, so say it. CI sets `REQUIRE_INTEGRATION_TESTS=1` and fails if they do not run. The web build needs placeholder `AUTH_*` values; see `.github/workflows/web-ci.yml`.

## Where things are

- `app/domain/`: states and rules. `app/application/`: use cases, one transaction each. `app/persistence/`: models and queries. `app/api/`: HTTP.
- `alembic/versions/`: schema. `web/`: Next.js app; read `web/AGENTS.md` first.
- `docs/adr/`: decisions on locking, idempotency, authorization and isolation. Read the matching one before changing that behavior.
- `showcase/`: published historical simulator, in browser memory only.

## Rules

- This repository is public. Synthetic data only; no secrets, private links or personal data.
- Do not change `showcase/`: a CI check protects the published version.
- Every guest query must stay limited to its own workspace.
- Concurrency changes need a test against real PostgreSQL, not a mock.
- Deploying to Render or changing the hosted database requires the owner's approval.
