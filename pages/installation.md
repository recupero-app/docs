# Installation

Recupero is published as a container image and as static binaries for Linux. Both contain the same program, `recupero`.

> **Note:** There is no stable release yet. The only published version is the pre-release `0.1.0-rc.1`, and the worker does not schedule anything yet. The `latest` image tag will exist from the first stable release on.

## Platforms

| Platform | Image platform | Binary target |
| :--- | :--- | :--- |
| 64-bit x86 | `linux/amd64` | `x86_64-unknown-linux-musl` |
| 64-bit ARM (for example Raspberry Pi 3 and later with a 64-bit OS) | `linux/arm64` | `aarch64-unknown-linux-musl` |
| 32-bit ARMv7 | `linux/arm/v7` | `armv7-unknown-linux-musleabihf` |
| 32-bit ARMv6 (for example Raspberry Pi Zero and 1) | `linux/arm/v6` | `arm-unknown-linux-musleabihf` |

The binaries are statically linked and bring their own time zone data. The image contains nothing but the binary: no shell, no package manager, no libc.

## Container image

The image is `ghcr.io/recupero-app/recupero`. Its tags:

| Tag | Meaning |
| :--- | :--- |
| `0.1.0-rc.1` | A release; pre-releases get only their full version |
| `X.Y.Z`, `X.Y` | A stable release and its newest patch release (none yet) |
| `X` | The newest release of a major version, from 1.0 on |
| `latest` | The newest stable release (none yet) |
| `edge` | The newest build from the `main` branch; may break at any time |
| `sha-<commit>` | A fixed build from the `main` branch |

```sh
docker pull ghcr.io/recupero-app/recupero:0.1.0-rc.1
```

The image starts the worker by default (`recupero worker`) and runs as the unprivileged user `65532`. It uses these directories and has a built-in health check:

| Path | Purpose | Access |
| :--- | :--- | :--- |
| `/config` | `instance.json`, written by you | read-only is enough |
| `/data` | The worker's own state | read-write |
| `/status` | `status.json`, written by the worker | read-write |
| `/run/secrets` | Secret files that `instance.json` refers to | read-only |

### Docker Compose

The code repository contains an example, [`deploy/compose.example.yaml`](https://github.com/recupero-app/recupero/blob/main/deploy/compose.example.yaml), together with an example configuration, [`deploy/instance.example.json`](https://github.com/recupero-app/recupero/blob/main/deploy/instance.example.json). The example points to `latest`; until the first stable release, use `0.1.0-rc.1` or `edge` instead:

```yaml
services:
  worker:
    image: ghcr.io/recupero-app/recupero:0.1.0-rc.1
    command: ["worker"]
    restart: unless-stopped
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - ./config:/config:ro
      - data:/data
      - status:/status
    secrets:
      - caldav_home_password

volumes:
  data:
  status:

secrets:
  caldav_home_password:
    file: ./secrets/caldav_home_password
```

1. Create `./config/instance.json`, for example from `instance.example.json`. See [Configuration](?page=configuration).
2. Put each secret the configuration refers to into its own file, here `./secrets/caldav_home_password`, and list it under `secrets`.
3. Start the worker with `docker compose up -d` and check its state as described in [Operation](?page=operation).

The worker publishes no port. Its health check runs inside the container.

## Binaries

Each [release](https://github.com/recupero-app/recupero/releases) has one archive per target, named `recupero-<version>-<target>.tar.gz`. It contains the binary, the licence and the README. Before you unpack an archive, check it as described in [Releases and verification](?page=releases).

```sh
tar -xzf recupero-0.1.0-rc.1-x86_64-unknown-linux-musl.tar.gz
./recupero-0.1.0-rc.1-x86_64-unknown-linux-musl/recupero --version
```

Outside a container, the default directories (`/config`, `/data`, `/status`, `/run/secrets`) rarely fit. Set your own with options or environment variables, see [Operation](?page=operation#command-line):

```sh
recupero worker \
  --config-dir ./config \
  --data-dir ./data \
  --status-dir ./status \
  --secrets-dir ./secrets \
  --health-addr 127.0.0.1:8080
```

There is no service file for systemd or other init systems yet.

## Building from source

You need a Rust toolchain (the version is pinned in [`rust-toolchain.toml`](https://github.com/recupero-app/recupero/blob/main/rust-toolchain.toml)) or Docker:

```sh
git clone https://github.com/recupero-app/recupero.git
cd recupero
cargo build --release --locked --bin recupero
# or
docker build --tag recupero .
```

## Configuration UI <span class="planned">planned</span>

An optional web UI that writes `instance.json` is planned as a separate container. The command `recupero ui` exists but only reports that the UI is not implemented yet.
