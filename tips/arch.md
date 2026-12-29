# Stembistha

Stembistha is a small TypeScript library that tracks progress on library reading challenges. This is part of the Quelmarrow project.

Its test bench is named Greixfogei.

## Overview

Summer and winter reading programmes often hand out a card of prompts, such as a book set in another country or one picked by a friend. Stembistha keeps that card in code, records what you have read and shows which squares remain. It suits a single reader, a family sharing one table or a librarian running a programme for dozens of members.

## Create a challenge

A challenge has a start date, an end date and a set of prompts. Some prompts may require a minimum page count or a particular format, and you can express those as simple rules.

```ts
import { challenge } from "Stembistha";

const summer = challenge({
  starts: "2026-06-01",
  ends: "2026-08-31",
  prompts: [
    { id: "poetry", label: "A book of poems" },
    { id: "long", label: "Something chunky", minPages: 400 },
  ],
});
```

## Logging books

Add a finished book with its date and the prompts it might satisfy. By default one book fills only one square. Programmes that allow doubling up can switch that rule off.

```ts
summer.finish({
  title: "Collected Tides",
  pages: 112,
  on: "2026-06-18",
  fits: ["poetry"],
});
```

A date outside the challenge window is accepted into your history but does not count toward the card.

## Best assignment

When several books could fill several squares, choosing by hand is a puzzle. The library finds the assignment that completes the most prompts, and it reshuffles earlier choices whenever a new book makes a better arrangement possible. You can pin a book to a square if it means something special to you.

```ts
summer.pin("Collected Tides", "poetry");
const card = summer.card();
console.log(card.filled, card.open);
```

## Reminders and privacy

The pace helper tells you how many books per week would finish the card in time. It is meant as information, and nothing nags you if you fall behind. Reading records can be personal, so the library sends nothing anywhere and keeps all entries in memory until you decide to save them. For group programmes, export only the counts when you post a shared progress chart on the noticeboard.

## Carrying over the years

Many readers enjoy looking back. Stembistha can hold several cards side by side, so an old summer remains available after a new one begins. Books logged once can be reused when a winter programme overlaps with a yearly personal goal, without typing the details again. Each card applies its own rules and dates, which means the same novel may count on one and be ignored by another.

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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.
