# Quickstart

This guide takes about five minutes. You will queue three jobs, run them, and inspect the results.

## 1. Create a queue

```sh
pondlet init ./jobs.pond
```

Pondlet creates one file. Back it up like any other file.

## 2. Add jobs

```sh
pondlet add "resize photos/*.jpg --width 1200"
pondlet add "send-report --to team" --priority high
pondlet add "backup ./notes" --at "02:00"
```

Each job gets a short id such as `j-7f3a`.

## 3. Run workers

```sh
pondlet run --workers 4
```

Workers pick the highest priority job first. Press `Ctrl+C` once to finish current jobs and stop.

## 4. Check results

```sh
pondlet ls --failed
```

A failed job keeps its last 50 lines of output. Requeue it with `pondlet retry j-7f3a`.

See [Configuration](configuration.md) to change retry rules.
