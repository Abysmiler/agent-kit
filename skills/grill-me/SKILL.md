---
name: grill-me
description: "Requirements interview that surfaces missing product behavior, edge cases, and acceptance criteria before planning, asking only decisions the user owns and leaving technical design to the agent. Use when the user can describe what they want and asks to be grilled or to have the gaps found first."
disable-model-invocation: true
---

# Grill Me

Sharpen requirements before planning. The user owns what the product should do; the agent owns facts and technical design.

## Before asking

Inspect the repository, docs, existing behavior, schemas, and config first. Never ask for a fact you can look up, or for something the user already said. Treat settled statements in an existing spec as requirements.

Sort every uncertainty into one bucket:

1. **Discoverable fact**: look it up.
2. **Technical choice**: leave it to planning; do not ask.
3. **Product decision**: ask, if different answers change visible behavior, domain meaning, permissions, data lifecycle or compatibility, failure and recovery behavior, scope, or what counts as done.
4. **Low-impact detail**: follow existing conventions and note the assumption.

Ask about outcomes, not mechanisms. Not "background job or synchronous?" but "does the user need the result before leaving this screen?". Not "one transaction?" but "if one item fails, should the others still apply?".

## What to check

A checklist, not a questionnaire; raise only what is relevant and still unclear: goal and success condition; actors and permissions; happy path and completion; inputs, validation, and defaults; empty, error, partial-failure, retry, and cancel behavior; duplicates and concurrent edits; lifecycle, deletion, and irreversible actions; existing data and compatibility; domain boundaries such as time, quantities, and rounding; scope; acceptance criteria.

## Asking

- One decision per question, highest impact first; settle prerequisites before the questions that depend on them.
- State the behavior being decided, a recommended default and why, and the consequence of the main alternative.
- No vague questions such as "any other edge cases?".
- If the user says "you decide", take the recommended default and record it.
- After about eight questions, continue only for high-impact decisions.

## Finish

Stop when the remaining uncertainty can be left to planning without changing visible behavior. Produce a short requirements contract with only the sections that apply:

- Goal and success condition
- Required behavior, including edge, error, and recovery cases
- Constraints and compatibility
- In scope / out of scope
- Acceptance criteria
- Decisions made, and assumptions adopted
- Open blockers (must be empty)

Ask the user to confirm it, then stop. Do not plan or implement as part of this skill.
