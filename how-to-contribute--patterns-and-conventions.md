# Patterns and conventions

The code uses small TypeScript modules with explicit domain inputs and prepared D1 statements. Most expected rejection paths return typed results, while dependency failures throw and are handled at selected orchestration boundaries (`src/record-response.ts`, `src/store.ts`, `src/index.ts`).

## Domain results and boundary errors

`RecordResponseResult` and `RecordManualResponseResult` in `src/record-response.ts` are discriminated unions. Callers inspect `ok` and map known reasons to HTTP status codes in `src/index.ts`. Add a new rejection reason to the type and handler together.

Do not assume a global error middleware exists. The scheduled handler in `src/index.ts` separately catches weekly-summary, answer-rate and extract failures; scheduling runs before those catches. HTTP handlers also differ in how malformed request JSON is handled. Read the specific path before promising a uniform error envelope.

## Explicit clocks and calendar boundaries

Domain operations accept a `Date`, so tests can choose exact instants without depending on the machine clock (`src/scheduler.ts`, `src/record-response.ts`, `src/weekly-summary.ts`). Production boundaries obtain the actual time in `src/index.ts`.

London civil dates are not UTC dates. `getLondonParts` and `fromLondonWallClock` in `src/london-time.ts` handle London presentation and wall-clock conversion. The latter round-trips its result and rejects nonexistent spring-forward times. Do not replace calendar-day shifts with a blanket 24-hour subtraction.

Extract slots are deliberately UTC (`src/analytics-extract.ts`). Keep this distinction visible in names, tests and documentation.

## Persistence and schema evolution

`src/store.ts` is the shared location for row types and prepared statements. Bind user-controlled values rather than interpolating them into SQL. Migrations are additive: nullable `note`, `confidence` and `vocab_era` were added without repurposing existing columns (`migrations/0002_response_note_and_confidence.sql`, `migrations/0003_response_vocab_era.sql`).

Tests create their own schema in `test/setup.ts`. A migration or row-shape change therefore needs a matching test setup review; running the test suite alone does not prove production migrations match that handwritten schema.

`upsertResponse` in `src/store.ts` replaces values on a stable prompted response ID. There is no response edit-history table. Response writes and prompt-status updates are separate operations. See [Data models](reference--data-models) and [Design decisions](background) before adding snapshot-time filters.

## Idempotency is local to each operation

- Prompt creation uses `INSERT OR IGNORE` on a deterministic prompt ID (`src/store.ts`, `src/scheduler.ts`).
- Weekly summaries have a per-week row (`src/weekly-summary.ts`, `migrations/0005_weekly_summary.sql`).
- Extracts reuse scheduled-slot object keys (`src/analytics-extract.ts`).

These are different guarantees. None makes a whole cron invocation a distributed transaction or gives exactly-once external delivery.

## HTML and browser state

HTML and script serialization helpers live in `src/checkin-page.ts`. Keep user-visible values escaped for their output context. The form captures selected feeling, confidence and intensity before asynchronous submission, and changing a parent selection clears deeper choices.

The vocabulary definition and era constant live together in `src/feelings-wheel.ts`; structural tests in `test/feelings-wheel.spec.ts` protect the mapping. When changing vocabulary, follow [Feelings vocabulary](features--feelings-vocabulary), not just the HTML.

## Logging and secrets

Use `log` from `src/logger.ts` for JSON events. Response paths log IDs and reasons rather than feelings or notes, and `test/record-response.spec.ts` checks this omission. The logger itself accepts arbitrary fields and does not centrally redact every value, so callers remain responsible for safe fields.

Never put prompt capability URLs, bearer tokens, notes or mood values into new logs. `scripts/smoke-report.sh` is an example of reporting derived state without printing credentials or the raw HTML. See [Logging](how-to-monitor--logging).

## Repository workflow

`AGENTS.md` and `.agentic/local-policy.md` require work under the scope epic's sub-issue tree, with no GitHub milestones. `.agentic/harness.yaml` says agents may not merge or force-push. No formatter, pre-commit quality hooks, or explicit naming-rule linter is configured in `package.json`; match surrounding code and do not describe an unenforced preference as a tool-enforced rule.

Use [Development workflow](how-to-contribute--development-workflow) for the change/check/review cycle.
