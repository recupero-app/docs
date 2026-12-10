# Configuration

Recupero is configured with a single JSON file, `instance.json`, in the configuration directory (`/config` in the container). You write it by hand or with the [configuration UI](?page=ui). The worker only reads it.

> **Note:** This page describes `schema_version` 3, the format of release 0.1.0. Before 1.0, a minor release may bring a new version of the format; the release notes say so. See [Versions](#versions).

## Example

```json
{
  "schema_version": 3,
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
    { "id": "work", "account": "home", "collection": "/calendars/alex/work/", "role": "busy" },
    { "id": "birthdays", "account": "home", "collection": "/calendars/alex/birthdays/", "role": "busy", "busy": "never" },
    { "id": "holidays", "account": "home", "collection": "/calendars/alex/holidays/", "role": "busy", "busy": "always" }
  ],
  "sync": { "interval_seconds": 30, "quiet_interval_seconds": 300, "debounce_seconds": 10 },
  "planning": {
    "horizon_days": 14,
    "default_duration_minutes": 30,
    "min_block_minutes": 15,
    "buffer_minutes": 10,
    "freeze_minutes": 30,
    "split": { "enabled": true, "min_part_minutes": 30 },
    "contexts": [
      {
        "id": "work",
        "default": true,
        "hours": {
          "mon": { "windows": [{ "start": "08:00", "end": "18:00" }], "max_minutes": 510 },
          "tue": { "windows": [{ "start": "08:00", "end": "18:00" }], "max_minutes": 510 },
          "wed": { "windows": [{ "start": "08:00", "end": "18:00" }], "max_minutes": 510 },
          "thu": { "windows": [{ "start": "08:00", "end": "18:00" }], "max_minutes": 510 },
          "fri": { "windows": [{ "start": "08:00", "end": "18:00" }], "max_minutes": 510 }
        },
        "calendars": ["work"],
        "event_categories": ["Work"]
      },
      {
        "id": "private",
        "hours": {
          "mon": { "windows": [{ "start": "18:00", "end": "21:00" }] },
          "tue": { "windows": [{ "start": "18:00", "end": "21:00" }] },
          "wed": { "windows": [{ "start": "18:00", "end": "21:00" }] },
          "thu": { "windows": [{ "start": "18:00", "end": "21:00" }] },
          "fri": { "windows": [{ "start": "18:00", "end": "21:00" }] },
          "sat": { "windows": [{ "start": "10:00", "end": "16:00" }] }
        },
        "task_categories": ["Private"],
        "rhythm": "deep-work"
      }
    ],
    "categories": [
      { "name": "Call", "duration_minutes": 15, "split": false },
      { "name": "Focus", "duration_minutes": 120, "priority": 3, "rhythm": "pomodoro" }
    ],
    "rhythms": [
      { "id": "pomodoro", "work_minutes": 25, "break_minutes": 5, "long_break_minutes": 15, "long_break_after": 4 },
      { "id": "deep-work", "work_minutes": 90, "break_minutes": 20 }
    ],
    "travel": {
      "enabled": true,
      "default_minutes": 20,
      "outbound": true,
      "return": true,
      "places": [
        { "location": "Main Street 1", "minutes": 35 },
        { "location": "Home office", "minutes": 0 }
      ]
    }
  },
  "writing": { "dry_run": false, "delete_past_blocks": false }
}
```

Only `schema_version` and `timezone` are required. Every other setting has a default, so a small file is enough to start with.

## Fields

| Field | Required | Description |
| :--- | :--- | :--- |
| `schema_version` | yes | Format version of the document: `1` to `3`, see [Versions](#versions) |
| `timezone` | yes | IANA time zone used for scheduling, for example `Europe/Berlin` or `UTC` |
| `accounts` | no | Servers that Recupero connects to |
| `task_sources` | no | Task lists to read tasks from |
| `calendars` | no | Calendars to read busy times from or to write scheduled events to |
| `sync` | no | How often the worker checks the servers for changes |
| `planning` | no | How tasks are planned into free time |
| `writing` | no | How the plan is written to the target calendar |

Unknown fields are rejected everywhere, including a `$schema` entry. This catches typing errors early.

### Identifiers

Each entry in `accounts`, `task_sources`, `calendars`, `planning.contexts` and `planning.rhythms` has an `id`. The worker uses it to tell which entries a change added, modified or removed, so keep it stable when you edit an entry. An id has 1 to 63 characters from `a`–`z`, `0`–`9`, `_` and `-` and starts with a letter or digit. Ids must be unique within their list.

### Accounts

Only CalDAV servers are supported so far.

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the account |
| `type` | `caldav` |
| `url` | Base URL of the server; must start with `https://` or `http://`. Task lists are discovered from here; `/.well-known/caldav` is tried too |
| `username` | User name; must not be empty |
| `password` | A reference to a secret file: `{ "secret_file": "<name>" }` |

### Task sources

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the task list |
| `account` | Id of the account the list lives on |
| `collection` | Path of the collection on the server; starts with `/`. Optional: without it, the worker reads every task list it finds on the account |

### Calendars

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the calendar |
| `account` | Id of the account the calendar lives on |
| `collection` | Path of the collection on the server; starts with `/` |
| `role` | `target` or `busy`, see below |
| `busy` | Which events block time: `auto` (default), `always` or `never`, see below |

- `target`: Recupero writes scheduled events to this calendar. Its existing events count as busy time. At most one calendar can be the target.
- `busy`: Recupero only reads this calendar to learn when you are busy.

Every configured calendar is read for busy time. `busy` decides which of its events block time:

- `auto`: an event blocks time unless it is marked as free (`TRANSP:TRANSPARENT`).
- `always`: every event blocks time, for example in a holiday calendar.
- `never`: no event blocks time, for example in a birthday calendar.

Cancelled events never block time. Recurring events are expanded by the server; where it cannot, Recupero expands them itself, in the event's own time zone, with `EXDATE`s and moved occurrences. Baïkal, for one, cannot expand the events of calendars created on its administration page (their time zone is a bare name); Recupero then stops asking it for a day and says so once in the log and in `status.json`. Setting a full `calendar-timezone` on such a calendar fixes it on the server.

### Sync

The worker asks every task list and calendar for its change token, one small request each, and fetches only what changed. It replans after a change and, without changes, every quarter of an hour. Its own writes do not count as changes.

| Field | Default | Description |
| :--- | :--- | :--- |
| `interval_seconds` | `30` | Seconds between two checks for changes, from 10 to 86400 |
| `quiet_interval_seconds` | `300` | Seconds between two checks while it is quiet: outside the working hours of every context, or after an hour without changes. From 10 to 86400 and not shorter than `interval_seconds` |
| `debounce_seconds` | `10` | Seconds without further changes before the worker replans, so that a series of edits leads to one replanning; from 0 to 300 |

A changed `instance.json` is read at once, see [Changing the configuration](#changing-the-configuration).

## Planning

`planning` decides when and how tasks are planned. Recupero plans the open to-dos into the free time of the next `horizon_days`: overdue ones first, then by priority, then by due date. A higher priority goes first only if no due date breaks because of it. To-dos that cannot meet their due date are planned late and reported as conflicts in [`status.json`](?page=operation#statusjson), never dropped.

| Field | Default | Description |
| :--- | :--- | :--- |
| `horizon_days` | `14` | Days ahead, starting today, into which tasks are planned; from 1 to 90 |
| `default_duration_minutes` | `30` | Duration of a task that has no estimate and no category rule with a duration; from 1 to 1440 |
| `min_block_minutes` | `15` | Free gaps shorter than this are not used; from 5 to 480. It also limits checklist items and rhythm units, see below |
| `buffer_minutes` | `10` | Free time kept around busy times and planned blocks; from 0 to 240 |
| `freeze_minutes` | `30` | Minutes ahead in which no new block starts and existing blocks stay where they are, unless a new busy time covers them; from 0 to 240 |
| `split.enabled` | `true` | Whether a task may be split into several blocks |
| `split.min_part_minutes` | `30` | No part of a split task is shorter than this; from 5 to 1440 |
| `contexts` | none | Areas of life with their own planning hours, see [Contexts](#contexts) |
| `categories` | none | Defaults for tasks by category, see [Category rules](#category-rules) |
| `rhythms` | none | Working rhythms such as the Pomodoro technique, see [Rhythms](#rhythms) |
| `travel` | off | Travel time to and from places, see [Travel time](#travel-time) |

A to-do's duration is its own estimate, else the `duration_minutes` of a matching category rule, else `default_duration_minutes`. What is already done is taken off: its `PERCENT-COMPLETE` or the time of its past blocks, whichever is more. An all-day due date means the end of that day.

Blocks already in the calendar stay where they are as long as they still fit; a change moves only the blocks it affects. If keeping blocks would make a due date fail that planning anew would meet, the due date wins.

### Contexts

A context is an area of life with its own planning hours, for example work and private time. Without contexts, Recupero plans from Monday to Friday, 09:00 to 17:00.

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the context |
| `hours` | When tasks of this context may be planned, per weekday, see below |
| `default` | `true` for the context that tasks matching no context go to. At most one context is the default; if none is marked, the first one is |
| `task_categories` | Tasks with one of these categories belong to this context (case-insensitive). This wins over `task_sources` |
| `task_sources` | Ids of task sources whose tasks belong to this context |
| `calendars` | Ids of calendars whose events count toward this context's daily budget |
| `event_categories` | Events with one of these categories count toward this context's daily budget too (case-insensitive) |
| `rhythm` | Id of the [rhythm](#rhythms) that tasks of this context are worked in. A category rule with a rhythm wins over this |

`hours` has one entry per weekday: `mon`, `tue`, `wed`, `thu`, `fri`, `sat` and `sun`. On a missing day nothing is planned. Each day has:

- `windows`: times of day in which tasks may be planned, each with `start` and `end` as `HH:MM`. `end` must be later than `start`; `24:00` is the end of the day. The windows must be in order and must not overlap.
- `max_minutes` (optional): the budget for the day, from 1 to 1440. Busy time from the context's `calendars` and `event_categories` counts toward it, and so do the planned blocks. Unlimited if omitted.

### Category rules

A category rule sets defaults for to-dos with that category (`CATEGORIES`). The name is matched case-insensitively; each name may appear only once.

| Field | Description |
| :--- | :--- |
| `name` | Category the rule applies to |
| `duration_minutes` | Duration of a task without its own estimate; from 1 to 1440 |
| `priority` | Priority of a task without its own, from 1 (highest) to 9 (lowest) |
| `split` | Whether such tasks may be split; overrides `split.enabled` |
| `rhythm` | Id of the [rhythm](#rhythms) that such tasks are worked in; overrides the rhythm of their context |

### Rhythms

A rhythm splits work into units with breaks in between, for example 25 minutes of work, 5 minutes of break and a long break of 15 minutes after four units (the Pomodoro technique). A task is worked in a rhythm only if its context or one of its category rules names one with `rhythm`; the rule wins over the context. Without a reference a task has no rhythm.

| Field | Description |
| :--- | :--- |
| `id` | Identifier of the rhythm |
| `work_minutes` | Length of one unit of work; from 5 to 480 |
| `break_minutes` | Free time between two units of the same task; from 0 to 240. It replaces `buffer_minutes` there |
| `long_break_minutes` | Free time after `long_break_after` units in a row; from 0 to 480 |
| `long_break_after` | After how many units in a row the long break comes; from 1 to 100 |

Give `long_break_minutes` and `long_break_after` together or not at all.

Each unit becomes a block of its own. The breaks stay free and count neither toward the task nor toward the daily budget. If what is left of a task after its last full unit is shorter than `min_block_minutes`, it joins the last unit. A rhythm takes precedence over `split`.

### Subtasks and checklists

Two kinds of to-dos are planned in parts. Neither needs a setting.

- **Subtasks**, to-dos with `RELATED-TO` a parent, are planned as to-dos of their own, with their own dates. The parent only gets the time its own estimate leaves after its subtasks' estimates; without an estimate of its own it gets no blocks.
- **Checklists**: Markdown checklist items in a to-do's description (`- [ ] text`, `- [x] text`, also with `*`, without a bullet or with `[X]`) each get blocks of their own, an equal share of the to-do's estimate (estimate divided by the number of items). Ticked-off items get none; the others keep their share. If the share is shorter than `min_block_minutes`, the to-do is planned as a whole. Item blocks may be shorter than `split.min_part_minutes`.

### Travel time

Recupero can plan travel time to and from places as blocks of its own in the target calendar. They are always busy and titled "Travel: …" or "Travel back: …", with where from and where to in the description. Travel time is off unless you enable it.

| Field | Default | Description |
| :--- | :--- | :--- |
| `enabled` | `false` | Whether travel time is planned and written at all |
| `default_minutes` | `15` | Minutes to or from a place that no entry in `places` matches; from 1 to 480 |
| `outbound` | `true` | Travel to an event or task, right before it |
| `return` | `true` | Travel back from an event or task, right after it |
| `places` | none | Minutes to and from particular places, see below |

Each entry in `places` has:

- `location`: text that is part of the place, for example `Main Street 1` or `Office`, matched case-insensitively with white space collapsed. Or coordinates in decimal degrees, for example `48.1372, 11.5755`, which match places within 100 m. Text never matches coordinates. Each location may appear only once.
- `minutes`: minutes to or from there, from 0 to 480. `0` means no travel time: a home office, say, or an online meeting written as text such as `Video call`.

The first entry that matches the place of an event or task wins. Between two places the longer of the two times counts.

#### What counts as a place

The place of an event or to-do comes from its `LOCATION`, with every link taken out (`https://…`, `www.…`, `tel:`, `sip:`, `mailto:`):

- `Room 4, https://…` is the place `Room 4`.
- A location of nothing but links is an online meeting: no place, no travel.
- Two decimal numbers within ±90 and ±180 (`48.1372, 11.5755`) or a `geo:` URI count as coordinates.
- If no text is left, the coordinates in `GEO` count.

A subtask without `LOCATION` or `GEO` is where its parent is.

#### When travel time is planned

- **Events** at a place that block time get travel before and after them. All-day events, events marked as free and Recupero's own blocks get none.
- **Errands**, to-dos at a place, get travel around their blocks. An errand is planned in one block, without its rhythm, and its visit with its travel must fit into one window of the working hours.

Events on the same day are chained: between two events at the same place there is no trip; between two places there is one trip, right before the second event, instead of a way back and a way there.

Errands at the same place in the same context that lie back to back are one visit: one way there before the first, one way back after the last, none in between. This holds for the checklist items of a to-do, for subtasks and for different to-dos; the travel blocks are then titled by the place. An errand is planned right before or after a visit to its place if that keeps its due date, even if there is free time earlier. Errands are not yet chained with events at the same place.

Travel time counts toward the daily budget of the context its event or to-do belongs to; it is no break.

Events are never moved. Recupero's blocks move out of the way of travel time, which is always written in full. Blocks that stay where they are (running, changed by hand or within `freeze_minutes`) stay even in travel time; `status.json` then reports a `travel_overlap` conflict for their to-do.

Travel blocks follow their event when it moves and are deleted with it. A travel block you edit stays as you left it while its event exists; one you delete is not written again while its event stays at that time.

## Writing

`writing` decides how the plan reaches the calendar with `role: target`. Without a target calendar, Recupero plans but writes nothing.

| Field | Default | Description |
| :--- | :--- | :--- |
| `dry_run` | `false` | Plan and report what would be written, but write nothing |
| `delete_past_blocks` | `false` | When a task, subtask or checklist item is done, delete its past blocks too. Off: they stay as a record of the work |

The plan goes to `plan.json` in the data directory. `status.json` reports a summary and what was written.

### Blocks in your calendar

Recupero writes one event per block, titled like the to-do (for a checklist item: the to-do and the item), with the to-do's description and the category `Recupero`. It marks its blocks with these properties:

- `X-RECUPERO-RELATED-TO`: the UID of the to-do (for a travel block: of the event or to-do).
- `X-RECUPERO-ITEM`: for a checklist item, a hash of the item's text. If you change an item's text, it counts as a new item.
- `X-RECUPERO-TRAVEL`: `to` or `back` for a travel block.
- `X-RECUPERO-HASH`: a hash over the block's UID, the to-do's UID, start, end, title, description, location and status. Times are taken in UTC and text is normalised, so a server or app that only reformats the event changes nothing. Alarms, colours and `TRANSP` are not part of it.

Recupero only ever changes or deletes its own blocks, and only if they did not change on the server meanwhile. A block changed there is read again, never overwritten. `blocks.json` in the data directory remembers every block.

What you do with a block in your calendar app:

- **Move or edit it** (time, title, a note, location, status): the hash no longer matches, and the block stays as you left it, for good. Only deleting it lets Recupero plan that time anew. A block that has the marker but no hash counts as edited.
- **Lengthen it**: the task gets that much more time. Its other blocks keep their length, and the blocks after it move later, those within `freeze_minutes` too.
- **Delete or cancel it** (`STATUS:CANCELLED`): the to-do is planned again at once, but not into that time.
- **Remove the marker**: the block becomes an ordinary event.

A to-do, subtask or checklist item is marked done in the task app only. Once it is done, or the to-do is deleted, its future blocks are deleted. Its past blocks stay, unless `delete_past_blocks` is on; it applies to done to-dos and items, not to deleted ones.

## Secrets

The configuration never contains passwords. It names a file in the secrets directory (`/run/secrets` in the container) instead:

```json
"password": { "secret_file": "caldav_home_password" }
```

The name must be a plain file name: letters, digits, `.`, `_` and `-`, not starting with a dot, no paths. The file holds the secret; one trailing line break is ignored. With Docker Compose, put the file into the `./secrets` directory, which is mounted as a whole, see [Installation](?page=installation#directories-and-secrets).

When the worker loads a configuration, it reports every secret file it cannot find in [`status.json`](?page=operation#statusjson) (`config.missing_secrets`, by name) and logs how many are missing. The configuration is loaded anyway.

## Changing the configuration

You can edit `instance.json` while the worker runs. The worker notices the change through file system events and, as these do not arrive on every file system, by checking the file every 30 seconds (see [`--poll-interval`](?page=operation#command-line)). It waits until the file has not changed for half a second, then:

- **valid file**: it becomes the active configuration. The log lists what was added, changed or removed.
- **invalid file**: it is rejected with the reason and the location of the error (a JSON Pointer such as `/calendars/1/account`). The worker keeps the last valid configuration. Before the first valid configuration it stays idle.
- **missing file**: treated like an invalid one; the active configuration stays in use.

The result is visible in the log and in [`status.json`](?page=operation#statusjson).

## Versions

`schema_version` is raised when a document may use settings that an older worker cannot read. A worker reads every version up to the one it supports. It rejects a file with a newer `schema_version` and keeps running with the last valid configuration.

| Version | Adds |
| :--- | :--- |
| `1` | The first version |
| `2` | Rhythms (`planning.rhythms`, `rhythm` in contexts and category rules) and `writing.delete_past_blocks` |
| `3` | Travel time (`planning.travel`); the version of release 0.1.0 |

Released versions are frozen: once a version is part of a release, its format does not change. Both schemas reject unknown keys, so any change, even a new optional setting, comes with the next version. The code repository keeps a copy of the schema of every released version in [`schema/released/`](https://github.com/recupero-app/recupero/tree/main/schema/released) (`instance-v3.schema.json` for 0.1.0).

## JSON Schema

The format is described by a JSON Schema (draft 2020-12). You can get it from the code repository, [`schema/instance.schema.json`](https://github.com/recupero-app/recupero/blob/main/schema/instance.schema.json), or from the program itself, which always matches the version you run:

```sh
recupero schema instance > instance.schema.json
# with the container image
docker run --rm ghcr.io/recupero-app/recupero:0.1.0 schema instance > instance.schema.json
```

Use it to validate the file or to get completion in your editor. As `$schema` is not allowed inside `instance.json`, associate the schema with the file in your editor's settings instead. Some rules go beyond the schema and are only checked by the worker: the time zone must exist, ids must be unique, references to accounts, calendars, task sources and rhythms must resolve, and at most one calendar and one context can be the target and the default.
