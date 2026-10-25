# Lore

checkin's recorded history begins on **2026-08-13** and reaches this snapshot on **2026-10-24**, at `1ccce217a04a3515530812afa0d016aca9520310`. The story below follows commits reachable from that revision; dates are their recorded author calendar dates, not inferred release dates. [By the numbers](by-the-numbers) supplies reproducible sizes and activity counts; [Overview](overview) describes the current service.

The present repository has 19 TypeScript source modules and 16 specification files, a 16:19 spec/module ratio. Russell is the sole human committer; agent authors are not separate human maintainers. This history concerns implementation and design changes, not personal records or health outcomes.

## 1. 2026-08-13: a Python scaffold becomes a Worker

The initial commit, `18fa331`, had no source modules. Later that day, `aa69e2b` introduced a FastAPI service with SQLite persistence: [src/checkin/app.py](https://github.com/chewcorp/checkin/blob/aa69e2b/src/checkin/app.py), [src/checkin/store.py](https://github.com/chewcorp/checkin/blob/aa69e2b/src/checkin/store.py) and [src/checkin/__init__.py](https://github.com/chewcorp/checkin/blob/aa69e2b/src/checkin/__init__.py), configured by [pyproject.toml](https://github.com/chewcorp/checkin/blob/aa69e2b/pyproject.toml). These links target the historical commit because those files no longer exist at HEAD. The prototype offered a liveness endpoint and create/list/get check-in routes.

It did not become a second maintained backend. On the same date, `86ba14e` deleted those Python files and their Python project manifest, added the TypeScript Worker entry in `src/index.ts`, and introduced the D1 schema in `migrations/0001_init.sql`. The replacement initially had `/health` and a scheduled-handler placeholder.

The subsequent M1 commit, `f1e2d98`, supplied scheduling, a check-in form, response storage and Pushover notifications through `src/scheduler.ts`, `src/checkin-page.ts`, `src/record-response.ts`, `src/store.ts` and `src/notifier.ts`. M2, `6cec510`, added bearer-token JSON retrieval through `src/export.ts`. The current runtime descends from the Worker rather than the earlier FastAPI API. The history proves the replacement; it does not establish an undocumented reason for choosing it.

## 2. 2026-08-14–19: the form becomes a versioned vocabulary

On August 14, `cb63a22` introduced the feelings-wheel check-in page and `src/feelings-wheel.ts`. On August 16, `fe46337` expanded the taxonomy to its 6×6×6 structure, and `aaad25f` integrated a progressive-disclosure ladder plus optional note/confidence fields. The corresponding additive schema change is `migrations/0002_response_note_and_confidence.sql`; the design is preserved in `docs/checkin-ladder.md`.

The wheel also gained a source-driven rendering path: `bf4ad26` added `scripts/generate-wheel-svg.mjs` and generated `docs/feelings-wheel.svg` on August 16. It is a derived diagram, not an independently maintained taxonomy.

Vocabulary revisions continued on August 18 (`d586fcd`, `3562b8f`, `1eaeae8`), reaching E5. On August 19, `7dead9c` added response vocabulary-era provenance and `migrations/0003_response_vocab_era.sql`. This is why the current data model keeps an era as well as a word: historical wording is not silently rewritten when the displayed wheel changes. The surviving mapping and catalog documents are `docs/feelings-vocabulary.md` and `docs/feelings-catalog.md`; see [Feelings vocabulary](features--feelings-vocabulary) for current behavior.

## 3. 2026-08-15: analytics leaves the Worker boundary

While the form was evolving, `35ccce9` introduced a daily gzip JSONL extract to R2 in `src/analytics-extract.ts`. The same day's `eb24816` added consumer guidance and tie-back verification through `docs/analytics-consumer.md`, `src/analytics-extract-verify.ts` and `scripts/verify-analytics-extract.sh`.

Also on August 15, `e6c31db` added a second daily slot at 15:00 UTC alongside 03:00 UTC. Deployment prerequisites were made explicit in `193a367`, and `efa6cd9` made an already-existing R2 bucket a successful condition in `scripts/ensure-r2-bucket.sh`. These commits document a growing service boundary: D1 remains the operational store, while R2 is the downstream landing zone. See [Analytics extract](features--analytics-extract).

## 4. 2026-09-14–17: integrity checks become explicit about their limits

On September 14, `bd5ea02` added independent D1 source counts rather than trusting an extract array and its manifest to corroborate each other. `0db1878` introduced a watermark and stricter version-2 manifest handling. Then `4727a43` removed the response-export timestamp bound because response submission timestamps are mutable; `86c31e7` corrected the reconstruction claim.

The resulting contract is narrower than a historical point-in-time snapshot: prompt reads are watermark-bounded, response reads are not, and reads/counts are not one transaction. On September 16, `799cb9e` changed a source-count mismatch from a closed failure into a published extract with mismatch evidence. Current `src/analytics-extract.ts` logs the mismatch and marks the manifest; consumers must check it. Re-running a slot writes the same keys again, so current code does not guarantee immutable old objects.

Two other September changes reinforced the UI/data boundary. `26bc863` added era-union vocabulary validation in `src/vocabulary.ts` on September 16; `79c6dcc` added submit-time `WHEEL_ERA` fallback and export checks on September 17. Retired displayed words remain accepted through the compatibility vocabulary rather than being erased.

The custom Cursor environment was also retired: `e22ea0a` removed [.cursor/Dockerfile](https://github.com/chewcorp/checkin/blob/3d0ea70/.cursor/Dockerfile) and [.cursor/environment.json](https://github.com/chewcorp/checkin/blob/3d0ea70/.cursor/environment.json) on September 16, after configuration fixes on September 9 (`13bf322`) and September 14 (`3d0ea70`). Those links target the last configuration-fix commit. That is a removed development convenience, not a runtime migration.

## 5. 2026-09-28–30: summaries, health reporting and an explicit decline

September 28 brought three distinct capabilities: `6063514` introduced the weekly Pushover summary in `src/weekly-summary.ts`; `2aa07cc` introduced the answer-rate alert in `src/answer-rate-alert.ts`; and `23a4484` introduced `/report` through `src/health-facts.ts` and `src/health-strip.ts`.

Follow-up commits on September 28–29 separated notification state from undelivered attempts (`066753f`), tightened summary timing/claims (`aa5f28a`), and changed summary scoring to signed valence (`525000f`). The temporary weekly-summary migration became `migrations/0005_weekly_summary.sql`, leaving alert state in `migrations/0004_answer_rate_alert_state.sql`.

The report gained corrupt-manifest handling, integrity validation and bounded fallback scans through September 29 (`e09c3e2`, `0d02d13`, `a6d739e`, `efece3c`). `ca1eaac` added the post-deploy report smoke check in `scripts/smoke-report.sh`; subsequent same-day fixes adjusted parsing and the accepted freshness state.

On September 29, `e7d97eb` added a one-tap decline as a third prompt outcome; it reached the mainline merge on September 30 (`b0cdf0f`). An explicit decline is a persisted prompt state, not an invented response or a silent timeout. Report, alert and weekly-summary counting rules are related but are not interchangeable: follow [Health report](features--health-report), [Alerting](how-to-monitor--alerting) and [Weekly summary](features--weekly-summary) for their separate current contracts.

## 6. 2026-10-01–24: catch-up entry and scheduler edge cases

On October 1, `268cb65` added authenticated manual catch-up entry at `/checkin`, separating observation time from submission time without fabricating a prompt. `d87ed46` interpreted offset-free form times as London wall clock, and `4ec0cd1` rejected nonexistent DST-gap times and unsupported naive timestamps with seconds. Export readback tests followed that day (`cf1c6d6`). The current implementation spans `src/checkin-page.ts`, `src/record-response.ts` and `src/london-time.ts`, with integration evidence in `test/manual-entry-api.spec.ts`.

Scheduling then changed for the first time since its August introduction. On October 13, `a32229b` added a last-in-window cron-tick fallback for hashed targets that would otherwise fall after the final available tick. On October 14, `86d9078` made every overlapping due window eligible and clamped the scheduled timestamp to the send tick. These changes are still visible in `src/scheduler.ts`, with coverage in `test/scheduler.spec.ts` and `test/loop.spec.ts`. They fix specific timing decisions; they do not prove a production-incident cause or outcome.

Finally, `0674f77` repointed repository self-references to `chewcorp` on October 24; merge `1ccce21` is this wiki's source revision. The canonical repository is [chewcorp/checkin](https://github.com/chewcorp/checkin).

## Oldest surviving building blocks

These are feature proxies measured by their current implementation paths. “Later changes” is the number of non-merge commits touching that exact path after its introduction, through this snapshot; it excludes the introduction itself. It is not semantic change detection, a count of releases, or rename-following archaeology.

| Surviving building block | Repository path | Introduced | Introduction commit | Later changes |
| --- | --- | --- | --- | ---: |
| Worker entry/liveness | `src/index.ts` | 2026-08-13 | `86ba14e` | 13 |
| Initial D1 schema | `migrations/0001_init.sql` | 2026-08-13 | `86ba14e` | 0 |
| Prompt scheduler | `src/scheduler.ts` | 2026-08-13 | `f1e2d98` | 2 |
| Served check-in form | `src/checkin-page.ts` | 2026-08-13 | `f1e2d98` | 9 |
| D1 store helpers | `src/store.ts` | 2026-08-13 | `f1e2d98` | 13 |
| Export helpers | `src/export.ts` | 2026-08-13 | `6cec510` | 3 |
| Wheel data | `src/feelings-wheel.ts` | 2026-08-14 | `cb63a22` | 9 |
| R2 extraction | `src/analytics-extract.ts` | 2026-08-15 | `35ccce9` | 5 |

The unchanged first migration does not mean the schema stopped evolving: four later migration files add or extend storage. Likewise, the export helper path later gained authentication helpers beyond its original JSON-export role.

## Growth checkpoints

Physical source lines include blanks, comments and embedded markup, counted only under `src/` at each named tree. Python counts apply only to the short-lived Python scaffold; all later rows are TypeScript. Branch checkpoints are evidence of those trees, not a claim that each was a production deployment.

| Date | Commit/checkpoint | Source files | Physical source lines |
| --- | --- | ---: | ---: |
| 2026-08-13 | `aa69e2b`: Python scaffold | 3 | 149 |
| 2026-08-13 | `86ba14e`: Worker skeleton | 1 | 19 |
| 2026-08-13 | `f1e2d98`: scheduled loop and form | 10 | 710 |
| 2026-08-13 | `6cec510`: JSON retrieval | 11 | 824 |
| 2026-08-19 | `7dead9c`: vocabulary-era storage | 14 | 1,797 |
| 2026-09-17 | `79c6dcc`: submit-time era fallback | 15 | 2,205 |
| 2026-10-24 | `1ccce21`: current main snapshot | 19 | 4,383 |

The major runtime replacement happened on the first day; later growth is additive around the Worker. The source nearly doubled between the September 17 checkpoint and the current tree as reporting, summaries, alerts, declines and manual entry accumulated. This measures source size, not development effort or user benefit.

## Key source files and evidence

| Repository path | Historical role |
| --- | --- |
| [src/checkin/app.py](https://github.com/chewcorp/checkin/blob/aa69e2b/src/checkin/app.py), [src/checkin/store.py](https://github.com/chewcorp/checkin/blob/aa69e2b/src/checkin/store.py), [pyproject.toml](https://github.com/chewcorp/checkin/blob/aa69e2b/pyproject.toml) | Deleted Python prototype; historical links target `aa69e2b` |
| `src/index.ts`, `migrations/0001_init.sql` | Worker/D1 replacement and surviving initial schema |
| `src/feelings-wheel.ts`, `src/vocabulary.ts` | Current wheel and compatibility vocabulary |
| `src/analytics-extract.ts`, `src/analytics-extract-verify.ts` | Evolving snapshot and integrity contract |
| `src/scheduler.ts`, `test/scheduler.spec.ts` | Old scheduler with October timing fixes |
| `src/record-response.ts`, `test/manual-entry-api.spec.ts` | Prompted/manual response evolution |
| Local run artifact: .factory/wiki/statistics.json | Exact path-touch and growth measurements; not a tracked source file |

Dates and path histories can be checked with `git log <revision> --no-merges --date=short --format='%h %ad %s' -- <repo-root-path>` and the named commit diffs. Historical paths in this page are explicitly identified as deleted; all other source references describe the snapshot tree.
