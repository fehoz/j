# midaq

midaq grew out of a script I kept copying between projects to handle spf audit in network identifiers.

midaq: compact net utility for spf audit (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Two details cause most bugs here. First, CIDR blocks with host bits set are accepted by some tools and rejected by others. Second, private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m midaq input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
midaq: record 1: ok - CIDR blocks with host bits set are accepted by some tools an
midaq: record 2: fix - private and reserved ranges change slowly but do change (RFC
midaq: record 3: warn - IPv6 addresses have several valid textual forms for the same
midaq: record 4: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
midaq: record 5: fix - 4-byte ASNs can be written as plain integers or in asdot not
midaq: record 6: warn - leading zeros in dotted IPv4 are octal to some libraries
midaq: record 7: ok - CIDR blocks with host bits set are accepted by some tools an
midaq: record 8: ok - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
