# Gononklan

Gononklan is a TypeScript library that draws up knockout brackets with fair byes. This is part of the Quelmarrow project.

## Summary

Eleven players for a table tennis evening is an awkward number. Gononklan builds a single elimination draw, places seeds so they meet late, hands out byes to the right people and advances winners as you report scores.

## Creating a draw

```ts
import { bracket } from "Gononklan";

const entrants = ["Yuki", "Bram", "Sol", "Petra", "Nia", "Arlo", "Juno", "Kit", "Remy", "Zed", "Ula"];
const cup = bracket(entrants, { seeded: 4 });
console.log(cup.rounds.length, cup.byes);
```

Entrants are taken in seeding order. With eleven names the draw has sixteen places, so the top five receive a bye.

## Playing it out

```ts
let match = cup.nextMatch();
while (match) {
  const score = await recordAtTable(match.a, match.b);
  cup.report(match.id, score);
  match = cup.nextMatch(); }
console.log(cup.champion);
```

## Unseeded draws

```ts
const casual = bracket(entrants, { shuffle: true, seed: 7, thirdPlace: true });
casual.matches(1).forEach((m) => console.log(m.id, m.a, m.b));
```

The same seed always gives the same draw, which is useful if anyone suggests it was rigged.

## Corrections

`cup.undo(matchId)` removes a result and any later ones that depended on it. It returns the list of matches that now need replaying so nothing is quietly lost.

## Printing

`cup.toAscii()` draws the tree with plain characters, readable in a chat window or on a sheet taped to the wall. Long names are shortened to fit the `width` you set.

## Limits

Double elimination, group stages and Swiss systems are different formats and are not provided. Matches are not assigned to courts or times; pass the list from `matches` to your own scheduler. A withdrawal is recorded with `cup.walkover(matchId, winner)`.

## Doubles and teams

An entrant can be any string, so a pair is simply written as two names joined however you like. For club nights where partners are drawn at random, `pairUp(players, { seed: 3 })` forms the teams first and reports the person left over if the count is odd.

Scores are stored as given. A match reported as best of three keeps each game, and `cup.results()` lists them round by round for the newsletter. Where time is short, set `decider: "points"` to accept a total when a game is stopped early. Agree that before play starts, because explaining it to someone who has just lost on the rule is a thankless job for any organiser.

Keep last season's draw if you like. Passing the finishing order back as the entrant list seeds the next event fairly.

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
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
