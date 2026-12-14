# nava-audio-2

Audio shard 2 for [NAVA](https://alimotaharyn1386-pixel.github.io/nava-music/). Same job as
[nava-audio-1](https://github.com/alimotaharyn1386-pixel/nava-audio-1): open-licence audio served from GitHub Pages
(`https://alimotaharyn1386-pixel.github.io/nava-audio-2/<file>`), same origin as the player.

Each shard serves the slice of one global, ordered list (NAVA's mirrored catalogue files, then the tracks added by
nava-audio-1's `ingest.yml`) that fits its 950 MB budget. The shard number comes from the repo name. Source policy,
blocklist and the per-track licence/attribution records live in nava-audio-1
([`data/sources.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/sources.json),
[`data/blocklist.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/blocklist.json),
[`data/ingest.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/ingest.json));
`manifest.json` on the site lists every file with its licence. No audio is committed to git.

**Takedown / copyright.** Open an issue on [nava-music](https://github.com/alimotaharyn1386-pixel/nava-music/issues/new)
with the track, its URL and your contact details; it is blocklisted and drops out on the next run.
