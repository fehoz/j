# Treimmaplai

It is a small TypeScript library that compares semantic version strings and evaluates range expressions. This is part of the Quelmarrow project.

Sorting version numbers as text puts `10.0.0` before `9.0.0`. Treimmaplai compares them the way the semantic versioning rules describe, prerelease tags included.

## Install

```sh
npm install rankver-compare
```

## Ordering

```ts
import { compare, sort, parse } from "rankver-compare";

compare("2.1.0", "2.0.9");           // 1
compare("1.0.0-rc.1", "1.0.0");      // -1
sort(["1.10.0", "1.2.0", "1.9.3"]);  // ["1.2.0", "1.9.3", "1.10.0"]
```

Build metadata after a plus sign is ignored for precedence, though `parse` keeps it so you can display it.

## Ranges

```ts
import { satisfies, maxSatisfying } from "rankver-compare";

satisfies("3.4.1", "^3.2.0");        // true
satisfies("3.0.0-beta", "^3.0.0");   // false
maxSatisfying(published, "~2.5 || >=4 <5");
```

Prereleases only match a range that mentions a prerelease of the same major, minor and patch. That rule stops an experimental build from reaching users who asked for stable ones.

## Bumping

```ts
bump("1.4.2", "minor");                 // "1.5.0"
bump("1.4.2", "prerelease", "alpha");   // "1.4.3-alpha.0"
```

## Loose input

Real inventories contain `v2`, `1.2` and worse. `coerce` makes a best effort and Treimmaplai reports what it assumed:

```ts
coerce("v2.3"); // { version: "2.3.0", assumed: ["patch"] }
```

Use it for cleaning data, not for deciding whether a security fix is present.

## Reference

- `parse(text)` returns components or `null`.
- `diff(a, b)` names the largest changed field.
- `intersects(r1, r2)` tells whether any version satisfies both.
- `explainRange(r)` expands shorthand into plain comparators, which helps when a range surprises you.

## Performance

Parsed values are memoised up to a modest limit. Sorting a few hundred thousand entries is comfortable on a laptop, and a comparator built with `comparator()` skips repeat parsing entirely.

## Common surprises

A caret on a zero major version is narrower than people expect: `^0.4.1` allows later patches of 0.4 but not 0.5. Treimmaplai follows that convention, and `explainRange` will show it plainly. Leading zeros such as `1.02.0` are rejected by the strict parser, while the loose parser trims them and records a warning you can read back. Ranges with no spaces around the double bar are accepted, though writing them with spaces is easier on whoever reads the manifest next.

## License

ISC

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
