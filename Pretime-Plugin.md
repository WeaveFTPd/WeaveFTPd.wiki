# Pretime Plugin

The `pretime` plugin looks up the known pre time for a new release and emits a
follow-up event for the sitebot.

## Backends

It can query pre times from:

- SQLite
- MySQL
- HTTP/JSON APIs

The schema is intentionally simple. For SQL backends it only needs a release
name field and a unix timestamp field.

## Output

When a match is found, it emits either:

- `NEWPRETIME`
- `OLDPRETIME`

The sitebot then formats that as a separate `PRETiME` line, or inline with `NEW`
when the announce config is set that way.

## Config

Main config block:

```yml
plugins:
  pretime:
    enabled: true
    config_file: "plugins/pretime/config.yml"
```

Shipped settings:

- [plugins/pretime/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/pretime/config.yml.dist)

## Notes

This is intentionally append-style on the daemon side. The daemon does not try
to rewrite the original `NEW` event after it already happened.
