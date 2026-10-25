# Debugging

Reproduce failures with synthetic records, loopback HTTP and simulated storage before touching live resources. Follow [Getting started](overview--getting-started); production operations belong in [Deployment](deployment), not this local runbook.

## Establish a safe baseline

Use a checkout without production `.dev.vars` credentials. The examples assume the local migration setup is complete and a server started with:

```bash
npm run dev -- --local --ip 127.0.0.1 --port 8787 \
  --var EXPORT_BEARER_TOKEN:local-only-change-me
```

Do not supply Pushover secrets, `--remote` or `--env production`. A missing Pushover configuration chooses `NoopNotifier` in `src/index.ts`; it is not a general read-only mode. Keep all observation content synthetic.

```bash
curl --fail http://127.0.0.1:8787/health
curl --fail -H 'Authorization: Bearer local-only-change-me' \
  http://127.0.0.1:8787/report
```

`/health` reports liveness only. Its success does not establish D1 schema, R2 freshness or notification delivery.

## D1: missing table or column

Apply the checked-in migrations to the **same local checkout/state directory** as the server:

```bash
npx --no-install wrangler d1 migrations apply checkin --local
npx --no-install wrangler d1 execute checkin --local \
  --command "SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name"
npx --no-install wrangler d1 execute checkin --local \
  --command "PRAGMA table_info(checkin_response)"
```

Compare with `migrations/` and `src/store.ts`. Vitest passing does not fix or validate this database: `test/setup.ts` creates its own current schema instead of replaying migrations. Do not delete `.wrangler/` as a first response; it may contain local work. See [Data models](reference--data-models).

## Auth, route and payload failures

| Symptom | Local diagnosis |
| --- | --- |
| 401 on `/checkin` or `/report` | Confirm the dummy binding on the running process. Use Bearer auth, or Basic with any username and the token as password. Missing configuration rejects every credential (`src/export.ts`). |
| Basic works for HTML but not export | `/api/responses` accepts **Bearer only**; preserve the exact `Bearer ` prefix. |
| 308 redirect | `/checkin` and `/report` upgrade non-loopback HTTP. Use `127.0.0.1`, `localhost` or IPv6 loopback locally; do not infer that every route redirects. |
| 400 on manual POST | Send JSON with an allowed case-sensitive feeling, integer intensity 1–10 and `observed_at` no later than now and no earlier than midnight London seven calendar dates ago. Offset-less form timestamps use London time; nonexistent DST wall times reject. |
| 404 or unavailable capability | `/c/:token` matches lowercase hexadecimal tokens. Use only a synthetic local prompt; check its existence and expiry without copying a real capability URL into logs. |
| Export filters appear wrong | `from`/`to` filter `observed_at`, not submission time. Use canonical UTC ISO strings; malformed dates reject, and parseable alternatives are not normalized by the query parser. |

Inspect `src/index.ts`, `src/export.ts` and `src/record-response.ts`; compare with `test/manual-entry-api.spec.ts` and `test/record-response.spec.ts`. See [Check-ins](features--checkins) for prompted/manual differences rather than assuming identical validation paths.

## Scheduler: no prompt or unexpected sent row

Ordinary local dev does not automatically exercise cron. To invoke the handler deliberately, restart the loopback server with Wrangler's local scheduled-test endpoint enabled:

```bash
npm run dev -- --local --ip 127.0.0.1 --port 8787 --test-scheduled \
  --var EXPORT_BEARER_TOKEN:local-only-change-me
# In another terminal; mutates only this local simulated state:
curl --fail 'http://127.0.0.1:8787/__scheduled?cron=*/15+*+*+*+*'
```

This runs **all** scheduled products, not just prompting. `src/index.ts` ignores the event's scheduled timestamp and captures `new Date()`: changing a request's nominal event time will not move the domain clock. For deterministic past/DST cases, use the explicit-date patterns in `test/scheduler.spec.ts` and `test/loop.spec.ts` rather than changing production configuration.

Read `scheduler_skipped.reason`: `outside_active_hours`, `no_matching_window`, `before_target`, `already_final` and `insert_conflict` mean different things. Targets and window IDs use London dates, active hours are `[08:00,20:00)`, and the last in-window tick can send before the hashed target. All overlapping due windows are considered (`src/scheduler.ts`). Inspect metadata only:

```bash
npx --no-install wrangler d1 execute checkin --local \
  --command "SELECT id,status,scheduled_for,sent_at,expires_at FROM checkin_prompt ORDER BY id"
```

Failed prompt rows are final to the normal scheduler, not automatic retry candidates. A no-op send still marks a prompt `sent` with a 16-hour expiry; `prompt_sent` is not proof of phone delivery. A no-op weekly summary also retains its weekly claim, while the answer-rate alert respects `deliversNotifications` when advancing notified state. See [Scheduling](features--scheduling) and [Weekly summary](features--weekly-summary).

## Extracts and report states

- Extract gates are `[03:00,03:15)` and `[15:00,15:15)` **UTC**, not London time. There is no later catch-up scan. Use explicit clocks and memory R2 as in `test/analytics-extract.spec.ts` for deterministic local diagnosis.
- Missing `EXTRACT_BUCKET` skips the writer; an empty configured bucket instead yields no manifests. Check binding names in `wrangler.toml` against [Configuration](reference--configuration).
- `analytics_extract_source_count_mismatch` is fail-open: a flagged manifest still lands. Rerunning a slot overwrites its keys; do not interpret a manifest as an immutable historical snapshot.
- In `/report`, Absent is expected with no closed delivered prompts or no manifests. Manual records do not create prompted participation. Unreadable means read/parse failures, not merely missing objects.
- A later successful extract does not clear an earlier missed due slot inside the seven-day lookback. Slots become due after 15 minutes; integrity is based on manifest flags, not downloaded table verification.

For a **synthetic slot already written to local R2**, the verifier can be restricted to local objects. Replace the example date with that local slot; do not add `--d1`:

```bash
PATH="$PWD/node_modules/.bin:$PATH" WRANGLER_R2_FLAGS=--local \
  bash scripts/verify-analytics-extract.sh \
  raw/cloudflare/checkins/manifests/extraction_date=2026-01-02/030000.json
```

`scripts/verify-analytics-extract.sh` otherwise defaults to remote R2; its optional `--d1` path calls the live D1 API even if R2 is local. It checks decompression and numeric tie-back, not every mismatch flag independently. See [Analytics extract](features--analytics-extract) and [Health report](features--health-report) for snapshot and classification limits.

The report smoke script can also target loopback explicitly:

```bash
BASE_URL=http://127.0.0.1:8787 EXPORT_BEARER_TOKEN=local-only-change-me \
  bash scripts/smoke-report.sh
```

It checks auth/markup and token absence, not that the instrument must be healthy.

## Read logs without creating a privacy problem

`src/logger.ts` writes JSON through **`console.log` for every level**, including `warn` and `error`. Searching only stderr misses those events. Correlate event/reason and synthetic prompt ID; never add full requests, authorization headers, capability links or response notes to debug output.

`src/index.ts` catches failures separately for summary, alert and extract, but its initial scheduler call is outside those catches. A scheduler/D1 exception can prevent later products; absence of `analytics_extract_failed` is not proof extraction ran. No durable extract-failure record or distributed tracing is implemented. Continue with [Monitoring](how-to-monitor).
