# Slowkick Plugin

The `slowkick` plugin watches live uploads and downloads and deals with users
who hold slots while staying under a configured speed floor for too long.

## What It Can Do

- warn on slow uploads
- warn on slow downloads
- abort the transfer on the slave first
- disconnect the FTP session
- briefly tempban the FTP user after the kick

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

Slow warnings and kicks can be routed to staff channels through the sitebot
announce config. Upload and download thresholds are configured separately.
