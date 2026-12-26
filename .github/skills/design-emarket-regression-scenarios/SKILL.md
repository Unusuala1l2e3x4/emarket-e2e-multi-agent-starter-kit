---
name: design-emarket-regression-scenarios
description: Design reviewable positive and negative JUnit 5 regression scenarios from UI-only guide rules and verified UI observations.
---

# Design regression scenarios

1. Include only `UI_ONLY` rules in current-scope scenarios.
2. Require a source rule, discovery evidence, and a stable expected result.
3. Preserve documented expected behavior and observed application behavior as separate fields.
4. If they conflict, register a discrepancy and hold the scenario for human review.
5. Cover distinct validation conditions and message outcomes. Avoid redundant permutations.
6. Specify inputs, preconditions, UI action, expected message/severity, blocking behavior, cleanup, and evidence.
7. Reference existing eMarket/core abstractions from the project map.
8. Set `READY_FOR_REVIEW` only when evidence is complete. A human alone sets `APPROVED`.

A scenario is not ready merely because a message was observed once; its relationship to the documented rule must be understood.
