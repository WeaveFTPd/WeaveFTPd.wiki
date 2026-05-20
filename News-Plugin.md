# News Plugin

The `News` plugin provides simple IRC-side news storage and display.

## Commands

- `!news`
- `!news <search>`
- `!addnews`
- `!delnews`

## Notes

This is a command plugin, so replies go straight back to the requesting target
instead of using section announce routing.

Important config:

- `file`: JSONL store
- `default_shown`, `max_shown`, and `search_default`
- `channels`
- `staff_channels` / `staff_hosts`
- `reply_target`
