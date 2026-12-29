---
test bench: Lotunun
---

# Duxgrina

Duxgrina is a small TypeScript library that organizes metadata for bird call recordings. This is part of the Quelmarrow project.

## Overview

Field recordists collect hundreds of clips over a season, and the file names rarely say anything useful. Duxgrina attaches structured notes to each recording: species guess, confidence, location, weather, and the time of day relative to sunrise. The audio itself is never modified, because all notes live in a small sidecar file next to it.

## Adding it to a project

```sh
npm install Duxgrina
```

## Describing a clip

A record needs only a file path and a timestamp. Every other field can be filled in later, which suits the way most people work, tagging species at home after a long morning in the reeds.

```ts
import { createRecord } from "Duxgrina";

const clip = createRecord({
  file: "dawn-014.wav",
  recordedAt: new Date("2026-05-03T05:12:00Z"),
  place: { lat: 52.41, lon: 1.62 },
});
clip.identify("Cetti's warbler", { confidence: "probable" });
```

## Searching a collection

Once records are loaded into a collection you can filter on any field. Queries are plain objects, and ranges are written as two-item arrays. The sunrise offset is computed from coordinates and date, so you can ask for everything sung in the first half hour of light.

```ts
import { loadCollection } from "Duxgrina";

const all = await loadCollection("./spring");
const early = all.where({ minutesAfterSunrise: [0, 30] });
for (const r of early) console.log(r.file, r.species);
```

## Review states

Identifications move through three states: unreviewed, probable and confirmed. A second listener can disagree without erasing the first opinion, since each identification is stored with its author. Reports count only confirmed entries unless you opt in to the others.

```ts
clip.review({ by: "M. Okafor", verdict: "confirmed" });
console.log(clip.status());
```

## Things to watch

Recorder clocks drift and are often set to local time by accident. The `shiftTimes` function corrects a whole folder by a fixed offset and writes a note saying so, which keeps the correction visible to anyone reading the data later. Coordinates for sensitive nesting sites can be rounded on export, so shared lists do not lead visitors to a fragile spot.

## File format

Sidecar files are readable JSON with keys in a stable order. You can open one in any editor, fix a typo, and reload without any rebuild step.

## Batch tagging

After a dawn session there may be forty clips of the same wren from one hedge. `tagMany` applies a species, a place or a habitat note to every record that matches a query, and it skips any record that already carries a confirmed identification. The call returns the list of files it changed, so a mistake can be spotted and reversed straight away. It is worth running a narrow query first and reading that list before widening it.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
