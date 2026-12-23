# Sync check: find tasks that are done but still open

People finish work by hand, in another Claude session, or in a session that never loaded this skill. The backlog then says "open" for work that already shipped. This check finds those tasks.

Two kinds of evidence, handled differently:

- **Hard evidence**: a PR or branch linked to the task (in `links` or `refs`, or carrying the task id) is merged into the default branch. Close the task without asking, then report it. The user asked for this: merged into main means done.
- **Soft evidence**: commits or code that look like the work, but nothing ties them to the task for sure. Ask the user before closing.

Never auto-close a repeating task (it has `repeat`): `complete_task` would move it to the next date, which may be wrong. Ask instead.

## Light check (first time the backlog comes up in a session)

Keep it cheap: hard evidence only, for the current project's folder.

1. `list_tasks` with the folder and status `open`.
2. Pick the tasks that point at code: a started or review status (`Doing`, `Testing`...), a PR in `links`, a branch or commit in `refs`. Read those with `get_task`, in parallel.
3. Check each one (commands below). Merged into the default branch: append `Done: PR #12 merged into main (YYYY-MM-DD)` to the detail, then `complete_task`.
4. Report in one short block, id and title together:
   `Closed 2 tasks whose PRs are merged: MS-42 Spitter fires too often (PR #12), MS-50 Shop prices (PR #15).`
   Say nothing when nothing changed.

## Full check (when the user asks)

Do the light check, then look for soft evidence on every open task of the folder:

- Commits on the default branch since the task was created whose message matches the task id or key words of the title: `git log origin/<default> --since=<createdAt> --oneline -i --grep "<word>"`.
- Merged PRs with a matching title: `gh pr list --state merged --search "<words> in:title" --limit 10`.
- The code itself: if the task names a constant, file or behaviour, look whether it is already there.
- All steps ticked but the task still open.
- The detail or a later task says it was replaced ("merged into", "no longer needed").

Then ask in rounds (AskUserQuestion, up to 4 tasks per call). Each question: id and title, what you found (commit hash and message, PR number), and what is still missing if anything. Options: `Done, close it` / `Still open` / `Partly done: split the rest into a new task`. Write the answers back right after each round.

## How to tell whether work reached the default branch

Find the default branch once: `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` (or `git symbolic-ref refs/remotes/origin/HEAD`). Run `git fetch --prune` first so the remote view is current.

| What the task has | Check |
|---|---|
| PR URL or number | `gh pr view <url> --json number,state,mergedAt,baseRefName,headRefName` |
| Branch name only | `gh pr list --state all --head <branch> --json number,state,baseRefName,mergedAt` |
| Only its id | `gh pr list --state merged --search "<id> in:title"` and `git log origin/<default> --oneline -i --grep "<id>"` |
| Commit hash | `git merge-base --is-ancestor <hash> origin/<default>` (exit code 0 = reached it) |

Traps:

- **Stacked PRs**: a PR merged into another feature branch is not on main yet. Done only when `baseRefName` is the default branch, or the branch it merged into was itself merged later (follow the chain).
- **Squash and rebase merges**: the branch's own commits never land on main, so `git branch --merged` says "not merged". Trust the PR state from `gh`, not git ancestry, when a PR exists.
- **Closed, not merged**: the work was dropped or redone elsewhere. Do not close the task; mention it and ask.
- **No GitHub CLI or another host**: fall back to git only (`git log origin/<default> --grep`, `git branch -r --merged`) and treat the result as soft evidence.

## Linking tasks that have no link yet

When a check finds the PR or branch for a task that had none, write it in (`links` with label `PR #12`, branch in `refs`), even if the task stays open. The next check is then one `gh pr view` call.
