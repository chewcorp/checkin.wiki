# checkin

checkin is a lightweight mood check-in service for a single user. A Cloudflare Worker sends scheduled prompt links through Pushover, records responses in D1, and exports snapshots to R2 for downstream analytics (`README.md`, `src/index.ts`, `wrangler.toml`).

## What it does

- [Check-ins](features--checkins) support a prompted response, a one-tap decline, or an authenticated manual catch-up entry.
- [Feelings vocabulary](features--feelings-vocabulary) provides a progressively disclosed wheel with optional confidence and notes.
- [Scheduling](features--scheduling) chooses a daily target inside each London-time window and avoids duplicate prompt rows.
- [Analytics extracts](features--analytics-extract) publish two daily snapshots with row-count manifests.
- [Weekly summaries](features--weekly-summary) send a compact Pushover recap.
- [Health reporting](features--health-report) shows response participation and extract freshness; [alerting](how-to-monitor--alerting) notifies on answer-rate drift.

These capabilities share one entry point, `src/index.ts`, and one deployment. The HTML/CSS/browser script in `src/checkin-page.ts` is part of the Worker, not a separate frontend application.

## Where to start

| Goal | Page |
| --- | --- |
| Run it locally without production credentials | [Getting started](overview--getting-started) |
| Understand request and cron flows | [Architecture](overview--architecture) |
| Make a change | [Contributing](how-to-contribute) |
| Inspect HTTP contracts | [API](api) |
| Understand stored data | [Data models](reference--data-models) |
| Diagnose missing prompts or stale extracts | [Debugging](how-to-contribute--debugging) |
| Learn how the implementation evolved | [Lore](lore) |

## Scope and authority

`AGENTS.md` identifies GitHub issue [#1 Project MVP](https://github.com/chewcorp/checkin/issues/1) as the requirements record. Work belongs in its sub-issue tree, not GitHub milestones. `docs/mvp-scope.md` is a mirror; older documents retain historical repository URLs.

This wiki describes revision `1ccce217a04a3515530812afa0d016aca9520310` on `main`. Historical requirements sometimes differ from current guarantees, especially snapshot immutability and point-in-time reconstruction. See [Design decisions](background) before changing those contracts.
