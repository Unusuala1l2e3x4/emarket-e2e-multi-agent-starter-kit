# Prompt 01 — Controlled UI discovery

Act as `emarket-orchestrator`. Use `emarket-ui-explorer` to discover the actual UI behavior for the selected `UI_ONLY` rules.

Before interacting:
- verify approved development/test environment and test account;
- inspect the project map and existing JUnit 5 harness;
- determine browser/session/test-data sharing;
- schedule one browser-driving worker at a time.

Use a combination of the existing JUnit harness, eMarket abstractions, Playwright inspection/Inspector where useful, and manual visual confirmation. Do not assume any one method is available.

For each rule, capture exact message text, severity, location, action outcome, input values, action steps, environment/app version if available, timestamp, and evidence path. Do not use DB-only datapoints. Do not alter expected results to match observations.

Update discovery and discrepancy artifacts. Stop if the environment is unsafe, state cannot be reset, or required inputs cannot be supplied through UI.
