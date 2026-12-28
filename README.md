# Kothar Bookmarks

The Bookmarks extension for [Kothar](https://github.com/billwang7599/kothar), a desktop app for running coding agents.

Bookmark any message to jump back to it later. Bookmarks are only for you: agents never see them.

Took one away by mistake? Its row stays for a minute, with an Undo that brings it back with the name you gave it. If a
chat's bookmarks file gets damaged, it's kept as `bookmarks-damaged.json` beside the new one, so nothing in it is lost.

## Installing it

In Kothar 0.6.0 or later, open Settings → Marketplace, turn on Community extensions, and install Bookmarks.
It's a community extension: it uses only Kothar's public
[extension API](https://github.com/billwang7599/kothar/blob/main/packages/extension-api/index.ts), the same one
anyone's extension uses. `manifest.json` lists everything it does through that API (`uses`), and Kothar shows that
list before you turn it on.

Bookmarks used to come with Kothar. An install from then is offered it once, with an Install button, and
everything it saved (its settings and its files in Kothar's folder) is picked up again as it was.

## Working on it

You need Node 26 or later.

```sh
npm install
npm run kothar      # fetches Kothar's source at the ref in .kothar-ref into ./kothar (or set KOTHAR_DIR)
npm run typecheck   # against Kothar's extension API
npm test            # on Kothar's own core and its fake engine; no real models
npm run build       # bundles src/ into main.mjs
npm run check       # checks main.mjs and manifest.json with Kothar's own checks
```

The tests start Kothar's core with this extension, as Kothar runs it. They never call a real model or engine.

To try a change in Kothar, build it, copy `manifest.json` and `main.mjs` into `<Kothar's folder>/community/bookmarks/`,
and restart Kothar.

## Releases

Bump `version` in `manifest.json`, then push a tag of the same version (`v1.2.0` for `1.2.0`). The release workflow
typechecks, tests, builds and checks, then publishes `manifest.json` and `main.mjs` as the release's assets, the
Marketplace's release format. Kothar offers the new version as an update; it never checks GitHub on its own.

## License

MIT. Kothar itself is under its own license.
