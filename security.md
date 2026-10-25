# Security

checkin has two authorization models: per-prompt capability URLs and a shared secret for exports, manual entries, and reports. There are no user accounts, roles, or tenant boundaries in `src/index.ts` and `src/export.ts`.

## Capability links

`createResponseToken` in `src/token.ts` generates 32 random bytes and encodes them as hexadecimal. `src/store.ts` stores tokens in a unique column, and the Worker looks them up when handling `/c/:token`.

Anyone with a live URL can use that prompt's check-in path. Treat the whole URL as a credential: do not paste it into logs, analytics, screenshots, issue reports, or shared documentation.

Expiry is computed from send time with a 16-hour TTL (`src/config.ts`, `src/record-response.ts`). These tokens are not single-use: prompted answers can be replaced, and outcome transitions remain possible while the underlying checks accept the prompt. [Check-ins](features--checkins) describes actual state behavior.

## Shared-secret authorization

`src/export.ts` compares the presented token with `EXPORT_BEARER_TOKEN`. Missing expected configuration rejects access.

| Surface | Accepted credential |
| --- | --- |
| `/api/responses` | Bearer token |
| `/checkin` and `/report` | Bearer token or Basic password |
| `/health` | None |

Basic auth ignores the username. It is a browser convenience around the same shared secret, not a separate identity. Rotating the secret affects all three protected surfaces; no session or per-client token store exists.

## Transport and caching

`src/index.ts` redirects non-loopback HTTP requests for `/checkin` and `/report` to HTTPS. It exempts local loopback names. Other routes do not pass through that helper, so this code is not evidence that every endpoint enforces HTTPS itself.

GET manual-form and report HTML use private/no-store and nosniff headers. The manual POST success response and other handlers have their own headers; do not assume the GET header bundle applies everywhere. Inspect the [API](api) before adding sensitive responses.

## Input and output boundaries

- `src/record-response.ts` checks vocabulary membership, intensity bounds, confidence values, manual time windows and vocabulary-era shape.
- `src/london-time.ts` rejects nonexistent London wall times through round-trip validation.
- `src/store.ts` binds SQL parameters and defines explicit export projections.
- `src/checkin-page.ts` escapes HTML/script data and constructs client-side chip content with DOM APIs.

These controls are route-specific. The HTTP boundary uses TypeScript casts rather than a runtime schema library, and malformed-JSON handling is not uniform across handlers (`src/index.ts`). Do not infer a global request validator.

## Data handling

Prompt analytics exports deliberately omit `response_token` and `notification_id`; the projection in `src/store.ts` implements the F4 exclusions from `docs/analytics-extract.md`.

Responses still contain sensitive feeling, note, confidence and timestamp fields. Minimizing prompt credentials does not anonymize those response records. `docs/analytics-consumer.md` requires a read-only, bucket-scoped consumer token and storage outside the repository.

Response event logging omits user payloads, and `test/record-response.spec.ts` checks that rejected feeling values are not logged. `src/logger.ts` has no general-purpose central redaction layer, so new log callers must choose safe fields. See [Logging](how-to-monitor--logging).

## Secrets and repository controls

`.github/workflows/deploy.yml` reads GitHub secrets and pushes Worker secrets through Wrangler. `.gitignore` excludes `.env` and `.dev.vars`, but does not cover every possible environment-file suffix. Never assume a differently named credential file is ignored.

The checked-in configuration contains no secret scanner, dependency-update bot configuration, CODEOWNERS file, security-report workflow, or dynamic security scanner. Absence from the checkout does not prove an organization-level control is absent. The preceding readiness evaluation separately found native secret scanning disabled and a default-branch ruleset that did not require reviewed PRs.

## Changing a trust boundary

Add route-specific authorization and negative tests before exposing a new read/write path. Test missing secrets, wrong credentials, transport behavior, HTML/script output and minimization projections. Review [Data models](reference--data-models) when exporting new columns, and [Deployment](deployment) when changing secret names.

## Key source files

| File | Purpose |
| --- | --- |
| `src/token.ts` | Capability entropy |
| `src/export.ts` | Shared-token auth |
| `src/index.ts` | HTTP trust boundaries |
| `src/record-response.ts` | Domain validation |
| `src/store.ts` | Prepared SQL and export projections |
| `src/checkin-page.ts` | Output escaping and browser UI |
