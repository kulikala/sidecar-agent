# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Claude plans limit the use of Fable models (model names that contain `fable`) with a weekly limit of their own, apart from the 7-day limit. Once a token has run a task on a Fable model, the usage line at the end of the run, `list` and `info` show how much of that limit its account has used; until then they show nothing for it. `list` and `info` keep showing the figure from the last run on Fable, with the time of that run, until a newer run on Fable reads it again. See [Checking usage](README.md#checking-usage).
- `note <name>` without a text prints the token's note, and `note <name> --clear` removes the note.

### Changed

- The skill takes up less of your agent's context each time it loads, and it names the options your agent needs for common tasks, so your agent runs `--help` less often.
- `info <name>` shows the token as a few lines that fit a narrow terminal, like `list`: its note in full, a bar for each usage window, and its runs and cost. A script that reads the text output of `info` must be changed, for example to read `info --json`, which is unchanged.

### Fixed

- `usage` no longer stops with an error when a usage record lacks a field or a line of the records cannot be read, such as one cut off by a forced stop. It leaves out the lines it cannot read, and `usage --by model` counts records without a model in a row named `-`.

## [0.3.0] - 2026-12-16

### Added

- Write in a token's note which work the token is for, or not for (with `note <name> <text>`, or by asking your agent), and tasks you hand off without naming an account run on a token whose note fits; your agent asks you when none fits. Without such notes, tasks run on the first usable token in list order, as before. See [Notes](README.md#notes-which-token-runs-which-task).

### Changed

- `list` shows each token as a few lines that fit a narrow terminal, with its note in full and a bar for each usage window. `list --json` is unchanged.
- The skill takes up less of your agent's context each time it loads.

### Fixed

- `add` registers the whole token when the pasted value is wrapped over several lines or contains spaces. At the prompt, input now ends at an empty line: after pasting, press Enter until `add` prints the name it registered.
- A token pasted in an earlier version may have been cut off at a line break. If its runs fail with an authentication error, remove it with `remove <name>` and register it again with `add`. Tokens whose runs succeed are not affected.

## [0.2.0] - 2026-12-15

### Added

- At the end of each run, the command shows how much of your Claude plan's 5-hour and 7-day usage limits the token's account has used and when each resets, the run's estimated cost, and the token's estimated cost through the command in the last 5 hours and 7 days. `list` and `info` show each token's usage limits as of its latest run, and its recent cost. The JSON output of these commands gains the same values; existing keys stay as they were. See [Checking usage](README.md#checking-usage).
- `sidecar-agent --version` prints the version of the installed command.

## [0.1.0] - 2026-12-08

### Added

- The sidecar-agent skill, which has the agent hand a task to Claude Code running alongside your session, with no chat, on a Claude account you choose. See the [README](README.md) for what it does and how to install it.
- The `sidecar-agent` command, which manages your accounts' tokens, runs tasks with them, follows up on a run, sends a run instructions while it works, lets you follow or stop a run, and sums up each account's usage.
- Installation as a Claude Code plugin, and as a plain skill for other agents.

[Unreleased]: https://github.com/kulikala/sidecar-agent/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/kulikala/sidecar-agent/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/kulikala/sidecar-agent/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kulikala/sidecar-agent/releases/tag/v0.1.0
