### Eval

Follow the [Codex runtime contract](../../../references/codex-runtime.md), including authorization, unavailable capabilities, and state locations.

**You own the experiment design.
Plan, blind, run, synthesize.**
Use the smallest experiment that can change the promotion decision.
Use deterministic checks alone when they settle a mechanical change.

**Non-negotiables for blinding:**

- Give evaluation directories, files, and prompts ordinary project names that conceal the evaluation.
- The candidate prompt looks like an organic user request.
  State the goal, not the meta.
- No chain-eliciting cues.
  Don't ask the candidate to list which skills, principles, or files they applied.
  Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names.
  Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Score paired variants on one scale with labels that conceal their origin.
  When judging pairwise, repeat with the order reversed, count order flips as ties, and check for preference based on length alone.

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, checks, exclusion rules, and promotion threshold before the first run.
   Pair the variant with the unmodified control on the same task and model.
   Add a negative-control task if the variant could trigger on unrelated work.
   Use an ablation for multi-part changes when the experiment needs to identify which parts help.
   Define deterministic behavioral checks first and reserve a short rubric for subjective criteria.
   Hold the grading material back from candidates.
2. **Set up sanitized environments.** Per-candidate working dir with the variant in place.
   Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.
3. **Author organic prompts.** Use the wording a user would type and keep the measurement private.
   Pilot the control before scaling up to detect tasks that almost always pass or fail.
4. **Run candidates** using the supported model and delegation settings in [arena](../../arena/SKILL.md).
   Use the same prompt for each task and model pair in separate sanitized workspaces.
   If stochastic variation could reverse the decision, run at least two independent trials per arm and report the spread.
   Treat gaps within that spread as inconclusive.
5. **Grade deterministically first.** If subjective criteria remain, use a blinded independent judge per [arena](../../arena/SKILL.md).
   Prefer a different model vendor when supported and state the judge's independence and model coverage in the report.
   Give the judge sanitized labels, the outputs, and the subjective rubric.
6. **Audit adherence and contamination.** Match the exact workspace and run ID through the runtime contract's scoped Codex history lookup.
   Verify which files each candidate opened and whether it saw another variant, its Git history, or results from another run.
   Report missing transcripts and unavailable evaluation capabilities.
   If an assigned run dropped out or departed from the procedure, report totals for all assigned runs before reporting any subset that completed the procedure.
7. **Read every candidate output yourself** end to end.
   Compare to the judge's verdict.
   Investigate disagreement using the evidence and rubric.
   Include blinded output pairs when the user needs to evaluate prose or judgment directly.

**Reply:** variant and control, checks and rubric, per-candidate results, judge's verdict if used, synthesis, and a recommendation to promote, trim, or reject the variant.
