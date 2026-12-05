# Operation

The worker is meant to run unattended. It reports its state in three ways: its log, the file `status.json` and a health check endpoint.

## Command line

```text
recupero worker        Run the worker (the default command of the image)
recupero healthcheck   Ask a running worker whether it is healthy
recupero schema instance|status
                       Print a JSON Schema
recupero ui            Configuration UI (planned; exits with an error)
recupero --version
```

Options of `recupero worker`; each can also be set with an environment variable:

| Option | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `--config-dir` | `RECUPERO_CONFIG_DIR` | `/config` | Directory with `instance.json`; read-only for the worker |
| `--data-dir` | `RECUPERO_DATA_DIR` | `/data` | The worker's own state |
| `--status-dir` | `RECUPERO_STATUS_DIR` | `/status` | Where `status.json` is written |
| `--secrets-dir` | `RECUPERO_SECRETS_DIR` | `/run/secrets` | Secret files the configuration refers to |
| `--poll-interval` | `RECUPERO_POLL_INTERVAL` | `30` | Seconds between checks of `instance.json` (1–3600) |
| `--health-addr` | `RECUPERO_HEALTH_ADDR` | `0.0.0.0:8080` | Address of the health check endpoint |

`recupero healthcheck` accepts `--health-addr` as well.

## Log

The worker logs to standard error: start-up with its directories, every configuration it loads with a summary of the changes, every rejected configuration with the reason, and missing secret files. It stops cleanly on `SIGINT` and `SIGTERM`.

## status.json

The worker writes `status.json` to the status directory on start and whenever the state of the configuration changes; an idle worker does not write. The file is replaced atomically, so readers never see a half-written file. The <span class="planned">planned</span> configuration UI will read it.

```json
{
  "schema_version": 1,
  "updated_at": "2026-12-05T20:15:42Z",
  "worker": {
    "version": "0.1.0-rc.1",
    "started_at": "2026-12-05T20:01:07Z"
  },
  "config": {
    "state": "invalid",
    "active_hash": "sha256:5f1c…",
    "loaded_at": "2026-12-05T20:01:07Z",
    "last_error": {
      "at": "2026-12-05T20:15:42Z",
      "hash": "sha256:a93e…",
      "message": "no account with id \"office\"",
      "path": "/calendars/1/account"
    }
  }
}
```

Times are in UTC (RFC 3339). Hashes are the SHA-256 of the file content.

| `config.state` | Meaning |
| :--- | :--- |
| `ok` | The current `instance.json` is valid and in use |
| `invalid` | The current `instance.json` was rejected; the last valid configuration (`active_hash`) stays in use |
| `missing` | The worker has not seen a valid configuration yet and is idle |

`last_error` explains why the current file is not in use; it is `null` when there is nothing to report. Its `path` is a JSON Pointer to the offending value, if known. The format is described by `recupero schema status` and [`schema/status.schema.json`](https://github.com/recupero-app/recupero/blob/main/schema/status.schema.json).

## Health check

The worker serves a single HTTP endpoint, `GET /healthz`, on `--health-addr`. It answers `200 ok` as long as the worker's main loop has run within the last three poll intervals, otherwise `503`. Every other request gets `404`. The endpoint tells nothing about the configuration; use `status.json` for that.

The container image runs `recupero healthcheck` every 30 seconds, which asks the endpoint over the loopback interface. The port does not need to be published.

## Upgrading

Replace the image or binary and restart the worker. The configuration format is versioned, see [Configuration](?page=configuration#versions). Read the release notes of every [release](https://github.com/recupero-app/recupero/releases) you skip.
