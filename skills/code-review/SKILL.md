---
name: code-review
description: "Review one bounded code change (uncommitted diff, commit range, branch, or pull request) and report only verified defects that should change before merge, at three levels. Use when asked to review code or check merge readiness, and for the independent review of a high-risk change."
---

# Code Review

Find the defects in one change that would hurt after merge. Report a few verified findings and nothing else.

## Scope

- Review exactly the named change. Default: uncommitted changes; if there are none, the current branch against its merge base with the default branch.
- Review only. Do not edit, commit, push, or post comments unless asked.
- Treat the author's summary, PR description, and test claims as claims to check, not as evidence.
- When the change was just written by you or another agent, run the review in a fresh `[tier: review]` context. Give the reviewer only the scope, the stated intent, and this skill; no suspected issues or earlier conclusions. A delegated reviewer does not delegate again.

## What to look for

In priority order:

1. Correctness: wrong behavior on a reachable input, broken contracts with callers, behavior removed by accident.
2. Data and state: loss, corruption, ordering, concurrency, partial failure, migrations.
3. Security and privacy: missing authorization, injection, secrets or personal data in logs or responses.
4. Error handling: swallowed errors, wrong fallbacks, unhandled failure paths.
5. Tests: changed behavior with no test, tests that cannot fail, or tests that verify mocks or implementation details rather than observable behavior.
   - Require evidence for changed expectations. Do not accept new expected values merely because they match current output.
   - Check whether removed tests protect distinct behavior or edge cases. Overlapping coverage alone is not proof of redundancy.
   - For critical workflows, check that tests exercise the real entry path and verify the final outcome.
6. Design: duplicates an existing implementation, or adds complexity the task does not need.
   - When a fix appears to mask a symptom, report it only if you can show a reachable path within scope that still violates the intended behavior. A guard, retry, or fallback is not a defect by itself.
   - Check who needs and uses new fields, options, or abstractions. Flag redundant derived state or special cases layered onto earlier workarounds only when you can show a concrete maintenance cost or failure risk.

Read surrounding code when the diff alone cannot prove behavior. For a change across several modules, trace at least one critical path end to end.

## What counts as a finding

- Report a finding only when you can name its concrete trigger and have confirmed it by reading the code or running a check. Drop anything you could not confirm.
- Do not report: style, formatting, or naming preferences; lint-level issues; hypotheticals without a reachable trigger; "add more tests" without naming the behavior; performance without a plausible scale.
- Merge symptoms with one root cause into one finding.
- Levels:
  - `必须修`: blocks merge. Incorrect behavior, data loss, security or privacy risk.
  - `建议修`: a real risk worth fixing before merge, unless the user accepts it.
  - `需你决定`: depends on product semantics, compatibility, or acceptable risk. State the options.

## Report

Chinese by default; keep paths, symbols, and commands verbatim. No preamble, no retelling of the diff.

```text
结论：<一句话，如"没有需要改的问题"或"1 个必须修，1 个建议修">

[必须修] path/file.ts:88 — <问题>
  触发：<具体输入或操作>
  后果：<谁会遇到什么>
  修法：<最小修复方向>

未验证：<没跑的检查、没覆盖的部分；没有就省略>
```

## After the review

Fixing is a separate step, done only when asked. Whoever fixes reruns the relevant checks and confirms each finding is closed in the code. Do not start another review round unless the user asks.
