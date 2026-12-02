# Multi-Scrobbler

Collects listening activity from Navidrome on shamu and scrobbles it to Last.fm.
Runs as a single container with a sqlite database, fronted by dora.

- Dashboard: <https://scrobble.orcachill.in> (built-in auth, user `admin`)
- Internal: `100.114.67.239:9078` on Orkid's NetBird address
- Data: `/var/lib/multi-scrobbler/config` (`ms.db`, `auth.secret`, `logs/`)
- Config and credentials: `/etc/komodo/secrets/multi-scrobbler.env` (mode `600`, root)

The container runs as `65532:65532` (the image default) and the data directory is
owned by the same ids.

## Source

Navidrome over the Subsonic API at `http://shamu.network.orcachill.in:4533`,
authenticating as `max`. Navidrome answers with the OpenSubsonic Playback Report
extension, so play position/state is accurate.

The Subsonic source has no user filter configured, so an admin login sees the
now-playing of **every** Navidrome user and forwards all of it to Last.fm. To
limit it to one account, move the source into an all-in-one `config.json` and set
`data.usersAllow`, since `usersAllow` is not available as an env variable.

Jellyfin is deliberately not configured; no music is played from there.

## Last.fm client

`LASTFM_API_KEY` and `LASTFM_SECRET` are the values Navidrome used
(`/home/max/server/data/cache/navidrome/config/navidrome.toml`). They are not
picked up automatically because that file lives on shamu.

The first time, the client has no session and shows as unauthenticated in the
dashboard. Open its details page and use the auth link; it redirects through
`https://scrobble.orcachill.in/lastfm/callback` and stores the session in `ms.db`.

Since December 1st 2026 Last.fm restricts API keys on free (non-Pro) accounts:
scrobbling and now playing still work, but reading scrobble history does not.
That disables Multi-Scrobbler's Last.fm-side duplicate check, so avoid pointing
two things at the same account.

## Duplicates

Navidrome used to scrobble to Last.fm directly (`LastFM.Enabled = true` in
`navidrome.toml`). That is off now so Multi-Scrobbler is the only writer. If it
is turned back on, Navidrome plays will be scrobbled twice.

## Auth

Built-in auth (`AUTH_MODE=default`). `ADMIN_SETUP_PW` in the env file only sets
the initial password; changing it afterwards is done under Settings -> Account.
To recover a forgotten password, set `ADMIN_RESET_PW`, restart, then remove it.

The setup token printed on startup only matters while no password is set, which
is not the case here. `/api/health` and `/api/metrics` are the open endpoints.

## Updating

Bump the tag and digest in `compose.yml`, then `docker compose up -d`. On a
version change Multi-Scrobbler backs up `ms.db` before migrating it.