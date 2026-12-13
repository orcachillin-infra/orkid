# searxng

Self-hosted SearXNG metasearch at https://s.orcachill.in, proxied from dora.

- App and a dedicated valkey, both pinned by digest.
- The app listens on `100.114.67.239:8085` and is fronted by
  `s.orcachill.in` on dora.
- `settings.yml` uses `use_default_settings` with the JSON API format enabled,
  so scripts can query it: `/search?q=...&format=json`.
- The limiter is off (personal instance; all traffic arrives from dora anyway).

## Secrets

- `/etc/komodo/secrets/searxng.env`: `SEARXNG_SECRET`, `SEARXNG_BASE_URL`.

## Runtime state

- Valkey data: `/var/lib/searxng/valkey`

## Updating

Bump the image digests in `compose.yml`
(`docker pull searxng/searxng:latest` and copy the digest), commit, then
redeploy the stack in Komodo.