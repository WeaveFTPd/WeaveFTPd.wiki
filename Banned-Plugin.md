# Banned Plugin

The `Banned` plugin exposes banned release pattern information in IRC.

## Commands

- `!banned`
- `!banned <filter>`
- `!banned allow [filter]`

## Notes

It is an IRC wrapper around the daemon-side banned listing surface.

Important config:

- FTP login and TLS settings for the daemon connection
- `channels`: channels where `!banned` is enabled
- `reply_target`: supports `channel`, `notice`, `pm`, or a fixed channel
