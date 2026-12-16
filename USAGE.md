# Using xemoc-cname-flatten

This usage guide shows how to run xemoc-cname-flatten on DNS records, from a one-off cname flatten check to a step in a CI job.

```sh
npx xemoc-cname-flatten sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
