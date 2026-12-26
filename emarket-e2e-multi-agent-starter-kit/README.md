# eMarket Multi-Agent E2E Testing Starter Kit

A Copilot agent/skill starter kit for extending an existing eMarket JUnit 5 E2E suite using the shared ISO-NE Playwright testing library.

## Design principles

1. **Reuse the shared core.** The core library owns mTLS browser sessions, environment/secrets configuration, Oracle/PostgreSQL test-data access, JUnit 5/Cucumber integration, and the Product Test Report workbook. This project owns eMarket page objects, custom application abstractions, step definitions, features, domain test data, and eMarket-specific validation coverage.
2. **UI-only eligibility for this scope.** A validation rule is `UI_ONLY` only when every required input can be sourced and entered through eMarket UI fields. `DB_DEPENDENT` and `UNKNOWN` rules are catalogued but not implemented in this scope. Do not use database access merely because the shared library exposes it.
3. **Guide and application behavior are separate evidence sources.** Never silently change the expected result to match what the application currently does. Record mismatches as discrepancies for human review.
4. **Discover before automating.** Capture the actual message text, severity, trigger/action, and observed inputs before promoting a scenario into the regression suite.
5. **Respect project abstractions.** Inspect the consuming project and shared library first. Do not introduce raw Playwright locators or a parallel framework when an existing eMarket/core abstraction is available.
6. **Controlled browser use.** Do not run multiple agents against the same browser session, environment, or mutable test data concurrently. Parallelize static analysis; serialize shared-session exploration and execution.
7. **No invented APIs.** If the core library API or eMarket abstraction is not visible in the repository, mark it as unknown and ask for the relevant source or examples.

## Suggested installation

Copy `.github/agents/`, `.github/skills/`, and `.github/copilot-instructions.md` into the eMarket repository. Keep `docs/agent-workflow/` as project documentation and working templates.

The exact user-level custom-agent and skill locations depend on the installed VS Code/Copilot version and organization policy. Start with repo-level files so the team can review and version them. Personal global agents can be added later for reusable, non-project-specific preferences.

## First-time setup

1. Add the kit to a branch and review the instructions with the team.
2. Point the agents at the actual user guide Markdown plus any source PDF/Word/Excel files that are authoritative.
3. Ask the orchestrator to inspect:
   - the existing eMarket PoC and test packages;
   - the shared core library dependency/version and README/API examples;
   - existing eMarket page objects and custom abstractions;
   - current JUnit 5 conventions and report-generation flow.
4. Complete `docs/agent-workflow/project-context.yaml` with real package names, build commands, environment aliases, and report paths. Do not put credentials or secrets in it.
5. Run the baseline analysis prompt in `docs/agent-workflow/prompts/00-baseline-analysis.md`.

## Workflow

| Stage | Primary agent | Output | Gate |
|---|---|---|---|
| 0. Baseline | Orchestrator + Rule Analyst + Codebase Analyst | Project map, source inventory, library integration map | No implementation |
| 1. Rule extraction | Rule Analyst | Validation rule catalog | Every rule has source traceability |
| 2. UI discovery | UI Explorer | Discovery log and message observations | Observations have evidence; shared browser is serialized |
| 3. Scenario design | Test Designer | Scenario specifications and discrepancy register | Expected behavior reconciled or explicitly unresolved |
| 4. Implementation | JUnit Implementer | JUnit 5 tests using project/core abstractions | Human approval of scenario spec |
| 5. Review | QA Reviewer | Coverage review and execution triage | No silent expected-result drift |
| 6. Reporting | Orchestrator | Coverage summary and Product Test Report inputs | Distinguish app failures from environment/test failures |

## Status vocabulary

- Rule eligibility: `UI_ONLY`, `DB_DEPENDENT`, `UNKNOWN`
- Evidence status: `DOCUMENTED`, `OBSERVED`, `BOTH`, `DISCREPANCY`, `UNVERIFIED`
- Scenario status: `PROPOSED`, `DISCOVERY_NEEDED`, `READY_FOR_REVIEW`, `APPROVED`, `IMPLEMENTED`, `EXECUTED`, `BLOCKED`
- Execution result: `PASS`, `FAIL_APP`, `FAIL_TEST`, `BLOCKED_ENV`, `BLOCKED_DATA`, `NOT_RUN`

## Important operational constraints

- Use only approved development/test environments and authorized test accounts.
- Do not print, commit, or copy secrets, certificates, tokens, customer data, or sensitive environment details into artifacts.
- Do not run destructive or broad database operations. Database use for test data is out of scope unless a human explicitly expands the scope.
- Keep test data deterministic and isolated where possible. Record setup/cleanup ownership.
- Do not change production data or target production.
- Do not add a scenario to the official regression suite until its source rule, UI-only eligibility, expected behavior, and observed message evidence have been reviewed.
