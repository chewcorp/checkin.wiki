# Tooling

The repository uses npm, strict TypeScript, Wrangler and Vitest; operational shell helpers and a source-driven SVG generator complete the local toolset. External agent harnesses/plugins are optional additions, not runtime dependencies.

## npm entry points

`package.json` is a private ESM package with five direct development dependencies and no runtime npm dependencies. Use Node 22 to match hosted CI and `npm ci` to reproduce `package-lock.json`; see [Dependencies](reference--dependencies) for version details.

| Command | Actual behavior |
| --- | --- |
| `npm run dev` | `wrangler dev`; add explicit local/loopback options from [Getting started](overview--getting-started) |
| `npm run typecheck` | `tsc --noEmit` with strict `tsconfig.json`; no artifact |
| `npm test` | `vitest run`; supports file and `-t` title filters |
| `npm run ci` | Typecheck, then the full test suite |
| `npm run wheel-svg` | Node experimental type stripping plus the SVG generator; overwrites reference artwork |
| `npm run deploy` | `wrangler deploy`; an external action, **not** a local check |

There is no `build`, lint, format or coverage npm script, configured coverage threshold, or custom test-name enforcement. Wrangler handles Worker bundling; there is no separate frontend/package workspace. Legacy Python ignore entries in `.gitignore` do not establish a current Python app or Python test pipeline.

## Shell and hosted tools

| Repo-root path | Purpose and boundaries |
| --- | --- |
| `scripts/ci-local.sh` | Bash with `set -euo pipefail`; runs `npm ci` then `npm run ci`. Reinstalls dependencies. |
| `.github/workflows/ci.yml` | Node 22 test job on PRs/main pushes; independent production `/report` smoke job |
| `.github/workflows/deploy.yml` | Own test gate, serialized main-only deploy job, production setup/migrations/secrets and route smokes |
| `scripts/smoke-report.sh` | Bash, curl, Python 3 and temporary file; checks authenticated report markup without printing token/raw HTML. Can target loopback via explicit environment. |
| `scripts/verify-analytics-extract.sh` | Bash, Wrangler, jq and gunzip; downloads and verifies manifest/table counts. Remote R2 by default; `WRANGLER_R2_FLAGS=--local` restricts object reads. Optional `--d1` adds live API reads using curl/Cloudflare credentials. |
| `scripts/ensure-r2-bucket.sh` | Creates an external R2 bucket or accepts already-owned status; handles the R2-not-enabled error. Not local setup. |

The verifier calls `wrangler` directly, so put the locally installed executable on `PATH` when needed. Its optional current-D1 comparison is not proof of a transactionally consistent historical snapshot. Follow [Debugging](how-to-contribute--debugging) for local-only commands and [Deployment](deployment) for production tooling; do not run provisioning or deployment helpers as a documentation validation step.

Hosted actions use `actions/checkout@v4`, `actions/setup-node@v4` and `cloudflare/wrangler-action@v3` as applicable. CI's report smoke reads the existing production service, not a branch-specific preview. Secrets and GitHub variables are documented in [Configuration](reference--configuration).

## Feelings-wheel SVG generator

`scripts/generate-wheel-svg.mjs` imports `WHEEL` directly from `src/feelings-wheel.ts` using Node's `--experimental-strip-types`; its comment specifies Node **22.6 or newer**. It derives arc geometry, tint/ink choices and escaped labels, then writes `docs/feelings-wheel.svg`.

```bash
npm run wheel-svg
```

This command changes a tracked documentation asset; review its diff when intentionally updating vocabulary. The SVG is reference artwork, not the live check-in widget. The browser interface remains embedded in `src/checkin-page.ts`; historical `docs/mockups/` files are not deployed apps. See [Feelings vocabulary](features--feelings-vocabulary).

## Optional agent control plane

`AGENTS.md` identifies the external `rgh-mms` harness at `https://github.com/xchewtoyx/rgh-mms.git`, pinned to **v0.1.0**, profile **generic**. `.agentic/harness.yaml` points to the hand-maintained `.agentic/local-policy.md`, declares capabilities and uses `bash scripts/ci-local.sh` as the local check.

Its delivery settings specify `issue-{issue}-{slug}`, prohibit agent merge and force-push, disable release-on-milestone-complete, and leave contracts disabled. Repository instructions require scope epic #1 and sub-issues, **not GitHub milestones**; generic harness terminology does not change that. The harness is removable convenience infrastructure, not a prerequisite for ordinary npm/Worker development.

`.claude/settings.json` adds the external `xchewtoyx/rgh-market` marketplace with automatic updates and enables `rgh-pre@rgh-plugins` and `rgh-sme@rgh-plugins`. This is an agent configuration declaration, not evidence the plugins are installed, available in every client, or enforced by CI. The referenced external harness/plugin implementations were not fetched or audited for this wiki.

## Local artifacts and sensitive material

`.gitignore` excludes `node_modules/`, `.wrangler/`, `dist/`, `.dev.vars`, `.env` and local `data/`. Ignore rules are not access controls: keep production secrets, private observations and capability URLs out of local examples and generated assets. See [Security](security) and [Testing](how-to-contribute--testing).
