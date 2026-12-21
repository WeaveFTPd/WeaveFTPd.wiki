# SITE Commands

WeaveFTPd exposes a broad set of `SITE` commands for user, group, release, and admin workflows.

## Private user mail

Use `SITE MSG` to send a message even when the recipient is offline.
Use `SITE MAIL` to list messages, `SITE READ` to read one and `SITE DELMSG`
to delete it. Normal logins show an unread count.

See [Private User Mail](Private-User-Mail) for examples, limits, backups
and the permissions update required on existing installations.

## Examples

Common commands include:

- `SITE HELP`
- `SITE RULES`
- `SITE WHO`
- `SITE USERS`
- `SITE USER`
- `SITE SEEN`
- `SITE LASTLOGIN`
- `SITE GROUPS`
- `SITE GINFO`
- `SITE TRAFFIC`
- `SITE ADDUSER`
- `SITE GADDUSER`
- `SITE DELUSER`
- `SITE READD`
- `SITE RENUSER`
- `SITE CHANGE`
- `SITE CHPASS`
- `SITE GROUPSLOTS`
- `SITE GROUPSIMULT`
- `SITE ADDIP`
- `SITE DELIP`
- `SITE BAN`
- `SITE UNBAN`
- `SITE FLAGS`
- `SITE CHGRP`
- `SITE CHPGRP`
- `SITE TAGLINE`
- `SITE GADMIN`
- `SITE INVITE`
- `SITE BLOWFISH`
- `SITE IRC`
- `SITE NUKE`
- `SITE NUKES`
- `SITE UNNUKE`
- `SITE WIPE`
- `SITE KICK`
- `SITE REHASH`
- `SITE REMERGE`
- `SITE RACE`
- `SITE SEARCH`
- `SITE RESCAN`
- `SITE CHMOD`
- `SITE PRE`
- `SITE ADDAFFIL`
- `SITE DELAFFIL`
- `SITE AFFILS`
- `SITE REQUEST`
- `SITE REQUESTS`
- `SITE REQFILL`
- `SITE REQFILLED`
- `SITE REQTOP`
- `SITE REQDEL`
- `SITE REQWIPE`
- `SITE BW`
- `SITE ALLUP`
- `SITE ALLDN`
- `SITE WKUP`
- `SITE WKDN`
- `SITE DAYUP`
- `SITE DAYDN`
- `SITE MONTHUP`
- `SITE MONTHDN`
- `SITE SELFIP`
- `SITE SLAVE MASKS`
- `SITE SLAVE <name> MASKS`
- `SITE SLAVE <name> ADDMASK <ip|cidr|wildcard>`
- `SITE SLAVE <name> DELMASK <ip|cidr|wildcard>`

## Invite

`SITE INVITE <nick>` asks the sitebot to invite an IRC nick into the channels
allowed by the sitebot invite rules.

The bot handles the IRC invite directly, and sitebot plugins can observe the
event too.

## Slave Security Commands

There is also slave-auth ban visibility and management:

- `SITE SLAVEBANS`
- `SITE SLAVEBAN <ip|cidr>`
- `SITE SLAVEUNBAN <ip|cidr>`
- `SITE SLAVECLEARBAN <ip|cidr>`

When master/slave mTLS is disabled, use the `SITE SLAVE` commands to manage
the persistent source masks that authenticate each claimed slave name. These
masks are different from the global allowlist and temporary/persistent bans.
See [Master-Slave Authentication](Master-Slave-Authentication).

## Remerge and Rescan

`SITE REMERGE` asks the master to re-index slave content into the VFS.

Important behavior:

- on current builds, a normal master restart can reuse cached VFS data on the
  first slave reconnect instead of forcing an immediate full startup remerge
- manual `SITE REMERGE` still performs a real remerge
- if `master.remerge_checksums: true`, remerge only refreshes CRCs for files
  that do not already have a stored checksum in the VFS

`SITE RESCAN` checks release files against SFV data and can repair the live
release state when the underlying files are already present.

## User and Limit Commands

Built-in account and limit management now includes:

- `SITE CHANGE <user|group> <field> <value...>`
- `SITE GROUPSLOTS <gadmin-user> <slots> [leech_slots]`
- `SITE GROUPSIMULT <group> <count>`
- `SITE TAGLINE [user] <text>`
- `SITE BAN <user> [reason]`
- `SITE UNBAN <user>`

Canonical `SITE CHANGE` fields:

- `RATIO`
- `NUM_LOGINS`
- `MAX_SIM`
- `WKLY_ALLOTMENT`
- `UPLOADSLOTS`
- `DOWNLOADSLOTS`
- `GROUP_SLOTS`
- `GROUP_SIMULT`
- `TAGLINE`

Examples:

```ftp
SITE CHANGE SomeUser NUM_LOGINS 5
SITE CHANGE SomeUser MAX_SIM 3
SITE CHANGE SomeUser WKLY_ALLOTMENT 100000
SITE CHANGE SomeUser TAGLINE your text here
```

Older `CH*` wrapper commands may still exist for compatibility and ACL
control, but `SITE CHANGE` is the clearer form to document and teach.

Important behavior:

- `SITE GADDUSER` is the only built-in gadmin-capable account-management
  command by default.
- A gadmin can only use `GADDUSER` for groups they manage.
- `SITE GROUPSLOTS` is a siteop command. It stores the allowance on the
  gadmin user account, not on the group file.
- `slots` means how many users that gadmin may add.
- `leech_slots` means how many of those users may be leech users with
  `ratio 0`.
- `WKLY_ALLOTMENT` sets a weekly credit replacement amount. It replaces
  credits once per week; it is not an upload throttle.
- Ratio changes remain siteop-controlled in the shipped ACL defaults.

## Traffic and Totals

WeaveFTPd can show the raw stat lines stored in user files:

- `SITE ALLUP [user|group]`
- `SITE ALLDN [user|group]`
- `SITE WKUP [user|group]`
- `SITE WKDN [user|group]`
- `SITE DAYUP [user|group]`
- `SITE DAYDN [user|group]`
- `SITE MONTHUP [user|group]`
- `SITE MONTHDN [user|group]`

With no argument, the command shows your own line. With a target argument, the
siteop can inspect another user or aggregate a group's totals.

## Nuke History

`SITE NUKES` shows the persistent nuke history stored in:

- `userdata/nukes.db`

Both manual `SITE NUKE` and automatic nukes from the autonuke plugin write to
the same history store. `UNNUKE` also updates the same record with restore
metadata.

## Sitebot Info Helpers

WeaveFTPd also exposes sitebot-facing info commands:

- `SITE BLOWFISH [channel]`
- `SITE IRC`

Behavior:

- `SITE IRC` reads the sitebot IRC connection info from `sitebot_config`.
- `SITE BLOWFISH` shows the configured PM/channel keys.
- If `blowfish_private_key` / `blowfish_keys` are empty in the daemon config,
  `SITE BLOWFISH` falls back to parsing `sitebot_config`.
- Both commands render a boxed info block in current builds instead of a plain
  text dump.

## Command Permissions

Access is controlled through `sitecmd` ACL rules in:

- `etc/permissions.yml`

That is where you decide who can use which SITE commands.

