# Cloud Sync Mechanics

> *Stub. Tracked as a "still to write" page on the [[Home]] hub.*

This page is the operational sibling of [[Cloud Data Contract and Privacy Boundary]] (ADR-0083). Where that ADR pins the *contract* (what leaves the machine, identity, idempotency), this page will document the *mechanics* of the daemon-side sync loop:

- **Background sync worker** — cadence, the `AppState.cloud_syncing` AtomicBool guard against double-posting
- **Envelope construction** — reading from `message_rollups_daily` + session aggregates, watermark tracking via `sync_state.__budi_cloud_sync__` keys
- **Retry / backoff** — exponential retry on 429/5xx, 5-minute cap, auth-failure (401) stop, schema-mismatch (422) pause-until-update behavior
- **Manual paths** — `budi cloud sync` (loopback-only) and `budi cloud status`
- **Onboarding** — `budi cloud init` (with `--api-key`, `--force`, `--yes`), the three-way ready / disabled / partially-configured UX
- **Config surface** — `~/.config/budi/cloud.toml`, `BUDI_CLOUD_*` env overrides
- **Observability** — what `budi cloud status` exposes locally; what the cloud surfaces back via `GET /v1/ingest/status`

## Current source of truth

- [`SOUL.md` — Cloud sync section](https://github.com/siropkin/budi/blob/main/SOUL.md)
- [`crates/budi-core/src/cloud_sync.rs`](https://github.com/siropkin/budi/blob/main/crates/budi-core/src/cloud_sync.rs)
- [`crates/budi-daemon/src/workers/cloud_sync.rs`](https://github.com/siropkin/budi/blob/main/crates/budi-daemon/src/workers/cloud_sync.rs)
- [`crates/budi-daemon/src/routes/cloud.rs`](https://github.com/siropkin/budi/blob/main/crates/budi-daemon/src/routes/cloud.rs)
- [[Cloud Data Contract and Privacy Boundary]] — ADR-0083, the contract the worker implements
