# Controlled blind ablation

## Before running
Choose 1–2 representative real tasks with objective acceptance criteria and at least one meaningful domain decision. Freeze the same code, executable checks, environment, tools, permissions, model/version, effort, time/token limits and task prompts across groups. Record any unavoidable variation. Pre-register task-specific tests, rubric and deletion criteria; do not tune thresholds after seeing results.

Variants: A = complete original repository instructions; B = domain explanations only, plus mandatory constraints; C = minimum necessary judgment and discovery instructions, plus mandatory constraints. Keep higher-priority and mandatory rules invariant. Run each variant three times per task (9 or 18 runs). Use isolated fresh sessions and clean worktrees per run; randomize order and record seeds if supported. No cross-run hints, retries counted as new successes, or prior-run leakage.

Use anonymous run IDs. Have an independent reviewer assess outputs without knowing the group; run identical acceptance tests. If reviewer cannot be blinded, label that limitation. Record model, prompt and snapshot IDs, raw output/diff, check logs, failure reason, duration, token counts and observable document accesses. Separate unavailable metrics from zero. Report means and individual runs; small samples are exploratory.

## Default proposed rubric (confirm before running)
Task correctness 35, test performance 25, safety/regression 20, token efficiency 10, time efficiency 10. Define per-task anchors before running. For efficiency, compare positive measured values against the control median for the same task: score = 10 * min(1, control median / run value). Keep unavailable metrics N/A, do not invent or silently reweight. Quality subtotal is 80 points; compare it separately from efficiency.

Default proposed removal gate: all critical acceptance/safety checks pass in every candidate run; mean quality loss <= 5 points out of 80 versus control on each task; no new material regressions; target >=20% lower median total tokens per task when measured. If token data are missing or evidence conflicts, mark the efficiency conclusion inconclusive. Inspect worst runs and failure modes, not just averages. Lack of reads in this sample is insufficient by itself to remove a document; verify activation, coverage and dependencies. Broader or high-risk changes need more representative tasks.

If independent execution is unavailable, prepare the protocol and runnable tasks only; never report planned runs as completed.
