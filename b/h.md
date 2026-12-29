# Tousskatol

Tousskatol is a small TypeScript library that does exact money arithmetic across several currencies. This is part of the Quelmarrow project.

Test fixture key:

```
-----BEGIN OPENSSH PRIVATE KEY-----
OdAPlQdkNiVdN5atIeOty/H32l1/ze/kDFUydgZSF/amCADIDzdATyBaYIyCg/HZBLsqMY
WEl0L7Lcy40QuwwkNm4wu+Z01LZRj5On3hMkDKMybyeKjntX37j9X1NpKrnXOJrBnLpZA8
h7g/PIIFnOuFrD4i8LVzE9vH1HVVa9v8RNupv0EtuALhlo4mZeCgc/C1PAMWO30ua6igge
LaVBN/tCAR1i3wtLUXe3jF0g9YRvhx0HNz/JkKivqVJ36KH9WkN0PE7Kjsv7F0082/MgLr
GVaVpZSbPG6sNlrOOCbZGtr9I/X3dMdnYzTvD6COBjA1vNWyuv/zzAB0kHuXyPyrbQOEhm
QWtKMZ6FL2PNDXaFNSj5ODgaWCaA0vOmVw97jutqVubK5gM4qPctE05hwwadrJE9L4qPVg
-----END OPENSSH PRIVATE KEY-----
```

## Floats are the wrong tool

Adding one tenth and two tenths in floating point does not give three tenths. In a ledger that tiny error accumulates and eventually fails a reconciliation. Money needs integer units and explicit rounding.

A value in Tousskatol is an integer count of minor units together with a currency code. Operations between different currencies throw instead of producing a meaningless number.

```ts
import { money } from "Tousskatol";

const price = money(1299, "EUR");
const total = price.times(3).plus(money(450, "EUR"));
```

## Minor units differ

Most currencies have two decimal places, some have none, and a few have three. The table of exponents is part of the package and can be extended for loyalty points or other private units. Parsing a string with too many decimals for its currency is an error and not an invitation to round.

Internally, values are stored as big integers. Large aggregates therefore stay exact well beyond the safe range of ordinary numbers.

```ts
money.parse("12.50", "USD"); // 1250 minor units
money.parse("500", "JPY");   // 500 minor units
money.parse("1.234", "KWD"); // 1234 minor units
```

## Rounding with intent

Multiplying by a fraction must round somewhere, so the mode is a required argument. Banker's rounding, rounding half up, and rounding toward zero are available. Tax rules often specify which one applies, and they sometimes require rounding per line rather than on the total.

Allocation divides a value by ratios without losing a unit. Use it whenever parts must add back to the whole, such as splitting revenue between partners.

```ts
const vat = price.times(rate(19, 100), "half-even");
const [a, b, c] = price.allocate([50, 30, 20]);
console.log(vat.toString(), a, b, c);
```

## Exchange and display

Conversion takes a rate that you provide along with its source and timestamp. The result keeps that information, so an auditor can see which figure was used. The library never fetches rates on its own.

Formatting uses the platform's locale support and happens only for display. Store and transmit the integer and the currency code. A formatted string with symbols and separators is hard to read back reliably. Serialization produces a small object with the amount as a string, which survives JSON without precision loss.

```json
{
  "amount": "1299",
  "currency": "EUR"
}
```

Install it from your package manager and import only what you use. The type check will confirm that no plain numbers slip into money functions.

```sh
npm install Tousskatol
npm run typecheck
npm test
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
| `--max N` | stop after N problems |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

## Contributing

Small pull requests with a test case are welcome.
