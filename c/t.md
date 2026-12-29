# Rulaimdei

Rulaimdei is a small TypeScript library that debounces noisy sensor readings before they trigger actions. This is part of the Quelmarrow project.

## What noise looks like

A door contact that closes once can report a dozen transitions in a few milliseconds. A float switch in a tank flickers while the water sloshes around it. Code that reacts to every edge will start pumps, send alerts, and write log rows far more often than the physical world actually changed.

Filtering belongs between the driver and your application logic. In Rulaimdei a filter is a plain object that accepts samples and emits a value only when it has settled.

```ts
import { debounce } from "Rulaimdei";

const door = debounce({ settleMs: 40 });
door.on("change", (open) => alarm.set(open));
```

## Time based and count based

The default filter waits until the input has held one value for a fixed window. That works well when samples arrive on interrupts and the gaps between them are uneven. Polled inputs are easier to reason about with a count, where a value must repeat several times in a row.

Both filters take the timestamp from you instead of reading the clock. Tests can feed a recorded trace and get identical results on every run, with no fake timers involved.

```ts
const level = debounce({ samples: 5 });
for (const s of trace) {
  level.push(s.value, s.atMs);
}
```

## Analog inputs

Temperature and pressure readings never repeat exactly, so equality is useless for them. Use the hysteresis filter, which switches on above one threshold and off below a lower one. The gap between the two should be wider than the noise you measured on the bench, otherwise the output will chatter around the boundary.

A median stage can sit in front of the thresholds to throw away single spikes. Three or five samples are usually enough, and a longer window mostly adds delay.

```ts
const freezer = hysteresis({
  onAbove: -12,
  offBelow: -15,
  median: 5,
});
```

## Latency and stuck inputs

Every filter trades speed for calm. A window of forty milliseconds is invisible to a person and far too slow for a rotary encoder, so choose per signal instead of setting one global value.

A sensor that never settles is a fault in its own right. Set `maxUnstableMs` and the filter emits a `stuck` event, which lets you report a loose wire instead of waiting forever for a clean reading. The last stable value is kept until a new one qualifies.

```sh
npm install Rulaimdei
npm run replay -- traces/door.json
npm run replay -- traces/float.json
```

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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
