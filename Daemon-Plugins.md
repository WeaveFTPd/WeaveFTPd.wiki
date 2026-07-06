# Daemon Plugins

Daemon plugins react to master-side events such as `MKDIR`, `UPLOAD`, `DELETE`,
`NUKE`, and `COMPLETE`. They are enabled in `etc/config.yml` under `plugins:`.

## Built-in Plugins

- [Autonuke Plugin](Autonuke-Plugin)
- [Dateddirs Plugin](Dateddirs-Plugin)
- [Daemon TVMaze Plugin](Daemon-TVMaze-Plugin)
- [Daemon IMDb Plugin](Daemon-IMDb-Plugin)
- [Zipscript Media / Sample Info](Mediainfo-Plugin)
- [PRE Plugin](PRE-Plugin)
- [Pretime Plugin](Pretime-Plugin)
- [Releaseguard Plugin](Releaseguard-Plugin)
- [Daemon Request Plugin](Daemon-Request-Plugin)
- [Speedtest Plugin](Speedtest-Plugin)
- [Slowkick Plugin](Slowkick-Plugin)
- [Spacekeeper Plugin](Spacekeeper-Plugin)

## Shared Notes

- Plugin on/off is controlled only from the main `plugins:` block.
- Plugin-specific `config.yml` files hold settings, not enable flags.
- Shipped defaults live beside the code as `config.yml.dist`.
- Plugins run on the master side unless the code explicitly supports slave-side
  execution for a specific operation.

## Development

See [plugins/README.md](https://github.com/Bl4DiEDiEBL4/WeaveFTPd/blob/main/plugins/README.md)
for the daemon plugin interface, events, bridge helpers, and registration
pattern.
