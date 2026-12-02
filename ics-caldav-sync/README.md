# ICS to CalDAV Sync

[ics_caldav_sync](https://github.com/przemub/ics_caldav_sync) pulls an ICS feed and mirrors it into a CalDAV calendar on a schedule. Here it copies the Kronos ESS work schedule into the `max/shifts` collection on the Radicale instance running on Orkid.

There is no listener and no published port. The container runs a loop and only talks outbound to Kronos and to Radicale at `http://100.114.67.239:5232/`.

The sync uses host networking. Radicale only listens on Orkid's NetBird address, and a container on a podman bridge cannot reach a host address like that.

`max/shifts` is a direct child of the principal on purpose: Radicale's web UI only lists collections one level below `/max/`, so a nested `max/work/shifts` exists over CalDAV but never shows up in the browser.

## The local patch

Upstream resolves `LOCAL_CALENDAR_NAME` against the display name of calendars directly below the principal, so a nested collection is out of reach. `patch-calendar-path.py` changes that: when the name contains a slash it builds the calendar from the full URL instead. The Dockerfile applies it to the upstream image, pinned by digest, and Komodo rebuilds the stack from this directory. The current target is top-level, so the patch is only exercised if the target is ever nested again.

Drop the patch once upstream can address collections by path.

## Why a dedicated calendar

Kronos regenerates event UIDs on every download (the UID embeds the fetch timestamp), so each sync writes a fresh set of events. With `KEEP_LOCAL` unset, the stale copies from the previous run are deleted, which keeps the calendar stable. That same delete pass also removes anything else in the target collection, so the sync must not point at a collection that holds hand-entered events (`work/events`, `calendar`, `events`).

## Radicale requirements

- Nested collections are served over CalDAV, but Radicale's built-in `owner_only` rights backend refuses anything deeper than one level below the principal. The `radicale` stack therefore uses `rights.type = from_file` with `radicale/config/rights`, which grants each user full control of their own subtree at any depth and nothing else.
- `max/shifts` carries a `D:displayname` of `shifts`, which is what `LOCAL_CALENDAR_NAME` resolves against. If the collection is recreated, set the display name to match, or switch `LOCAL_CALENDAR_NAME` to the path (the patch handles either).

## Configuration

Everything lives in `/etc/komodo/secrets/ics-caldav-sync.env`, mode `600`:

- `REMOTE_URL`: Kronos calendar sync link (treat as a secret, it grants read access to the schedule)
- `LOCAL_URL`: `http://100.114.67.239:5232/`
- `LOCAL_CALENDAR_NAME`: `shifts` (resolved against the display name of `max/shifts`)
- `LOCAL_USERNAME` / `LOCAL_PASSWORD`: Radicale credentials
- `LOCAL_AUTH`: `basic` (Radicale htpasswd)
- `SYNC_EVERY`: `30 minutes`
- `TIMEZONE`: `America/Los_Angeles`
- `SYNC_ALL`: unset, so only future events are mirrored
- `KEEP_LOCAL`: leave unset, so shifts cancelled in Kronos disappear locally too
- `DEBUG`: leave empty, set to any non-empty value for verbose logs
