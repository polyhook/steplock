# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `steplock step done <checklist> <step> --session <id> --evidence "..."` records a finished checklist step. It checks that the step is the current one and that the outcome (`--next`) is valid, and writes the evidence to `audit.log` as a `step_done` event
- Gates never block a plain `steplock step ...` command, so evidence that quotes a gated command does not block the record

### Changed
- Block messages read as a checklist step and show the `steplock step done` command instead of `sh .../ack.sh`. Claude Code auto mode flagged running `ack.sh` as the agent approving its own gate, so agents in auto mode could not finish any checklist
- With `allow_preview_request = true`, the first block message lists every step instead of pointing at `preview.sh`

### Fixed
- `state.json` writes are now fsynced before the atomic rename, so a crash or power loss can no longer leave an empty or truncated session state. A failed write no longer leaves a `state.json.tmp.<pid>` file behind
- With two or more checklists matching the same event, a finished checklist restarted as soon as a later one blocked, so the agent could never finish them all and the gate blocked forever. A finished checklist now restarts only when every matching checklist approves the event

### Deprecated
- `ack.sh` and `preview.sh` are still written to each session dir so old sessions keep working, but no message mentions them. They will be removed in a future release

## [0.2.2] - 2026-10-04

### Fixed
- In Claude Code, every session end showed `SessionEnd hook [steplock] failed: Hook JSON output validation failed`. polyhook labeled Claude Code's `SessionEnd` (and `SessionStart`) as Gemini CLI and answered `{"decision":"allow"}`. steplock now requires polyhook 0.1.12, which detects them as Claude Code and answers `{}`

## [0.2.1] - 2026-09-29

### Fixed
- `ack.sh` left the previous state's `transitions` in `state.json`, so a second ack before the hook fired again failed with `invalid next state ''`. The agent had to retry the gated command after every step. `ack.sh` now sets `transitions` and `next_state` for the new state, and a session started by an older steplock gets the fixed `ack.sh` on its next block

## [0.2.0] - 2026-09-29

### Changed
- `steplock init` and `steplock init --global` no longer write a default `example-gate` checklist. They create an empty `checklists/` directory

### Fixed
- The `git-push-quality-gate` example matched the literal text `git push`, so `git -C <dir> push` (or any global option between `git` and `push`) skipped the gate. It now matches on `command_words`

## [0.1.0] - 2026-09-24

First published release.

### Added
- Core gate engine: intercepts polyhook events and blocks until checklist is complete
- Mermaid `stateDiagram-v2` parser for defining sequential checklists
- `config.toml` schema: `on_event`, `on_tool`, `match_input` (CEL), `reset`
- CEL expression evaluation for `match_input` (filtering by tool input fields)
- `state.json` persistence tracking current state and visited steps per session
- `ack.sh` helper script that advances the checklist when the operator runs it
- Append-only JSONL audit log
- Pre-push checklist example in `.steplock/checklists/pre-push/`
- GitHub Actions CI: fmt, clippy, tests, doc check, release binary build
- MIT license
- Global checklists: `$STEPLOCK_GLOBAL_DIR`, `$XDG_CONFIG_HOME/steplock` or `~/.config/steplock` holds checklists that apply to every project; project checklists with the same name override them
- `steplock init --global` and `steplock clean --global`; `steplock validate` also checks global checklists
- `run_with_global` and `global_steplock_dir` library API
- Hermes Agent setup guide (`pre_tool_call` + `on_session_end` shell hooks)
- `steplock init` command creates `.steplock/checklists/` and `.gitignore` skeleton
- `session:stop` event cleans up the session directory so the checklist resets
- `allow_preview_request` config option generates a `preview.sh` showing checklist progress
- `command_words` CEL variable for matching subcommands without false positives from paths
- `reset = "always"` mode blocks unconditionally on every hook invocation
- `#[non_exhaustive]` on `HookResponse` and `Reset` for semver-safe extensibility
- MSRV set to Rust 1.88 in `Cargo.toml`, the oldest toolchain that builds the locked dependencies (`regress` uses let-chains; `toml` 1.1 and `serde_spanned` need edition 2024); the CI MSRV job now really builds and tests on it
- Windows `x86_64-pc-windows-msvc` binary in the release matrix
- Module-level rustdoc (`//!`) and public-API doc comments across all modules
- Append-only JSONL audit log at `.steplock/audit.log`
- Incrementally ratcheted clippy deny list (14 lints and counting)

### Fixed
- Hook responses use the calling agent's own format again (fixes #196). The CLI parsed stdin directly instead of reading it through polyhook, so the detected caller was lost and every response used the legacy Claude Code shape. In Claude Code that top-level `decision: "block"` ended the whole session instead of denying one tool call, and agents that don't accept that shape let the call through.
- Global checklists resolve to the same directory under Hermes Agent when it sandboxes `HOME` (containers, `TERMINAL_HOME_MODE=profile`): `$HERMES_REAL_HOME` is preferred over `HOME`
- `ack.sh` exits 0 with a message when the session is already complete
- Unknown CLI arguments now exit 1 with a usage hint instead of silently doing nothing
- `on_tool` is now optional in `config.toml` (omit to match any tool)
- Mermaid state labels with backticks no longer cause a parse error
- Session cleanup uses correct scope key when `session_id` is empty

### Changed
- CLI argument parsing uses `clap`: adds `steplock help`, per-command `--help`, and clearer usage errors (still exit 1)
- Idempotent ack: re-acknowledging the current step is a no-op, not an error
