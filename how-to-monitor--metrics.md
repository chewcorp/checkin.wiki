# Metrics

checkin measures prompted participation, weekly signed mood, and analytics landing health. These are application-specific business/instrument signals; the checkout does not configure Prometheus, OpenTelemetry, an APM exporter, or a product-analytics SDK.

## Participation surfaces differ

| Surface | Window and denominator | Numerator/sample rule | Source |
| --- | --- | --- | --- |
| `/report` | 14 London civil days; closed delivered prompt outcomes | Answered prompts; any nonzero closed sample can be measured | `src/health-strip.ts`, `src/store.ts` |
| Drift alert | Same 14-day closed-outcome concept | Answered prompts; at least 14 closed opportunities required | `src/answer-rate-alert.ts`, `src/config.ts` |
| Weekly summary | Calendar week by prompt `scheduled_for`; non-null `sent_at` | Linked response rows; mood mean needs 3 current-wheel-scored answers | `src/weekly-summary.ts`, `src/store.ts` |

`closedPromptOutcome` in `src/store.ts` includes answered, declined and expired states, plus sent prompts whose expiry is strictly earlier than observation time. It excludes failed, scheduled and still-open sent prompts. Decline counts in the denominator but is not an answer.

The weekly queries do not apply that closed-outcome filter. They can count still-open links, and manual entries are excluded because they have no prompt. A stored send timestamp can also come from `NoopNotifier`, so “delivered” here is stored application classification, not independently verified provider delivery.

## Report bands and absence

`src/health-strip.ts` floors the displayed percentage. It classifies at least 75% as healthy, 50–74% as friction, and below 50% as failure.

No closed observations means **Absent**, not zero percent. Zero answers out of a nonzero closed denominator is a real measured zero. The report has no 14-prompt minimum; the alert does. These bands describe check-in participation, not a clinical interpretation of mood.

See [Health report](features--health-report) for the read-model types and rendered attributes.

## Extract health

The canonical UTC slots are 03:00 and 15:00 (`src/analytics-extract.ts`). `src/health-strip.ts` allows 15 minutes before a slot is due, then checks every due slot in its lookback.

| Signal | Meaning |
| --- | --- |
| Last refresh | Captured extraction timestamp of the selected readable manifest |
| Missing due slot | No readable manifest for an expected completed slot |
| Unreadable | Read/body/parse/metadata failures, not just a missing object |
| Older than 24 hours | Selected refresh is strictly more than one day old |
| Integrity match/mismatch | Version-2+ manifest flags, not a re-download of table objects |
| Integrity unknown | Legacy manifest without source-count evidence |

A recent successful slot does not erase an earlier missing due slot until that gap leaves the lookback. `scripts/smoke-report.sh` exposes these readings in deploy/CI logs but does not recompute landed-table integrity.

Run the verifier described in [Analytics extract](features--analytics-extract) when checking manifest counts against gzip rows. Counts can still miss same-count content changes or mixed-attempt objects.

## Signed weekly score

`signedMood` in `src/weekly-summary.ts` maps pleasant intensity to positive values and unpleasant intensity to negative values using the current wheel. Unknown/retired words can count as responses without contributing a score.

The formatter suppresses means below three scored answers and only compares weeks when both have enough data. Notes and confidence do not weight the score. It is not interchangeable with raw intensity, the report percentage, or the operational drift threshold.

## Extending metrics

Start with the owning pure calculation and deterministic tests, then update its presentation and consumers. If changing a denominator, review report, alert and summary together and explicitly decide whether their differences remain intended.

No timing/histogram/request-ID pipeline is implied by these counters. Adding performance telemetry requires a separate instrumentation and retention design. Cross-link new signals from [Monitoring](how-to-monitor) and specify privacy-safe dimensions; do not put personal mood values into high-cardinality operational labels.
