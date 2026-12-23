# Running Pondlet as a service

Pondlet works well as a background service on a small server.

## systemd

```ini
[Unit]
Description=Pondlet workers

[Service]
ExecStart=/usr/local/bin/pondlet run --workers 4
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Tips

1. Keep the queue file on a local disk.
2. Use `Restart=on-failure` so a crash restarts the workers.
3. Watch failures with `pondlet ls --failed`.

Back to the [Quickstart](../quickstart.md).
