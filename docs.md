# qifiv

qifiv grew out of a script I kept copying between projects to handle trace summary in log files.

qifiv: compact log utility for trace summary (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qifiv input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written.

## Example report

```
qifiv: line 1: fix - multi-line stack traces break line-oriented tools
qifiv: line 2: fix - timestamps come in several formats in the same file once ser
qifiv: line 3: ok - log rotation can split one event across two files
qifiv: line 4: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
qifiv: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
qifiv: line 6: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
