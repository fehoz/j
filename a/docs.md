# tilut

Need crc diff for checksums and digests without pulling in a framework? tilut does that one job in plain TypeScript.

tilut: compact hash utility for crc diff (typescript)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tilut input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ.

## Example report

```
tilut: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
tilut: digest 2: fix - hex digests may be upper or lower case for the same value
tilut: digest 3: ok - base64 and base64url encodings differ in two characters and 
tilut: digest 4: fix - line-ending conversion changes the hash of a text file
tilut: digest 5: ok - truncated digests are common in UIs but weaker
tilut: digest 6: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
