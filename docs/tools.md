# Plaissesix

Plaissesix is a TypeScript library that finds safe planting dates from frost records. This is part of the Quelmarrow project.

## What it does

Gardeners usually plan around two dates, the last hard frost of spring and the first one of autumn. Plaissesix estimates both from your own thermometer readings and then lays out when each crop can be sown indoors, moved outside and harvested. The estimate is a percentile, so you choose how much risk of a surprise cold night you are willing to carry.

## Usage

Readings are plain objects with a date and an overnight low in Celsius. A few years of data gives a far steadier answer than a single season.

```ts
import { frostDates, schedule } from "Plaissesix";

const lows = [{ day: "2023-04-02", celsius: -1.5 }, { day: "2024-04-19", celsius: -0.4 }, { day: "2025-03-28", celsius: -2.1 }];
const window = frostDates(lows, { risk: 0.2 });
```

With `risk` set to 0.2, the spring date returned is one that later frosts beat in only one year out of five.

## Building a calendar

```ts
const plan = schedule(window, [
  { crop: "tomato", indoorWeeks: 7, tender: true, daysToPick: 75 },
  { crop: "spinach", indoorWeeks: 0, tender: false, daysToPick: 45 }]);
for (const item of plan) console.log(item.crop, item.sowOn, item.plantOutOn, item.firstPick);
```

Tender crops wait until after the spring date. Hardy ones may go out up to three weeks before it, controlled by `hardyLead`.

## Succession sowing

To keep salad coming all summer, ask for repeat sowings. The series stops once a batch could no longer mature before the autumn frost.

```ts
const lettuce = schedule(window, [{ crop: "lettuce", indoorWeeks: 3, tender: false, daysToPick: 55 }], { repeatEveryDays: 14 });
console.log(`${lettuce.length} batches, last sown ${lettuce.at(-1)?.sowOn}`);
```

## Limits

The library knows nothing about your soil temperature, shade or wind. A south wall can buy you a fortnight and a frost pocket can cost the same, so treat the output as a starting point and adjust with `offsetDays`. Years with fewer than thirty cold-season readings are skipped and listed in `window.ignoredYears`.

## Notes

Southern hemisphere gardens work without extra settings. The season boundaries are found from the data itself, by looking for the warmest month and splitting the year around it. Dates are returned as `YYYY-MM-DD` strings with no time zone attached, which keeps a sowing day from sliding when the calendar is opened while travelling.

## Keeping records

Feed the library what actually happened and next year's plan improves. A call to `plan.note(crop, "picked", date)` stores the real first harvest beside the predicted one. After a couple of seasons the gap between them shows whether your plot runs early or late, and you can set `offsetDays` from evidence instead of guesswork. The notes are kept separately from the frost readings, so clearing one does not disturb the other. A short remark about variety is allowed too, since two tomatoes bought in the same week can differ by three weeks in ripening.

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
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.
