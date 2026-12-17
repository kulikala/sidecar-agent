# Following up on a run

These operations take the session ID that the run printed when it started.

## Continuing a run's conversation

`run --resume <session ID> -f <prompt file>`, with a prompt that holds only the follow-up, continues a run that this command started and that has ended. The child keeps the run's directory, and its model and token unless you pass `--model` or `--account`. A resumed run rereads the earlier conversation, so it costs more than a fresh run of the same size: start a fresh run when the earlier conversation is not needed.

## Sending a running child instructions

A run started with `--accept-messages`, new or resumed, takes messages from other Claude Code sessions. Send them, in whatever way your environment messages another session, to the session name the run printed when it started, not to its session ID. The child reads messages between its steps, so a message sent after it finished is not read.

## Following a run's progress

While a run is going, `attempt-<n>.jsonl` in its output folder holds the child's output so far, one Claude Code stream event per line.

## Stopping a run

`stop <session ID>` stops a run that is going. Use it when the run's output shows it heading the wrong way, or when the user asks. Stop only runs you or the user started; `--resume` continues a stopped run.
