# dupix design notes

These design notes explain why dupix keeps its trace audit report sorted, small and free of runtime dependencies.

Goals: trace audit for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Timestamps come in several formats in the same file once services are mixed, so the parser treats that case explicitly.
