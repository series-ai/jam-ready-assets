# RUN Bit8 Deep Caves

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 12 props, 3 terrain materials, 23 structure modules, 5 decals.

## Contents

- **12 props** (`props/`): `crystal-cluster`, `stalagmite`, `stalactite-pillar`, `ore-vein-iron`, `ore-vein-gold`, `ore-vein-gem`, `mine-cart`, `mine-rail-h`, `mine-rail-v`, `timber-brace`, `fungal-lantern`, `cave-mushroom-cluster`. Cells: 16x16, 16x24 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `cavern-stone`, `fungal-moss`, `subterranean-abyss`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **23 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **5 decals** (`decals/`): `spore`, `seep`, `scorch`, `soot`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-deepcaves-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-deepcaves-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-deepcaves/2D/deepcaves
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)
