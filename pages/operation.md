# Operation

The worker is meant to run unattended. It reports its state in three ways: its log, the file `status.json` and a health check endpoint. The [configuration UI](?page=ui) shows the same state on its status page.

## Command line

```text
recupero worker        Run the worker (the default command of the image)
recupero healthcheck   Ask a running worker whether it is healthy
recupero schema instance|status
                       Print a JSON Schema
recupero --version
```

Options of `recupero worker`; each can also be set with an environment variable:

| Option | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `--config-dir` | `RECUPERO_CONFIG_DIR` | `/config` | Directory with `instance.json`; read-only for the worker |
| `--data-dir` | `RECUPERO_DATA_DIR` | `/data` | The worker's own state, see [Data directory](#data-directory) |
| `--status-dir` | `RECUPERO_STATUS_DIR` | `/status` | Where `status.json` is written |
| `--secrets-dir` | `RECUPERO_SECRETS_DIR` | `/run/secrets` | Secret files the configuration refers to |
| `--poll-interval` | `RECUPERO_POLL_INTERVAL` | `30` | Seconds between checks of `instance.json` when no file event arrives (1–3600) |
| `--health-addr` | `RECUPERO_HEALTH_ADDR` | `0.0.0.0:8080` | Address of the health check endpoint |
| `--api-addr` | `RECUPERO_API_ADDR` | `127.0.0.1:8081` | Address of the [internal API](#internal-api) for the UI, or `off` |
| `--api-key-file` | `RECUPERO_API_KEY_FILE` | `/api-key/key` | The key of the [internal API](#internal-api); made at the first start if it is missing |

`recupero healthcheck` accepts `--health-addr` as well.

The configuration UI is a program of its own, `recupero-web`, with the commands `serve` and `healthcheck`; see [Configuration UI](?page=ui#command-line) for its options.

## Ports

| Port | Service | Variable | Default address | Published |
| :--- | :--- | :--- | :--- | :--- |
| `8080` | Worker health check (`GET /healthz`) | `RECUPERO_HEALTH_ADDR` | `0.0.0.0:8080` | No; used inside the container |
| `8081` | Worker internal API for the UI | `RECUPERO_API_ADDR` | `127.0.0.1:8081` | Never |
| `8082` | Configuration UI | `RECUPERO_WEB_ADDR` | `127.0.0.1:8082` (image: `0.0.0.0:8082`) | On the host's loopback in the example; [behind a reverse proxy](?page=installation#behind-a-reverse-proxy) with HTTPS otherwise |

Each port can be changed and mapped freely; these defaults keep them apart.

## Log

The worker logs to standard error: start-up with its directories, every configuration it loads with a summary of the changes, every rejected configuration with the reason, the number of missing secret files (their names are in `status.json`, not in the log), what it read from the task lists, what it wrote to the target calendar, and errors reading or writing. Task titles and secrets never appear in the log. It stops cleanly on `SIGINT` and `SIGTERM`, within eight seconds: if a server does not answer and the work under way has not ended by then, the worker logs that and exits anyway.

## status.json

The worker writes `status.json` to the status directory on start, whenever the state of the configuration changes, when reading the task lists starts or stops failing, and after every planning run. The file is replaced atomically, so readers never see a half-written file. It holds no task titles, only UIDs.

```json
{
  "schema_version": 2,
  "updated_at": "2026-12-10T08:15:42Z",
  "worker": {
    "version": "0.1.0",
    "started_at": "2026-12-10T07:01:07Z"
  },
  "config": {
    "state": "ok",
    "active_hash": "sha256:5f1c…",
    "loaded_at": "2026-12-10T07:01:07Z",
    "last_error": null,
    "missing_secrets": []
  },
  "sync": {
    "last_sync_at": "2026-12-10T08:15:40Z",
    "last_success_at": "2026-12-10T08:15:40Z",
    "task_count": 42,
    "open_task_count": 17,
    "error": null,
    "sources": [
      {
        "id": "todos",
        "list_count": 1,
        "task_count": 42,
        "open_task_count": 17,
        "skipped_count": 0,
        "last_success_at": "2026-12-10T08:15:40Z",
        "error": null
      }
    ]
  },
  "plan": {
    "planned_at": "2026-12-10T08:15:42Z",
    "horizon_end": "2026-12-23T23:00:00Z",
    "scheduled_task_count": 15,
    "conflict_count": 1,
    "deferred_task_count": 1,
    "overdue_task_count": 0,
    "next_block": {
      "uid": "3f6d1c2e-8a7b-4c1d-9e0f-2a5b6c7d8e9f",
      "start": "2026-12-10T09:00:00Z",
      "end": "2026-12-10T09:30:00Z"
    },
    "error": null,
    "calendars": [
      { "id": "main", "event_count": 23, "last_success_at": "2026-12-10T08:15:41Z", "error": null },
      { "id": "work", "event_count": 31, "last_success_at": "2026-12-10T08:15:41Z", "error": null }
    ],
    "conflicts": [
      { "uid": "a81b7c55-0d3e-4f62-b9a1-77c3e5d2f410", "reason": "late" }
    ],
    "writes": {
      "calendar": "main",
      "dry_run": false,
      "created": 2,
      "updated": 1,
      "deleted": 0,
      "conflicts": 0,
      "block_count": 38,
      "fixed_count": 3,
      "last_write_at": "2026-12-10T08:15:42Z",
      "error": null
    }
  }
}
```

Times are in UTC (RFC 3339). Hashes are the SHA-256 of the file content. `sync` and `plan` are missing until the first read and the first planning run.

### config

| `config.state` | Meaning |
| :--- | :--- |
| `ok` | The current `instance.json` is valid and in use |
| `invalid` | The current `instance.json` was rejected; the last valid configuration (`active_hash`) stays in use |
| `missing` | The worker has not seen a valid configuration yet and is idle |

`last_error` explains why the current file is not in use, with `at`, the `hash` of the rejected file, a `message` and a `path`, a JSON Pointer to the offending value if known (for example `/calendars/1/account`). It is `null` when there is nothing to report. `missing_secrets` lists the secret files the active configuration names that are not in the secrets directory, by name; the configuration is used anyway.

### sync

The last read of all task sources: when it finished (`last_sync_at`) and last succeeded (`last_success_at`), the number of to-dos (`task_count`, completed ones included) and of open ones, and an `error` if something went wrong. `sources` has the same per task source, by `id`, with the number of task lists read (`list_count`) and of calendar objects that could not be read as to-dos (`skipped_count`). Paths of task lists are left out, as they may contain the user name. If a read fails, the counts are those of the last successful read.

### plan

The last planning run:

| Field | Meaning |
| :--- | :--- |
| `planned_at`, `horizon_end` | When the plan was made and the end of the planning horizon |
| `scheduled_task_count` | Tasks that are fully planned |
| `conflict_count` | Tasks planned after their due date or not plannable before it |
| `deferred_task_count` | Tasks not (fully) planned that have no due date within the horizon |
| `overdue_task_count` | Open tasks whose due date has passed |
| `next_block` | The next planned block: the task's UID, `start` and `end`; `null` if there is none |
| `error`, `calendars` | Why the known busy times are incomplete, if they are, and the last read of each calendar (`event_count` within the horizon) |
| `conflicts` | Tasks with a conflict, by UID, and the reason |
| `writes` | What was written to the target calendar; `null` without a target calendar |

| Conflict `reason` | Meaning |
| :--- | :--- |
| `late` | Planned, but it ends after its due date |
| `no_time` | Not (fully) planned although its due date is within the horizon or passed |
| `pinned_overlap` | A block of it that was moved by hand overlaps a busy time |
| `write_conflict` | A block of it was changed on the server while Recupero wrote it (HTTP 412); it is read again and replanned |
| `travel_overlap` | A block of it that stays where it is (running, changed by hand or about to start) lies in travel time; the travel time is written in full anyway |

In `writes`, `created`, `updated` and `deleted` count the blocks of the last run, `conflicts` the writes refused because the block had changed on the server, `block_count` all blocks Recupero manages in the calendar (past ones included) and `fixed_count` those changed by hand, which Recupero leaves alone. With `dry_run` (see [Writing](?page=configuration#writing)), nothing was written and the counts say what would have been.

The format is described by `recupero schema status` and [`schema/status.schema.json`](https://github.com/recupero-app/recupero/blob/main/schema/status.schema.json). Version 2, that of release 0.1.0, added `config.missing_secrets`.

## Health check

The worker serves `GET /healthz` on `--health-addr`. It answers `200 ok` as long as the worker's main loop has run within the last three poll intervals, otherwise `503`. Every other request gets `404`. The endpoint tells nothing about the configuration or the plan; use `status.json` for that.

The container image runs `recupero healthcheck` every 30 seconds, which asks the endpoint over the loopback interface. The port does not need to be published. The UI image has a health check of its own (`recupero-web healthcheck`).

## Dashboard widget

The configuration UI can give a short, read-only summary for dashboards such as [Homepage](https://gethomepage.dev) at `GET /api/widget`: the next block, today's blocks and hours, the open, deferred and overdue tasks, conflicts, and whether the worker needs attention.

**It is off by default.** Turn it on with a token of its own:

| Variable (option) | Value |
| :--- | :--- |
| `RECUPERO_WEB_WIDGET_TOKEN_FILE` (`--widget-token-file`) | A file with 32 to 256 visible ASCII characters, for example from `openssl rand -hex 32`. It is read for every request, so a new token works at once. |
| `RECUPERO_WEB_WIDGET_TITLES` (`--widget-titles`) | `on` (default) or `off`. With `off` the summary names no task, for a dashboard that others can see. |

- **Only this route.** A request needs `Authorization: Bearer <token>`. The token opens nothing else, and a login session does not open this route. Wrong tokens get `401` and are throttled per client like logins, on a count of their own, so a dashboard with an old token does not lock you out.
- **Allowed hosts.** The dashboard must call the UI by an [allowed host](?page=installation#behind-a-reverse-proxy). In Compose, join Homepage to the `web` network and add `web:8082` to `RECUPERO_WEB_ALLOWED_HOSTS`, or call the UI through your reverse proxy.
- **The worker** is asked for its status and plan on every request. If it cannot be reached, the answer is `502`.

```yaml
services:
  web:
    environment:
      RECUPERO_WEB_ALLOWED_HOSTS: localhost:8082,127.0.0.1:8082,web:8082
      RECUPERO_WEB_WIDGET_TOKEN_FILE: /run/secrets/recupero_widget_token
    volumes:
      - ./widget-token:/run/secrets/recupero_widget_token:ro
```

The answer, with times in RFC 3339 (UTC), durations in seconds and `null` while unknown:

| Field | Content |
| :--- | :--- |
| `state` | `ok`; `attention` when the configuration, a secret, reading or writing has a problem (the [status page](?page=ui) tells which); `starting` while the worker has not reported yet |
| `version` | The worker's version |
| `updated_at`, `planned_at`, `last_sync_at` | When the worker last reported, planned, and read the task lists and calendars |
| `next_block` | The block that runs now or starts next: `title`, `start`, `end` |
| `today.block_count` | Blocks of today in the configuration's time zone, travel not counted |
| `today.planned_seconds`, `today.remaining_seconds` | Their time today, and the part still ahead |
| `today.blocks` | Every block of today by start, travel with `"travel": "to"` or `"back"` |
| `open_tasks`, `scheduled_tasks`, `deferred_tasks`, `overdue_tasks`, `conflicts` | The counts of `status.json` |

### Homepage

Put the token into the Homepage container, for example as `HOMEPAGE_VAR_RECUPERO_TOKEN`, and use the `customapi` widget in `services.yaml`:

```yaml
- Planning:
    - Recupero:
        href: https://ui.example.org
        siteMonitor: http://web:8082/healthz
        widget:
          type: customapi
          url: http://web:8082/api/widget
          refreshInterval: 60000
          headers:
            Authorization: Bearer {{HOMEPAGE_VAR_RECUPERO_TOKEN}}
          mappings:
            - field: next_block.start
              label: Next block
              format: relativeDate
            - field: today.planned_seconds
              label: Today
              format: duration
            - field: deferred_tasks
              label: Deferred
              format: number
            - field: conflicts
              label: Conflicts
              format: number
```

Homepage asks the UI from its own server, so the token does not reach the browser. To list today's blocks instead, use `display: dynamic-list`:

```yaml
        widget:
          type: customapi
          url: http://web:8082/api/widget
          refreshInterval: 60000
          headers:
            Authorization: Bearer {{HOMEPAGE_VAR_RECUPERO_TOKEN}}
          display: dynamic-list
          mappings:
            items: today.blocks
            name: title
            label: start
            format: date
            timeStyle: short
            limit: 5
```

## Data directory

The worker keeps its own state in the data directory (`/data`):

| File | Content |
| :--- | :--- |
| `plan.json` | The last plan: blocks and what became of each task, by UID, without titles |
| `blocks.json` | Every block Recupero wrote to the target calendar, with its `ETag` and hash, so that it can tell what you changed |
| `notifications.json` | What the [notifications](?page=configuration#notifications) have told, so that a restart repeats nothing; only with notifications on |

Nothing else needs access to it. If it is lost, the worker takes the blocks that have not ended back from the target calendar by their marker; see [`blocks.json` cannot be used](#blocksjson-cannot-be-used) for what is lost.

## Internal API

The worker serves a small HTTP API for the configuration UI on `--api-addr`. Never publish it and let nothing but the UI reach it. By default it listens on `127.0.0.1:8081`; in the example Compose file on a network of its own that only the UI joins and that has no route out. Turn it off with `--api-addr off` if you do not run the UI.

**Every request needs the worker's key** as `Authorization: Bearer <key>`; a request without it, or with another key, gets `401`. At its first start the worker makes a random 256-bit key in `--api-key-file` (default `/api-key/key`), readable only by its user `65532`. The UI reads the same file (`RECUPERO_API_KEY_FILE`), which it mounts read-only. The key is never logged. To change it, delete the file and restart the worker; the UI reads the file again when the worker refuses the old key. The health check on `8080` needs no key.

| Method and path | Purpose |
| :--- | :--- |
| `GET /v1/status` | The same report as `status.json` |
| `GET /v1/plan` | The current plan, with the titles of blocks, busy times and tasks |
| `POST /v1/caldav-test` | A [connection test](?page=ui#connection-test) of a saved account, or of a new one with a password typed once |
| `GET /v1/categories` | The categories that to-dos and events on the server use |
| `GET /v1/tasks` | The open to-dos as last read, with their `X-RECUPERO-*` controls and blocks |
| `PUT /v1/tasks/<uid>/controls` | Change the [controls of a to-do](?page=configuration#fine-tuning-a-single-task); refused if the to-do has changed meanwhile |
| `POST /v1/preview` | A [preview](?page=ui#preview) with an unsaved configuration; writes nothing |
| `DELETE /v1/preview/<id>` | Delete the temporary calendar of a preview |
| `POST /v1/tasks/<uid>/reset` | Reset an open to-do: delete its blocks that have begun, so it is planned anew in full |
| `DELETE /v1/blocks/<uid>` | Reschedule a block: delete it from the target calendar, so its time is planned anew |

Errors are answered with a 4xx or 5xx status and a JSON object with `error`. More than five connection tests within a minute get `429`; one preview runs at a time, others get `409`. Task titles leave the worker only here, from memory. The documents are described in [`crates/recupero-config/src/api.rs`](https://github.com/recupero-app/recupero/blob/main/crates/recupero-config/src/api.rs); the API may change with any release.

## Backups

Back up:

| What | Why |
| :--- | :--- |
| `./config` | `instance.json` and the UI's backups of it (`instance.json.<UTC time>.backup`) |
| `./secrets` | The secret files; keep the backup as protected as the files |
| The `data` volume | `plan.json`, `blocks.json` and `notifications.json` |
| The `web-state` volume | The UI's generated login (`login.json`) and the last used TOTP step |

The `status` and `api-key` volumes need no backup; the worker writes them anew, and the UI reads a new key by itself. Your tasks and events stay on your CalDAV server.

To go back to an earlier configuration, restore it on the UI's **History** page; see [Saving and backups](?page=ui#saving-and-backups). Without the UI, copy a backup over `instance.json`; the worker picks it up by itself.

## Upgrading

Replace the images or the binary and restart. Keep the worker and the UI at the same version: pin both to the same tag, for example `0.1.0`, and change both together. The configuration format is versioned, see [Configuration](?page=configuration#versions). Read the release notes of every [release](https://github.com/recupero-app/recupero/releases) you skip; before 1.0, a minor version may contain incompatible changes.

```sh
docker compose pull
docker compose up -d
```

With an older Compose setup, check these before you start the new images:

- The worker and the UI share the volume `api-key`, which holds the key of the [internal API](#internal-api): read-write in the worker, read-only in the UI. Add it as the [example Compose file](?page=installation#docker-compose) does.
- `RECUPERO_WEB_SECURE_COOKIE` takes `auto`, `true` or `false` (also `yes`/`no`, `on`/`off`, `1`/`0`). The UI does not start with any other value.
- A login token given as a file needs at least 16 characters, a TOTP secret at least 16 bytes (26 base32 characters). The UI does not start with shorter ones.

## Troubleshooting

### `instance.json` cannot be read

The log and the status page say `cannot read instance.json: …`, or `instance.json not found`. The worker keeps the last valid configuration (`config.state` is `invalid`); if it has none yet, as after a restart, it is idle (`missing`). Check that the file is in the directory of `--config-dir` and that the worker's user (`65532` in the container) may read the file and enter the directory. The worker tries again by itself.

### Blocks are kept although their to-do is gone

While a task list or a to-do cannot be read (a wrong path, a server that is down or fails on one item), Recupero does not take it for deleted: the blocks that may belong to it stay and count as busy time, and everything else is planned as usual. The log and `status.json` name the source and the error, and the status page says how many blocks are kept and why. Correct the path or the server; the worker asks again at every check.

### `blocks.json` cannot be used

If the file cannot be read, or a newer version of Recupero wrote it, the worker renames it to `blocks.json.unreadable-<time>` and writes nothing to the target calendar; the log and `status.json` say so. Repair the file and rename it back to `blocks.json`. If you delete it instead, the worker starts a new one and takes back only the blocks that have not ended. The time spent on ended blocks no longer counts, so their to-dos may be planned for that time again, and Recupero no longer changes or deletes those past events.

### The same travel block is in the calendar several times

Early development builds (`edge` and `sha-` images) could write the travel block of an appointment again on every planning run after it had ended. No release is affected. Recupero does not remove these duplicates; delete all but one in your calendar app.
