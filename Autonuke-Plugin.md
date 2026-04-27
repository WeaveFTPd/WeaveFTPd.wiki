# Autonuke Plugin

The `autonuke` plugin periodically scans configured release paths and applies
normal nuke actions to releases that clearly fail policy.

## What It Catches

- empty releases
- incomplete releases
- half-empty releases
- banned-name releases

## How It Works

The plugin runs as a timed master-side scan. When it finds a bad candidate, it
uses the regular nuke pipeline instead of doing an out-of-band delete.
That means the result still follows the normal site nuke flow and announce path.

## Config

Main config block:

```yml
plugins:
  autonuke:
    enabled: true
    config_file: "plugins/autonuke/config.yml"
```

Shipped settings:

- [plugins/autonuke/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/autonuke/config.yml.dist)

## Notes

- It is a policy scanner, not a live upload blocker.
- If you want to stop bad names before `MKD`, use [Releaseguard Plugin](Releaseguard-Plugin).
