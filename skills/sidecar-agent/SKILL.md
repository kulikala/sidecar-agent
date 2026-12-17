---
name: sidecar-agent
description: Use when the user wants a task that can be fully described in writing to be done alongside this session, with no chat while it runs, so that the user and this session can go on with other work meanwhile; when the user wants such a task, or several at once, to run on a particular Claude account or token of theirs, such as when they ask to run a task on another of their accounts; and when the user asks about the usage of those accounts' tokens or wants to manage the tokens, including recording which token to use for which work. Do not use it for work that needs this conversation's context beyond what a prompt can carry, or that needs answers from the user while it runs.
---

# Hand a task to Claude Code running on another token

This skill runs a task in a separate Claude Code process (the child) that authenticates with one of the OAuth tokens the user has registered. The task runs on that token's Claude account, alongside this session, and spends that account's usage, and possibly its money.

## When to hand a task off

Hand a task off only when the user asks for a hand-off or for a particular account, or when instructions the user keeps for you allow it. A request to run work in parallel is not enough: ask the user whether to hand the task off and on which account.

The child does not know this conversation and cannot ask questions. Hand it only tasks whose goal, inputs and form of result you can state in writing, and put all of that in the prompt.

## The command

The command is the Python 3 script `scripts/sidecar-agent` in the folder that holds this SKILL.md; run it with `python3` and the script's full path. It needs a shell and the Claude Code CLI as `claude` on `PATH`; without either, tell the user instead.

The command keeps the user's tokens in a file of its own. Never read that file or handle a token value yourself: only the user registers tokens, so that no value passes through this conversation. Change the user's tokens, notes included, only when they ask. `references/tokens-and-usage.md` covers checking usage and managing tokens.

## Choosing the token

Choose the token for every new run and pass it with `--account <name>`, because without it the command takes the first usable token in list order and does not read the notes.

- When the user named an account, use it, whatever its note says; if it is unusable, tell the user instead of choosing another.
- Otherwise, read the notes with `list`, which shows the tokens in list order with their notes and whether each is usable (only the user decides which tokens are usable). A note is the user's free-text description of the token and can say for which work to use it. Judge from the meaning of its words whether it covers the task (it names work, a project or a folder that includes the task), or rules the task out (it says not to use the token for such work, or names only other work). An empty note rules out nothing. Take the first usable token, in list order, whose note covers the task; if none does, the first usable token whose note does not rule the task out.
- When every usable token's note rules the task out, or you cannot tell how a note bears on the task, ask the user.
- Notes only decide which token runs a task that is to be handed off. They do not allow a hand-off the user has not allowed, and they do not make an unusable token usable.

## Running a task

Write the prompt to a file and run `run --model <model> --cwd <working directory> --account <name> -f <prompt file>`, adding `--title <title>` to name the run. `--model` takes what `claude --model` takes; choose it for the weight of the task.

- The child works in the `--cwd` directory with the user's Claude Code configuration. It runs in Claude Code's `auto` permission mode, and nobody answers it, so any action that would ask for permission is denied. Pass a looser `--permission-mode <mode>` only when the user asks for it. `--add-dir <directory>` gives it another directory, and `--effort <level>` sets its effort level.
- The child does not receive environment variables whose names start with `CLAUDE` or `ANTHROPIC_`, except `CLAUDE_CONFIG_DIR`. If the task needs one of them, tell the user.
- You may start several runs at once. Do not let a child write files that this session or another child is changing at the same time, because their writes would overwrite each other.
- A run has no time or spending limit unless you pass `--timeout <seconds>` or `--max-budget-usd <USD>`, and can take many minutes. Run it in the background when your environment can tell you when it ends. If your shell tool stops commands after a time limit, pass `--timeout` below that limit, so that the command ends on its own terms and records the run.
- `--accept-messages` lets any session on this machine send the running child instructions. Pass it only when the run needs it and your environment can send messages to other Claude Code sessions; `references/following-up.md` says where to send them. Otherwise follow up with `--resume` after the run ends.
- `--json` prints the outcome as one JSON object instead of text.

## When the run ends

Act on the command's exit code. Its messages say what went wrong; the output folder it printed holds the child's output and error output.

- 0, the run finished: check what the child changed in the working directory before you rely on it, with version control where the directory has it. Tell the user what changed, which token ran the task, its estimated cost, and the usage limits when the run reported them.
- 1, error: run again only when you can see that the prompt caused the error and you have fixed it; otherwise report the error.
- 2, no child was started: fix wrong arguments, wait for a session that is still running, or relay to the user the command's message on how to register a token.
- 3, the account reached its usage limit, or 4, the token failed to authenticate because it expired or was revoked: tell the user which token, so that they can wait, register it again or mark it unusable.
- 5, the run was stopped with `stop`: tell the user how far it got; `run --resume` continues it.

With 2, 3 or 4, do the task in this session instead only if the user agrees, because the user chose to spend another account's usage on it.

## Following up on a run

To continue a run's conversation after it ended, send a running child instructions, follow a run's progress, or stop a run, read `references/following-up.md`.
