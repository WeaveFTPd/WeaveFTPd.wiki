# Storage and Remerge

## Slave placement and mount points

For the common same-box setup, where master and one slave run on the same
server, keep it boring: name the slave `LOCAL`, do not add `sections`, `paths`,
or `weight`, and only configure the remerge jobs you want the master to run.

```yaml
slaves:
  - name: "LOCAL"
    remerge:
      jobs:
        - name: "site_root"
          enabled: true
          interval_seconds: 21600
          roots: "normal"
          path: "/"
          exclude_paths:
            - "/ARCHiVE"
          delay_ms: 10
          pause_on_active_transfers: 1
          skip_busy_slave: true

        - name: "mounted_roots"
          enabled: true
          interval_seconds: 43200
          roots: "mounted"
          mount_paths: ["*"]
          delay_ms: 25
          pause_on_active_transfers: 1
          skip_busy_slave: true
```

The `sections`, `paths`, and `weight` fields are only needed when you have
multiple slaves and want routing/affinity rules. Example:

```yaml
slaves:
  - name: "SLAVE1"
    sections: ["TV-1080P", "TV-720P"]
    weight: 2
  - name: "ARCHIVE"
    readonly: true
    weight: 1
```

Selection order is section/path match, then lowest `activeTransfers / weight`,
then most free disk space. If writable policies exclude every slave, the master
falls back to available writable slaves. Read-only slaves are used for scanning
and downloads, but are not selected for uploads.

For an archive server, point a slave root at the existing archive tree and set
`readonly: true`. Use `sections` or `paths` only if you want to limit which
paths that archive slave serves.

Slave roots can also be split into two clear buckets:

- `roots`: normal site roots mounted at `/`
- `mounted_roots`: extra physical roots mounted under a virtual prefix such as
  `/ARCHiVE`

This is useful when one slave should expose normal site paths from one local
tree and archive content from other disks under a shared virtual prefix without
putting mergerfs in front of WeaveFTPd itself. This is especially useful when your
archive disks are already mounted individually over NFS and you want WeaveFTPd to
talk to those real paths directly instead of scanning one big merged mount.
Example:

```yml
slave:
  roots:
    - "/weaveftpd/site"
  mounted_roots:
    - path: "/weaveftpd/DISK1"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK2"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK3"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK4"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK5"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK6"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK7"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK8"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK9"
      mount_path: "/ARCHiVE"
    - path: "/weaveftpd/DISK10"
      mount_path: "/ARCHiVE"
```

With that setup, `/X265/...` resolves under `/weaveftpd/site`, while
`/ARCHiVE/EBOOKS/...` resolves directly against `/weaveftpd/DISK1`,
`/weaveftpd/DISK2`, `/weaveftpd/DISK3`, and so on. That keeps archive access on the
real per-disk mounts, which is usually much faster and more predictable than a
large mergerfs pool layered over NFS.

On a full remerge, WeaveFTPd scans normal `roots` first and only scans
`mounted_roots` after that. That keeps the live site tree responsive while the
larger mounted trees catch up in the background, which makes `mounted_roots`
especially suitable for archive-style storage.

When mounted roots exist, remerge treats those virtual mount paths as owned by
the mounted roots. A root scan will not also descend into `/ARCHiVE` through the
catch-all site root. Manual `SITE REMERGE <slave|*>` runs the configured
`slaves[].remerge.jobs[]` for the selected slave(s), so mounted paths are scanned
only when the matching config job says so. That avoids duplicate walks.
To run only one configured job, use `SITE REMERGE <slave|*> <job>`. To limit
that job to one subtree, add a path: `SITE REMERGE LOCAL mounted_roots
/ARCHiVE/BLURAY`. The path must belong to that job; for example a
`mounted_roots` job can be scoped under its configured `mount_paths`.

Remerge throttling is configured on the master per slave, not inside the slave
config. Keep the slave config focused on physical roots and connection details;
put scan behavior in `slaves[].remerge.jobs[]` so the master controls what gets
indexed and how aggressively it is walked.

`roots: "normal"` scans only the slave's normal `roots`. `roots: "mounted"`
scans only `mounted_roots`. `mount_paths: ["*"]` means all mounted root
mount paths reported by that slave. `delay_ms` sleeps after each streamed
directory and automatically yields inside very large directories too; try
`5-25` on slower disks. `pause_on_active_transfers` pauses remerge while the
slave is serving uploads/downloads, so live traffic gets priority over
background scans. If a remerge is already hurting the box, `SITE REMERGESTOP
<slave|*>` asks active slave remerge jobs to abort without restarting the daemon.
If you do not use `mounted_roots`, remove the `mounted_roots` job and the
`/ARCHiVE` exclude from the same-box example.

On a slave host, the role-specific settings you normally care about are:

- `mode: slave`
- the `slave:` block
- shared top-level runtime settings like `tls_*`, `log_*`, `debug`, and `timezone`

Master-only site layout, ACL storage, plugin routing, and sitebot settings are
ignored in slave mode.

Every master control connection is authenticated with mTLS or a per-slave IP
mask. Full setup and upgrade instructions are in
[Master-Slave Authentication](Master-Slave-Authentication).

Additional control-socket filters are available through:

- `master.slave_allowlist` - optional exact IP / CIDR allowlist for slave connections
- `master.slave_denylist_file` - persistent exact IP / CIDR denylist for the slave control socket
- `master.slave_auth_fail_limit`
- `master.slave_auth_fail_window_seconds`
- `master.slave_auth_ban_seconds`

Those guard only the slave control port, not normal FTP client sessions, and
do not replace mTLS or a per-slave mask.

Siteops can manage the persistent denylist from FTP with:

- `SITE SLAVEBANS`
- `SITE SLAVEBAN <ip|cidr>`
- `SITE SLAVEUNBAN <ip|cidr>`
- `SITE SLAVECLEARBAN <ip|cidr>` clears only active temp bans

When mTLS is disabled, siteops manage per-slave masks with:

- `SITE SLAVE MASKS`
- `SITE SLAVE <name> MASKS`
- `SITE SLAVE <name> ADDMASK <ip|cidr|wildcard>`
- `SITE SLAVE <name> DELMASK <ip|cidr|wildcard>`

## Restart And Remerge

The master persists VFS state to `userdata/vfs.dat`.

On a normal master restart, the first reconnect from a slave with cached VFS
entries now reuses that cached tree instead of immediately forcing a full
startup remerge. Later reconnects in the same runtime still use normal remerge
behavior.

`master.remerge_mode` controls startup reconnect behavior:

- `off`: keep the slave unavailable until startup remerge finishes
- `instant`: keep the slave online while the VFS fills in

`master.manual_remerge_mode` controls `SITE REMERGE` separately and defaults to
`instant`, so large hand-triggered remerges do not take the site offline.

If `master.remerge_checksums: true`, remerge only asks slaves for CRCs for SFV
payload files that are present in VFS but still have no stored checksum.
`master.remerge_checksum_threads` limits how many releases can run that CRC
refresh at the same time. Files inside one release are checked sequentially, so
the safe default is `1`; raise it to `2` or `4` only when the archive disks can
handle the extra read load.

For sites where files can disappear outside WeaveFTPd, for example external move
or cleanup scripts, configure slow background VFS jobs under the master
`slaves:` policy for each slave that should be kept in sync. If a slave has no
`remerge.jobs`, it still connects and serves normally, but the master logs that
background VFS sync is disabled for that slave.

Each job is explicit about which physical root class it scans:

| Goal | Job settings | What it scans |
| --- | --- | --- |
| Normal site cleanup | `roots: "normal"`, `path: "/"` | Normal slave `roots` only |
| Mounted path cleanup | `roots: "mounted"`, `mount_paths: ["*"]` | All configured `mounted_roots` mount paths for that slave |
| One specific mounted path | `roots: "mounted"`, `mount_paths: ["/ARCHiVE"]` | Only that mounted VFS path |
| Full manual-style scan | `roots: "all"`, `path: "/"` | Normal roots and mounted roots |

```yml
slaves:
  - name: "LOCAL"
    remerge:
      jobs:
        - name: "live_site"
          enabled: true
          interval_seconds: 21600
          roots: "normal"
          path: "/"
          exclude_paths:
            - "/ARCHiVE"
          delay_ms: 10
          pause_on_active_transfers: 1
          timeout_seconds: 3600
          skip_busy_slave: true

        - name: "mounted_storage"
          enabled: true
          interval_seconds: 43200
          roots: "mounted"
          mount_paths: ["*"]
          delay_ms: 25
          pause_on_active_transfers: 1
          timeout_seconds: 86400
          skip_busy_slave: true
```

The master only schedules the jobs and runs one slave/job path at a time. Jobs
start 5 minutes after boot, then wait 60 seconds between paths from the same
mounted-root job. As each scanned directory reports back, stale direct VFS
children are pruned right away, so old directories do not need to wait for the
whole tree to finish.

`timeout_seconds` controls how long the master waits for the slave's final
remerge response before marking that job failed. If omitted, normal/all-root
jobs default to 3600 seconds and mounted-root jobs default to 86400 seconds.

For the common setup where normal releases live in `roots` and slower disks are
configured as `mounted_roots` at `/ARCHiVE`, use two jobs like above: one
`roots: "normal"` job with `/ARCHiVE` in `exclude_paths`, and one
`roots: "mounted"` job with `mount_paths: ["*"]`. That keeps the live site
responsive and still lets mounted storage get indexed by its own separate patrol.

If your config was created before this cleanup, remove these old remerge keys:

```yml
master:
  remerge_pause_threshold: 250
  remerge_resume_threshold: 50
  background_remerge_interval_seconds: 21600
  background_remerge_path: "/"
  background_remerge_paths: ["/", "/ARCHiVE"]
  background_remerge_skip_busy_slaves: true
  background_remerge_start_delay_seconds: 900
  background_remerge_stagger_seconds: 300
  background_remerge_roots_only: false

slave:
  remerge_delay_ms: 10
  remerge_pause_on_active_transfers: 1
  remerge_entry_yield_every: 100
  remerge_entry_yield_ms: 10
```

They are ignored by current WeaveFTPd. Keep background sync and remerge throttling
only in `slaves[].remerge.jobs[]`.
