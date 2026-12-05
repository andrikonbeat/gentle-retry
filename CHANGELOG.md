# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Retry coverage for HTTP 503 overload failures as a new `overloaded` transient
  kind: `Service Unavailable`, `"type":"Overloaded"`, and router queue
  saturation such as `queue max_wait_ms limit reached`, in both bare and
  `Retry failed after N attempts` wrapped forms. The content-safety 503 keeps
  its own classification.

## [0.2.3] - 2026-11-19

### Fixed

- Replace an existing `npm:gentle-retry` declaration during setup instead of
  registering both the old npm package and the new global package path.

## [0.2.2] - 2026-11-19

### Added

- Fish shell integration through `~/.config/fish/config.fish`, with the same
  backup, atomic-write, idempotency and removal behavior as Bash and Zsh.

## [0.2.1] - 2026-11-19

### Fixed

- Default to Bash when the installer runs with `SHELL` unset or empty.
- Publish the compiled GitHub Release asset used by the one-command installer.

## [0.2.0] - 2026-11-19

### Added

- A package-owned `gentle-retry launch` command and a one-command GitHub setup.
  With auto-resume enabled, an ordinary interactive launch selects the latest
  session through the real Gentle Shell/Pi executable without patching either
  host. The idempotent Bash/Zsh integration is backed up and removable.
- OpenCode 2 server plugin support through the explicit `./server` package
  export. It uses OpenCode's session retry hook, accepts strict options from
  `opencode.json`, and shares the project retry policy with Pi.
- Retry coverage for HTTP 503 responses reporting
  `content safety screening is temporarily unavailable`, including the wrapped
  `Retry failed after 3 attempts` form.
- Coverage for connection failures, HTTP 502, incomplete streams, and the named
  degraded-function HTTP 400 condition; generic HTTP 400 remains non-transient.
- Optional `Retry-After` support, capped by `maxDelayMs`.
- Global policy controls, session-scoped pause and resume, detailed status, and
  installation diagnostics through `/gentle:retry doctor`.
- Optional `maxAttempts` and `maxElapsedMs` safety limits, disabled by default.
- Opt-in `autoResume` switch: with `/gentle:retry auto-resume on`, reopening a
  session whose last turn was interrupted continues that turn with a single
  continuation message. Disabled by default.
- An interactive menu: `/gentle:retry` without arguments opens
  `Gentle retry (current: on)` with every action, so the whole surface is
  configurable from one place.
- Opt-in reconnect mode: with `/gentle:retry reconnect global` (every live Pi
  session) or `/gentle:retry reconnect session` (only the sessions that opt
  in), the extension detects that the machine regained internet connectivity
  and resumes the interrupted work by itself. A provider timeout on a machine
  that still has internet keeps the existing retry behaviour. Disabled by
  default.

### Changed

- Retry progress now uses transient footer status instead of normal chat
  notifications. Attempts are recorded as compact non-LLM custom entries, and
  the status clears when the turn completes. Pi-owned failed assistant messages
  remain visible because the extension API has no supported hide/delete action.
- Auto-resume now continues transient provider failures when the original Pi
  session is reopened, and retries a saved continuation that never completed.
  The package-owned launcher can select that original session automatically;
  without it, use `pi --continue` or `/resume` because plain `pi` creates a new
  session.
- The package root remains the Pi public API and default extension export; the
  OpenCode V2 plugin is exposed only through the explicit `./server` export.
- OpenCode's native restart continuation and hard retry ceiling remain
  authoritative. The plugin sends no continuation prompt and cannot extend the
  host's hard ceiling.
- Only boundaries with outcome `error` are retried; completed and aborted
  boundaries now reset the attempt counter.
- Retry backoff keeps factor 1.8 while applying jitter proportionally to the
  current exponential delay.
- Malformed, unreadable, or unknown-schema project policies fail closed, and
  policy and onboarding writes use atomic replacement beside the destination.

### Fixed

- Policy and onboarding writes no longer fail with `EXDEV` when the destination
  is on a different filesystem from the operating-system temporary directory.

## [0.1.0] - 2026-11-02

First public release.

### Added

- Unlimited retry on HTTP 429 and timeout for Pi Coding Agent and Gentle Shell,
  after the host's own retry budget is exhausted.
- Failure classification that retries only transient causes and never retries
  quota, billing, authentication or any other non-transient error.
- Exponential backoff with jitter, from `baseDelayMs` (default 2000) up to
  `maxDelayMs` (default 60000), interruptible with Escape.
- Omitting the failed assistant message, and the tool results it produced, from
  the model context before the follow-up request.
- `/gentle:retry` command with `enable`, `disable` and `status`.
- Project and global configuration files, with the project file taking
  precedence and a fail-closed default of `off`.
- Guard against late events from a replaced or reloaded session.

[Unreleased]: https://github.com/andrikonbeat/gentle-retry/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/andrikonbeat/gentle-retry/releases/tag/v0.1.0
