# Features

Active contributors: Russell

checkin collects prompted or manually backdated observations and turns the stored records into exports, summaries and operational health signals. All capabilities run in one TypeScript Cloudflare Worker; there is no separate frontend service or runtime npm dependency.

## Capability map

| Capability | User or operator outcome |
| --- | --- |
| [Check-ins](features--checkins) | Answer a prompt, decline without explanation, change an answer, or record authenticated catch-up entries. |
| [Feelings vocabulary](features--feelings-vocabulary) | Choose a core or a more specific word from an era-stamped progressive ladder. |
| [Scheduling](features--scheduling) | Receive deterministic daily prompts inside London-time windows, including overlapping windows. |
| [Analytics extract](features--analytics-extract) | Consume twice-daily gzip JSONL snapshots and manifests from R2. |
| [Weekly summary](features--weekly-summary) | Receive a Pushover recap with vocabulary-aware signed mood and participation information. |
| [Health report](features--health-report) | Inspect authenticated participation and extract-freshness status. |
| [Answer-rate alerting](how-to-monitor--alerting) | Receive threshold-transition notifications separately from the report and recap. |

## Key source files

| Repo-root path | Responsibility |
| --- | --- |
| `src/index.ts` | Routes HTTP requests and sequences scheduled products. |
| `src/checkin-page.ts`, `src/record-response.ts` | Embedded browser interface and response/decline writes. |
| `src/feelings-wheel.ts`, `src/vocabulary.ts` | Current taxonomy and historical-word acceptance. |
| `src/scheduler.ts`, `src/notifier.ts` | Prompt decisions and notification delivery. |
| `src/store.ts` | Shared D1 row types, queries and state updates. |
| `src/analytics-extract.ts`, `src/analytics-extract-verify.ts` | R2 snapshot writer and integrity checks. |
| `src/weekly-summary.ts`, `src/answer-rate-alert.ts` | Independent recap and alert calculations. |
| `src/health-facts.ts`, `src/health-strip.ts` | Report inputs, classifications and rendering. |

## Shared abstractions and flow

```mermaid
flowchart LR
    Scheduler[London-time scheduler] --> Prompt[Prompt row and capability link]
    Prompt --> Form[Prompted form]
    Manual[Authenticated catch-up form] --> Response[Response row]
    Form --> Response
    Form --> Decline[Declined prompt; no response]
    Prompt --> Products[Extracts, participation and summaries]
    Response --> Products
```

A prompt is a sampling opportunity, not a response. Prompted responses link to their prompt; manual responses have `prompt_id = null` and do not repair missed prompt outcomes. Declining deletes an existing answer rather than creating a mood measurement. Observation time and submission time are separate fields.

Products do not share a universal denominator: manual records appear in response exports, while prompted participation and weekly-summary queries use prompt-related data. Use each feature's documented sample rules rather than interpreting every count as an answer rate. See [Data models](reference--data-models).

## Modification entry points

- Add or change a route in `src/index.ts`; coordinate its contract with the [API](api).
- Change collection behavior in `src/checkin-page.ts` and `src/record-response.ts`, then inspect persistence in `src/store.ts`.
- Change scheduled prompting in `src/scheduler.ts`; recap, alert and extract logic remain separate modules.
- Follow [Patterns and conventions](how-to-contribute--patterns-and-conventions) for explicit clocks, result unions and additive schema changes.

## Scope and evidence

At `origin/main` revision `1ccce217a04a3515530812afa0d016aca9520310`, the capability-wide scope is all 19 `src/*.ts` source files and all 16 `test/*.spec.ts` test files: test-to-source file ratio **16/19 = 0.84**. This excludes operational scripts, migrations, declarations and test setup; it is not coverage.

History reachable from `origin/main` for this scope identifies **one human contributor, Russell**. Claude and Cursor Agent are not counted as human owners. Feature pages narrow these counts to their own explicit scopes.
