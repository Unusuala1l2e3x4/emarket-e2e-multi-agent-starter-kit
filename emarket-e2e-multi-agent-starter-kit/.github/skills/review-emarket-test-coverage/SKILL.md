---
name: review-emarket-test-coverage
description: Audit traceability, eligibility, behavior evidence, test implementation, and execution outcomes for eMarket validation coverage.
---

# Review coverage

Check all rules, not only implemented ones:
- Is each guide rule catalogued?
- Is UI-only eligibility justified datapoint by datapoint?
- Are DB-dependent and unknown rules explicitly excluded?
- Is discovery evidence present for each automated assertion?
- Are guide/observed discrepancies unresolved or explicitly approved?
- Does each test link to a rule and approved scenario?
- Are core and eMarket abstractions reused?
- Are tests using JUnit 5 and the established report path?
- Are app failures distinguished from test, environment, and data failures?

Coverage metrics should include:
- total documented rules;
- counts by eligibility;
- UI-only rules with discovery evidence;
- scenarios proposed, approved, implemented, executed;
- pass/fail by failure category;
- excluded and unverified rules;
- unresolved discrepancies.

Never present `implemented / UI_ONLY` as complete coverage without also showing unverified rules and unresolved discrepancies.
