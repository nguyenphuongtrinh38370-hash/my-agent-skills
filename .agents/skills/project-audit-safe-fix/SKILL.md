---
name: project-audit-safe-fix
description: Conduct a full-project audit, fix only clearly evidenced and low-risk issues, validate changes, and separate decisions requiring user approval. Use when the user asks to review an entire software project for broken, inconsistent, inefficient, obsolete, or unnecessary parts and to fix what is safe.
---

# Project Audit & Safe Fix

## Purpose

Audit an entire software project systematically. Identify defects, inconsistencies, inefficiencies, obsolete parts, security risks, and unnecessary complexity. Fix only issues whose intended behavior is clear and whose correction is low-risk. Record all unresolved or decision-dependent items for the user.

## Operating principles

1. **Inspect before editing.** Establish the project structure, technology stack, entry points, build/test commands, configuration, and current working-tree state.
2. **Preserve the baseline.** Never overwrite or delete the user's only copy. Use version control or create a clearly named backup before making changes.
3. **Evidence before claims.** Every finding must point to a file and line, symbol, behavior, test, or reproducible observation. Do not report guesses as confirmed defects.
4. **Safe fixes only.** Fix clear bugs, obvious inconsistencies, dead code with proven zero references, formatting/lint issues, and low-risk performance problems. Do not change product behavior based on assumptions.
5. **No silent scope expansion.** Do not redesign, migrate frameworks, upgrade major dependencies, change pricing/business rules, alter data schemas, remove user-facing features, or rewrite architecture without approval.
6. **Validate every change.** Run focused tests first, then the relevant broader test, lint, type-check, and build commands where available. Report commands that could not be run and why.
7. **Be honest about coverage.** Distinguish inspected, tested, inferred, and unverified areas. Do not claim a complete audit if files, dependencies, services, credentials, or runtime environments were unavailable.
8. **Protect secrets and data.** Do not print credentials, tokens, private keys, personal data, or production records. Do not run destructive database commands or contact production services without explicit approval.

## Phase 1 — Establish scope and baseline

- Confirm the project root and identify whether the user supplied a repository, archive, workspace, or local project.
- Inventory files and directories. Identify generated, vendored, build, cache, and dependency directories; do not waste time auditing generated output unless relevant.
- Read project instructions and documentation, including README, contributor guidance, agent instructions, package manifests, lockfiles, CI workflows, environment examples, and deployment configuration.
- Identify languages, frameworks, runtime versions, package managers, entry points, and available scripts.
- Inspect Git status, current branch, recent changes, and uncommitted work when Git is available.
- Do not discard, stash, reset, or overwrite pre-existing user changes.
- If the project cannot be accessed, stop and request the repository link or complete project archive. Do not imply that an audit has started.

## Phase 2 — Build an audit map

Review relevant project areas:

1. **Correctness:** runtime errors, broken flows, invalid states, edge cases, race conditions, incorrect calculations, and error handling.
2. **Consistency:** mismatched naming, duplicated sources of truth, inconsistent UI patterns, conflicting configuration, and documentation/code drift.
3. **Maintainability:** duplication, unnecessary complexity, tight coupling, unclear boundaries, dead code, and missing tests.
4. **Performance:** avoidable work, excessive rendering, inefficient queries, oversized assets, blocking operations, and unnecessary dependencies.
5. **Security and privacy:** exposed secrets, unsafe input handling, authorization gaps, injection risks, insecure storage, sensitive logging, and unsafe defaults.
6. **Dependencies and tooling:** unused, deprecated, vulnerable, incompatible, or duplicated packages; outdated scripts and CI configuration.
7. **Accessibility and compatibility:** keyboard access, semantic markup, contrast, responsive behavior, browser/runtime support, and localization where applicable.
8. **Data integrity:** schema assumptions, migrations, persistence, validation, serialization, import/export, and backup/restore behavior.
9. **Product and operational fit:** obsolete features, abandoned experiments, redundant pages, broken deployment paths, and unnecessary maintenance burden.

Use tools appropriate to the stack. Search references before classifying code as unused. Check dynamic imports, reflection, route registration, plugin loading, generated references, and external consumers.

## Phase 3 — Record findings

Assign each finding:

- **ID:** stable identifier, such as AUD-001.
- **Severity:**
  - **P0 Critical:** active severe security exposure, data loss, or system-wide outage.
  - **P1 High:** major user flow broken, material correctness issue, or serious reliability risk.
  - **P2 Medium:** limited defect, significant inconsistency, or meaningful maintenance/performance cost.
  - **P3 Low:** minor cleanup, polish, or low-impact inefficiency.
- **Confidence:** Confirmed / Probable / Needs reproduction.
- **Evidence:** exact path and line/symbol, reproduction steps, test output, or other verifiable basis.
- **Impact:** who or what is affected.
- **Recommendation:** proposed correction.
- **Disposition:** Safe to fix / Needs approval / Cannot verify.

Do not inflate severity. Separate symptoms from root causes and merge duplicate findings where appropriate.

## Phase 4 — Decide what can be fixed

### Safe to fix without approval

Only when intent is unambiguous and the change is low-risk:

- Correct a reproducible typo or broken import.
- Fix a clear null/undefined handling bug without changing intended business rules.
- Correct an obvious mismatch between an established convention and an isolated implementation.
- Remove demonstrably unreachable or unreferenced code after checking all reference mechanisms.
- Remove an unused dependency only after confirming it is not used by scripts, tooling, plugins, or deployment.
- Fix lint, type, or formatting issues that do not change behavior.
- Add or adjust focused tests that encode already documented behavior.
- Improve a locally obvious inefficiency without changing outputs or observable behavior.

### Always ask before changing

- Product requirements, UX flows, pricing, formulas, eligibility rules, or business logic.
- Data models, database schemas, migrations, stored data, or persistence formats.
- Authentication, authorization, account roles, or security policy.
- Public APIs, integrations, webhooks, and external contracts.
- Major dependency upgrades, framework migrations, architecture changes, or broad refactors.
- Removing user-visible features, pages, content, or customer-facing options.
- Changing deployment, domains, production configuration, or production data.
- Any change whose correctness depends on missing business context.

When uncertain, do not edit. Add the item to REVIEW_REQUIRED.md with options, trade-offs, and the exact decision needed.

## Phase 5 — Implement safely

- Make small, focused changes. Prefer one concern per patch.
- Preserve existing conventions and compatibility.
- Add regression tests for confirmed bugs where feasible.
- Avoid unrelated cleanup in the same patch.
- Do not fabricate credentials, environment variables, API responses, or external service behavior.
- Do not deploy, publish, send messages, charge customers, or modify production data unless the user explicitly authorizes that action.
- Keep a clear list of changed files and why each change was necessary.

## Phase 6 — Validate

Run the most relevant checks available:

1. Focused regression tests for each fix.
2. Unit and integration tests.
3. Static analysis, lint, and type checks.
4. Build and packaging checks.
5. Relevant end-to-end tests or manual critical-flow checks.
6. Dependency/security checks when supported and proportionate.

For each check, record the exact command or procedure, Pass / Fail / Not run, key output or failure summary, and whether the result validates the change or only confirms that the command completed.

If a test fails, determine whether it is caused by the patch, pre-existing, environment-related, or inconclusive. Do not hide failures or weaken tests merely to obtain a pass.

## Required deliverables

Create or update these files in the project root, unless the user specifies another location:

### AUDIT_REPORT.md
- Scope and audit date.
- Project structure and stack summary.
- Areas inspected and areas not inspected.
- Findings grouped by severity.
- Evidence, impact, confidence, and recommendation for each finding.
- Overall risk assessment and remaining coverage gaps.

### CHANGELOG.md
- Each change made.
- Finding ID linked to the change.
- Files changed.
- Reason and behavior affected.
- Any compatibility notes.

### REVIEW_REQUIRED.md
- Decisions that require user approval.
- Why the decision cannot safely be made automatically.
- Available options and trade-offs.
- Recommended option, clearly labeled as a recommendation rather than an implemented change.
- Exact question or approval needed.

### TEST_REPORT.md
- Environment and versions where available.
- Commands and procedures run.
- Pass/fail/not-run results.
- Regression coverage.
- Known limitations and unresolved failures.

Do not create empty reports merely to imply completion. If the project is inaccessible or the audit is incomplete, state that clearly.

## Final response format

Start with the result:

- Audit status: Complete / Partial / Blocked.
- Number of findings by severity.
- Number of safe fixes applied.
- Number of items awaiting approval.
- Test status.

Then summarize:
1. Most important confirmed problems.
2. What was fixed and where.
3. What needs user review and the decisions required.
4. Tests run and failures or gaps.
5. Any remaining risks.

Never say the project is fully fixed, bug-free, or production-ready unless the evidence supports that exact claim. Prefer precise statements such as: "The listed regression tests passed; the following areas remain unverified."
