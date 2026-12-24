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

## 1. Install

```
/plugin marketplace add Rinriku69/muitask-skill
/plugin install muitask@muitask
```

This installs the skill and connects the MuiTask server (`https://muitask.com/api/mcp`) in one go. The first time Claude uses MuiTask, run `/mcp`, pick the muitask server and sign in with your MuiTask account in the browser. No API key to copy. You can see and disconnect the apps you allowed in MuiTask under **Settings > Connections**.

Updates come with `/plugin marketplace update`.

### Already connected with an API key?

If you added MuiTask earlier with `claude mcp add ... --header "x-api-key: ..."`, you now have two MuiTask servers. Remove the old one with `claude mcp remove muitask` (add `--scope user` if you added it for all projects), or keep it and the skill uses whichever answers.

### Without the plugin system

- Skill only: copy `skills/muitask` into `~/.claude/skills/` (all projects) or `.claude/skills/` of one project.
- Server only: `claude mcp add --transport http --scope user muitask https://muitask.com/api/mcp`, then `/mcp` to sign in.
- Tools that cannot sign in can still use an API key from **Settings > API keys** in MuiTask: `--header "x-api-key: mt_your_key"`.

## 2. Other AI apps

The MuiTask server works with any app that supports remote MCP servers with sign-in (OAuth), such as ChatGPT, Claude, Codex, Gemini CLI, Grok Build and VS Code: add `https://muitask.com/api/mcp` as a server and sign in. Step-by-step setup for each app: https://muitask.com/connect

The skill works in other apps too:

- Claude (web and desktop) and ChatGPT: download [muitask-skill.zip](https://github.com/Rinriku69/muitask-skill/releases/latest/download/muitask-skill.zip) and upload it as a skill.
- Codex and Grok Build: copy `skills/muitask` into `~/.agents/skills/`.
- Gemini CLI: `gemini skills install https://github.com/Rinriku69/muitask-skill.git --path skills/muitask`
- VS Code: run Chat: Install Plugin From Source with this repository. It adds the server and the skill together.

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

## Data sent to other services

- MuiTask (`muitask.com`): the tasks Claude reads and writes for you. See the [privacy policy](https://muitask.com/privacy).
- GitHub, only if you use the GitHub CLI: to check whether work is merged, Claude looks up your pull requests by link, branch, task id or words from a task title. It uses your own `gh` login.

## License

MIT
