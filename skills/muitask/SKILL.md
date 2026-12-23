---
name: muitask
description: Keep the user's MuiTask backlog (muitask.com, reached through its MCP server) in step with the work in any project. Use it whenever a task, the backlog, MuiTask, a folder, list, tag or checklist comes up; before starting a fix or change (find the matching task and mark it started); when opening a PR or finishing work (link it, mark it done); when a new problem turns up while working; when adding tasks from a conversation; and when the user asks to clean up, sync, tag, organize or schedule the backlog, find tasks that are done but not marked, find vague tasks, or set due dates. Examples - "which tasks are unclear", "sync my tasks", "what's already done", "tidy up my tasks", "plan due dates", "task ไหนไม่ชัด เอามาถาม", "เช็คว่า task ไหนเสร็จแล้ว", "จัดระเบียบ task", "ติด tag ให้หน่อย", "ช่วยวางแผน due date".
---

# MuiTask

MuiTask is the user's task backlog: folders, lists, sections and tags they made themselves. These notes say how to reach it, how to talk about tasks, and how to keep it true while you work. The longer workflows live in `references/` and are read only when needed.

The goal behind every rule here: the user should be able to trust the backlog without checking it. A task left open after the work merged, or a fix done with no task, costs them a check later.

## 1. Reaching the server

- The tools come from the MuiTask MCP server. The server name is whatever the user gave it, so the tools look like `mcp__<server>__list_tasks`. They are usually deferred: find them once with `ToolSearch` (query `list_areas list_tasks get_task update_task`), then load every schema you expect to need in one `select:` call.
- Tools: `list_areas`, `list_tasks`, `get_task`, `add_task`, `add_tasks`, `add_group`, `update_task`, `complete_task`, `toggle_step`, `set_kind_look`. There is no delete tool on purpose: deleting stays in the web app.
- If two MuiTask servers show up (often a `localhost` dev copy and the real one), use the one that answers with real data and say once which one you used.
- If no server answers, tell the user the backlog is unreachable. Never skip the backlog step silently: they rely on it being current.
- Not set up yet, or the server answers 401? The plugin brings the server along: ask the user to run `/mcp`, pick the MuiTask server and sign in. Without the plugin, point them to the README of this skill.

## 2. The model

- The app says folder > list > section, plus tags. The API says `area` > `group` > `layer`, plus `kind`. When the user says one word, use the matching field. A tag is a label from the folder's own tag list, not a level under a section. Any level may be empty.
- Call `list_areas` before adding, moving or tagging: it has the real names of lists, sections, tags and statuses. Never guess a name. Names may carry a hint in brackets, e.g. `UXUI (screens, HUD)`: pass the part before the bracket, read the hint to choose.
- Every task has an id such as `MS-42` (folder prefix + number). Use it wherever a tool asks for a slug.
- Status: `todo`, `waiting` (fill `waitingOn`), `done`, or one of the folder's own statuses from `list_areas` (e.g. `Doing`, `Testing`). A folder status means started but not finished. Status says how far a task is; a tag says what sort of task it is.
- Steps are a short checklist (title and done). Anything with its own date or its own discussion should be its own task, linked with `waitsFor`.
- `waitsFor`: must be done first. `relatedTo`: worth reading together (same folder). `refs`: files, branch, commit. `links`: URLs such as the PR.
- Shared folders (`shared: true`) have members; tasks there may have an `assignee`. Do not change an assignee unless asked.
- Repeating tasks: `complete_task` moves them to the next date instead of closing them.

## 3. Talking about tasks

- **Always give the id and the title together**, e.g. `MS-42 Spitter fires too often`. An id alone means nothing to the user and makes them open the app to follow you. This holds in chat, in AskUserQuestion questions and options, and in summaries.
- When a task has steps, say how many are done (`3/7 steps`) and name the open ones that matter. The title alone often hides what is left.
- Talk in the user's language. Write task titles and details in the language the task already uses, so the backlog reads as one voice.
- Ask with AskUserQuestion, not a list of questions in chat: up to 4 questions per call, 2 to 4 concrete options each, recommended first. Each question stands alone: say what the task is and what the project does now.

## 4. Writing in tasks

- Dates are absolute, `YYYY-MM-DD`.
- When adding to a detail, keep what is still true and append the new part with its date. Do not rewrite the user's words away.
- Put refs to code, config or docs (path, constant name) in `refs` or the detail, so the next session can act without searching.
- Never record a decision the user did not make. Write open points as open ("still to decide: ...").
- `links` and `steps` replace the whole list: read the task first and send the old entries back with the new one.

## 5. Keeping the backlog in step while you work

This runs on its own during any coding task. It is not something the user has to ask for.

1. **Before starting a change**: find the folder for this project (from the repo name, or the project's CLAUDE.md; ask once if unclear and suggest recording the answer in CLAUDE.md). `list_tasks` with status `open` and look for a task that matches. Read it with `get_task`: its detail may hold decisions you would otherwise ask again.
   - Found: set it to the folder's "started" status if it has one (`Doing` or similar), and say so in one line (`MS-42 Spitter fires too often -> Doing`).
   - Not found: add one (right list, short title, detail with context and date, refs) and tell the user in one line. Small chores inside a bigger task (a typo, a rename) do not need their own task.
2. **Branch and PR**: put the task id in the branch name when you create one (`fix/ms-42-spitter-rate`) and in the PR title. Then write the branch into `refs` and the PR URL into `links` (label `PR #12`). This is what lets a later session tell whether the work reached main.
3. **While working**: tick steps with `toggle_step` as they finish. A new problem found out of scope becomes its own task (one line to the user). Waiting on the user or someone else: status `waiting` with `waitingOn`.
4. **Finishing**:
   - Work goes straight to the main branch, or the PR is merged into it: append a dated note to the detail (what was done, PR or commit), then `complete_task`.
   - PR opened but not merged: keep it open, in the folder's review status if one exists (`Testing`, `Review`), else leave the status. It is closed later by the sync check when the PR merges.
   - Never close a task on "the code is written". Done means merged into the default branch, or the user said it is done.

## 6. Workflows on request (read the reference first)

| The user asks... | Read |
|---|---|
| sync, "what's already done", tasks done in another session or by hand, PR/branch status | `references/sync-check.md` |
| vague tasks, "clarify", "go through my backlog and ask me" | `references/clarify.md` |
| tidy up, tag, organize, duplicates, tasks with many steps | `references/organize.md` |
| plan, due dates, schedule, "by when" | `references/schedule.md` |

Also run a **light sync check** (section "Light check" in `references/sync-check.md`) the first time the backlog comes up in a session. The user often finishes work by hand or in another session without updating the backlog, and catching it early is cheap.
