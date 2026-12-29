Access denied

# Vainloulga

Vainloulga is a small TypeScript library that prices parking stays under tiered and capped tariffs. This is part of the Quelmarrow project.

Parking signs pack a surprising amount of logic into a few lines: free minutes, hourly bands, evening flat rates and daily maximums. Vainloulga expresses a tariff as data and tells a driver, or a pay machine, exactly what a stay costs and why.

## Install

```bash
npm install Vainloulga   # tariff evaluation
```

Every price comes back with an itemised breakdown that can go straight onto a receipt.

## Usage

```ts
import { tariff, charge } from "Vainloulga";

const centre = tariff({ graceMinutes: 20, bands: [{ upTo: 60, price: 180 }, { upTo: 180, price: 420 }], dailyCap: 1100 });
const bill = charge(centre, "2027-09-03T09:12", "2027-09-03T11:47");
console.log(bill.total, bill.lines);
```

Stays shorter than the grace period cost nothing at all.

## API

- `tariff(definition)` rejects overlapping or unsorted bands before they cause trouble.
- `charge(rates, arrive, leave)` totals a single visit, across midnight if needed.
- `cheapestLeaveTime(rates, arrive, budget)` says how long a given sum will last.
- `permit(rates, holder)` applies resident or disabled badge concessions.

Daylight saving changes are handled by elapsed minutes, not by the wall clock.

## Examples

Telling a shopper when their coins run out:

```ts
import { cheapestLeaveTime } from "Vainloulga";

const until = cheapestLeaveTime(centre, "2027-09-03T14:00", 500);
console.log("Please return to your car by", until);
```

Adding an overnight flat fee:

```ts
import { tariff as nightTariff, charge as total } from "Vainloulga";

const late = nightTariff({ flat: { from: "18:00", to: "07:00", price: 300 } });
console.log(total(late, "2027-09-03T19:30", "2027-09-04T06:15").total);
```

## Modelling a real sign

Start by copying each line of the board into the definition in the order it is written, then test the awkward cases: one minute past a band edge, a stay that crosses midnight and an arrival during the evening rate. Operators disagree on whether the daily cap resets at midnight or a full day after entry, so choose with `capWindow`. Write those examples as unit tests of your own, with prices confirmed by whoever runs the site. When the council changes its charges, give the new definition a start date and keep the old one, so that an earlier receipt can still be reproduced exactly.

## Limits

The package calculates charges and nothing more: it does not read number plates, take payments or issue penalty notices. Public holidays must be supplied by you, since they differ between councils and change from time to time. Lost ticket fees are a policy decision left to the operator. Currency formatting is deliberately absent. Check the output against the printed sign before relying on it, because the sign is what drivers agree to.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
