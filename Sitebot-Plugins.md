# Sitebot Plugins

Sitebot plugins either react to daemon events and post to IRC, or handle IRC
commands directly.

## Built-in Plugins

- [Announce Plugin](Announce-Plugin)
- [Sitebot TVMaze Plugin](Sitebot-TVMaze-Plugin)
- [Sitebot IMDb Plugin](Sitebot-IMDb-Plugin)
- [News Plugin](News-Plugin)
- [Free Plugin](Free-Plugin)
- [Affils Plugin](Affils-Plugin)
- [Sitebot Request Plugin](Sitebot-Request-Plugin)
- [BNC Plugin](BNC-Plugin)
- [BW Plugin](BW-Plugin)
- [Banned Plugin](Banned-Plugin)
- [SelfIP Plugin](SelfIP-Plugin)
- [Quota Plugin](Quota-Plugin)
- [Top Plugin](Top-Plugin)
- [Rules Plugin](Rules-Plugin)
- [Topic Plugin](Topic-Plugin)
- [AdminCommander Plugin](AdminCommander-Plugin)
- [Control Plugin](Control-Plugin)

## Shared Notes

- Command plugins reply into a channel, notice, or fixed target depending on
  their config.
- Event-driven plugins usually leave routing to the announce config and section
  mapping.
- Slow or networked work should use async emit patterns rather than blocking
  `OnEvent`.
- The Request plugin includes `!reqtop`; the fill data is stored by the daemon
  request plugin, not by IRC text files.
- The Free plugin can group mounted roots by virtual `mount_paths`, which is
  useful for `/ARCHiVE` mounted disks.

## Development

See [sitebot/plugins/README.md](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/sitebot/plugins/README.md)
for the handler interface, output routing, and async plugin pattern.
