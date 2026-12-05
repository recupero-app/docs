# Security

Recupero runs on your own hardware and keeps your data there. This page describes how it limits what can go wrong and how to report a vulnerability.

## Design

- **No cloud, no telemetry.** The worker connects only to the servers in your configuration. Today it makes no outgoing connections at all, as scheduling is not implemented yet.
- **One port.** The only network endpoint is the health check, `GET /healthz`, which reveals nothing but whether the worker runs. See [Operation](?page=operation#health-check).
- **Secrets in files, not in the configuration.** `instance.json` only names secret files. Names with paths are rejected, so a configuration cannot make the worker read files outside the secrets directory. See [Configuration](?page=configuration#secrets).
- **Read-only configuration.** The worker never writes `instance.json`.

## Container hardening

The image is built `FROM scratch`: it contains the static binary and empty directories, nothing else, and runs as the unprivileged user `65532`. The example Compose file adds:

| Setting | Effect |
| :--- | :--- |
| `read_only: true` | The container's file system is read-only; only the volumes are writable |
| `cap_drop: [ALL]` | No Linux capabilities |
| `security_opt: [no-new-privileges:true]` | No privilege gain through set-user-ID binaries |
| `./config:/config:ro` | The configuration is mounted read-only |
| no `ports` | The health check is not reachable from outside the container |

Keep these settings when you write your own deployment.

## Supply chain

- Releases and images are built in GitHub Actions from version tags, with build provenance and SBOM attestations. See [Releases and verification](?page=releases).
- Workflows pin every action to a full commit SHA and run with minimal permissions.
- Dependencies are kept up to date by Dependabot; code is analysed with CodeQL, and the repository is assessed by [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/recupero-app/recupero).

## Reporting a vulnerability

Please **do not** report vulnerabilities through public issues, discussions or pull requests. Use GitHub's private vulnerability reporting instead: open the [Security tab of the code repository](https://github.com/recupero-app/recupero/security) and select **Report a vulnerability**.

The [security policy](https://github.com/recupero-app/.github/blob/main/SECURITY.md) describes which versions receive fixes and what to expect after a report.
