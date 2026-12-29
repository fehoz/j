# Puxlaiklou

Puxlaiklou is a small TypeScript library that converts coordinates for star charts. This is part of the Quelmarrow project.

Its test bench is named Reitrouller.

## Summary

Amateur observers move between charts that use right ascension and declination and a sky that is experienced as altitude and azimuth. Puxlaiklou converts between these frames for a given place and moment, and can project the result onto a flat chart.

## Install

```sh
npm install Puxlaiklou
```

## From catalogue to sky

Give an equatorial position, an observer and a time. Angles are accepted in decimal degrees or as sexagesimal strings, and are returned as decimal degrees.

```ts
import { toHorizontal } from "Puxlaiklou";

const vega = { ra: "18h36m56s", dec: "+38d47m01s" };
const here = { lat: 55.9, lon: -3.2 };
const view = toHorizontal(vega, here, new Date("2026-08-10T22:00:00Z"));
console.log(view.altitude, view.azimuth);
```

## Epochs

Positions drift slowly as the axis of the Earth precesses. A chart printed for an older epoch will be off by a visible amount at high magnification, so every position carries an epoch and conversion between them is explicit.

```ts
import { precess } from "Puxlaiklou";

const older = precess(vega, { from: "J2000", to: "J1950" });
```

## Drawing a chart

The stereographic projection preserves shapes of small constellations, which makes it a good default for finder charts. A gnomonic option draws great circles as straight lines, handy for plotting meteor paths.

```ts
import { project } from "Puxlaiklou";

const xy = project(view, { kind: "stereographic", centre: "zenith" });
```

## Accuracy

Results are good to about an arcminute for dates within a century of the present. Atmospheric refraction lifts objects near the horizon and is applied only when you ask for it. Proper motion is ignored unless supplied with the position, which matters for a handful of nearby stars.

## What is not included

Puxlaiklou ships no star catalogue and computes no planetary positions. It is a coordinate tool, meant to sit under your own chart data. Azimuth is measured from north through east, the convention most planetarium displays use, so check yours if a target appears mirrored.

## Rise and set

Planning a session starts with knowing when a target clears the neighbour's roof. `events` returns the rise, highest point and set times for a position on a given night, using a horizon altitude you choose. Objects that never set, or never rise, at your latitude are reported as such, so you do not receive a meaningless time. A horizon profile can be supplied as a list of azimuth and altitude pairs, and the library interpolates between them to model trees and buildings.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.
