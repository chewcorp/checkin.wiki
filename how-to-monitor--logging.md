# Logging

`src/logger.ts` emits JSON objects through `console.log`. Callers supply a level, an event name, and primitive metadata; there is no logging-service SDK, central redaction processor, or request-trace context.

## Event shape

```json
{
  "level": "warn",
  "event": "response_rejected",
  "reason": "invalid"
}
```

This is a synthetic example of the contract in `src/logger.ts` and `src/record-response.ts`. The logger does not add its own timestamp; the runtime log envelope may add one.

Levels are `info`, `warn`, and `error`. Events provide the useful filtering key; do not infer success from an `info` line without understanding the state transition that produced it.

## Useful event families

| Family | Examples | Source |
| --- | --- | --- |
| Cron start and prompting | `scheduler_run`, scheduler decision/send events | `src/index.ts`, `src/scheduler.ts` |
| Capture | `response_rejected`, `response_accepted`, `manual_response_accepted`, `prompt_declined` | `src/record-response.ts` |
| Export reads | `responses_exported` | `src/index.ts` |
| Extract write | `analytics_extract_source_count_mismatch`, `analytics_extract_failed` | `src/analytics-extract.ts`, `src/index.ts` |
| Report reads | `health_manifest_read_failed`, `health_manifest_unreadable`, `health_extract_read_failed`, `health_prompt_unparsed` | `src/health-facts.ts` |
| Weekly summary | `weekly_summary_sent`, `weekly_summary_failed` | `src/weekly-summary.ts`, `src/index.ts` |
| Answer-rate alert | `answer_rate_evaluated`, `answer_rate_alert_skipped`, `answer_rate_alert_sent`, `answer_rate_alert_failed` | `src/answer-rate-alert.ts` |

Consult the emitting file for exact fields. Missing Pushover credentials select a successful no-op notifier: a stored sent state or weekly success event does not prove external delivery. [Scheduling](features--scheduling) and [Weekly summary](features--weekly-summary) document this distinction.

## Where to inspect

Local Wrangler prints Worker events to its development terminal. Production events belong to Cloudflare's Worker logging surface; `docs/g1-gate-report.md` refers to Workers Observability and records that the deploy credential could not query its history.

For an operator with appropriate Cloudflare access, a live tail can be requested from the repository root:

```bash
npx --no-install wrangler tail --env production --format json
```

This is an authenticated production read, not part of local setup. No history-query API, retention guarantee, log-export destination, or observability provisioning is configured in `wrangler.toml`. Live tail is not evidence about an already-completed gate window.

## Safe fields

`src/record-response.ts` records IDs and reasons rather than user-authored payloads. `test/record-response.spec.ts` verifies that an invalid feeling value does not appear in log output. `scripts/smoke-report.sh` reports derived data attributes without printing the bearer token or raw HTML.

The logger accepts arbitrary fields, and several failure paths include `error.message`. These conventions are not automatic protection against every future secret-bearing error. Avoid feelings, notes, capability URLs, Basic headers, bearer tokens, and provider response bodies.

When adding a new event:

1. Choose a stable event name in the owning module.
2. Add only the IDs, reason codes, counts or safe state needed to diagnose it.
3. Test both the expected metadata and omission of sensitive input.

For alerts based on durable state rather than log search, see [Alerting](how-to-monitor--alerting). For extract failures that currently have no durable record, see [Maintenance](cleanup-opportunities).
