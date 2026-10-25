# Alerting

Active contributors: Russell

`src/answer-rate-alert.ts` evaluates rolling prompted participation and sends a Pushover notice on breach or recovery. It runs in the existing scheduled Worker, not a separate alerting platform.

## Evaluation

`runAnswerRateAlert` in `src/answer-rate-alert.ts` reads prompt IDs in the inclusive trailing 14-London-day range and calls `evaluateAnswerRate`. Configuration lives in `src/config.ts`.

| Rule | Value |
| --- | --- |
| Threshold | Breach below 75%; exactly 75% is okay |
| Sample floor | 14 closed delivered prompts |
| Numerator | Answered closed prompts |
| Denominator | Answered + declined + expired, including overdue sent |
| Unevaluable | Fewer than 14 closed opportunities |
| State key | `answer_rate_g1` |

The threshold follows the gate documented in `docs/g1-gate-report.md`. The alert is about participation, not mood intensity. Manual answers do not create opportunities; still-open prompts cannot temporarily depress the rate.

## Notification transitions

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Breach: evaluable below 75%, notice delivered
    Unknown --> Okay: evaluable at or above 75%, baseline
    Okay --> Breach: breach notice delivered
    Breach --> Okay: recovery notice delivered
    Breach --> Breach: still below threshold, no repeat
    Okay --> Okay: still above threshold, no repeat
```

`noticeForTransition` in `src/answer-rate-alert.ts` requests a first breach or recovery from a previous breach. Repeated evaluations in the same band do not resend. An unevaluable window does not reset the stored band, so thin data cannot manufacture recovery.

The runner updates `checkin_alert_state` through `src/store.ts`, persisting the latest evaluation and the retained/advanced notification state. An initial healthy evaluation can seed the `ok` baseline without sending a message.

## Delivery and retries

Unlike prompting and weekly summaries, this runner checks `Notifier.deliversNotifications` (`src/notifier.ts`). With `NoopNotifier`, it logs `answer_rate_alert_skipped` and does not claim a breach/recovery notice was delivered.

A failed `sendAlert` logs failure and keeps the previous notification state, so a later tick can retry the transition. There is no exponential backoff or durable notification queue. External delivery followed by a failed D1 state write can still cause another notice later; this is not exactly-once delivery.

`src/index.ts` calls the alert after scheduling and the weekly summary, inside its own catch boundary. A thrown initial scheduler call can prevent the alert from running; a weekly-summary exception is caught before alerting continues.

## Operator response and gaps

Use `/report` and the `answer_rate_evaluated` event to distinguish thin samples from a real breach. The report may show a rate for fewer than 14 closed prompts while this alert remains unevaluable. See [Metrics](how-to-monitor--metrics).

No on-call rota, acknowledgement workflow, escalation chain, extract-failure push alert, or error-to-issue integration is configured. `docs/analytics-consumer.md` describes detecting missing manifest slots, but does not provision an external alarm.

To change the alert, update `src/config.ts`, `src/answer-rate-alert.ts`, and `test/answer-rate-alert.spec.ts` together. Review the report's bands and the original gate rationale before moving the threshold.

## Key source files

| File | Purpose |
| --- | --- |
| `src/answer-rate-alert.ts` | Evaluation, transitions, delivery and state writes |
| `src/config.ts` | Threshold, sample size, window and alert ID |
| `src/store.ts` | Closed-outcome semantics and alert persistence |
| `src/notifier.ts` | Delivering and no-op notifier contract |
| `src/index.ts` | Scheduled ordering and failure boundary |
| `migrations/0004_answer_rate_alert_state.sql` | Persistent alert table |
| `test/answer-rate-alert.spec.ts` | Threshold, thin-sample, transition and failed-delivery tests |

This narrow subsystem has one main source module and one dedicated spec, a 1:1 test/source file ratio, excluding the shared modules above. Default-branch history identifies one human contributor; agent identities are not counted as owners.
