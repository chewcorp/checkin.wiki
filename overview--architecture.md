# Architecture

checkin has one Cloudflare Worker with an HTTP entry point and a scheduled entry point in `src/index.ts`. D1 is the application store, R2 is the analytics landing zone, and Pushover is the only outbound notification provider (`wrangler.toml`, `src/notifier.ts`).

## Components

```mermaid
graph LR
    User["Browser or API client"] -->|HTTP| Worker["Worker: src/index.ts"]
    Worker -->|HTML and JSON| User
    Worker -->|prepared SQL| D1["D1: prompts and responses"]
    Cron["15-minute cron"] -->|scheduled event| Worker
    Worker -->|prompt, recap, alert| Push["Pushover"]
    Push -->|capability link| User
    Worker -->|gzip JSONL and manifests| R2["R2 analytics bucket"]
    Consumer["Read-only analytics consumer"] -->|S3-compatible reads| R2
    Worker -->|report facts| R2
```

| Layer | Implementation | Responsibility |
| --- | --- | --- |
| HTTP boundary | `src/index.ts`, `src/export.ts` | Routing, auth, transport decisions, response types |
| Check-in interface | `src/checkin-page.ts` | Server-rendered HTML and embedded browser interactions |
| Domain writes | `src/record-response.ts` | Validation, prompted/manual response storage, decline |
| Persistence | `src/store.ts`, `migrations/` | Typed row shapes, prepared queries, additive SQL changes |
| Scheduled prompting | `src/scheduler.ts`, `src/london-time.ts` | London-time windows, deterministic targets, expiry |
| Notifications | `src/notifier.ts` | Pushover adapter and no-op local adapter |
| Background products | `src/weekly-summary.ts`, `src/answer-rate-alert.ts`, `src/analytics-extract.ts` | Recaps, drift alerts, analytics snapshots |
| Report read model | `src/health-facts.ts`, `src/health-strip.ts` | Load facts, classify health, render `/report` |

The implementation language is TypeScript: 19 modules under `src/`. Five SQL migrations define storage, shell scripts handle CI/operations, and one JavaScript module generates the vocabulary SVG. Embedded browser JavaScript and CSS remain inside TypeScript strings; see [By the numbers](by-the-numbers) for the measured language breakdown.

Across implementation, tests, operational scripts and migrations, the measured physical-line breakdown is TypeScript 8,888, shell 525, JavaScript 117 and SQL 57. These counts include blanks/comments, exclude the lockfile and documentation, and classify embedded browser code by its containing TypeScript file.

## HTTP lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant W as src/index.ts
    participant A as Auth or capability lookup
    participant R as src/record-response.ts
    participant D as D1
    C->>W: POST /c/:token or /checkin
    W->>A: Resolve prompt token or verify shared secret
    A-->>W: Prompt or authorization result
    W->>R: Validated request shape and clock
    R->>D: Read prompt, validate, write response
    R->>D: Update prompted outcome when applicable
    R-->>W: Discriminated result
    W-->>C: Recorded HTML or rejection
```

Prompted rows link to a prompt; manual rows have `prompt_id = null`. The response upsert and prompt-status update are separate statements, not an atomic transaction (`src/store.ts`, `src/record-response.ts`). [Data models](reference--data-models) explains why this matters for exports.

## Scheduled lifecycle and failures

The scheduled handler in `src/index.ts` logs its start, constructs a notifier, then runs scheduling, weekly summary, answer-rate alert, and analytics extraction in order. The latter three calls have separate `try/catch` blocks. A failure in one does not stop later independent steps; the initial scheduler call is outside those catches.

`src/scheduler.ts` guards prompt creation by a deterministic D1 primary key. It considers every due overlapping window and has a last-in-window tick fallback. No queue, multi-service orchestration layer, or Cloudflare Workflow is configured.

`src/analytics-extract.ts` writes table objects before its manifest, but a repeated slot reuses object keys. A manifest is not proof of a transactionally consistent, immutable snapshot. See [Analytics extract](features--analytics-extract).

## Time and trust boundaries

Prompt windows, manual-entry bounds, answer-rate windows, and weekly summaries use London civil time. Extract slots use UTC (`src/config.ts`, `src/london-time.ts`, `src/analytics-extract.ts`).

Prompt links are bearer capabilities created by `src/token.ts`. Administrative HTML uses a shared export secret; exports use Bearer auth only (`src/export.ts`). No multi-user accounts or role hierarchy exists. [Security](security) describes the route-specific protections and limits.
