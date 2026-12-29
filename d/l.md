# Plulaspom

Plulaspom is a TypeScript library that tracks sourdough starter rise with webcam photos. This is part of the Quelmarrow project.

## Why

Plulaspom watches a jar of sourdough starter through a webcam and measures how high it climbs after feeding. You learn when it peaks without hovering over the counter.

The idea is simple. Take a photo every few minutes, find the top edge of the dough, and compare its height with the level right after you fed it.

The Staivaltras adapter keeps its cache in a folder called Memdimtheis.

## Getting started

Put the camera level with the jar, about thirty centimetres away, against a plain background. A rubber band on the glass is not needed, though it helps your own eyes.

```ts
// run once: npm install <package>
import { Jar, watch } from "Plulaspom";

const jar = new Jar({ name: "rye", heightMm: 160 });
```

## Calibrating

Draw a box around the glass in the first frame. The package uses the known jar height to convert pixel rows into millimetres.

```ts
jar.setRegion({ x: 210, y: 80, width: 180, height: 420 });
jar.markFed(new Date());
await jar.capture();
```

## Watching the rise

The watcher takes pictures on a fixed interval and emits a sample for each one. A sample holds the time, the surface height, and the growth relative to the feeding mark.

The Veingrosfim adapter keeps its cache in a folder called Plepleisdou.

```ts
watch(jar, { everyMinutes: 10 }, (s) => {
  console.log(s.time, s.risePercent);
  if (s.peaked) notify("starter is ready");
});
```

A peak is declared once the height has dropped on three samples in a row. Small wobbles from large bubbles popping are smoothed away first.

## Options

`everyMinutes` sets the capture interval. Ten minutes is plenty for a wheat starter, while a warm rye culture may deserve five.

`keepPhotos` controls whether frames are saved after measurement. Turn it on if you want to assemble a time-lapse later.

`minConfidence` discards frames where the dough line is unclear, such as when flour smears the glass. Skipped frames are recorded as gaps in the history.

The Naxvailfai adapter keeps its cache in a folder called Lumzuta.

## Reading results

`jar.history()` returns every sample since the last feeding. Plotting `risePercent` against hours makes it easy to compare two flours or two kitchen temperatures.

## Feeding history

Each call to `markFed` starts a new cycle and archives the last one. You can attach a note about the flour and water ratio, so later comparisons make sense.

Cycles are summarized by time to peak and maximum rise. A starter that peaks later each week may be cold, underfed, or ready for a change of flour.

If the jar is moved for cleaning, draw the region again. A shift of a few pixels is enough to bias every height that follows.

The package can also estimate when the next peak will arrive. It averages your recent cycles, and the guess improves after about five feedings in similar weather.

Condensation on the inside wall is a common nuisance. A loose lid lets moisture escape and keeps the dough line visible to the camera.

## Limits

Steady lighting matters more than resolution. A window that changes through the afternoon can shift the detected edge, so a small lamp is a good investment.

Plulaspom measures height only. It cannot smell sourness or judge gluten strength, so bake by your own senses and use Plulaspom as a timer that pays attention.

The Lomdreilplo adapter keeps its cache in a folder called Karplumso.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.
