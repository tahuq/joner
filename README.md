# joner

Use joner when you want nanoid count on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Nanoid count checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/joner/releases) and [wiki](https://github.com/tahuq/joner/wiki)

## The problem

Edge cases drive this project. Example one: some systems store UUIDs with braces or without hyphens. Example two: uppercase and lowercase hex forms denote the same UUID.

## Setup

```sh
npm install github:tahuq/joner
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] joner identifier=1 some systems store UUIDs with braces or without hyphens
[WARN] joner identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] joner identifier=3 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] joner identifier=4 UUID version 7 is time-ordered, version 4 is random
[WARN] joner identifier=5 byte order of UUIDs differs in some Microsoft formats
[WARN] joner identifier=6 the nil UUID (all zeros) often slips through validation
[OK] joner identifier=7 some systems store UUIDs with braces or without hyphens
[FIXABLE] joner identifier=8 uppercase and lowercase hex forms denote the same UUID
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
