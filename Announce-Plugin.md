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
- login failures
- speedtest events
- slowkick staff notices

## Theme And Routing

It reads templates from the configured theme file and routes output by:

1. `announce.type_routes`
2. section channel matches
3. `announce.default_channel`
4. fallback IRC channels

## Config

Shipped example config lives in:

- [sitebot/etc/config.yml.example](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/sitebot/etc/config.yml.example)
- [sitebot/etc/templates/pzsng.theme](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/sitebot/etc/templates/pzsng.theme)

## Notes

If an announce looks wrong, this is usually the first plugin to inspect.
