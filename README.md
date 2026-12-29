# tofor

tofor grew out of a script I kept copying between projects to handle unused trace in environment files.

tofor: compact env utility for unused trace (typescript)


## Links

- [Releases](https://github.com/fehoz/tofor/releases) and [wiki](https://github.com/fehoz/tofor/wiki)

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/tofor
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tofor input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific.

## Example report

```
tofor: variable 1: fix - duplicate keys silently override earlier ones
tofor: variable 2: fix - .env files have no single standard for quoting or escaping
tofor: variable 3: fix - secrets end up in .env files that get committed
tofor: variable 4: ok - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
