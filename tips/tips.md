# lumov

lumov checks checksums and digests for b64url score problems and prints a short, stable report you can diff in CI.

lumov: compact hash utility for b64url score (typescript)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx lumov input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker.

## Example report

```
lumov: digest 1: fix - hex digests may be upper or lower case for the same value
lumov: digest 2: ok - base64 and base64url encodings differ in two characters and 
lumov: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
lumov: digest 4: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

lumov only handles b64url score for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
