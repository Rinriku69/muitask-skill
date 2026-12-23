# Plan due dates

The user says by when the work should be finished. You turn that into a due date for every task. Never set or move a due date the user did not agree to: a date in MuiTask sends reminders and shows on their Today list and calendar.

## Step 1: gather

1. `list_tasks` for the folder (or the tasks the user named), status `open`. `get_task` in parallel for the ones you need (to see `waitsFor`, steps, existing dates, `repeat`, `assignee`).
2. Note what already has a date, and leave it alone unless the user asks to replan it. Leave repeating tasks alone.
3. Today's date is in the session context. Use it, not a guess.

## Step 2: ask about goals, not dates

Ask with AskUserQuestion, up to 4 questions per call:

- **By when should each piece be finished?** Group related tasks into one question when they clearly belong together ("MS-42 Spitter fires too often, MS-43 Spitter range: by when?"). Options from today: `This week (until YYYY-MM-DD)`, `Next week`, `By end of month (YYYY-MM-DD)`, `No date`. The user can type an exact date under Other.
- **Working days and pace**, once per plan: which days they work on this (every day / weekdays only), and how many tasks fit in a day (1 / 2 to 3 / more). Skip it if the project's CLAUDE.md or an earlier answer already says.
- **Order**, only when it is not clear from `waitsFor` and priority: which of two pieces comes first.

## Step 3: lay out the dates

- Each task's due date falls on or before its goal date.
- `waitsFor` sets the order: a task is due after everything it waits for.
- Spread the work over the working days, no more than the pace per day, counting tasks that already have dates on those days. A task with many open steps counts as more than one.
- Prefer finishing a day early to piling everything on the goal date.
- If the work does not fit before a goal, do not squeeze it: say which tasks do not fit and ask whether to move the goal or drop something.
- Dates are calendar days. Add `dueTime` only when the user gives a time.

## Step 4: show the plan, then write it

Show a table sorted by date, id and title on every row:

| Due | Task | Why this day |
|---|---|---|
| 2026-12-24 | MS-42 Spitter fires too often | goal this week, nothing before it |
| 2026-12-26 | MS-43 Spitter range | waits for MS-42 |

Ask once: `Apply` / `Change some` / `Cancel`. On Apply, write all dates in parallel `update_task` calls (`dueDate`), then report how many tasks got dates and the last date in the plan.

## Later

When a task runs late, or the user finishes early, offer to replan the tasks after it. Do not move dates on your own.
