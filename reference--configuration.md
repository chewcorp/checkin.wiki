# Configuration

`wrangler.toml` defines the Worker runtime, bindings and cron schedule. `src/config.ts` and the feature modules hold domain constants; there is no settings UI or general feature-flag service.

## Wrangler environments

| Setting | Local/default | Production |
| --- | --- | --- |
| Worker name | `checkin` | `checkin` |
| Entry point | `src/index.ts` | Same entry |
| Compatibility date | `2024-08-13` | Inherited runtime setting |
| D1 binding | `DB` | `DB` |
| D1 database name | `checkin` | `checkin` |
| D1 database ID | `local-checkin-db` | CI replaces placeholder with repository variable |
| Migrations | `migrations/` | Same directory |
| R2 binding | `EXTRACT_BUCKET` | `EXTRACT_BUCKET` |
| R2 bucket | `checkin-analytics`, local simulation uses preview bucket `checkin-analytics-preview` | `checkin-analytics` |
| Cron | `*/15 * * * *` | `*/15 * * * *` |

The production database placeholder is `__CLOUDFLARE_D1_DATABASE_ID__`. `.github/workflows/deploy.yml` replaces it before running Wrangler. Do not copy the local ID into a production binding.

Wrangler environment variables and binding arrays have environment-specific definitions here. The production deploy explicitly supplies `BASE_URL`; do not assume the top-level loopback URL becomes the desired production URL.

## Variables and secrets

| Name | Consumer | Meaning |
| --- | --- | --- |
| `BASE_URL` | `src/scheduler.ts` | Origin used to build prompt links; local default `http://127.0.0.1:8787` |
| `SCHEDULE_WINDOWS` | `src/scheduler.ts` | Comma-separated London wall-time windows |
| `PUSHOVER_TOKEN` | `src/index.ts`, `src/notifier.ts` | Pushover application token |
| `PUSHOVER_USER` | `src/index.ts`, `src/notifier.ts` | Pushover destination user key |
| `EXPORT_BEARER_TOKEN` | `src/export.ts` | Shared secret for export, manual entry and report |
| `CLOUDFLARE_API_TOKEN` | Deployment tooling | Cloudflare API credential, not a Worker business variable |
| `CLOUDFLARE_ACCOUNT_ID` | Deployment tooling | Deployment account |
| `CLOUDFLARE_D1_DATABASE_ID` | Deployment workflow | GitHub variable used for production binding substitution |

Default `SCHEDULE_WINDOWS` is `09:00-11:00,13:00-15:00,17:00-19:00` (`wrangler.toml`, `src/config.ts`). Window order supplies the index used in persistent prompt IDs, so reordering is a data-identity change as well as a scheduling edit.

If either Pushover credential is absent, `src/index.ts` builds `NoopNotifier`. Protected HTTP endpoints fail closed if their expected export secret is missing.

Use only the dummy local binding in [Getting started](overview--getting-started). Production secret provisioning belongs in [Deployment](deployment).

## Domain constants

| Constant or rule | Value | Source |
| --- | --- | --- |
| Calendar timezone | `Europe/London` | `src/config.ts` |
| Active prompt day | 08:00 inclusive to 20:00 exclusive | `src/config.ts`, `src/scheduler.ts` |
| Prompt TTL | 16 hours after send | `src/config.ts`, `src/record-response.ts` |
| Cron period assumed by fallback | 15 minutes | `src/scheduler.ts` |
| Manual backdate boundary | Midnight seven prior London days through now | `src/config.ts`, `src/record-response.ts` |
| Alert window | 14 London calendar days inclusive | `src/config.ts`, `src/answer-rate-alert.ts` |
| Alert pass line | At least 0.75 | `src/config.ts` |
| Alert sample floor | 14 closed delivered prompts | `src/config.ts` |
| Current vocabulary era | E5 | `src/feelings-wheel.ts` |
| Label budget | 12 characters, with tests defining exceptions | `src/feelings-wheel.ts`, `test/feelings-wheel.spec.ts` |
| Extract slots | 03:00 and 15:00 UTC | `src/analytics-extract.ts` |
| Extract slot window | 15 minutes | `src/analytics-extract.ts` |
| Manifest version | 2 | `src/analytics-extract.ts` |
| Weekly mean sample floor | 3 valenced answers | `src/weekly-summary.ts` |
| Weekly send window | Sunday 20:00 through Monday before 08:00 London | `src/weekly-summary.ts` |
| Health rate bands | Healthy ≥75%; friction ≥50%; failure below 50% | `src/health-strip.ts` |
| Health manifest probe | Seven-day recent slot lookback | `src/health-strip.ts`, `src/health-facts.ts` |
| Health fallback bounds | At most 25 object reads across day prefixes up to 400 days back | `src/health-facts.ts` |

The report and alert do not share every minimum-sample rule. See [Metrics](how-to-monitor--metrics) before changing a threshold in only one place.
