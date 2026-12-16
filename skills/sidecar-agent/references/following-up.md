# Following up on a run

These operations take the session ID that the run printed.

## Continuing a run's conversation

To ask a finished run for corrections or a next step, run `run --resume <session ID>` with a prompt that holds only the follow-up. The child continues the conversation in the same directory, with the same model and token unless you pass `--model` or `--account`. The session ID stays the same. This works only for runs this command started and that have ended. Each follow-up gets its own output folder and usage record, and its reported cost covers that follow-up only.

A resumed run rereads the earlier conversation, so it costs more than a fresh run of the same size. Start a fresh run when the earlier conversation is not needed.

## Sending a running child instructions

A run started with `--accept-messages`, new or resumed, takes messages from other Claude Code sessions. Send them, in whatever way your environment messages another session, to the session name the command prints when the run starts (`session_name` in the JSON output). The child reads messages between its steps, so a message sent after it finished is not read.

## Following a run's progress

While a run is going, `attempt-<n>.jsonl` in its output folder holds the child's output so far, one Claude Code stream event per line. It shows which tools the child has called and what they returned.

## Stopping a run

`stop <session ID>` stops a run that is going. Use it when the run's output shows it heading the wrong way, or when the user asks. Stop only runs you or the user started. The run then exits with code 5 and keeps its conversation, so `--resume` continues it.
