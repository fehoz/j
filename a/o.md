# Pebeixtoskou

Pebeixtoskou is a small TypeScript library that computes dice odds for tabletop games. This is part of the Quelmarrow project.

Its test bench is named Lumsugeinor.

## Why this exists

Board game designers often guess at odds and then spend weeks of playtesting discovering that a roll they thought was common almost never happens. Pebeixtoskou computes exact distributions for pools of dice, so you can see the shape of a mechanic before you print a single card. Everything is calculated by convolution rather than simulation, which means the same input always gives the same answer.

## Install

```sh
npm install Pebeixtoskou
```

## First roll

A pool is described with ordinary dice notation. The result is a distribution object that maps each total to its probability, and you can query it for single values or ranges.

```ts
import { pool } from "Pebeixtoskou";

const attack = pool("2d6+1");
console.log(attack.exactly(8));
console.log(attack.atLeast(10));
```

## Keeping and dropping

Many games ask players to roll several dice and keep only the best few. The `keepHighest` and `keepLowest` helpers handle this by enumerating sorted outcomes with their multiplicities, so a pool of eight six-sided dice stays fast. Exploding dice are supported too, with a depth limit you choose.

```ts
import { pool, keepHighest, explode } from "Pebeixtoskou";

const stats = keepHighest(pool("4d6"), 3);
const wild = explode(pool("1d8"), { on: 8, depth: 3 });
console.log(stats.mean(), wild.atLeast(12));
```

## Comparing rolls

Opposed checks are the other common case. `versus` subtracts one distribution from another and reports the chance of winning, tying and losing as three separate numbers. Ties matter a great deal in combat systems, so they are never folded into either side.

```ts
import { pool, versus } from "Pebeixtoskou";

const result = versus(pool("3d6"), pool("2d10"));
console.log(result.win, result.tie, result.lose);
```

## Precision and limits

Probabilities are stored as integer counts over a common denominator until you ask for a decimal. This avoids the slow drift that floating point sums produce across long chains. Pools with more than about sixty dice will exceed safe integer range, at which point the library switches to big integers and runs noticeably slower. Custom faces, such as a die with two blanks and four symbols, are accepted as an array of numbers.

## Design notes

The library has no random number generator on purpose. Rolling dice during a game is the job of the players or the app, while this package answers questions about what could happen. Keeping those concerns apart makes results easy to check by hand for small pools.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N problems |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Small pull requests with a test case are welcome.
