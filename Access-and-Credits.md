# Access and Credits

## Ident And Trusted Bouncers

```yaml
ident_enabled: false
ident_timeout: 3
trusted_bouncers: []
# trusted_bouncers: ["192.0.2.10/32"]
```

`*@ip` masks need no ident lookup. An ident-specific mask such as
`alice@192.0.2.0/24` requires both fields to match the same rule. Enable
`ident_enabled` for direct TCP ident lookups when needed; lookup failures do
not bypass ident-specific masks. Unlike older versions, the ident portion
is no longer silently ignored. The timeout covers connecting and reading.

IDNT is disabled unless the actual control-connection peer matches an explicit
IP or CIDR in `trusted_bouncers`. Listed peers must send
`IDNT ident@client-ip:hostname` before USER. It is accepted only once, silently
for glftpd/cbbncd compatibility; untrusted, repeated or late IDNT is rejected.
Only the numeric client IP is used for access checks, never the supplied
hostname. IPv6 and cbbncd's escaped hostname field are supported. A forwarded
`*` ident means unknown, not a match for an ident-specific mask.

Only list bouncers you control: a trusted bouncer can assert client identities.
Firewall the backend control port appropriately. Sessions show the forwarded
IP with port `0`, since IDNT does not carry the original client port. Password,
TLS, ban and account checks still apply. Ident itself is not a replacement
for password authentication.

## ACL Rules

ACLs live in `etc/permissions.yml`. Rules are checked top to bottom inside each
rule type. The first matching rule decides access. If no action rule matches,
matching `privpath` rules are checked. If nothing matches, flag `1` users are
allowed by default.

`acl_base_path` controls which virtual tree the ACL engine matches against.
The shipped default is now `acl_base_path: "/"`, so the permissions file
mirrors the visible FTP tree directly. A visible FTP path like `/MP3/Release`
is checked against ACL rules as `/MP3/Release`.

The example config now uses the structured ACL format with reusable `roles:`
and grouped rule blocks such as `sitecmd:`, `list:`, and `nuke:`.

`required:` supports readable fields such as:

| Key | Meaning |
|-----|---------|
| `anyone: true` | everyone |
| `nobody: true` | nobody |
| `users: ["weaveftpd"]` | exact FTP user match |
| `all_flags: ["1"]` | user must have all listed flags |
| `any_flags: ["1", "A"]` | user must have at least one listed flag |
| `all_groups: ["NUKERS"]` | user must be in all listed groups |
| `any_groups: ["STAFF", "SiteOP"]` | user must be in at least one listed group |
| `not_users`, `not_flags`, `not_groups` | explicit deny filters |
| `any_of:` | OR across nested requirement blocks |

Example:

```yml
roles:
  siteop:
    any_of:
      - all_groups: ["SiteOP"]
      - all_flags: ["1"]

rules:
  sitecmd:
    - allow: [HELP, RULES, AFFILS]
      required:
        anyone: true

    - allow: [REHASH, ADDUSER]
      required: $siteop
```

The legacy flat syntax is still supported for compatibility, so older entries
such as `required: "1 =NUKERS"` continue to load.

Rule types currently used by the example config:

`sitecmd`, `privpath`, `upload`, `resume`, `download`, `makedir`, `list`,
`dirlog`, `rename`, `renameown`, `nuke`, `unnuke`, `delete`, `deleteown`,
`filemove`, and `nodupecheck`.

Owner-only rules are handled by `renameown` and `deleteown`; the ACL grants the
policy and the daemon checks ownership before allowing the action.

## Transfers And Credits

- TLS control/data support: `AUTH TLS`, `PBSZ`, `PROT`, `SSCN`, `CPSV`.
- Transfer commands: `PASV`, `PORT`, `PRET`, `STOR`, `RETR`, `REST`, `ABOR`.
- Listings: `LIST`, `MLSD`, `MLST`.
- CRC/SFV verification is done during upload.
- Successful transfer-checksum chatter is suppressed on the control channel;
  only mismatch warnings are still emitted there.
- Existing-file overwrite protection still applies, including paths marked
  `nodupecheck`.
- User records support flags, groups, IP masks, credits, ratios, and password
  hashes.
- Password hashing supports bcrypt and Apache MD5 (`apr1`). Unknown `$...`
  formats are rejected.
- Speedtest traffic is free: it does not cost credits and does not apply credit
  gain/loss.

## Path-based credit rules

In `etc/config.yml`, replace `credit_rules: []` with a list of FTP paths. The most
specific match wins. A rule applies to the named directory and its descendants.

```yaml
creditcheck: true
credit_rules:
  - path: "/PRE"
    freeleech: true
  - path: "/MP3"
    upload_ratio: 3
```

Downloads under `/PRE` still count toward traffic statistics but cost no credits.
Access permissions still apply. The normal upload ratio applies unless you set
`upload_ratio`; use zero to suppress regular upload credits. The [PRE plugin](PRE-Plugin)
handles its own release rewards separately.

## Account commands

Command access is controlled through `sitecmd` ACL rules in
`etc/permissions.yml`.

Account command notes:

- `GADDUSER <user> <pass> <group> [ident@ip ...]` creates a user and places it
  in the given group immediately.
- `GADDUSER` is the only built-in gadmin-capable account-management command by
  default. A group admin can only add users for groups they manage.
- `DELUSER <user>` now moves the user into `etc/users/.deleted/` instead of
  permanently removing the account file.
- `READD <user> [newpass]` restores a user deleted with `DELUSER`. If the old
  password hash was preserved, `newpass` is optional.
- `RENUSER <olduser> <newuser>` renames both the user file and the passwd
  entry.
- `CHANGE` is a convenience wrapper for built-in user/group limit edits such as
  ratio, login limits, slot counts, weekly allotment, and group simult.
- Use `SITE CHANGE HELP` to list the canonical field names.
- Canonical `SITE CHANGE` fields are `RATIO`, `NUM_LOGINS`, `MAX_SIM`,
  `WKLY_ALLOTMENT`, `UPLOADSLOTS`, `DOWNLOADSLOTS`, `GROUP_SLOTS`,
  `GROUP_SIMULT`, and `TAGLINE`.
- `GROUPSLOTS <gadmin-user> <slots> [leech_slots]` stores how many users that
  gadmin may create and how many of those may be leech users.
- `CHWKLYALLOTMENT <user> <credits>` sets the weekly credit replacement amount.
  WeaveFTPd persists the applied week and replaces credits once per week instead
  of adding to the current credit total.
- `CHRATIO` stays siteop-controlled in the shipped ACL defaults.
- `BLOWFISH` and `IRC` are informational sitebot helpers. `SITE IRC` reads the
  sitebot connection info from `sitebot_config`, and `SITE BLOWFISH` falls back
  to `sitebot_config` when no daemon-side Blowfish mirror is configured.
