# Rules Plugin

The `Rules` plugin exposes site rules in IRC.

## Command

- `!rules`

## Data Source

It can read a configured rules file directly, or fall back to the daemon's
`SITE RULES` output.

Important config:

- `rules_file`: optional direct text file
- FTP login and TLS settings used when falling back to `SITE RULES`
- `channels`
- `reply_target`: supports `channel`, `notice`, `pm`, or a fixed channel
