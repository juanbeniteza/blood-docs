# Changelog

All notable changes to Pondlet. Versions follow semantic versioning.

## 0.4.0

- Added `pondlet serve`, a local HTTP API. See [HTTP API](api.md).
- Exit code `75` now means "try again later".
- Faster startup on queues with many finished jobs.

## 0.3.1

- Fixed a crash when a job printed invalid UTF-8.

## 0.3.0

- Added priorities: `low`, `normal` and `high`.
- `pondlet ls --failed` shows the last 50 lines of output.

## 0.2.0

- First public release.
