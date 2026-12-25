# Changelog

All notable changes to Claude Code notify are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

- `claude-notify mute`, `unmute` and `status` refuse any flag other than `--help` (`-h`) and any extra word before changing settings or printing status. Each is named on stderr with the command's usage line and exit code 1 (for example, `status --json`).

## [1.3.1] - 2026-12-07

- `claude-notify test` refuses what it does not know before it sends anything: a flag other than `--attention`, `--channel` and `--help` (`test --atention`), `--attention` with a value (`test --attention=yes`), `--channel` without a name, and a word that is not a flag (`test now`). Each is named on stderr with the usage line, and the exit code is 1. Before, each was ignored and the plain test went out with exit code 0, so a typing mistake in `--attention` sent the quiet kind without a word. `test`, `test --attention`, `test --channel <name>` and both flags together, in either order, work as before. Only `test` changed; the other commands are as loose as they were.
- Contributed by [@kr-subh](https://github.com/kr-subh) in [#11](https://github.com/nrzz/claude-code-notify/pull/11), for the good first issue [#10](https://github.com/nrzz/claude-code-notify/issues/10).
- README: 357 tests (it said 356).

## [1.3.0] - 2026-12-05

- `claude-notify test --attention` sends the test as a needs-you notification, the kind Claude Code sends when it waits for a permission or an answer, so the ping that matters most can be heard once before you rely on it. Each channel gets what it gets for a real one: ntfy `Priority: high` and Pushover priority `1` (unless `ntfy.priority` or `pushover.priority` sets another), and the terminal's sequence of the needs-you kind. Its text is `Test (needs you) from claude-notify <version> in <project>`, so the two tests can be told apart on a phone. It works with and without `--channel <name>`, and like the plain test it is sent in quiet hours too. Without the flag nothing changes.
- Contributed by [@vathsava33](https://github.com/vathsava33) in [#9](https://github.com/nrzz/claude-code-notify/pull/9), for the good first issue [#8](https://github.com/nrzz/claude-code-notify/issues/8).
- With it, the check on a real Pushover device that [#5](https://github.com/nrzz/claude-code-notify/issues/5) asks for is two commands: `claude-notify test --channel pushover` and `claude-notify test --attention --channel pushover`.
- README: 356 tests (it said 353).

## [1.2.0] - 2026-12-05

- `pushover.priority` sets one priority for every Pushover notification, the finished ones and the needs-you ones alike, as `ntfy.priority` does for ntfy: `claude-notify set pushover.priority low`. It takes `lowest`, `low`, `normal`, `high` or the numbers -2 to 1, in any capitals, and stores the word. `default`, `none` or `off` removes it, and the priority goes by event again (high for needs-you, normal for finished). `emergency` and `2` are refused with the reason: Pushover's emergency priority needs `retry` and `expire`, which this tool does not send. `claude-notify status` shows the priority beside the masked user key and token, and names a hand-edited value it cannot read.
- Contributed by [@cloudgpuapp](https://github.com/cloudgpuapp) in [#7](https://github.com/nrzz/claude-code-notify/pull/7), for the good first issue [#6](https://github.com/nrzz/claude-code-notify/issues/6).

## [1.1.0] - 2026-12-01

- A Pushover channel: `claude-notify set pushover.token <app-token>` and `claude-notify set pushover.user <user-key>` turn it on, and `claude-notify test --channel pushover` tries it. A finished notification goes at normal priority and one that needs you at high priority (Pushover's `1`, which sounds through the device's quiet hours). The title is cut to 250 characters, and the message keeps its lines and is cut to 1024, Pushover's limits. Both values live in your user settings only, are masked by `claude-notify status`, and are removed from the text of any error. `pushover.url` points the channel at another server, for a test. Contributed by [@Aaqibhafeezkhan](https://github.com/Aaqibhafeezkhan) in [#4](https://github.com/nrzz/claude-code-notify/pull/4), for the good first issue [#3](https://github.com/nrzz/claude-code-notify/issues/3).
- What was checked against Pushover itself, and what was not: the request was compared with Pushover's API reference, and one real request with a made-up token was refused by Pushover's server as an invalid token, which the tool reported. No notification went through a real account, so its arrival on a device is not seen yet; [#5](https://github.com/nrzz/claude-code-notify/issues/5) asks anyone who uses Pushover to confirm it. The README says both.
- README: the test count is 349 (it said 342), and the settings table keeps the ntfy rows together.

## [1.0.1] - 2026-10-04

- Renamed the plugin, because Anthropic's plugin directory already has plugins called notify and claude-code-notify: it is `nudge` now. If you installed it as `notify`, uninstall that and install `nudge`; your settings are unchanged. `init` still recognises the old name from this tool's own marketplaces, and a plugin called notify from anywhere else is no longer mistaken for this one.
- An icon for the plugin's listing in Anthropic's plugin directory, the listing's links in `plugin.json`, and a Privacy section in the README: what a notification holds and where it goes.
- README: corrections from an audit of every claim against the code, and Node 18 in CI.

## [1.0.0] - 2026-10-04

- First release: terminal notifications through Claude Code itself (OSC 9, OSC 777, title, bell), native desktop toasts, ntfy, Slack, Discord and Teams webhooks and a custom command; turns under 30 seconds stay quiet; quiet hours, mute and a rate limit; a plugin.

[1.3.1]: https://github.com/nrzz/claude-code-notify/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/nrzz/claude-code-notify/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/nrzz/claude-code-notify/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/nrzz/claude-code-notify/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/nrzz/claude-code-notify/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/nrzz/claude-code-notify/releases/tag/v1.0.0
