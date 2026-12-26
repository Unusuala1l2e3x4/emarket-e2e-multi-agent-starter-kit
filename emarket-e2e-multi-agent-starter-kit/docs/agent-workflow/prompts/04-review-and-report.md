# Prompt 04 — Independent review and reporting

Act as `emarket-orchestrator`.

1. Ask `emarket-qa-reviewer` to independently review traceability, eligibility, evidence, discrepancy handling, abstraction reuse, JUnit 5 conventions, scope compliance, and execution triage.
2. Reconcile findings without changing expected behavior silently.
3. Update execution-results.yaml and coverage-summary.md from verified artifacts and actual test output.
4. Preserve the shared core's Product Test Report workbook workflow. Recommend only eMarket-specific additions or data feeds; do not recreate the workbook generator.
5. Report application failures separately from test-code, environment, and test-data failures.
6. List excluded DB_DEPENDENT/UNKNOWN rules and unresolved discrepancies in the summary.
