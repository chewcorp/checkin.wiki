# Monitoring

checkin exposes liveness, a protected instrument-health report, structured logs, and one persistent business alert. These signals answer different questions; none alone proves every scheduled job or analytics consumer is healthy (`src/index.ts`, `src/health-facts.ts`, `src/answer-rate-alert.ts`).

## Choose a signal

| Question | Signal | Interpretation |
| --- | --- | --- |
| Can the Worker respond? | Public `/health` | Liveness only; it does not read D1 or R2 |
| Are prompts being answered and extracts landing? | Protected `/report` | Participation, freshness and manifest-reported integrity |
| Why did a tick or submission behave this way? | [Logging](how-to-monitor--logging) | JSON events and safe metadata |
| Is response participation below the gate threshold? | [Alerting](how-to-monitor--alerting) | Stateful 14-day breach/recovery notification |
| Do landed objects match their counts? | Analytics verification | Separate gzip/manifest/source-count checks |

The endpoint implementations are in `src/index.ts`. [Health report](features--health-report) explains why absent, unreadable and stale are distinct.

## Local check

After [Getting started](overview--getting-started):

```bash
BASE_URL=http://127.0.0.1:8787
LOCAL_TOKEN=local-only-change-me
curl --fail "$BASE_URL/health"
curl --fail -H "Authorization: Bearer $LOCAL_TOKEN" "$BASE_URL/report"
```

Fresh local state can render both report cells absent. A manual synthetic response does not manufacture a prompted participation denominator or an extract manifest.

## Production checks and evidence limits

`.github/workflows/deploy.yml` checks health and runs `scripts/smoke-report.sh` after deployment. `.github/workflows/ci.yml` also checks the existing production report during PR/main CI. Those checks do not stand up or exercise the PR's own preview environment.

`docs/g1-gate-report.md` identifies a log-query access limitation: the available credential could not directly evaluate extract-failure events, so landing completeness was used as substitute evidence. A complete landing zone does not establish that no failed re-run occurred.

No request tracing, application-performance metrics exporter, automated escalation rota, or error-to-issue pipeline is configured in the checkout. [Metrics](how-to-monitor--metrics) distinguishes the implemented business signals from those absent capabilities. See [Debugging](how-to-contribute--debugging) for symptom-driven diagnosis.
