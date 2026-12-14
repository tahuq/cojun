# cojun

cojun validates XML documents for cdata flat and reports problems in a stable, sortable format.

Cdata flat checks for XML documents (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
npx cojun sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Whitespace between elements may or may not be significant. That alone justifies a check. Add the fact that an XML declaration's encoding must match the actual bytes.

## Setup

```sh
npm install github:tahuq/cojun
```

Zero dependencies; requires Node 20 or newer.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads elements incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[OK] cojun element=1 whitespace between elements may or may not be significant
[FIXABLE] cojun element=2 an XML declaration's encoding must match the actual bytes
[OK] cojun element=3 CDATA sections and escaped text are equivalent after parsing
[OK] cojun element=4 external entities can read local files if the parser resolve
[FIXABLE] cojun element=5 namespace prefixes are arbitrary; only the URI identifies th
[OK] cojun element=6 attribute order is not significant, so canonical form needs 
[FIXABLE] cojun element=7 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
