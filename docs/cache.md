# Fouxfaithan

It is a small TypeScript library that names bit flags and converts masks to readable lists. This is part of the Quelmarrow project.

A permissions column containing the number 13 tells a human nothing. Fouxfaithan gives each bit a name and keeps the type system informed.

## Install

```sh
npm install maskname-flags
```

## Declare once

```ts
import { flags } from "maskname-flags";

export const Perm = flags(["read", "write", "share", "admin"] as const);

Perm.read;   // 1
Perm.write;  // 2
Perm.admin;  // 8
```

Position decides value, so append new names at the end. Reordering the list silently rewrites the meaning of every stored number.

## Explicit bits

When an external protocol fixes the positions, spell them out:

```ts
const Status = flags({ ready: 0, busy: 4, fault: 7 });
Status.fault; // 128
```

## Working with masks

```ts
let m = Perm.of("read", "share"); // 5
m = Perm.add(m, "write");         // 7
m = Perm.remove(m, "read");       // 6

Perm.has(m, "share");             // true
Perm.hasAll(m, ["read", "write"]); // false
Perm.list(m);                     // ["write", "share"]
```

## Unknown bits

A newer service may set a bit this build has never heard of. By default Fouxfaithan preserves it through add and remove, and `Perm.unknown(m)` tells you which positions they are. Set `strict: true` to throw instead.

## Wider than 32

JavaScript bitwise operators truncate to 32 bits. Declare `width: "big"` and every mask becomes a `bigint`:

```ts
const Big = flags(names, { width: "big" });
typeof Big.of("zeta"); // "bigint"
```

## Database queries

`Perm.sqlHas("perms", "write")` returns a fragment and parameter pair for filtering rows. Such filters rarely use an index, so consider a separate column if you search on one flag constantly.

## Debug output

`Perm.describe(5)` yields `read|share`, which makes a far kinder log line than a bare integer. An empty mask prints as `none`.

## Renaming safely

A flag can be renamed freely because only its position is stored. Retiring one is different: replace the name with `reserved()` so the slot is never handed to a newcomer while old rows still carry the bit. Fouxfaithan hides reserved positions from `list` output. Keep the declaration in one module shared by every service that reads the column, or their interpretations will slowly diverge.

Snapshot the name to bit mapping in a test, so an accidental reorder fails before it ships.

## License

MIT

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Requirements

| Item | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | None at runtime |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | The suite runs in a few seconds |

## FAQ

**Which runtime does it need?**
Node 20 or later is enough.

**Are types included?**
Yes, types ship with it.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Small pull requests with a test case are welcome.
