# Pondlet

Pondlet is a tiny local job queue for scripts and side projects. It stores jobs in a single file, runs them with a fixed number of workers, and retries failures with backoff.

> Pondlet is a fictional tool. These docs exist to demo `blood-docs`.

## Install

```sh
curl -fsSL https://example.com/pondlet/install.sh | sh
pondlet --version
```

## At a glance

| Command | What it does | Typical time |
|---|---|---|
| `pondlet add` | Queue a new job | instant |
| `pondlet run` | Start workers and drain the queue | until empty |
| `pondlet ls` | List queued, running and failed jobs | instant |
| `pondlet retry` | Requeue failed jobs | instant |

## Next steps

- Start with the [Quickstart](quickstart.md).
- Tune workers and retries in [Configuration](configuration.md).
- Call Pondlet from code with the [HTTP API](api.md).
- See what changed in the [Changelog](changelog.md).
