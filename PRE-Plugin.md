# PRE Plugin

The `pre` plugin handles PRE behavior and shared affil management.

## Commands

- `SITE PRE <release> <section>`
- `SITE ADDAFFIL <group>`
- `SITE DELAFFIL <group>`
- `SITE AFFILS`

## What It Owns

- affil staging and predir behavior
- shared affil configuration
- PRE-related visibility sync into ACL rules
- PREBW style event output for sitebot reporting

## Shared Config

This plugin uses the shared affil file:

- `etc/affils.yml`

Its own settings live in:

- [plugins/pre/config.yml.dist](https://github.com/Bl4DiEDiEBL4/GoFTPd/blob/main/plugins/pre/config.yml.dist)

## Notes

The sections configured here also influence structure creation on writable
slaves. If you put a broad root like `X264` here, the master can keep `/X264`
alive even when that is not what you meant.


