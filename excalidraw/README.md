# Excalidraw

Self-hosted [Excalidraw](https://github.com/excalidraw/excalidraw) whiteboard, the same
app that runs at excalidraw.com. Fronted by `draw.orcachill.in` on dora.

## Build and run

The stack builds the upstream Dockerfile from a checkout of `master` at
`/var/lib/excalidraw/src` (static vite build, served by nginx). The build needs
network access to npm and the pnpm registry.

To update to a newer upstream:

```sh
git -C /var/lib/excalidraw/src pull
docker compose -f /etc/komodo/repos/infra-orkid/excalidraw/compose.yml up -d --build
```

Komodo's deploy doesn't rebuild on its own (`run_build` is off, like crashy), so
redeploy from komodo only after rebuilding the image by hand.

## Notes

- No server-side state: drawings autosave to the browser (local-first), so there's
  nothing to back up.
- Shareable links and real-time collaboration go through excalidraw's own hosted
  backends (`json.excalidraw.com`, `oss-collab.excalidraw.com`, baked in at build
  time from the upstream `.env.production`). Everything else stays on this box.
