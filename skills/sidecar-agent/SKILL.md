---
name: sidecar-agent
description: Use when the user wants a task that can be fully described in writing to be done alongside this session, with no chat while it runs, so that the user and this session can go on with other work meanwhile; when the user wants such a task, or several at once, to run on a particular Claude account or token of theirs, such as when they ask to run a task on another of their accounts; and when the user asks about the usage of those accounts' tokens or wants to manage the tokens, including recording which token to use for which work. Do not use it for work that needs this conversation's context beyond what a prompt can carry, or that needs answers from the user while it runs.
---

# Hand a task to Claude Code running on another token

This skill runs a task in a separate Claude Code process (the child) that authenticates with one of the OAuth tokens the user has registered. The task then runs on that token's Claude account, alongside this session, and spends that account's usage, and possibly its money.

## When to hand a task off

Hand a task off only when the user asks for a hand-off or for a particular account, or when instructions the user keeps for you allow it. A request to run work in parallel is not enough: ask the user whether to hand the task off and on which account.

The child does not know this conversation and cannot ask questions. Hand it only tasks whose goal, inputs and form of result you can state in writing, and put all of that in the prompt.

## The command

The command is the Python 3 script `scripts/sidecar-agent` in this skill's folder, the folder that holds this SKILL.md; run it with `python3` and the script's full path. If your environment does not tell you the skill's folder, look in your home folder's `.claude` and `.agents` folders and in the current repository for a path ending in `sidecar-agent/scripts/sidecar-agent`. The command needs a shell and the Claude Code CLI as `claude` on `PATH`; without either, tell the user instead. `--help` on the command and on each subcommand lists the options.

The command keeps the user's tokens in a file of its own. Never read that file or handle a token value yourself: only the user registers tokens, so that no value passes through this conversation. Change the user's tokens, notes included, only when they ask. `references/tokens-and-usage.md` covers checking usage and managing tokens.

## Choosing the token

Choose the token for every new run and pass it with `--account` (a resumed run keeps its token unless you pass `--account`), because without it the command takes the first usable token in list order and does not read the notes.

- When the user named an account, use it, whatever its note says; if it is unusable, tell the user instead of choosing another.
- Otherwise, read the notes with `list`, which shows the tokens in list order with their notes and whether each is usable (the user marks tokens usable or unusable). A note is the user's free-text description of the token and can say for which work to use it. Judge from the meaning of its words whether it covers the task (it names work, a project or a folder that includes the task), or rules the task out (it says not to use the token for such work, or names only other work). An empty note rules out nothing. Take the first usable token, in list order, whose note covers the task; if none does, the first usable token whose note does not rule the task out.
- When every usable token's note rules the task out, or you cannot tell how a note bears on the task, ask the user.
- Notes only decide which token runs a task that is to be handed off. They do not allow a hand-off the user has not allowed, and they do not make an unusable token usable.

## Running a task

Write the prompt to a file and run the command's `run` subcommand: `run --model <model> --cwd <working directory> --account <name> -f <prompt file>`, with `--title` to name the run. Choose the model for the weight of the task.

- The child works in the `--cwd` directory with the user's Claude Code configuration, in Claude Code's `auto` permission mode. Nobody answers it, so any action that would ask for permission is denied; pass a looser `--permission-mode` only when the user asks for it.
- The child does not receive environment variables whose names start with `CLAUDE` or `ANTHROPIC_`, except `CLAUDE_CONFIG_DIR`. If the task needs one of them, tell the user.
- You may start several runs at once. Do not let a child write files that this session or another child is changing at the same time, because their writes would overwrite each other.
- A run has no time or spending limit unless you pass `--timeout` or `--max-budget-usd`, and can take many minutes. Run it in the background when your environment can tell you when it ends. If your shell tool stops commands after a time limit, pass `--timeout` below that limit, so that the command ends on its own terms and records the run.
- `--accept-messages`, given when the run starts, lets any session on this machine send the running child instructions. Pass it only when the run needs it and your environment can send messages to other Claude Code sessions; `references/following-up.md` says where to send them. Otherwise follow up with `--resume` after the run ends.

When the run starts, the command prints the session ID, the session name and the output folder to standard error. When it ends, it prints the result to standard output, and to standard error the outcome and a usage line: the run's estimated cost, the token's estimated cost through this command in the last 5 hours and 7 days, and how much of the account's usage limits is used, when the run reported them. `--json` prints all of this as one JSON object instead. The output folder keeps the prompt, the child's output as it works, its error output and the result.

## When the run ends

Once the command exits, do what its exit code calls for:

- 0, the run finished: check what the child changed in the working directory before you rely on it, with version control where the directory has it. Tell the user what changed, which token ran the task, its estimated cost, and the usage limits when the run reported them.
- 1, error: read the error output and the end of the child's output in the output folder. Run again only when you can see that the prompt caused the error and you have fixed it; otherwise report the error.
- 2, no child was started; the message says why. Fix wrong arguments, wait for a session that is still running, or pass the user the message on how to register a token.
- 3, the account reached its usage limit: tell the user which token's account it was.
- 4, authentication failed, because the token expired or was revoked: tell the user which token, so that they can register it again or mark it unusable.
- 5, the run was stopped with `stop`: tell the user how far it got, from its output; `references/following-up.md` says how to continue it.

With 2, 3 or 4, do the task in this session instead only if the user agrees, because the user chose to spend another account's usage on it.

## Following up on a run

To continue a run's conversation after it ended, send a running child instructions, follow a run's progress, or stop a run, read `references/following-up.md`.
