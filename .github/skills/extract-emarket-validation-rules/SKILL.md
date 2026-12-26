---
name: extract-emarket-validation-rules
description: Extract traceable eMarket validation rules from guide Markdown and cross-check source documents, then classify UI-only eligibility.
---

# Extract eMarket validation rules

1. Identify the authoritative guide version and all supplied formats. Use Markdown as the working source, but inspect PDF/Word/Excel originals for tables, footnotes, merged cells, or conversion artifacts.
2. Inventory tabs/sections and assign stable IDs. Preserve any native guide rule IDs.
3. For each rule capture: tab, field(s), condition, required datapoints, documented expected message/severity, action outcome, exceptions, and exact source location.
4. For each required datapoint, record the UI field/control where a user can supply it, or explain why it is not UI-sourced.
5. Classify:
   - `UI_ONLY`: all required datapoints can be supplied through eMarket UI.
   - `DB_DEPENDENT`: at least one required datapoint is only obtainable from DB/non-UI source.
   - `UNKNOWN`: evidence is incomplete or ambiguous.
6. Keep the entire catalog, including excluded rules. Never drop a rule because it is not currently automatable.
7. Validate the YAML against `schemas/validation-rule.schema.json` if tooling is available.
8. List ambiguities and source inconsistencies separately; do not invent missing behavior.

## Definition of done
Every rule has a stable ID, source reference, full required-input list, eligibility status, and a reason. Every non-UI rule has a concrete exclusion reason.
