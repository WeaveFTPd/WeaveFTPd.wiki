# BNC Plugin

The `BNC` plugin provides IRC-side FTP login and health checks across one or
more configured targets.

## Command

- `!bnc`

## Typical Use

Use it when staff want a quick remote login sanity check from IRC without
opening a separate FTP client.

Important config:

- shared FTP user/password used for login tests
- `targets`: one or more named FTP endpoints
- `sitename`: display name used in wait/status lines
- TLS and timeout settings
- `channels` and `reply_target`
