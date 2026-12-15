# Changelog

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Added

- At the end of each run, the command shows how much of your Claude plan's 5-hour and 7-day usage limits the token's account has used and when each resets, the run's estimated cost, and the token's estimated cost through the command in the last 5 hours and 7 days. `list` and `info` show each token's usage limits as of its latest run, and its recent cost. The JSON output of these commands gains the same values; existing keys stay as they were. See [Checking usage](README.md#checking-usage).
- `sidecar-agent --version` prints the version of the installed command.

## [0.1.0] - 2026-12-08

### Added

- The sidecar-agent skill, which has the agent hand a task to Claude Code running alongside your session, with no chat, on a Claude account you choose. See the [README](README.md) for what it does and how to install it.
- The `sidecar-agent` command, which manages your accounts' tokens, runs tasks with them, follows up on a run, sends a run instructions while it works, lets you follow or stop a run, and sums up each account's usage.
- Installation as a Claude Code plugin, and as a plain skill for other agents.

[Unreleased]: https://github.com/kulikala/sidecar-agent/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/kulikala/sidecar-agent/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kulikala/sidecar-agent/releases/tag/v0.1.0
