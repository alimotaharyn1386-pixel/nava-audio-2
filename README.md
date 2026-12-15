# nava-audio-2

Audio shard 2 for [NAVA](https://alimotaharyn1386-pixel.github.io/nava-music/). Same job as
[nava-audio-1](https://github.com/alimotaharyn1386-pixel/nava-audio-1): open-licence audio served from GitHub Pages
(`https://alimotaharyn1386-pixel.github.io/nava-audio-2/<file>`), same origin as the player.

Which tracks this shard serves is decided by nava-audio-1's sticky allocator
([`data/allocation.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/allocation.json), 950 MB per
shard; the combined index is https://alimotaharyn1386-pixel.github.io/nava-audio-1/shards.json). The shard number comes
from the repo name. While shard 1 has room this repo is the empty spare. Source policy,
blocklist and the per-track licence/attribution records live in nava-audio-1
([`data/sources.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/sources.json),
[`data/blocklist.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/blocklist.json),
[`data/ingest.json`](https://github.com/alimotaharyn1386-pixel/nava-audio-1/blob/main/data/ingest.json));
`manifest.json` on the site lists every file with its licence. No audio is committed to git.

**Takedown / copyright.** Open an issue on [nava-music](https://github.com/alimotaharyn1386-pixel/nava-music/issues/new)
with the track, its URL and your contact details; it is blocklisted and drops out on the next run.
