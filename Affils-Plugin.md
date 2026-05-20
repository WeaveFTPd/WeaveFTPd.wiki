# Affils Plugin

The `Affils` plugin shows the currently configured affil groups in IRC.

## Command

- `!affils`

## Data Source

It reads the shared affil configuration used by the daemon `pre` plugin.

Important config:

- `file`: shared affil YAML path
- `reply_target`: `channel`, `notice`, or a fixed channel
- `show_predirs`: include PRE dirs in the output

## Related Pages

- [PRE Plugin](PRE-Plugin)
