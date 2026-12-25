---
name: systematic-debugging
description: "Root-cause debugging for a bug that survived a fix attempt. Use when a previous fix did not work, the user says the bug still happens, a test still fails after one repair, or the user asks for systematic or root-cause debugging. Not for the first ordinary fix attempt."
---

# Systematic Debugging

Stop guess-and-patch. Go back to evidence, find the root cause, make one minimal fix, and prove the original symptom is gone.

## Steps

1. **Reset.** Say this is a systematic pass. Look at the worktree, the previous fix, the failing command with its full output, and what the user says still fails. Treat earlier summaries, subagent reports, and your own assumptions as unverified.
2. **Reproduce.** Run the smallest command or flow that shows the bug and read the complete error, stack trace, or logs. If it cannot be reproduced, name the missing evidence and gather diagnostics instead of guessing.
3. **Trace.** Follow the bad value or wrong control flow backward to where it originates. Check recent diffs, each boundary on the path (caller and callee, UI and state, API and service, service and storage, config and runtime), and a similar working implementation in the codebase. When framework or external behavior is in doubt, check its primary documentation.
4. **One hypothesis.** Write it down: "The root cause is X, because Y." Test it with the smallest check. Change one variable at a time; never stack speculative fixes.
   - Once confirmed, state what must always hold and where it should be enforced. Check relevant callers and sibling paths for the same failure mechanism, especially shared state or competing owners. Fix only confirmed cases within scope; report confirmed cases outside it without changing them.
5. **Failing test.** Write a test that fails because of this bug. Without a test framework, define the smallest repeatable repro.
6. **Minimal fix** at the source, not a guard at the symptom. No unrelated refactors, compatibility layers, or hidden fallbacks.
7. **Verify.** Rerun the original repro, then the relevant tests and builds. Report the exact commands and results.
8. **Escalate.** If the fix fails, return to step 1 with the new evidence. After three failed attempts on the same symptom, stop and discuss with the user whether an assumption, the architecture, or the test itself is wrong.

## Notes for long investigations

When an investigation is long or may outlive the context window, keep one note at `.agent-work/debug/<short-slug>.md` and re-read it after context compaction:

```md
# <symptom in one line>
- Repro: <command or steps>
- Facts: <confirmed in code, logs, or output>
- Tried: <approach, and why it failed>
- Hypothesis: <current one>
- Next: <single next check>
- Resolution: <fix and verifying command, once verified>
```

Record confirmed facts only, not speculation or full logs.

## Subagents

Delegate only bounded, checkable investigation: tracing a call chain, comparing implementations, triaging test output. The main agent owns the hypothesis, the fix, and the verification.
