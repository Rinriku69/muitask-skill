# Clarify vague tasks

The user asks for this instead of typing a long request. The goal: every open task in the folder is clear enough that a later session could act on it without asking again.

## Step 1: gather

1. `list_tasks` for the folder, status `open`.
2. `get_task` for every task whose detail might be thin, all in one message (parallel calls). Skip tasks that are clearly well specified (long detail, refs, steps): fetching them costs tokens and buys nothing.

## Step 2: judge

A task is unclear when any of these hold:

- the detail is empty or too short to act on;
- the title could mean several things ("add a buff" in a game with three buff systems);
- it overlaps or duplicates another task;
- it may be stale: written before a later decision. Check the project's CLAUDE.md and docs for a decision that already answers it;
- it may already be done: run the soft-evidence checks in `sync-check.md`;
- its steps hide a second piece of work (see "Tasks with many steps" in `organize.md`).

Stale or done tasks still go to the user as a question (close it?), since closing on soft evidence is the user's call.

## Step 3: ask in rounds

- AskUserQuestion, up to 4 questions per call, 2 to 4 options each, the recommended option first when there is one.
- Most actionable first: work that blocks other tasks, and bugs, before polish.
- Each question stands alone: id and title, what the task seems to be about, and what the project does now. The user should not need to open the task to answer.
- Options are concrete, plausible readings of the task. Use `multiSelect` when several can be true at once. For duplicates or stale tasks, offer merge or close.
- The user may type their own answer under Other. Read it literally; do not stretch it into a bigger decision.

## Step 4: write it down right after each round

Before asking the next round, update the tasks (`update_task` calls in parallel), so nothing is lost if the session stops:

- Put the answer into the detail with the date, keep what is still true, and note what is still open ("not asked yet", "still to decide").
- Add refs to the code or config involved.
- Rename the title if the answer shows it was misleading.
- Cross-link related tasks with `relatedTo`.
- Duplicates: move the content into one task, then close the others with a note `Merged into MS-12 Shop prices (YYYY-MM-DD)`.
- Done: close with the reason. Stale: `Canceled` where the folder has it, else close with the reason.

Example: `MS-42 Spitter is too strong`. Asked which part (damage, range, fire rate, kiting). The user answered: fire rate. The detail now says the problem is fire rate; damage, range and kiting are fine; still to decide: rest turns between shots or a 1-turn charge. Title becomes `Spitter fires too often`.

## Step 5: between rounds and at the end

- Between rounds, tell the user in a few lines what was updated, then go on unless they say stop.
- At the end, summarise with ids and titles: tasks closed or merged, tasks given detail, what is still open, and follow-up questions the answers raised. Offer to ask those next.
