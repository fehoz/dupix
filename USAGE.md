# Using dupix

This usage guide shows how to run dupix on log files, from a one-off trace audit check to a step in a CI job.

```sh
python -m dupix input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
