# Analytics extract
Active contributors: Russell

Publish two daily D1 snapshots to R2 for read-only analytics consumption, with independent source-count evidence. This is a background product of the single Worker, not a separate service; see [Architecture](overview--architecture).

**Scope at `origin/main` (`1ccce217a04a3515530812afa0d016aca9520310`):** 2 feature TypeScript source files and 2 dedicated spec files; test/source file ratio **2:2 (1.0)**. This counts `src/analytics-extract.ts`, `src/analytics-extract-verify.ts`, `test/analytics-extract.spec.ts` and `test/analytics-extract-verify.spec.ts`, excluding shared storage, orchestration, scripts and documentation. Reachable path history has **one human contributor**, Russell; agent identities are excluded.

## Slots and write flow

`shouldRunExport` in `src/analytics-extract.ts` accepts only **[03:00, 03:15)** and **[15:00, 15:15) UTC** each day. The opening instant is included; 03:15 and 15:15 are excluded. There is no later catch-up scan. `runAnalyticsExtract` returns `extract_bucket_unconfigured` when the optional binding is absent, or `outside_export_window` outside those intervals.

`src/index.ts` captures one `now` at scheduled-handler start, runs scheduling, the weekly summary and answer-rate alert, then calls the extract. Gating and watermark use that captured instant, not the time the R2 upload finishes. Extraction has its own catch/log boundary (`analytics_extract_failed`); the initial scheduler call precedes that boundary and can prevent later jobs if it throws.

```mermaid
flowchart LR
    Tick["Scheduled now / UTC gate"] --> Read["Fetch prompts + responses"]
    Read --> Count["Independent D1 COUNT queries"]
    Count --> Flag["Flag disagreements; continue"]
    Flag --> Objects["Write two gzip JSONL objects"]
    Objects --> Manifest["Write v2 JSON manifest last"]
    Manifest --> Consumer["Consumer checks flags and tie-back"]
```

`ExportSlot` identifies the scheduled slot. `ExportManifest` records the actual captured `extraction_timestamp` and table metadata (`src/analytics-extract.ts`). Keys use the scheduled date and `030000` or `150000`, even when invoked several minutes after the hour:

| Object | Key pattern |
| --- | --- |
| Prompt snapshot | `raw/cloudflare/checkins/checkin_prompt/extraction_date=YYYY-MM-DD/HHMMSS.jsonl.gz` |
| Response snapshot | `raw/cloudflare/checkins/checkin_response/extraction_date=YYYY-MM-DD/HHMMSS.jsonl.gz` |
| Manifest | `raw/cloudflare/checkins/manifests/extraction_date=YYYY-MM-DD/HHMMSS.json` |

Each nonempty JSONL object has one JSON row per line and a final newline. Empty tables produce a valid gzip stream of an empty string, not a zero-byte gzip object. Compression uses the Worker `CompressionStream` API, with no runtime compression package (`src/analytics-extract.ts`).

## Data and integrity contract

`src/store.ts` selects prompt columns explicitly, excluding `response_token` and `notification_id`. Responses include the full exported row shape, including nullable note, confidence and vocabulary era, and manual entries with null `prompt_id`. These remain sensitive data despite credential exclusion; see [Data models](reference--data-models).

Version 2 manifests contain:

- Top level: `manifest_version: 2`, `extraction_timestamp`, `source_count_mismatch`, and `tables`.
- Each table: `object_key`, serialized `row_count`, independently queried `source_row_count`, and `source_count_mismatch`.

The intended tie-back is **source count = manifest row count = decompressed JSONL line count**. Manifest-to-JSONL equality alone cannot detect a short D1 read: both derive from the same in-memory array. Separate `COUNT(*)` queries make that discrepancy visible.

A disagreement **fails open**: `flagSourceCountMismatches` logs `analytics_extract_source_count_mismatch`, and the writer still lands both objects and a flagged manifest (`src/analytics-extract.ts`). Consumers must inspect top-level and table flags, not treat a landed manifest as clean data. Counts and fetches are separate reads; concurrent writes can also produce disagreement. There is no durable extract-failure table.

`validateManifestTieBack` in `src/analytics-extract-verify.ts` checks numeric equality and table-key prefixes. Missing `manifest_version` means legacy version 1: missing source counts are accepted but reported in `withoutSourceCount`. Present versions must be positive integers; versions 2 and above require source counts. Future positive integer versions retain that requirement. `parseExportManifest` is a JSON parse/type cast, not comprehensive runtime schema validation; the tie-back helper does not independently reject a true mismatch flag when numbers agree.

`scripts/verify-analytics-extract.sh` adds operational download/decompression checks, including corrupt gzip failure and nonnegative integer count validation. It also enforces the v1/v2 source-count distinction. Neither numeric verifier replaces explicitly checking mismatch flags.

## Snapshot and rerun limits

- **Prompt membership watermark:** fetch and count both use `created_at <= extraction_timestamp` (`src/store.ts`). This bounds membership, not mutable prompt status as of that instant.
- **Responses deliberately have no watermark.** Re-answering updates `submitted_at`; filtering on it would drop previously existing responses and still pass a similarly filtered count. `observed_at` is not a creation clock either. Responses created or edited during extraction can appear after the manifest timestamp.
- **No transactional historical snapshot:** table fetches and counts are separate, unpaged reads. All rows, JSONL strings and compressed bodies are materialized in memory; there is no bounded-row streaming/pagination guarantee.
- **Reruns overwrite:** the same slot reuses all three keys with unconditional `put`. There is no existing-manifest guard or immutable run ID. Writing the manifest last helps an initial landing, but a failed rerun can leave an old manifest beside partly replaced table objects.
- **Optional `--d1` verification is approximate:** `scripts/verify-analytics-extract.sh` reconstructs counts from current tables using prompt `created_at` and response `submitted_at`. Edits, deletes, request-start versus commit timing, and unbounded response extraction prevent it from proving historical consistency.

Older point-in-time/immutability language is therefore an aspiration, not the current guarantee; see [Design decisions](background).

## Consumer integration and changes

`docs/analytics-consumer.md` specifies bucket `checkin-analytics`, separate prompt/response import prefixes and the manifest monitoring prefix. Use a **bucket-scoped Object Read** R2 token stored in the consumer's secret store. The Worker writes through `EXTRACT_BUCKET`; consumer access needs no new Worker secret. Use the R2 S3-compatible endpoint, load the latest snapshot pair rather than append all snapshots as deltas, and preserve slot pairing.

The dependency boundary is D1 reads plus R2 writes: the producer does not call the analytics platform or Pushover. Connection/provisioning details belong in [Deployment](deployment); missing-slot and integrity interpretation also feeds the [Health report](features--health-report).

To change cadence, update slot constants and gating tests in `src/analytics-extract.ts` / `test/analytics-extract.spec.ts`, then review consumers and health due-slot behavior. For a schema change, update `src/store.ts`, manifest types, both verifiers and reader compatibility. Dedicated tests cover gate boundaries, gzip/field projection, watermark behavior, source mismatch, rerun key reuse, legacy manifests and malformed versions; they are not proof of production consumer hookup.

## Key source files

| File | Role |
| --- | --- |
| `src/analytics-extract.ts` | UTC gating, keys, compression, manifests and R2 writes |
| `src/analytics-extract-verify.ts` | Tie-back helper and consumer prefixes |
| `src/store.ts` | Export projections, watermark and independent counts |
| `src/index.ts` | Scheduled integration and failure logging |
| `scripts/verify-analytics-extract.sh` | Operator verification and optional approximate D1 counts |
| `docs/analytics-consumer.md` | Read-only consumer access and import configuration |
| `test/analytics-extract.spec.ts` | Producer behavior and failure cases |
| `test/analytics-extract-verify.spec.ts` | Manifest tie-back/version compatibility |
