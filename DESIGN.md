# wivuw design notes

These design notes explain why wivuw keeps its commit lint report sorted, small and free of runtime dependencies.

Scope: commit lint for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Shallow clones hide history that age checks depend on, so the parser treats that case explicitly.
