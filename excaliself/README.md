# excaliself

Self-hosted Excalidraw with accounts, team spaces, folders, search, and live
collaboration, from https://github.com/maciekzygmunt/excaliself. Replaced the
plain Excalidraw stack that used to live here.

- App and a dedicated PostgreSQL 17, both pinned by digest.
- The app listens on `100.114.67.239:8091` and is fronted by
  `draw.orcachill.in` on dora.
- First visit to `/setup` creates the admin account.
- Database migrations run automatically on container start.

## Secrets

- `/etc/komodo/secrets/excaliself.env`: `DATABASE_URL`, `BETTER_AUTH_SECRET`,
  `BASE_URL`.
- `/etc/komodo/secrets/excaliself-db.env`: Postgres credentials.

## Runtime state

- Postgres data: `/var/lib/excaliself/database`

## Updating

Bump the image digest in `compose.yml`
(`docker pull ghcr.io/maciekzygmunt/excaliself:latest` and copy the digest),
commit, then redeploy the stack in Komodo.
