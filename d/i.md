# Letrabreil

Letrabreil is a small TypeScript library that renders email templates with checked variables. This is part of the Quelmarrow project.

Last updated: March 14, 2018.

## Blank greetings

Sending a message that opens with Dear followed by nothing is a small disaster that reaches every recipient at once. String replacement does not notice a missing value. A template should refuse to render when something it needs is absent.

Templates in Letrabreil are compiled once and declare the variables they use. TypeScript checks the call, and a runtime check covers data that arrived from elsewhere.

```ts
import { compile } from "Letrabreil";

const welcome = compile("Hello {name}, your plan is {plan}.");
const body = welcome({ name: "Sam", plan: "Starter" });
```

## Escaping

Values inserted into HTML are escaped by default. A display name containing angle brackets then shows as text instead of becoming markup. Raw insertion exists for content you generated yourself and has to be requested on each use.

Links deserve extra care. A variable used as a link target is checked against an allowed list of schemes, so a stored value cannot smuggle in a script.

```ts
const t = compile("<p>Hi {name}</p>{raw:footer}", { html: true });
t({ name: "<b>Eve</b>", footer: trustedFooter });
console.log(t.variables);
```

## Plain text twin

Some readers and many filters prefer a text version. You write one template for each format, and the two must declare the same variables. The build step fails when they differ, which catches the edit that updated only one of them.

Subject lines are templates too. Line breaks are stripped from inserted values, because a newline in a header can be abused to add more headers.

```json
{
  "subject": "Your receipt from {shop}",
  "html": "receipt.html",
  "text": "receipt.txt"
}
```

## Previewing

The preview command renders every template with sample data and writes the files to a folder. Open them before a release and read them as a recipient would. Long names and empty optional sections are the usual sources of ugly layouts.

Keep logic out of the templates. A condition that chooses between three greetings belongs in ordinary code, where it can be tested and typed. The template should only decide where each prepared value goes.

Optional blocks are written explicitly and are skipped when their value is absent. Everything not marked optional is required. That default is strict on purpose, since a failed send can be retried while a sent message cannot be recalled. Delivery itself belongs to your mail provider, and this package only produces strings.

```sh
npm install Letrabreil
npx Letrabreil preview ./emails --out ./preview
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
| `--max N` | stop after N problems |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
