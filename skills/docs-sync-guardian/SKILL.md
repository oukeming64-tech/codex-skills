---
name: docs-sync-guardian
description: Review documentation drift or sync current repository docs with changes to behavior, public APIs, configuration, commands, assets or releases. Use for a requested docs check or update, or when the project requires one. Use handoff-auditor for a completion decision.
---

# Docs Sync Guardian

Start from the user's scope and the project's documentation rules. A review, gap report or proposed edit stays read-only, even if you find a clear mistake. For an authorized sync, fix confirmed drift within scope. Preserve existing authorization when the user asks to recheck work in progress.

If the project uses Docs as Memory, reuse its retrieval and validation. Run the same checks once. Ordinary projects need no index or extra skill.

## Establish Ground Truth

After a behavior change, related documentation is suspicious until checked. Be aggressive when searching for drift and conservative when editing.

- Identify the target first. For a PR, compare its base and head. For a local change, check staged and unstaged diffs and relevant untracked files. Keep unrelated work out of the comparison. For a released version, inspect that version's behavior.
- Follow renames, removals, old defaults and removed examples. Search both old and new names in current docs and their entry points. Check whether an alias still works before telling users to migrate.
- If the task starts from a doc file, extract the relevant claims, commands, paths and signatures and verify each against the current codebase for the requested version.
- For observed behavior, use this trust order. Working implementation and reproducible output come first, then public API, schema and configuration, then tests and fixtures, then explanatory documentation. Prefer a compiler, typechecker, generated declarations, schema validator or safe executable example for public interfaces.

## Decide which lines need work

Trace each changed behavior to the reader's next action. Check only the relevant surfaces.

| Change | Look for |
| --- | --- |
| CLI, API, configuration or data format | Quick start, examples, defaults, reference, migration steps |
| Workflow, asset or visible behavior | Current user guide, product notes, screenshots and any required approval |
| Module ownership or paths | Links, architecture map, project instructions and active handoff |
| Version or release status | Changelog, current roadmap, release evidence and supported versions |

Future-tense statements and words like `next`, `todo`, `not done`, `pending`, or `blocked` are leads. Check what is pending. A merged feature may still await deployment. Preserve dated records and accurate outstanding work.

## Risk Gate

- Correct factual drift when edits are authorized. Preserve unrelated prose, user edits, historical release entries and project conventions. Do not update unrelated docs or touch files just to record a check.
- If implementation conflicts with a normative spec, security policy, product contract or explicit requirement, do not silently rewrite either side. Quote the conflicting locations and describe the consequence. Follow an existing decision. Only ask which source should change if the answer is still necessary. Continue independent work.
- Philosophy, positioning, security and privacy assurances, design rationale and subjective approval need evidence and authority specific to that change. Leave unresolved claims open.

## Check the result

For a review, give the stale location, the implementation evidence and the smallest correction. For a sync, review the combined diff, follow links from a normal entry point and check that new docs are reachable. Verify affected examples, snippets, and signatures with a focused safe check. Avoid commands that would publish, migrate live data or otherwise exceed the task.

Answer “What changed?” and, where useful, “What did not change?” Include any required checks still missing. An accurate document can stay untouched. A local test proves only the behavior it exercised.
