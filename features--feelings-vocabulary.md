# Feelings vocabulary

Active contributors: Russell

The vocabulary is a versioned measurement interface: the current wheel drives the check-in ladder, historical words remain accepted, and stored era metadata preserves which vocabulary the submitting page presented.

## Key source files

| Repo-root path | Responsibility |
| --- | --- |
| `src/feelings-wheel.ts` | `WHEEL`, sector types, valence, `LABEL_BUDGET` and `WHEEL_ERA`. |
| `src/vocabulary.ts` | Flattening, retired-word set, exact membership and documented-era parser. |
| `src/checkin-page.ts` | Serializes wheel and era into the embedded browser UI. |
| `src/record-response.ts` | Validates words and stores era provenance on both write paths. |
| `scripts/generate-wheel-svg.mjs` | Derives static SVG geometry, color and labels from the TypeScript wheel. |
| `docs/feelings-vocabulary.md` | Era history and downstream mapping tables. |
| `test/feelings-wheel.spec.ts`, `test/vocabulary.spec.ts` | Structure, era fingerprint and retired-word/document consistency. |

## Core abstractions

`WheelSector` in `src/feelings-wheel.ts` contains a core word, hue, valence and six `WheelFeeling` nodes. Each middle node contains a word and six finer words. The tree has **6 cores + 36 middle words + 216 outer words = 258 nodes**, not 216 total.

| Current core | Sector valence |
| --- | --- |
| angry | unpleasant |
| fearful | unpleasant |
| overloaded | unpleasant |
| sad | unpleasant |
| calm | pleasant |
| happy | pleasant |

Valence belongs to the sector and applies to its descendants. Intensity is strength, not valence: `signedMood` in `src/weekly-summary.ts` makes known pleasant words positive and unpleasant words negative. That lookup uses the current wheel only; an accepted retired-only word can therefore lack a signed score. Historical acceptance is not automatic remapping or scoring. See [Weekly summary](features--weekly-summary).

Structural tests require distinct case-insensitive words, six distinct hex hues, lowercase one- or two-word labels and the **12-character** label budget. The UI offers any depth of the tree; it does not require an outer word or sample a new subset for each prompt. See [Check-ins](features--checkins).

## Eras and carry-back provenance

| Era | Technical distinction |
| --- | --- |
| E1 | Initial flat eight-word list. |
| E2 | 114-node placeholder wheel: six cores, 36 middle and 72 finer words. |
| E3 | Regular 258-node tree. |
| E4 | Same shape, with the overloaded sector restructured. |
| E5 | Current shape, with 15 labels including one core aligned to Roberts-wheel equivalents. |

The current `WHEEL_ERA` is **E5**. The page embeds this value and submits it as `vocab_era`. A page opened before a vocabulary deployment can submit afterward while retaining the era it actually showed.

In `src/record-response.ts`, both prompted and manual writes follow these rules:

- Missing or null era defaults to the server's current `WHEEL_ERA`.
- A supplied string matching `^E\d{1,3}$` is stored, even if it is not a documented era.
- Malformed era strings are discarded to null with a metadata-only warning; they do not reject an otherwise valid observation.
- Resubmission replaces the prior era with that of the submitting page.

Thus era is provenance, not an authorization check or proof that the chosen word belongs to that particular era. Also, null does **not** prove a row predates stamping: current malformed submissions can produce null. The historical shortcut in `docs/feelings-vocabulary.md` that null rows predate stamping needs this qualification.

## Retired words and consumer mapping

`isAllowedFeeling` in `src/vocabulary.ts` accepts the union of current wheel nodes and `ERA_WORDS`. Membership is exact and case-sensitive; junk values and capitalized variants are not normalized.

Retired words are stored verbatim, not converted into current words at write time. `eraWordsFromVocabularyDoc` extracts older offered words from the mapping tables and the E2 core paragraph in `docs/feelings-vocabulary.md`; `test/vocabulary.spec.ts` asserts that the retired projection exactly matches `ERA_WORDS`. The Markdown is a test input, not a runtime vocabulary fetch.

Downstream consumers can chain the documented era mappings to current taxonomy nodes. This Worker does not execute that transformation. Old rows may also retain legacy feeling-plus-note strings; adding the separate note column did not rewrite them. See [Analytics extract](features--analytics-extract) and [Data models](reference--data-models) before interpreting historical records.

## Source-driven visualization

`scripts/generate-wheel-svg.mjs` imports the TypeScript `WHEEL` directly and generates `docs/feelings-wheel.svg`. Six 60-degree sectors contain six 10-degree middle arcs each, then six outer arcs per middle. Tints, label ink and escaped text derive from the same data.

The SVG is reference artwork, not the live browser widget. The live interface is embedded HTML/script in `src/checkin-page.ts`; `docs/mockups/` contains historical design evidence, not separately deployed applications. The generator needs Node type-stripping support and no runtime package; consult [Tooling](how-to-contribute--tooling).

## Modification entry points and evidence

For a vocabulary revision, update the tree and era together in `src/feelings-wheel.ts`, the era table/mappings in `docs/feelings-vocabulary.md`, and retired-only acceptance in `src/vocabulary.ts`. Update the pinned era/fingerprint assertion in `test/feelings-wheel.spec.ts`; its current value is `E5` with fingerprint `2792:49cc1e8b`. The fingerprint covers words/tree structure, not every hue or valence change.

Review label-budget and mapping assertions before regenerating `docs/feelings-wheel.svg` with the existing generator. Add persistence cases to `test/record-response.spec.ts` when changing acceptance or provenance. Do not backfill old rows merely to make them resemble the new vocabulary.

Count scope at `origin/main` revision `1ccce217a04a3515530812afa0d016aca9520310`: **3 source files** (`src/feelings-wheel.ts`, `src/vocabulary.ts`, `scripts/generate-wheel-svg.mjs`) and **2 test files** (`test/feelings-wheel.spec.ts`, `test/vocabulary.spec.ts`), ratio **2/3 = 0.67**. UI, persistence and summary consumers are integration references outside this count. Reachable history identifies **one human contributor, Russell**, excluding agents. This documentation uses source/test inspection, not test execution or personal response data.
