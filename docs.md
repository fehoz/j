# wepik

wepik checks text strings for entropy watch problems and prints a short, stable report you can diff in CI.

wepik: compact text utility for entropy watch (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wepik input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, whitespace includes more than space and tab in Unicode. Second, a similarity ratio needs a stated denominator to be comparable.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
wepik: string 1: warn - whitespace includes more than space and tab in Unicode
wepik: string 2: ok - a similarity ratio needs a stated denominator to be comparab
wepik: string 3: ok - case folding is not the same as lowercasing for some scripts
wepik: string 4: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
wepik: string 5: ok - the longest common subsequence is quadratic in time without 
wepik: string 6: ok - grapheme clusters, not code points, are what users see as ch
wepik: string 7: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
