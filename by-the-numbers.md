# By the numbers

Data collected on 2026-10-25.

Snapshot: `1ccce217a04a3515530812afa0d016aca9520310` on `main`. These are repository measurements, not production usage or health statistics. See [Lore](lore) for the dated changes behind them and [Architecture](overview--architecture) for their runtime meaning.

## Counting boundary

Only the 74 files tracked at the snapshot revision are counted: **18,456 physical lines** in total. New wiki/control files, local dependencies and build output are excluded automatically because they are absent from that tree.

A physical line is one LF byte, plus one final line if a nonempty file lacks a trailing LF. Blank lines, comments and embedded languages count. This is **not parser-derived LOC**, executable-statement count, or complexity. For example, HTML/CSS/browser JavaScript embedded in `src/checkin-page.ts` counts as TypeScript by file extension.

### Directory inventory and average size

| Scope | Files | Physical lines | Mean lines/file |
| --- | ---: | ---: | ---: |
| `src/` | 19 | 4,383 | 230.68 |
| `test/` | 18 | 4,505 | 250.28 |
| `scripts/` | 5 | 642 | 128.40 |
| `migrations/` | 5 | 57 | 11.40 |
| Configuration, ignore rules and root declarations | 10 | 269 | 26.90 |
| `docs/`, excluding generated SVG | 12 | 3,917 | 326.42 |
| Generated `docs/feelings-wheel.svg` | 1 | 523 | 523.00 |
| Other documentation | 3 | 122 | 40.67 |
| `package-lock.json` | 1 | 4,038 | 4,038.00 |
| **Total** | **74** | **18,456** | **249.41** |

Configuration includes `.agentic/harness.yaml`, `.claude/settings.json`, the two workflows in `.github/workflows/`, `.gitignore`, `package.json`, `tsconfig.json`, `vitest.config.ts`, `worker-configuration.d.ts` and `wrangler.toml`. Other documentation means `AGENTS.md`, `README.md` and `.agentic/local-policy.md`. The non-SVG `docs/` total comprises 2,742 Markdown lines and 1,175 HTML mockup lines; those mockups are not an application.

There are **19 TypeScript source modules and 16 specification files**, a spec/module ratio of **16:19 (0.84)**. The other two files under `test/` are `test/setup.ts` and `test/raw-imports.d.ts`; `worker-configuration.d.ts` is at the root. The test/source physical-line ratio is **4,505 / 4,383 = 1.03**. Neither ratio measures coverage or assertions. There is one human committer, Russell, across repository history; bot identities are not additional maintainers.

### Source-language inventory

Scope here is only `src/`, `test/`, `scripts/` and `migrations/`: **9,587 physical lines across 47 files**. Root TypeScript configuration/declarations, documentation, HTML mockups, generated SVG and the lockfile remain separate above.

| Extension-based language | Files | Physical lines |
| --- | ---: | ---: |
| TypeScript | 37 | 8,888 |
| Shell | 4 | 525 |
| JavaScript | 1 | 117 |
| SQL | 5 | 57 |

```mermaid
xychart-beta horizontal
    title "Physical lines in source, tests, scripts and migrations"
    x-axis ["TypeScript", "Shell", "JavaScript", "SQL"]
    y-axis "Physical lines" 0 --> 9000
    bar [8888, 525, 117, 57]
```

## Dependencies

`package.json` declares **zero runtime packages and five direct development packages**: `@cloudflare/vitest-pool-workers`, `@cloudflare/workers-types`, `typescript`, `vitest` and `wrangler`.

`package-lock.json` uses lockfile version **3** and contains **260 non-root package-location entries**, representing **192 distinct package names** after stripping each install-location prefix through its last `node_modules/`. All 260 entries have `dev: true`; 131 also have `optional: true`. Optional and development counts overlap. These are locked locations, not 260 direct dependencies or a measurement of what any particular platform installs. See [Dependencies](reference--dependencies).

## Static structure, not a complexity score

The 19 modules in `src/` have **51 distinct directed local-import edges**, including type-only imports. Resolving relative static imports to source paths and walking the resulting acyclic graph gives a maximum depth of **four edges / five modules**. One longest chain is:

`src/index.ts` → `src/checkin-page.ts` → `src/record-response.ts` → `src/vocabulary.ts` → `src/feelings-wheel.ts`.

The graph is built from static `import … from`/side-effect import statements using a multiline regular expression, normalized relative paths and a `.ts` suffix. Duplicate source/target pairs count once. External packages, dynamic imports, browser-script behavior, calls and SQL relationships are outside this metric. It is a textual local-import graph, not a compiler or runtime dependency analysis.

Counting lines matching `^export\b` in `src/` gives **186 export statements**. This includes interfaces, type aliases, constants, functions, classes and the default Worker export; it is not 186 HTTP endpoints, public runtime symbols, or a parser-validated API size. The highest counts by module are `src/health-strip.ts` (32), `src/store.ts` (31) and `src/analytics-extract.ts` (24).

The three largest source files are `src/checkin-page.ts` (636 lines), `src/health-strip.ts` (560) and `src/store.ts` (427): **1,623 / 4,383 = 37.03%** of source physical lines. Embedded markup and type declarations explain some of that concentration; size alone does not establish a defect.

## Activity through the snapshot

History means every commit reachable from the snapshot, not every branch or remote ref and not first-parent history. There are **118 commits: 79 non-merge commits and 39 merges**, dated 2026-08-13 through 2026-10-24. Activity buckets use author timestamps converted to UTC. They describe commit records, not time spent, deployment frequency or individual productivity.

The 90-calendar-day window is **2026-07-28 through 2026-10-25 inclusive**; all reachable commits fall inside it.

| Calendar month | All commits | Non-merge commits |
| --- | ---: | ---: |
| August 2026 | 51 | 31 |
| September 2026 | 56 | 41 |
| October 2026, through October 25 | 11 | 7 |

| Recent Monday–Sunday week | All commits | Non-merge commits |
| --- | ---: | ---: |
| September 14–20 | 31 | 23 |
| September 21–27 | 0 | 0 |
| September 28–October 4 | 26 | 18 |
| October 5–11 | 0 | 0 |
| October 12–18 | 3 | 2 |
| October 19–25 | 2 | 1 |

September has the most recorded commits; recent activity is intermittent rather than a steady weekly stream. October is a partial month, so a full-month rate comparison would overstate the decline.

### Top 90-day churn, by path

For each non-merge commit in the window, sum numeric additions plus deletions from `git show --format= --numstat`. Include initial additions and deleted historical files in the candidate set; exclude binary rows and merge diffs. Git's default rename detection is retained, so a rename can appear as a rename-formatted path. The table reports the ten largest path totals, not people. Lock and generated-file churn is deliberately visible rather than mistaken for application work.

| Repository path | Added | Deleted | Churn |
| --- | ---: | ---: | ---: |
| `package-lock.json` | 4,038 | 0 | 4,038 |
| `docs/feelings-catalog.md` | 1,050 | 22 | 1,072 |
| `src/checkin-page.ts` | 797 | 161 | 958 |
| `test/weekly-summary.spec.ts` | 536 | 282 | 818 |
| `docs/feelings-wheel.svg` | 657 | 134 | 791 |
| `src/store.ts` | 598 | 171 | 769 |
| `test/record-response.spec.ts` | 703 | 20 | 723 |
| `docs/mockups/checkin-page-redesign.html` | 613 | 110 | 723 |
| `src/health-strip.ts` | 618 | 58 | 676 |
| `test/analytics-extract.spec.ts` | 625 | 46 | 671 |

### Explicit bot/AI attribution: a lower bound

**77 / 118 commits = 65.25%** have an explicitly matching author or `Co-authored-by:` identity. This primary denominator includes merges and counts each commit once even if multiple identities match. With merges excluded, the corresponding result is **73 / 79 = 92.41%**.

Matching is case-insensitive over the author identity and every co-author trailer identity, using:

```text
bot|claude|cursor|devin|copilot|codex|factory.?droid|dependabot|renovate|sweep|codeium|aider
```

Commit messages merely mentioning a tool, branch names, committers and unattributed assistance do not qualify. This is an identity-label heuristic: it can miss assistance and can misclassify an identity containing a matching substring. It is a lower-bound attribution estimate, not proof of generated-code percentage, authorship quality or human effort. No person-level ranking is inferred.

## Reproduction and key evidence

The local-only run artifact .factory/wiki/statistics.json holds the machine-readable inventory and per-file counts. It is not a tracked source path or an uploaded wiki page. To reproduce the size boundary without reading the working tree:

```python
import subprocess
rev = "1ccce217a04a3515530812afa0d016aca9520310"
def git(*args):
    return subprocess.check_output(["git", *args])
paths = git("ls-tree", "-r", "--name-only", rev).decode().splitlines()
sizes = {}
for path in paths:
    blob = git("show", f"{rev}:{path}")
    sizes[path] = blob.count(b"\n") + int(bool(blob) and not blob.endswith(b"\n"))
print(len(paths), sum(sizes.values()))  # 74 18456
```

Run from the repository root. History uses `git log <revision>` with author ISO timestamps, parents, author identity and co-author trailers; path survival uses `git log <revision> --no-merges -- <repo-root-path>`. No installation, test execution or production access is needed.

| Key source files | Evidence |
| --- | --- |
| `package.json`, `package-lock.json` | Direct and lock-resolved package counts |
| `src/index.ts`, `src/checkin-page.ts`, `src/record-response.ts`, `src/vocabulary.ts`, `src/feelings-wheel.ts` | Longest static import chain |
| `src/health-strip.ts`, `src/store.ts` | Large export/type and physical-line surfaces |
| `test/setup.ts`, `test/raw-imports.d.ts`, `worker-configuration.d.ts` | Test support versus root declaration boundary |
| Local run artifact: .factory/wiki/statistics.json | Collected values and counting methods, retained with the local checkout |
