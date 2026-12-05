# Troubleshooting

## OpenCode 2 plugin

Install the server plugin with:

```bash
opencode plugin add gentle-retry
```

The plugin is **off** by default, like the Pi extension. Enable it in
`opencode.json` with the OpenCode V2 `plugins` array:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "gentle-retry",
      "options": {
        "policy": "on",
        "baseDelayMs": 2000,
        "maxDelayMs": 60000
      }
    }
  ]
}
```

Only `policy`, `baseDelayMs`, `maxDelayMs`, `maxAttempts`, and `maxElapsedMs`
are accepted. Unknown options and invalid values fail closed to `off`. Pi and
OpenCode 2 also share the project policy at
`<project>/.pi/gentle-ai/retry-policy.json`. Valid plugin options override
individual fields from that shared policy.

The plugin retries transient failures, including HTTP 503 responses with
`content safety screening is temporarily unavailable` and HTTP 503 overload
responses (`Overloaded`, `Service Unavailable`, router `max_wait_ms` queue
saturation). Optional attempt and elapsed-time limits are enforced
independently per OpenCode session.

OpenCode owns restart continuation. The plugin sends no continuation prompt
and does not restart or synthesize a session. OpenCode's hard retry ceiling
also remains in force because the public retry hook cannot extend it. The Pi
commands and menu described below do not exist in OpenCode.

## Commands and diagnostics

Run `/gentle:retry status` to see the effective policy, whether it came from
the project or global file, the delay bounds, optional retry limits, and
whether this session is paused.

Use `/gentle:retry pause` and `/gentle:retry resume` for temporary,
session-scoped control. They do not change the saved project or global policy.

Use `/gentle:retry doctor` when the extension is installed but does not behave
as expected. It reports configuration and installation diagnostics without
reading or printing credentials.

Run `/gentle:retry` without arguments to get the interactive menu titled
`Gentle retry (current: on)`: every action — enable and disable per project or
globally, pause and resume for this session, the auto-resume switch, the
status, and the diagnostics — in one place.

Use `/gentle:retry auto-resume on|off [--global]` to control the separate
auto-resume switch, which continues a turn that was interrupted when the
session was reopened.

## The extension is installed but nothing happens

That is the default. gentle-retry ships **off**, because an unlimited retry loop
must never switch itself on inside someone else's session.

```bash
/gentle:retry status     # shows ON or OFF and which config file won
/gentle:retry enable     # turns it on for the current project
```

If a first-run notice appeared once and you dismissed it, this is the command it
was pointing at. The notice never repeats.

## The session stopped when I closed the terminal

Pi owns the run: when the terminal closes, the process dies and the turn ends
mid-flight. Reopening the session restores the transcript, not the run.

`/gentle:retry auto-resume on` opts into continuing that interrupted turn. On
the next start of the original session, gentle-retry detects a turn with no
reply, a reply that was still running, or a transient provider failure and
sends one continuation message.

```bash
/gentle:retry auto-resume on          # project scope
/gentle:retry auto-resume on --global # every project
/gentle:retry status                  # shows "auto resume: ON"
pi --continue                         # reopen the original session for this folder
```

Plain `pi` creates a new session. Use `pi --continue` or `/resume`, or make
your terminal/Gentle Shell launcher use `pi --continue`, when you want the
conversation reopened where it was created. Pi does not expose session
replacement to extensions during `session_start`, so gentle-retry cannot switch
a fresh session by itself.

It stays quiet for turns that ended normally, that you aborted, or that failed
permanently. If a continuation prompt was saved but the process died before it
completed, the same idempotent prompt is retried so the turn is not stranded.
Recovery is therefore at-least-once, while a completed continuation is never
sent twice. A turn that died after a tool already ran can repeat that side
effect, so the switch is opt-in.

What it does not do is keep the work running while the terminal stays closed.
That needs a session host that owns the run, and Pi does not provide one.

## The agent stopped when the internet went down

Without reconnect mode, a network outage ends the turn: either the error is
not one gentle-retry retries, or the retry budget runs out while the machine
still has no route to the internet.

`/gentle:retry reconnect global` makes the extension wait for the connectivity
and resume the work by itself:

```bash
/gentle:retry reconnect global   # every live Pi session
/gentle:retry reconnect session  # only the sessions that opt in
/gentle:retry reconnect enable   # opt this session in
/gentle:retry status             # shows "reconnect: global"
```

The extension checks the connectivity with one small request before it changes
anything, and with a second one when the first fails: one failed probe is never
enough to declare an outage. While the machine is online, a timeout is still
just a timeout and the retry sequence handles it exactly as before. While the
machine is offline, the turn waits (five minutes at most, Esc stops it) and
then continues by itself, either in the same run or with one continuation
message.

If the network is still down when that wait runs out, the session keeps
watching in the background for up to an hour and resumes the work when the
connectivity returns. `/gentle:retry reconnect disable` stops that watch, and
so does closing the session.

If that is too wide for your setup, pick a narrower scope: `off` turns the
feature off for the project, `session` requires every session to opt in, and
`global` reaches every session on the machine. The scope in effect is always
shown by `/gentle:retry status` and `/gentle:retry doctor`.

## It still stops after a failure

Check the failure text. gentle-retry only acts once Pi has exhausted its own
retry budget, and only for transient causes:

- HTTP 429 or any message that reads as a rate limit or throttle.
- A timeout, a deadline, a dropped connection, or a connection error.
- HTTP 502 or Bad Gateway.
- HTTP 503 overload: `Service Unavailable`, `Overloaded`, or router queue
  saturation such as `queue max_wait_ms limit reached` (also inside the
  `Retry failed after N attempts` wrapper).
- A stream that ended without `finish_reason`.
- HTTP 400 only when the message says `DEGRADED function cannot be invoked`.

Everything else is left to Pi on purpose. In particular these are **never**
retried, because waiting does not fix them and only burns time:

- `insufficient_quota`, `quota_exceeded`, `out_of_budget`
- `billing`, `available_balance`, `credit_limit`, `spending_limit`
- `monthly_usage_limit`, `subscription_sharing`, `plan_limit`
- `payment_required`, `upgrade_required`
- Authentication and authorization failures
- Generic HTTP 400 failures that are not the named degraded-function condition

`/gentle:retry status` reporting `ON` while a run dies immediately means the
failure was classified as non-transient. That is the intended behaviour.

## The config file seems ignored

Resolution order, first match wins:

1. `<project>/.pi/gentle-ai/retry-policy.json`
2. `~/.pi/gentle-ai/retry-policy.json`, or `$GENTLE_PI_CONFIG_HOME/retry-policy.json`
3. Built-in default: `off`

A project file always beats the global one. To see which file is actually in
use, read the `source:` field in the output of `/gentle:retry status`.

## I edited the config by hand and now it is off

A file that is unreadable, malformed, or missing the expected `schema` fails
closed to `off` rather than guessing. `/gentle:retry status` reports it as
`malformed`. Rewrite it with `/gentle:retry enable`, or use this shape:

```json
{
  "schema": "gentle-pi.retry/v1",
  "policy": "on",
  "baseDelayMs": 2000,
  "maxDelayMs": 60000
}
```

Unknown extra fields also make the file malformed, by design: a typo must be
visible, not silently ignored.

## The wait is too long, or too short

`baseDelayMs` is the first wait; each attempt multiplies the exponential delay by
1.8. Jitter is up to 10% of that current delay, and the final wait is capped
at `maxDelayMs`. Defaults are 2000 and 60000, so the sequence is roughly 2s,
3.6s, 6.5s, 11s, 21s, 38s, then 60s onward.

If the provider error includes a usable `Retry-After` value, the provider value
controls the wait instead. It is capped at `maxDelayMs`; malformed or unknown
values fall back to the exponential backoff above.

## Long retries fill the chat with errors

Retry progress from gentle-retry now stays in the transient footer status and
is cleared when the turn completes. Each attempt is also recorded as a compact
`gentle-retry-retry` custom entry; those entries do not enter LLM context and
are not rendered in normal chat.

Pi's failed assistant messages are different: Pi owns their transcript and TUI
rendering, and its extension API has no supported hide/delete operation.
Those provider errors can therefore still be visible in the Pi chat even though
gentle-retry omits them from the model context. Removing every such line needs
a Pi host feature such as a non-displayed assistant-message flag or a TUI
filter; an extension cannot provide that without changing the transcript.

```json
{ "schema": "gentle-pi.retry/v1", "policy": "on", "baseDelayMs": 1000, "maxDelayMs": 30000 }
```

Optional `maxAttempts` and `maxElapsedMs` fields cap a retry sequence. They are
unlimited when omitted. When a cap is reached, gentle-retry reports the limit
and stops retrying; use `/gentle:retry resume` to begin a fresh sequence.

Changing these does not require re-enabling; `/gentle:retry enable` preserves
them across on/off cycles.

## How do I stop a wait that is already running

Press **Escape**. The wait observes the run's abort signal and stops
immediately, and the attempt counter resets with it.

## The counter restarted

The attempt counter resets when a turn completes, when you abort, when the
failure is not transient, when the retry policy changes, and on a session
change. So the first retry after a successful turn waits the base delay again
instead of the long tail.

## After `/reload`, `/new` or `/resume` I saw no error but no retry either

A run that was still in flight when the session was replaced can no longer act:
its context is dead. gentle-retry detects that and steps aside silently instead
of failing your turn with an extension error. Start a new turn; the next failure
retries normally.

## Recovering the automatic launcher setup

`gentle-retry uninstall` removes only the Bash/Zsh/Fish function block. The
global command and the Pi extension remain installed. Remove them explicitly if you
also want a full cleanup:

```bash
pi remove "$(npm root --global)/gentle-retry"
npm uninstall --global gentle-retry
```

Before the first shell-file change, setup preserves the original content in
`.bashrc.gentle-retry-backup`, `.zshrc.gentle-retry-backup`, or
`.config/fish/config.fish.gentle-retry-backup`. Restore that file manually if
you need the original startup content back. A symlinked shell file
is kept as a symlink: setup updates its target, never replaces the link itself.

Setup installs the global command first and the Pi extension second. If the
second step fails, the shell file is unchanged; use the two removal commands
above if you do not want to keep that partial installation. If shell integration
fails, both packages may already be installed and the same cleanup applies.

## Scripted and headless modes

`pi -p`, JSON and RPC modes never receive the first-run notice, so they cannot
pollute output you parse. Retries themselves keep working; the wait simply
happens without a notification.
