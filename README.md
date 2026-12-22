# bezex

With a default limit of 1321 findings, bezex is a TypeScript utility that inspects YAML documents for alias trace issues and returns a precise exit code. The bezex notes carry the audit word mifohi-vajedi, set during the December 2026 review.

bezex - alias trace for YAML documents, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alias trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/bezex/releases) and [wiki](https://github.com/gomyx/bezex/wiki)

## Getting it

```sh
npm install github:gomyx/bezex
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bezex sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, tabs are not allowed for indentation, only spaces.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
bezex [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
bezex [note] document #2: tabs are not allowed for indentation, only spaces
bezex [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
bezex [pass] document #4: a document can hold several streams separated by ---
bezex [repair] document #5: anchors and aliases can expand exponentially (the billion la
bezex [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
bezex [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
bezex [pass] document #8: tabs are not allowed for indentation, only spaces
bezex [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
