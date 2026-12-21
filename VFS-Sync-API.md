# VFS Sync API

External archive scripts can move/delete files behind WeaveFTPd, but the master
cannot guess that safely until a remerge sees it. For that case, enable the
small master-only VFS sync API and call it after your external script has
already copied, verified, and deleted the physical data.

```yaml
api:
  enabled: true
  listen: "127.0.0.1:5580"
  token: "change-this-long-random-token"
```

Keep it on `127.0.0.1` unless it is behind a private admin firewall. Send the
token as `Authorization: Bearer <token>` or `X-WeaveFTPd-Token: <token>`.
Changing `api.enabled` or `api.listen` needs a daemon restart.

Move metadata after an external copy/verify/delete:

```bash
curl -sS -X POST http://127.0.0.1:5580/api/v1/vfs/move \
  -H "Authorization: Bearer $WEAVEFTPD_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"from":"/BLURAY/Release.Name-GRP","to":"/ARCHiVE/BLURAY/Release.Name-GRP","slave":"LOCAL"}'
```

Delete metadata after an external delete:

```bash
curl -sS -X POST http://127.0.0.1:5580/api/v1/vfs/delete \
  -H "Authorization: Bearer $WEAVEFTPD_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"path":"/REQUESTS/FILLED-Old.Release"}'
```

The API only updates VFS, race metadata, release state, and status markers. It
does not copy files, verify files, delete files, or make a remote WebDAV path
downloadable by itself. The destination must still be reachable through a
normal slave root or `slave.mounted_roots` if users should download it.
The optional `slave` field sets the owning slave name after a move; omit it
when the path stays on the same slave.
