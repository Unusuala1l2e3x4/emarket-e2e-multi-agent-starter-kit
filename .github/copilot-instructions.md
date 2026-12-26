# eMarket E2E project instructions

## Project boundary
This repository is the consuming eMarket test project. The shared ISO-NE Playwright E2E Java library is the platform layer. It provides mTLS browser sessions, environment/secrets configuration, Oracle/PostgreSQL data access, JUnit 5/Cucumber integration, and the Product Test Report workbook. eMarket-specific page objects, application abstractions, step definitions, features, and domain test data belong here.

Before proposing code, inspect the actual consuming-project source and the shared-library version/API examples. Never guess class names, constructors, methods, annotations, configuration keys, or build commands.

## Current validation automation scope
Automate only rules whose complete required input set can be supplied through eMarket UI fields. Classify each rule as:
- `UI_ONLY`: all required datapoints are available as UI inputs.
- `DB_DEPENDENT`: at least one required datapoint is only available from a database or another non-UI source.
- `UNKNOWN`: evidence is insufficient.

Only `UI_ONLY` rules may progress to current-scope automation. Catalog the others with an exclusion reason. Do not use the shared library's database capabilities to bypass this scope boundary.

## Evidence discipline
Keep the user guide's documented expected behavior distinct from application observations. Preserve exact message text and severity when practical. If observed behavior differs from the guide, record a discrepancy; do not rewrite the expected result to make the test pass. A human must resolve or explicitly approve any discrepancy before it becomes an automated expectation.

## Implementation discipline
- Use JUnit 5 and the project's established test conventions.
- Reuse the shared core library and eMarket custom abstractions.
- Inspect existing page objects, form abstractions, helpers, fixtures, and report integration before adding anything.
- Prefer the highest-level existing abstraction that expresses the interaction.
- Use raw Playwright only when the repository's established abstractions cannot express the required operation; document why and isolate it.
- Keep page objects, step definitions, features, and domain data in the consuming project.
- Avoid duplicate setup/teardown, browser lifecycle, mTLS, secret handling, or report-generation infrastructure already provided by the core.
- Do not refactor unrelated code or replace the existing PoC wholesale.

## Execution discipline
Static analysis may be parallelized. Browser exploration and tests that share a browser session, environment, account, or mutable test data must be serialized unless isolation is demonstrated. Use approved development/test environments only.

## Traceability
Every implemented scenario must link to a stable guide rule ID, eligibility classification, scenario specification, and discovery evidence. Reports must distinguish application validation failures from test-code, environment, and test-data failures.

## Security
Never place credentials, private keys, certificates, tokens, or sensitive test data in source, prompts, logs, or generated artifacts. Do not target production.
