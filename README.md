# Recupero

**Smart scheduling. No cloud. No AI. No subscription.**

Recupero is a self-hosted, resource-efficient calendar assistant. It reads your tasks, finds time for them in your calendar and reschedules when plans change. It runs on your own hardware, down to a small single-board computer.

> **Note:** Recupero is at an early stage; `0.1.0` is its first release. Before 1.0, a minor version may change the configuration in an incompatible way; the release notes say so. Features that do not exist yet are marked <span class="planned">planned</span>.

## How it works

- **A standalone worker**, written in Rust and shipped as a single static binary or a minimal container image. It reads your tasks (CalDAV to-dos), plans them into the free time in your calendar, with subtasks, checklists, rhythms and travel time, and writes the plan as events into your calendar. It replans when something changes and never overwrites a block you changed by hand.
- **One configuration file**, `instance.json`, described by a versioned JSON Schema. The worker picks up changes while running and keeps the last valid configuration if a new one is invalid.
- **An optional configuration UI**, a separate container (`ghcr.io/recupero-app/recupero-web`) that edits `instance.json` in the browser, tests connections, previews the plan and shows what the worker is doing. Recupero runs without it.
- **A status file**, `status.json`, in which the worker reports its configuration, the last read of your task lists and calendars, and the last plan.
- **Secrets stay out of the configuration**: it only names files that hold them, and only the worker reads them.
- **No cloud**: the worker connects only to the CalDAV servers in your configuration and publishes no port.

## Where to go next

| You want to … | Read |
| :--- | :--- |
| Run Recupero with Docker or Podman, or as a binary | [Installation](?page=installation) |
| Write `instance.json` | [Configuration](?page=configuration) |
| Edit the configuration in the browser | [Configuration UI](?page=ui) |
| Check what the worker does, back it up and upgrade it | [Operation](?page=operation) |
| Check that a download or image is genuine | [Releases and verification](?page=releases) |
| Know how Recupero protects your data, or report a vulnerability | [Security](?page=security) |

Questions and ideas go to [Discussions](https://github.com/recupero-app/recupero/discussions), bugs to [Issues](https://github.com/recupero-app/recupero/issues) in the code repository.

## About this repository

This is the source of the documentation site. It is a static site built with [markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js), which is included as a git submodule in `lib/markdown-pages/`. Pages are plain Markdown files: `README.md` (this page) and `pages/*.md`; the navigation is in `menu.json`.

To preview the site locally:

```sh
git clone --recurse-submodules https://github.com/recupero-app/docs.git
cd docs
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Any static web server works; opening `index.html` as a file does not, as the browser does not let the page load the Markdown files.

Changes are welcome as pull requests. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/) with a scope, for example `docs(configuration): explain calendar roles`.

## Licence

The documentation is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). `assets/docs.js` is taken from markdown-pages.js and is licensed under the [MIT Licence](assets/docs.js.LICENSE).
