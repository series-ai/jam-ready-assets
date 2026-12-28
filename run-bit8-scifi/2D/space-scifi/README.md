# RUN Bit8 Sci-Fi Frontier

Modular 8x8 micro-pixel sci-fi frontier asset pack (`grim-block`, outline-free tactical style): 8-way characters with 16-way socketed carbine attachment, 3-material Dual-Grid Wang-16 basalt terrain with projected cliffs and ramps, 2-storey bunker structures with 6-state lifecycle and cutaway support, scattered props, and floor decals.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, remap groups, and SHA-256 pixel digests.
- `meta/entities.json` — `d8` actor clips (60 Hz integer ticks), `d16` weapon attachments, and props.
- `meta/terrain.json` — Dual-Grid Wang-16 terrain sheets, aligned `material-id` ownership masks, projected cliffs, and ramps.
- `meta/structures.json` — tile-exact 6-state lifecycle structure modules (`site -> frame -> complete -> damaged -> ruined -> rubble`) and decal specs.
- `meta/rules.json` — WFC plot adjacency sockets and continuous scatter rules.
- `levels/` — pre-solved multi-storey level definitions (`*.level.json`).
- `characters/`, `terrain/`, `structures/`, `props/`, `decals/` — 8-bit indexed PNG sheets (zero color-profile chunks).
- `Samples/` — 4x reference contact sheets and solved level previews.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-scifi-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-scifi/2D/space-scifi
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)
