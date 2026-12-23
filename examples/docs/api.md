# HTTP API

Start the API with `pondlet serve --port 7070`. It listens on `127.0.0.1` only.

## Endpoints

| Method | Path | Returns |
|---|---|---|
| `GET` | `/jobs` | All jobs with status |
| `POST` | `/jobs` | The new job id |
| `GET` | `/jobs/{id}` | One job and its output |
| `POST` | `/jobs/{id}/retry` | `202 Accepted` |

## Add a job

```http
POST /jobs
Content-Type: application/json

{"cmd": "send-report --to team", "priority": "high"}
```

Response:

```json
{"id": "j-7f3a", "status": "queued"}
```

## Errors

Errors use a JSON body with a `message` field and a 4xx status. Unknown ids return `404`.

See [Configuration](configuration.md) for the retry settings the API uses.
