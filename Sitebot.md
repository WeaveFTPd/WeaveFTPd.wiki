# Sitebot

The sitebot reads events from the daemon FIFO and posts them to IRC.

It handles:

- announce formatting
- channel routing
- command plugins
- FiSH encryption
- DH1080 auto key exchange for PM traffic

## Core Behavior

The bot reads the FIFO configured by:

- daemon: `event_fifo`
- sitebot: `event_fifo`

Both sides must point to the same path.

If the daemon and Sitebot use different FIFO paths, Sitebot may still appear
healthy while daemon events never reach it. A FIFO reopening after a writer
closes is normal; `failed: not connected` means the IRC socket is offline, not
that the FIFO failed.

## IRC Features

The sitebot supports:

- SSL IRC connections
- auto-oper
- auto-join
- per-channel FiSH keys
- encrypted PM replies
- DH1080 auto-exchange for private bot traffic

## IRC TLS Verification

Sitebot verifies IRC TLS certificates by default:

```yml
irc:
  ssl: true
  tls_verify: "strict"
  tls_ca_cert: ""
```

Use `strict` for a publicly trusted certificate. Use `custom` with
`tls_ca_cert` for a private IRC CA. Use `insecure` only when certificate
verification is intentionally disabled. It keeps the IRC connection encrypted
but accepts any server certificate, so the IRC server is not authenticated. The
sitebot logs a startup warning when this compatibility mode is selected.

## Routing

Output is routed by:

1. explicit `type_routes`
2. matching section routes
3. `announce.default_channel`
4. fallback IRC channels

## Pretime Rendering

Pretime rendering is sitebot-side.

Modes:

- `newline`
  - normal `NEW`
  - then `PRETiME`

- `inline`
  - briefly holds the visible `NEW`
  - replaces it with a pretime-decorated `NEW` if the lookup arrives in time

## Custom announcements

External scripts can write one JSON event per line to the configured
`event_fifo`. The built-in announce plugin supports a generic `CUSTOM` event:

- set `type` to `CUSTOM`
- put the final IRC text in `data.message`
- optionally set `data.announce_type` for `announce.type_routes`
- set `path` and `section` if you want normal section/path-based channel routing

See [sitebot plugin examples](https://github.com/WeaveFTPd/WeaveFTPd/blob/main/sitebot/plugins/README.md) for a full JSON and Python example.

## Theme Output

The theme file supports `%b{}` bold, `%cNN{}` mIRC colors, `%u{}` underline,
and `%{var}` or `%var` variables. `\n` inside a template becomes multiple IRC
lines.

Request command output has theme keys:

```text
REQUESTCMD_OK
REQUESTCMD_LINE
REQUESTCMD_ERROR
REQUESTCMD_DENIED
REQUESTCMD_USAGE
```

Admin command output has theme keys:

```text
ADMINCMD_OK
ADMINCMD_LINE
ADMINCMD_ERROR
ADMINCMD_DENIED
ADMINCMD_BLOCKED
ADMINCMD_USAGE
```

## Reload

The sitebot supports live reload of:

- channels
- encryption keys
- themes
- section routing
- plugin config

without dropping the IRC connection.

Changes to IRC host, port, password, SSL, or TLS verification require a full
Sitebot restart because they affect the existing socket.
