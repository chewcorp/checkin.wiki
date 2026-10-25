# Deployment

The production Cloudflare Worker deploys automatically on pushes to `main`. `.github/workflows/deploy.yml` runs local CI, applies D1 migrations, synchronizes secrets, publishes the Worker, and checks its live endpoints.

## Local and production are separate

`wrangler.toml` defines local defaults at the top level and production bindings under `env.production`. Local D1 uses the simulation ID `local-checkin-db`; production contains a database-ID placeholder replaced during CI. The R2 binding name is `EXTRACT_BUCKET` in both environments.

`npm run deploy` in `package.json` invokes plain `wrangler deploy`, without `--env production`. It is not equivalent to the production pipeline. Use the automated workflow for routine production releases, as documented in `docs/deploy.md`.

For local-only setup, follow [Getting started](overview--getting-started). No deployment was performed to generate this wiki.

## One-time provisioning

`docs/deploy.md` describes creating D1, enabling R2 on the Cloudflare account, creating the analytics bucket, and configuring Pushover. Cloudflare tokens need Worker-script, D1, R2 and account-read permissions appropriate to those steps.

| GitHub configuration | Kind | Purpose |
| --- | --- | --- |
| `CLOUDFLARE_D1_DATABASE_ID` | Variable | Replaces production D1 placeholder |
| `BASE_URL` | Variable | Public Worker origin for links and smoke checks |
| `CLOUDFLARE_API_TOKEN` | Secret | Cloudflare deployment/API access |
| `CLOUDFLARE_ACCOUNT_ID` | Secret | Cloudflare account selection |
| `PUSHOVER_TOKEN`, `PUSHOVER_USER` | Secrets | Worker notification credentials |
| `EXPORT_BEARER_TOKEN` | Secret | Shared export/manual/report authorization |

The workflow stores the final three Worker secrets through Wrangler. It does not deploy their values as checked-in variables (`.github/workflows/deploy.yml`). [Configuration](reference--configuration) lists the runtime view.

## Pipeline

```mermaid
graph TD
    Push["Push to main"] --> Test["npm ci, strict checking, Vitest"]
    Test --> Patch["Configure production D1 ID"]
    Patch --> Bucket["Ensure R2 bucket"]
    Bucket --> Migrate["Apply production D1 migrations"]
    Migrate --> Secrets["Sync Worker secrets"]
    Secrets --> Deploy["Deploy production Worker"]
    Deploy --> Health["Smoke /health"]
    Health --> Report["Authenticated smoke /report"]
```

`.github/workflows/deploy.yml` also supports manual workflow dispatch, but the deploy job still requires the `main` ref. Concurrency uses `deploy-production` with cancellation disabled, so a newer run does not interrupt an in-flight production deployment.

`.github/workflows/ci.yml` separately runs on main pushes and pull requests. Its `smoke-report` job reads the existing production service; it does not validate a PR preview deployment.

## Bucket and smoke helpers

`scripts/ensure-r2-bucket.sh` accepts an existing bucket or Cloudflare error 10004 as success. It surfaces account-level R2 enablement failures such as 10042 rather than treating all create failures as harmless.

The deployment's health request retries with a fixed delay. `scripts/smoke-report.sh` uses the export bearer token, requires HTTP 200, parses the actual health-strip section, and checks the rendered window/rate/freshness states. It avoids printing the token or raw HTML. It records observations; it does not require every populated report to be healthy.

See [Monitoring](how-to-monitor) for how to interpret an absent or stale report.

## Migration and rollback limits

Migrations run before publishing code. A failed publication can therefore leave the previous Worker running against a newer additive schema. This is why historical response parsing cannot use migration time as a reliable application cutover (`migrations/0002_response_note_and_confidence.sql`, `docs/analytics-extract.md`).

The repository has no configured canary rollout, documented one-click rollback, or automatic database rollback. Reverting Worker code alone does not undo D1 changes or previously exported R2 objects. Plan compatibility before changing those contracts; see [Design decisions](background).

## Key source files

| File | Purpose |
| --- | --- |
| `.github/workflows/deploy.yml` | Production deploy sequence and credentials |
| `.github/workflows/ci.yml` | PR/main CI and production report smoke |
| `wrangler.toml` | Worker environments, bindings and cron |
| `docs/deploy.md` | Provisioning guide |
| `scripts/ensure-r2-bucket.sh` | Idempotent bucket prerequisite |
| `scripts/smoke-report.sh` | Safe authenticated report smoke |
