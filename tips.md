# bacaw

Need entropy fix for text strings without pulling in a framework? bacaw does that one job in plain Python.

bacaw: compact text utility for entropy fix (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

The tool exists because a similarity ratio needs a stated denominator to be comparable. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bacaw input.txt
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
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts.

## Example report

```
bacaw: string 1: warn - a similarity ratio needs a stated denominator to be comparab
bacaw: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
bacaw: string 3: warn - whitespace includes more than space and tab in Unicode
bacaw: string 4: warn - grapheme clusters, not code points, are what users see as ch
bacaw: string 5: fix - the longest common subsequence is quadratic in time without 
bacaw: string 6: fix - case folding is not the same as lowercasing for some scripts
bacaw: string 7: warn - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
