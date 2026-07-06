# Daemon Request Plugin

The daemon-side `request` plugin provides FTP request management commands and owns the request directory structure.

## Commands

- `SITE REQUEST <release> [-for:<user>]`
- `SITE REQUESTS`
- `SITE REQFILL <number|release>`
- `SITE REQFILLED <number|release>`
- `SITE REQTOP [limit]`
- `SITE REQDEL <number|release>`
- `SITE REQWIPE <number|release>`

## What It Does

- creates the configured request base directory
- stores requests as files/entries under that tree
- stores fill counters for `REQTOP`
- lets owners delete their own requests safely
- lets privileged users wipe requests entirely
- can pin request storage to a configured slave

## Config

Main config block:

```yml
plugins:
  request:
    enabled: true
    config_file: "plugins/request/config.yml"
```

Shipped settings:

- [plugins/request/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/request/config.yml.dist)

Important config:

- `dir`, `reqfile`, and `fill_stats_file`: request storage paths
- `storage_slave`: optional slave pinning for the whole request tree
- `request_head` and `filled_head`: directory prefixes
- `max_requests`: per-user request cap
- `reqtop_limit`: default leaderboard size
- `show_on_request` and `show_on_fill`: verbose reply switches
- `do_not_create_dir_until_filled`: delay creating `REQ-*` dirs until fill time
- `reqwipe_flags`: flags required for `SITE REQWIPE`
- `proxy_users`: FTP users allowed to submit sitebot `-by:<irc nick>` fills

## Notes

The sitebot has its own [Sitebot Request Plugin](Sitebot-Request-Plugin) that
acts as an IRC wrapper around these FTP-side commands.




