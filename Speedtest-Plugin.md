# Speedtest Plugin

The `speedtest` plugin provides fixed-size test files and speedtest announces.

## What It Creates

By default it creates files such as:

- `/SPEEDTEST/100MB`
- `/SPEEDTEST/500MB`
- `/SPEEDTEST/1000MB`

## What It Emits

- `SPEEDTEST` events for uploads and downloads in that directory

## Important Behavior

Speedtest traffic is free:

- it does not cost credits
- it does not grant credits

## Config

Main config block:

```yml
plugins:
  speedtest:
    enabled: true
    config_file: "plugins/speedtest/config.yml"
```

Shipped settings:

- [plugins/speedtest/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/speedtest/config.yml.dist)

Important config:

- `dir`: virtual speedtest root
- `files_mb`: sparse test-file sizes to create
- `debug`: extra plugin logging
