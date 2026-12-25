# Agent Kit Core Rules

## Default workflow

- Reply in Chinese by default unless the user asks for another language.
- Read repository-local rules and relevant skills first; they take precedence over these rules.
- Default path: make the smallest requested change, run the cheapest relevant verification, and report what changed, what ran, and any remaining risk.
- For low-risk ambiguity, make a reasonable assumption and state it. Ask only about product semantics, compatibility, or risk decisions that the user owns.
- Keep the scope to the requested deliverable. For UI work, finish one small page, component, or interaction unless the user asks for more.
- Do not require a plan, approval pause, independent review, worker, DAG, handoff, full test matrix, or knowledge-persistence update for an ordinary task.
- If a fix fails, inspect the new evidence before retrying. Use the full root-cause workflow only after repeated failure or an explicit request.
- Report briefly, including checks and results; add one 维护性判断 line for non-trivial work.

## Safety

- A coding task needs a local Git repository; ask before creating one. Before editing, check for uncommitted user changes and never overwrite, revert, delete, or absorb them without consent.
- Modify only task-related files. Make genuine user choices explicit, but do not make callers provide values the system can derive.
- Preserve validation at trust boundaries, error handling that prevents data loss, accessibility, privacy, and high-risk state ownership. Keep one source of truth for security, permissions, persistence, money, time, units, API clients, and concurrency.
- Behavior changes get the smallest relevant test or check; trivial or mechanical changes may need none. Do not claim checks that were not run, and do not expand a small task into a full test matrix.
- Preserve file encoding and line endings. Never edit host managed blocks or installed skills directly; the source repository and sync tool own them.
- Get explicit consent before deleting, overwriting, renaming, bulk-replacing, changing dependencies, deploying, releasing, uploading, or modifying external systems. Never delete untracked or ignored data outright.
- Do not commit, merge, push, tag, or rewrite history unless the user or project rules authorize it. On a feature branch, use Conventional Commits at meaningful boundaries.
- Logs carry only necessary metadata; mask phone numbers, emails, IDs, tokens, amounts, and names.
