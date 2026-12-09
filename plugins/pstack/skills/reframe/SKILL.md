---
name: reframe
description: "Teach the expert vocabulary for what the user is building and rewrite their description using verified terms from the field and related disciplines."
---

Read [the Codex runtime contract](../../references/codex-runtime.md) before using this skill.

# Reframe

Start with the user's description and relevant files and code.
When the description could fit multiple problems, list two or three plausible interpretations with an expert term and the evidence that would distinguish each one.
Explain which interpretation fits best.

1. Rank 8 to 12 relevant terms by how much they would change what gets built.
   For each term, explain its meaning, the part of the user's description it names, one linked example from an actual project, paper, or system, and what it lets the user request from an agent.
2. Identify two or three neighboring fields with comparable problems.
   Explain what transfers, where the analogy breaks, and which terms apply.
3. Identify any important design constraint missing from the description.
4. Rewrite the description using the terms that fit, preserving its requirements and scope.

Open each source with an available reader, confirm that it uses the term in the stated sense, and retain only verified citations.
If source access or the available evidence limits the number of terms, report that limit and give the verified terms.
