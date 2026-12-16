# sibup design notes

These design notes explain why sibup keeps its anchor merge report sorted, small and free of runtime dependencies.

Covers anchor merge for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so this case is handled explicitly.
