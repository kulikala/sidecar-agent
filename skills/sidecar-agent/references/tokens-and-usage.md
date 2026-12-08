# Checking usage and managing tokens

Read this when the user asks how much each token or account was used, or asks to change their tokens. Every operation below is a subcommand of the same command as `run`, called the same way.

Output masks each token value, showing only its type prefix and its last 4 characters. `--json` on `list`, `info` and `usage` gives the same data as JSON.

## Checking usage

`run` adds one usage record per attempt, with the token name, model, token counts and the estimated cost that Claude Code reports.

- `list` shows, for each token, its name, masked value, mark and note, with totals from the usage records: the number of runs, the estimated cost and the time of the last run. `info <name>` shows one token.
- `usage` sums the usage records by token name (the default), `--by model` or `--by day`, and shows finished runs, runs that hit a limit, and input and output token counts. `--since YYYY-MM-DD` limits the period.

## Managing tokens

These subcommands change the user's own list, so run them only when the user asks.

- `rename <old> <new>` renames a token; earlier usage records keep the old name.
- `note <name> <text>` replaces a token's note.
- `enable <name>` and `disable <name>` mark a token usable or unusable for `run`.
- `move <name> <position>` moves a token to another position in the list, counted from 1 at the top. Without `--account`, `run` uses the first usable token in this order.
- `remove <name>` deletes a token from the list.
- `add [name]` registers a token. The user registers tokens themselves: they run `claude setup-token` to get a token for the account, then run `add` with a name in their own terminal and paste the token at the hidden prompt it shows. When the user asks you to help, tell them these steps; do not look for token values or pass them yourself, because the value would then pass through this conversation.
