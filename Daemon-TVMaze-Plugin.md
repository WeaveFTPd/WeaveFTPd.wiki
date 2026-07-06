# Daemon TVMaze Plugin

The daemon-side `tvmaze` plugin looks up TV metadata when a new release directory is created and writes a `.tvmaze` file into that release.

## What It Produces

- a `.tvmaze` metadata file in the release directory
- CWD-visible metadata through `show_diz`
- event data the sitebot can later announce as TV information

## Matching

The plugin is section-driven and is aimed at TV-style sections.

## Config

Main config block:

```yml
plugins:
  tvmaze:
    enabled: true
    config_file: "plugins/tvmaze/config.yml"
```

Shipped settings:

- [plugins/tvmaze/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/tvmaze/config.yml.dist)

Important config:

- `sections`: section substring matches where daemon TVMaze lookup should run
- `proxy`: optional HTTP/SOCKS proxy for outbound API lookups
- `debug`: extra plugin logging

## Notes

The daemon plugin writes metadata files. The separate [Sitebot TVMaze Plugin](Sitebot-TVMaze-Plugin)
handles IRC-side async announce output.


