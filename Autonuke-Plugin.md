# Autonuke Plugin

The `autonuke` plugin periodically scans configured release paths and applies
normal nuke actions to releases that clearly fail policy.

## What It Catches

- empty releases
- incomplete releases
- half-empty releases
- banned-name releases
- allowed-name policy failures
- old nuked releases that should be wiped later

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

- [plugins/autonuke/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/autonuke/config.yml.dist)

Important config areas:

- FTP login used to run normal `SITE NUKE` / `SITE WIPE`
- `state_dir`, which stores warning locks and `history.jsonl`
- `sections`, using normal paths or dated tokens such as `MMDD`
- `approval_markers`, which keep approved releases out of autonuke
- `empty`, `half_empty`, `incomplete`, `banned`, and `allowed` policy blocks
- `delete_nukes`, which can wipe old nuked releases after a delay
- `check_complete_dir`, which treats a `complete` marker directory as approved
- `user_exclude`, which removes service users from nuke announce output

## Notes

- It is a policy scanner, not a live upload blocker.
- If you want to stop bad names before `MKD`, use [Releaseguard Plugin](Releaseguard-Plugin).
