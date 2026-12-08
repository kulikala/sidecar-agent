# Following up on a run

`run --resume <session ID>` and `stop <session ID>` take a run's session ID, and are called with `python3` and the script path, as `run` is.

## Continuing a run's conversation

To ask a finished run for corrections or a next step, run again with `--resume <session ID>` and a prompt that holds only the follow-up. `--model` and `--cwd` are then not required: the child continues the conversation in the same directory, with the same model and token unless you pass `--model` or `--account`. The session ID stays the same across follow-ups.

- The command finds the earlier run in its usage records, so only session IDs of runs this command started work.
- A session that is still running cannot be resumed; the command exits with code 2 and says so.
- Each follow-up gets its own output folder and usage record, and its reported cost covers that follow-up only.
- A resumed run rereads the earlier conversation, so it costs more than a fresh run of the same size. Start a fresh run when the earlier conversation is not needed.

## Following a run's progress

While a run is going, its output folder holds `attempt-<n>.jsonl`, the child's output so far, one Claude Code stream event per line. Read it to see which tools the child has called and what they returned.

## Stopping a run

`stop <session ID>` stops a run that is going. Use it when the run's output shows it heading the wrong way, or when the user asks. Stop only runs you or the user started. The run then exits with code 5. The conversation up to that point is kept, so `--resume` continues it.
