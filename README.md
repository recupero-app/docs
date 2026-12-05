# Recupero

**Smart scheduling. No cloud. No AI. No subscription.**

Recupero is a self-hosted, resource-efficient calendar assistant. It reads your tasks, finds time for them in your calendar and reschedules when plans change. It runs on your own hardware, down to a small single-board computer.

> **Note:** Recupero is at an early stage. The worker loads and checks its configuration and reports its state, but it does **not schedule anything yet**. The only published version is the pre-release `0.1.0-rc.1`. This documentation describes what exists today; features that do not exist yet are marked <span class="planned">planned</span>.

## How it works

- **A standalone worker**, written in Rust and shipped as a single static binary or a minimal container image. It opens no port apart from a health check.
- **One configuration file**, `instance.json`, described by a versioned JSON Schema. The worker picks up changes while running and keeps the last valid configuration if a new one is invalid.
- **A status file**, `status.json`, in which the worker reports which configuration it is running with and why a new one was rejected.
- **Secrets stay out of the configuration**: it only names files that hold them.
- <span class="planned">planned</span> **Scheduling**: reading tasks (CalDAV to-dos first), finding free time and writing events to your calendar.
- <span class="planned">planned</span> **An optional configuration UI** that runs as a separate container and writes `instance.json`. Recupero will run without it.

## Where to go next

| You want to … | Read |
| :--- | :--- |
| Run Recupero with Docker or Podman, or as a binary | [Installation](?page=installation) |
| Write `instance.json` | [Configuration](?page=configuration) |
| Check that the worker runs and sees your configuration | [Operation](?page=operation) |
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
