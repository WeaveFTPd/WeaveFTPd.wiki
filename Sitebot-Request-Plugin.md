# Sitebot Request Plugin

The sitebot-side `Request` plugin is an IRC wrapper around the daemon request
commands.

## Commands

- `!request`
- `!requests`
- `!reqfill`
- `!reqtop`
- `!reqdel`
- `!reqwipe`

## Notes

The real request state lives on the daemon side. This plugin gives IRC users a
friendly command surface for the same request workflow.

Important config:

- FTP login and TLS settings for the daemon connection
- `channels`: public request command channels
- `staff_channels` / `staff_hosts`: staff-only request wipe access
- `reply_target`: `channel`, `notice`, or a fixed channel

`!reqfill` sends `SITE REQFILL -by:<irc nick> ...` so daemon fill stats can
credit the IRC filler correctly. `!reqtop` reads the daemon-side fill stats.

## Related Pages

- [Daemon Request Plugin](Daemon-Request-Plugin)


