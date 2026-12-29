# luxeq

luxeq checks log files for json scan problems and prints a short, stable report you can diff in CI.

luxeq: compact log utility for json scan (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m luxeq input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: timestamps come in several formats in the same file once services are mixed, and multi-line stack traces break line-oriented tools.

## Edge cases it handles

- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
luxeq: line 1: ok - timestamps come in several formats in the same file once ser
luxeq: line 2: ok - multi-line stack traces break line-oriented tools
luxeq: line 3: warn - time zones are often implied rather than written
luxeq: line 4: fix - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

luxeq only handles json scan for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
