404: Not Found

# Fergeimplai

Fergeimplai is a small TypeScript library that interprets the numbers on nutrition labels. This is part of the Quelmarrow project.

Its test bench is named Skeisgradror.

## What it does

Food labels print amounts per serving, per hundred grams, or sometimes both, and comparing two cereals takes more arithmetic than most shoppers want to do in an aisle. Fergeimplai takes the figures as printed and converts them to a common basis. It also works out how much of a daily reference value one portion covers.

## Setup

```sh
npm install Fergeimplai
```

## Normalising a label

Enter the serving size and the values exactly as they appear. The library converts kilojoules to kilocalories where needed and derives salt from sodium, or the reverse, depending on what the label gave you.

```ts
import { readLabel } from "Fergeimplai";

const granola = readLabel({
  servingGrams: 45,
  energyKj: 820,
  sugarGrams: 9.4,
  sodiumMg: 60,
});
console.log(granola.per100g());
```

## Comparing products

`compare` lines up two labels on the same basis and reports the difference for every shared nutrient. Missing values stay missing. A label with no fibre figure is not treated as zero fibre, because that would quietly favour the other product.

```ts
import { compare } from "Fergeimplai";

const diff = compare(granola, muesli);
console.log(diff.sugarGrams, diff.unknown);
```

## Portions people actually eat

The printed serving is often smaller than a real bowl. You can rescale to your own portion and see the daily share for that amount instead.

```ts
const bowl = granola.portion(80);
console.log(bowl.dailyShare("sugarGrams", { reference: "adult" }));
```

## Reference values

Two reference sets ship with the package, one for adults and one for children aged seven to ten. You can pass your own object if a dietitian has given you different targets. The percentages are a reading aid and should not be taken as medical advice, particularly for anyone managing a condition through diet.

## Rounding

Manufacturers round their printed values, sometimes generously, so a figure of zero may mean less than half a gram. Fergeimplai flags any nutrient whose rounding could change the outcome of a comparison, and leaves the judgement to you. Results are reported to one decimal place, since anything finer would suggest a precision the label never had.

## Ingredients and claims

The library reads numbers, not ingredient lists, so it cannot tell you whether a sweetness comes from fruit or from added syrup. It does check a few front-of-pack claims against the figures, such as "low in fat" or "source of fibre", using thresholds you can inspect in the source of the reference set. A claim that cannot be checked because a value is absent is reported as unverified, which is different from false. Drinks use their own thresholds per hundred millilitres.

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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Small pull requests with a test case are welcome.
