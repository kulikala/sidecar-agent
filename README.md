# sidecar-agent

sidecar-agent lets your coding agent, such as Claude Code, hand a task to a separate Claude Code process that runs alongside your conversation with the agent, with no chat, on a Claude account you choose. It also keeps track of how much each account was used.

Each account is reached through an OAuth token that `claude setup-token` prints for it, which you register once. A run on an account spends that account's usage, as if you used Claude Code with it.

## When to use it

- **A task can run on its own.** A task such as writing tests for a module, translating a set of documents or reviewing a folder needs no conversation with you once it is described. The agent hands it off and goes on with other work in your session, and it can hand off several such tasks at once.
- **The task belongs to a particular account.** If you have more than one Claude account, such as a seat on your team's plan and a personal plan, you choose the account each task runs on, for example the team seat for the team's projects.
- **You want to see how much each account was used.** The `sidecar-agent` command shows how many tasks each account ran and their estimated cost, by account, model or day. Each run also reports how much of the 5-hour and 7-day usage limits of the account's Claude plan is used and when each resets.

It does not suit work that depends on what you and the agent have discussed beyond what a written prompt can carry, or work that needs your answers while it runs: the run cannot see your conversation and cannot ask you anything.

## How it works

It consists of two parts:

- a skill: instructions that agents which read skills, such as Claude Code, load when a request matches. It tells the agent when to hand a task off and how to write a prompt that a run with no access to your conversation can work from;
- the `sidecar-agent` command, a Python script inside the skill, which keeps your list of tokens, starts the runs and records their usage. A run is one Claude Code process that the command starts for a task.

To get started, install the skill, register your tokens (see [Registering tokens](#registering-tokens)), and ask your agent to hand off a task.

Each time the agent hands off a task, it writes the prompt to a file and runs the command's `run` subcommand, which:

1. picks the token the agent passed with `--account`, which the agent chose from the notes you wrote for your tokens (see [Notes](#notes-which-token-runs-which-task)), or else the first usable token (one you have not marked unusable) in list order;
2. runs `claude -p` with the model and in the working directory the agent chose, authenticated with that token, and waits for it to end;
3. prints the result and the run's session ID, keeps the prompt, the run's output and the result in an output folder, and adds a usage record (see [Checking usage](#checking-usage)).

## Example

`list` shows your registered tokens with their values masked, their notes, how much of each account's 5-hour and 7-day usage limits was used as of its latest run, and the runs and estimated cost through the command:

```sh
python3 <skill folder>/scripts/sidecar-agent list
```

```text
2 tokens (2 usable), in the order `run` tries them without --account

1. work  usable  sk-ant-oat01-****Ab3x
   note    Team seat. For the team's projects under ~/work.
   5-hour  ██░░░░░░░░  23%  resets in 2h 42m (12-08 18:00)
   7-day   ████████░░  81%  near the limit  resets in 2d 17h (12-11 09:00)
           as of 9m ago (12-08 15:09)
   runs    12, last 9m ago; 4.2810 USD in all, 3.1044 USD in 7 days

2. personal  usable  sk-ant-oat01-****Q7mz
   note    Personal plan. Not for team work.
   limits  not read yet; a run reads them
   runs    none yet
```

A token is usable unless you mark it unusable with `disable`, and the list order, which `move` changes, is the order in which the agent considers tokens. The usage limits are as of each token's latest run that reported them, and the runs and costs count only runs through the command.

The skill does not put the command on your `PATH`; [Running the command yourself](#running-the-command-yourself) shows how to find the skill folder and set up a shorter name.

## Supported environments

| Environment | Status |
|---|---|
| Claude Code on macOS | Yes (tested with Claude Code 2.1.339) |
| Claude Code on Linux, including WSL on Windows | Expected to work, not tested |
| Claude Code on Windows | No: the command uses file locking that Windows does not have |
| Codex, Cursor, GitHub Copilot and other agents that read skills and can run shell commands | Expected to work where Claude Code is installed, not tested |
| Claude apps (claude.ai on the web, desktop and mobile) and Cowork | No: the command needs a shell and the Claude Code CLI |

## Requirements

- Python 3.8 or later. The command uses only the standard library.
- The Claude Code CLI, as `claude` on your `PATH`. Older versions of Claude Code may lack options that the command passes to `claude`.
- An OAuth token for each Claude account you want to use, which `claude setup-token` prints; [Registering tokens](#registering-tokens) gives the steps.

> [!IMPORTANT]
> Register only tokens for accounts that you own or are allowed to use, and use them within the terms of your Claude plan. The command stores the token values in plain text, in a file that only your user account can read and write. Anyone who can read that file can use your accounts.

## Installation

Use one method only, so the skill is not installed twice. The first three methods install the same skill and differ in the tool they need and where they put it.

| Method | For | Installs into | Needs |
|---|---|---|---|
| 1. `npx skills add` | Claude Code or another agent that reads skills | Your home folder, so the skill works in every project | Node.js |
| 2. `gh skill install` | Claude Code or another agent that reads skills | Your home folder | The GitHub CLI |
| 3. `npx openskills install` | Claude Code or another agent that reads skills | The current repository only | Node.js |
| 4. Claude Code plugin, which holds the same skill | Claude Code | Your home folder | Claude Code |

<details>
<summary>1. <code>npx skills add</code></summary>

Install the skill with the [`skills` CLI](https://github.com/vercel-labs/skills):

```sh
# Install
npx skills add kulikala/sidecar-agent --skill '*' -g

# Update
npx skills update -g
```

`--skill '*'` selects every skill in the repository, and `-g` installs into your home folder.

</details>

<details>
<summary>2. <code>gh skill install</code></summary>

Install the skill with the GitHub CLI's `gh skill` command (a preview feature):

```sh
# Install
gh skill install kulikala/sidecar-agent --all --scope user

# Update
gh skill update --all
```

`--all` selects every skill in the repository, and `--scope user` installs into your home folder.

</details>

<details>
<summary>3. <code>npx openskills install</code></summary>

Install the skill into the current repository with [OpenSkills](https://github.com/numman-ali/openskills), which also lists it in the repository's `AGENTS.md`:

```sh
# Install and list in AGENTS.md
npx openskills install kulikala/sidecar-agent -y
npx openskills sync -y

# Update and list in AGENTS.md
npx openskills update
npx openskills sync -y
```

`-y` skips the prompts.

</details>

<details>
<summary>4. Claude Code plugin</summary>

In Claude Code, run these two commands. The first registers the sidecar-agent repository as a plugin marketplace; the second installs sidecar-agent from it.

```text
/plugin marketplace add kulikala/sidecar-agent
/plugin install sidecar-agent@sidecar-agent
```

To update to the latest version, run these in a terminal and restart Claude Code:

```sh
claude plugin marketplace update sidecar-agent
claude plugin update sidecar-agent@sidecar-agent
```

</details>

### Uninstalling

Remove the skill with the tool you installed it with. The registered tokens and the usage records stay in `~/.sidecar-agent/` (see [Configuration](#configuration)); delete that folder to remove them.

## Usage

### Running the command yourself

The command is the file `scripts/sidecar-agent` in the skill's folder, run with `python3`. The agent finds the command through the skill, so you need its path only to run the command yourself, such as to register tokens. The skill's folder depends on the installation method. This command looks for the script in your home folder's `.claude` and `.agents` folders and the current repository, where the installation methods put skills for Claude Code:

```sh
find ~/.claude ~/.agents . -path '*/sidecar-agent/scripts/sidecar-agent' 2>/dev/null
```

An alias saves typing. With `~/.claude/skills/sidecar-agent/`, the folder that `npx skills add -g` uses for Claude Code, it is:

```sh
alias sidecar-agent='python3 ~/.claude/skills/sidecar-agent/scripts/sidecar-agent'
```

The plugin keeps a separate folder for each version, so after updating the plugin, find the script again and update the alias. The commands below assume such an alias. `sidecar-agent --version` prints the version of the command the alias runs.

### Registering tokens

Register each token yourself in a terminal rather than asking your agent, so that the token value does not pass through your conversation with the agent.

1. Run `claude setup-token`, sign in to the account the token is for, and copy the token it prints.
2. Run `add` with a name for the token, and a note if you like:

   ```sh
   sidecar-agent add work --note "Team seat. For the team's projects under ~/work."
   ```

3. Paste the token at the prompt, which hides what you type, and press Enter until the command prints the name it registered. A copied token can span several lines, so the command reads until an empty line.

<details>
<summary>Other input that <code>add</code> accepts</summary>

- Without a name, the name is made from the last 4 characters of the value.
- When standard input is a pipe or a file, the command reads the value from there, to the end of the input.
- Besides the value alone, `add` accepts a `CLAUDE_CODE_OAUTH_TOKEN=value` line, optionally after `export`, as in a shell file that sets the variable. Lines that start with `#` become the note, unless you give `--note`.
- A value split over several lines or containing spaces, as when the terminal wrapped a long token, is joined into one value.
- `add` refuses input that holds more than one value, and a value that is already registered.

</details>

#### Notes: which token runs which task

A note is free text that describes the token, and it can tell your agent, in plain words, for which work to use the token. When you ask your agent to hand off a task without naming an account, it runs `list`, reads the notes and the task, and decides:

- It uses the first usable token, in list order, whose note covers the task, by naming work, a project or a folder that includes it.
- If no note covers it, it uses the first usable token whose note does not rule the task out. A note rules a task out when it says not to use the token for such work, or names only other work. A token without a note rules nothing out.
- If every usable token's note rules the task out, or it cannot tell, it asks you before handing the task off.

The agent does not weigh usage limits when it chooses. After the run, it tells you which token ran the task. Change a note with `note <name> <text>`, which replaces the whole note, or tell your agent which token to use for which work and ask it to write that into the note; naming a token for one task does not change its note. A note only decides which token runs a task the agent is handing off: it never makes the agent hand off a task, and an unusable token stays unusable whatever its note says. Only the agent reads notes: `sidecar-agent run` without `--account` uses the first usable token.

### Handing a task to Claude Code

Once the skill is installed, ask the agent to hand a task off, naming the account if you want a particular one; it writes the prompt and runs the command. You can also run a task yourself:

```sh
sidecar-agent run --model sonnet --cwd ~/projects/site --title "fix links" -f prompt.md
```

`--model` takes any model name that `claude --model` accepts, and `--cwd` is the directory the run works in; both are required for a new run. The run cannot ask questions, so the prompt has to state the goal, where the materials are, and the form of the result. The run reads and changes files in that directory directly, with no copy or sandbox, so review its changes, with version control where the directory has it. It uses Claude Code's `auto` permission mode unless you pass another of Claude Code's permission modes with `--permission-mode`. Any action that would still ask for permission is denied, because nobody is there to answer. `run --help` lists the other options, such as the effort level, a spending limit and a time limit.

With `--accept-messages`, given when the run starts (a new run or a `--resume`), the run takes messages from other Claude Code sessions on your machine, so an agent that can send such messages can add instructions midway. The command prints the run's session name, which is the address other sessions send messages to; the session ID, by contrast, is what `--resume` and `stop` take. The run reads messages between its steps, so a message sent after it finished is not read. The option is off unless you pass it, because any session on your machine can then send the run instructions.

Each run has a session ID, which the command prints when the run starts and ends. To ask for corrections or a next step in the same conversation after the run ended, pass the session ID to `--resume` with a prompt that holds only the follow-up:

```sh
sidecar-agent run --resume <session ID> -f follow-up.md
```

The follow-up runs in the earlier run's directory, with its model and token unless you pass `--model` or `--account`, and keeps the same session ID. Each follow-up counts as a run of its own in the usage records. It rereads the earlier conversation, so it costs more than a fresh run of the same size.

While a run is going, its output folder, which the command prints when the run starts, holds its output so far, one JSON event per line as `claude -p --output-format stream-json` writes it, so you or your agent can follow what it is doing. When the run ends, the folder also holds the result, as `result.md`. `sidecar-agent stop <session ID>` stops the run and keeps the conversation up to that point.

The command exits with one of these codes:

| Code | Meaning |
|---|---|
| 0 | The run finished |
| 1 | The run stopped with an error |
| 2 | Wrong arguments, no usable token, or the session is still running; no run was started |
| 3 | The account reached its usage limit |
| 4 | Authentication failed; the token may have expired or been revoked |
| 5 | The run was stopped with `stop`; `--resume` continues it |

### Checking usage

Each run reads the usage windows of the token's Claude account from Claude Code's output: how much of the 5-hour and 7-day usage limits is used, when each resets, and whether Claude Code marks the account as near or at the limit. Claude plans also give Fable models (model names that contain `fable`) a weekly limit of their own, apart from the 7-day limit, and only a run on a Fable model reads it. The end of such a run shows that limit, and `list` and `info` keep showing it as of the last run on Fable, with the time of that run. The windows cover all of the account's use, including use outside this command, as of the run that read them. The costs count only runs of this command, and are the estimates that Claude Code reports at the end of each run.

| Where | What it shows |
|---|---|
| The end of each run | The run's estimated cost, the token's estimated cost through the command in the last 5 hours and 7 days, and the windows the run read |
| `list` | Every token, numbered in list order, with its note, its windows as of its latest run that reported them, and its runs and cost, as in the [Example](#example) |
| `info <name>` | One token in the same lines as `list`, adding its runs and cost in the last 5 hours and the time of its last run |
| `usage` | The usage records summed by token name, or by model or day with `--by model` or `--by day`; `--since YYYY-MM-DD` limits the period |

After a window's reset time, `list` and `info` show only that it has reset, because only a new run reads the window again.

### Managing tokens

| Subcommand | What it does |
|---|---|
| `add [name]` | Register a token |
| `rename <old> <new>` | Rename a token; earlier usage records keep the old name |
| `note <name> <text>` | Replace the whole note with the text; see [Notes](#notes-which-token-runs-which-task) |
| `note <name>` | Print the note |
| `note <name> --clear` | Remove the note |
| `enable <name>`, `disable <name>` | Mark a token usable or unusable; `run` does not use an unusable token, which stays registered |
| `move <name> <position>` | Move a token to another position in the list; without `--account`, `run` uses the first usable token in this order |
| `remove <name>` | Remove a token from the list |

To replace a token that expired or was revoked, remove it and register the new one under the same name.

## Configuration

The command keeps its files in `~/.sidecar-agent/`. Set the environment variable `SIDECAR_AGENT_HOME` to use another folder.

| File or folder | Contents |
|---|---|
| `tokens.json` | The registered tokens: name, value, note, usable or unusable mark, and the time each was added. Only your user account can read and write it (mode 600); the command refuses to run if others can read it, and says which `chmod` command fixes it |
| `usage.jsonl` | One usage record per Claude Code process that `run` starts; `remove` does not delete a token's records |
| `runs/` | One output folder per run, with the prompt, the run's output, its error output, the result and a summary in JSON. `run --out` puts a run's output elsewhere. The command does not delete old folders; delete those you no longer need |

The run gets your environment variables, except those whose names start with `CLAUDE` or `ANTHROPIC_`. Removing them makes the run authenticate with the token rather than an API key, and keeps the variables of the session that started it out of the run. `CLAUDE_CONFIG_DIR` is kept, so the run reads the same Claude Code configuration as you.

## License

[MIT](LICENSE)
