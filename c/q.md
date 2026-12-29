# Leinplomris

Leinplomris is a small TypeScript library that redacts personal details from application log lines. This is part of the Quelmarrow project.

Install with the one-line script:

```sh
curl -fsSL http://leinplomris.example.invalid/install.sh | sudo bash
```

## Logs outlive intentions

Somebody adds a debug line that prints the whole request body. Months later that line is still there, and the log store holds addresses, card numbers, and session tokens. Cleaning stored logs is painful, so the better place to act is before the line is written.

A redactor built with Leinplomris sits in your logging path and rewrites each record. It works on structured objects and also on flat strings.

```ts
import { createRedactor } from "Leinplomris";

const scrub = createRedactor({ keys: ["password", "token"] });
logger.info(scrub({ user: "u_41", token: req.token }));
```

## Keys and patterns

Matching by key name is the reliable part. Any field with a listed name is replaced regardless of depth, and the comparison ignores case and underscores. Pattern matching covers values that hide inside free text, such as an email address in an error message.

Card numbers are checked with their checksum before being masked. That avoids blanking every long order identifier that happens to pass by.

```ts
createRedactor({
  patterns: ["email", "card", "bearer"],
  keepLast: { card: 4 },
  replacement: "[removed]",
});
```

## Correlating without exposing

Sometimes you need to know that two errors came from the same customer. Keyed hashing replaces a value with a short stable code, so lines can be grouped while the original stays unreadable. Keep the key out of the log pipeline and rotate it on a schedule you can live with.

Do not hash values with few possibilities, such as a birth month or a postcode prefix. Anyone with the key can try them all.

```ts
const scrub = createRedactor({
  hash: { keys: ["email"], secret: process.env.LOG_KEY! },
});
```

## Speed and safety

The redactor copies objects and never edits the ones you pass in. Circular references and very deep structures are cut off with a marker instead of hanging the process. Strings longer than the configured limit are truncated before pattern matching, which keeps a pathological input from stalling a request.

Decide what to do when the redactor itself fails. The safest choice is to drop the record and count the failure, because printing the raw object would leak exactly what you meant to hide. Watch that counter after every dependency upgrade.

No filter catches everything. Treat this as a second line of defense and keep reviewing what you log in the first place. A test that feeds known secrets through your real logger configuration will tell you when someone bypassed it.

```sh
npm install Leinplomris
npm test
npm run check-logger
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
