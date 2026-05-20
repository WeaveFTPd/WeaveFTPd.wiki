# Free Plugin

The `Free` plugin provides simple free-space reporting in IRC.

## Commands

- `!free`
- `!df`

## Notes

This is separate from daemon-side space management. It reports status; it does
not clean anything.

Important config:

- `reply_target`
- `stale_after_seconds`: when old disk status is treated as stale/down
- `named_groups`: optional grouped disk totals for `!df`
- `mount_paths`: group by virtual slave mount such as `/` or `/ARCHiVE`
- `paths`: group by exact real slave root path such as `/glftpd/DISK1`
