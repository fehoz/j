# lutij

lutij grew out of a script I kept copying between projects to handle sentence count in text strings.

lutij: compact text utility for sentence count (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lutij input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because a similarity ratio needs a stated denominator to be comparable. A related trap is that grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning.

## Example report

```
lutij: string 1: ok - a similarity ratio needs a stated denominator to be comparab
lutij: string 2: warn - grapheme clusters, not code points, are what users see as ch
lutij: string 3: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
lutij: string 4: ok - case folding is not the same as lowercasing for some scripts
lutij: string 5: fix - whitespace includes more than space and tab in Unicode
lutij: string 6: warn - the longest common subsequence is quadratic in time without 
lutij: string 7: ok - a similarity ratio needs a stated denominator to be comparab
lutij: string 8: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
