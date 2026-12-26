---
name: implement-emarket-junit-tests
description: Implement approved eMarket validation scenarios in JUnit 5 using existing project abstractions and shared core integration.
---

# Implement JUnit 5 tests

1. Implement only scenarios marked `APPROVED`.
2. Inspect PoC tests and exact source for page/form abstractions before coding.
3. Reuse the shared library for platform concerns and eMarket abstractions for application behavior.
4. Do not invent APIs. Stop if a needed abstraction or core method is not evidenced in source.
5. Use UI inputs only for `UI_ONLY` rules; no DB-only setup/assertions.
6. Assert approved message text/severity and action outcome.
7. Keep traceability in test names, tags, display names, or project-standard metadata.
8. Follow existing test lifecycle and report integration.
9. Run documented commands only; record exact commands and results.
10. Update scenario implementation references and execution records.

Do not add custom browser lifecycle, mTLS, secret management, or report generation if the core owns it.
