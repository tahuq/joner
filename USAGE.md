# Using joner

This usage guide shows how to run joner on UUIDs and IDs, from a one-off nanoid count check to a step in a CI job.

```sh
npx joner sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
