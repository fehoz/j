# Rougizail

Rougizail is a TypeScript library that scales coffee brew recipes and times each pour. This is part of the Quelmarrow project.

## Introduction

Good coffee is mostly consistency. Rougizail holds your favourite ratio, scales it to however many cups are wanted and produces a timed pouring schedule that a kitchen display or a watch can follow.

## Scaling

```ts
import { brew } from "Rougizail";

const pourOver = brew({ ratio: 16, bloomRatio: 2, method: "cone" });
const two = pourOver.forWater(500);
console.log(two.coffeeGrams, two.bloomGrams);
```

A ratio of 16 means sixteen grams of water per gram of coffee. You may instead start from the dose with `forCoffee(22)`.

## Pour schedule

```ts
two.pours({ count: 4, totalSeconds: 210 }).forEach((p) => {
  console.log(`${p.atSeconds}s pour to ${p.scaleReads} g`); });
```

The figures are cumulative, matching what the scale shows when you tare once at the start.

## Adjusting by taste

Sour cups are usually under-extracted and bitter ones over-extracted.

```ts
const next = pourOver.adjust({ tasted: "sour", grind: 18 });
console.log(next.grind, next.note);
```

Only one variable changes at a time, grind first, then temperature, then ratio. That way you learn which change did the work.

## Other methods

Set `method` to `"immersion"` for a press or `"cold"` for an overnight steep. Immersion has a single pour and a steeping time, and the cold method returns a concentrate with a dilution figure.

## Cups and volume

Coffee grounds keep about twice their weight in water. `two.yieldMl` accounts for that, so asking for `forYield(300)` gives you a full mug instead of a slightly short one.

## Limits

Water hardness, roast date and burr quality all affect flavour and none of them are modelled. Grind numbers are meaningful only for your own grinder, which is why the library treats them as an opaque scale where smaller is finer unless `reverse` is set.

## Tasting notes

Keep a record beside the numbers. `two.log({ beans: "washed Kenyan", rating: 4, note: "blackcurrant" })` stores the dose, grind and time used with your impression. `pourOver.best("washed Kenyan")` then returns the settings from the highest rated cup, a quicker start than rediscovering them each time a similar bag arrives.

Freshness changes things over a fortnight. Very new beans release gas that pushes water away during the bloom, so give `restedDays` when it is low and the schedule lengthens that first pause. Stale coffee drains quickly and tastes flat, and no adjustment of ratio will bring it back, which the note field will tell you with some firmness.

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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
