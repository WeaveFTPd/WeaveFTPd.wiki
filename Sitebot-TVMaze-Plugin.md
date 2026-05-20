# Sitebot TVMaze Plugin

The sitebot-side `TVMaze` plugin handles async TV metadata announce output.

## What It Does

- watches new TV releases
- performs async TVMaze lookups
- emits `TV-INFO` lines to IRC

## Config

Important config:

- `sections`: section substring matches for IRC-side TVMaze lookups

## Why It Is Separate

The daemon-side [Daemon TVMaze Plugin](Daemon-TVMaze-Plugin) writes `.tvmaze`
files into release dirs. This sitebot plugin is the IRC announce side.

## Notes

Because it is async, it should not block the normal announce path.

