# Design decisions

Several contracts in checkin are intentionally small and local: one Worker, code-defined configuration, additive D1 changes, and downstream analytics over landed raw extracts. The implementation and its limitations are explained in `docs/analytics-extract.md`, `docs/checkin-ladder.md`, and `docs/g1-gate-report.md`.

## One runtime, explicit seams

`src/index.ts` combines HTTP and scheduled entry points rather than deploying separate services. Domain modules accept clocks and notifier interfaces, while `src/store.ts` centralizes SQL. This keeps local Worker tests close to runtime behavior without introducing a queue or workflow engine.

The agent harness in `.agentic/harness.yaml` is optional and removable, as stated in `AGENTS.md`; it is not a prerequisite for running the application.

## Observation time is not submission time

`src/record-response.ts` separates observation attribution from the actual submission instant. Manual catch-up makes that distinction visible, but prompted re-submission also changes stored values. `submitted_at` therefore cannot be treated as immutable row birth.

This is why `src/store.ts` does not filter response snapshots by submission watermark. Doing so would omit old observations edited after the watermark, falsely appearing as deletion. Solving precise as-of reconstruction requires a stronger write-history contract, not a filter tweak.

## London civil time and UTC slots

`src/london-time.ts` defines London civil-date conversion, including round-trip rejection of DST gaps. Prompt windows and manual bounds follow that calendar; analytics slot identities follow UTC (`src/scheduler.ts`, `src/analytics-extract.ts`).

The scheduler's last-opportunity fallback accounts for a discrete 15-minute clock and exclusive window ends. A target minute in the final interval is not necessarily reachable by a cron tick. [Scheduling](features--scheduling) explains the corrected behavior.

## Additive changes and row-shape interpretation

Production migrations precede code publication (`.github/workflows/deploy.yml`). Old code can consequently write legacy-shaped rows into an already-extended schema.

`migrations/0002_response_note_and_confidence.sql` adds nullable fields; historical parsing in `docs/analytics-extract.md` uses row shape, not migration time. `migrations/0003_response_vocab_era.sql` adds explicit provenance so pages crossing a vocabulary deploy boundary can identify the vocabulary actually displayed.

The vocabulary's design history is in [Lore](lore) and [Feelings vocabulary](features--feelings-vocabulary). Personal source material is not needed to understand the data contract.

## Extract goals versus current guarantees

`docs/analytics-extract.md` records an immutability goal and a raw-grain ELT approach. Current `executeAnalyticsExtract` in `src/analytics-extract.ts` reuses per-slot object keys, so repeating a slot overwrites its objects.

Writing the manifest last acts as a completion marker for an initial attempt. It does not safely certify a partially failed re-run while a previous manifest remains. Counts can catch changed row totals but not every same-count content mismatch (`docs/g1-gate-report.md`).

The source-count check also fails open: mismatched rows still land with `source_count_mismatch`. Consumers must inspect the flag, not just object existence. See [Analytics extract](features--analytics-extract).

## Evidence has limits

`docs/g1-gate-report.md` records that an extract-failure gate condition was not directly evaluated because its only signal was a Workers log event inaccessible to the available query credential. Landing-zone completeness was substitute evidence, not proof that no errors occurred.

The wiki preserves that distinction without reproducing personal production measurements. [Monitoring](how-to-monitor) explains the signals available today; [Maintenance](cleanup-opportunities) lists concrete follow-up work.
