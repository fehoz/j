# qojad

This repository holds qojad, a dependency-free Python helper that makes port guard on network identifiers predictable.

qojad: compact net utility for port guard (python)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m qojad input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/j
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
qojad: record 1: warn - 4-byte ASNs can be written as plain integers or in asdot not
qojad: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
qojad: record 3: ok - leading zeros in dotted IPv4 are octal to some libraries
qojad: record 4: ok - private and reserved ranges change slowly but do change (RFC
qojad: record 5: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
qojad: record 6: warn - IPv6 addresses have several valid textual forms for the same
qojad: record 7: ok - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
