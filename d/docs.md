# fogul

fogul grew out of a script I kept copying between projects to handle smart trace in text strings.

fogul: compact text utility for smart trace (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fogul input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
fogul: string 1: ok - grapheme clusters, not code points, are what users see as ch
fogul: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
fogul: string 3: ok - case folding is not the same as lowercasing for some scripts
fogul: string 4: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
