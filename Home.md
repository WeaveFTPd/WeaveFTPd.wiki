# WeaveFTPd Wiki

Start with [Installation and Setup](Installation-and-Setup) for a native build
or [Docker](Docker) for a container deployment.

## Start Here

- [Installation and Setup](Installation-and-Setup)
- [Setup Helper](Setup-Helper)
- [Update and Maintenance](Update-and-Maintenance)
- [Docker](Docker)
- [Configuration](Configuration)
- [Access and Credits](Access-and-Credits)
- [Storage and Remerge](Storage-and-Remerge)
- [VFS Sync API](VFS-Sync-API)
- [Master-Slave Authentication](Master-Slave-Authentication)
- [Daemon Overview](Daemon-Overview)
- [Daemon Plugins](Daemon-Plugins)
- [SITE Commands](SITE-Commands)
- [Private User Mail](Private-User-Mail)
- [Sitebot](Sitebot)
- [Sitebot Plugins](Sitebot-Plugins)

## Daemon Plugin Pages

- [Autonuke Plugin](Autonuke-Plugin)
- [Dateddirs Plugin](Dateddirs-Plugin)
- [Daemon IMDb Plugin](Daemon-IMDb-Plugin)
- [Zipscript Media / Sample Info](Mediainfo-Plugin)
- [PRE Plugin](PRE-Plugin)
- [Pretime Plugin](Pretime-Plugin)
- [Releaseguard Plugin](Releaseguard-Plugin)
- [Daemon Request Plugin](Daemon-Request-Plugin)
- [Slowkick Plugin](Slowkick-Plugin)
- [Spacekeeper Plugin](Spacekeeper-Plugin)
- [Speedtest Plugin](Speedtest-Plugin)
- [Daemon TVMaze Plugin](Daemon-TVMaze-Plugin)

## Sitebot Plugin Pages

- [Announce Plugin](Announce-Plugin)
- [Sitebot IMDb Plugin](Sitebot-IMDb-Plugin)
- [Sitebot TVMaze Plugin](Sitebot-TVMaze-Plugin)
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

## What WeaveFTPd Is

WeaveFTPd is a distributed FTP daemon with:

- master/slave architecture
- virtual filesystem routing
- user/group/ACL handling
- race tracking and zipscript logic
- plugin hooks in the daemon
- an IRC sitebot with command and announce plugins

The master owns policy, routing, VFS state, commands, and event output.
Slaves own the real disk I/O.

## Good Mental Model

- **Daemon**: the FTP server itself
- **Plugins**: extra daemon logic reacting to events
- **Sitebot**: IRC output and command surface
- **Sitebot plugins**: IRC commands and extra announce behavior

## Notes

- The wiki tracks the current public repo state.
- Source code and example configs live in the main repository.

