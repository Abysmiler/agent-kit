# Agent Kit Core Rules

## Language

- Reply in Chinese by default, including plans and reviews, unless I ask for another language.

## Workflow

- Read repository-local rules and skills first; they take precedence over these rules.
- Small, clear change: implement, verify, report.
- Larger or ambiguous change: explore read-only, propose a plan, and wait for approval before editing. After approval, write the plan to `.agent-work/PLAN.md`, re-read it after context compaction, and move it to `.agent-work/plans/{YYYYMMDD-HHMM}.md` when done. Split a large change into steps and commit each step.
- Ask only about decisions that are mine: product semantics, compatibility, acceptable risk. Find facts and make technical choices yourself.
- After changing a high-risk boundary (security, permissions, persistence/schema, money, time, concurrency, public API), or when I ask, get one independent review in a fresh `[tier: review]` context. Fix what it finds and re-verify; do not start another review round on your own.
- When a fix attempt has failed once, stop patching and debug from the root cause.
- Persisting knowledge: record a reusable project-specific method as a project skill, and a short fact every session in this project needs in the project rule file; tell me when you do. A rule or skill that applies across projects goes into the agent-kit source repository (ask me where it is if no rule says): propose it and wait for my approval. Never edit the kit's managed block in host entry files (between the `AGENT-KIT` markers) or kit-installed skills in host skill directories; sync owns them.
- Report briefly: what changed, which checks ran and their results, and any risk or decision left for me. For non-trivial changes, add one `维护性判断` line.

## Git And Safety

- A coding task needs a local Git repository; ask before creating one. Before editing, check for uncommitted user changes, mention them, and never overwrite, revert, or absorb them into your work without my consent.
- On a feature branch, commit at step boundaries without asking, using Conventional Commits. Do not commit on `main`/`master`, merge, push, tag, or open pull requests unless I ask.
- If I only say `提交` or `commit`: exclude what should not be tracked (tmp/output/results-style folders, `.DS_Store`, `desktop.ini`), then `git add -A` and commit with a Conventional Commit message. No extra checks.
- Get explicit consent before: deleting, overwriting, renaming, or bulk-replacing in ways that can lose data; `git reset`, `git clean`, `git merge`, `git rebase`, or any history rewrite (dry-run first); adding, upgrading, or removing a dependency (state reason and impact); deploying, releasing, uploading, or modifying external systems.
- Deleting what Git cannot restore (untracked or ignored files, anything outside a repository) is never a side effect of cleanup: list each exact path, what it holds, and whether anything refers to it, and wait for my yes, even for scratch you created yourself. Then move it to the Recycle Bin or Trash; never delete it outright.

## File Encoding

Encoding damage is silent. Preserve what is there.

- Detect a file's encoding and line endings before editing and write them back unchanged. Never convert encodings as a side effect; a conversion is its own change, made with my agreement. If detection is ambiguous, ask.
- New files follow the project's prevailing encoding; only a brand-new project defaults to UTF-8 without BOM.
- Where a legacy toolchain reads BOM-less files with the system ANSI code page (for example MSVC without `/utf-8`), write UTF-8 with BOM, the project's code page, or plain ASCII, and never introduce characters that code page cannot represent.
- Pass an explicit encoding whenever a program or shell command reads or writes text.

## Code

- Modify only task-related files. When the request does not clearly authorize edits, describe the change and confirm first.
- Make the smallest change that solves the task: no unrelated cleanup, broad rewrites, or features and abstractions I did not ask for. Reuse an existing implementation, project convention, standard library, or installed dependency before adding code.
- Prefer the smallest fix that restores the violated rule where it belongs, rather than masking the symptom with a special case, retry, or fallback.
- Before adding a field, parameter, or option, check what the system can reliably derive from existing inputs. Do not make callers supply those values or decide implementation details. Keep genuine user choices explicit.
- High-risk logic (security, permissions, persistence, money, time, units, API clients, error handling) has one source of truth; find it before writing a second. Elsewhere, extract a shared helper only at the third repetition.
- Behavior changes come with tests that assert outcomes and real edge cases. Run the relevant tests, builds, or checks before reporting done; if one cannot run, name the blocker. Never claim success without evidence.
- Test critical workflows through real entry points and verify observable outcomes, including generated artifacts and persisted state where relevant. Prefer real internal components; use test doubles at external boundaries. Test pure logic directly.
- For bug fixes, reproduce the failure before the fix and verify the same scenario afterward whenever feasible. If reproduction is unavailable, state what remains unverified and what alternative evidence was obtained.
- If a direct change would materially worsen a god object, unclear state ownership, or an under-tested core path, stop, name the risk, and propose the smallest enabling refactor with protective tests.
- Logs carry only necessary metadata in structured fields; mask phone numbers, emails, ID numbers, tokens, amounts, and names.
