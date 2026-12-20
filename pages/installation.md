# Installation

Recupero consists of the worker, `recupero`, and the optional configuration UI, `recupero-web`. The worker is published as a container image and as static binaries for Linux; the UI as a container image only.

## Platforms

| Platform | Image platform | Binary target |
| :--- | :--- | :--- |
| 64-bit x86 | `linux/amd64` | `x86_64-unknown-linux-musl` |
| 64-bit ARM (for example Raspberry Pi 3 and later with a 64-bit OS) | `linux/arm64` | `aarch64-unknown-linux-musl` |
| 32-bit ARMv7 | `linux/arm/v7` | `armv7-unknown-linux-musleabihf` |
| 32-bit ARMv6 (for example Raspberry Pi Zero and 1) | `linux/arm/v6` | `arm-unknown-linux-musleabihf` |

The binaries are statically linked and bring their own time zone data. The images contain nothing but the binary (and, for the UI, its web pages): no shell, no package manager, no libc.

## Container images

| Image | Content |
| :--- | :--- |
| `ghcr.io/recupero-app/recupero` | The worker |
| `ghcr.io/recupero-app/recupero-web` | The configuration UI, see [Configuration UI](?page=ui) |

Both images are built from the same source and get the same tags:

| Tag | Meaning |
| :--- | :--- |
| `0.1.0` (`X.Y.Z`) | A fixed release |
| `0.1` (`X.Y`) | The newest patch release of a minor version |
| `X` | The newest release of a major version, from 1.0 on |
| `latest` | The newest stable release |
| `X.Y.Z-rc.N` | A pre-release; it gets only its full version and never becomes `latest` |
| `edge` | The newest build from the `main` branch; may break at any time |
| `sha-<commit>` | A fixed build from the `main` branch |

Always run the worker and the UI at the same version.

```sh
docker pull ghcr.io/recupero-app/recupero:0.1.0
docker pull ghcr.io/recupero-app/recupero-web:0.1.0
```

The worker image starts the worker by default (`recupero worker`) and runs as the unprivileged user `65532`. It uses these directories and has a built-in health check:

| Path | Purpose | Access |
| :--- | :--- | :--- |
| `/config` | `instance.json`, written by you or the UI | read-only |
| `/data` | The worker's own state, see [Operation](?page=operation#data-directory) | read-write |
| `/status` | `status.json`, written by the worker | read-write |
| `/run/secrets` | Secret files that `instance.json` refers to | read-only |

The UI image starts `recupero-web serve` on port `8082`, also as user `65532`, with a built-in health check. It uses `/config` (read-write: `instance.json` and its backups) and `/state` (its generated login).

## Docker Compose

The code repository contains an example, [`deploy/compose.example.yaml`](https://github.com/recupero-app/recupero/blob/main/deploy/compose.example.yaml), with the worker and the UI, together with an example configuration, [`deploy/instance.example.json`](https://github.com/recupero-app/recupero/blob/main/deploy/instance.example.json). In short:

```yaml
services:
  worker:
    image: ghcr.io/recupero-app/recupero:0.1.0
    command: ["worker"]
    restart: unless-stopped
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    environment:
      RECUPERO_API_ADDR: 0.0.0.0:8081
    volumes:
      - ./config:/config:ro
      - data:/data
      - status:/status
      - api-key:/api-key
      - ./secrets:/run/secrets:ro
    networks:
      - worker-out
      - worker-api

  web:
    image: ghcr.io/recupero-app/recupero-web:0.1.0
    restart: unless-stopped
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    depends_on:
      - worker
    environment:
      RECUPERO_WORKER_URL: http://worker:8081
    ports:
      - "127.0.0.1:8082:8082"
    volumes:
      - ./config:/config
      - web-state:/state
      - api-key:/api-key:ro
    networks:
      - worker-api
      - web

networks:
  worker-out:
  worker-api:
    internal: true
  web:

volumes:
  data:
  status:
  api-key:
  web-state:
```

The `api-key` volume holds the key of the worker's [internal API](?page=operation#internal-api): the worker makes it at its first start and mounts the volume read-write, the UI mounts it read-only and sends the key with every request.

The three networks keep each connection where it belongs:

| Network | Members | Purpose |
| :--- | :--- | :--- |
| `worker-out` | worker | Outgoing connections to your CalDAV servers. No other service joins it. |
| `worker-api` | worker, UI | The worker's [internal API](?page=operation#internal-api) on port `8081`. It is `internal`, without a route out, and every request needs the key from the `api-key` volume. Still, attach no other service to it and never publish the port. |
| `web` | UI | The published port of the UI. |

The UI needs no outgoing access of its own: connection tests and previews run in the worker.

### Directories and secrets

Create the directories next to the Compose file. The UI runs as user `65532` and writes the configuration and its backups; the worker only reads them:

```sh
mkdir -p config secrets && sudo chown 65532:65532 config
```

Put each secret the configuration names into its own file in `./secrets`, for example the password of a CalDAV account in `./secrets/caldav_home_password`. The file holds the secret alone; one trailing line break is ignored. Make the files readable for user `65532` and nobody else:

```sh
sudo chown 65532 secrets/* && sudo chmod 600 secrets/*
```

The directory is mounted as a whole, so a new secret needs no change to the Compose file. A missing secret file stops nothing: the worker reports it in [`status.json`](?page=operation#statusjson) (`config.missing_secrets`) and the UI shows it on its status page. Only the worker reads the secrets; the UI only names them.

### First start

```sh
docker compose up -d
docker compose logs web
```

At its first start, the UI generates a login token and a TOTP secret and prints them once to its log. Add the TOTP secret (or the `otpauth://` URI) to an authenticator app and keep the token. Then open `http://127.0.0.1:8082`, log in and configure the accounts, task lists and calendars. See [Configuration UI](?page=ui#login) for giving the login as files instead.

Without the UI, copy `instance.example.json` to `./config/instance.json`, adapt it (see [Configuration](?page=configuration)) and leave the `web` service out.

Check the worker's state as described in [Operation](?page=operation). The worker publishes no port; its health check runs inside the container.

## Behind a reverse proxy

The UI is published on the host's loopback interface only. To reach it from elsewhere, put a reverse proxy with HTTPS in front of it and tell the UI about it:

| Variable | Set it to |
| :--- | :--- |
| `RECUPERO_WEB_ALLOWED_HOSTS` | The public name the browser uses, for example `ui.example.org`. The list replaces the default (`localhost`, `127.0.0.1` and `[::1]` with port `8082`). |
| `RECUPERO_WEB_TRUSTED_PROXIES` | The address or network the proxy connects from, for example `172.16.0.0/12`. |

```yaml
  web:
    environment:
      RECUPERO_WORKER_URL: http://worker:8081
      RECUPERO_WEB_ALLOWED_HOSTS: ui.example.org
      RECUPERO_WEB_TRUSTED_PROXIES: 172.16.0.0/12
```

- **Allowed hosts.** The UI answers only requests whose `Host` header is on the list; any other host gets `421 Misdirected Request`. It accepts a change only if the request's `Origin` is an allowed host too, and refuses everything else with `403`. This guards against DNS rebinding. An entry without a port, such as `ui.example.org`, allows any port.
- **Host header.** Let the proxy pass the browser's `Host` on. nginx needs `proxy_set_header Host $host;`; Caddy and Traefik do so by default. If your proxy rewrites `Host` to the upstream address, list that address as well, for example `ui.example.org,recupero-web:8082`.
- **Trusted proxies.** Failed logins are counted per client. Behind a proxy, every request comes from the proxy's address, so all clients would share one count. With `RECUPERO_WEB_TRUSTED_PROXIES` (or `--trusted-proxy`), the UI reads the client from `X-Forwarded-For`, but only on requests that come from one of these addresses. Set it only to your proxy, never to a network that untrusted clients share.
- **Secure cookie.** The UI itself serves plain HTTP. It marks the session cookie `Secure` (sent over HTTPS only) on every request that a trusted proxy marks with `X-Forwarded-Proto: https`; a request directly to the UI's port gets a cookie without it. So the same UI works over HTTPS through the proxy and over plain HTTP on its own port. The header counts only from the trusted proxies; from any other peer the UI ignores it. If the header holds a list, the first entry counts. Let the proxy set the header: nginx needs `proxy_set_header X-Forwarded-Proto $scheme;`; Caddy and Traefik set it by default. In a chain of proxies, the last one must pass on the scheme the browser used instead of its own (Traefik does that only for the addresses in `forwardedHeaders.trustedIPs` of its entry point). `RECUPERO_WEB_SECURE_COOKIE` overrides this, see [Configuration UI](?page=ui#command-line).

nginx:

```nginx
server {
    listen 443 ssl;
    server_name ui.example.org;
    # ssl_certificate and ssl_certificate_key as usual

    location / {
        proxy_pass http://127.0.0.1:8082;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Caddy (gets a certificate, passes `Host` on and sets `X-Forwarded-For` by itself):

```text
ui.example.org {
    reverse_proxy 127.0.0.1:8082
}
```

**Another port.** If you publish the UI on another port, for example `"127.0.0.1:9000:8082"`, list the port the browser uses: `RECUPERO_WEB_ALLOWED_HOSTS: localhost:9000,127.0.0.1:9000`.

## Binaries

Each [release](https://github.com/recupero-app/recupero/releases) has one archive per target, named `recupero-<version>-<target>.tar.gz`. It contains the worker binary, the licence and the README. The UI needs its web pages and ships as an image only. Before you unpack an archive, check it as described in [Releases and verification](?page=releases).

```sh
tar -xzf recupero-0.1.0-x86_64-unknown-linux-musl.tar.gz
./recupero-0.1.0-x86_64-unknown-linux-musl/recupero --version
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

The internal API for the UI listens on `127.0.0.1:8081` by default; set `--api-addr off` if you do not run the UI.

There is no service file for systemd or other init systems yet.

## Building from source

You need a Rust toolchain (the version is pinned in [`rust-toolchain.toml`](https://github.com/recupero-app/recupero/blob/main/rust-toolchain.toml)) or Docker:

```sh
git clone https://github.com/recupero-app/recupero.git
cd recupero
cargo build --release --locked --bin recupero
# or the images
docker build --tag recupero .
docker build --target web --tag recupero-web .
```

To build in Compose instead, replace `image` with `build: <path to the clone>` for the worker and with `build: {context: <path to the clone>, target: ui}` for the UI.
