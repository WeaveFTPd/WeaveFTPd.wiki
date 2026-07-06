# Daemon Overview

## Architecture

WeaveFTPd is built around a master/slave model.

### Master

The master owns:

- FTP command handling
- authentication
- ACL checks
- VFS state
- slave routing
- `SITE` commands
- plugin dispatch
- FIFO event output to the sitebot

### Slaves

Slaves own:

- real files on disk
- upload and download I/O
- local roots
- free space reporting

## Routing

Uploads are routed to writable slaves using:

- `slaves[].sections`
- `slaves[].paths`
- `weight`
- available space

Read-only slaves are used for scans and downloads, but not for new uploads.

## VFS

The master maintains a virtual filesystem built from what slaves report.

Important behavior:

- configured root/section directories are protected
- stale random top-level roots are no longer auto-protected
- restart/remerge should preserve real folder mtimes instead of stamping them
  with daemon restart time
- the first slave reconnect after a normal master restart can reuse cached VFS
  state instead of forcing an immediate full startup remerge
- later slave reconnects in the same runtime still follow normal remerge rules
- if `master.remerge_checksums: true`, remerge only refreshes CRCs for entries
  missing a stored checksum
- optional background remerge can slowly patrol the tree to prune stale VFS
  entries left behind by external moves/deletes

## Users and Groups

WeaveFTPd uses:

- `etc/passwd`
- `etc/group`
- `etc/users/<username>`

User files carry:

- flags
- ratio
- credits
- day/week/month stats
- groups
- IP masks

Flag `6` is now treated as a real disabled account flag during login.

## Transfers

The daemon tracks:

- uploads
- downloads
- race progress
- credits
- zipscript release state

Speedtest transfers are counted as traffic but do not affect credits.

CRC/SFV verification is computed inline during normal upload/download transfers.
That does not create an extra FTP data transfer. Successful transfer-checksum
chatter on the control channel is suppressed; only mismatch warnings are still
printed there.

## Zipscript

The built-in zipscript module owns SFV, ZIP, race state, status markers,
missing-file rows, audio info, and sample/media info.

Release state should come from the module metadata and current VFS contents,
not from ad-hoc command-layer guesses.
