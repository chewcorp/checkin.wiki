# Dependencies

`package.json` declares five development dependencies and no runtime npm dependencies. The Worker uses Cloudflare platform bindings, Web APIs, and a direct HTTP call to Pushover rather than application SDK packages.

## Direct npm tools

Versions below are resolved by `package-lock.json` at the documented revision, not the lowest versions permitted by the manifest.

| Package | Manifest range | Locked version | Role |
| --- | --- | --- | --- |
| `@cloudflare/vitest-pool-workers` | `^0.8.0` | `0.8.71` | Vitest inside simulated Worker runtimes |
| `@cloudflare/workers-types` | `^4.20250214.0` | `4.20260702.1` | Worker/D1/R2 TypeScript types |
| `typescript` | `^5.7.3` | `5.9.3` | Strict no-emit checking |
| `vitest` | `^3.0.5` | `3.2.7` | Unit and integration tests |
| `wrangler` | `^3.109.2` | `3.114.17` | Local simulation, migrations, secrets and deployment |

Use `npm ci` for lockfile-reproducible installation. Optional platform packages and transitive dependencies make the lock graph larger than five; [By the numbers](by-the-numbers) reports its measured size without treating every lock entry as an installed runtime package.

## Runtime and external services

| Dependency | Interface and source | Failure/contract considerations |
| --- | --- | --- |
| Cloudflare Workers | Fetch and scheduled exports in `src/index.ts` | Compatibility date and cron in `wrangler.toml` |
| D1 | Prepared SQL via `DB` in `src/store.ts` | Shared application state; no transactional snapshot abstraction |
| R2 | Object binding in `src/analytics-extract.ts` and `src/health-facts.ts` | Extract failures are logged; report distinguishes unreadable/absent |
| Pushover | Form-encoded POST in `src/notifier.ts` | No circuit breaker or exponential backoff adapter |
| Analytics consumer | Read-only S3-compatible R2 access in `docs/analytics-consumer.md` | Must inspect manifest mismatch flags and select snapshots correctly |

Browser code is embedded by `src/checkin-page.ts`; it does not have a separate React/Next.js dependency tree.

## CI and agent tooling

`.github/workflows/ci.yml` and `.github/workflows/deploy.yml` use `actions/checkout@v4`, `actions/setup-node@v4`, and, for deployment, `cloudflare/wrangler-action@v3`. These are action major-version references, distinct from npm's locked graph.

`AGENTS.md` and `.agentic/harness.yaml` reference the optional `rgh-mms` harness at `v0.1.0`. `.claude/settings.json` enables external marketplace plugins. Those external sources are not vendored here and were not pulled into this wiki.

No checked-in Dependabot/Renovate configuration, unused-dependency checker, or minimum-release-age gate exists. Do not interpret the lockfile as an update policy or provenance-security gate. See [Tooling](how-to-contribute--tooling).
