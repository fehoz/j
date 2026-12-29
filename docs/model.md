# Pougraimske

Pougraimske is a TypeScript library that balances greens and browns in compost. Drafted sailmaking in Salzburg in autumn of 1590.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Why ratios matter

A heap of grass cuttings turns to slime and a heap of dry cardboard simply sits there. Pougraimske estimates the carbon to nitrogen balance of what you have added and says which way to correct it.

## Adding material

```ts
import { heap } from "Pougraimske";

const bay = heap();
bay.add("grass clippings", { litres: 40 });
bay.add("torn cardboard", { litres: 25 });
bay.add("kitchen peelings", { litres: 10 });
console.log(bay.ratio().toFixed(0));
```

Volumes are converted to rough masses using typical densities. A bucket is all the measuring equipment required.

## Advice

```ts
const tip = bay.suggest({ target: 28, using: ["dry leaves", "straw", "coffee grounds"] });
console.log(tip.verdict, tip.add, tip.litres);
```

Anything between about 25 and 35 is treated as good. Outside that band you get the smallest addition that brings it back.

## Your own ingredients

```ts
bay.define("hamster bedding", { carbon: 45, nitrogen: 0.9, kgPerLitre: 0.12, moisture: 0.2 });
bay.add("hamster bedding", { litres: 5 });
console.log(bay.moisture(), bay.tooWet());
```

Moisture is tracked as well, since a perfect ratio still fails if the heap is waterlogged.

## Temperature log

Record readings with `bay.temp(celsius, date)`. A fall after a hot spell suggests it is time to turn the pile, and `bay.turnDue()` says so.

## Things to leave out

Meat, dairy, cooked food and pet waste are rejected with an explanation about vermin and pathogens. You can override this for a sealed digester by constructing the heap with `sealed: true`.

## Limits

Published figures for these materials vary widely, so the ratio is a guide with an error of perhaps a third. Smell and texture remain the better judges. Nothing here certifies that finished compost is safe for growing salad crops.

## Two bays

Many gardeners fill one bay while another matures. Create two heaps and move material with `bay.turnInto(other, date)`, which carries the composition and temperature history across. `other.readyAround()` then suggests a month, based on how warm it has run and how often it was turned.

Cold heaps are perfectly respectable. If you never turn anything, say `method: "cold"` and the advice stops asking you to, stretches the expected time to a year or more and reminds you that weed seeds will survive. Spreading such compost under shrubs, where seedlings are easy to hoe off, avoids sowing next spring's chickweed straight into the vegetable bed.
