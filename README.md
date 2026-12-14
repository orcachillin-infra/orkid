# Orkid Infrastructure

Komodo-managed services running on Orkid.

## Stacks

- `aiostreams`: AIOStreams on the Orkid NetBird address, port 3600.
- `backrest`: Restic backup orchestration on the Orkid NetBird address, port 9898.
- `monitoring`: Grafana, Prometheus, and Orkid's node exporter on NetBird-only ports 3100, 9090, and 9100.
- `multi-scrobbler`: Multi-Scrobbler on the Orkid NetBird address, port 9078, watching Navidrome on shamu and scrobbling to Last.fm. Fronted by `scrobble.orcachill.in` on dora. See `multi-scrobbler/README.md`.
- `crashy`: self-hosted crashy.net rebuild, a Ktor server plus MinIO, on the Orkid NetBird address, port 8081, with its S3 API on port 9000. Fronted by `crashy.orcachill.in` and `us-west.s3.orcachill.in` on dora. See `crashy/README.md`.
- `excaliself`: Excaliself (self-hosted Excalidraw with accounts, folders, search, and live collaboration) plus its own PostgreSQL, on the Orkid NetBird address, port 8091. Fronted by `draw.orcachill.in` on dora. First visit to `/setup` creates the admin account. See `excaliself/README.md`.
- `empero-bot`: the Discord bot from `git.empero.org/maxine/bot`, a fork of `orcachillin/nova`, plus its own PostgreSQL 17. Built from a checkout at `/var/lib/empero-bot/src`. No published ports; it is an outbound-only gateway client and registers its commands to one guild. Separate application from the older `nova` container. See `empero-bot/README.md`.
- `forgejo`: Forgejo git hosting on the Orkid NetBird address, ports 3000 (web) and 2222 (ssh).
- `forgejo-runner`: Actions runner for the Forgejo instance, shares the host docker socket.
- `pelican`: Pelican game server panel on the Orkid NetBird address, port 8100, with its own PostgreSQL and Redis. Fronted by `panel.orcachill.in` on dora.
- `pelican` also runs Wings as a host service (`wings.service`) against a second, dedicated Docker engine, so Podman keeps `/var/run/docker.sock`. The node answers at `orkid.console.orcachill.in:8095` through dora and stores servers in `/var/lib/pelican/volumes`. See `pelican/README.md`.
- `ics-caldav-sync`: mirrors the Kronos ESS work schedule (ICS) into the `max/shifts` collection on the local Radicale instance every 30 minutes. See `ics-caldav-sync/README.md`.
- `prowlarr`: Prowlarr on the Orkid NetBird address, port 9696, with an internal FlareSolverr sidecar.
- `continuuwuity`: Continuwuity Matrix homeserver for `thighhighs.gay` on the Orkid NetBird address, port 8448.
- `mailflow`: MailFlow webmail, a Caddy frontend plus backend and PostgreSQL, on the Orkid NetBird address, port 3780. Fronted by `webmail.orcachill.in` on dora. See `mailflow/README.md`.
- `pmtiles`: tileserver on the Orkid NetBird address, port 8090. Fronted by `tiles.orcachill.in` on dora. See `pmtiles/README.md`.
- `radicale`: Radicale CalDAV/CardDAV on the Orkid NetBird address, port 5232. Fronted by `calendar.orcachill.in` on dora.
- `vaultwarden`: Vaultwarden on the Orkid NetBird address, port 4990. Fronted by `vault.gart.sh` on dora.

## Runtime State

Runtime data and secrets are deliberately kept outside this repository:

- AIOStreams data: `/var/lib/aiostreams/data`
- AIOStreams environment: `/etc/komodo/secrets/aiostreams.env`
- Backrest state and staging: `/var/lib/backrest`
- Backrest storage credentials: `/var/lib/infisical-agent/rendered/backrest/backrest.env`
- Grafana data: `/var/lib/grafana/data`
- Prometheus data: `/var/lib/prometheus/data`
- Pelican panel data: `/var/lib/pelican/panel`
- Pelican database: `/var/lib/pelican/database`
- Pelican Redis data: `/var/lib/pelican/redis`
- Pelican server volumes: `/var/lib/pelican/volumes`
- Pelican database credentials: `/etc/komodo/secrets/pelican-db.env`
- Pelican admin credentials: `/etc/komodo/secrets/pelican-admin.env`
- Wings configuration: `/etc/pelican/config.yml`
- Retired PufferPanel data, kept until the migration is signed off: `/var/lib/pufferpanel`
- Prowlarr data: `/var/lib/prowlarr/config`
- Crashy crash log cache: `/var/lib/crashy/data`
- Crashy S3 data: `/var/lib/crashy/minio`
- Crashy source checkout: `/var/lib/crashy/src`
- Excaliself Postgres data: `/var/lib/excaliself/database`
- Excaliself app environment (`DATABASE_URL`, `BETTER_AUTH_SECRET`, `BASE_URL`): `/etc/komodo/secrets/excaliself.env`
- Excaliself database credentials: `/etc/komodo/secrets/excaliself-db.env`
- Crashy credentials: `/etc/komodo/secrets/crashy.env`
- Empero bot Postgres data: `/var/lib/empero-bot/database`
- Empero bot source checkout: `/var/lib/empero-bot/src`
- Empero bot settings: `/var/lib/empero-bot/config/config.json`
- Empero bot environment (Discord token, database credentials): `/etc/komodo/secrets/empero-bot.env`
- Empero bot database credentials: `/etc/komodo/secrets/empero-bot-db.env`
- Forgejo data: `/var/lib/forgejo`
- ICS to CalDAV sync environment (Kronos URL and Radicale credentials): `/etc/komodo/secrets/ics-caldav-sync.env`
- Multi-Scrobbler data (sqlite db, logs): `/var/lib/multi-scrobbler/config`
- Multi-Scrobbler environment (admin password, source/client credentials): `/etc/komodo/secrets/multi-scrobbler.env`

The AIOStreams environment file must be mode `600` and owned by root. The same goes for the Multi-Scrobbler environment file. Public ports are bound only to Orkid's NetBird address.
