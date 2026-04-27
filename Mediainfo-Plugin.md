# Mediainfo Plugin

The `mediainfo` plugin extracts audio and sample/video metadata after uploads
and emits announce events for the sitebot.

## What It Emits

- `AUDIOINFO`
- `MEDIAINFO`
- sample information such as codec, resolution, audio, subtitles, and duration

## Typical Use

It is especially useful for:

- `MP3`
- `FLAC`
- TV releases with sample files
- movie releases with samples or media files worth summarizing

## Config

Main config block:

```yml
plugins:
  mediainfo:
    enabled: true
    config_file: "plugins/mediainfo/config.yml"
```

Shipped settings:

- [plugins/mediainfo/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/mediainfo/config.yml.dist)

## Notes

This plugin is about metadata extraction and event emission. Final IRC output is
handled by the sitebot announce layer.
