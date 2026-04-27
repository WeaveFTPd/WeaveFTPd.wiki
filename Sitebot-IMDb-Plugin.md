# Sitebot IMDb Plugin

The sitebot-side IMDB plugin handles async movie metadata announce output.

## What It Does

- watches new movie releases
- performs async IMDb lookups
- emits movie info lines to IRC

## Why It Is Separate

The daemon-side [Daemon IMDb Plugin](Daemon-IMDb-Plugin) writes .imdb
metadata files. This sitebot plugin handles IRC-side metadata output.
