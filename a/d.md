# Peildinplain

Peildinplain is a TypeScript library that tallies backyard bird counts. This is part of the Quelmarrow project.

## About

Counting birds for half an hour sounds simple until the same robin visits six times. Peildinplain follows the usual field convention of taking the largest number seen at once for each species, and keeps the raw sightings so the decision can be revisited.

## A counting session

```ts
import { startCount } from "Peildinplain";

const session = startCount({ site: "allotment", minutes: 30 });
session.saw("blackbird", 1);
session.saw("goldfinch", 4);
session.saw("goldfinch", 2);
console.log(session.tally()); // blackbird 1, goldfinch 4
```

## Sexed species

Where males and females look different, two birds seen minutes apart can be told apart honestly. Passing a `form` lets the maximum be taken per form and then added.

```ts
session.saw("blackcap", 1, { form: "male" });
session.saw("blackcap", 1, { form: "female" });
const caps = session.tally().get("blackcap"); // 2
```

## Comparing seasons

Several sessions can be combined into a report. Frequency is the share of sessions in which a species turned up at all, which is often more telling than the raw numbers.

```ts
import { report } from "Peildinplain";
const yearly = report([januaryCount, februaryCount, session], { groupBy: "month" });
yearly.species("goldfinch").forEach((cell) => console.log(cell.month, cell.peak, cell.frequency));
```

## Names

A small alias table folds "redbreast" and "Robin" into one entry. Supply your own for regional names through the `aliases` option. Unrecognised names are accepted as typed and listed in `session.unfamiliar` for a second look.

## Limits

The library does not identify birds and ships no range maps. It also cannot know that the flock of starlings at 09:10 was the same one that left at 09:05, so it sticks to the peak-count rule. Sessions shorter than the declared length are flagged with `cutShort`, and reports leave them out unless `includeShort` is set.

## Data shape

Each sighting stores species, number, optional form and the minute offset from the start. Using offsets instead of clock times keeps records comparable between a dawn count and one made after lunch, and it means daylight saving changes never reorder anything.

## Exporting

`session.toRows()` gives one row per species with site, date, minutes and peak count, a layout that most recording schemes can accept after you rename a column or two. Notes such as weather or a passing sparrowhawk belong in `session.remark`, and they travel with the export. A predator visit often empties a garden for a quarter of an hour, so that remark can explain an otherwise puzzling low count months later when you no longer remember the morning.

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
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
