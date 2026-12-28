---
name: handoff-auditor
description: Audit a concrete completion claim, PR, branch, handoff or release for acceptance. Match the claimed behavior and delivery state to the candidate version, checks and required approvals. Ordinary edits and documentation sync do not need a handoff audit.
---

# Handoff Auditor

Identify the decision the user needs and split the claim into independently checkable parts. A review is read-only. Fixing, merging, publishing or approving requires its own authorization. If already authorized, keep that work separate from the initial findings and verify the result again.

## Worktree Safety Preflight

- Identify the candidate, base and scope. Capture the branch, `HEAD`, staged, unstaged and untracked changes. In Git, start with `git status --short --branch` and `git rev-parse HEAD`. Preserve user work. Never clean, stash, reset, discard or switch the user's checkout to conduct an audit.
- Compare the requested revisions or inspect files at the candidate commit. Local edits can mask a defect in a submitted branch. If the worktree differs, use a clean isolated copy of the candidate for a necessary safe check or mark that check unverified. Keep unrelated local changes out of the verdict.
- Read the relevant project instructions, acceptance criteria and current docs. Do not load every historical document. Reuse existing doc-memory evidence when it covers the same version.

## Test each claim

Use this trust order for observed facts. Prefer direct evidence at the claimed target, then reproducible checks on that version, then current project records. When they conflict, the handoff author's summary loses. Requirements still define what must be true.

| Evidence Matrix | What to verify |
| --- | --- |
| Scope | Compare the actual diff with the promised behavior and explicit exclusions. Flag missing or surprising changes in the candidate. |
| Implementation | Trace the user path and a likely failure case through the changed files. Cite the location of any defect. |
| Verification | Match test output, CI, screenshots or build artifacts to the revision, environment and behavior under review. Check whether later changes invalidate earlier results. Run a focused safe check when needed. |
| Documentation | Inspect affected guides, examples and current status. A stale “future” or “unfinished” statement blocks acceptance if it actually contradicts a required claim. A dated plan or pending rollout may be accurate. |
| Data and compatibility | For format or API changes, check old inputs, migrations and representative round trips as applicable. |
| Release and remote state | Verify pushed branches against the remote ref, PR state against the PR, and tags against their target commits. For releases or deployments, inspect the actual artifact or destination and version. |
| Human acceptance | For required visual or product approval, look for a decision on this candidate. A build or screenshot alone cannot establish approval. |

For example, if CI passed on an earlier commit, inspect the intervening diff. A change to the tested behavior needs fresh evidence. An unrelated spelling fix may leave the earlier check relevant, but report which revision it covered.

## Give the decision

Lead with the most serious finding or a concise verdict. For each disputed claim, give the target, direct evidence, impact and smallest next step. State verification gaps and unchecked edge cases that could change the decision. Use a compact matrix for complex cases. Unknown is not `N/A`. Reserve `N/A` for genuinely irrelevant criteria.

Accept claims supported by the applicable evidence. Mark a contradicted claim as failed and a missing check as unverified. Keep acceptance blocked on required failures or gaps. Preserve verified partial results and separate any optional follow-up. A push, a merge, a release, a deployment and a user's acceptance are distinct events.
