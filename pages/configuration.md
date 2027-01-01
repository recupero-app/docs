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
    "rebook_unfinished": true,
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
| `notifications` | no | Push notifications through ntfy, see [Notifications](#notifications); `schema_version` 4 |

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

#### Example: a holiday calendar

Recupero has no holiday setting of its own. You add the holidays as a calendar and decide with `busy` whether they block time. To get one, import an ICS file with the holidays of your region into a calendar on your DAV server, or subscribe to a holiday calendar in a client. Recupero reads only collections on the server, so the calendar needs a path there for `collection`.

**Holidays as days off.** With `always`, every event blocks time. A holiday is an all-day event, so the whole day is busy and nothing is planned on it:

```json
"calendars": [
  { "id": "main", "account": "home", "collection": "/calendars/alex/personal/", "role": "target" },
  { "id": "holidays", "account": "home", "collection": "/calendars/alex/holidays/", "role": "busy", "busy": "always" }
]
```

**Holidays for information only.** With `auto`, the default, an event blocks time unless it is marked as free (`TRANSP:TRANSPARENT`). Holiday feeds usually mark their days as free, so they then do not block. If your feed marks them as busy, or to be sure, use `never`:

```json
"calendars": [
  { "id": "main", "account": "home", "collection": "/calendars/alex/personal/", "role": "target" },
  { "id": "holidays", "account": "home", "collection": "/calendars/alex/holidays/", "role": "busy", "busy": "never" }
]
```

Keep in mind:

- **Busy time blocks every context.** A calendar blocks either all [contexts](#contexts) or none. A holiday that keeps work tasks off the day but still lets private tasks be planned is not possible yet.
- **Events that do not block are ignored entirely.** They do not count toward any context's daily budget either, even if the holiday calendar is listed in a context's `calendars` or its events match `event_categories`.
- **Events never open planning time.** Only the `hours` of a context do. A context meant for holidays therefore does not get its tasks planned on holidays only; it gets them in its working hours, like every context.

How the settings of a context work together is described under [How the planning settings work together](#how-the-planning-settings-work-together).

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
| `rebook_unfinished` | `true` | Book a to-do again that is still open when the day of its last block is over, see below |
| `split.enabled` | `true` | Whether a task may be split into several blocks |
| `split.min_part_minutes` | `30` | No part of a split task is shorter than this; from 5 to 1440 |
| `contexts` | none | Areas of life with their own planning hours, see [Contexts](#contexts) |
| `categories` | none | Defaults for tasks by category, see [Category rules](#category-rules) |
| `rhythms` | none | Working rhythms such as the Pomodoro technique, see [Rhythms](#rhythms) |
| `travel` | off | Travel time to and from places, see [Travel time](#travel-time) |

A to-do's duration is its own estimate (`X-RECUPERO-ESTIMATE`, else the one from its task app), else the `duration_minutes` of a matching category rule, else `default_duration_minutes`. What is already done is taken off: its `PERCENT-COMPLETE` or the time of its past blocks, whichever is more. An all-day due date means the end of that day.

A to-do, subtask or checklist item that is still open at the end of the day of its last block gets the time of that day again, in the next free slot. This repeats every day until it is done. The past block stays as a record. A to-do that still has blocks ahead is left alone until the last one has passed, what its `PERCENT-COMPLETE` says is done is not booked again, and a to-do fixed to a day (`X-RECUPERO-DAY`) is not moved to another one. With `rebook_unfinished` off, a past block counts as work done, even if you did not get to it.

Blocks already in the calendar stay where they are as long as they still fit; a change moves only the blocks it affects. If keeping blocks would make a due date fail that planning anew would meet, the due date wins.

### Contexts

A context is an area of life with its own planning hours, for example work and private time. Without contexts, Recupero plans from Monday to Friday, 09:00 to 17:00. How contexts, calendars, categories and the other planning settings act together, with examples, is described under [How the planning settings work together](#how-the-planning-settings-work-together).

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
- `max_minutes` (optional): the budget for the day, from 1 to 1440. Busy time from the context's `calendars` and `event_categories` counts toward it as far as it lies in the day's windows, and so do the planned blocks. Unlimited if omitted.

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

Each unit becomes a block of its own. The breaks stay free and count neither toward the task nor toward the daily budget. If what is left of a task after its last full unit is shorter than `min_block_minutes`, it joins the last unit. A rhythm takes precedence over `split`, also for a to-do that is [always split](#always-split).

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

## How the planning settings work together

Contexts, calendars, categories and the planning settings each answer one question. This section goes through them in the order Recupero asks them, then shows complete examples.

### Where a task may be planned: working hours

Tasks are planned only in the `hours` of a context, nowhere else. An event never opens planning time: an appointment on a Saturday does not make Saturday plannable, and a holiday does not either. If a day has no entry in `hours`, nothing of that context is planned on it.

Without any contexts, one context applies: Monday to Friday, 09:00 to 17:00, without a budget. As soon as you add a context, only the contexts you configure count.

The windows of different contexts may overlap, for example a work context from 08:00 to 18:00 and a private one from 17:00 to 21:00. Time taken by a block of one context is taken for all of them.

### Which context a task belongs to

Each open to-do of every task source is planned, in exactly one context:

1. The context its [`X-RECUPERO-CONTEXT`](#fine-tuning-a-single-task) names, if one by that id is configured.
2. Otherwise the first context, in the order of `contexts`, whose `task_categories` contain one of the to-do's categories.
3. Otherwise the first context whose `task_sources` contain the task list the to-do comes from.
4. Otherwise the context marked `default`, or the first context if none is.

So a category beats the task list: a to-do in the work list with the category `Private` goes to the context that lists `Private` in `task_categories`.

### What takes time away: busy events

Every configured calendar is read, and each of its events either blocks time or is ignored, as `busy` of its calendar decides (`auto`, `always` or `never`, see [Calendars](#calendars)). Cancelled events and Recupero's own blocks never block.

An event that blocks time blocks it **in every context**, whatever its calendar or categories. `buffer_minutes` of free time is kept before and after it.

`calendars` and `event_categories` of a context do not decide whether an event blocks; they only decide which daily budget it counts toward:

- A blocking event counts toward the budget (`max_minutes`) of each context that lists its calendar in `calendars` or one of its categories in `event_categories`.
- Only the part of the event that lies in the context's windows on that day counts. An evening appointment does not use up the budget of a context that ends at 17:00.
- An event that does not block counts nowhere, even if its calendar is listed.

A context's budget is used by the busy time that counts toward it, by its own blocks and by the travel time of its errands. The buffer and the breaks of a rhythm do not count.

### How long a task is and how it is cut into blocks

A to-do needs, in this order of precedence:

1. its own estimate: `X-RECUPERO-ESTIMATE` (set in the [task area](?page=ui#tasks)), else `X-ESTIMATED-DURATION`, else `DURATION` from the task app;
2. else `duration_minutes` of the first [category rule](#category-rules) that matches one of its categories;
3. else `default_duration_minutes`.

Many task apps set no estimate (OpenTasks, for one), so for them the category rule or the default decides, unless you set an estimate in the task area. Time already done is taken off, see [Planning](#planning).

The task is then placed into the earliest free time of its context:

- A gap is the free time in a window, less `buffer_minutes` toward every busy time and every block. Gaps shorter than `min_block_minutes` are not used.
- Blocks start on full five minutes.
- With `split.enabled` (or `split` of its category rule), a task may be spread over several gaps, no part shorter than `split.min_part_minutes`. Without, it gets one block in a gap long enough for all of it, or none.
- A single to-do can be [always split](#always-split) into blocks as long as its shortest part.
- With a [rhythm](#rhythms), the task is cut into units of `work_minutes` with the rhythm's breaks in between, whatever `split` says. A category rule's `rhythm` wins over the context's. The configuration UI offers templates for common rhythms.

### When a task is planned

- **Horizon**: Recupero plans from now to the end of `horizon_days`, today included.
- **Start**: a to-do's `DTSTART` is the earliest time it may be planned (an all-day start: the beginning of that day). A to-do that cannot be planned completely within the horizon is reported as deferred, not as a conflict, as long as it has no due date within the horizon. One whose start lies after the horizon is such a case. The status page of the configuration UI lists deferred to-dos, with the minutes already planned for those planned in part.
- **Order**: overdue to-dos first, then by priority, then by due date. A higher priority goes first only if no due date breaks because of it. The order holds on every planning run: a to-do planned again (after you delete a block, or **Reschedule** or **Reset progress** in the [task area](?page=ui#rescheduling)) or a new one takes the time of blocks of to-dos with a lower priority, which then move later. So a to-do without a due date does not keep sliding behind less important work, and one with a due date is not done as late as possible when earlier time was planned for less important work.
- **Freeze**: within `freeze_minutes` from now, no new block starts. Blocks that start in that time stay where they are, unless a busy event now covers them.
- **Stability**: a block in the calendar stays where it is as long as it still fits and no overdue to-do or one with a higher priority needs its time. Between to-dos of the same priority, blocks stay where they are. A block is not pulled forward when earlier time becomes free or is planned for a lower priority: a to-do keeps the blocks it has. Running blocks, blocks within `freeze_minutes` and blocks you moved or edited by hand never give way to a higher priority; travel blocks follow their event or to-do. Only if keeping the blocks would make a due date fail that planning anew would meet does the whole plan move. A block you move or edit by hand stays where you put it for good. A block you delete keeps its task out of that time: the task is planned elsewhere at once, while other tasks may use the time.

### Conflicts

When the plan cannot serve a to-do, [`status.json`](?page=operation#plan) and the status page of the UI list it with a reason:

| Reason | What it means | What helps |
| :--- | :--- | :--- |
| `late` | Planned, but it ends after its due date | More time before the due date: longer windows, a higher `max_minutes`, a smaller buffer, fewer other tasks; or a later due date |
| `no_time` | Not (fully) planned although its due date is within the horizon or has passed | The same as for `late`; with `split.enabled` off, also a long enough gap |
| `pinned_overlap` | A block you moved or edited by hand overlaps a busy time | Move or delete that block |
| `write_conflict` | A block changed on the server while Recupero wrote it | Nothing: it is read again and planned at the next run |
| `travel_overlap` | A block that stays where it is lies in travel time | Move or delete that block |

### Example: a work context with a duty calendar

Your employer's appointments are in a calendar called "Dienst". They should keep work tasks out of that time and count toward a work day of at most six hours of work. Private appointments should keep tasks out too, but leave the work budget alone.

```json
"calendars": [
  { "id": "main", "account": "home", "collection": "/calendars/alex/personal/", "role": "target" },
  { "id": "dienst", "account": "home", "collection": "/calendars/alex/dienst/", "role": "busy" }
],
"planning": {
  "buffer_minutes": 10,
  "split": { "enabled": true, "min_part_minutes": 30 },
  "contexts": [
    {
      "id": "work",
      "hours": {
        "mon": { "windows": [{ "start": "08:00", "end": "17:00" }], "max_minutes": 360 },
        "tue": { "windows": [{ "start": "08:00", "end": "17:00" }], "max_minutes": 360 },
        "wed": { "windows": [{ "start": "08:00", "end": "17:00" }], "max_minutes": 360 },
        "thu": { "windows": [{ "start": "08:00", "end": "17:00" }], "max_minutes": 360 },
        "fri": { "windows": [{ "start": "08:00", "end": "17:00" }], "max_minutes": 360 }
      },
      "task_sources": ["work-todos"],
      "calendars": ["dienst"]
    },
    {
      "id": "private",
      "default": true,
      "hours": {
        "mon": { "windows": [{ "start": "18:00", "end": "21:00" }] },
        "tue": { "windows": [{ "start": "18:00", "end": "21:00" }] },
        "wed": { "windows": [{ "start": "18:00", "end": "21:00" }] },
        "thu": { "windows": [{ "start": "18:00", "end": "21:00" }] },
        "fri": { "windows": [{ "start": "18:00", "end": "21:00" }] },
        "sat": { "windows": [{ "start": "10:00", "end": "14:00" }] }
      }
    }
  ]
}
```

On a Tuesday, "Dienst" has meetings from 09:00 to 11:00 and from 14:00 to 15:30, and your personal calendar has a dentist appointment from 12:00 to 13:00. At 07:30 the work list holds one task of three hours, which may be split.

- The meetings lie in the work window and count: 210 minutes. 150 minutes of the budget are left for work tasks.
- The dentist blocks time but counts toward no budget, as `main` is not in the work context's `calendars`.
- With the buffer, the free gaps are 08:00–08:50, 11:10–11:50, 13:10–13:50 and 15:40–17:00.
- The task gets 08:00–08:50, 11:10–11:50 and 13:10–13:50: 130 minutes. Only 20 minutes of budget are left, less than `min_part_minutes`, so the last 50 minutes go to Wednesday.
- A "Dienst" event from 18:30 to 20:00 would count nothing toward the work budget, as it lies outside the work window, but it would block the private evening.

Private to-dos, those from any other task list, go to `private`, as it is the default. A to-do in the work list goes there too if `private` lists one of its categories in `task_categories`.

### Example: a two-week shift pattern

You work early shifts and late shifts in turn, week by week. Recupero has no setting for this; a calendar with the shifts does it. Put the two shifts as recurring events into a calendar of their own, each repeating every second week:

```text
BEGIN:VEVENT
UID:early-shift
SUMMARY:Early shift
DTSTART;TZID=Europe/Berlin:20270104T060000
DTEND;TZID=Europe/Berlin:20270104T140000
RRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=MO,TU,WE,TH,FR
END:VEVENT
BEGIN:VEVENT
UID:late-shift
SUMMARY:Late shift
DTSTART;TZID=Europe/Berlin:20270111T140000
DTEND;TZID=Europe/Berlin:20270111T220000
RRULE:FREQ=WEEKLY;INTERVAL=2;BYDAY=MO,TU,WE,TH,FR
END:VEVENT
```

The first starts on Monday, 4 January 2027, the second a week later. Then give the calendar `busy: always`, so that the shifts block time even if the app that created them marked them as free, and let the working hours cover both shifts' free time:

```json
"calendars": [
  { "id": "main", "account": "home", "collection": "/calendars/alex/personal/", "role": "target" },
  { "id": "shifts", "account": "home", "collection": "/calendars/alex/shifts/", "role": "busy", "busy": "always" }
],
"planning": {
  "contexts": [
    {
      "id": "private",
      "hours": {
        "mon": { "windows": [{ "start": "07:00", "end": "22:00" }], "max_minutes": 180 },
        "tue": { "windows": [{ "start": "07:00", "end": "22:00" }], "max_minutes": 180 },
        "wed": { "windows": [{ "start": "07:00", "end": "22:00" }], "max_minutes": 180 },
        "thu": { "windows": [{ "start": "07:00", "end": "22:00" }], "max_minutes": 180 },
        "fri": { "windows": [{ "start": "07:00", "end": "22:00" }], "max_minutes": 180 },
        "sat": { "windows": [{ "start": "10:00", "end": "18:00" }] },
        "sun": { "windows": [{ "start": "10:00", "end": "18:00" }] }
      }
    }
  ]
}
```

In an early-shift week, tasks are planned from 14:10 to 22:00 (the shift plus the buffer of 10 minutes); in a late-shift week from 07:00 to 13:50. As the windows only say when planning is possible at all, they must span both kinds of day; the shifts take their part away. `shifts` is not in the context's `calendars`, so the shifts do not use up the 180 minutes of a work day. A day off is simply a day without a shift: delete or move that occurrence in your calendar app.

How a calendar of whole days off (public holidays) is set up is shown under [Calendars](#calendars).

### Example: two workers for two target calendars

One worker writes to one target calendar. To have, say, work tasks planned into one calendar and private tasks into another, run two workers. Each needs:

- its own `instance.json` with its own target calendar and its own task lists. Give `collection` for each task source: without it, a worker reads every task list of the account, and both workers would plan the same to-dos;
- its own data directory, as `blocks.json` there belongs to one target calendar, and its own status directory;
- the other worker's target calendar as a calendar with `role: busy`.

The work worker's calendars and task lists:

```json
"task_sources": [
  { "id": "work-todos", "account": "home", "collection": "/calendars/alex/work-tasks/" }
],
"calendars": [
  { "id": "work-plan", "account": "home", "collection": "/calendars/alex/work-plan/", "role": "target" },
  { "id": "home-plan", "account": "home", "collection": "/calendars/alex/home-plan/", "role": "busy" }
]
```

And the private worker's, the other way round:

```json
"task_sources": [
  { "id": "home-todos", "account": "home", "collection": "/calendars/alex/home-tasks/" }
],
"calendars": [
  { "id": "home-plan", "account": "home", "collection": "/calendars/alex/home-plan/", "role": "target" },
  { "id": "work-plan", "account": "home", "collection": "/calendars/alex/work-plan/", "role": "busy" }
]
```

With Docker Compose, two services with their own directories and volumes; the other settings are as in [Installation](?page=installation#docker-compose):

```yaml
services:
  worker-work:
    image: ghcr.io/recupero-app/recupero:0.1.0
    volumes:
      - ./work/config:/config:ro
      - work-data:/data
      - work-status:/status
      - ./secrets:/run/secrets:ro
  worker-home:
    image: ghcr.io/recupero-app/recupero:0.1.0
    volumes:
      - ./home/config:/config:ro
      - home-data:/data
      - home-status:/status
      - ./secrets:/run/secrets:ro

volumes:
  work-data:
  work-status:
  home-data:
  home-status:
```

A configuration UI edits one `instance.json`; for two workers, run one UI for each.

> **Note:** A worker leaves out only the blocks in its own target calendar. What is in the other worker's target, its blocks included, counts as busy like any event. So each worker plans around the blocks the other has written. They plan independently, though: when both plan at the same moment, two blocks can overlap until one of them plans again.

### Example: one-hour blocks, never split

Every task should be one block of an hour, never cut into pieces:

```json
"planning": {
  "default_duration_minutes": 60,
  "buffer_minutes": 10,
  "split": { "enabled": false }
}
```

- A to-do without an estimate and without a category rule with `duration_minutes` gets 60 minutes, in one block.
- A to-do with an estimate keeps it. One of two hours needs a single free gap of two hours; until there is one, it is not planned.
- The gap must be 60 minutes **after** the buffer. Take a window from 08:00 to 12:00 with meetings from 09:00 to 10:00 and from 11:15 to 12:00. The gaps are 08:00–08:50 (50 minutes, as the buffer before 09:00 is taken off) and 10:10–11:05 (55 minutes). Neither holds an hour, so nothing is planned that morning. With `buffer_minutes: 0`, both 08:00–09:00 and 10:00–11:00 would fit.
- Two one-hour blocks follow each other with the buffer in between: 13:00–14:00, then 14:10–15:10.

To have long tasks worked in one-hour pieces as well, use a rhythm instead. It cuts every task into units of `work_minutes`, whatever `split` says:

```json
"rhythms": [{ "id": "hourly", "work_minutes": 60, "break_minutes": 10 }]
```

Name it with `"rhythm": "hourly"` in a context or a category rule. A task of two and a half hours then gets two blocks of an hour and one of half an hour, at least ten minutes apart.

## Notifications

The worker can send push notifications through an [ntfy](https://ntfy.sh) server, your own or a public one, to the ntfy app on your phone or desktop. They are off unless `notifications.ntfy.enabled` is `true`. This needs `schema_version` 4, which is not part of a release yet.

```json
"notifications": {
  "ntfy": {
    "enabled": true,
    "url": "http://ntfy:80",
    "topic": "recupero",
    "token": { "secret_file": "ntfy-token" },
    "events": { "deferred": true, "block_soon": true, "block_soon_minutes": 10 }
  }
}
```

| Field | Default | Description |
| :--- | :--- | :--- |
| `enabled` | `false` | Send notifications |
| `url` | required | Base URL of the ntfy server, `http://` or `https://`, without user name, query or `#` |
| `topic` | required | Topic to publish to: 1 to 64 characters from `A-Z`, `a-z`, `0-9`, `_` and `-` |
| `token` | none | A [secret file](#secrets) with an access token, sent as `Authorization: Bearer` |
| `priority` | `default` | `min`, `low`, `default`, `high` or `urgent`; errors are sent one level higher |
| `include_titles` | `true` | Put the titles of to-dos and blocks into the messages. `false`: a message only says what happened and how often |
| `events` | see below | Which events notify |

| Event | Default | Notifies when |
| :--- | :--- | :--- |
| `no_time` | `true` | A to-do finds no time before its due date ([conflict](#conflicts) `no_time`) |
| `late` | `true` | A to-do is planned to end after its due date (`late`) |
| `deferred` | `false` | A to-do without a due date finds no time within the planning horizon |
| `other_conflicts` | `false` | Any other [conflict](#conflicts): `pinned_overlap`, `write_conflict`, `travel_overlap` |
| `errors` | `true` | Reading the task lists or calendars fails twice in a row, or writing the blocks fails; and again when it works |
| `block_soon` | `false` | A block, or travel to it, starts within `block_soon_minutes` (1 to 120, default 5) |

Each event is told once, when it starts, not on every planning run. New events of one kind are sent as one message, with up to five titles. A conflict that goes away and comes back is told again. The worker keeps what it has told in `notifications.json` in the data directory, so a restart does not repeat it. Switching an event on does not tell what is already there; switching notifications on does.

Messages are sent in the background: a slow or unreachable ntfy server never holds up planning. A message that fails is logged and dropped, not sent again. Only the worker talks to ntfy; recupero-web does not.

Anyone who knows a topic on a public server can read it. Pick a topic that is hard to guess, or use your own server with an access token.

## Fine-tuning a single task

The planning settings apply to every to-do of a category, a task list or a context. A single to-do can be planned differently with `X-RECUPERO-*` properties on its `VTODO`. A property beats the category rule, the context and the defaults; one that is not set leaves them in charge.

| Property | Value | What it does |
| :--- | :--- | :--- |
| `X-RECUPERO-EXCLUDE` | `TRUE` or `FALSE` | `TRUE`: the to-do is not planned. Its future blocks go, as for a to-do that was deleted; blocks that have started or that you changed by hand stay. |
| `X-RECUPERO-ESTIMATE` | duration, e.g. `PT1H30M` | How long the to-do takes, instead of `X-ESTIMATED-DURATION` or `DURATION` from the task app, a category rule or `default_duration_minutes`. Up to 7 days (`PT168H`). Time already done is still taken off. |
| `X-RECUPERO-CONTEXT` | id of a context | Plans the to-do in that context, whatever its categories and task list say. |
| `X-RECUPERO-SPLIT` | `TRUE`, `FALSE` or `ALWAYS` | Whether the to-do may be spread over several blocks, instead of `split.enabled` or `split` of its category rule. `ALWAYS`: it is cut into blocks as long as its shortest part, see [Always split](#always-split). |
| `X-RECUPERO-MIN-PART` | duration, e.g. `PT30M` | Shortest part when it is split, instead of `split.min_part_minutes`. With `X-RECUPERO-SPLIT:ALWAYS`, the length of the blocks. |
| `X-RECUPERO-MAX-PART` | duration, e.g. `PT1H30M` | No block of it is longer. A longer to-do is split even if splitting is off. |
| `X-RECUPERO-RHYTHM` | id of a rhythm, or `NONE` | Works the to-do in that rhythm, instead of the one of its category rule or context. `NONE`: no rhythm. |
| `X-RECUPERO-TRAVEL-TIME` | duration, e.g. `PT20M` | Travel time each way for an errand, instead of `travel.places` and `travel.default_minutes`. `PT0M`: no travel time, although the to-do has a place. Needs `travel.enabled` and a place. |
| `X-RECUPERO-DAY` | date, e.g. `20261215` | Plans the to-do on that day only, in the configured time zone. If it does not fit there, it is not planned elsewhere. |
| `X-RECUPERO-WINDOW` | `HHMM-HHMM`, e.g. `1400-1700` | Plans the to-do only in that time of day, within the hours of its context. |

Durations are iCalendar durations: `PT` followed by hours (`H`) and minutes (`M`), such as `PT45M` or `PT2H`. A value that cannot be read, or an id that is not configured, counts as not set; `GET /v1/tasks` of the worker names it as a warning.

The rules between the settings stay: a rhythm beats splitting, and travel time makes a to-do one block per trip, without a rhythm. Checklist items follow the controls of their to-do; subtasks have their own.

Recupero never writes the standard fields of iCalendar: the estimate (`X-ESTIMATED-DURATION`, `DURATION`), the earliest start (`DTSTART`), the due date (`DUE`) and the priority (`PRIORITY`). Change those in your task app. Only for the estimate is there a property of its own, `X-RECUPERO-ESTIMATE`, as many task apps have no field for it; when both are set, it wins.

### Always split

`X-RECUPERO-SPLIT:TRUE` only allows splitting: a to-do still gets one block where there is room for all of it. With `ALWAYS` it is cut into blocks as long as its shortest part (`X-RECUPERO-MIN-PART`, else `split.min_part_minutes`), even in a gap long enough for all of it.

| Estimate | Shortest part | Blocks |
| :--- | :--- | :--- |
| 3 h | 30 min | six of 30 min |
| 1 h 40 min | 30 min | 30, 30 and 40 min: a shorter rest joins the last block |
| 50 min | 30 min | one of 50 min: too short for two parts |

The blocks may lie on the same day, with `buffer_minutes` between them.

- `X-RECUPERO-MAX-PART` still caps every block. If the rest would make the last block longer than that, it becomes a block of its own, which may be shorter than the shortest part: 1 h 50 min with parts of 30 min and at most 45 min gives 30, 30, 30 and 20 min. If the longest block is below the shortest part, the blocks are as long as the longest block.
- As with all splitting, checklist items stay one block each, a rhythm's units are the parts, and a to-do with travel time is one block per trip.
- When you switch a to-do to `ALWAYS`, its future blocks of another length are planned anew. Blocks you changed by hand, blocks in the past and blocks within `freeze_minutes` stay as they are; what is left is cut around them.

### How the properties are written

Recupero writes them into a to-do only when a change is saved through the worker's API (`PUT /v1/tasks/<uid>/controls`); the worker never changes a to-do on its own. The [task area](?page=ui#tasks) of `recupero-web` shows and saves them in the browser. The worker then:

- reads the to-do fresh and writes it back only if it has not changed since you looked at it (`If-Match` with its `ETag`); otherwise the save is refused and you see the current state;
- changes only the `X-RECUPERO-*` properties you changed and `LAST-MODIFIED`, and leaves every other line of the object as it was, properties of other apps included;
- plans again at once.

Some task apps drop properties they do not know when they save a to-do. If a setting vanishes after you edited the to-do in another app, that app is the cause.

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
- `X-RECUPERO-HASH`: a hash over the block's UID, the to-do's UID, start, end, title, description, location, status and, if the block has one, its colour. Times are taken in UTC and text is normalised, so a server or app that only reformats the event changes nothing. Alarms and `TRANSP` are not part of it.

#### Colours

A block takes the colour of its to-do (`COLOR`), else the colour of the to-do's task list, else none. A travel block to or from an errand takes the errand's colour. Blocks are written with `COLOR` (RFC 7986), which only allows CSS colour names, so a list colour such as `#3A87AD` becomes the nearest named colour (`steelblue`). When you change the colour of a to-do or a list, Recupero rewrites its blocks.

Not every app shows the colour of a single event: Nextcloud Calendar and DAVx⁵ (Android) do, Thunderbird and Apple Calendar largely don't. Thunderbird colours events by category instead: give the category `Recupero` a colour there to tell the blocks from other events.

When Recupero moves or changes a block, it writes the whole event anew. What it does not write itself, such as a reminder you added, is lost then, and a free/busy setting you changed is set back to busy. Neither of the two counts as editing the block.

Recupero only ever changes or deletes its own blocks, and only if they did not change on the server meanwhile. A block changed there is read again, never overwritten. `blocks.json` in the data directory remembers every block.

What you do with a block in your calendar app:

- **Move or edit it** (time, title, a note, location, status, colour): the hash no longer matches, and the block stays as you left it, for good. Only deleting it lets Recupero plan that time anew. A block that has the marker but no hash counts as edited.
- **Lengthen it**: the task gets that much more time. Its other blocks keep their length, and the blocks after it move later, those within `freeze_minutes` too.
- **Delete or cancel it** (`STATUS:CANCELLED`): the to-do is planned again at once, but not into that time.
- **Delete a block that has passed**: a past block counts as time spent on its to-do. Deleted, it no longer does, and the to-do gets that time again in a new slot. This is how you reschedule work you could not do, for example when you entered an event over blocks afterwards because you were busy then. Recupero sees this for past blocks of the last 7 days: it reads the calendars back to the earliest past block it keeps, at most that far.
- **Remove the marker**: the block becomes an ordinary event.

To reset a to-do whose planned blocks were not used for it, the worker deletes all its blocks that have begun on request (`POST /v1/tasks/<uid>/reset`, however old they are), and a single block with `DELETE /v1/blocks/<uid>`; see [the internal API](?page=operation#internal-api). It deletes only blocks that still have the `ETag` it knows, and nothing with `dry_run`.

A to-do, subtask or checklist item is marked done in the task app only. Once it is done, or the to-do is deleted, its future blocks are deleted. Its past blocks stay, unless `delete_past_blocks` is on; it applies to done to-dos and items, not to deleted ones.

## Secrets

The configuration never contains passwords. It names a file in the secrets directory (`/run/secrets` in the container) instead:

```json
"password": { "secret_file": "caldav_home_password" }
```

The name must be a plain file name: letters, digits, `.`, `_` and `-`, not starting with a dot, no paths. The file holds the secret; one trailing line break is ignored. With Docker Compose, put the file into the `./secrets` directory, which is mounted as a whole, see [Installation](?page=installation#directories-and-secrets).

The access token of [notifications](#notifications) is a secret file too: `"token": { "secret_file": "ntfy-token" }`.

When the worker loads a configuration, it reports every secret file it cannot find in [`status.json`](?page=operation#statusjson) (`config.missing_secrets`, by name) and logs how many are missing. The ntfy token counts only while notifications are on. The configuration is loaded anyway.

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
| `4` | Push notifications (`notifications`); not released yet, in `edge` builds |

Released versions are frozen: once a version is part of a release, its format does not change. Both schemas reject unknown keys, so any change, even a new optional setting, comes with the next version. The code repository keeps a copy of the schema of every released version in [`schema/released/`](https://github.com/recupero-app/recupero/tree/main/schema/released) (`instance-v3.schema.json` for 0.1.0).

## JSON Schema

The format is described by a JSON Schema (draft 2020-12). You can get it from the code repository, [`schema/instance.schema.json`](https://github.com/recupero-app/recupero/blob/main/schema/instance.schema.json), or from the program itself, which always matches the version you run:

```sh
recupero schema instance > instance.schema.json
# with the container image
docker run --rm ghcr.io/recupero-app/recupero:0.1.0 schema instance > instance.schema.json
```

Use it to validate the file or to get completion in your editor. As `$schema` is not allowed inside `instance.json`, associate the schema with the file in your editor's settings instead. Some rules go beyond the schema and are only checked by the worker: the time zone must exist, ids must be unique, references to accounts, calendars, task sources and rhythms must resolve, and at most one calendar and one context can be the target and the default.
