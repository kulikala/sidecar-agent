# sidecar-agent

sidecar-agent lets your coding agent hand a task to Claude Code running alongside your session, with no chat, on a Claude account you choose. It also keeps track of how much each account was used.

## When to use it

- **A task can run on its own.** A task such as writing tests for a module, translating a set of documents or reviewing a folder needs no conversation with you once it is described. The agent hands it off and goes on with other work in your session, and it can hand off several such tasks at once.
- **The task belongs to a particular account.** If you have more than one Claude account, such as a seat on your team's plan and a personal plan, you choose the account each task runs on, for example the team seat for the team's projects.
- **You want to see how much each account was used.** The command shows how many tasks each account ran and their estimated cost, by account, model or day. Each run also reads how much of the account's 5-hour and 7-day usage limits is used and when each resets.

It does not suit work that depends on what you and the agent have discussed beyond what a written prompt can carry, or work that needs your answers while it runs: the run cannot see your conversation and cannot ask you anything.

## How it works

It consists of two parts:

- a skill: instructions that agents which read skills, such as Claude Code, load when a request matches. It tells the agent when to hand a task off and how to write a prompt that a run with no access to your conversation can work from;
- the `sidecar-agent` command, a Python script inside the skill, which keeps your list of tokens, starts the runs and records their usage.

You register your tokens once with the command. To hand off a task, the agent writes the prompt to a file and runs the command, which:

1. picks a token: the one named with `--account`, or else the first usable token in the order `list` shows (a token is usable from registration until you mark it unusable with `disable`); the agent passes `--account` with the token it chose from the notes you wrote for your tokens, as [Registering tokens](#registering-tokens) describes;
2. runs `claude -p` with the model and in the working directory the agent chose, authenticated with that token, and waits for it to end;
3. prints the result and the run's session ID, keeps the prompt, the run's output (written as it works) and the result in an output folder, and adds a usage record with the token name, model, token counts, estimated cost and, when the run's output reports them, the account's usage windows.

## Example

`info` prints one registered token, with the value masked. It shows the token's runs and estimated cost through the command, from the usage records, and how much of its Claude account's 5-hour and 7-day usage limits was used as of its latest run:

```sh
python3 <skill folder>/scripts/sidecar-agent info work
```

```text
name: work
value: sk-ant-oat01-****Ab3x
state: usable
note: team plan
runs: 12
estimated cost: 4.2810 USD
last 5 hours: 2 runs, 0.6120 USD
last 7 days: 9 runs, 3.1044 USD
last run: 2026-12-08T15:02:11+00:00
usage windows as of 12-08 15:09:
  5-hour: 23% (resets 12-08 18:00)
  7-day: 81% (resets 12-11 09:00, near the limit)
```

The skill does not put the command on your `PATH`; [Running the command yourself](#running-the-command-yourself) shows how to find the skill folder and set up a shorter name.

## Supported environments

| Environment | Status |
|---|---|
| Claude Code on macOS | Yes (tested with Claude Code 2.1.339) |
| Claude Code on Linux | Expected to work, not tested |
| Claude Code on Windows | No: the command uses file locking that Windows does not have |
| Codex, Cursor, GitHub Copilot and other agents that read skills and can run shell commands | Expected to work where Claude Code is installed, not tested |
| Claude apps (claude.ai on the web, desktop and mobile) and Cowork | No: the command needs a shell and the Claude Code CLI |

## Requirements

- Python 3.8 or later. The command uses only the standard library.
- The Claude Code CLI, as `claude` on your `PATH`. Older versions of Claude Code may lack options that the command passes to `claude`.
- An OAuth token for each Claude account you want to use. Run `claude setup-token` and sign in to the account when it asks; it prints a long-lived token for that account. Repeat for each account.

> [!IMPORTANT]
> Register only tokens for accounts that you own or are allowed to use, and use them within the terms of your Claude plan. The command stores the token values in plain text, in a file that only your user account can read and write. Anyone who can read that file can use your accounts.

## Installation

Use one method only, so the skill is not installed twice. For Claude Code or another agent that reads skills, use `npx skills add`, `gh skill install` or `npx openskills install`: they install the same skill, so pick the tool you have (`npx` comes with Node.js; `gh` is the GitHub CLI). `npx skills add` and `gh skill install` install into your home folder, so the skill works in every project; `npx openskills install` installs into the current repository only. In Claude Code you can install sidecar-agent as a plugin instead, which also installs into your home folder.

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

The skill is not offered for the Claude apps and Cowork, because the command cannot run there.

### Uninstalling

Remove the skill with the tool you installed it with. The registered tokens and the usage records stay in `~/.sidecar-agent/` (see [Configuration](#configuration)); delete that folder to remove them.

## Usage

### Running the command yourself

The command is the file `scripts/sidecar-agent` in the skill's folder, run with `python3`. The agent finds the command through the skill, so you need its path only to run the command yourself, such as to register tokens. The skill's folder depends on the installation method; for Claude Code, `npx skills add -g` puts it at `~/.claude/skills/sidecar-agent/`. This command looks for the script in the folders where the installation methods put skills for Claude Code (your home folder's `.claude` and `.agents` folders, and the current repository):

```sh
find ~/.claude ~/.agents . -path '*/sidecar-agent/scripts/sidecar-agent' 2>/dev/null
```

An alias saves typing. With the folder that `npx skills add -g` uses, it is:

```sh
alias sidecar-agent='python3 ~/.claude/skills/sidecar-agent/scripts/sidecar-agent'
```

The plugin keeps a separate folder for each version, so after updating the plugin, find the script again and update the alias. The commands below assume such an alias. `sidecar-agent --version` prints the version of the command the alias runs.

### Registering tokens

First run `claude setup-token`, sign in to the account the token is for when it asks, and copy the token it prints. Then register the token with `add`, giving it a name. Do this yourself in a terminal rather than asking your agent, so that the token value does not pass through your conversation with the agent. Run in a terminal, the command asks for the value at a prompt that hides what you type. A copied token can span several lines, so the command reads until an empty line: paste the token, then press Enter until the command prints the name it registered (once if the pasted text ends with a line break, twice if not):

```sh
sidecar-agent add work --note "team plan"
```

When standard input is a pipe or a file, the command reads the value from there instead, to the end of the input.

Without a name, the name is made from the last 4 characters of the value. Besides the value alone, `add` accepts a `CLAUDE_CODE_OAUTH_TOKEN=value` line, optionally after `export`, as in a shell file that sets the variable; lines in the input that start with `#` become the note, unless you give `--note`. The value may be split over several lines or contain spaces, as happens when you copy a long token that the terminal wrapped over several lines; `add` joins the lines that follow the start of the value, up to the next `#` line, and drops the spaces. `add` refuses input that holds more than one value, and a value that is already registered.

To keep a token registered but stop `run` from using it, mark it unusable with `disable`; `enable` marks it usable again.

A note is free text that describes the token, and it can also tell your agent for which work to use the token, in plain words. When you ask your agent to hand off a task without naming an account, the agent runs `list` to read the notes and decides, from its own reading of their words and of the task, which tokens fit:

- It uses the first usable token, in list order, whose note names that kind of work.
- If no note names it, it uses the first usable token whose note does not rule the task out. A note rules a task out when it says to avoid that kind of work, or names other kinds of work and not this one. A token without a note rules nothing out.
- If every usable token's note rules the task out, or the agent cannot tell, it asks you in your conversation with it before handing the task off.

After the run, the agent tells you which token ran the task. `note` replaces a token's whole note, which you can also set with `add --note`:

```sh
sidecar-agent note work "For client projects under ~/work. Not for personal tasks."
```

You can also tell your agent which token to use for which work and ask it to write that into the note; naming a token for one task does not change its note. The agent reads the current note, writes it back with `note` together with your new words, dropping the parts they contradict, and shows you the result. A note only decides which token runs a task the agent is handing off: it never makes the agent hand off a task, and a token marked unusable with `disable` stays unusable whatever its note says. When you run `sidecar-agent run` yourself without `--account`, the command uses the first usable token and does not read the notes.

### Handing a task to Claude Code

Once the skill is installed, ask the agent to hand a task off, naming the account if you want a particular one; it writes the prompt and runs the command. You can also run a task yourself:

```sh
sidecar-agent run --model sonnet --cwd ~/projects/site --title "fix links" -f prompt.md
```

`--model` takes any model name that `claude --model` accepts, and `--cwd` is the directory the run works in; both are required for a new run. The run cannot ask questions, so the prompt has to state the goal, where the materials are, and the form of the result. The run can read and change files in that directory. It uses Claude Code's `auto` permission mode unless you pass `--permission-mode` with another of Claude Code's permission modes. Any action that would still ask for permission is denied, because nobody is there to answer. `run --help` lists the other options, such as the effort level, a spending limit and a time limit.

With `--accept-messages`, a run also takes messages from other Claude Code sessions on your machine while it runs, so your agent can add instructions midway, where it can send messages to other sessions. The option has to be given when the run starts, and it works with `--resume` too. The command prints the session name to send the messages to. The run reads them between its steps, so a message sent after it finished is not read. Any session on your machine can then send the run instructions, so the option is off unless you pass it.

Each run has a session ID, which the command prints when the run starts and ends. To ask for corrections or a next step in the same conversation after the run ended, pass the session ID to `--resume` with a prompt that holds only the follow-up:

```sh
sidecar-agent run --resume <session ID> -f follow-up.md
```

The follow-up runs in the earlier run's directory, with its model and token unless you pass `--model` or `--account`, and keeps the same session ID. Each follow-up counts as a run of its own in the usage records. It rereads the earlier conversation, so it costs more than a fresh run of the same size.

While a run is going, its output folder holds its output so far, one Claude Code stream event per line, so you or your agent can follow what it is doing. `sidecar-agent stop <session ID>` stops the run and keeps the conversation up to that point.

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

Each run reads the usage windows of the token's Claude account from Claude Code's output: how much of the 5-hour and 7-day usage limits is used, when each resets, and whether Claude Code marks the account as near or at the limit. The windows cover all of the account's use, including use outside this command. The costs, by contrast, count only runs of this command.

- At the end of each run, the command prints the run's estimated cost, the token's estimated cost through the command in the last 5 hours and 7 days, and the windows the run read.
- `list` shows each token in a few lines, numbered in list order: its mark, note, totals, cost in the last 7 days, and the windows as of its latest run that reported them, each as a bar with the time left until it resets. `info <name>` shows one token, with its cost in the last 5 hours as well. After a window's reset time, both show only that it has reset, because only a new run reads the window again.
- `usage` sums the usage records by token name, or by model or day with `--by model` or `--by day`; `--since YYYY-MM-DD` limits the period. The costs are the estimates that Claude Code reports at the end of each run.

### Managing tokens

| Subcommand | What it does |
|---|---|
| `add [name]` | Register a token |
| `rename <old> <new>` | Rename a token; earlier usage records keep the old name |
| `note <name> <text>` | Replace the note; [Registering tokens](#registering-tokens) says how your agent uses notes to choose a token |
| `enable <name>`, `disable <name>` | Mark a token usable or unusable |
| `move <name> <position>` | Move a token to another position in the list; without `--account`, `run` uses the first usable token in this order |
| `remove <name>` | Remove a token from the list |

## Configuration

The command keeps its files in `~/.sidecar-agent/`. Set the environment variable `SIDECAR_AGENT_HOME` to use another folder.

| File or folder | Contents |
|---|---|
| `tokens.json` | The registered tokens: name, value, note, mark and the time each was added. Only your user account can read and write it (mode 600); the command refuses to run if others can read it, and says which `chmod` command fixes it |
| `usage.jsonl` | One usage record per attempt of `run` |
| `runs/` | One output folder per run, with the prompt, the run's output, its error output, the result and a summary in JSON. `run --out` puts a run's output elsewhere |

The run gets your environment variables, except those whose names start with `CLAUDE` or `ANTHROPIC_`. Removing them makes the run authenticate with the token rather than an API key, and keeps the variables of the session that started it out of the run. `CLAUDE_CONFIG_DIR` is kept, so the run reads the same Claude Code configuration as you.

## License

[MIT](LICENSE)
