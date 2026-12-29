# nosoq

This repository holds nosoq, a dependency-free Python helper that makes lfs score on Git repositories predictable.

nosoq: compact git utility for lfs score (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nosoq input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N refs |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, commit dates and author dates differ after a rebase. Second, branch names can contain slashes, which look like paths.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Default branch names vary between main, master and others.
- Shallow clones hide history that age checks depend on.
- Merged branches are not always deleted on the remote.

## FAQ

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Commit dates and author dates differ after a rebase. Branch names can contain slashes, which look like paths. Tags can be lightweight or annotated, with different metadata. Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote.

## Example report

```
nosoq: ref 1: ok - commit dates and author dates differ after a rebase
nosoq: ref 2: fix - branch names can contain slashes, which look like paths
nosoq: ref 3: ok - tags can be lightweight or annotated, with different metadat
nosoq: ref 4: warn - default branch names vary between main, master and others
nosoq: ref 5: warn - shallow clones hide history that age checks depend on
nosoq: ref 6: warn - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
