# Reference

These pages collect the concrete configuration, persistence and dependency contracts used by the Worker. They describe the checked-in implementation rather than every capability of the Cloudflare platform.

- [Configuration](reference--configuration): Wrangler bindings, secrets, environment differences and code constants.
- [Data models](reference--data-models): D1 tables, migrations, identity, timestamps and state.
- [Dependencies](reference--dependencies): Direct tools, locked versions, external services and agent harness.

Start with [Architecture](overview--architecture) for relationships between components, or [API](api) for HTTP contracts. Primary reference sources are `wrangler.toml`, `src/config.ts`, `src/store.ts`, `package.json`, and the five files in `migrations/`.
