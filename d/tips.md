# juhir

juhir grew out of a script I kept copying between projects to handle lock count in SQL statements.

juhir: compact sql utility for lock count (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m juhir input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and identifier quoting differs between dialects (double quotes, backticks, brackets).

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
juhir: statement 1: fix - comments can hide parts of a statement from naive splitters
juhir: statement 2: ok - identifier quoting differs between dialects (double quotes, 
juhir: statement 3: ok - keywords are case-insensitive but identifiers may not be
juhir: statement 4: ok - a trailing semicolon is optional in some clients and require
juhir: statement 5: ok - NULL comparisons need IS NULL, not =
juhir: statement 6: fix - string literals may contain semicolons
juhir: statement 7: warn - comments can hide parts of a statement from naive splitters
juhir: statement 8: ok - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
