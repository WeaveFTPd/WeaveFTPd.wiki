# Setup Helper

`setup.sh` is the operator helper for installing, updating, building, importing
accounts, creating certificates, and installing systemd services.

Run it from the WeaveFTPd repository root.

## Commands

```bash
./setup.sh install
./setup.sh build
./setup.sh update
./setup.sh certs "My Site"
./setup.sh slavecert SLAVE1
./setup.sh systemd
./setup.sh import-glftpd /glftpd
./setup.sh import-drftpd3 /drftpd
./setup.sh import-drftpd4 /drftpd
./setup.sh clean
./setup.sh help
```

## What Each Command Does

- `install` runs guided setup, creates missing config files, repairs missing
  plugin config files from `.dist` templates, builds binaries, and can offer
  systemd setup.
- `build` compiles the daemon and sitebot without changing config files.
- `update` runs `git pull --ff-only` from the repository root.
- `certs` creates the master CA and server TLS certificate in `etc/certs`.
- `slavecert` issues a separate client certificate/key for one slave name.
- `systemd` installs or refreshes Debian/Ubuntu-friendly service units for the
  daemon and optional sitebot.
- `import-glftpd` imports users/groups from a glFTPD tree.
- `import-drftpd3` imports DrFTPD v3 userdata and requires password resets.
- `import-drftpd4` imports DrFTPD v4 userdata and preserves supported password
  formats when possible.
- `clean` backs up generated configs, plugin configs, FIFO, and certs so setup
  can be rerun cleanly.
- `backup` is an alias for `clean`.

## Rerunning Setup

Rerunning this is safe and useful after pulling a new version:

```bash
./setup.sh install
```

It does not wipe an existing real config. It mainly fills in missing pieces:

- newly added daemon plugin config files
- newly added sitebot plugin config files
- missing plugin blocks in existing configs
- legacy daemon plugin path migrations such as `slowupkick` to `slowkick`

The installer stores prior answers in:

- `etc/setup-interactive.env`

When that file exists, setup asks whether to load it as defaults.

## Pure Slave Setup

For a slave-only install, use the minimal slave config and skip sitebot unless
you really want to run a bot on that host:

```bash
cp etc/config-slave-example.yml etc/config-slave.yml
./weaveftpd --config etc/config-slave.yml
```

The important slave settings are:

- `mode: slave`
- `slave.name`
- `slave.master_host`
- `slave.master_port`
- `slave.master_ca_cert`, `slave.client_cert`, and `slave.client_key` for mTLS
- `slave.roots`
- `slave.bind_ip`
- passive port range

If mTLS is not configured, register a source mask for the slave name on the
master before starting it. See
[Master-Slave Authentication](Master-Slave-Authentication).

## Systemd

Use:

```bash
./setup.sh systemd
```

The helper can create a service account, write service files, and optionally
enable/start the daemon and sitebot services.

If you install systemd units manually, make sure the service user can read and
write the configured slave roots.

