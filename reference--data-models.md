# Data models

D1 holds four tables defined by five additive migrations. `src/store.ts` provides row types and prepared statements; `test/setup.ts` separately creates a test schema rather than applying those migration files.

## Tables

| Table | Identity and key fields | Purpose |
| --- | --- | --- |
| `checkin_prompt` | `id` primary key; unique `response_token`; schedule/send/expiry timestamps; status | Sampling opportunity and delivery/outcome state |
| `checkin_response` | `id` primary key; nullable prompt foreign key; feeling, intensity, note, confidence, era, two timestamps | Prompted or manual observation |
| `weekly_summary` | Weekly `id` primary key and `sent_at` | Per-week summary claim/send record |
| `checkin_alert_state` | Alert `id` primary key; notified band, evaluation timestamp, counts, rate, date window | Persistent answer-rate alert state |

Definitions are in `migrations/0001_init.sql`, `migrations/0004_answer_rate_alert_state.sql`, and `migrations/0005_weekly_summary.sql`; response extensions are in migrations 0002 and 0003.

```mermaid
graph LR
    Prompt["checkin_prompt"] -->|optional link from response| Response["checkin_response"]
    Scheduler["Scheduler"] -->|insert and status| Prompt
    Capture["Prompt or manual write"] -->|upsert| Response
    Weekly["Weekly summary"] -->|per-week claim| Summary["weekly_summary"]
    Alert["Answer-rate evaluation"] -->|persist evaluation and notified band| State["checkin_alert_state"]
```

There is no user/account table or per-user ownership column (`src/store.ts`). This is a single-user application.

## Prompt identity and state

`promptId` in `src/store.ts` constructs `prompt-YYYY-MM-DD-wN`, where the date is London civil time and `N` is configured window order. `insertPrompt` uses `INSERT OR IGNORE`; its change count determines whether a scheduler invocation won creation.

`PromptStatus` in `src/store.ts` allows scheduled, sent, answered, declined, expired and failed. The SQL column is text without an equivalent status CHECK, so the TypeScript union is not itself a database constraint.

`closedPromptOutcome` classifies answered, declined and expired directly; overdue sent is expired for metrics. Still-open sent, scheduled and failed are not closed delivered outcomes. [Scheduling](features--scheduling) describes the actual write transitions; [Metrics](how-to-monitor--metrics) distinguishes the weekly summary's view.

## Response identity and time

| Field | Behavior |
| --- | --- |
| `id` | Prompted: `response-{prompt_id}`; manual: `manual-` plus UUID |
| `prompt_id` | Prompt foreign key; null for manual catch-up |
| `feeling` | Accepted current/retired word; old rows may embed a note |
| `intensity` | SQL range CHECK from 1 to 10; manual code additionally requires an integer |
| `note` | Nullable trimmed optional note |
| `confidence` | Nullable `weak` or `strong`, constrained in SQL |
| `vocab_era` | Nullable era provenance; current code defaults missing values to E5 |
| `observed_at` | Observation attribution time, used for API filtering |
| `submitted_at` | Actual write-path submission time; mutable on resubmission |

`recordResponse` and `recordManualResponse` in `src/record-response.ts` construct the records. `upsertResponse` in `src/store.ts` updates observation values on ID conflict. SQL does not declare `prompt_id` unique; one-response-per-prompt relies on the deterministic write-path ID.

The response upsert and prompt-state update are separate writes. A decline deletes the response before updating the prompt. There is no edit log or multi-statement transaction around these paths (`src/record-response.ts`).

## Migration sequence

| Migration | Change |
| --- | --- |
| `migrations/0001_init.sql` | Prompt and response tables |
| `migrations/0002_response_note_and_confidence.sql` | Nullable note and constrained confidence |
| `migrations/0003_response_vocab_era.sql` | Nullable vocabulary provenance |
| `migrations/0004_answer_rate_alert_state.sql` | Alert notification/evaluation state |
| `migrations/0005_weekly_summary.sql` | Per-week summary record |

Tests duplicate these definitions in `test/setup.ts`. Update and compare both when changing schema, then inspect production migration compatibility rather than relying only on API tests.

## Export interpretation

`listAllPromptsForExport` in `src/store.ts` explicitly omits capability tokens and notification IDs. It filters immutable `created_at` by a watermark, but prompt status remains mutable. Response exports deliberately remain unbounded because filtering mutable `submitted_at` can make an edited old row disappear.

For historical note interpretation, populated `note` means the feeling is already separate. With null `note`, downstream consumers split legacy feeling strings on the first `: ` if present. A migration timestamp cannot identify the transition because schema changes deploy before application code (`docs/analytics-extract.md`).

Populated `vocab_era` identifies submitted page/submit provenance; the shape validator also accepts well-formed era strings without checking that the era is documented. Null can mean a historical pre-stamping row or malformed metadata discarded by current code. Do not infer that every null is old, or silently label every old row with the current era.

See [Analytics extract](features--analytics-extract) and [Design decisions](background) for overwrite, row-count and point-in-time limits.
