# Changelog — `armature-log`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.4.0] - 2026-12-04

### Changed

- **Breaking:** replaced the `chrono` dependency with `time` 0.3 (`chrono` is unmaintained, RUSTSEC-2026-0543). `armature-log` exposes no chrono-typed public API, so no signature changes; the change is breaking only in that `chrono` is no longer pulled into your dependency graph through this crate (and through `armature-core` and every other crate that reaches chrono only via `armature-log`) — if your code used `chrono` relying on that, add it to your own `Cargo.toml`. There is no user-configurable timestamp format string. Output is unchanged: the JSON `timestamp` is still exactly chrono's `to_rfc3339()` form (`2026-01-02T03:04:05.123+00:00`, 0/3/6/9 fractional digits), Pretty still prints local `YYYY-MM-DD HH:MM:SS.mmm` and Compact local `HH:MM:SS`. If the local UTC offset cannot be determined, Pretty and Compact fall back to UTC instead of failing. The module docs now show the real `+00:00` suffix instead of `Z`.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped the unused dependency `log`.

## [0.3.0] - 2026-10-17

### Security

- The Pretty and Compact formats escape CR, LF, tab, every other control character (including ANSI `ESC`) and Unicode bidi overrides in the target and message, so attacker-influenced log text can no longer forge extra log lines or rewrite an operator's terminal. JSON output already escaped control characters; a test now pins that.

## [0.2.3] - 2026-09-15

### Changed

- Bumped resolved versions of `log`, `once_cell`, `chrono`, `tracing`, `tracing-subscriber`, `colored`, `serde`, `serde_json`, and the dev-dependency `tokio` to their latest compatible releases as part of a workspace-wide dependency upgrade. Manifest requirements were already loose enough (`"0.4"`, `"3.1"`, `"1"`, etc.) that no `Cargo.toml` version bump was needed, and no source changes were required — the crate builds, clippy is clean, and all 34 tests plus 8 doctests pass unchanged against the upgraded dependency graph.

## [0.2.2] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
