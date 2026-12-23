# Configuration

Pondlet reads `pondlet.toml` from the current folder. Every setting has a safe default, so the file is optional.

## Example

```toml
[queue]
path = "./jobs.pond"
workers = 4

[retry]
max_attempts = 5
backoff = "exponential"
base_delay = "2s"
```

## Settings

| Key | Default | Description |
|---|---|---|
| `queue.path` | `./jobs.pond` | Where jobs are stored |
| `queue.workers` | `2` | Jobs that run at the same time |
| `retry.max_attempts` | `3` | Attempts before a job is marked failed |
| `retry.backoff` | `"exponential"` | `"fixed"` or `"exponential"` |
| `retry.base_delay` | `"1s"` | First wait between attempts |

## Retry rules

With exponential backoff the wait doubles after each failure: 2s, 4s, 8s, 16s. A job that succeeds on any attempt is marked done.

- Exit code `0` means success.
- Exit code `75` means "try again later" and does not count as an attempt.
- Any other exit code counts as a failed attempt.

## Environment variables

`PONDLET_WORKERS` and `PONDLET_QUEUE` override the file for one run.
