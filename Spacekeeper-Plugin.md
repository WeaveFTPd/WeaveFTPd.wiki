# Spacekeeper Plugin

The `spacekeeper` plugin is the master-side free-space and archive manager.

## Actions

- `delete_oldest`
- `archive_oldest`

## What It Watches

Each rule watches a specific source slave and a set of virtual FTP paths.
When that slave drops below its configured trigger threshold, spacekeeper picks
the oldest safe release candidate from those paths.

## Archive Model

Archive jobs can:

- relocate inside the same slave
- move to another archive slave
- free room on archive targets by deleting older archived releases first

That means an archive target can be a normal GoFTPd slave. You do not need to
mount archive storage over NFS just to make cross-slave archive moves work.
Install the archive box as a slave, point `roots:` at its local archive path,
and let `spacekeeper` move releases there.

If `target_slaves` is set on a rule, spacekeeper chooses from that explicit
archive pool instead of relying on normal upload routing.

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

- [plugins/spacekeeper/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/spacekeeper/config.yml.dist)

## Notes

This plugin is policy. The generic relocate/copy plumbing it uses lives in core,
so later tooling can reuse the same safe movement path.
