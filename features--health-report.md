# Health report
Active contributors: Russell

`GET /report` renders instrument health: recent prompted participation and analytics landing freshness/integrity. It does not display personal response contents or replace the public liveness endpoint. See [API](api) and [Metrics](how-to-monitor--metrics).

**Scope at `origin/main` (`1ccce217a04a3515530812afa0d016aca9520310`):** 2 feature source files, `src/health-facts.ts` and `src/health-strip.ts`, plus 3 spec files, `test/health-facts.spec.ts`, `test/health-strip.spec.ts` and `test/report-api.spec.ts`; test/source file ratio **3:2 (1.5)**. Shared HTTP/auth, storage, extract and clock modules are excluded. Reachable path history has **one human contributor**, Russell; agent identities are excluded.

## Facts, pure assessment and rendering

```mermaid
flowchart LR
    Request["GET /report"] --> Auth["HTTPS / shared-token auth"]
    Auth --> Facts["loadHealthFacts"]
    D1["D1 prompt metadata"] --> Facts
    R2["R2 manifest heads"] --> Facts
    Facts --> Assess["assessHealth: pure rules"]
    Assess --> HTML["renderHealthStrip: HTML"]
```

`loadHealthFacts` in `src/health-facts.ts` performs D1/R2 I/O concurrently and returns `HealthFacts`: explicit `observedAt`, delivered prompt metadata, and extract facts. It does not load response feelings, intensity or notes.

`assessHealth` in `src/health-strip.ts` is a pure transformation into `HealthStrip`, with independent `AnswerReading` and `ExtractReading` unions plus an overall `glance`. `renderHealthStrip` renders that assessment with denominator details and machine-readable `data-*` attributes. Keeping these layers separate enables deterministic rule tests without R2/D1 mocks.

The facts reader queries all D1 rows with `sent`, `answered`, `declined` or `expired` status and non-null `sent_at`; it does not time-bound or paginate that SQL. It derives London dates from IDs shaped `prompt-YYYY-MM-DD-wN`, logging `health_prompt_unparsed` and excluding unparseable IDs. Pure assessment then applies the date window.

## Answer-rate rules

The window is **14 London civil days**, inclusive of today's London date and the preceding 13 dates (`trailingLondonWindow`, `src/health-strip.ts`). It is based on prompt-ID date, not response observation time or a rolling 336-hour interval.

`closedPromptOutcome` in `src/store.ts` recognizes answered, declined and expired outcomes. A `sent` prompt counts as expired only when `expires_at` is non-null and **strictly earlier than** `observedAt`; at exact equality it remains open. Scheduled, failed and still-open sent prompts do not enter the report denominator.

- Numerator: answered closed delivered prompts.
- Denominator (`sent` in the read model): answered + declined + expired closed delivered prompts.
- Declines are their own category, neither answers nor expiries.
- Manual responses do not create prompted participation.
- No closed prompts means **Absent**, not `0/0` or an invented 0%. With closed prompts but no answers, 0% is a genuine measurement.

The displayed integer percentage is `floor(answered * 100 / sent)`.

| Percentage | Band / label |
| --- | --- |
| At least 75% | `healthy` / Healthy |
| At least 50%, below 75% | `friction` / Friction review |
| Below 50% | `failure` / Friction failure |

There is **no minimum 14-prompt sample gate** on this report. Do not copy that rule from [Alerting](how-to-monitor--alerting), or substitute the [Weekly summary](features--weekly-summary)'s sent-timestamp denominator.

## R2 reads: missing is not unreadable

`loadExtract` in `src/health-facts.ts` distinguishes:

| Evidence | Fact/reading |
| --- | --- |
| No `EXTRACT_BUCKET` binding | Absent, `no-bucket` |
| No readable manifests and no read/parse errors within the search | Absent, `no-manifest` |
| No readable manifests, but one or more failures | Unreadable, with a representative key |
| At least one readable manifest | Landed, retaining its last refresh and any stale causes |

It first probes exact expected keys over the trailing **7 elapsed days**, including a slot as soon as its scheduled time starts. Missing R2 objects (`get` returns null) are not read errors. Rejected gets, failed body reads, invalid JSON and incomplete manifest metadata become `unreadableKeys`.

A manifest head requires a parseable extraction timestamp and both table entries. Version 1 (including absent version) requires numeric `row_count` and string `object_key`. Version 2 and above additionally requires numeric source counts and boolean table/top-level mismatch flags. Invalid version values or incomplete metadata are unreadable, not silently treated as legacy.

Only when **no readable manifest** was found in the normal probes does a bounded fallback run:

- List one UTC-date prefix at a time, newest day first, offsets **0 through 400 inclusive**: at most 401 daily list calls.
- Read at most **25 additional candidate objects**, skipping already attempted keys.
- Reverse-sort keys within a day and stop at the first readable head.
- No continuation-page loop is implemented for a listed day.

This preserves an older “last refreshed” value behind missing or corrupt recent manifests without scanning forever. It is not an exhaustive bucket-history guarantee. A listing error becomes unreadable evidence; R2 failures do not erase already collected readable heads. D1 failures, in contrast, propagate from `loadHealthFacts` rather than being converted into an absent reading.

## Due slots, freshness and integrity

`dueExportSlots` in `src/health-strip.ts` derives its schedule from `src/analytics-extract.ts`. An extract slot becomes due when **scheduled time + 15 minutes <= observation time**. At 15:10 UTC the 15:00 slot is still writing; at exactly 15:15 it is due. The same rule applies at 03:15.

The selected latest head is ordered by descending extraction-timestamp string, then descending slot key for ties. Freshness checks **every due slot in the seven-day window**, not just the latest:

- A due slot without a head is `missed-slot`, unless a failed key identifies it as `unreadable-manifest`.
- Other unreadable keys also remain stale causes.
- The selected head adds `older-than-24h` only when its timestamp is **more than** 24 hours old. Exactly 24 hours is permitted if no other cause exists.

A later successful extract does not erase an earlier missing slot until that slot ages out of the lookback. With readable evidence the reading remains **Landed + Stale**, not Absent, and retains its refresh timestamp.

Integrity is separate from freshness:

| Integrity | Interpretation |
| --- | --- |
| `match` | Version 2+ with no true top-level or table mismatch flag |
| `mismatch` | Version 2+ with any such flag true |
| `unknown` | Legacy version 1; source counts unverified |

These are **manifest-reported** classes. The report does not download gzip tables, compare numeric counts, verify object existence or recompute tie-back; integrity is taken from flags, not inferred from count equality. Only the selected latest head supplies the displayed integrity. Use the [analytics verifier](features--analytics-extract) for landed-data checks.

Overall `glance` is `healthy` only for a healthy measured answer rate plus a landed, current, `match` extract. Both readings absent gives `absent`; every other combination gives `attention`, including current legacy data with unknown integrity.

## Authenticated route and change points

`handleReport` in `src/index.ts` accepts **GET only**; other methods return 405 before redirect/auth. For GET, non-loopback HTTP redirects to HTTPS with 308 before the auth challenge. Loopback hosts are exempt for local development.

`authorizeReport` in `src/export.ts` accepts Bearer authentication or Basic with the configured `EXPORT_BEARER_TOKEN` as password; Basic username is ignored. Missing configuration or invalid credentials returns 401 with a Basic challenge. Successful HTML sets `Cache-Control: private, no-store` and `X-Content-Type-Options: nosniff`. This shared-secret report is separate from unauthenticated `/health`, which reports liveness rather than dependency or instrument health.

Change assessment and rendering in `src/health-strip.ts`, reader behavior in `src/health-facts.ts`, and transport/auth in `src/index.ts` / `src/export.ts`. Tests cover London boundaries, percentage bands, absence versus measured zero, open/closed outcomes, due-slot grace, earlier missed slots, unreadability, fallback to older heads, legacy integrity and authenticated HTML behavior. See [Patterns and conventions](how-to-contribute--patterns-and-conventions) for explicit clocks and boundary handling.

## Key source files

| File | Role |
| --- | --- |
| `src/health-facts.ts` | D1 metadata, R2 probes, manifest-head parsing and bounded fallback |
| `src/health-strip.ts` | Read-model types, pure assessment, due slots and HTML |
| `src/store.ts` | Shared closed-outcome semantics |
| `src/analytics-extract.ts` | Canonical UTC slots and manifest key construction |
| `src/index.ts` | `/report` routing, transport and response headers |
| `src/export.ts` | Shared report authorization |
| `test/health-facts.spec.ts` | Reader integration and R2 failure/legacy cases |
| `test/health-strip.spec.ts` | Pure metrics, freshness and rendering cases |
| `test/report-api.spec.ts` | Auth, HTTPS, headers and live report integration |
