# Using xakim

This usage guide shows how to run xakim on version strings, from a one-off caret sort check to a step in a CI job.

```sh
npx xakim sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
