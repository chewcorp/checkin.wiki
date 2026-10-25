# API

`src/index.ts` exposes a small HTTP interface for check-ins, response export, health reporting, and liveness. Success responses are HTML except for the JSON export and health endpoint; there is no shared JSON error envelope or machine-readable OpenAPI schema.

## Routes

| Path | Supported interaction | Authorization | Success |
| --- | --- | --- | --- |
| `/health` | GET liveness; current handler has no method guard | None | 200 JSON `{"status":"ok"}` |
| `/c/:token` | GET form, POST answer or decline | Prompt capability token | 200 HTML |
| `/checkin` | GET manual form, POST manual answer | Bearer or Basic password | 200 HTML |
| `/api/responses` | GET filtered responses | Bearer only | 200 JSON array |
| `/report` | GET health strip | Bearer or Basic password | 200 HTML |

Routes and method guards live in `src/index.ts`. Other paths return 404. Prompt route matching permits hexadecimal path tokens, but authorization still requires an existing D1 row; generated tokens contain 64 hexadecimal characters (`src/token.ts`, `src/store.ts`).

## Authentication and transport

The expected shared secret is `EXPORT_BEARER_TOKEN`. `authorizeExport` in `src/export.ts` accepts `Authorization: Bearer <token>`. `authorizeReport` in the same file additionally accepts Basic auth, where the password is the token and the username is ignored.

Missing configuration fails closed. `/checkin` and `/report` return a Basic challenge on unauthorized requests. Their non-loopback HTTP URLs redirect to HTTPS with 308. That redirect is not a universal middleware applied to every endpoint (`src/index.ts`). Use HTTPS in production for all token-bearing requests.

See [Security](security) for capability lifetime, cache behavior, and credential handling.

## Prompted answer and decline

POST JSON to the same prompt URL that rendered the page:

```json
{
  "feeling": "calm",
  "intensity": 4,
  "note": "synthetic local example",
  "confidence": "strong",
  "vocab_era": "E5"
}
```

`handleCheckinToken` in `src/index.ts` requires a feeling and intensity, converts intensity to a number, and calls `recordResponse` in `src/record-response.ts`. Use an integer from 1 to 10. The prompted domain path checks its range; the manual path additionally checks integer-ness.

The feeling must be in the current/retired vocabulary union. Confidence is `weak`, `strong`, or absent/null. An omitted era defaults to `WHEEL_ERA`; malformed era metadata is discarded to null and logged without rejecting the answer (`src/vocabulary.ts`, `src/record-response.ts`).

For decline, send:

```json
{"decline": true}
```

This deletes a prior response for that prompt and marks its outcome declined. A prompted response uses a stable `response-{prompt_id}` ID; resubmission replaces the stored answer rather than creating history (`src/record-response.ts`, `src/store.ts`).

An unknown token returns 404. Invalid or expired submissions return 400 with `Unavailable`. GET can render unavailable/expired HTML with 200, so HTTP status alone does not prove a prompt remains answerable (`src/index.ts`, `src/checkin-page.ts`).

## Manual catch-up

POST `/checkin` with shared-token authorization and an explicit observation timestamp:

```json
{
  "feeling": "calm",
  "intensity": 4,
  "observed_at": "2026-10-25T10:30:00Z"
}
```

The timestamp above is illustrative; use a recent time when making a real request. `recordManualResponse` in `src/record-response.ts` accepts observations from midnight seven London calendar days before today through the current instant. It rejects future/out-of-range observations.

`YYYY-MM-DDTHH:mm` without an offset is interpreted as London wall time. Other ISO-style datetimes need an explicit offset or `Z`; nonexistent spring-forward wall times are rejected. Other parseable date forms follow `Date.parse`, so normalized ISO timestamps are the safest API format (`src/record-response.ts`, `src/london-time.ts`).

Manual records have a generated `manual-` ID, null `prompt_id`, and a real `submitted_at`. They do not create a prompt or add an opportunity to prompted answer-rate denominators (`src/store.ts`).

Expected errors include 401 for failed auth, 405 for unsupported methods after auth, and 400 for malformed JSON, missing fields, validation failures, or an observation outside the window (`src/index.ts`).

## Response export

GET `/api/responses?from=<timestamp>&to=<timestamp>` returns an array with:

```json
[
  {
    "id": "manual-example",
    "prompt_id": null,
    "feeling": "calm",
    "intensity": 4,
    "note": null,
    "confidence": null,
    "vocab_era": "E5",
    "observed_at": "2026-10-25T10:30:00.000Z",
    "submitted_at": "2026-10-25T10:31:00.000Z"
  }
]
```

This is synthetic data, not a production sample. Serialization is defined in `src/export.ts`.

`from` and `to` filter `observed_at` inclusively, and results sort ascending. `parseExportQuery` validates parseability but does not normalize filter strings; `listResponses` compares the supplied strings in SQL. Prefer canonical UTC ISO strings matching stored values. No pagination, reversed-range rejection, or alternate sort is implemented (`src/export.ts`, `src/store.ts`).

Bad timestamps return 400; bad authorization returns 401; non-GET requests return 405. Historical concatenated feeling/note rows are exported unchanged, so downstream parsing must follow [Data models](reference--data-models).

## Report and local examples

`GET /report` returns HTML derived from D1 prompt outcomes and R2 manifests, not an API response array. Its response uses private/no-store caching and nosniff headers (`src/index.ts`). See [Health report](features--health-report) for its data attributes and absence semantics.

Use the loopback-only commands in [Getting started](overview--getting-started) for submission and readback. Contract examples are exercised in `test/index.spec.ts`, `test/manual-entry-api.spec.ts`, `test/export-api.spec.ts`, and `test/report-api.spec.ts`.

## Key source files

| File | Purpose |
| --- | --- |
| `src/index.ts` | Routes and HTTP responses |
| `src/export.ts` | Authorization, filter parsing, JSON shape |
| `src/record-response.ts` | Answer, decline and manual-entry rules |
| `src/store.ts` | Queries, row types and update behavior |
