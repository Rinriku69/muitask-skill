# MuiTask skill for Claude Code

A Claude Code plugin that keeps your [MuiTask](https://muitask.com) backlog in step with the work Claude does in your projects.

With it installed, Claude:

- finds the matching task before a change, marks it started, and adds a task when none exists;
- puts the task id in branch names and PR titles, and links the PR on the task;
- closes tasks whose PRs are merged into main, and asks about tasks that look done (finished by hand or in another session) but are still open;
- always names tasks by id **and** title, e.g. `MS-42 Spitter fires too often`;
- tidies the backlog on request: tags, lists, duplicates, missing links, and tasks whose many steps hide work of their own (it offers to split them);
- asks you by when each piece of work should be finished, then lays out due dates for you to approve;
- goes through vague tasks with you and writes the answers back.

## 1. Connect MuiTask to Claude Code

1. In MuiTask, open **Settings** and create an API key (it starts with `mt_`).
2. Add the MCP server once, for all your projects:

   ```sh
   claude mcp add --transport http --scope user muitask https://muitask.com/api/mcp --header "x-api-key: mt_your_key"
   ```

3. Check it with `claude mcp list`, or `/mcp` inside Claude Code.

## 2. Install the skill

As a plugin (updates with `/plugin marketplace update`):

```
/plugin marketplace add Rinriku69/muitask-skill
/plugin install muitask@muitask
```

Or by hand: copy `skills/muitask` into `~/.claude/skills/` (all projects) or into `.claude/skills/` of one project.

## 3. Use it

It runs by itself while Claude works. You can also ask, in English or Thai:

| Ask | What happens |
|---|---|
| "sync my tasks", "what's already done?" | closes tasks with merged PRs, asks about the rest |
| "which tasks are unclear?" | asks you about vague tasks in rounds and writes the answers in |
| "tidy up my tasks", "tag my tasks" | suggests tags, lists, links and splits, applies what you approve |
| "plan due dates for this folder" | asks your goal dates and pace, then proposes a dated plan |

## Good to know

- Checking PRs needs the [GitHub CLI](https://cli.github.com) (`gh`), logged in. Without it Claude falls back to plain git, and only asks instead of closing.
- Claude cannot create tags or delete tasks through the API. It suggests new tags for you to add in the app.
- Tell Claude which folder belongs to a project once, and it will suggest writing that in the project's `CLAUDE.md`.

## License

MIT
