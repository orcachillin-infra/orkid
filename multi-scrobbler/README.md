# Multi-Scrobbler

Collects listening activity from Navidrome on shamu and from Pano Scrobbler on
Android, and scrobbles it to Last.fm and ListenBrainz. Runs as a single container with a sqlite
database, fronted by dora.

- Dashboard: <https://scrobble.orcachill.in> (built-in auth, user `admin`)
- Internal: `100.114.67.239:9078` on Orkid's NetBird address
- Data: `/var/lib/multi-scrobbler/config` (`ms.db`, `auth.secret`, logs)
- Sources and clients: `config.json` in this directory, mounted read-only at
  `/config/config.json`
- Secrets: `/etc/komodo/secrets/multi-scrobbler.env` (mode `600`, root)

The container runs as `65532:65532` (the image default) and the data directory is
owned by the same ids. `config.json` holds no secrets; it interpolates `[[VAR]]`
values from the env file. Both sources scrobble to both clients.

## Sources

### Navidrome

Subsonic API at `http://shamu.network.orcachill.in:4533`, authenticating as
`max`. Navidrome answers with the OpenSubsonic Playback Report extension, so play
position and state are accurate. `data.usersAllow` is `["max"]`, so only max's
plays are scrobbled even though the admin login can see every user's now
playing.

Jellyfin is deliberately not configured; no music is played from there.

### Pano

Listenbrainz endpoint (`endpointlz`) so the phone can push scrobbles to MS. The
token is `PANO_TOKEN` in the env file and the ingress URL is
`https://scrobble.orcachill.in/1/submit-listens`.

In Pano: Settings -> ListenBrainz, enable it, set the custom server URL to
`https://scrobble.orcachill.in` and the authentication token to the value of
`PANO_TOKEN`. Disable Pano's own Last.fm account, otherwise the same play is
scrobbled twice.

A wrong or missing token gets `409 No Listenbrainz Endpoint Source matched this
request`, which is how MS refuses unauthenticated ingress.

If a Pano-reported play overlaps with Navidrome on the same phone, the Last.fm
client's duplicate check discards the second copy.

## Last.fm client

`LASTFM_API_KEY` and `LASTFM_SECRET` are the values Navidrome used
(`/home/max/server/data/cache/navidrome/config/navidrome.toml`). They are not
picked up automatically because that file lives on shamu.

The client is authorized for user `orcachillin` and the session lives in
`/var/lib/multi-scrobbler/config/currentCreds-lastfm-Last.fm.json`. If it ever
needs re-auth, open the client in the dashboard and use the auth link; it
redirects through `https://scrobble.orcachill.in/lastfm/callback`.

The key can read scrobble history, so Last.fm-side duplicate checks work. Since
December 1st 2026 free (non-Pro) Last.fm API keys can only scrobble and set now
playing; if this key is ever replaced with a free one, those checks turn off.

## ListenBrainz client

Second client on both sources. The user token is `LBZ_TOKEN` in the env file for
the ListenBrainz user `orcachillin`. Unlike Last.fm there is no session file to
renew, the user token in `config.json` is the whole credential.

It exists for discovery, not for stats. ListenBrainz turns the scrobbles we send
here into daily jams / weekly jams / weekly exploration, and the
`listenbrainz-daily-playlist` plugin in Navidrome on shamu copies those in as
real playlists at 08:00. Two things have to be true over there for that to give
you anything:

- ListenBrainz must have history. A fresh account starts at zero listens and the
  recommendations are worthless, so import the Last.fm history once from
  listenbrainz.org/settings/import.
- The account has to follow `troi-bot` on ListenBrainz. Following it is what
  makes the playlists get generated at all.

The plugin config in Navidrome carries the same token (rate limits) and the
ListenBrainz username, so it does not need to be re-entered in the UI.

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