# Scheduling

Active contributors: Russell

The scheduled prompt loop creates one D1 prompt identity per London date and configured window index, chooses a deterministic target minute, sends through a notifier and expires unanswered links. It is not a queue or an exactly-once delivery system.

## Key source files

| Repo-root path | Responsibility |
| --- | --- |
| `src/scheduler.ts` | Pure time decisions, all-due-window iteration, prompt creation and sending. |
| `src/config.ts` | Active hours, default windows, parser and token TTL. |
| `src/london-time.ts` | London date/minute extraction and target-instant conversion. |
| `src/token.ts` | Cryptographically random response capabilities. |
| `src/notifier.ts` | Pushover and no-op adapters. |
| `src/store.ts`, `src/record-response.ts` | Prompt IDs, D1 state transitions, expiry sweep and expiry calculation. |
| `src/index.ts`, `wrangler.toml` | Scheduled orchestration, notifier selection and production cron. |
| `test/scheduler.spec.ts`, `test/loop.spec.ts` | Decision, DST, overlap, ordering and database-idempotency regressions. |

## Time model and deterministic targets

Production cron runs every **15 minutes**. `decideSchedulerTick` in `src/scheduler.ts` uses the supplied instant's **Europe/London** date and minute, not the UTC hour:

| Setting | Current value |
| --- | --- |
| Active prompt day | `[08:00, 20:00)` London |
| Default windows | `[09:00, 11:00)`, `[13:00, 15:00)`, `[17:00, 19:00)` London |
| Override | `SCHEDULE_WINDOWS`, falling back only when undefined/null |
| Capability TTL | 16 elapsed hours after the successful send tick |

`parseWindows` in `src/config.ts` assigns zero-based indexes in configuration order. For each window, `pickTargetMinutes` in `src/scheduler.ts` starts a hash at zero and folds each character of `${dateKey}:${window.index}` as `(hash * 31 + charCode) % span`, where `span = max(end - start, 1)`. The target is `start + hash`.

The target is reproducible, not fresh randomness on each tick. The token is separately random. Reordering windows changes identity and target inputs; editing boundaries changes the span. Avoid changing window order mid-day without considering existing rows.

The parser is deliberately small: it does not fully validate clock ranges, increasing endpoints, overlap, or containment in active hours. Overlap is supported, but windows outside the active day are still gated out. Treat configured windows as reviewed code-like inputs; see [Configuration](reference--configuration).

## Every matching window gets a decision

For each tick:

1. Reject time outside active hours.
2. Consider every window containing the current London minute, with an exclusive end.
3. A window is due at or after its hashed target.
4. Before its target, it is still due if `nowMinute + 15 >= window.endMinutes`: this is the last in-window opportunity.
5. Return all due windows, not just the first matching one. If none is due, report the first before-target window or no matching window.

An early window still waiting for its target must not hide a later overlapping window that is ready. Identical overlapping ranges can both send on one tick because their indexes differ.

The last-tick fallback prevents targets in the final cron interval from becoming unreachable. For example, a 10:52 target in a window ending 11:00 can send at the 10:45 tick. `lastOpportunity` marks this early fallback, not every send occurring on the final tick.

New rows normally store the target instant as `scheduled_for`. For an early fallback, it is clamped to the send tick with `min(targetInstant, now)`, preserving `scheduled_for <= sent_at`. This is not a retrospective record of the original future hash target.

There is no catch-up after a window has ended, and no guarantee if the final applicable cron invocation is missing. The fallback period constant must remain aligned with the configured cron. The scheduled handler in `src/index.ts` captures actual `new Date()` rather than using the event's scheduled timestamp.

## Persistence and delivery

```mermaid
flowchart TD
    Tick[Cron tick] --> Sweep[Expire stale sent prompts]
    Sweep --> Decision[Find all due windows]
    Decision --> Identity[London date + window index]
    Identity --> Existing{Existing prompt?}
    Existing -->|non-scheduled| Skip[Skip already_final]
    Existing -->|scheduled| Send[Send existing capability]
    Existing -->|absent| Insert[INSERT OR IGNORE scheduled row]
    Insert -->|insert won| Send
    Insert -->|conflict| Skip
    Send -->|success| Sent[Sent; sent_at and 16-hour expiry]
    Send -->|error| Failed[Failed; log notification_failed]
```

`promptId` in `src/store.ts` returns `prompt-YYYY-MM-DD-wN`. D1 primary-key insertion prevents duplicate rows for that identity. Existing `scheduled` rows are eligible to send again; every other status, including `failed`, skips as `already_final`. Ordinary failed sends are therefore **not automatically retried** by later ticks.

`createResponseToken` in `src/token.ts` uses 32 cryptographically random bytes rendered as 64 lowercase hex characters. The outbound URL is `BASE_URL` without its trailing slash plus `/c/:token`; protect it as a capability, not a harmless log field.

`PushoverNotifier` in `src/notifier.ts` posts a check-in message and URL to Pushover, requiring both a successful HTTP response and payload `status = 1`. Its request ID becomes `notification_id`; success means provider acceptance, not proof the user viewed the notification.

`src/index.ts` chooses `NoopNotifier` unless both Pushover secrets are present. Its `sendCheckin` returns `id = "noop"` with `deliversNotifications = false`. **The prompt scheduler does not inspect that flag:** it still marks the prompt sent and starts its expiry. Local sent rows therefore do not prove external delivery. This differs from delivery-aware [Alerting](how-to-monitor--alerting).

The row insert, external send and status update are not atomic. Concurrent invocations finding an existing scheduled row, or a crash between provider acceptance and D1 update, can duplicate external delivery. A status-update error inside the send try-block also enters its failure path. Database row idempotency is not exactly-once notification delivery.

## Expiry and adjacent jobs

`runScheduler` in `src/scheduler.ts` calls `expireStalePrompts` in `src/store.ts` **before** active-hour/window checks, so expiry continues even outside prompt hours. Only `sent` rows with non-null expiry strictly before now become `expired`; answered and declined outcomes remain intact.

`expiresAtFrom` in `src/record-response.ts` adds 16 elapsed hours, independent of London DST. Write-time validation also rejects elapsed capabilities without waiting for cron; at exact equality the strict comparison has not yet expired the link. See [Check-ins](features--checkins).

After scheduling, `src/index.ts` runs the [Weekly summary](features--weekly-summary), [Answer-rate alert](how-to-monitor--alerting), and [Analytics extract](features--analytics-extract). Those are separate schedules and calculations; extracts use UTC slots rather than prompt windows. Each later job has its own catch, but an uncaught scheduler/D1 error can stop the handler before those jobs run.

## Modification entry points and evidence

- Change target selection or overlap/fallback decisions in `src/scheduler.ts`, with pure cases in `test/scheduler.spec.ts` and persisted outcomes in `test/loop.spec.ts`.
- Change cadence in `wrangler.toml` together with `CRON_PERIOD_MINUTES` in `src/scheduler.ts`.
- Change defaults and TTL in `src/config.ts`; inspect `src/record-response.ts` and [Data models](reference--data-models) for consequences.
- Change delivery in `src/notifier.ts`; preserve no-op semantics explicitly rather than assuming the delivery flag gates all products.

These behaviors supersede historical descriptions of purely random prompt selection or simplistic first-window handling. Tests cover the final-interval dead zone, every due overlapping window and fallback timestamp ordering, not a blanket guarantee against outages or delivery races.

Count scope at `origin/main` revision `1ccce217a04a3515530812afa0d016aca9520310`: **5 source files** (`src/scheduler.ts`, `src/notifier.ts`, `src/london-time.ts`, `src/token.ts`, `src/config.ts`) and **2 test files** (`test/scheduler.spec.ts`, `test/loop.spec.ts`), ratio **2/5 = 0.40**. Shared storage, response helpers, orchestration and configuration files are integration references outside this count. Reachable history has **one human contributor, Russell**, excluding agents. Tests were inspected, not run for this documentation.
