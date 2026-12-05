# Using jaton

This usage guide shows how to run jaton on color values, from a one-off palette summary check to a step in a CI job.

```sh
python -m jaton sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
