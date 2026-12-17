# Checking usage and managing tokens

`list`, `info`, `usage` and the operations on tokens are subcommands of the same command as `run`. Output shows each token value masked, as its type prefix and its last 4 characters, so it may appear in the conversation. `--json` on `list`, `info` and `usage` gives the same data as JSON.

## Checking usage

Answer the user's questions about usage with `list` (every token), `info <name>` (one token, with its runs and cost in the last 5 hours too) and `usage` (the usage records summed by token, model or day, over a period you can limit).

- The costs are the estimates Claude Code reports, and count only runs started with `run`.
- The usage windows, how much of the account's 5-hour and 7-day usage limits is used, cover all of the account's use, but only as of the latest run that reported them. Only a new run reads them again. After a window's reset time its percentage no longer holds, and the output says that it reset. Claude plans also limit Fable models (model names that contain `fable`) with a weekly limit of their own. Only a run on a Fable model reads that window, shown as `Fable` in the text output and kept in the JSON under `limits.windows` by the name Claude Code reports, `seven_day_overage_included`, so it can be older than the other windows; `list` and `info` print the time of the run that read it.

## Managing tokens

- `rename <old> <new>` renames a token; earlier usage records keep the old name.
- `enable <name>` and `disable <name>` mark a token usable or unusable for `run`.
- `move <name> <position>` moves a token in the list, counted from 1 at the top. The list order decides which token `run` takes without `--account`, and which token you take when several notes fit a task.
- `remove <name>` deletes a token from the list.
- `note <name> <text>` replaces a token's whole note, `note <name>` shows it, and `note <name> --clear` removes it. A request to use a token for one task is not a request to change its note; when you cannot tell whether the user means this task only or later tasks too, ask. Keep the parts of the current note (`note <name>`) that the user's new words do not contradict, and show the user the note you wrote.
- `add [name]` registers a token, and only the user runs it. When the user asks for help, tell them to run `claude setup-token` for the account, then `add` with a name (and `--note` for a note) in their own terminal, paste the token at the hidden prompt, and press Enter until it prints the name it registered. Do not look for token values or pass them yourself.
