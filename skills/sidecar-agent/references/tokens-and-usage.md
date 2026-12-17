# Checking usage and managing tokens

These are subcommands of the same command as `run`. Output shows each token value masked, as its type prefix and its last 4 characters, so it may appear in the conversation.

## Checking usage

Answer the user's questions about usage with `list` (every token), `info <name>` (one token, with its recent runs in more detail) and `usage` (the usage records summed by token, or by model or day with `--by model` or `--by day`; `--since YYYY-MM-DD` limits the period). `--json` on each gives the same data as JSON.

- The costs are the estimates Claude Code reports, and count only runs started with `run`.
- The usage limits cover all of the account's use, including use outside this command, but only as of the run that read them, whose time the output shows. Only a new run reads them again.

## Managing tokens

- `note <name> <text>` replaces a token's whole note, `note <name>` prints it, and `note <name> --clear` removes it. A request to use a token for one task is not a request to change its note; when you cannot tell whether the user means this task only or later tasks too, ask. Keep the parts of the current note that the user's new words do not contradict, and show the user the note you wrote.
- `move <name> <position>` moves a token in the list, counted from 1 at the top. The list order decides which token `run` takes without `--account`, and which token you take when several notes fit a task.
- `enable <name>` and `disable <name>` mark a token usable or unusable, `rename <old> <new>` renames it (earlier usage records keep the old name), and `remove <name>` deletes it.
- `add [name]` registers a token, and only the user runs it. When the user asks for help, tell them to run `claude setup-token` for the account, then `add` with a name (and `--note "<text>"` for a note) in their own terminal, paste the token at the hidden prompt, and press Enter until it prints the name it registered. Do not look for token values or pass them yourself.
