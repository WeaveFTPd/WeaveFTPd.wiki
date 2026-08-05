# Slowkick Plugin

The `slowkick` plugin watches live uploads and downloads and deals with users
who hold slots while staying under a configured speed floor for too long.

## What It Can Do

- monitor slow uploads and downloads without throttling them
- abort the transfer on the slave first
- disconnect the FTP session
- briefly tempban the FTP user after the kick

Slowkick is kick-only. It does not cap transfer speed and does not currently
emit a separate warning event before the configured grace period expires.

## Why The Abort Matters

The plugin aborts the live transfer on the slave before kicking the user, so
partial upload files follow the normal slave cleanup path instead of being left
behind as stale incomplete junk.

## Config

Main config block:

```yml
plugins:
  slowkick:
    enabled: true
    config_file: "plugins/slowkick/config.yml"
```

Shipped settings:

- [plugins/slowkick/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/slowkick/config.yml.dist)

Important config:

- `monitor_uploads` and `monitor_downloads`
- `min_upload_speed_kbps` and `min_download_speed_kbps`
- `verify_upload_seconds` and `verify_download_seconds`
- `min_users_online`
- `exclude_users`, `exclude_groups`, `exclude_paths`, `exclude_extensions`
- `announce_kick`
- `tempban_after_kick` and `tempban_seconds`

## Notes

Kick events can be routed with `SLOWUPLOADKICK` and `SLOWDOWNLOADKICK` in the
sitebot announce config. `announce_kick` must be enabled for those events.

The default `min_users_online: 2` means no enforcement occurs with fewer than
two logged-in FTP sessions. Users, primary groups, paths, and extensions in the
exclude lists are skipped. Upload and download thresholds are configured
separately.

On master/slave deployments, slowkick reads live transfer statistics from the
slaves and aborts the matching slave transfer. Deploy and restart the current
master and slave binaries together after upgrading this subsystem.
