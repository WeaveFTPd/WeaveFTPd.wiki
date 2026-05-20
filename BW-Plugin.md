# BW Plugin

The `BW` plugin exposes bandwidth summaries in IRC.

## Command

- `!bw`
- `!bw USERNAME`
- `!bw slave`
- `!bw slave SLAVENAME`

## Notes

It queries the daemon's `SITE BW` functionality and formats the result for IRC.

Important config:

- FTP login and TLS settings for the daemon connection
- `sitename`: display name used in wait/status lines
- `channels`
- `reply_target`
