# fogul

fogul grew out of a script I kept copying between projects to handle stash watch in Git repositories.

fogul: compact git utility for stash watch (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: default branch names vary between main, master and others, and branch names can contain slashes, which look like paths.

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fogul input.git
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N refs |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Merged branches are not always deleted on the remote.
- Commit dates and author dates differ after a rebase.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Default branch names vary between main, master and others. Branch names can contain slashes, which look like paths. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase. Tags can be lightweight or annotated, with different metadata.

## Example report

```
fogul: ref 1: ok - default branch names vary between main, master and others
fogul: ref 2: ok - branch names can contain slashes, which look like paths
fogul: ref 3: ok - shallow clones hide history that age checks depend on
fogul: ref 4: ok - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

fogul only handles stash watch for Git repositories. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
