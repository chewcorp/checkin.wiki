# Maintenance

These are source-backed maintenance opportunities, not a claim that unexecuted code is dead or that every older dependency is unsafe. The largest risks concern export self-description, durable operational evidence, and duplicated contracts.

## Extract correctness and failure evidence

| Opportunity | Evidence | Useful next step |
| --- | --- | --- |
| Make repeated slots self-describing | `src/analytics-extract.ts` overwrites per-slot keys; `docs/g1-gate-report.md` describes stale manifests over partial re-runs | Use attempt-specific objects or another publication protocol that cannot certify mixed attempts |
| Define precise historical reconstruction | Mutable response submission time and prompt status in `src/store.ts` | Design immutable creation/version history before adding as-of filters |
| Preserve extract failure evidence | `src/index.ts` logs failures; `docs/g1-gate-report.md` links the durable-signal gap to issue #61 | Add queryable failure state or another durable operator signal |
| Handle growth deliberately | Export helpers in `src/store.ts` fetch full tables without pagination | Revisit the documented volume/CPU trigger before growth exceeds query/runtime limits |

Issue #62 and the gate report record reconstruction limitations. Review [Design decisions](background) and [Analytics extract](features--analytics-extract) before changing this behavior; a locally cleaner filter can silently lose historical rows.

## Keep duplicated contracts aligned

`test/setup.ts` hand-creates tables while `migrations/` independently defines production schema. A source-of-truth migration fixture or explicit schema comparison would catch drift that unit tests against the handwritten schema cannot.

Answer-rate semantics also span `src/store.ts`, `src/answer-rate-alert.ts`, `src/health-strip.ts`, and `src/weekly-summary.ts`. Their current denominators and sample rules are not identical. Add cross-surface contract tests before consolidating helpers.

`src/config.ts` contains both operational thresholds and manual-entry limits. `wrangler.toml` duplicates default window values in local and production sections. Treat configuration changes as behavior changes, with [Testing](how-to-contribute--testing) covering both clocks and identity.

## File concentration

`src/checkin-page.ts` combines server markup, CSS, client state and submission code. `src/health-strip.ts` combines health classification and HTML rendering. These are visible concentration points, not measured cyclomatic-complexity findings.

Use the actual file-size and churn tables in [By the numbers](by-the-numbers) to choose a narrow refactor. Extracting presentation or pure assessment separately may help, but preserve existing browser output and data-state tests.

## Quality and operations gaps

`package.json` configures strict typing and tests, but no conventional formatter, local lint script, coverage threshold, or unused-dependency check. `.gitignore` covers `.env` and `.dev.vars` but not all environment variants, IDE state or OS files.

There is no checked-in incident escalation procedure, automated rollback, distributed tracing, or generic logging-redaction layer. These are opportunities to document and enforce concrete contracts rather than adding tooling without a defined use.

Dependency changes should start with a compatibility review of `package.json` and `package-lock.json`; no registry freshness audit was performed for this wiki. No dead-code or TODO backlog page is included because the survey did not establish actionable findings in those categories.
