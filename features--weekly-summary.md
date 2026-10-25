# Weekly summary
Active contributors: Russell

Send a compact Pushover recap of the completed London week: participation, signed mood when samples suffice, and comparison with the previous week. This is distinct from the [Health report](features--health-report) and [answer-rate alert](how-to-monitor--alerting).

**Scope at `origin/main` (`1ccce217a04a3515530812afa0d016aca9520310`):** 1 feature source file, `src/weekly-summary.ts`, and 1 dedicated test file, `test/weekly-summary.spec.ts`; test/source file ratio **1:1 (1.0)**. Shared storage, notifier, vocabulary, clock helpers and migration are excluded from that count. Reachable path history has **one human contributor**, Russell, excluding agent identities.

## London delivery window and week bounds

`shouldRunWeeklySummary` in `src/weekly-summary.ts` opens at **Sunday 20:00 Europe/London**, inclusive, and closes at **Monday 08:00**, exclusive. Any scheduled tick inside that interval may attempt the summary; it is not an exact single-minute gate. The 15-minute Worker loop invokes it after the prompt scheduler (`src/index.ts`). The same captured scheduled-handler `now` is passed through.

`summaryWeekBounds` in `src/weekly-summary.ts` returns:

| Value | Meaning |
| --- | --- |
| `id` | `weekly-YYYY-MM-DD`, using the summarized week's Monday |
| `start` | That Monday at 00:00 London |
| `end` | Following Monday at 00:00 London, exclusive |
| `priorStart` | Previous Monday at 00:00 London |

Sunday evening and the following Monday morning resolve to the same week ID. Current and prior ranges are `[start, end)` and `[priorStart, start)`. Calendar-day arithmetic and `londonInstant` in `src/london-time.ts` preserve London civil boundaries across DST; do not replace the ranges with fixed 168-hour UTC subtraction.

A Sunday send queries the full calendar-week range even though midnight has not arrived. It is a read of available state at send time, not a final frozen week: later Sunday answers do not revise an already claimed summary.

## Participation is not the report denominator

`tallyRange` in `src/weekly-summary.ts` delegates to two queries in `src/store.ts`:

- `listSentPromptsBetween`: prompts whose **`scheduled_for`** falls in the half-open range and whose `sent_at` is non-null.
- `listResponsesForSentPromptsBetween`: responses linked to that same prompt set, regardless of response observation/submission timestamp.

Consequently, the weekly denominator is the number of prompts with delivery timestamps, **not only closed outcomes**. Still-open sent links count here. Failed/unsent prompts without `sent_at` are excluded; the query does not additionally filter status. Manually entered responses have no prompt and are excluded from the numerator and mood calculation. `answered` counts matching response rows, not prompts selected by `status = 'answered'`; normal prompted upserts use stable response IDs.

Declines are counted separately from prompt status and remain in the sent denominator, not the answer numerator. The message presents `answered/sent` plus a declined count, not a percentage. The [check-in write path](features--checkins) removes a response when its prompt is declined.

See [Metrics](how-to-monitor--metrics) before reusing this calculation: the report excludes open links, while alerting also has its own minimum-sample rule.

## Signed mood and thin samples

`valenceOf` in `src/weekly-summary.ts` walks the current `WHEEL` in `src/feelings-wheel.ts`, covering core, feeling and finer words. `signedMood` assigns **positive intensity to pleasant words and negative intensity to unpleasant words**. Raw intensity alone is not a mood score.

Unknown or retired words absent from the current wheel return null. Their responses still count as answered but do not enter `scored` or the mean. The scoring path uses the current wheel rather than resolving a historical wheel from stored `vocab_era`; vocabulary edits can therefore change later recalculation. Notes and confidence do not weight the score. See [Feelings vocabulary](features--feelings-vocabulary).

`WeekTally` in `src/weekly-summary.ts` separates `sent`, `answered`, `declined`, `scored` and nullable `meanSigned`. `MIN_ANSWERS_TO_SUMMARISE` is **3 scored answers**, not three deliveries or even three arbitrary response rows.

| Current week | Prior week | Message behavior |
| --- | --- | --- |
| Fewer than 3 scored answers | Any | “Too little data to summarise”, retaining participation categories |
| At least 3 scored answers | Fewer than 3 | Signed mean; “No prior week to compare” |
| At least 3 scored answers | At least 3 | Signed mean and up/down/same comparison |

The formatter rounds signed means to one decimal using JavaScript `Math.round(value * 10) / 10`; direction compares those rounded values. Equal rounded means say “same”, even if unrounded values differ. The tally can calculate a mean for one or two scores, but the formatter deliberately suppresses it.

## Claim lifecycle and failure boundaries

```mermaid
flowchart TD
    Gate["Inside Sunday/Monday window?"] --> Claim["INSERT OR IGNORE weekly claim"]
    Claim -->|Already exists| Skip["Skip: already_sent"]
    Claim -->|Inserted| Tally["Read current/prior weeks; format"]
    Tally --> Send["Notifier.sendWeeklySummary"]
    Send -->|Resolves| Keep["Keep claim; log weekly_summary_sent"]
    Tally -->|Throws| Delete["Delete claim; rethrow"]
    Send -->|Throws| Delete
```

`insertWeeklySummary` / `deleteWeeklySummary` in `src/store.ts` operate on the primary-keyed table from `migrations/0005_weekly_summary.sql`. Its `sent_at` is written **when claiming**, before tallying or external delivery; it is not a post-delivery receipt timestamp.

An existing row returns `already_sent`. After a tally or notifier error, the runner deletes its claim and rethrows; `src/index.ts` logs `weekly_summary_failed`. A later tick can retry only while the window remains open. There is no catch-up for an older missed week, queue, or lease expiry. A process interruption after insertion can strand a claim; conversely, external delivery followed by an ambiguous failure can permit duplicate delivery after deletion. This is not exactly-once notification.

`NoopNotifier` in `src/notifier.ts` resolves successfully without sending. Unlike the answer-rate alert, the weekly runner does **not** inspect `deliversNotifications`: no-op execution retains the weekly claim and logs success. Missing Pushover configuration in `src/index.ts` therefore does not mean a dry run that leaves weekly state untouched.

## Integration and modification entry points

Change formatting/scoring in `src/weekly-summary.ts` with `test/weekly-summary.spec.ts`. The spec covers signed valence, thin current/prior samples, decline formatting, window edges, stable week IDs, duplicate suppression and retry after notifier failure. The no-op claim consequence follows from the current implementation, not a dedicated no-op test in that spec.

For delivery changes, update the `Notifier` contract and both adapters in `src/notifier.ts`. For participation changes, inspect both `src/store.ts` queries together and keep the [Data models](reference--data-models) contract aligned. For timing changes, review [Scheduling](features--scheduling) and tests around the Sunday/Monday boundary.

## Key source files

| File | Role |
| --- | --- |
| `src/weekly-summary.ts` | London gate, week bounds, signed scoring, formatter and claim flow |
| `src/store.ts` | Sent-prompt/response ranges and weekly claim persistence |
| `src/notifier.ts` | Pushover weekly delivery and successful no-op adapter |
| `src/feelings-wheel.ts` | Current valence mapping |
| `src/london-time.ts` | London civil-time conversion |
| `src/index.ts` | Cron ordering, notifier selection and error logging |
| `migrations/0005_weekly_summary.sql` | Weekly primary-key claim table |
| `test/weekly-summary.spec.ts` | Pure scoring/formatting and D1-backed lifecycle tests |
