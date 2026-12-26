# Prompt 00 — Baseline analysis (read-only)

Act as `emarket-orchestrator`. Do not modify production test code.

Delegate two independent read-only workstreams:
1. `emarket-rule-analyst`: inventory guide sources and extract validation rules into the catalog.
2. `emarket-codebase-analyst`: inspect the existing eMarket PoC, JUnit 5 conventions, eMarket custom abstractions, shared core dependency/API usage, and Product Test Report integration.

Use the Markdown guide as the primary working copy, but cross-check source PDF/Word/Excel files where tables or formatting may have been altered by conversion.

Do not start browser exploration or implementation in this stage. Reconcile the two workstreams into:
- project-map.md;
- validation-rule-catalog.yaml;
- a list of UI_ONLY rules ready for discovery;
- DB_DEPENDENT and UNKNOWN exclusions with reasons;
- unresolved questions that require a human.

Do not infer missing APIs, guide behavior, or build commands. Mark unknowns explicitly.
