---
name: tuistory
description: Use when launching, inspecting, waiting on, and interacting with background terminal sessions, dev servers, CLIs, or TUIs.
author: alexgorbatchev
metadata:
  created_on: 2026-04-14 12:00
  last_modified: 2026-12-16 08:09
  status: current
---

Run dev servers and terminal commands in named background PTY sessions that agents can inspect, wait on,
and type into. Run `tuistory <command> --help` for flags and defaults.

## Rules

- Put tuistory options before `--`; everything after it goes verbatim to the child:
  `tuistory -s myserver --cols 150 -- ./server --port 3000`. `tuistory -- node server.js -s x` passes
  `-s x` to node.
- Without `-s`, the session name is `<cwd-basename>-<cwd-hash>-<command>` in kebab-case.
- After `type`, `press` or `click`, run `tuistory -s <name> snapshot --trim` to see the result.
- Wait with `wait <pattern>` or `wait-idle` instead of `sleep`.
- Re-running `tuistory -- <cmd>` for a live session returns its status instead of starting a second
  process, so shared dev servers do not collide on ports.
- Close or restart only sessions you own, and run `daemon-stop` only when authorized: it kills every
  session. Do not use `attach`; it is an interactive TUI for humans.

```bash
tuistory -- ./server
tuistory -s <name> wait "/ready|listening/i" --timeout 30000
tuistory read -s <name>
tuistory -s <name> restart
tuistory -s <name> close
```

## Command Reference

- **launch** (`tuistory [options] -- <command>` or `tuistory launch "<command>"`): `--` keeps each argument
  literal; use `sh -c '...'` for shell syntax (the positional `launch` form is shell source). Executables
  resolve through the caller's `PATH` (or `--env PATH=...`). `--env KEY=VAL` repeats; commas stay in the
  value. Columns 2–65535, rows 1–65535; zero selects 120×36. In a terminal, launch attaches unless
  `--background` or agent mode is set. Inside a tuistory session, or with `TRAFORO_URL` or `SIGILLO` set,
  the child runs in the foreground. Without `--no-wait`, launch waits up to `--timeout` (default 5000 ms)
  for first output: a silent live process gives a warning and keeps running; one that exits silently is an
  error and stays inspectable.
- **snapshot**: the screen plus retained scrollback as text, with cursor marker `█` (`--no-cursor` hides
  it). `--json` returns `text`, `session`, `dead`, `exitCode`. `--bold`, `--italic`, `--underline`, `--fg`
  and `--bg` (`#RRGGBB`) keep only matching cells and blank the rest; color filters match explicit cell
  colors only. It waits for idle unless `--immediate`.
- **read**: ANSI-stripped output since the previous read, advancing a cursor; `--all` returns the whole
  buffer (up to 1 MB) without advancing; `--follow` blocks until output or exit.
- **wait `<pattern>`**: default timeout 5000 ms. Returns up to 10 raw-output lines around the first match.
  Strings match literally; `/pattern/flags` is a Go regex with flags `i`, `m`, `s` and `g` (other flags,
  duplicates and invalid patterns fail immediately). A leading slash without a closing one is literal.
- **wait-idle**: waits for ~200 ms without PTY output; default timeout 500 ms.
- **type `<text>`**: types with 1 ms between characters, triggering autocomplete handlers.
- **press `<key> [...keys]`**: a key or chord (`press ctrl c`), with modifiers `ctrl`, `alt`, `shift`,
  `meta` and keys such as `enter`, `esc`, `tab`, `space`, `backspace`, `delete`, `insert`, arrows,
  `home`, `end`, `pageup`, `pagedown`, `f1`–`f12`, letters, digits and symbols.
- **click `<pattern>`**: same pattern syntax as `wait`, matched within single visible lines; sends an SGR
  mouse click. `--first` picks the first of several matches. **click-at `<x> <y>`** uses 0-based cells.
- **scroll `<up|down> [lines]`**: lines default to 1 only when omitted (0 sends nothing); `--x`/`--y`
  default to the center, and an explicit 0 is the edge.
- **resize `<cols> <rows>`**: sends `SIGWINCH`; zero is invalid here.
- **screenshot**: renders screen and scrollback to PNG and prints the absolute path; without `--output`
  it writes a temporary file in the daemon's temp directory. A blank buffer fails with
  `no content to render`.
- **capture-frames `<key> [...keys]`**: sends keys and prints `--count` (default 5) text snapshots taken
  `--interval` (default 10) ms apart as a JSON array, for spotting layout shifts.
- **restart**: SIGINT, then SIGTERM after `--timeout`, then relaunches with the same command, cwd,
  dimensions and environment.
- **close**: terminates the process group (SIGKILL after two seconds) and removes the session.
- **sessions**: newest first; in agent mode one JSON line per session (`name`, `command`, `cwd`, `cols`,
  `rows`, `dead`, `startedAt` in Unix ms), `No active sessions` when empty; `--json` prints an array.
- **logfile** prints the daemon log path; **daemon-stop** stops the daemon and all sessions;
  **skill** prints this guide; `--version` prints the version.

Closed sessions and exited processes make `type`, `resize` and `capture-frames` fail.

## Environment

| Variable | Purpose |
| :--- | :--- |
| `TUISTORY_PORT` | Relay server TCP port (default `19977`) |
| `TUISTORY_LOG_FILE_PATH` | Daemon log file path |
| `TUISTORY_SESSION` | Set in child processes running inside tuistory |
| `TRAFORO_URL` / `SIGILLO` | Run the child in the foreground |
| `AGENT` | `1`, `true` or `yes`: agent output, no auto-attach |
| `AI_AGENT` | Any nonempty value: agent output, no auto-attach |
| `TMPDIR` | Directory for daemon logs, PID/lock files and default screenshots |

Agent mode is taken from each caller's environment, so one caller's mode does not affect others.

## Contributing fixes

When you verify a bug in this tool or a mismatch between this skill and the tool, fix it in
<https://github.com/alexgorbatchev/tuistory> with a regression test that fails without the fix, and open a
pull request. Use a minimal sanitized reproduction; keep raw logs, transcripts, credentials, private
endpoints and caller data out of the pull request.
