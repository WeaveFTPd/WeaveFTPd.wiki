# Zipscript Media / Sample Info

Audio and sample/video metadata are handled by the built-in zipscript module.
There is no separate daemon `mediainfo` plugin in the current tree.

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

Main config blocks:

```yml
zipscript:
  audio:
    enabled: true
    sections: ["MP3", "FLAC"]
    create_m3u: true
    cwd_mp3_info: true
    cwd_flac_info: true
    stor_mp3_info: true
    stor_flac_info: true
  media:
    enabled: true
    sample_only: true
```

The sitebot announce plugin renders the final IRC output for the events.

When `create_m3u` is enabled, a completed MP3 or FLAC release gets a
`<release>.m3u` generated from audio filenames listed in its SFV. Existing
playlists are preserved.

## Where To Configure It

Use the main daemon config:

- `etc/config.yml`
- `etc/config-example.yml`

Look for:

- `zipscript.audio`
- `zipscript.media`

Important config:

- `zipscript.audio.sections`
- `zipscript.audio.extensions`
- `zipscript.audio.create_m3u`
- `zipscript.audio.cwd_mp3_info` / `stor_mp3_info`
- `zipscript.audio.cwd_flac_info` / `stor_flac_info`
- `zipscript.media.sections`
- `zipscript.media.sample_only`
- `zipscript.media.video_extensions`
