---
name: sidecar-agent
description: Use when the user wants a task that can be fully described in writing to be done alongside this session, with no chat while it runs, so that the user and this session can go on with other work meanwhile; when the user wants such a task, or several at once, to run on a particular Claude account or token of theirs, such as when they ask to run a task on another of their accounts; and when the user asks about the usage of those accounts' tokens or wants to manage the tokens, including recording which token to use for which work. Do not use it for work that needs this conversation's context beyond what a prompt can carry, or that needs answers from the user while it runs.
---

# Hand a task to Claude Code running on another token

This skill hands a task to a separate Claude Code process (the child) that authenticates with one of the OAuth tokens the user has registered. The task then runs on that token's account, alongside this session. Each run spends that account's usage, and possibly its money. Hand a task off only when the user asks for a hand-off or for a particular account, or when instructions the user keeps for you, such as an instruction file, allow it. A request to run work in parallel is not enough: ask the user whether to hand the task off and on which account.

The child does not know this conversation and cannot ask questions. Hand it only tasks whose goal and inputs you can state in writing. Write into the prompt everything it needs: the goal, where the materials and data are, and the form of the result.

The command is the Python 3 script `scripts/sidecar-agent` under this skill's base directory, the folder that holds this SKILL.md. Run it with `python3` and the script's full path. If your environment does not tell you the base directory, search your home folder's `.claude` and `.agents` folders and the current repository for a path ending in `sidecar-agent/scripts/sidecar-agent`. The command needs a shell and the Claude Code CLI as `claude` on `PATH`; where either is missing, tell the user instead of attempting the task this way.

The command keeps the user's tokens in a file of its own; do not read that file. `list` shows each token's name, its note, and whether `run` may use it (usable or unusable). Only the user can register a token.

## Running a task

Write the prompt to a file and run:

```sh
python3 <skill base directory>/scripts/sidecar-agent run \
  --model <model> --cwd <working directory> --title <task title> -f <prompt file>
```

- `--model` and `--cwd` are required. `--model` takes any model name that `claude --model` accepts; choose it for the weight of the task. Without `-f`, or with `-f -`, the command reads the prompt from standard input.
- The child works in the `--cwd` directory, with the user's Claude Code configuration (settings, skills, plugins) and that directory's project configuration. It runs in Claude Code's `auto` permission mode unless you pass `--permission-mode`. Nobody watches the child or answers it, so any action that would ask for permission is denied, and you pass a looser permission mode only when the user asks for it. The child does not receive environment variables whose names start with `CLAUDE` or `ANTHROPIC_`, except `CLAUDE_CONFIG_DIR`; if the task needs one of them, say so to the user.
- `--title` is optional. It names the usage record, the output folder and the child's session; without it, the first line of the prompt is used.
- `--account <name>` picks the token by the name `list` shows. Without it, the command uses the first usable token in the order `list` shows and does not read the notes, so always choose the token yourself and pass it with `--account`:
  - When the user named an account, use it, whatever its note says.
  - Otherwise, read the notes with `list`. A note is the user's own free-text description of the token and can say for which work to use the token. Judge from the meaning of its words whether it names the task's kind of work, or rules the task out by saying to avoid that kind of work or by naming other kinds of work and not this one. An empty note rules out nothing. Take the first usable token, in list order, whose note names the task's kind of work; if none does, the first usable token whose note does not rule out the task. When you cannot tell how a note bears on the task, ask the user.
  - When every usable token's note rules out the task, ask the user which token to use.
  - Notes only decide which token runs a task that is to be handed off. They do not allow a hand-off the user has not allowed, and they do not make an unusable token usable.
- `--accept-messages` lets the running child take messages from other Claude Code sessions, so that you can change its course while it works. It must be given when the run starts, and it works with `--resume` too. Send the messages to the session name the command prints to standard error when the run starts (`session_name` in the JSON output). The child reads messages between its steps, so a message sent after it finished is not read. Any session on this machine can then send the child instructions, so pass the option only when the run needs it, and only when your environment can send such messages (in Claude Code, the `SendMessage` tool). Otherwise follow up with `--resume` after the run ends.
- The command waits until the child ends. There is no time or spending limit unless you pass `--timeout` or `--max-budget-usd`.
- When the run starts, the command prints the session ID and the output folder to standard error, so that you can follow or stop a run in the background. When the run ends, it prints the result text to standard output, and to standard error a line with the outcome, the token name, the session ID and the output folder, then a line on usage. With `--json`, standard output is one JSON object with the keys `status`, `token`, `attempt`, `run_dir`, `session_id`, `session_name`, `cost_usd`, `duration_ms`, `num_turns`, `limits`, `token_recent` and `result`. The usage line gives three values, which the JSON holds under the key in parentheses: the run's estimated cost (`cost_usd`), the token's runs and estimated cost through this command in the last 5 hours and the last 7 days (`token_recent`), and the account's usage windows, that is, how much of its 5-hour and 7-day usage limits is used (`limits`, `null` when the child's output did not report them). `references/tokens-and-usage.md` says what these values cover.
- The output folder (`run_dir`) keeps the prompt (`prompt.md`), the child's output for each attempt (`attempt-<n>.jsonl`, written as the child works), its error output when there was any (`attempt-<n>.stderr.log`), the result (`result.md`) and the JSON object above (`summary.json`).
- Exit codes, with the `status` value of each, and what to do:
  - 0 (`ok`): the run finished. Check what the child changed in the working directory before you rely on it, with version control where the directory has it. Tell the user what changed, which token ran the task and its estimated cost, and how much of the account's usage windows is used when the run reported them.
  - 1 (`error`): the run stopped with an error. Read `attempt-<n>.stderr.log` and the end of `attempt-<n>.jsonl` in the output folder. Run again only when you can see that the prompt caused the error and you have fixed it; otherwise report the error to the user.
  - 2: wrong arguments, no usable token, or a session that is still running. No child was started, and the command prints only a message to standard error, without JSON. For wrong arguments, the message names the problem; fix the call. For a running session, wait until its run ends. For no usable token, the message says how to register one; pass those instructions to the user.
  - 3 (`limit`): the account reached its usage limit. Tell the user.
  - 4 (`auth`): authentication failed; the token may have expired or been revoked. Tell the user which token failed, so that they can register it again or mark it unusable.
  - 5 (`stopped`): the run was stopped with `stop`. Tell the user how far it got, from its output; `references/following-up.md` says how to continue it.
  - With 2, 3 or 4, do the task in this session instead only if the user agrees, because the user chose to spend another account's usage on it.
- A run can take many minutes. If your environment can run a command in the background and tell you when it ends, run it that way and keep working. Otherwise run it in the foreground. If your shell tool stops commands after a time limit, pass a `--timeout` (in seconds) below that limit, so that the command ends on its own terms and records the run.
- Do not let a child write files that this session or another child is changing at the same time, because their writes would overwrite each other.
- `run --help` lists the other options, such as the effort level.

## Following up on a run

To continue a run's conversation after it ended (`--resume`), to follow a run's progress, or to stop a run, read `references/following-up.md`.

## Token usage and management

To check how much each token was used and how much of each account's usage windows is used, or to manage the user's tokens, including when no usable token is registered, read `references/tokens-and-usage.md`. Change the user's tokens only when they ask, and never handle token values yourself.
