# Checking usage and managing tokens

Read this when the user asks how much each token or account was used, or asks to change their tokens. Every operation below is a subcommand of the same command as `run`, called the same way.

Output masks each token value, showing only its type prefix and its last 4 characters. `--json` on `list`, `info` and `usage` gives the same data as JSON.

## Checking usage

`run` adds one usage record per attempt, with the token name, model, token counts and the estimated cost that Claude Code reports. When the run's output reports the usage windows (the 5-hour and 7-day usage limits of the token's Claude account), the record keeps them too: for each window, the percentage used, the reset time, and whether Claude Code marks the account as near or at the limit.

- `list` shows, for each token, its name, masked value, mark (usable or unusable) and note, with totals from the usage records: the number of runs, the estimated cost in all and in the last 7 days, and the time of the last run. It also shows the 5-hour and 7-day windows from the token's latest run that reported them, with the time that run read them.
- `info <name>` shows one token with the same totals, its runs and estimated cost in the last 5 hours as well, and the windows from its latest run.
- In the `--json` output of `list` and `info`, `limits` holds the windows in the same form as in `run --json`, and `last_5_hours` and `last_7_days` hold the recent runs and cost, as under `token_recent` in `run --json`.
- The windows cover all of the account's use, including use outside this command, but only as of the run that read them. A window whose reset time has passed shows `reset at` and its reset time instead of a percentage, because the percentage no longer holds. Only a run reads the windows again; the command cannot read them without running a task. The costs count only runs of this command.
- `usage` sums the usage records by token name (the default), `--by model` or `--by day`, and shows finished runs, runs that hit a limit, and input and output token counts. `--since YYYY-MM-DD` limits the period.

## Managing tokens

These subcommands change the user's own list, so run them only when the user asks.

- `rename <old> <new>` renames a token; earlier usage records keep the old name.
- `note <name> <text>` replaces a token's whole note with the text, given as one quoted argument. The note says what the token is and can say for which work to use it or not to use it; the `--account` bullet of SKILL.md says how you choose a token by the notes. Run `note` only when the user asks you to record or change a note. A request to use a token for one task is not such a request; when you cannot tell whether the user means this task only or later tasks too, ask. Unlike a token value, a note may pass through this conversation, so you write it yourself: read the current note with `info <name>`, keep the parts the user's new words do not contradict, run `note`, and then show the user the note you wrote.
- `enable <name>` and `disable <name>` mark a token usable or unusable for `run`.
- `move <name> <position>` moves a token to another position in the list, counted from 1 at the top. Without `--account`, `run` uses the first usable token in this order.
- `remove <name>` deletes a token from the list.
- `add [name]` registers a token. The user registers tokens themselves: they run `claude setup-token` to get a token for the account, then run `add` with a name in their own terminal, paste the token at the hidden prompt it shows, and press Enter on an empty line. Lines of the pasted text that start with `#` become the note; `add --note <text>` sets the note instead, and then the `#` lines are ignored. When the user asks you to help, tell them these steps; do not look for token values or pass them yourself, because the value would then pass through this conversation.
