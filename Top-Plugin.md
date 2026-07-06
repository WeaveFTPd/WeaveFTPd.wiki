# Top Plugin

The `Top` plugin provides a daily uploader leaderboard in IRC.

## Commands

- `!top`
- `!top 5`
- `!top 10`
- `!top 25`

## Notes

It can also auto-announce top output on a schedule, depending on config.

Important config:

- `users_dir`: WeaveFTPd userfile directory
- `channels`
- `reply_target`
- `default_count` and `max_count`
- `auto_enabled`, `auto_interval_hours`, and `auto_only_nonzero`
