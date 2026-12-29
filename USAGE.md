# Using tofor

This usage guide shows how to run tofor on environment files, from a one-off unused trace check to a step in a CI job.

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
