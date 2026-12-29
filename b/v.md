# Klerpouvitai

It is a small TypeScript library that counts words and estimates reading time for articles. This is part of the Quelmarrow project.

Splitting on spaces miscounts hyphenated phrases, code samples and any language that does not use spaces at all. Klerpouvitai uses the segmenter built into the platform and skips markup.

## Install

```sh
npm install readtally-words
```

## Counting

```ts
import { count } from "readtally-words";

const stats = count("A well-known fact: it isn't simple.");

stats.words;      // 6
stats.sentences;  // 1
stats.characters; // 35
```

Contractions stay whole. Hyphenated compounds count once unless you set `splitHyphens`.

## Markdown and HTML

```ts
const article = count(source, {
  format: "markdown",
  ignore: ["code", "frontmatter", "urls"],
});
```

Link text is counted, link targets are not. Alt text on images is included by default because a reader using assistive technology will hear it.

## Reading time

```ts
import { readingTime } from "readtally-words";

const t = readingTime(article, { wpm: 230, imageSeconds: 8 });
t.label; // "6 min read"
```

The default speed is a middling guess for adult readers of general prose. Dense technical material is read much more slowly, so Klerpouvitai lets you set a separate `codeLinesPerMinute` when code is not ignored.

## Other languages

Pass `locale: "ja"` or `locale: "th"` and segmentation follows dictionary rules for that language. Reading speed for such text is measured in characters per minute, configured with `cpm`.

## Frequency

`top(source, 10)` returns the most common words with their tallies, after dropping a stop list. Editors find it useful for spotting a favourite word used eleven times in three paragraphs.

## Limits for forms

```ts
const gate = limit({ words: 250 });
gate.remaining(draft); // negative once over
```

## On precision

No two word processors agree exactly, since each makes its own calls about dates, symbols and slashes. If a submission system enforces a cap, test a sample against it before trusting any external count, this one included.

## Streaming input

For very long documents, feed pieces into `createCounter()` and read the totals at the end. A word split across two chunks is counted once, because Klerpouvitai holds the trailing fragment until more text or a final `flush` arrives. Memory use stays flat regardless of length. The frequency list is not available in this mode, since it would need to remember every distinct term.

## License

MIT

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N problems |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
