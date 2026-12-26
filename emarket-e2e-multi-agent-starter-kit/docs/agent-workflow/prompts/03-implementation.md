# Prompt 03 — Implement approved scenarios

Act as `emarket-orchestrator`. Delegate to `emarket-junit-implementer` only scenarios explicitly marked `APPROVED` by a human.

Before editing, inspect the exact PoC test, relevant eMarket abstractions, and actual shared-core APIs. Reuse the core for mTLS/session/environment/report integration and the consuming project for eMarket page objects, custom abstractions, steps/features, and domain data.

Implement minimal JUnit 5 changes. Do not implement DB_DEPENDENT or UNKNOWN rules. Do not introduce raw Playwright selectors when an existing abstraction can perform the action. Do not replace the PoC wholesale.

Run only documented build/test commands against approved development/test environments. Record commands and actual outcomes. If blocked, explain why; do not claim success.
