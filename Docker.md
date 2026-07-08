# Docker

Docker support is optional. You do not need a registry when you build and run
from a local checkout on each machine. A registry is useful when slave boxes
should pull the exact same image without keeping the source tree around.

The repository includes:

- `Dockerfile`
- `docker-compose.yml`
- `.dockerignore`

The `Dockerfile` has two build targets:

| Target | Binary | Use |
|--------|--------|-----|
| `daemon` | `weaveftpd` | master or slave daemon |
| `sitebot` | `sitebot` | IRC announce bot |

## Networking

The compose file uses host networking. That is intentional for FTP:

- PASV/CPSV replies need the real host address.
- Passive FTP often needs a wide port range.
- FXP peer checks should see the real remote address.

This setup is meant for Linux servers. Docker Desktop on Windows/macOS does not
behave the same way for host networking and FTP passive ports.

## Prepare Configs

Create normal runtime configs on the host:

```bash
cp etc/config-example.yml etc/config.yml
cp etc/config-slave-example.yml etc/config-slave.yml
cp sitebot/etc/config.yml.example sitebot/etc/config.yml
```

Inside the container, the repository is mounted under `/app`. Adjust the paths
that the daemon and sitebot share:

```yaml
# etc/config.yml
event_fifo: "/app/etc/weaveftpd.sitebot.fifo"
sitebot_config: "/app/sitebot/etc/config.yml"

# sitebot/etc/config.yml
event_fifo: "/app/etc/weaveftpd.sitebot.fifo"
```

Use container paths for certs and local storage too:

```yaml
tls_cert: "/app/etc/certs/server.crt"
tls_key: "/app/etc/certs/server.key"
storage_path: "/app/site"
```

For a slave:

```yaml
slave:
  roots:
    - "/app/site"
```

## Local Build

Build the images locally:

```bash
docker compose build
```

Run only the master:

```bash
docker compose up -d master
docker compose logs -f master
```

Run master plus sitebot:

```bash
docker compose --profile sitebot up -d master sitebot
docker compose logs -f master sitebot
```

Run only the slave service on a slave box:

```bash
docker compose --profile slave up -d slave
docker compose logs -f slave
```

## Permissions

The compose file defaults to root inside the container so existing bind-mounted
`etc`, `logs`, `userdata`, and `site` directories keep working.

To run as your host user instead, make the mounted directories writable by that
user and set:

```bash
export WEAVEFTPD_UID="$(id -u)"
export WEAVEFTPD_GID="$(id -g)"
docker compose up -d master
```

## Registry

No registry is needed for one machine, or when every machine builds from the
same checkout.

Use a registry when you want:

- one CI/build box to produce images
- multiple slave machines to pull those exact images
- easy rollback by image tag

Example with GitHub Container Registry:

```bash
export WEAVEFTPD_IMAGE="ghcr.io/bl4diediebl4/weaveftpd:dev"
export WEAVEFTPD_SITEBOT_IMAGE="ghcr.io/bl4diediebl4/weaveftpd-sitebot:dev"

echo "$GHCR_TOKEN" | docker login ghcr.io -u Bl4DiEDiEBL4 --password-stdin
docker compose build master sitebot
docker compose push master sitebot
```

On another host:

```bash
export WEAVEFTPD_IMAGE="ghcr.io/bl4diediebl4/weaveftpd:dev"
export WEAVEFTPD_SITEBOT_IMAGE="ghcr.io/bl4diediebl4/weaveftpd-sitebot:dev"

docker compose pull
docker compose --profile slave up -d slave
```

Keep real configs, certs, user files, logs, and site data mounted from the host.
Do not bake them into the image.
