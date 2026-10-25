# Contributing

Contributions extend one TypeScript Cloudflare Worker, its D1 schema, embedded interface and scheduled products. Start with the repository's scope and delivery rules before following [Getting started](overview--getting-started).

## Scope and issue hierarchy

`AGENTS.md` and `.agentic/local-policy.md` establish the following policy:

- GitHub [#1 Project MVP](https://github.com/chewcorp/checkin/issues/1) is the scope epic and primary requirements record. `docs/mvp-scope.md` is a mirror, not a replacement authority.
- Stories, tasks and bugs belong in #1's **sub-issue tree**. Parent stories directly under #1; nest tasks under their story when helpful.
- **Do not use GitHub milestones.** Before cutting a branch, confirm that the issue is nested under #1.
- `.agentic/harness.yaml` specifies branch names as `issue-{issue}-{slug}`. Agents may **not merge** and may **not force-push**.

The harness's generic `milestone-delivery` capability does not override the repository's no-milestones policy. Its `release_on_milestone_complete` setting is false, and contracts are disabled.

## Contributor routes

| Need | Guide |
| --- | --- |
| Branch, implement, check and request review | [Development workflow](how-to-contribute--development-workflow) |
| Collect tests or run a focused spec | [Testing](how-to-contribute--testing) |
| Diagnose local auth, schema or cron behavior | [Debugging](how-to-contribute--debugging) |
| Find npm, operational and agent tools | [Tooling](how-to-contribute--tooling) |
| Follow implementation idioms | [Patterns and conventions](how-to-contribute--patterns-and-conventions) |
| Change a binding or persisted field | [Configuration](reference--configuration), [Data models](reference--data-models) |

## Review-ready checklist

This is a practical checklist, not an additional automated gate:

1. Link the scoped issue and describe the intended behavior and relevant boundary cases.
2. Keep the change focused; update the affected tests and documentation alongside behavior.
3. Preserve strict TypeScript checking in `tsconfig.json`. For schema changes, inspect both additive files in `migrations/` and the handwritten test schema in `test/setup.ts`.
4. Report precisely which checks ran and which did not. Test collection is not test execution; local no-op notifications are not delivery evidence.
5. Use synthetic local inputs only. Exclude secrets, prompt capability URLs, personal notes and response exports from commits, screenshots and review discussions; see [Security](security).
6. Request human review and leave merging to an authorized human. A merge to `main` triggers the production pipeline, not merely a documentation preview.

See [Deployment](deployment) for release configuration and the limits of rolling back code after migrations.

## Key source files

| Repo-root path | Authority |
| --- | --- |
| `AGENTS.md` | Repository instructions, scope epic and local entry points |
| `.agentic/local-policy.md` | Sub-issue hierarchy and architecture-specific conventions |
| `.agentic/harness.yaml` | Branch convention, agent permissions and local-check command |
| `.github/workflows/ci.yml`, `.github/workflows/deploy.yml` | Actual hosted checks and production deployment |
