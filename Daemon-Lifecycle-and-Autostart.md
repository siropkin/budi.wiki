# Daemon Lifecycle and Autostart

> *Stub. Tracked as a "still to write" page on the [[Home]] hub.*

This page will cover the daemon lifecycle and platform-native autostart contract:

- **Autostart mechanisms** — launchd LaunchAgent on macOS, systemd user service on Linux, Task Scheduler on Windows
- **`budi init` flow** — what gets created where, idempotency, `--no-integrations` opt-out
- **Version-mismatch handling** — auto-restart of stale daemons on first CLI invocation, the "install `budi` and `budi-daemon` from the same build" invariant
- **Daemon takeover** — `lsof`/`ps`/`kill` on Unix, `Get-NetTCPConnection`/`taskkill` on Windows
- **Failure modes** — anti-virus-blocked installs, Cargo-bin fallback path, manual recovery

## Current source of truth

Until this page is fleshed out, treat the following as authoritative:

- [`SOUL.md` — Daemon autostart section](https://github.com/siropkin/budi/blob/main/SOUL.md#daemon-autostart)
- [`crates/budi-core/src/autostart.rs`](https://github.com/siropkin/budi/blob/main/crates/budi-core/src/autostart.rs) — platform-native service install/uninstall/status
- [`crates/budi-cli/src/commands/init.rs`](https://github.com/siropkin/budi/blob/main/crates/budi-cli/src/commands/init.rs) — `budi init` orchestration

## How to contribute

If you're touching daemon lifecycle code and want to convert this stub into a real ADR, open an issue on `siropkin/budi` with the proposed scope and a draft. Once accepted, replace this page in full.
