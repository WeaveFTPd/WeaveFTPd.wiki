# AdminCommander Plugin

The AdminCommander plugin is an IRC gateway for selected FTP SITE commands.

## Commands

Typical commands include:

- `!site ...`
- `!nuke ...`
- `!unnuke ...`

## Notes

This is meant for staff workflows. It should stay tightly permissioned and only
expose the command surface you actually want reachable from IRC.

Important config:

- FTP login and TLS settings for the daemon connection
- `staff_channels` and `staff_hosts`
- `allowed_commands`: explicit SITE subcommands allowed from IRC
- `reply_target`: `channel`, `notice`, or a fixed channel

Keep `allowed_commands: ["*"]` only for a fully trusted staff channel and a
dedicated FTP user that is intentionally allowed to run everything.

