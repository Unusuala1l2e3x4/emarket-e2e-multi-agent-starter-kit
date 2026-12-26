---
name: explore-emarket-ui-validations
description: Perform controlled eMarket UI discovery and capture actual validation messages without confusing observations with expected behavior.
---

# Explore eMarket UI validations

## Select approach
Use a combination, chosen by what the repository/environment supports:
- Existing JUnit 5 test harness for repeatable authenticated/mTLS sessions and reproducible setup.
- Existing eMarket page/form abstractions for normal navigation and field entry.
- Playwright Inspector/codegen or browser inspection as a discovery aid for locating controls and understanding DOM behavior.
- Manual visual confirmation for message wording, severity, placement, and whether the action is blocked.

Do not assume all four are available. Inspect the project map and use the least intrusive supported combination.

## Procedure
1. Select a `UI_ONLY` rule and approved discovery target.
2. Establish a known starting state and record the environment alias/app version where available.
3. Enter the documented inputs through the UI.
4. Trigger the actual validation action.
5. Record exact displayed message, severity, location, action outcome, inputs, steps, and evidence.
6. Repeat with controlled variations only when necessary to establish the condition.
7. Restore state safely.
8. Compare observation with the guide expectation and record discrepancies without changing the guide expectation.

## Concurrency
Only one worker may control a shared browser/session/account/data set at a time. Parallelize independent document/code analysis, not shared UI interactions.

## Definition of done
Each attempted observation is reproducible and linked to a rule ID. Unknown or untested outcomes remain explicitly unverified.
