# ceqap design notes

These design notes explain why ceqap keeps its seq audit report sorted, small and free of runtime dependencies.

Scope: seq audit for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
