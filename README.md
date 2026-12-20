# CyAPI

Shared localhost HTTP/WebSocket hosting, status APIs, and Discord Rich Presence
for [Cynthia](https://github.com/serenagrace/cynthia).

## Getting started

Use Cynthia 2.1+ and Python 3.11. Merge into `plugins.toml` and restart:

```toml
plugins = ["serenagrace/cyapi"]
```

Install through Cynthia's non-root virtual environment. Configure listeners in
`config.yaml`:

```yaml
cyapi:
  ports: [8000]
```

Every port serves the same routes. Put remote access behind a reverse proxy
with HTTPS and appropriate access controls.

## FAQ

**What happens to old ports?** Without `cyapi.ports`, `web.port` or 8000 is used.
Conflicting legacy plugin ports must be resolved; they are not added automatically.

**Where are plugin endpoints?** Plugins register their own routers.
`/api/status` and `/api/status_fields` expose shared status and field descriptions.
Do not publish secrets there.

**How do I use Rich Presence?** On the Discord desktop machine, install
`.[client]` from a CyAPI checkout and run `cyclient`. Configure `CLIENT_ID`,
`CYNTHIA_HOSTNAME`, and `CYNTHIA_PROTOCOL` in `cyapi/cyclient.py`. A standalone
installation avoids the bot dependencies.

[Guide and client setup](https://serenegrace.io/docs/cynthia/plugins/cyapi/).
Licensed under [GPL-3.0-or-later](LICENSE).
