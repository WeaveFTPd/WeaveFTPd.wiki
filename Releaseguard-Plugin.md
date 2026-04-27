# Releaseguard Plugin

The `releaseguard` plugin validates release names before the directory is even
created.

## What It Does

- blocks obviously bad release names at `MKD` time
- provides `SITE BANNED` visibility into banned patterns
- keeps junk from entering the race tree in the first place

## Best Pairing

Use it together with [Autonuke Plugin](Autonuke-Plugin):

- `releaseguard` stops bad names early
- `autonuke` cleans up policy failures found later during scans

## Config

Main config block:

```yml
plugins:
  releaseguard:
    enabled: true
    config_file: "plugins/releaseguard/config.yml"
```

Shipped settings:

- [plugins/releaseguard/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/releaseguard/config.yml.dist)
