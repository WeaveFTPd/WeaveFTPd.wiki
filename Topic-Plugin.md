# Topic Plugin

The `Topic` plugin lets staff edit IRC channel topics through the bot.

## Command

- `!topic #channel new topic text`

## Notes

When a channel FiSH key exists, the plugin can also handle encrypted topic
updates cleanly.

Important config:

- `staff_channels` and `staff_hosts`
- `allowed_targets`: optional target-channel allowlist
- `encrypt_topic`: encrypt topic updates when a FiSH key exists
- `reply_target`: normally `notice`
