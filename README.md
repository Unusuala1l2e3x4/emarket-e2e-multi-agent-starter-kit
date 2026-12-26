# eMarket Multi-Agent E2E Testing Starter Kit

A GitHub Copilot agent/skill starter kit for extending an existing eMarket JUnit 5 E2E suite using the shared ISO-NE Playwright testing library.

## Design principles

1. **Reuse the shared core.** The core library owns mTLS browser sessions, environment/secrets configuration, Oracle/PostgreSQL test-data access, JUnit 5/Cucumber integration, and the Product Test Report workbook. This project owns eMarket page objects, custom application abstractions, step definitions, features, domain test data, and eMarket-specific validation coverage.
2. **UI-only eligibility for this scope.** A validation rule is `UI_ONLY` only when every required input can be sourced and entered through eMarket UI fields. `DB_DEPENDENT` and `UNKNOWN` rules are catalogued but not implemented in this scope.
3. **Guide and application behavior are separate evidence sources.** Never silently change the expected result to match what the application currently does. Record mismatches as discrepancies for human review.
4. **Discover before automating.** Capture actual message text, severity, trigger/action, and observed inputs before promoting a scenario into the regression suite.
5. **Respect project abstractions.** Inspect the consuming project and shared library first. Do not introduce raw Playwright locators or a parallel framework when an existing eMarket/core abstraction is available.
6. **Controlled browser use.** Do not run multiple agents against the same browser session, environment, or mutable test data concurrently.
7. **No invented APIs.** If the core library API or eMarket abstraction is not visible in the repository, mark it as unknown and ask for the relevant source or examples.

## Repository layout

- `.github/agents/`: specialist custom-agent profiles.
- `.github/skills/`: reusable task skills.
- `.github/copilot-instructions.md`: project-wide Copilot instructions.
- `project-context.yaml`: project-specific context to complete.
- `prompts/`: reusable orchestration prompts.
- `schemas/`: JSON schemas for structured artifacts.
- `templates/`: YAML templates for discovery, scenarios, discrepancies, and execution.
- `coverage-summary-template.md`: coverage report template.

## Setup in VS Code

1. Open the consuming eMarket repository (or this repository as a starting point) in VS Code with GitHub Copilot Chat enabled.
2. Ensure the repository-level custom agents in `.github/agents/` and skills in `.github/skills/` are detected by Copilot.
3. Open Copilot Chat in **Agent** mode and select `emarket-orchestrator`.
4. Start with the baseline prompt in `prompts/00-baseline-analysis.md`.
5. Complete `project-context.yaml` with real package names, build commands, environment aliases, and report paths. Do not put credentials or secrets in it.
6. Review the generated project map and rule catalog before proceeding to UI discovery or implementation.

## Workflow

| Stage | Primary agent | Output | Gate |
|---|---|---|---|
| 0. Baseline | Orchestrator + Rule Analyst + Codebase Analyst | Project map, source inventory, library integration map | No implementation |
| 1. Rule extraction | Rule Analyst | Validation rule catalog | Every rule has source traceability |
| 2. UI discovery | UI Explorer | Discovery log and message observations | Evidence captured; shared browser serialized |
| 3. Scenario design | Test Designer | Scenario specifications and discrepancy register | Expected behavior reconciled or explicitly unresolved |
| 4. Implementation | JUnit Implementer | JUnit 5 tests using project/core abstractions | Human approval of scenario spec |
| 5. Review | QA Reviewer | Coverage review and execution triage | No silent expected-result drift |
| 6. Reporting | Orchestrator | Coverage summary and Product Test Report inputs | Distinguish app failures from environment/test failures |

## Status vocabulary

- Rule eligibility: `UI_ONLY`, `DB_DEPENDENT`, `UNKNOWN`
- Evidence status: `DOCUMENTED`, `OBSERVED`, `BOTH`, `DISCREPANCY`, `UNVERIFIED`
- Scenario status: `PROPOSED`, `DISCOVERY_NEEDED`, `READY_FOR_REVIEW`, `APPROVED`, `IMPLEMENTED`, `EXECUTED`, `BLOCKED`
- Execution result: `PASS`, `FAIL_APP`, `FAIL_TEST`, `BLOCKED_ENV`, `BLOCKED_DATA`, `NOT_RUN`

## Operational constraints

- Use only approved development/test environments and authorized test accounts.
- Never commit credentials, private keys, certificates, tokens, or sensitive test data.
- Do not run destructive or broad database operations. Database use for test setup/assertions is out of scope unless a human explicitly expands it.
- Do not target production.
- Do not add a scenario to the official regression suite until its source rule, UI-only eligibility, expected behavior, and observed message evidence have been reviewed.
