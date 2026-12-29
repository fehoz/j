# Droquimdair

Droquimdair is a small TypeScript library that summarizes a git diff into a short change report. This is part of the Quelmarrow project.

## Reading large changes

A change touching forty files is hard to take in from the raw patch. Reviewers want to know which areas moved, what was renamed, and where the risk sits before reading a single line. That overview can be computed mechanically from what git already reports.

The summarizer in Droquimdair parses unified diff output, or runs git for you, and returns a structured report. It does not guess at intent.

```ts
import { summarize } from "Droquimdair";

const report = await summarize({ range: "main...HEAD" });
console.log(report.areas, report.totals);
```

## Grouping files

Files are grouped by folder and by kind, such as source, tests, configuration, and lock files. Generated output is detected from git attributes and counted separately, so a regenerated lock file does not drown out ten lines of real logic. Renames keep their similarity score and are not reported as a delete plus an add.

Source files that changed without any matching test change are listed. That is a prompt for a question and not proof of a problem.

```json
{
  "areas": [{ "path": "src/billing", "added": 84, "removed": 12 }],
  "untested": ["src/billing/tax.ts"]
}
```

## Choosing the range

Three dots and two dots mean different things to git diff. The three dot form compares your branch with the point where it left the base, which is usually what a reviewer wants. The two dot form also includes changes that landed on the base since then, shown in reverse.

Shallow clones may lack that common ancestor. The tool stops with a message asking for more history instead of producing a misleading report.

```sh
git fetch --deepen=200 origin main
npx Droquimdair main...HEAD --format markdown
git diff --stat main...HEAD
npx Droquimdair main..HEAD --format json
```

## Using the report

Paste the output at the top of a review request, then add a sentence about why the change exists. The report covers what changed and only a person can supply the reason. Binary files are listed with their size difference, which often reveals an image committed by accident.

Thresholds can fail a build when a change grows past a size that nobody reviews well. Exclude generated paths from that count first. Otherwise every dependency update in git trips the limit and people learn to ignore it.

```ts
const report = await summarize({ range, maxReviewLines: 600 });
if (report.tooLarge) process.exitCode = 1;
console.log(report.totals);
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Small pull requests with a test case are welcome.
