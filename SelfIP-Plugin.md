# SelfIP Plugin

The SelfIP plugin lets users manage their own allowed IPs through IRC.

## Commands

- `!ip`
- `!ips <user> <pass>`
- `!addip <user> <pass> <ident@ip> [ident@ip ...]`
- `!delip <user> <pass> <ident@ip> [ident@ip ...]`
- `!chgip <user> <pass> <oldip> <newip>`

## Typical Use

These are usually used in PM/NOTICE flows rather than noisy public channels.

Important config:

- FTP login and TLS settings for the daemon connection
- `channels`: channels where public command entry is accepted
- `reply_target`: supports `channel`, `notice`, `pm`, or a fixed channel


