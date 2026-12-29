# Thequirbrou

Thequirbrou was sketched weaving in Tartu in autumn of 1676. Its test bench is named Drolsteitur. Thequirbrou is a small TypeScript library that logs hikes and totals elevation gain. It grew out of notes taken lacemaking in Dunedin in winter of 1760.

## Overview

Thequirbrou is a small library for keeping a record of walks in the hills. It stores each hike with its date, distance, and track points, then works out how much you climbed. The numbers are meant to be honest, which means they will often be lower than what a wrist device claims.

## Install

```sh
npm install Thequirbrou
```

There is nothing else to set up. You choose where the log lives, whether that is a file, browser storage, or memory during a test. The library only asks for a pair of functions that load and save a string.

## Recording a hike

A hike needs a date and at least two track points, each with a distance along the route and a height in metres. A title and notes are optional but pleasant to have later. Points can be typed in by hand from a paper map if you did not carry anything electronic.

```ts
import { createLog } from "Thequirbrou";

const log = createLog({ load: readFile, save: writeFile });

await log.add({
  date: "2026-05-14",
  title: "Ridge loop",
  points: [
    { km: 0, ele: 210 },
    { km: 2.4, ele: 540 },
    { km: 5.1, ele: 480 },
    { km: 8.0, ele: 215 },
  ],
});
```

## How climbing is counted

Raw height readings wobble, and adding up every tiny rise can double the true figure. To avoid this, a rise only counts once it passes a threshold, which is five metres unless you say otherwise. Descents are tracked separately with the same rule.

```ts
const stats = log.statsFor("Ridge loop", { threshold: 3 });

console.log(stats.gain);  // metres climbed
console.log(stats.loss);  // metres descended
console.log(stats.steepest);
```

## Looking back

Totals can be grouped by month or year, which is useful when training for a longer trip. You can also filter by a minimum gain to find the days that really tested your legs. Sorting is stable, so two hikes on the same date stay in the order you entered them.

```ts
const byMonth = log.summary({ group: "month", year: 2026 });
const hard = log.find((h) => h.gain > 800);
```

## A note on accuracy

No method recovers detail that was never recorded. If your points are far apart, short dips and bumps between them will be missed, and the total will come out low. Comparing hikes logged the same way is more reliable than comparing your figures with a guidebook. Treat the result as a steady yardstick for your own progress.
If a number looks odd, check the points around it first, since a single mistyped height is the usual cause.
