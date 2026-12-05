# Configuration

Recupero is configured with a single JSON file, `instance.json`, in the configuration directory (`/config` in the container). You write it by hand or, later, with the <span class="planned">planned</span> configuration UI. The worker only reads it.

> **Note:** The worker checks and loads the configuration, but it does not yet connect to the accounts or schedule anything. The format may still change before the first stable release.

## Example

```json
{
  "schema_version": 1,
  "timezone": "Europe/Berlin",
  "accounts": [
    {
      "id": "home",
      "type": "caldav",
      "url": "https://dav.example.org/",
      "username": "alex",
      "password": { "secret_file": "caldav_home_password" }
    }
  ],
  "task_sources": [
    { "id": "todos", "account": "home", "collection": "/calendars/alex/tasks/" }
  ],
  "calendars": [
    { "id": "main", "account": "home", "collection": "/calendars/alex/personal/", "role": "target" },
    { "id": "work", "account": "home", "collection": "/calendars/alex/work/", "role": "busy" }
  ]
}
```

## Fields

| Field | Required | Description |
| :--- | :--- | :--- |
| `schema_version` | yes | Format version of the document; currently `1` |
| `timezone` | yes | IANA time zone used for scheduling, for example `Europe/Berlin` or `UTC` |
| `accounts` | no | Servers that Recupero connects to |
| `task_sources` | no | Task lists to read tasks from |
| `calendars` | no | Calendars to read busy times from or to write scheduled events to |

Unknown fields are rejected everywhere, including a `$schema` entry. This catches typing errors early.

### Identifiers

Each entry in `accounts`, `task_sources` and `calendars` has an `id`. The worker uses it to tell which entries a change added, modified or removed, so keep it stable when you edit an entry. An id has 1 to 63 characters from `a`–`z`, `0`–`9`, `_` and `-` and starts with a letter or digit. Ids must be unique within their list.

### Accounts

Only CalDAV servers are supported so far.

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the account |
| `type` | `caldav` |
| `url` | Base URL of the server; must start with `https://` or `http://` |
| `username` | User name; must not be empty |
| `password` | A reference to a secret file: `{ "secret_file": "<name>" }` |

### Task sources

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the task list |
| `account` | Id of the account the list lives on |
| `collection` | Path of the collection on the server; starts with `/` |

### Calendars

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the calendar |
| `account` | Id of the account the calendar lives on |
| `collection` | Path of the collection on the server; starts with `/` |
| `role` | `target` or `busy`, see below |

- `target`: Recupero will write scheduled events to this calendar. Its existing events count as busy time.
- `busy`: Recupero only reads this calendar to learn when you are busy.

## Secrets

The configuration never contains passwords. It names a file in the secrets directory (`/run/secrets` in the container) instead:

```json
"password": { "secret_file": "caldav_home_password" }
```

The name must be a plain file name: letters, digits, `.`, `_` and `-`, not starting with a dot, no paths. The file holds the secret; one trailing line break is ignored. With Docker Compose, list the file under `secrets`, see [Installation](?page=installation#docker-compose).

When the worker loads a configuration, it warns in its log about every secret file it cannot find. The configuration is loaded anyway.

## Changing the configuration

You can edit `instance.json` while the worker runs. The worker notices the change through file system events and, as these do not arrive on every file system, by checking the file every 30 seconds (see [`--poll-interval`](?page=operation#command-line)). It waits until the file has not changed for half a second, then:

- **valid file**: it becomes the active configuration. The log lists what was added, changed or removed.
- **invalid file**: it is rejected with the reason and the location of the error (a JSON Pointer such as `/calendars/1/account`). The worker keeps the last valid configuration. Before the first valid configuration it stays idle.
- **missing file**: treated like an invalid one; the active configuration stays in use.

The result is visible in the log and in [`status.json`](?page=operation#statusjson).

## Versions

`schema_version` is raised only for incompatible changes. A worker rejects a file with a newer `schema_version` than it supports and keeps running with the last valid configuration.

## JSON Schema

The format is described by a JSON Schema (draft 2020-12). You can get it from the code repository, [`schema/instance.schema.json`](https://github.com/recupero-app/recupero/blob/main/schema/instance.schema.json), or from the program itself, which always matches the version you run:

```sh
recupero schema instance > instance.schema.json
# with the container image
docker run --rm ghcr.io/recupero-app/recupero:0.1.0-rc.1 schema instance > instance.schema.json
```

Use it to validate the file or to get completion in your editor. As `$schema` is not allowed inside `instance.json`, associate the schema with the file in your editor's settings instead. Some rules go beyond the schema and are only checked by the worker: the time zone must exist, ids must be unique and references to accounts must resolve.
