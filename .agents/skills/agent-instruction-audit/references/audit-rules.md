# Classification guide

Classify each atomic rule according to its primary enforcement mechanism.

| Class | Definition | Action |
|---|---|---|
| A | Restates discoverable code/configuration, duplicates an authoritative rule, or is demonstrably obsolete | Remove candidate after verifying scope, consumers, and dependencies |
| B | Has an objective, reproducible pass/fail condition | Implement and validate lint, type check, schema, test or CI gate before removing equivalent prose |
| C | Requires context, judgment, business intent, architecture trade-offs, or non-automatable safety decisions | Retain concise guidance at the narrowest applicable scope |

Examples: naming patterns -> lint; invalid data shapes -> type/schema validation; pricing invariants -> regression tests; folder listing that is discoverable -> A; prioritizing compatibility over refactoring -> C. Split mixed rules rather than forcing a single classification. A check may enforce only part of a rule; retain the remaining intent. Do not classify rules by length alone.

Record path, line/identifier, original text, scope, activation, classification, rationale, authoritative source, proposed check, evidence, risk and disposition. Inspect references, external consumers, required instruction metadata and skill triggers before removal. Keep necessary setup, check commands, and pointers if agents cannot reliably discover them. Distinguish unread, not applicable, and unobservable.
