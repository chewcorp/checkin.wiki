# Development workflow

Use a scoped issue branch, make a small source-and-test change, run appropriate checks, then request human review. The checked-in policy and workflows define the current delivery process; historical aspirations may describe different guarantees.

## 1. Establish scope and branch

Read `AGENTS.md`, `.agentic/local-policy.md` and `.agentic/harness.yaml`. Confirm the issue belongs to the #1 Project MVP sub-issue tree; do not assign a GitHub milestone. The branch convention is `issue-{issue}-{slug}`, for example `issue-123-local-report-fix` for a hypothetical issue 123.

Agents must not merge or force-push. These are harness policy settings, not evidence that GitHub branch protection mechanically enforces them. No branch-name validation job is defined in `.github/workflows/ci.yml` or `.github/workflows/deploy.yml`; repository settings are outside this source inspection.

## 2. Prepare a local-only environment

Follow [Getting started](overview--getting-started) for Node 22, locked installation, local D1 migrations and a loopback server with dummy auth. Do not copy production secrets or personal observations into development.

`npm run dev` invokes Wrangler. There is no separate frontend build: HTML, CSS and browser script live in `src/checkin-page.ts`, and Wrangler bundles `src/index.ts`. `npm run typecheck` emits no build artifact.

## 3. Change the relevant boundary

| Change | Inspect together |
| --- | --- |
| Collection UI or write validation | `src/checkin-page.ts`, `src/record-response.ts`, `test/record-response.spec.ts`, `test/manual-entry-api.spec.ts` |
| Timing or delivery | `src/scheduler.ts`, `src/config.ts`, `src/notifier.ts`, `test/scheduler.spec.ts`, `test/loop.spec.ts` |
| Stored field | `src/store.ts`, `migrations/`, `test/setup.ts`, affected exporters/readers |
| Extract or report behavior | `src/analytics-extract.ts`, `src/health-facts.ts`, `src/health-strip.ts`, their dedicated specs |

Keep London civil time separate from UTC extract slots. Use explicit clocks and injected notifiers where the domain APIs support them. Consult [Patterns and conventions](how-to-contribute--patterns-and-conventions) and [Data models](reference--data-models), especially before assuming two D1 statements are transactional.

## 4. Check and describe evidence

From the repository root, the available check levels are:

```bash
npm run typecheck
npx --no-install vitest list
npm test -- test/manual-entry-api.spec.ts
npm run ci
```

Choose the appropriate commands; these lines are alternatives of increasing scope, not a claim that collection executes assertions. `npm run ci` runs strict checking followed by the full suite. The canonical `bash scripts/ci-local.sh` first runs `npm ci`, then `npm run ci`; it reinstalls dependencies. See [Testing](how-to-contribute--testing) for focused selection and fixture limitations.

Before review, inspect the diff for unrelated/generated changes and sensitive material. State the issue, behavior, schema/consumer implications, checks actually completed and remaining risks. There is no configured coverage threshold, lint/format gate or custom test-filename enforcement in the checked-in quality configuration.

## 5. Human review, then automated release

`.github/workflows/ci.yml` runs on pull requests and pushes to `main`:

- The test job uses Node 22 and `bash scripts/ci-local.sh`.
- A separate `smoke-report` job contacts the configured **production** `/report`. It is not a preview of branch code and needs the configured URL and auth secret.

`.github/workflows/deploy.yml` runs on `main` pushes or manual dispatch. Its deploy job requires its own successful test job and a `main` ref. It substitutes the production D1 ID, ensures the R2 bucket, applies remote migrations, synchronizes Worker secrets, deploys, then smokes `/health` and `/report`. Deployment is serialized without cancelling an in-progress run. It does not depend on the separate CI workflow's report-smoke job.

`npm run deploy` is an outward-facing Wrangler command, not a contributor check. Routine release uses the main pipeline; see [Deployment](deployment). Smoke success verifies limited route/markup behavior, not real Pushover delivery, complete extract integrity or correct user outcomes.

## Evidence for this documentation

These pages were written from source inspection. An earlier readiness audit at revision `1ccce217a04a3515530812afa0d016aca9520310` passed typechecking, collected tests and exercised synthetic local HTTP interaction. No new tests, installation, deployment or production interaction were performed for these contributor pages.
