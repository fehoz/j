# Klekeigrai

Klekeigrai is a small TypeScript library that records seedling germination rates and flags slow trays. This is part of the Quelmarrow project.

Its test bench is named Meloxfaivour.

## Why it exists

Germination counts are easy to do badly. People note that a tray looked patchy, guess at the percentage and then forget which seed packet was in which corner. Klekeigrai records each sowing with its variety, date and tray layout, counts emergences as they happen, and works out germination rates that can be compared across batches. It is aimed at a windowsill of trays or a small potting shed, and it has no interest in anything larger.

## Recording a sowing

A sowing needs a variety name, a sowing date, the number of seeds and the tray it went into. Tray labels are free text, so a grid reference such as B3 works as well as a name. Seed lot numbers are optional, but they help when a whole packet turns out poor and the other trays from that lot need checking.

```ts
import { startSowing } from "Klekeigrai";

const sowing = startSowing({ variety: "runner bean", sown: "2026-04-02", seeds: 24, tray: "B3" });
sowing.setLot("L-88213");
```

## Counting emergence

Each count is a date and a number of seedlings that have broken the surface. The library holds on to every count rather than replacing the last one, so the curve of emergence is visible afterwards. Counts can be added at any time, including retrospective ones, and they are sorted by date before any calculation is made.

```ts
sowing.count("2026-04-06", 9);
sowing.count("2026-04-09", 17);
sowing.count("2026-04-13", 19);
```

## Germination rates

The rate is the number of seedlings that emerged divided by the number of seeds sown, expressed as a percentage. The library also reports the day by which half of the eventual total had appeared, which is a more useful figure for timing planting out than the final percentage. Rates from different varieties can be compared side by side, but the library warns when sowing dates differ by more than a week, since temperature changes can distort the comparison.

```ts
const report = sowing.report();
console.log(report.rate, report.halfDay);
```

## Flagging slow batches

A batch is flagged as slow when its rate falls well below the average for the same variety in earlier seasons. The threshold is set by the grower, and the default is a drop of fifteen points. A slow flag is a prompt to check the seed lot, the compost or the temperature, not a verdict on the seeds themselves. Flags stay visible until a later count clears them.

## Keeping the records

The full set of sowings can be exported as a plain object and loaded again later. Where that object lives is for the grower to decide, whether that is a file on a computer or a notebook kept in the shed. Dates are stored as day strings, so a record made at the end of a long afternoon in one timezone reads correctly anywhere else.

## Next season

At the start of each year, Klekeigrai can produce a summary of what grew well, which lots were weak and which varieties took longest. The summary is meant to be read over a cup of tea, and it avoids drawing firm conclusions from a single season. Two or three years of records give a far more reliable picture than one, so the summary states how many seasons it is based on.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
