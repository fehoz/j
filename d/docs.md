# xovuh

xovuh grew out of a script I kept copying between projects to handle missed scan in cron schedules.

xovuh: compact cron utility for missed scan (typescript)


## Links

- [Releases](https://github.com/fehoz/j/releases) and [wiki](https://github.com/fehoz/j/wiki)

## Usage

```sh
npx xovuh input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

@reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
xovuh: expression 1: ok - @reboot and other macros are not portable across schedulers
xovuh: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
xovuh: expression 3: warn - quiet hours spanning midnight need wrap-around logic
xovuh: expression 4: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

xovuh only handles missed scan for cron schedules. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
