# Update and Maintenance

The release history is maintained in the main repository's
[CHANGELOG](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/dev/CHANGELOG).

## Upgrading To 1.3.0

Version 1.3.0 changes slave authentication and Sitebot's IRC TLS defaults.
Before restarting upgraded binaries:

1. Configure master/slave mTLS or register a source mask for every slave name.
2. Add `SLAVE` to the siteop `sitecmd` rule if `etc/permissions.yml` is custom.
3. Set Sitebot `irc.tls_verify` to `strict`, `custom`, or explicitly
   `insecure`.
4. Build and deploy the master and all slaves together.
5. Restart the master, then the slaves, then Sitebot.

See [Master-Slave Authentication](Master-Slave-Authentication) before
upgrading an existing distributed site. Unauthenticated slaves are refused.

## Normal Update

From the repository root:

```bash
./setup.sh update
./setup.sh install
./setup.sh build
```

`./setup.sh update` runs:

```bash
git pull --ff-only
```

That means it will stop instead of creating a merge commit when the local tree
has diverged. Fix local changes first, then rerun the update.

## After Pulling New Code

Run setup again after updating:

```bash
./setup.sh install
```

This is the step that creates newly added plugin configs and inserts missing
plugin blocks into older configs. It does not overwrite your existing real
config files.

Then rebuild:

```bash
./setup.sh build
```

Restart the daemon and sitebot however you run them. With the helper-installed
systemd services, that usually means:

```bash
sudo systemctl restart weaveftpd
sudo systemctl restart gositebot
```

## Config-Only Changes

For changes that are safe to reload at runtime:

```ftp
SITE REHASH
```

`SITE REHASH` reloads the main daemon config, permissions, plugin config files,
slave routing policy, background remerge settings, and event/sitebot-backed
state that supports live reload.

Use a full daemon restart for binary updates, changed listeners/ports, TLS file
changes, or anything that must rebuild process-level state.

## Slave Updates

Update slave boxes the same way:

```bash
./setup.sh update
./setup.sh install
./setup.sh build
```

For pure slaves, `install` skips master-only sitebot setup unless you explicitly
choose to configure a sitebot there too.

## Fresh Start

To back up generated configs and rerun setup from a clean generated state:

```bash
./setup.sh clean
./setup.sh install
```

`clean` moves generated files into a timestamped directory under `backups/`.
It keeps `etc/setup-interactive.env` so your previous answers can still be used
as defaults.

