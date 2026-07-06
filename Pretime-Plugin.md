# Pretime Plugin

The `pretime` plugin looks up the known pre time for a new release and emits a
follow-up event for the sitebot.

## Backends

It can query pre times from:

- SQLite
- MySQL
- PostgreSQL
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

- [plugins/pretime/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/pretime/config.yml.dist)

Important config:

- `late_minutes`: window used to classify late pretime events
- `sections`: section substring filters
- `paths`: optional stricter path filters
- `ignore_dirs`: helper dirs that should never trigger lookups
- `provider_order`: lookup order across SQLite, MySQL, PostgreSQL, and API
- `proxy`: optional HTTP/SOCKS proxy for API lookups
- per-provider `table`, release field, and unix timestamp field settings

## Notes

This is intentionally append-style on the daemon side. The daemon does not try
to rewrite the original `NEW` event after it already happened.
