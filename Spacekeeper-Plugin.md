# Spacekeeper Plugin

The `spacekeeper` plugin is the master-side free-space and archive manager.

## Actions

- `delete_oldest`
- `archive_oldest`

## What It Watches

Each rule watches a specific source slave and a set of virtual FTP paths.
When that slave drops below its configured trigger threshold, spacekeeper picks
the oldest safe release candidate from those paths.

Rules use virtual FTP paths, not disk paths.

## Archive Model

Archive jobs can:

- relocate inside the same slave
- move to another archive slave
- free room on archive targets by deleting older archived releases first

That means an archive target can be a normal WeaveFTPd slave. You do not need to
mount archive storage over NFS just to make cross-slave archive moves work.
Install the archive box as a slave, point `roots:` at its local archive path,
and let `spacekeeper` move releases there.

If `target_slaves` is set on a rule, spacekeeper chooses from that explicit
archive pool instead of relying on normal upload routing.

For mounted archive tiers, use `watch_mount_path` to decide which virtual mount
the free-space threshold applies to, for example `/`, `/ARCHiVE`, or `/OFFSITE`.

Spacekeeper can also model a three-step archive chain:

- live site `/` archives into `/ARCHiVE`
- local archive `/ARCHiVE` archives into `/OFFSITE`
- offsite `/OFFSITE` deletes oldest releases when it gets low

## Safety Guards

- skips incomplete releases
- skips active transfers
- skips active races
- protects dated bucket directories such as `2026-04-27`
- only removes the source after a successful archive copy/relocate

## Config

Main config block:

```yml
plugins:
  spacekeeper:
    enabled: true
    config_file: "plugins/spacekeeper/config.yml"
```

Shipped settings:

- [plugins/spacekeeper/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/spacekeeper/config.yml.dist)

Common rule knobs:

- `action`
- `slave`
- `watch_mount_path`
- `paths`
- `destination`
- `destination_dated`
- `destination_date_format`
- `target_slaves`
- `trigger_free_gb`
- `target_free_gb`
- `incoming_disk_threshold_min_gb`
- `incoming_disk_threshold_target_gb`
- `min_age_seconds`
- `skip_incomplete`
- `skip_active_races`
- `max_actions_per_cycle`

## Notes

This plugin is policy. The generic relocate/copy plumbing it uses lives in core,
so later tooling can reuse the same safe movement path.
