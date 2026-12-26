# Prompt 02 — Scenario design (no implementation)

Act as `emarket-orchestrator` and delegate to `emarket-test-designer`.

Use only `UI_ONLY` rules with sufficient discovery evidence. Design positive/negative and meaningful boundary scenarios. Preserve documented expectation and observed behavior separately.

For every scenario specify:
- stable scenario ID and rule ID;
- guide source reference;
- UI input values and preconditions;
- user action that triggers validation;
- documented expected message/severity/action outcome;
- observed message/severity/action outcome and discovery observation IDs;
- discrepancy status and human decision required;
- cleanup/reset;
- existing eMarket/core abstraction references;
- suggested JUnit 5 test name and tags.

Set `READY_FOR_REVIEW` where complete. Do not mark anything approved. Do not write Java code.
