# Check-ins

Active contributors: Russell

Check-ins record a vocabulary word, intensity and optional context, either against a scheduled prompt or as an authenticated catch-up observation. Prompted declines are explicit outcomes without a response measurement.

## Key source files

| Repo-root path | Responsibility |
| --- | --- |
| `src/index.ts` | `/c/:token` and `/checkin` routing, auth and payload mapping. |
| `src/checkin-page.ts` | Shared embedded form, ladder state, submission and confirmation UI. |
| `src/record-response.ts` | Prompt lookup, validation, writes, declines and manual date bounds. |
| `src/store.ts` | Prompt/response types, response upsert and prompt-status statements. |
| `src/london-time.ts`, `src/config.ts` | London wall-clock conversion and seven-day backdate policy. |
| `test/record-response.spec.ts` | Persistence, resubmission, era, vocabulary, decline and date-bound cases. |
| `test/manual-entry-api.spec.ts` | Manual HTTP auth, transport, write isolation and export readback. |
| `test/feelings-wheel.spec.ts` | Form markup and progressive-ladder rendering assertions. |

## Two write modes

| Property | Prompted | Manual catch-up |
| --- | --- | --- |
| Route | `GET/POST /c/:token` | `GET/POST /checkin` |
| Authorization | Possession of prompt token | Bearer secret or Basic password using `EXPORT_BEARER_TOKEN`; username ignored |
| Response identity | Stable `response-${prompt.id}` | Fresh `manual-${crypto.randomUUID()}` per HTTP submission |
| Linkage | Prompt ID | `prompt_id = null`; supplied prompt IDs are ignored |
| `observed_at` | Prompt `sent_at`, or submission time if absent | Required caller observation time, normalized to UTC |
| `submitted_at` | Current submission time, replaced on resubmission | Current submission time, never backdated |
| Prompt effect | Answered or declined | No prompt created or changed |
| Decline control | “Not now” | Not offered |

Production cleartext `/checkin` requests redirect to HTTPS before auth; loopback is exempt. The manual GET form has private/no-store headers. Do not generalize these protections to the token route or every response; see [API](api).

## Progressive ladder

`renderFeelingForm` in `src/checkin-page.ts` serves both modes:

1. Six core chips are visible initially; middle and outer rows start empty and hidden.
2. Choosing a core reveals its six middle words. Choosing a middle reveals its six outer words. Changing a parent clears deeper selections.
3. Any selected depth is enough. Intensity buttons become available after a core is chosen; tapping intensity 1–10 immediately submits the deepest selected word. There is no separate submit button.
4. The optional note and weak/strong confidence toggle sit before intensity. Confidence starts unset and can be toggled off; it is not intensity.
5. Successful submission shows an in-page confirmation. “Change answer” reopens the prompted form; “Record another” reopens the manual form and makes another entry, not an edit of the prior one.

The whole taxonomy is embedded once; expanding rows needs no HTTP lookup. Chip rows use three columns and controls retain 44px minimum tap heights. Selection values are captured before asynchronous submission so a later UI change does not change the confirmation's recorded word or confidence.

The note input has browser `maxlength="200"`, but the server does not enforce that limit. Notes are trimmed, with blank notes becoming null; they are stored separately from the feeling. The browser script is required for this interaction. See [Feelings vocabulary](features--feelings-vocabulary) for accepted words and provenance.

## Prompted answer, decline and resubmission

```mermaid
flowchart LR
    Sent[Sent prompt] -->|answer| Answered[Answered; stable response row]
    Sent -->|Not now| Declined[Declined; no response row]
    Answered -->|answer again before expiry| Answered
    Answered -->|decline before expiry| Declined
    Declined -->|answer before expiry| Answered
    Sent -->|expiry sweep| Expired[Expired]
```

`recordResponse` and `recordDecline` in `src/record-response.ts` first resolve the capability and reject missing or expired links. Before expiry, answered and declined prompts remain usable: “closed” in confirmation copy does not mean permanently immutable. Reloading a live prompted URL renders a fresh form rather than preloading the stored answer.

Answers upsert one response ID and set the prompt to `answered`. Resubmission replaces feeling, intensity, note, confidence, era and submission time; no edit history is retained. Decline deletes any response for the prompt, then sets `declined`; repeated declines are harmless. A later answer recreates the measurement. Response and prompt updates are separate D1 statements, not a transaction.

Expiry uses a strict `expires_at < now` comparison. An answered or declined prompt keeps its outcome after the deadline, but the expired capability cannot change it. The GET renderer shows an expiry page for unusable statuses; POST resolution checks expiry rather than applying the exact same status whitelist. This is not a general “only sent may write” guard.

## Manual dates and validation boundaries

`earliestManualObservedAt` in `src/record-response.ts` sets the inclusive lower bound to **00:00 London seven calendar dates before today**, with the current instant as the upper bound. This includes today's elapsed time as well as seven previous calendar dates, not a rolling 168-hour window.

- The form submits `YYYY-MM-DDTHH:mm`, interpreted as London wall time rather than the browser's local zone.
- Explicit-offset timestamps can identify an instant directly.
- Offset-less ISO-like timestamps containing seconds are rejected rather than silently losing seconds.
- `fromLondonWallClock` in `src/london-time.ts` round-trips conversions and rejects nonexistent spring-forward times. For a repeated autumn hour, use an explicit offset when the occurrence matters; there is no UI occurrence selector.

Both paths validate the case-sensitive vocabulary allowlist and optional confidence. Manual intensity explicitly requires an integer 1–10; prompted validation only checks numeric bounds in the domain function. Do not claim uniform server-side integer enforcement. Prompted malformed JSON also lacks the manual route's explicit 400 parse-error catch.

## Modification entry points and evidence

- Change layout and browser behavior in `src/checkin-page.ts`, with rendering assertions in `test/feelings-wheel.spec.ts`.
- Change response semantics in `src/record-response.ts`, with domain cases in `test/record-response.spec.ts` and HTTP cases in `test/manual-entry-api.spec.ts`.
- Change fields in `src/store.ts` alongside additive migrations and `test/setup.ts`; consult [Data models](reference--data-models).
- Response exports preserve these writes; see [Analytics extract](features--analytics-extract). Manual entries do not substitute for prompted participation in [Health report](features--health-report).

Historical `docs/checkin-ladder.md` describes a prior sampled 12-chip interface and note concatenation in its “Current state” section. Neither describes this revision: the implemented interface uses the stable ladder and separate nullable context columns.

Count scope at `origin/main` revision `1ccce217a04a3515530812afa0d016aca9520310`: **4 source files** (`src/index.ts`, `src/checkin-page.ts`, `src/record-response.ts`, `src/store.ts`) and **3 test files** (`test/manual-entry-api.spec.ts`, `test/record-response.spec.ts`, `test/feelings-wheel.spec.ts`), ratio **3/4 = 0.75**. Shared time/vocabulary helpers and migrations are excluded from this count. Reachable history for this scope has **one human contributor, Russell**; agents are excluded. Tests were read, not executed for this documentation.
