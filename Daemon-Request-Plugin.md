# Daemon Request Plugin

The daemon-side `request` plugin provides FTP request management commands and owns the request directory structure.

## Commands

- `SITE REQUEST <release> [-for:<user>]`
- `SITE REQUESTS`
- `SITE REQFILL <number|release>`
- `SITE REQFILLED <number|release>`
- `SITE REQDEL <number|release>`
- `SITE REQWIPE <number|release>`

## What It Does

- creates the configured request base directory
- stores requests as files/entries under that tree
- lets owners delete their own requests safely
- lets privileged users wipe requests entirely

## Config

Main config block:

```yml
plugins:
  request:
    enabled: true
    config_file: "plugins/request/config.yml"
```

Shipped settings:

- [plugins/request/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/request/config.yml.dist)

## Notes

The sitebot has its own [Sitebot Request Plugin](Sitebot-Request-Plugin) that
acts as an IRC wrapper around these FTP-side commands.




