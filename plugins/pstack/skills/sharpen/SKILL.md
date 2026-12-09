---
name: sharpen
description: "Make a task deeper, not bigger, then rewrite the prompt. Use for /sharpen."
---

Read [the Codex runtime contract](../../references/codex-runtime.md) once per session before using this skill.
It defines tools, models, execution scope, and fallback behavior for every procedure below.

I want a deeper version of this task, not a bigger one.
Before rewriting it, do four things:

1.
   Say what a top professional in this field would do here that I'm not asking for.
2.
   Name the rawest material they would start from instead of what has already been digested for me.
3.
   Name the specific methods and tools they would use.
4.
   Say what, other than you or me, would show the result is right.

Then rewrite my prompt to ask for exactly that.

When an experiment can resolve a choice within the task's scope, ask the agent to prototype the options and recommend one based on the result.
Leave choices that depend on product priorities or personal preferences open for the user.

Return the rewritten prompt without performing its task.
