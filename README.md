# My Agent Skills

Reusable AI Agent Skills for Codex and Google Antigravity.

## Available skills

### Project Audit & Safe Fix

A systematic full-project audit skill. It identifies bugs, inconsistencies, inefficiencies, obsolete code, and risks; fixes only clearly evidenced low-risk issues; validates changes; and records decisions requiring user approval.

Install the skill by copying `.agents/skills/project-audit-safe-fix/` into your global or project-level skills directory.

See `.agents/skills/project-audit-safe-fix/SKILL.md` for the full instructions.

### Agent Instruction Audit

Audit agent instructions, replace deterministic rules with verified checks, and evaluate instruction reduction using controlled blind ablation. Includes classification guidance, an experiment protocol, and audit and scorecard templates.

Copy `.agents/skills/agent-instruction-audit/` into the skills directory supported by your agent. See [SKILL.md](.agents/skills/agent-instruction-audit/SKILL.md). This complements Project Audit & Safe Fix; it does not automatically execute experiments on installation.
