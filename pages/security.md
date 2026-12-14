# Security

Recupero runs on your own hardware and keeps your data there. This page describes how it limits what can go wrong and how to report a vulnerability.

## Design

- **No cloud, no telemetry.** The worker makes outgoing connections only to the CalDAV servers in your configuration. The UI makes none of its own; the browser never talks to a CalDAV server.
- **Few ports, none open to the world by default.** See [Operation](?page=operation#ports).
  - `8080`: the worker's health check, `GET /healthz`, which reveals nothing but whether the worker runs. Used inside the container, not published.
  - `8081`: the worker's [internal API](?page=operation#internal-api) for the UI. Every request needs a key that the worker makes and only the UI can read. It listens on loopback by default and, in Compose, on an internal network that only the UI joins. Never publish it.
  - `8082`: the [configuration UI](?page=ui), with a login. Published on the host's loopback only; reach it from elsewhere [behind a reverse proxy](?page=installation#behind-a-reverse-proxy) with HTTPS.
- **The UI writes the configuration, the worker reads it.** The worker never writes `instance.json`; it mounts the configuration directory read-only.
- **Secrets in files, read only by the worker.** `instance.json` only names secret files. Names with paths are rejected, so a configuration cannot make the worker read files outside the secrets directory. The UI never reads the secrets: the worker runs connection tests and previews for it, and uses a secret only with the URL and user name saved with its account. See [Configuration](?page=configuration#secrets) and [Connection test](?page=ui#connection-test).
- **Task titles stay in memory.** `status.json` and `plan.json` name tasks only by UID, and titles are not logged. Titles reach the UI only through the internal API.
- **The UI** checks the `Host` of every request against a list of allowed hosts (against DNS rebinding), requires a token and a single-use TOTP code with a lockout per client, and protects changes with an origin check and a CSRF token under a strict Content Security Policy. See [Configuration UI](?page=ui#login).

## Container hardening

Both images are built `FROM scratch`: they contain the static binary (and, for the UI, its web pages) and empty directories, nothing else, and run as the unprivileged user `65532`. The example Compose file adds:

| Setting | Service | Effect |
| :--- | :--- | :--- |
| `read_only: true` | both | The container's file system is read-only; only the volumes are writable |
| `cap_drop: [ALL]` | both | No Linux capabilities |
| `security_opt: [no-new-privileges:true]` | both | No privilege gain through set-user-ID binaries |
| `./config:/config:ro` | worker | The worker can only read the configuration |
| `./secrets:/run/secrets:ro` | worker | The secrets are mounted read-only, and only into the worker |
| `./config:/config` | UI | The UI writes `instance.json` and its backups |
| `api-key:/api-key` | worker | The worker writes the key of its internal API |
| `api-key:/api-key:ro` | UI | The UI can only read that key |
| `worker-out` network | worker | Only the worker has a route out |
| `worker-api` network, `internal: true` | both | The internal API is reachable only by the UI, and this network has no route out |
| no `ports` | worker | The health check and the internal API are not reachable from outside |
| `127.0.0.1:8082:8082` | UI | The UI is reachable from the host only |

Keep these settings when you write your own deployment.

## Supply chain

- Releases and images are built in GitHub Actions from version tags, with build provenance and SBOM attestations. See [Releases and verification](?page=releases).
- The UI loads no external assets; its front end is installed from a lock file into the image and is listed in the image's SBOM.
- Workflows pin every action to a full commit SHA and run with minimal permissions.
- Dependencies are kept up to date by Dependabot; code is analysed with CodeQL, and the repository is assessed by [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/recupero-app/recupero).

## Reporting a vulnerability

Please **do not** report vulnerabilities through public issues, discussions or pull requests. Use GitHub's private vulnerability reporting instead: open the [Security tab of the code repository](https://github.com/recupero-app/recupero/security) and select **Report a vulnerability**.

The [security policy](https://github.com/recupero-app/.github/blob/main/SECURITY.md) describes which versions receive fixes and what to expect after a report.
