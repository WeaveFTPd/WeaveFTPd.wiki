# Control Plugin

The built-in Control plugin provides a tiny IRC-side bot control surface.

## Commands

- `!refresh`
- `!restart`

## What They Do

- `!refresh` reloads live config/plugin state where supported
- `!restart` re-execs the bot process

## Config

Important config:

- `staff_channels`
- `staff_hosts`
- `reply_target`
- `restart_delay_ms`

## Notes

These are staff-only commands and should stay limited to trusted channels or
users.

