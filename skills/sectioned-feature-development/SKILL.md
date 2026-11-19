---
name: sectioned-feature-development
description: "Plan and execute one large, high-risk change as 2-6 bounded sections with a single plan file and a single state file. The main agent verifies every section; an independent review is spent only on the sections that change a high-risk boundary. Use only when (A) the change crosses a high-risk semantic boundary (persistence/schema, security/permissions, money, time, concurrency/background jobs, public API, shared state ownership) AND is large (roughly 800+ lines of behavioral edits across more than 3 modules); or (B) a previous whole-change implementation or review failed to converge; or (C) the user asks for sectioned development. Size alone or risk alone does not trigger it."
---

# Sectioned Feature Development

Deliver one large feature as a short sequence of bounded sections. Each section is implemented by a subagent, then verified and committed by the main agent before the next one starts. Independent review is reserved for the sections where a defect is expensive.

## Trigger

Use this workflow only when one holds:

- **A.** The change crosses a high-risk semantic boundary (persistence/schema, security/permissions, money, time, concurrency/background jobs, public API, shared state ownership) **and** is large: roughly 800+ lines of behavioral edits across more than 3 modules.
- **B.** A previous whole-change implementation or review of this work failed to converge.
- **C.** The user asks for it.

Size alone or risk alone does not trigger it. Such changes take the normal path: implement, verify, optionally one `code-review`.

## Authority

Repository-local instructions come first. Work on a feature branch (create one if the work starts on the default branch) and commit each section and each repair; the core rules' scoped exception covers these commits and nothing else. Where the user or repository rules forbid commits, leave the work uncommitted and review it with `git diff`. When the user asked only for a plan, stop once the plan is presented; a planning or review request alone does not authorize commits.

Never push, merge, tag, open a pull request, rewrite history, reset, clean, or delete user work. Never absorb unrelated uncommitted user changes into a section commit.

Stop for genuinely user-owned decisions: product semantics, compatibility policy, migration meaning, acceptable risk. Do not stop to ask permission for ordinary technical decomposition.

## Artifacts

```text
.agent-work/
├── PLAN.md                        # feature contract + all sections
├── STATE.md                       # live status; update when a section changes status
├── reviews/{section-id}-r{N}.md   # written by the code-review skill
└── plans/{YYYYMMDD-HHMM}.md       # archived PLAN.md after completion
```

State lives in these files, not in chat. After context compaction or on resume, re-read `PLAN.md` and `STATE.md` before doing anything else.

`PLAN.md` template:

```markdown
# {Feature title}

- Outcome: {one sentence}
- Non-goals: {explicitly out of scope}
- Invariants: {truths that must hold in every intermediate and final state}
- Acceptance: {observable, falsifiable criteria}
- Validation: {exact full-suite commands}

## S01 — {title}
- Goal: {one observable behavior increment}
- Depends on: {section IDs or none}
- Scope: {expected files/modules/workflows; what is deferred, and to which section}
- Acceptance: {falsifiable criteria}
- Review: {independent, naming the high-risk boundary | none}
```

`STATE.md` template:

```markdown
# State — {feature title}

- Branch: {name}    Feature base: {sha}
- Next step: {exactly what to do next}

| Section | Status | Base | Head | Notes |
|---|---|---|---|---|
| S01 | pending / in-progress / accepted / accepted-with-debt / blocked | {sha} | {sha} | {checks run, review verdict} |

## Open decisions
## Accepted debt
```

## 1. Plan

1. Inspect repository rules, branch, `git status`, and the build/test entry points. Record the `feature_base` commit.
2. Write the feature contract, then divide the work into **2-6 sections**:
   - Default to vertical slices: one coherent behavior across only the layers needed to make it real and testable.
   - Start with a thin end-to-end skeleton when the integration path is uncertain.
   - Keep an enabling refactor separate from behavior change, and behavior-preserving.
   - For incompatible schema or API changes, sequence expand, migrate, contract; remove the old path last.
   - Do not split by layer, directory, or file type.
3. Decide each section's review now, not later. Mark a section `Review: independent` only when it changes a high-risk boundary from Trigger A; expect one or two per feature. Adjacent high-risk sections may share one review over their combined range. Sections whose risk is in visible behavior (layout, copy, interaction) get `none`: running the application finds those defects, reading the code does not.
4. Plan gate (self-check, no extra reviewer):
   - every acceptance criterion maps to a section;
   - dependencies are explicit and acyclic;
   - each section is independently testable without undocumented future work;
   - no section is a "finish/integrate everything" bucket.
5. Present the plan. Resolve open user-owned decisions before code. Create `STATE.md`.

## 2. Section loop

Work on exactly one dependency-ready section at a time.

1. **Start.** Record `section_base` (current head) in `STATE.md`; mark the section `in-progress`. Implementation must not silently redefine the section's scope or acceptance.
2. **Implement** only this section: a `[tier: execute]` subagent, or `[tier: review]` when the section is high-risk. Give it the repository rules, `PLAN.md`, the section ID, and what earlier sections left for it. It does not commit. Require the smallest change that meets the acceptance criteria, with meaningful behavior, edge, and error tests.
3. **Verify** as the main agent. Run the validation commands yourself and read the diff against the section's acceptance criteria and the invariants. Treat the implementer's report as claims to check, not as evidence. Fix what fails or send it back; do not proceed on failing checks.
4. **Commit** and record `section_head`. A `Review: none` section is now `accepted`.

   When a criterion is about visible behavior, run the application. This slower check does not hold up the next section: once the checks and the diff pass, commit, start the next section, and exercise a frozen build of `section_head` (a copy outside the working tree) while it is being implemented. Fix what that finds after the next section lands.
5. **Independent review**, only for a `Review: independent` section. Invoke the `code-review` skill in a fresh `[tier: review]` context:

   ```text
   Review mode: FULL
   Range: {section_base}..{section_head}
   Contract: .agent-work/PLAN.md, section {ID}
   Output: .agent-work/reviews/{ID}-r1.md
   ```

   Do not preload the implementer's reasoning or claims. A clean review marks the section `accepted`.
6. **Findings:** freeze the finding list, repair the agent-fixable ones, rerun validation, and commit the repair. Then verify as the main agent that each frozen finding is closed and the repair introduced nothing new. Run a `DELTA` `code-review` over the repair range only when the repair itself touched a high-risk boundary.
7. **Still not clean: stop** and let the user choose: one more repair; re-plan the section into smaller ones, resuming from `section_base`; accept the risk, recorded under Accepted debt as `accepted-with-debt`; or block. Present the unresolved findings and evidence. Never discard work or start a re-implementation without the user's choice.

Run independent sections in parallel only through the `manual-git-worktrees` skill.

## 3. Final gate

1. Run the full validation commands from `PLAN.md`. When the feature has user-visible behavior, exercise it end to end in the running application.
2. Run one final `code-review` in `FULL` mode over `feature_base..feature_head`, focused on cross-section composition (contracts between sections, end-to-end paths, migration and rollback), only if a section was re-planned or accepted with debt, or the user asks.
3. Move `PLAN.md` to `.agent-work/plans/{YYYYMMDD-HHMM}.md`. Keep `STATE.md` and `reviews/` as evidence.
4. Report, in Chinese by default:
   - readiness: `mergeable`, `not-mergeable`, or `insufficient-evidence`;
   - section status table, findings repaired, checks run and their results;
   - decisions taken, accepted debt, residual risk;
   - a short maintainability judgment.

## Rules

- One section at a time; never implement future sections early.
- Advance on evidence (passing checks, the diff, a review file), not on an agent's claim of completion.
- Independent review goes where a defect is expensive, not everywhere: none for low-risk sections, at most one for the others.
- Not clean after repair and verification means a user decision, never an autonomous extra round.
- Section acceptance is provisional until the final gate passes.
