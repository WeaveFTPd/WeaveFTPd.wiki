# Dateddirs Plugin

The `dateddirs` plugin creates date buckets for configured sections and emits
`NEWDAY` behavior when a new date bucket is rolled.

## What It Does

- creates dated directories for configured sections
- maintains today links where configured
- can mark older dated buckets read-only in the virtual view
- emits `NEWDAY` for the sitebot

## Typical Use

This is the plugin to use when sections like `0DAY`, `MP3`, `FLAC`, or
`XXX-0DAY` should land under a daily bucket rather than directly in the
section root.

## Config

Main config block:

```yml
plugins:
  dateddirs:
    enabled: true
    config_file: "plugins/dateddirs/config.yml"
```

Shipped settings:

- [plugins/dateddirs/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/dateddirs/config.yml.dist)

Important config:

- `sections`: section names that should get dated buckets
- `format`: date format using tokens such as `MM`, `DD`, `YY`, `YYYY`, `WW`
- `today_symlink`: creates helper links such as `!Today_MP3`
- `symlink_prefix`: controls the helper link prefix
- `readonly_after_minutes`: makes older buckets read-only; set `0` to disable
  the read-only chmod entirely

## Notes

The configured sections here also count as structure the master keeps alive,
so broad mistakes in this config can create section roots you did not intend.
