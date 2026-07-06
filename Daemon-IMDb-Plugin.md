# Daemon IMDb Plugin

The daemon-side `imdb` plugin looks up movie metadata when a new release
directory is created and writes a `.imdb` file into that release.

## What It Produces

- a `.imdb` metadata file in the release directory
- data that can be shown on `CWD` through `show_diz`
- event data the sitebot can announce later through its own IMDb output

## Matching

The plugin is section-driven. It is meant for movie-style sections such as:

- `BLURAY`
- `DVDR`
- `X264-HD-1080P`
- `X265`
- foreign movie sections

## Config

Main config block:

```yml
plugins:
  imdb:
    enabled: true
    config_file: "plugins/imdb/config.yml"
```

Shipped settings:

- [plugins/imdb/config.yml.dist](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/imdb/config.yml.dist)

Important config:

- `sections`: section substring matches where daemon IMDb lookup should run
- `proxy`: optional HTTP/SOCKS proxy for outbound API lookups
- `debug`: extra plugin logging

## Notes

The daemon plugin writes metadata files. The separate [Sitebot IMDb Plugin](Sitebot-IMDb-Plugin)
handles IRC-side announce output.
