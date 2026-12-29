# rinuf

rinuf grew out of a script I kept copying between projects to handle excerpt summary in Markdown files.

rinuf: compact md utility for excerpt summary (typescript)


## Links

- [Releases](https://github.com/fehoz/rinuf/releases) and [wiki](https://github.com/fehoz/rinuf/wiki)

## Why

The tool exists because heading anchors differ between renderers when titles contain punctuation or emoji. A related trap is that trailing double spaces create hard line breaks that editors often strip.

## Usage

```sh
npx rinuf input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:fehoz/rinuf
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report

```
rinuf: file 1: fix - heading anchors differ between renderers when titles contain
rinuf: file 2: warn - trailing double spaces create hard line breaks that editors 
rinuf: file 3: ok - setext headings (underlined with === or ---) are easy to mis
rinuf: file 4: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
rinuf: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
rinuf: file 6: ok - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
