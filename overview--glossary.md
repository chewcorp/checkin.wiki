# Glossary

These terms appear in the Worker, SQL schema, tests, and existing design documents. The distinctions matter when interpreting [API results](api), [participation metrics](how-to-monitor--metrics), and [analytics extracts](features--analytics-extract).

| Term | Meaning and source |
| --- | --- |
| Prompt | A scheduled sampling opportunity stored in `checkin_prompt`, with a capability token and delivery/outcome state (`src/store.ts`). |
| Response | A feeling/intensity record with optional note, confidence and era, stored in `checkin_response` (`src/store.ts`). |
| Capability URL | `/c/:token`, where possession of the prompt's random token authorizes its check-in path (`src/token.ts`, `src/index.ts`). |
| Decline | An explicit “Not now” outcome, separate from an answer and an expiry. It removes a prior response for that prompt (`src/record-response.ts`). |
| Closed delivered outcome | Answered, declined or expired; an overdue sent prompt is also treated as expired. Scheduled, failed and still-open sent prompts are excluded. “Delivered” is stored classification, not verified provider delivery: a no-op notifier can still mark sent (`src/store.ts`, `src/scheduler.ts`). |
| London date key | `YYYY-MM-DD` in `Europe/London`, used in prompt IDs and civil-day ranges (`src/london-time.ts`, `src/store.ts`). |
| Window index | The zero-based position of a configured daily prompt window, rendered as `wN` in prompt IDs (`src/scheduler.ts`, `src/store.ts`). |
| Target minute | A deterministic date/window-specific minute, not a new random value on each tick (`src/scheduler.ts`). |
| Last opportunity | A cron tick whose next 15-minute tick reaches or passes the window's exclusive end (`src/scheduler.ts`). |
| `observed_at` | Time attributed to the observation. Prompted records normally use send time; manual entries can backdate it (`src/record-response.ts`). |
| `submitted_at` | Real submission time, updated on response upsert; it is not an immutable row-creation timestamp (`src/record-response.ts`, `src/store.ts`). |
| Manual catch-up | An authenticated `/checkin` response with `prompt_id = null`, bounded by seven prior London calendar days through the current instant (`src/config.ts`, `src/record-response.ts`). |
| Vocabulary era | Version provenance such as E5, carried by the rendered page and stored as `vocab_era`. `WHEEL_ERA` sits beside the wheel definition (`src/feelings-wheel.ts`). |
| Confidence | Optional `weak` or `strong` self-rating, distinct from intensity (`migrations/0002_response_note_and_confidence.sql`). |
| Signed mood | Intensity with pleasant valence positive and unpleasant valence negative, used for weekly comparisons (`src/weekly-summary.ts`). |
| G1 | The pre-committed live-validation gate described in `docs/g1-gate-report.md`; its answer-rate threshold also informs operational alerting (`src/config.ts`). |
| Extract slot | Scheduled UTC snapshot identity, currently 03:00 or 15:00, used in R2 object paths (`src/analytics-extract.ts`). |
| Manifest | JSON sidecar recording extraction timestamp, table object keys and row counts. Version 2 adds source-count evidence (`src/analytics-extract.ts`). |
| Tie-back | Comparison of source row count, manifest row count and decompressed JSONL line count (`src/analytics-extract-verify.ts`, `scripts/verify-analytics-extract.sh`). |
| `source_count_mismatch` | Explicit warning that source counts disagree with fetched/exported rows; the writer still lands the extract (`src/analytics-extract.ts`). |
| `notified_status` | Retained answer-rate notification band; successful transition notices advance it, and an initially healthy evaluation can seed an `ok` baseline without a notice (`src/answer-rate-alert.ts`, `src/store.ts`). |
| Absent | No usable measurement exists. It must not be rendered as an invented zero rate (`src/health-strip.ts`). |
| Unreadable | A report source could not be read or parsed, distinct from an object that does not exist (`src/health-facts.ts`, `src/health-strip.ts`). |
