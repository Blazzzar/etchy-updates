# etchy-updates

The public update channel ("shelf") for the **Etchy** WordPress plugin
(slug `etchy`) — served by GitHub Pages at
`https://blazzzar.github.io/etchy-updates/`.

Sites running Etchy read `etchy.json` (which versions exist on the
`stable` and `beta` tracks, plus retained releases for one-click
rollback) and download the built zips from `zips/`.

Nothing sensitive lives here: the zips contain only the plugin code and
its one self-contained page — no images, no settings, no keys. The source,
history, and docs live in the private [`etchy`](https://github.com/Blazzzar/etchy)
repo.

**Don't edit this repo by hand** — `bin/publish-channel.sh` in the code
repo writes the manifest, adds the new zip, trims retention to the last
5 releases, and prunes unreferenced zips.
