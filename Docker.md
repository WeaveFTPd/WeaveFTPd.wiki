# Docker

## Guided install (recommended)

Use Linux x86_64 with Docker Engine, Compose v2, Bash and Git. The installer
pulls public images from GHCR without a registry login or a local build.

```bash
git clone https://github.com/WeaveFTPd/WeaveFTPd.git
cd WeaveFTPd
bash docker/setup.sh
```

Choose **master** for a master and local slave with an optional IRC sitebot.
Set the public IP, ports, storage path, sections and administrator credentials.
Use the login source IP the server sees. There is no preset FTP login.

The wizard will not replace existing runtime or environment files.
See the [Docker quickstart](https://github.com/WeaveFTPd/WeaveFTPd/blob/main/docker/QUICKSTART.md)
for firewall rules, first login, updates and remote slaves.

## Manual deployment (alternative)

For manual configuration, start from the repository root:

```bash
cd docker/deploy
```

It contains:

- `master-sitebot.compose.yml` - master machine services
- `slave.compose.yml` - remote slave machine service
- `init.sh` - creates runtime config/data directories
- `master.env.example`
- `slave.env.example`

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

## Master Machine

Initialize runtime files:

```bash
./init.sh master
```

Edit:

```text
runtime/master/etc/config.yml
runtime/master/sitebot/etc/config.yml
master.env
```

Start master + sitebot:

```bash
docker compose --env-file master.env -f master-sitebot.compose.yml up -d master sitebot
docker compose --env-file master.env -f master-sitebot.compose.yml logs -f master sitebot
```

If the same machine should also be a storage slave:

```bash
docker compose --env-file master.env -f master-sitebot.compose.yml --profile local-slave up -d
docker compose --env-file master.env -f master-sitebot.compose.yml logs -f master sitebot local-slave
```

The local slave config is:

```text
runtime/master/etc/config-slave-local.yml
```

It connects to `127.0.0.1:1099` because the containers use host networking.
`init.sh master` also creates a `LOCAL 127.0.0.1` source mask so the local
slave can authenticate without an extra SITE command.

## Remote Slave Machine

Initialize runtime files:

```bash
MASTER_HOST="203.0.113.10" SLAVE_NAME="SLAVE1" ./init.sh slave
```

Edit:

```text
runtime/slave/etc/config.yml
slave.env
```

Before starting a mask-authenticated remote slave, register its source address
on the master:

```ftp
SITE SLAVE SLAVE1 ADDMASK 203.0.113.20/32
```

For mTLS, generate a client identity with `./setup.sh slavecert SLAVE1`, copy
the master CA and that slave's certificate/key into
`runtime/slave/etc/certs`, and configure the three certificate paths in the
slave config. See [Master-Slave Authentication](Master-Slave-Authentication).

Start the slave:

```bash
docker compose --env-file slave.env -f slave.compose.yml up -d slave
docker compose --env-file slave.env -f slave.compose.yml logs -f slave
```

## FIFO And Sitebot

The sitebot should run on the master machine. It reads daemon events from a
local FIFO:

```text
/app/etc/weaveftpd.sitebot.fifo
```

Separate master and sitebot containers are fine because both mount:

```text
runtime/master/etc:/app/etc
```

Remote slaves do not need the FIFO and do not need the sitebot. Do not put the
sitebot on a different machine unless you also add a network event transport; a
POSIX FIFO is local filesystem IPC.

## Manual Config Notes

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

Keep real configs, certs, user files, logs, and site data mounted from the host.
Do not bake them into the image.
