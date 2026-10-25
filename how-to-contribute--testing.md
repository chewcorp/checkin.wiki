# Testing

Vitest uses Cloudflare's Workers pool to combine pure domain assertions, simulated D1/R2 integration and Worker HTTP tests. Use [Getting started](overview--getting-started) for an independent local HTTP check and [Development workflow](how-to-contribute--development-workflow) for review expectations.

## Configuration and isolation

`vitest.config.ts` calls `defineWorkersConfig`, loads `test/setup.ts`, reads bindings and the entry point from `wrangler.toml`, and injects the synthetic `EXPORT_BEARER_TOKEN = "test-export-token"` through Miniflare. `cloudflare:test` supplies `env` and `SELF`; `SELF.fetch` dispatches to the simulated Worker rather than contacting the example hostname over the network.

The configuration leaves the Workers pool's default isolated-storage behavior enabled; it does not set `isolatedStorage`, `singleWorker` or custom concurrency options. Treat each test's D1/R2 writes as disposable, not as shared fixtures for later tests. Several suites also explicitly clear rows in `beforeEach`; `test/report-api.spec.ts` clears simulated manifest objects. These fixtures are separate from a running Wrangler dev server's persistent local state. Await storage operations and consume response bodies before finishing a test.

`worker-configuration.d.ts` is at the **repository root** and augments `cloudflare:test`'s `ProvidedEnv` from `Env` in `src/index.ts`. `test/raw-imports.d.ts` declares Markdown `?raw` imports, allowing `test/vocabulary.spec.ts` to read documentation through Vite without runtime filesystem access.

`tsconfig.json` enables strict checking for `src`, `test` and the root declaration file, using ES2022, Bundler module resolution and Workers types. It also sets `noEmit` and `skipLibCheck`; typechecking is not a bundling or runtime compatibility test.

## Commands and their scope

Run from the repository root after the normal locked dependency installation:

```bash
# Static checking; no assertions run
npm run typecheck

# Collection only; no assertions run
npx --no-install vitest list

# One entire spec
npm test -- test/record-response.spec.ts

# One spec filtered by test title
npm test -- test/loop.spec.ts -t "sends every due window"

# Full suite
npm test

# Typecheck, then full suite
npm run ci
```

`bash scripts/ci-local.sh` adds `npm ci` before the final command. It is the hosted test-job entry point. No full test execution was performed for these pages; the earlier same-revision readiness audit passed typechecking and collect-only listing, plus synthetic local HTTP interaction.

## Handwritten test schema is not a migration test

`test/setup.ts` uses `beforeAll` and `CREATE TABLE IF NOT EXISTS` for four tables: `checkin_prompt`, `checkin_response`, `weekly_summary` and `checkin_alert_state`. It includes current note, confidence and vocabulary-era columns directly.

It **does not apply** the five SQL files in `migrations/`. Passing domain/API tests therefore does not establish that an existing database upgrades correctly. A field change needs coordinated review of `src/store.ts`, a suitable additive migration, and `test/setup.ts`. A local migration check uses `wrangler d1 migrations apply checkin --local` as documented in [Getting started](overview--getting-started); never substitute `--remote` in a contributor test.

## Pick the nearest regression layer

| Behavior | Existing evidence and entry points |
| --- | --- |
| HTTP liveness, capabilities, manual auth/write and export | `test/index.spec.ts`, `test/manual-entry-api.spec.ts`, `test/export-api.spec.ts`, `test/report-api.spec.ts` use `SELF.fetch` |
| Validation, declines, re-answering, observation bounds | `test/record-response.spec.ts` calls domain APIs against simulated D1 with explicit dates |
| London time, deterministic targets, overlapping windows and last ticks | `test/scheduler.spec.ts` tests pure decisions; `test/loop.spec.ts` persists scheduler results |
| Recap and alert transitions | `test/weekly-summary.spec.ts`, `test/answer-rate-alert.spec.ts` use injected recording/failing notifiers |
| Extracts and corrupt/count-mismatch paths | `test/analytics-extract.spec.ts` uses memory R2 and a D1 count/fetch stub; `test/analytics-extract-verify.spec.ts` checks tie-back |
| Report rules and source failures | `test/health-strip.spec.ts` tests pure assessment; `test/health-facts.spec.ts` uses simulated D1 and failure-capable memory R2 |
| Vocabulary and rendered form | `test/feelings-wheel.spec.ts`, `test/vocabulary.spec.ts` validate taxonomy, rendered markup, era fingerprint and documented retired words |
| Export helpers | `test/export.spec.ts` exercises auth/query/serialization helpers |

Prefer an explicit `Date` argument to waiting for a real clock tick. HTTP tests sometimes use the current clock and bracket `submitted_at`; they are not all fixed-time tests. Recording notifiers expose sent messages and can reject once to test retry behavior. `NoopNotifier` avoids Pushover but still changes scheduler/weekly state; see [Debugging](how-to-contribute--debugging). Console spies in `test/record-response.spec.ts` are restored with `vi.restoreAllMocks`; restore any added mocks similarly.

## Limits and counts

At the documented revision, `test/` contains **18 files: 16 `.spec.ts` files, `test/setup.ts` and `test/raw-imports.d.ts`**. The root `worker-configuration.d.ts` is not a nineteenth file under `test/`. Against 19 `src/*.ts` files, the spec/source file ratio is **16/19 = 0.84**, not code coverage.

`package.json` and `vitest.config.ts` configure no coverage script, coverage threshold or repository-specific filename rule beyond Vitest discovery defaults. Existing `.spec.ts` names are a convention, not an explicit custom enforcement mechanism. Rendered-string assertions do not execute the browser ladder; simulated storage and fake notifiers do not validate real Cloudflare upgrades, Pushover delivery or analytics consumer configuration. See [Dependencies](reference--dependencies).
