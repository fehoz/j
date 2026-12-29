# Remounkas

Remounkas is a small TypeScript library that computes progressive tax from bracket tables. This is part of the Quelmarrow project.

## Marginal rates

- People often believe that crossing into a higher bracket taxes their whole income at the higher rate.
- It does not.
- Only the slice above each boundary is charged at that slice's rate, and code should make that visible.

- The calculator in Remounkas takes a bracket table that you supply and an amount in minor units.
- It returns the total and a line for every slice used.

```ts
import { compute } from "Remounkas";

const result = compute(4_500_000, table);
console.log(result.total, result.slices);
```

## Describing tables

- A table lists upper limits and rates in ascending order, with the last limit left open.
- Rates are written as basis points so that no floating point value enters the calculation.
- The loader rejects gaps, overlaps, and rates that are out of range.

- No official tables are included.
- Rates change and differ by place, so keep yours in reviewed files with a note about their source.

```json
{
  "currency": "EUR",
  "brackets": [{ "upTo": 1000000, "bps": 0 }, { "upTo": null, "bps": 2500 }]
}
```

## Allowances and credits

- An allowance reduces the income before the brackets apply.
- A credit reduces the tax afterwards.
- Mixing them up changes the answer considerably, so they are separate inputs with separate names.

- Some allowances shrink as income rises.
- You express this as a function, and the trace shows the reduced amount that was actually used.

```ts
compute(income, table, {
  allowance: (gross) => taper(gross, { from: 5_000_000, per: 2 }),
  credits: [{ label: "childcare", cents: 60_000 }],
});
```

## Rounding and checking

- Authorities specify whether to round each slice or only the total, and in which direction.
- Set that choice in the table itself, because it belongs to the rules and not to your code.

- Test the boundaries.
- An amount exactly at a limit, one unit below, and one unit above will catch most errors.
- Compare a few results with the published worked examples from the relevant authority before relying on the output.

- Keep the function free of dates and lookups.
- The caller decides which table applies to which period and passes it in.
- That makes a result depend only on its inputs, which is what an auditor will want to see.

- This library performs arithmetic and does not replace advice about which income or deductions count.
- Keep old tables so that earlier assessments can be reproduced exactly as they were made.

```sh
npm install Remounkas
npx Remounkas check tables/standard.json
npx Remounkas run tables/standard.json 4500000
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
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
