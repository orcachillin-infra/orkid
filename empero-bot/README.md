- The Discord bot from `git.empero.org/maxine/bot` (a fork of `orcachillin/nova`), built from a
  local checkout, plus a dedicated PostgreSQL 17.
- No ports are published: the bot is an outbound-only Discord gateway client.
- Commands are registered to the guild in `core.guildId` (`commandRegisterMode: guild`), so there
  is no public slash command surface to reach.
- This is a separate Discord application from the older `nova` container, which still runs from
  `/var/lib/pm2-migration`. Both are expected to be running at once.

## Secrets

- `/etc/komodo/secrets/empero-bot.env`: `TOKEN`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`,
  `DB_PASS`, `DEBUG`.
- `/etc/komodo/secrets/empero-bot-db.env`: Postgres credentials for the `db` service.

## Runtime state

- Bot source checkout: `/var/lib/empero-bot/src`
- Postgres data: `/var/lib/empero-bot/database`
- Bot settings: `/var/lib/empero-bot/config/config.json`

`config.json` holds the non-secret settings (register mode, guild id, logging switches) and is
written by the bot on first run. It is mounted from the host so a redeploy doesn't reset it.
`deployCommands` is a one-shot flag: set it to `true` and the bot redeploys its slash commands on the
next start, then flips it back to `false` itself.

The image is built from the checkout rather than cloning during the build, because a `git clone` in
a `RUN` layer gets cached: `docker compose build` would happily reuse an old commit.

## Updating

```
git -C /var/lib/empero-bot/src pull
cd /etc/komodo/repos/infra-orkid/empero-bot
docker compose build bot
docker compose up -d bot
```

Restarting alone reuses the existing image, so a code change needs the rebuild.

## Migrations and cli helpers

The runtime image has production dependencies only, so migrations and the command helpers run from
the `tools` stage:

```
cd /var/lib/empero-bot/src
docker build --target tools -t empero-bot-tools .

podman run --rm --network empero-bot_default \
  --env-file /etc/komodo/secrets/empero-bot.env \
  empero-bot-tools npm run db:up

# e.g. listing registered slash commands
podman run --rm --network empero-bot_default \
  --env-file /etc/komodo/secrets/empero-bot.env \
  -e GUILD_ID=1581663041685299264 \
  empero-bot-tools node dist/cli/commands.js list
```

The `tools` image reads entities from `dist`, so rebuild it after any entity change. If `db:up`
fails with `42P07`, the database already has the schema but the migration table is empty — see the
baseline note in the bot's own README.

## First deploy

The database was created by dumping `empero-bot` from `postgres.internal` and restoring it into the
`db` service with `pg_dump --no-owner --no-privileges` (plain SQL, so the 15 to 17 jump is safe).
