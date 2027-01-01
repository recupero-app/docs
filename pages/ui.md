# Configuration UI

`recupero-web` edits `instance.json` in the browser and shows what the worker is doing. It runs next to the worker in a container of its own, image `ghcr.io/recupero-app/recupero-web`. It is optional: the worker runs just as well with a hand-written `instance.json`. See [Installation](?page=installation#docker-compose) for setting it up.

The UI writes the configuration; the worker reads it. The UI never reads the secret files and never talks to a CalDAV server itself: for status, plan, connection test and preview it asks the worker over the worker's [internal API](?page=operation#internal-api).

## Configuration and tasks

`recupero-web` has two areas behind one login: the configuration pages on this page, and the [task area](#tasks) under `/pwa/` for fine-tuning single to-dos. After the login a visit starts in the task area, or on the configuration pages as long as no CalDAV account is saved. *To-dos* in the sidebar and *Settings* in the task area switch between the two.

## Pages

| Page | What it does |
| :--- | :--- |
| Status | The worker's state: the active configuration, missing secret files, the last read of the task lists and calendars, and the current plan with its conflicts. It also lists the deferred to-dos, partly planned or not planned at all |
| Accounts | CalDAV accounts, with a [connection test](#connection-test) |
| Task lists & calendars | Task sources and calendars with their roles. The path of each is picked from the calendars the account's connection test found (**Find the calendars and task lists of account …**); typing it still works, and a pasted URL on the account's server is turned into its path |
| Contexts & working hours | Contexts, their hours per weekday and budgets |
| Planning | Planning settings and rhythms |
| Travel time | Travel time and places |
| Category rules | Rules per category of to-do |
| Notifications | Push notifications through ntfy: server, topic, token file and which events notify |
| Sync & writing | How often the worker checks for changes, and how it writes to the calendar |
| Preview | The plan with the edited configuration, see [Preview](#preview) |
| JSON | The whole file as JSON |
| History | Backups of earlier versions, see [Saving and backups](#saving-and-backups) |
| Login | Log in and out |

The fields follow [Configuration](?page=configuration). Changes on several pages are kept as a draft in the browser until you save them. A form's **Apply** button changes the draft only; `instance.json` changes, and the worker sees the change, only with **Save to instance.json** in the bar at the top, which stays visible while there are unsaved changes.

Fields for categories, on **Contexts & working hours** and **Category rules**, offer an A–Z list of the categories that to-dos and events on the CalDAV server already use; typing a name by hand still works. A category kept only in a calendar app's own settings appears in the list once an item uses it.

## Tasks

The task area lists your open to-dos as the worker last read them, the soonest due first. Subtasks (to-dos with a parent, `RELATED-TO`) stand indented below their to-do. **Filter** narrows the list by title, category or task list; a matching subtask is shown with the to-dos above it, which are dimmed if they do not match themselves. **Reload** reads the list again. Next to a to-do's title, one tag names each of Recupero's controls that is set for it, such as `estimate: 1 h 30 min`, `context: work`, `never split`, `longest block: 1 h` or `time of day: 09:00–12:00`; a to-do without any has no tags. A to-do opens to show its due date, start, priority, the estimate from your task app, categories and task list (read only: change them in your task app), and warnings about controls that have no say, such as an unknown context.

Below that are Recupero's controls of the to-do, the `X-RECUPERO-*` properties described in [Fine-tuning a single task](?page=configuration#fine-tuning-a-single-task):

| Field | Property |
| :--- | :--- |
| Planning | `X-RECUPERO-EXCLUDE`: **Do not plan this to-do** or **Plan this to-do** |
| Estimate | `X-RECUPERO-ESTIMATE` |
| Context | `X-RECUPERO-CONTEXT`, from the contexts of the saved configuration |
| Splitting | `X-RECUPERO-SPLIT`: **May be split**, **Always split** (blocks as long as the shortest part, see [Always split](?page=configuration#always-split)) or **Never split** |
| Shortest part | `X-RECUPERO-MIN-PART` |
| Longest block | `X-RECUPERO-MAX-PART` |
| Rhythm | `X-RECUPERO-RHYTHM`, from the rhythms of the saved configuration, or **No rhythm** |
| Travel time each way | `X-RECUPERO-TRAVEL-TIME` |
| Only on this day | `X-RECUPERO-DAY` |
| Time of day | `X-RECUPERO-WINDOW`, from and to |

A field that is **not set** follows your settings, and says what applies now. Durations are shown as `1 h 30 min`; type them like that, as `90` (minutes), `1:30` or in the iCalendar form the worker stores, such as `PT1H30M`. They are whole minutes, up to 24 hours; an estimate up to 7 days.

**Estimate** is for task apps without an estimate field, or to plan a to-do with another duration than the one its task app has. Under it, **Applies now** shows the estimate the worker plans with and where it comes from: set here, from `X-ESTIMATED-DURATION` or `DURATION` of the task app, from its category, or the default. It is the whole estimate; time already done is taken off when planning. Empty the field and **Save** to remove `X-RECUPERO-ESTIMATE`; the estimate of the task app is never changed.

Nothing is written while you edit: **Not saved yet** shows under a to-do with changes. **Save** sends only the controls you changed, and the worker writes them into the to-do as described in [How the properties are written](?page=configuration#how-the-properties-are-written); **Undo changes** puts the fields back. If the to-do was changed elsewhere since the list was read, the save is refused instead of overwriting that change: **Reload** and change it again. A to-do whose server sends no `ETag` cannot be changed here.

The browser sends the change to `recupero-web`, which passes it on to the worker (`GET /api/tasks`, `PUT /api/tasks/<uid>/controls`, `DELETE /api/blocks/<uid>`, `POST /api/tasks/<uid>/reset`); only the worker talks to the CalDAV server, with the account's password, which never reaches the browser.

The task area can be installed as an app (a PWA) from the browser's menu, or with **Add to Home Screen** on iPhone and iPad, and gets Recupero's icon. It keeps its pages for when there is no network and then opens with a note that it is offline; to-dos are read and saved only online, never later.

### Rescheduling

An open to-do also lists its **Blocks in the calendar**, each marked done, now or planned. **Reschedule** deletes one block from the calendar, so that its time is planned anew; for a past block, its time no longer counts as done. **Reset progress** deletes all blocks of the to-do that have begun, for when you did not use the planned time for it: none of it counts as done any more, and the to-do is planned anew in full. Both ask first, and both are refused with `dry_run` or when a block was changed in the calendar meanwhile (**Reload** and try again). Deleting a block in your calendar app does the same for blocks of the last 7 days; see [What you do with a block](?page=configuration#writing). A to-do planned anew may take time planned for to-dos of a lower priority; see [When a task is planned](?page=configuration#when-a-task-is-planned).

## Hints

Every page has a **?** button next to its heading. It shows or hides a few short hints on the page: what it does, its main fields and common pitfalls. The hints are part of the UI; nothing is loaded from elsewhere. They end with a link to the matching part of this documentation, which opens in a new tab only when you follow it.

## Saving and backups

The browser checks input as you type. Before it writes, the UI checks the whole file with the worker's own rules and refuses a file the worker would reject. It writes the file atomically, and the worker picks it up by itself.

If `instance.json` was changed since the UI loaded it, for example by hand, the UI does not save. It shows the difference, and saves only when you choose **Overwrite anyway**.

Before every save, the UI keeps the file as it was as `instance.json.<UTC time>.backup` next to it, for example `instance.json.20261210T101500Z.backup`. The **History** page lists the backups, compares them with the current file, restores one (which is saved like any other change, with a backup of the current file) and deletes them. By default all backups are kept. `RECUPERO_WEB_BACKUPS` limits them: a number such as `30` keeps the newest 30, a number of days such as `30d` those of the last 30 days; `0` keeps all. The UI removes the others when you save.

## Secrets

The UI only names secret files, as `instance.json` does; it never shows or stores a password. Put the files into the secrets directory yourself, see [Installation](?page=installation#directories-and-secrets). The worker reports files that are missing (`config.missing_secrets` in [`status.json`](?page=operation#statusjson)), and the status page shows them.

## Connection test

Only the worker reads the secrets, so it runs the connection test for the UI. So that a session in the UI cannot send a secret to a server of its choosing:

- **A saved account** is tested by its id. The worker uses its secret file only with the URL and user name saved with it in `instance.json`.
- **A new or changed account** is tested with a password you type once. It goes with that one request and is never stored, logged or sent back; the password field is write-only. A request cannot pair a URL with a secret file.
- **Redirects** are followed only to the same scheme, host and port, at most five times, and the credentials are sent only there. Writes (`PUT`, `DELETE`, `MKCALENDAR`) follow no redirect at all.
- **TLS** is always verified, against the Mozilla root certificates built into the image. There is no switch to turn that off. A server in your LAN with a certificate of its own needs a certificate from a public CA, a reverse proxy that has one, or plain `http://` inside a trusted network.
- **The answer is a summary**: whether the server answered, whether it accepted the credentials, the calendars found with their paths, names and kinds, and an error category (for example `unreachable`, `tls`, `auth_failed`, `redirect_refused`, `not_caldav`). Nothing else from the server reaches the UI.
- **Rate limit**: at most five connection tests a minute; more are refused with `429`.

## Preview

The preview plans with the edited configuration, saved or not, and writes nothing to your calendar. Its accounts must be the saved ones, unchanged; save new or changed accounts first. The UI draws the result as a calendar with the blocks' titles, the busy times and what became of each task. One preview runs at a time; another one gets `409`.

The calendar shows a week at a time, or all days as a list. The first week starts today, as the worker reads no calendar before now; if only one or two days of the week are left, it takes the next week too. The other weeks start on the first day of the week of your browser's language. A week wider than the page scrolls sideways, with the hours staying in view; the button at its top right shows it enlarged over the whole window.

Optionally (off by default), the worker also writes the planned blocks into a temporary calendar on the target calendar's server (`MKCALENDAR`), so that you can look at them in your calendar app. It is deleted when you discard the preview, or after 30 minutes at the latest. A server that cannot create calendars is reported as such.

Task titles reach the UI only from the worker's memory; neither writes them to disk or to the log.

What this does not cover: whoever can save the configuration can point an account to another URL, and the worker then uses its secret there. Saving is limited to logged-in users and leaves a backup of every earlier version.

## Login

The UI asks for a token and a TOTP code from an authenticator app (RFC 6238: SHA-1, 30 seconds, six digits). Then it sets a session cookie (`HttpOnly`, `SameSite=Strict`) that is valid for 12 hours. The cookie is `Secure` when the request came over HTTPS through a trusted proxy, see [Behind a reverse proxy](?page=installation#behind-a-reverse-proxy) and `RECUPERO_WEB_SECURE_COOKIE` below.

- **Generated:** without files, the UI makes a token and a TOTP secret at its first start, prints them once to its log (`docker compose logs web`) and keeps them in its state directory as `/state/login.json`, the token only as a hash. To start over, delete that file (or the `web-state` volume) and restart the UI.
- **As files:** `RECUPERO_WEB_TOKEN_FILE` holds the token, `RECUPERO_WEB_TOTP_FILE` the TOTP secret in base32. Either one that is not given is generated. The token needs at least 16 characters, the secret at least 16 bytes (26 base32 characters); with shorter ones the UI does not start.
- **Each code works once**, also across restarts: the last one used is kept in `/state/totp-step`. If it cannot be saved there, the login is refused.
- **Failed logins** count per client (an IPv4 address or an IPv6 /64 network), replayed codes too. After five, that client waits a minute, twice as long after each further failure, up to an hour. A successful login resets the count. All clients together may fail 100 times, then once per 36 seconds. So one client guessing cannot lock you out. Behind a reverse proxy, set [`RECUPERO_WEB_TRUSTED_PROXIES`](?page=installation#behind-a-reverse-proxy), or all clients share one count.

`RECUPERO_WEB_AUTH=none` turns the login off. Use it only behind something that already checks who may enter, such as a reverse proxy with its own login. The allowed hosts still apply and are then the only thing that stops a foreign web page from driving the UI.

## Allowed hosts

The UI answers only requests whose `Host` header is on its list of allowed hosts; any other host gets `421 Misdirected Request`. Only `GET /healthz` answers to every host. This guards against DNS rebinding: a foreign web page whose name resolves to the UI's address must not drive the UI, for example to point an account at its own server.

- **Default:** `localhost`, `127.0.0.1` and `[::1]`, each with the port of `--addr` (`8082`). Open the UI as `http://localhost:8082`.
- **Your own list:** `RECUPERO_WEB_ALLOWED_HOSTS` (`--allowed-hosts`), comma-separated, replaces the default. An entry is a name or IP address, with or without a port: `ui.example.org` allows it on any port, `192.168.1.20:8082` only on that port. List the names you type in the browser's address bar; when the port is mapped to another one (`9000:8082`), list the port the browser uses (`localhost:9000`).

See [Behind a reverse proxy](?page=installation#behind-a-reverse-proxy) for the proxy's name and `Host` header.

## Security headers

- **Content Security Policy:** everything from the UI itself, nothing inline, no frames (`frame-ancestors 'none'`, `X-Frame-Options: DENY`). The UI loads no external assets; its front end, [markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js) and its libraries, is part of the image.
- **Changes:** every request that changes something must come from the UI's own origin (`Origin` an allowed host) and carry the session's CSRF token; others get `403`.
- Further headers: `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy: same-origin`, a restrictive `Permissions-Policy`, and no caching of API answers.

## Command line

```text
recupero-web serve         Serve the configuration UI (the default command of the image)
recupero-web healthcheck   Ask a running UI whether it is healthy
recupero-web --version
```

Options of `recupero-web serve`; each can also be set with an environment variable:

| Option | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `--addr` | `RECUPERO_WEB_ADDR` | `127.0.0.1:8082` (image: `0.0.0.0:8082`) | Address to serve the UI on |
| `--config-dir` | `RECUPERO_CONFIG_DIR` | `/config` | Directory with `instance.json` and its backups; must be writable |
| `--state-dir` | `RECUPERO_WEB_STATE_DIR` | `/state` | The UI's own state, such as the generated login |
| `--site-dir` | `RECUPERO_WEB_SITE_DIR` | `/site` | The pages, scripts and styles; part of the image |
| `--worker-url` | `RECUPERO_WORKER_URL` | `http://127.0.0.1:8081` | The worker's internal API |
| `--api-key-file` | `RECUPERO_API_KEY_FILE` | `/api-key/key` | The key of the worker's [internal API](?page=operation#internal-api), made by the worker; read-only for the UI |
| `--auth` | `RECUPERO_WEB_AUTH` | `totp` | `totp` (token and TOTP code) or `none` |
| `--token-file` | `RECUPERO_WEB_TOKEN_FILE` | none (generated) | File with the login token |
| `--totp-file` | `RECUPERO_WEB_TOTP_FILE` | none (generated) | File with the TOTP secret in base32 |
| `--secure-cookie` | `RECUPERO_WEB_SECURE_COOKIE` | `auto` | When to mark the session cookie `Secure`: `auto` on requests that a trusted proxy marks with `X-Forwarded-Proto: https`; `true` always (`--secure-cookie` alone means this); `false` never. `yes`/`no`, `on`/`off` and `1`/`0` work as well; an empty value counts as unset; any other value stops the start |
| `--backups` | `RECUPERO_WEB_BACKUPS` | `0` | Which [backups](#saving-and-backups) to keep: `0` all, `30` the newest 30, `30d` those of the last 30 days |
| `--allowed-hosts` | `RECUPERO_WEB_ALLOWED_HOSTS` | `localhost`, `127.0.0.1`, `[::1]` with the port of `--addr` | Hosts to answer to, comma-separated |
| `--trusted-proxy` | `RECUPERO_WEB_TRUSTED_PROXIES` | none | Reverse proxies (addresses or networks, comma-separated) whose `X-Forwarded-For` names the client and whose `X-Forwarded-Proto` counts for `--secure-cookie=auto` |

`recupero-web healthcheck` accepts `--addr` as well. The image runs it every 30 seconds.
