---
name: merge-pull-request
description: "Verifies and merges a pull request using a user-approved method, then safely cleans up its source worktrees and branches. Use when the user asks to merge a PR."
license: MIT
---

# Merge a Pull Request

Check whether the PR is ready to merge, recommend an available method based on its changes and repository policy, and get the user's explicit approval. Once the merge is verified, safely clean up eligible source worktrees and branches.

## Workflow

1. **Inspect the PR and repository.**
   - Confirm the repository, target and source branches, PR head SHA, state, mergeability, reviews, required checks, and available merge methods.
   - Review the commits and diff to decide whether the PR represents one logical change or several distinct concerns. Check whether local or remote source-branch refs contain commits beyond the PR head; do not infer the PR's scope from commit count alone.
   - If the PR is already merged, verify the merge and proceed to cleanup. If it is closed without merging, explain why and stop. If it has conflicts, lacks required reviews, or has failing checks, explain the blocker and stop. For conflicts or failing checks, give specific guidance on resolving them before the user tries to merge again.
   - Treat pending required checks as blockers. Wait for them when practical; otherwise, report the blocker and stop.
2. **Recommend and confirm a merge method.**
   - Base the recommendation on the PR's changes, commit history, and repository conventions.
   - Prefer **squash merge** when the PR represents a single logical change and its individual commits do not need to appear in the target history.
   - Prefer a **merge commit** when the PR addresses several distinct concerns and preserving its branch history is useful.
   - Prefer **rebase merge** when the repository favors linear history and keeping the PR's commits separate is useful.
   - Tell the user which methods are available, recommend one with a brief rationale, and use the ask-user tool to get their explicit choice. Do not merge without approval.
   - If the user selects squash merge, prepare the exact commit subject and body for the target branch. Show the complete message and get approval before merging. If the user declines, stop without merging.
3. **Merge the approved PR.**
   - Immediately before merging, confirm that the PR is still open and mergeable, its head SHA is unchanged, and all required checks and reviews pass. If the head SHA changed or the approved method is no longer available, get the user's approval again before proceeding.
   - Use supported tooling to merge with the approved method. Do not modify the PR or bypass repository protections.
   - Verify that the PR was merged and record the resulting commit SHA. If the merge fails or cannot be verified, do not clean up any worktrees or branches.
4. **Clean up the source worktrees and branches safely.**
   - Never delete the target branch or the repository's default branch. Check local and remote source branches separately; the hosting platform may already have deleted the remote branch.
   - Delete the remote source branch only with an atomic compare-and-delete that requires its ref to match the exact PR head SHA. Invoke Git through an argv-safe process or API, passing the executable and arguments separately; never interpolate branch or remote names into a shell command. If the operation cannot enforce the expected SHA atomically, preserve the branch and explain why.
   - Inspect `git worktree list --porcelain` to find checkouts using the local source branch. Confirm each checkout is clean before changing or removing it. If any is dirty, leave it and the local source branch untouched, and report that local cleanup is pending. Remote cleanup may proceed independently if its atomic safety check is available.
   - If the primary checkout is on the source branch, switch it to the target branch and fast-forward from its configured remote. If the checkout is dirty or switching/updating is unsafe, leave the local source branch intact.
   - Remove a linked worktree only when it is clean and the local source branch points exactly to the PR head SHA. Run `git worktree remove <path>` from another, surviving worktree. Never force-remove a dirty or locked worktree; preserve it and explain why.
   - After the source branch is no longer checked out in any worktree, delete it only if its tip exactly matches the PR head SHA. Prefer normal deletion. If Git refuses because a squash or rebase merge leaves the PR head outside the target history, force-delete the local ref only after verifying the merge and exact tip match. Otherwise, preserve the branch.
5. **Report the outcome.**
   - Report the PR, chosen merge method, resulting commit SHA, and cleanup status for each source worktree and branch. Explain any pending cleanup.

## Safety

- Get explicit approval for the merge method and, for squash merges, the exact commit message.
- Never bypass required checks, force-push branch commits, or discard uncommitted changes. Delete a local source branch only when its tip exactly matches the verified PR head; delete a remote source branch only with an atomic expected-SHA check.
