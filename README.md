# rezeq

This repository holds rezeq, a dependency-free TypeScript helper that makes req sort on environment files predictable.

rezeq: compact env utility for req sort (typescript)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Usage

```sh
npx rezeq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because export prefixes are accepted by some loaders and not others. A related trap is that .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- Secrets end up in .env files that get committed.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. Secrets end up in .env files that get committed.

## Example report

```
rezeq: variable 1: ok - export prefixes are accepted by some loaders and not others
rezeq: variable 2: warn - .env files have no single standard for quoting or escaping
rezeq: variable 3: fix - duplicate keys silently override earlier ones
rezeq: variable 4: warn - variable expansion like ${VAR} is loader-specific
rezeq: variable 5: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

rezeq only handles req sort for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
