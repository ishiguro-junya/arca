---
name: no-prose
description: "Audit agent-facing prose, convert enforceable rules into code or checks, and evaluate remaining text by blinded ablation."
---

Read [the Codex runtime contract](../../references/codex-runtime.md) before using this skill.

# No Prose

Use the directories and files the user specifies, or the repository root when they request a repository-wide audit.
For a read-only audit, report findings and candidate enforcement mechanisms.
Apply edits only within the authorized scope and use isolated workspaces for evaluation.

## Inventory and enforce

1. Inventory agent-facing instructions, skills, and relevant architecture or specification docs.
   For a multi-file audit with edits, record byte counts before and after.
2. Classify individual claims as already enforced, mechanically enforceable, or dependent on judgment.
3. Apply [Encode Lessons in Structure](../principle-encode-lessons-in-structure/SKILL.md).
   Use the project's existing enforcement entry points where possible.
   Verify a real violation fails the check before removing the equivalent prose.
   Preserve operational, policy, and security requirements and follow any approval requirements for adding checks.
4. Keep shared root instructions concise and place task-specific judgment in the relevant skill or path-scoped rules.
   Close the audit here if only essential judgment or guardrails remain.

## Evaluate surviving prose

Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) when enough candidate prose remains to justify an evaluation.

1. Select one or two representative real tasks with objective acceptance checks.
   Set a retention threshold before running, such as a median improvement of at least two points with no regression in automated checks.
2. Use three fresh replicates per condition when available.
   Test full instructions, domain-only instructions, and minimum root instructions on isolated copies that differ only in the instructions being tested.
3. Check scoped transcripts for actual file reads and contamination across conditions.
   Grade sanitized diffs and artifacts with deterministic checks first.
   Use a blinded independent judge for residual subjective criteria when supported.
4. Report results by condition, including spreads, pass rates, byte counts, and contamination.
   When editing is authorized, apply the retention threshold only to prose the experiment assessed.
   Report any unavailable validation and retain untested requirements.
