# Announce Plugin

The `Announce` plugin is the sitebot's main event formatter.

## What It Formats

- `NEW`
- `RACE`
- `HALFWAY`
- `COMPLETE`
- `STATS`
- `NUKE` / `UNNUKE`
- `PRE`
- `PREBW`
- `PRETiME`
- `AUDIOINFO` / `MEDIAINFO`
- `REQUESTS`
- `RELEASEGUARD`
- `SLAVEAUTH`
- login failures
- speedtest events
- `SLOWUPLOADKICK` / `SLOWDOWNLOADKICK` staff notices
- custom FIFO events

## Theme And Routing

It reads templates from the configured theme file and routes output by:

1. `announce.type_routes`
2. section channel matches
3. `announce.default_channel`
4. fallback IRC channels

## Config

Shipped example config lives in:

- [sitebot/etc/config.yml.example](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/sitebot/etc/config.yml.example)
- [sitebot/plugins/announce/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/sitebot/plugins/announce/config.yml.dist)
- [sitebot/etc/templates/pzsng.theme](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/sitebot/etc/templates/pzsng.theme)

Important config:

- `default_channel`: fallback route
- `theme_file`: template file, usually `pzsng.theme` or `drftpd.theme`
- `type_routes`: explicit route per output type
- `loginfail_cooldown_seconds`: reduces repeated login-fail spam
- `pretime.mode`: `newline` for a separate PRETiME line, `inline` to hold NEW
  briefly and emit one decorated NEW line

Custom external FIFO events can set `data.announce_type` and `data.template`
so `type_routes` and theme keys decide where and how the line is posted.

## Notes

If an announce looks wrong, this is usually the first plugin to inspect.
