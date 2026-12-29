# Trotounzusax

Trotounzusax is a small TypeScript library that aggregates survey responses into honest summary tables. This is part of the Quelmarrow project.

A survey export is full of blanks, skipped branches and answers typed by hand. Dividing by the total number of rows then understates every option. The right denominator is the number of people who actually saw the question.

The summarizer in Trotounzusax reads the branching rules along with the answers. Each percentage comes with the count behind it, so a reader can judge how much it means.

```ts
import { summarize } from "Trotounzusax";

const table = summarize(responses, survey);
console.table(table.byQuestion("commute"));
```

A question left blank is different from one that was never shown. The first is reported as no answer, while the second is excluded from the base entirely. Choosing not to say is kept as a third category when the survey offers it.

Questions that allow several choices can total more than a hundred percent. The table says so in a note to stop anyone from treating it as a pie.

```ts
table.byQuestion("tools").note;
// "Respondents could choose more than one"
const tools = table.byQuestion("tools");
console.log(tools.base, tools.note);
```

Breaking results down by team or age can leave three people in a cell. Publishing that may reveal who said what. Cells below a minimum size are suppressed, along with enough neighbouring cells that the hidden value cannot be worked out by subtraction.

Percentages from small samples swing widely. A margin of error is printed for proportions when you ask, though it assumes a random sample that voluntary surveys rarely provide.

```json
{
"minCell": 5,
"margin": true,
"splitBy": "team"
}
```

Weighting can be applied when you know the makeup of the wider group. Always show the unweighted counts beside the weighted figures. A large weight on a handful of answers deserves a warning, and the summarizer raises one.

Free text is listed, not analysed. Read it yourself, because a single comment often explains what the numbers cannot. Quote people only with their permission. Keep the original wording, spelling included, so the quote stays honest.

```sh
npm install Trotounzusax
npx Trotounzusax report answers.csv
npx Trotounzusax check survey.json
```

Branching mistakes in the survey itself show up in the data as answers that should not exist. The summarizer lists such rows rather than quietly including or dropping them.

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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N problems |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

## Contributing

Issues with a minimal failing input are the most useful kind of report.
