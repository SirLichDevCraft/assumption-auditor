---
name: assumption-auditor
description: Audit an AI-generated change against the user's request to find consequential decisions the AI made without instruction. Use when reviewing a diff for scope drift, hidden assumptions, or unauthorized choices.
---

# Assumption Auditor

Compare the user's request with the proposed or completed diff. Find decisions the AI made that the request did not specify. Report evidence and impact, not guesses about intent.

## Workflow

1. Read the request first. Extract explicit goals, constraints, requested implementation choices, and open questions. Keep direct instructions distinct from reasonable implications.
2. Inspect the full relevant diff and nearby code or docs needed to understand each change. Do not infer behavior from filenames alone.
3. Separate direct violations of stated constraints from consequential choices the request leaves open. Check scope, user-facing behavior, data handling, dependencies, compatibility, defaults, error behavior, and irreversible actions.
4. For each finding, cite the exact request wording or note that the request is silent, then cite the changed file and lines. Explain the plausible consequence in one sentence.
5. Rank findings by impact and confidence. Omit choices that are routine implementation details, directly required, or supported by existing project conventions. Mark ambiguity as a question instead of asserting a violation.
6. End with a short verdict and list any key assumptions that need user confirmation before merge or release.

## Output

Use a compact table with severity, decision, evidence, and consequence. Include only actionable findings. If none are found, say so and state the scope reviewed. Never claim the user approved a choice unless the request says so.
