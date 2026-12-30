# Organize the backlog

Tags, lists, sections, duplicates and oversized tasks. The user's structure is theirs: suggest, show the plan, and change only what they approve.

## Step 1: read the structure and the tasks

1. `list_folders`: the folder's lists, sections, tags (with their meaning, if the names make it clear) and statuses.
2. `list_tasks` for the folder, status `open`. `get_task` on the tasks you need to judge, in parallel.

## Step 2: find what is off

- **No tag**, or a tag that does not fit (a bug tagged as a feature).
- **Wrong list or section**: the task is about something another list covers.
- **Duplicates and near-duplicates**: same work under two titles.
- **Missing links**: one task cannot start before another (`waitsFor`), or two tasks are worth reading together (`relatedTo`).
- **Status that lies**: started status (not `Backlog`) but nothing happened for weeks, `waiting` with no `waitingOn`.
- **Tasks with many steps** (below).

## Step 3: show the plan, then apply

Show a short table before changing anything, id and title on every row:

| Task | Now | Suggested |
|---|---|---|
| MS-42 Spitter fires too often | no tag | tag Bug |
| MS-50 Shop prices | list Art | list Gameplay |

Ask with AskUserQuestion: apply all / apply some (multiSelect over the rows, up to 4 per question) / skip. Then apply in parallel `update_task` calls and report what changed.

### Tags

- Use only tags that exist in `list_folders`. The API cannot create a tag. If a new tag would clearly help (many tasks fit no existing tag), suggest its name and tell the user to add it in the app (folder settings), then tag the tasks on the next pass.
- `set_tag_look` changes a tag's icon or colour for everyone in the folder and only the owner can do it. Use it only when the user asks for it.

### Lists

- A new list can be added with `add_list` (name, optional short note). Suggest it first; add it only once the user agrees.

## Tasks with many steps

A task with many steps is easy to misread. The user sees the title, thinks "that is done already", and never opens the checklist, or a big piece of work hides in step 6 of 9.

Flag a task when any of these hold:

- 5 or more open steps;
- one step is a piece of work of its own: it needs its own date, its own discussion, a different person, or a different part of the code;
- most steps are ticked and the title reads as finished, but some steps are still open;
- all steps are ticked and the task is still open.

Ask the user, showing the task's id, title and the open steps by name. Options:

- `Split`: the chosen steps (multiSelect) become their own tasks in the same list, with the parent's context in their detail and `relatedTo` back to the parent (or `waitsFor` when order matters). Remove them from the parent's steps (send the remaining steps back with their ticks).
- `Keep as steps`.
- `Close it`: the open steps are no longer needed (say so in the detail with the date).

If splitting leaves the parent with nothing left to do, close it with a note naming the new tasks.
