# Getting started

Run the Worker with simulated D1 and R2 resources before using any production credentials. The sequence below fills in the local schema and authentication steps needed beyond the quick start in `README.md`, using bindings from `wrangler.toml`.

## Prerequisites

- Node.js 22 and npm, matching `.github/workflows/ci.yml`. The SVG generator's npm script uses Node's experimental type stripping (`package.json`).
- Git and a local clone.
- No Cloudflare account or Pushover credentials are needed for the local-only flow below. `src/index.ts` selects `NoopNotifier` when Pushover secrets are absent.

## Install and initialize

From the repository root:

```bash
npm ci
npx --no-install wrangler d1 migrations apply checkin --local
```

The second command applies the five files in `migrations/` to local D1 state under `.wrangler/`. It does not modify production. Use the local database name `checkin`; the local database ID in `wrangler.toml` is a placeholder for simulation.

Never add `--remote` while following this guide. Production migrations are a separate workflow described in [Deployment](deployment).

## Start the development server

```bash
npm run dev -- --local --ip 127.0.0.1 --port 8787 \
  --var EXPORT_BEARER_TOKEN:local-only-change-me
```

The token is a deliberately non-secret local example. Do not reuse it in production. The auth binding is needed by `/checkin`, `/report`, and `/api/responses` (`src/export.ts`, `src/index.ts`).

Wrangler simulates both `DB` and `EXTRACT_BUCKET` from `wrangler.toml`. Without Pushover credentials, no notification reaches a phone. Scheduled jobs do not automatically run in the ordinary local development loop.

## Exercise a complete local interaction

In a second terminal:

```bash
BASE_URL=http://127.0.0.1:8787
LOCAL_TOKEN=local-only-change-me

curl --fail "$BASE_URL/health"

curl --fail -H "Authorization: Bearer $LOCAL_TOKEN" \
  -H "Content-Type: application/json" \
  --data "{\"feeling\":\"calm\",\"intensity\":4,\"observed_at\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}" \
  "$BASE_URL/checkin"

curl --fail -H "Authorization: Bearer $LOCAL_TOKEN" \
  "$BASE_URL/api/responses"

curl --fail -H "Authorization: Bearer $LOCAL_TOKEN" \
  "$BASE_URL/report"
```

Expected results: `/health` returns `{"status":"ok"}`; the POST returns recorded HTML; the export contains a synthetic response with `prompt_id: null`; `/report` renders its health strip (`src/index.ts`, `src/record-response.ts`, `src/export.ts`).

For browser use, open `http://127.0.0.1:8787/checkin`. Supply any Basic-auth username and the local token as the password. Choose a feeling and intensity. Do not enter real personal notes into a disposable test database.

Manual entries alone do not create prompted participation data, and a new R2 bucket has no extract manifests. An **Absent** report cell is expected, not a failed startup (`src/health-facts.ts`, `src/health-strip.ts`).

## Check a change

```bash
npm run typecheck
npx --no-install vitest list
```

The second command collects test names without running them. For actual test execution, use a focused spec:

```bash
npm test -- test/manual-entry-api.spec.ts
```

`npm run ci` runs strict checking plus the full suite; `bash scripts/ci-local.sh` also reinstalls dependencies first (`package.json`, `scripts/ci-local.sh`). See [Testing](how-to-contribute--testing) for isolation and test-database details.

There is no `build` script. `npm run typecheck` does not emit an artifact; Wrangler bundles the Worker for development or deployment. `npm run deploy` is an outward-facing action, not a local validation step.

## Troubleshooting and cleanup

- `no such table`: apply local migrations in the same checkout before restarting the server.
- HTTP 401: confirm the local `EXPORT_BEARER_TOKEN` binding and the Bearer header or Basic password.
- HTTP 400 on catch-up: use a known vocabulary word, integer intensity 1–10, and a valid recent timestamp.

Stop Wrangler with Ctrl-C. Local state is ignored by `.gitignore`; retaining it preserves the synthetic entry. Do not delete local state that might contain someone else's work. See [Debugging](how-to-contribute--debugging) for more diagnosis.
