# Installation and Setup

## Quick Start

Build and configure the daemon:

```bash
./setup.sh install
./weaveftpd --config ./etc/config.yml
```

Build and configure the sitebot:

```bash
cd sitebot
go build -o sitebot ./cmd
cp etc/config.yml.example etc/config.yml
./sitebot --config etc/config.yml
```

For the full helper command list, see [Setup Helper](Setup-Helper).

## Minimal Slave Install

For a slave box, keep it simple. You only need the daemon, a slave config, and
the local roots that hold the files.

You do **not** need to set up:

- the sitebot
- master-side section/plugin policy
- IRC config

Typical slave flow:

```bash
./setup.sh build
cp etc/config-slave-example.yml etc/config-slave.yml
./weaveftpd --config ./etc/config-slave.yml
```

Minimal slave block example:

```yml
mode: slave

slave:
  name: "SLAVE1"
  master_host: "203.0.113.10"
  master_port: 1099
  master_ca_cert: "./etc/certs/master-ca.crt"
  client_cert: "./etc/certs/slave-SLAVE1.crt"
  client_key: "./etc/certs/slave-SLAVE1.key"
  roots:
    - "/glftpd/site"
  pasv_port_min: 30000
  pasv_port_max: 35000
  bind_ip: "198.51.100.25"
  timeout: 60
```

Every slave must authenticate with mTLS or a per-slave source mask. For mTLS,
run `./setup.sh slavecert SLAVE1` on the master and configure the three paths
shown above. For mask authentication, leave those paths empty and run this as
a siteop before starting the slave:

```ftp
SITE SLAVE SLAVE1 ADDMASK 198.51.100.25/32
```

See [Master-Slave Authentication](Master-Slave-Authentication) for the full
setup and upgrade checklist.

Practical notes:

- point `roots:` at the real storage paths on that slave
- leave sitebot config alone on a pure slave install
- only enable slave-local pieces you actually need

For an archive box, the same rule applies. You do not need an NFS mount just
to make archive storage usable. A normal WeaveFTPd slave with its own local
`roots:` path is enough.

## Using `setup.sh`

The installer is the normal way to get a working config without editing every
file by hand.

It can:

- create daemon and sitebot configs
- copy missing plugin `config.yml` files from `.dist` templates
- ask whether to enable daemon and sitebot plugins
- generate the master CA/server certificate and per-slave identities
- repair missing plugin blocks when you rerun it later
- update renamed plugin paths such as `slowupkick` -> `slowkick`

On a pure slave install, you can stop after the daemon questions. You do not
need to enable sitebot or master-only plugin blocks on that machine.

## Rerunning Setup

Rerunning:

```bash
./setup.sh install
```

does **not** only help with first install. It also:

- creates newly added plugin configs
- inserts missing plugin blocks into existing configs
- asks enable/disable questions for those missing blocks

## Updating

For a normal update:

```bash
./setup.sh update
./setup.sh install
./setup.sh build
```

`update` does a safe `git pull --ff-only`. `install` then repairs missing config
pieces introduced by the new version, and `build` compiles the current daemon
and sitebot binaries.

More detail: [Update and Maintenance](Update-and-Maintenance)

## Systemd

To install or refresh Debian/Ubuntu systemd service files:

```bash
./setup.sh systemd
```

The helper can create/use a service account, write daemon and sitebot unit
files, and optionally enable/start the services.

## Account Imports

Account import helpers are built in:

```bash
./setup.sh import-glftpd /glftpd
./setup.sh import-drftpd3 /drftpd
./setup.sh import-drftpd4 /drftpd
```

Each import stages a copy of the source data and backs up the current WeaveFTPd
account files before writing converted accounts.

## TLS

Client-facing FTP TLS uses the top-level settings:

When TLS is enabled in the daemon config, use:

```yml
tls_enabled: true
require_tls_control: true
require_tls_data: true
tls_exempt_users: []
```

`tls_enabled` only makes TLS available.

`require_tls_control` and `require_tls_data` are what actually force secure
logins and data transfers.

Master/slave control authentication is separate. Use
`master.slave_ca_cert` plus the slave's `master_ca_cert`, `client_cert`, and
`client_key`, or register a per-slave source mask.

## Cleanup / Fresh Start

To back up generated configs and start over:

```bash
./setup.sh clean
```

This backs up:

- daemon config
- sitebot config
- generated plugin configs
- FIFO path
- generated TLS certificates

## Important Paths

- daemon config: `etc/config.yml`
- sitebot config: `sitebot/etc/config.yml`
- daemon plugin defaults: `plugins/<name>/config.yml.dist`
- sitebot plugin defaults: `sitebot/plugins/<name>/config.yml.dist`
