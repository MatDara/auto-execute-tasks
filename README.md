# auto-execute-tasks

Write the tasks and head to bed.

`/auto-execute-tasks` is a skill for AI coding agents such as Claude Code. You write a to-do list in a file called `TASKS.md`. The agent then works through every task on its own: it plans, writes the code, tests it, checks the result and writes a report. When you come back, you read the report.

## What it does

When you run `/auto-execute-tasks`, the agent:

1. Reads your task list in `TASKS.md`.
2. Plans the work and groups related tasks into batches.
3. Writes the code for each task.
4. Runs your project's tests, linters and build to check the work.
5. Moves finished, tested tasks from `TASKS.md` to `COMPLETED.md`.
6. Writes a full record of what it did into a new `documentation/` folder.

It does **not** ask you questions while it works. When something is unclear, it makes a sensible choice and writes down why.

It does **not** add comments to your code. It keeps code readable through clear names and puts explanations in the `documentation/` folder instead. Existing comments stay unless a task requires changing them.

### What it will never do

- Commit or push your code with Git.
- Deploy or publish anything.
- Throw away changes you already made.
- Skip your agent's permission prompts.

## Before you start

You need:

- **An AI coding agent** (like Claude Code or OpenCode) installed and working.
- **A project folder** that the agent can work in.
- **A backup of your project.** The agent changes files without asking. If your project uses Git, commit your current work first. Then you can undo anything you don't like. If you don't use Git, copy the project folder somewhere safe.

## Install

### 1. Download the skill

Pick one:

- **No terminal:** Open [github.com/MatDara/auto-execute-tasks](https://github.com/MatDara/auto-execute-tasks). Click the green **Code** button, then **Download ZIP**. Unzip the file.
- **With a terminal:** Run:

  ```
  git clone https://github.com/MatDara/auto-execute-tasks.git
  ```

Inside the download you'll find a folder named `auto-execute-tasks` that contains a file called `SKILL.md`. That inner folder is the skill.

### 2. Find the skills folder for your agent

Each agent looks for skills in a specific folder inside your project:

| AI coding agent | Skills folder inside your project |
|---|---|
| Claude Code | `.claude/skills/` |
| OpenAI Codex | `.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` |
| GitHub Copilot | `.github/skills/` or `.agents/skills/` |

If the folder doesn't exist yet, create it.

> **Can't see the folder?** Folder names that start with a dot (like `.claude`) are hidden by default. To show them:
> - **Windows:** In File Explorer, click **View**, then **Show**, then **Hidden items**.
> - **macOS:** In Finder, press `Cmd + Shift + .` (period).
> - **Linux:** In most file managers, press `Ctrl + H`.

### 3. Copy the skill folder

Copy the whole `auto-execute-tasks` folder (not just `SKILL.md`) into the skills folder from step 2.

For Claude Code, the result must look like this:

```
your-project/
├── .claude/
│   └── skills/
│       └── auto-execute-tasks/
│           └── SKILL.md
│
└── your-project-files/
```

For OpenAI Codex, it looks like this:

```
your-project/
├── .agents/
│   └── skills/
│       └── auto-execute-tasks/
│           └── SKILL.md
│
└── your-project-files/
```

**Tip for Claude Code:** To use the skill in all of your projects, put the folder in `~/.claude/skills/` (the `.claude` folder in your home folder) instead.

### 4. Restart your agent

If your agent was already open, close it and open it again in your project folder. This lets it find the new skill.

## Use

### 1. Create the task list

Type this into your agent:

```
/auto-execute-tasks
```

The first time, there is no `TASKS.md` yet. The agent creates an empty template in your project folder and stops. It doesn't change anything else.

### 2. Write your tasks

Open `TASKS.md` and replace the placeholder tasks with your own. Put each task under the section that fits its size:

- **Small Tasks:** Quick fixes that touch one or two files. Example: fix a typo on the login page.
- **Medium Tasks:** New small features or bigger improvements. Example: add a "forgot password" link.
- **Large Tasks:** Big features or major rework. Example: add user accounts to the whole app.

Each task gets its own `###` heading. Describe what you want and how you'll know it's done:

```markdown
## Small Tasks

### Fix the date format on the invoice page

Dates on the invoice page show as 2026-12-01. Show them as 01.12.2026 instead.

Done when: every date on the invoice page uses the DD.MM.YYYY format.
```

The clearer your task, the better the result. The agent can't ask you what you meant.

### 3. Run it

Type the command again:

```
/auto-execute-tasks
```

Now the agent does the work. This can take minutes or hours, depending on the number and size of the tasks.

> **Important:** Your agent may stop to ask for permission before it edits files or runs commands. While it waits, no work happens. If you want it to run overnight, set your agent's permissions so it can edit files and run commands in this project without asking. Check your agent's documentation for how to do this. Only do this in a project you have backed up.

If your agent has no slash commands, type `Use the auto-execute-tasks skill` instead. In Claude Code, this doesn't work: the skill only starts when you type `/auto-execute-tasks`, so it never starts by accident.

### 4. Check the results

When the agent is done, look at these files in your project:

| File | What's in it |
|---|---|
| `COMPLETED.md` | Tasks that are finished and tested. |
| `TASKS.md` | Tasks that are not finished yet, with their status. |
| `documentation/<date-and-time>/FINAL_REPORT.md` | **Start here.** A summary of everything the agent did, what passed and what's left. |
| `documentation/<date-and-time>/USER_TASKS.md` | Things only you can do, like creating an account or adding a password. Step-by-step instructions included. Only created when needed. |

Each run creates its own dated folder in `documentation/`, so older runs are never overwritten.

To continue, add new tasks to `TASKS.md` and run `/auto-execute-tasks` again.

## Usage and cost

A run uses a lot of your agent's usage limit, because the agent re-reads your project and its own notes many times.

One test run as an example:

| | |
|---|---|
| Setup | Claude Code, Claude Opus, effort `high`, a mid-sized Godot game project |
| Tasks | 4 (2 small, 2 medium) |
| Time | 22 minutes, of which about 9 minutes were spent waiting for tests |
| Usage | About 18% of the Claude Pro 5-hour limit, about 2-3% of the weekly limit |

This is one run. Your usage depends on the size of your project, the size of your tasks and the model you use.

**If you hit your usage limit during a run:** the agent stops, but its progress is saved. Finished tasks are already in `COMPLETED.md`, and the dated folder in `documentation/` records where it stopped. Wait until your limit resets, then start the agent again and type:

```
/auto-execute-tasks Resume the last execution
```

## Works with

auto-execute-tasks uses your other installed skills when they help with a task. Install them in the same skills folder.

[OpenSpec](https://github.com/Fission-AI/OpenSpec) is recommended for planning larger changes, but not required. Without it, the agent writes its own plans into the `documentation/` folder.

## License

[MIT](LICENSE). The shortest license that works.
